# ESUN UALink IO Die — Custom RTL Block Microarchitecture
## For: ESUN_UALink Switch IO Chiplet (5nm)

This document specifies the microarchitecture of all custom RTL blocks in the
IO die. Synopsys DesignWare IP blocks are documented in
[synopsys_ip_reference.md](synopsys_ip_reference.md).
Top-level architecture and integration are in
[../io_chiplet_spec.md](../io_chiplet_spec.md).

---

## 1. Protocol Parser

### 1.1 Overview

A single hardened block spanning all 72 ingress ports. Mode is set by a
static configuration register (`PARSER_MODE[0]`: 0 = ESUN, 1 = UALink)
at power-on.

**Pipeline depth:** 4 cycles at 1.0 GHz = 4 ns parse latency per port.

**Width:** 72 parallel parse pipelines. Each pipeline is independent;
no cross-port state is maintained in the parser.

### 1.2 ESUN Parser Microarchitecture

Each port's ESUN parse pipeline consists of four stages:

```
Cycle 1: Frame boundary detect + EtherType match
Cycle 2: AFH-G2 field extraction (6B header read)
Cycle 3: Forwarding table SRAM lookup (1024×9b, single-port SRAM)
Cycle 4: Cell header assembly + validity check + forward to cellifier
```

**Stage 1 — Frame boundary detect:**
- Detect Ethernet preamble (7B `0x55...55` + SFD `0xD5`)
- Extract 2-byte EtherType from preamble region
- Compare against `ESUN_ETHERTYPE` register (programmable; must match SUE 1.0)
- Mismatch: assert `parser_drop`, increment `esun_ethertype_err[port]`
- Match 12B AFH variant (if EtherType indicates extended): assert `parser_drop`,
  increment `esun_12b_drop[port]`

**Stage 2 — AFH-G2 extraction:**
- Byte-aligned read of 6-byte AFH-G2
- Extract `dst_xpu[15:0]`, `src_xpu[15:0]`, `tc[3:0]`, `vc[2:0]`, `seq[8:0]`
- Validate vc ≤ 7; if vc > 7 (impossible in 3-bit field, defensive check):
  clamp to vc=7
- Latch fields into parse register: `{dst_xpu, src_xpu, tc, vc, seq}`

**Stage 3 — Forwarding table lookup:**
- Index: `dst_xpu[9:0]`
- SRAM: 1024 entries × 9 bits (dst_port), single-read-port per parser instance
- Miss (entry = 9'b0 sentinel): assert `fwd_miss_drop[port]`,
  increment `fwd_miss_err[port]`
- Hit: latch `dst_port[8:0]`
- Compute `dst_group = dst_port[8:7]` (2 bits → IO die 0–3)
- Compute `src_port = LOCAL_PORT_BASE + port_index` (local port number)

**Stage 4 — Cell header assembly:**
- Assemble 8B common cell header (see io_chiplet_spec.md §4.5)
- `pkt_seq[15:0]` = `{7'b0, seq[8:0]}` (zero-extended from 9-bit AFH seq)
- `ord` = 00 (strict, default for ESUN) or 01 (relaxed, if tc maps to
  relaxed-order VC via TC_VC_MAP table)
- Issue cell header + PDU pointer to cellification engine

### 1.3 UALink Parser Microarchitecture

Each port's UALink parse pipeline processes one TL flit per cycle when
back-to-back flits arrive from the MAC (DL flit unpacked → 10 TL flits
issued to parser in 10 consecutive cycles).

```
Cycle 1: DL flit boundary detect; unpack start; TL flit 0 extract
Cycle 2: TL flit field extraction; VC lookup in VC_MAP table
Cycle 3: Forwarding table SRAM lookup
Cycle 4: Cell header assembly + packing decision
```

**DL flit boundary:** The MAC delivers a DL CRC-verified payload as a 640B
burst. The parser maintains a 10-count flit counter per port. On count=0,
the DL header bytes are consumed (MAC strips DL header and CRC); TL flits
arrive clean.

**Packing state machine:** After cycle 4 of TL flit N, the parser peeks
at TL flit N+1's `dst_port` and `vc`. If they match, the pair is enqueued
to the cellifier as a pack-pair. If they differ, TL flit N is forwarded
alone. The packing FSM is a 2-state machine (SINGLE / PAIRED) with a
1-flit lookahead register.

**VC mapping table:** 16-entry × 3-bit SRAM, indexed by UALink `vc[3:0]`.
Default: `vc_map[n] = n[2:0]` for n=0..7; `vc_map[8..15] = DROP_SENTINEL`.
`DROP_SENTINEL` causes the flit to be discarded with `ualink_vc_drop[vc]++`.

**Ordering assignment:**
- `opcode[7]` = 1 → completion → `ord = 2'b10` (unordered)
- `opcode[7]` = 0 → request → `ord = 2'b00` (strict)
- The mapping from opcode bit 7 to completion vs. request follows UALink 2.0
  Common Spec §X.Y. [TBD: confirm exact opcode encoding from full spec PDF.]

### 1.4 Forwarding Table SRAM

One SRAM instance per port. Parameters:

| Parameter | Value |
|---|---|
| Depth | 1024 entries |
| Width | 9 bits (dst_port) |
| Technology | Single-port SRAM, TSMC N5 SP SRAM |
| Access latency | 1 cycle at 1.0 GHz (pipeline stage 3) |
| Write path | Caliptra VC7 APB sideband (not in datapath) |
| Total SRAM | 72 ports × 1K × 9b ≈ 82 KB (negligible; embedded in parser block) |

Entry value `9'b0` is the miss sentinel (port 0 is a valid port, so the
sentinel is `9'h1FF` = all-ones = invalid port encoding). On miss, cell
is dropped and `fwd_miss_err[port]` is incremented.

---

## 2. Cell Segmentation Engine

### 2.1 Overview

72 instances (one per ingress port). Each instance accepts a PDU or TL flit
stream from the parser and produces a stream of 128B cells with prepended
8B cell headers.

**Throughput:** Must sustain 400G per port = 50 bytes/cycle at 1.0 GHz.
The cellifier operates at 2× datapath width (512 bits = 64 bytes/cycle)
to sustain rate with SRAM write overhead.

### 2.2 ESUN Cellification Engine

**Input:** PDU byte stream (64B–1024B), cell header from parser.

**State:** 8-cycle shift register. Byte-counter tracks position in payload.

```
State IDLE:
  On parser valid + PDU start:
    cell_seq = 0; sop = 1; eop = 0
    Begin accumulating payload bytes

State FILL:
  Accumulate bytes into 128B cell buffer
  On 128B boundary:
    If more bytes remain: eop = 0; emit cell; cell_seq++; go to FILL
    If last byte: eop = 1; pad_len = 128 - (remaining % 128); emit cell

State EMIT:
  Write 8B cell header + 128B payload to VOQ write port
  Return to IDLE after last cell of packet
```

**Latency:** ~2 cycles from parser output to first cell write.

### 2.3 UALink Cellification Engine

**Input:** Single TL flit (64B) or pack-pair (2 × 64B), with cell header.

**Single mode:**
- Cell header: `sop=1, eop=1, cell_seq=0, pad_len=64`
- Cell payload: TL flit bytes [0:63] in [0:63], zero-fill [64:127]

**Pack-pair mode:**
- Cell header: derived from first flit (sop/dst/vc/ord); `eop` from second
  flit; `pad_len=0`
- Cell payload: TL flit A bytes [0:63] in [0:63]; TL flit B bytes [0:63]
  in [64:127]

**Latency:** 1 cycle for single flit; 2 cycles for pack-pair.

---

## 3. Ingress VOQ Array

### 3.1 SRAM Architecture

| Parameter | Value |
|---|---|
| Queues | 32 (4 dst_groups × 8 VCs) |
| Cells per queue | 8,192 (1 MB per queue) |
| Total cells | 262,144 |
| Cell size | 128B payload + 8B header = 136B |
| Total SRAM | 32 × 1 MB = 32 MB |
| SRAM type | Multi-bank single-port SRAM; 8 banks, 4 queues/bank |

**Bank organization:** Each bank serves 4 queues and has one read + one write
port shared among them (time-multiplexed at 4× clock in the SRAM macro).
At 1.0 GHz core clock, effective bank rate = 4 GHz SRAM access rate, providing
one read and one write per queue per cycle aggregate.

**Addressing:** Each queue is a circular FIFO with head/tail pointers.
Addresses are relative to the queue's base address in SRAM.

### 3.2 Write Path (from cellifier)

1. Cellifier delivers `{cell_hdr[63:0], payload[1023:0]}` (8B header + 128B payload)
2. Credit check gates: if L1 fabric credits (dst_group, vc) > 0 AND L2 per-port
   credits (dst_port) > 0: enqueue
3. Decrement L2 credit counter for `dst_port`
4. Write 136B to SRAM at `queue[dst_group][vc].tail`; advance tail pointer
5. If credit check fails: drop cell; increment `voq_drop[dst_group][vc]`

### 3.3 Read Path (to iSLIP scheduler / local crossbar)

1. iSLIP grant signal: `grant[dst_group][vc]`
2. Read 136B from `queue[dst_group][vc].head`; advance head pointer
3. Forward to appropriate output:
   - `dst_group=0`: local crossbar input
   - `dst_group=1..3`: UCIe Controller FDI

### 3.4 Occupancy Reporting

Per-queue occupancy = `(tail - head) mod queue_depth`. Reported to the
telemetry block every `TELEM_INTERVAL` cycles (default 1024 cycles = 1 µs).

---

## 4. CBFC Credit Manager

### 4.1 L1 Credit Counters

32 counters (4 dst_groups × 8 VCs). Each counter is a 10-bit saturating
up-down counter:

| Event | Effect |
|---|---|
| Cell admitted to VOQ and forwarded toward Core | Decrement by 1 |
| Credit return ordered set received from destination IO die | Increment by `credit_count[7:0]` in ordered set |
| Counter at 0 and decrement attempted | Block: cell is not forwarded (VOQ holds it) |
| Counter saturates at max (1024) | Clamp; drop surplus increments |

**Initial value:** Set to `L1_CREDIT_DEPTH[dst_group][vc]` register at reset.
Default: 256. Range: 64–1024 (programmable per Section 18.2 of io_chiplet_spec).

### 4.2 L2 Credit Counters

288 counters (one per system port, 0–287). Each counter is an 8-bit
saturating up-down counter:

| Event | Effect |
|---|---|
| Cell admitted to switch (before VOQ enqueue) | Decrement by 1 |
| Cell exits egress port (egress enforcer dequeues) | Increment by 1 |
| Counter at 0 and admission attempted | Block: drop cell at ingress; backpressure |

**Note:** Each IO die independently maintains all 288 L2 counters for ports
across the entire switch. Increments arrive via credit return ordered sets
from the egress port's IO die.

**Initial value:** `L2_CREDIT_DEPTH[port]` register at reset.
Default: 64. Range: 32–256.

### 4.3 Ordered-Set Generator

The CBFC ordered-set generator injector sits in the egress MAC path. It
inserts credit-return ordered sets into the 64B/66B stream after each cell
dequeue event.

**Ordered set format (wire-level; 8 bytes):**
```
[7:0]   = CBFC_OS_MARKER   (constant; from SUE 1.0 §[TBD])
[10:8]  = vc[2:0]          (which virtual channel is being credited)
[18:11] = credit_count[7:0] (number of credits being returned)
[19]    = credit_type       (0 = L1 fabric, 1 = L2 per-port)
[27:20] = dst_port[8:0]    (only for L2 credit_type; which port is credited)
[63:28] = reserved / CRC   (integrity check per ordered-set definition)
```

Ordered sets are inserted at the next available block boundary in the 64B/66B
stream. The MAC IP (DW 200G/400G/800G) provides an ordered-set injection
interface; the CBFC credit manager drives it.

**Batching:** Up to 8 credit returns may be batched into a single ordered set
to amortize stream bandwidth overhead. Batching introduces ≤1 µs additional
credit-return latency (at 1 µs batch flush interval), which is negligible
relative to the pipeline RTT.

### 4.4 Ordered-Set Receiver

Credit return ordered sets arriving on ingress are detected by the MAC and
forwarded to the CBFC credit manager as sideband signals, bypassing the
parser and cellifier. Each received ordered set triggers an increment of the
appropriate L1 or L2 counter.

---

## 5. LLR Replay Buffer

### 5.1 Architecture

72 independent FIFO-based replay buffers, one per egress port.

| Parameter | Value |
|---|---|
| Depth | 256 cells per port |
| Cell size | 136B (128B payload + 8B header) |
| SRAM per port | 256 × 136B = 34,816B ≈ 34 KB |
| Total SRAM | 72 × 34 KB ≈ 2.39 MB (allocated as 12 MB block) |
| SRAM type | Dual-port SRAM (simultaneous write from egress + read for replay) |

**Why 12 MB allocation for ~2.4 MB actual usage:** The 12 MB is the physical
SRAM block allocation to allow for ECC overhead, spare rows (column/row
redundancy for N5 yield), and alignment to SRAM macro dimensions. The usable
capacity is 256 cells × 136B × 72 ports.

### 5.2 Normal Operation (no error)

```
1. Egress reassembly delivers a frame/flit to the egress path.
2. LLR writes the frame into the replay buffer at tail position.
3. LLR forwards the frame to the MAC for transmission.
4. MAC transmits; far-end MAC receives and computes CRC.
5. Far-end sends ACK (via LLR ACK sideband in the 64B/66B stream).
6. On ACK: LLR advances head pointer (frame is permanently discarded).
   Buffer depth = (tail - head) = frames in-flight awaiting ACK.
```

### 5.3 Error Path (CRC failure)

```
1. Far-end MAC detects CRC error; sends NACK (LLR NACK ordered set).
2. Local LLR receives NACK with sequence number of first corrupted frame.
3. LLR rewinds tail to the NACK position (head does not move).
4. LLR re-transmits all frames from NACK position onward.
5. New frames from egress reassembly are held until replay is complete.
6. On completion of replay, normal operation resumes.
```

**Sequence numbering:** Each frame transmitted by the LLR is assigned a
monotonically increasing 8-bit sequence number (mod 256). ACK and NACK
ordered sets carry this sequence number. The 256 sequence slots match the
256-cell buffer depth.

### 5.4 Buffer Occupancy

At 400G with 640 ns RTT: BDP = 32 KB = 256 × 128B cells. The 256-cell
buffer is sized exactly for the BDP. A full-speed burst cannot overflow the
replay buffer before the first ACK returns. If the far end sends at < 400G
(e.g., 200G mode), the buffer is oversized; this is acceptable.

---

## 6. 72×72 Local Crossbar

### 6.1 Architecture

Cell-granularity, time-slotted crossbar for intra-IO-die switching.

| Parameter | Value |
|---|---|
| Ports | 72 × 72 (ingress × egress) |
| Cell granularity | 1 cell (136B) per crossbar timeslot |
| Scheduler | iSLIP (4 iterations per cycle) |
| Clock | 1.0 GHz (same as IO die core clock) |
| Throughput per port | 128B × 1.0 GHz = 128 Gbps; IO port is 400G aggregate over 3+ cells/cycle |

**Practical throughput:** Under uniform traffic, local crossbar sees ~25% of
total IO die traffic. Peak local demand: 28.8 Tbps × 25% = 7.2 Tbps total
= 100 Gbps per port (if all 72 ports equally loaded). The crossbar can
theoretically sustain 72 × 128 Gbps = 9.2 Tbps aggregate in the local group,
which exceeds the 7.2 Tbps peak demand with 1.27× headroom.

### 6.2 Scheduler

The iSLIP scheduler for the local crossbar is a 72×72 matching problem.
It uses 4 iterations per 1.0 GHz cycle, with round-robin accept at each
iteration. Convergence to near-optimal matching in log(72) ≈ 6 cycles means
grants stabilize after the first 6 cycles of operation.

**Priority:** VC7 cells in local-group VOQs are always granted in the first
iSLIP iteration, bypassing the round-robin arbiter. VC6 cells receive elevated
priority (second iteration preference).

### 6.3 Datapath

Each crossbar input holds a 136B cell register. On a grant, the cell register
contents are forwarded directly to the egress port's reassembly input FIFO.
No intermediate buffering in the crossbar itself — the crossbar is a pure
connection matrix. Back-pressure from egress (CBFC credit exhaustion) holds
the VOQ read until the egress enforcer grants.

---

## 7. Egress Reassembly

### 7.1 Architecture

72 independent reassembly engines, one per egress port.

Each engine maintains a reassembly context table:

| Field | Width | Description |
|---|---|---|
| `valid` | 1 | Context slot occupied |
| `src_port` | 9 | Source port of in-progress packet |
| `pkt_seq` | 16 | Packet sequence number |
| `vc` | 3 | Virtual channel |
| `expected_cell_seq` | 4 | Next expected cell_seq value |
| `cell_buffer[15]` | 15 × 136B | Cells collected so far (up to 15) |
| `sop_seen` | 1 | Has SOP cell arrived |
| `eop_seen` | 1 | Has EOP cell arrived |

**Context table size:** 8 concurrent packets per egress port (one per VC).
Total SRAM for reassembly: 8 × 72 × 15 cells × 136B ≈ 12 MB; however,
in practice multi-cell packets use at most 8 cells (for 1024B ESUN payloads)
and single-cell packets need no intermediate storage. The 2 MB SRAM allocation
covers the practical working set.

### 7.2 Reassembly Logic

On cell arrival from UCIe or local crossbar:

1. Key lookup: `{src_port, pkt_seq, vc}` → context slot index.
2. If `sop=1 and cell_seq=0`: allocate new context. If table full: stall input.
3. Write cell to `cell_buffer[cell_seq]` in context.
4. If `eop=1`: mark `eop_seen=1`. Validate `cell_seq == max_cell_seq`.
5. When `sop_seen AND eop_seen AND all cell_seq 0..max contiguous`:
   - Trigger reframing.
6. Out-of-order `cell_seq`: cells from the same packet via the same path
   always arrive in order (Section 19.2 of io_chiplet_spec); out-of-order
   arrival is an error: increment `reassembly_err[port]` and discard context.

### 7.3 Protocol Reframing

**ESUN reframing:**
- Read `dst_xpu` from forwarding table (reverse lookup) or carry in reserved cell header bits [TBD]
- Reassemble AFH-G2 header from cell header fields
- Concatenate payload cells (strip 8B cell header from each cell)
- Trim `pad_len` bytes from last cell payload
- Compute Ethernet FCS
- Hand 6B-AFH-G2 + payload + 4B-FCS burst to MAC TX path

**UALink reframing:**
- Single-cell (single TL flit): forward 64B TL flit directly; 64B pad stripped
- Pack-pair cell: split 128B into two 64B TL flits
- Accumulate TL flits up to 10 per DL flit (batch for bandwidth efficiency)
- Compute DL CRC over packed TL flits
- Hand DL flit burst to MAC TX path

---

## 8. Caliptra RoT Subsystem

### 8.1 Architecture

Instantiated once on IO die 0 (IO_0). Interfaces to all six dies (4 IO + 2 Core)
via the out-of-band Caliptra Sideband Bus (CSB).

| Sub-block | Description |
|---|---|
| Caliptra RISC-V core | 32-bit in-order core, 500 MHz |
| Secure ROM | 64 KB boot firmware |
| DRAM scratchpad | 256 KB for runtime FW |
| Crypto accelerators | SHA-256, AES-256, ECDSA-P384 for secure boot |
| VC7 injection/receive | Management packet I/O via IO_0 local VC7 port |
| CSB master | APB-like bus to remote die register files |
| Forwarding table writer | Direct APB write path to all 72 × parser FW tables |
| MPA interface | gNMI/YANG/SAI adapter (UALink Manageability 1.0) |

### 8.2 Secure Boot Sequence

```
1. Power-on: Caliptra ROM executes from internal secure ROM
2. ROM authenticates firmware image (ECDSA-P384 signature check)
3. Authenticated FW loaded into DRAM scratchpad; RISC-V jumps to FW
4. FW initializes IO_0 die: protocol mode, VC mapping, credit depths
5. FW sends CSB commands to IO_1, IO_2, IO_3, Core_0, Core_1 to initialize
6. FW populates forwarding tables on all IO dies via CSB writes
7. FW enables datapath: SerDes TX/RX, MAC enable, UCIe link training
8. Datapath comes online; management plane available via VC7 and MPA
```

### 8.3 Runtime Management

Caliptra FW runs a polling loop and responds to:
- VC7 ingress management packets (from connected XPUs or orchestration)
- CSB interrupts from remote dies (link error, credit counter overflow, etc.)
- gNMI/YANG requests via MPA adapter (UALink mode only)

All register-file writes to remote dies are serialized through CSB by the
Caliptra RISC-V core. No concurrent write conflicts are possible.

---

## 9. Register File

The IO die register file is accessible via:
- Caliptra CSB (APB protocol; 32-bit address, 32-bit data)
- VC7 management packets (8B write, 8B read)

Selected registers (partial list; full register map in a separate document):

| Register | Address | Width | Description |
|---|---|---|---|
| `PARSER_MODE` | 0x000 | 1 | 0=ESUN, 1=UALink. Reset-only. |
| `ESUN_ETHERTYPE` | 0x004 | 16 | AFH-G2 EtherType constant (from SUE 1.0) |
| `VC_MAP[15:0]` | 0x010 | 4b/entry | UALink vc[3:0] → internal vc[2:0] or DROP |
| `L1_CREDIT[3:0][7:0]` | 0x100 | 10 | L1 fabric credit depth (4 groups × 8 VCs) |
| `L2_CREDIT[287:0]` | 0x200 | 8 | L2 per-port credit depth (288 ports) |
| `FWD_TABLE[1023:0]` | 0x1000 | 9 | 1024-entry forwarding table (replicated ×72) |
| `TELEM_INTERVAL` | 0x008 | 20 | Telemetry reporting interval in core cycles |
| `TELEM_RATE_LIMIT` | 0x00C | 24 | Max telemetry Mbps per IO die |
| `CONGESTION_THRESH` | 0x050 | 8 | L2 credit threshold for congestion flag |
| `PORT_SPEED[71:0]` | 0x060 | 1/port | 0=400G, 1=200G per port |
| `ERR_CNT_ESUN_ET[71:0]` | 0x800 | 32 | ESUN EtherType mismatch drop counter/port |
| `ERR_CNT_FWD_MISS[71:0]` | 0x900 | 32 | Forwarding table miss drop counter/port |
| `ERR_CNT_VOQ_DROP[31:0]` | 0xA00 | 32 | VOQ drop counter/queue (32 queues) |
| `ERR_CNT_LLR_REPLAY[71:0]` | 0xB00 | 32 | LLR replay event counter/port |

---

## 10. Timing Budget (Custom RTL)

End-to-end latency through custom RTL (exclusive of SerDes, MAC, UCIe):

| Block | Latency |
|---|---|
| Protocol parser (4-stage pipeline) | 4 ns |
| Cell segmentation engine | 2 ns (single cell), 4 ns (multi-cell) |
| L1+L2 credit check | 1 ns (combinational) |
| VOQ SRAM write | 1 ns (pipelined with parse) |
| iSLIP scheduler (4 iterations) | 4 ns |
| VOQ SRAM read | 1 ns |
| Local crossbar (for local traffic) | 2 ns |
| Egress reassembly write | 2 ns |
| Egress reassembly read + reframe | 4 ns |
| LLR write + CBFC gate check | 1 ns |
| **Custom RTL total (remote path)** | ~20 ns |
| **Custom RTL total (local path)** | ~18 ns |

These contribute to the full pipeline latency budgeted in io_chiplet_spec.md:
- Ingress parse + enqueue: 20 ns (includes MAC overhead)
- S3 Egress reassembly: 40 ns (includes MAC + SerDes overhead)

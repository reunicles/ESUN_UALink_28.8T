# ESUN UALink IO Die — 28.8T
# Architecture & Microarchitecture Specification v1.0

**For:** ESUN_UALink Switch IO Chiplet (5nm)  
**Role in system:** Each IO die handles 72 external 400G ports = 28.8 Tbps per die.  
Four IO dies + two Core dies compose the 288-port, 115.2 Tbps switch system.

---

## 1. Overview

The IO die is a 5nm chiplet that interfaces 72 external 400G SerDes ports to the switch
Core chiplets via UCIe. It performs all wire-side protocol processing — PHY, MAC/FEC,
protocol parse, cell segmentation, queuing, flow control, and egress reassembly — so
that the Core chiplets operate on a uniform 128-byte internal cell stream.

The IO die is statically configured at deployment for one of two external protocol modes:
ESUN/SUE-T (OCP AI Fabric Header Gen 2) or UALink 200G (TL flit stream). All internal
datapaths, VOQ structures, credit schemes, and scheduling are protocol-agnostic and use
only the common cell header format defined in Section 4.4.

Third-party Synopsys DesignWare IP blocks (224G SerDes PHY, 400G MAC+PCS, UCIe PHY,
UCIe Controller) are documented separately in [specs/synopsys_ip_reference.md](specs/synopsys_ip_reference.md).
This document covers the custom RTL blocks and the full IO die integration.

---

## 2. Key Parameters

| Parameter | Value |
|---|---|
| External ports | 72 |
| Port speed | 400G (2 × 224G SerDes lanes per port) |
| Aggregate line rate (per IO die) | 28.8 Tbps |
| Internal cell size | 128 bytes |
| Cell header size | 8 bytes |
| Virtual channels | 8 (VC0–7) |
| Protocol mode | Static: ESUN/SUE-T **or** UALink 200G DL/PL 2.0 |
| Core chiplet links | 2 (one to Core_0, one to Core_1) |
| UCIe BW per link | 16.384 Tbps (8 modules × 64 lanes × 32 GT/s) |
| Total UCIe BW (2 links) | 32.768 Tbps (~1.14× worst-case line rate of 28.8 Tbps) |
| SRAM (per IO die) | 46 MB |
| Process node | 5nm (TSMC N5) |
| Core clock | 1.0 GHz |
| TDP (per IO die) | ~120 W (preliminary) |

---

## 3. Block Architecture

![IO Die Overview](diagrams/01_io_die_overview.svg)

### 3.1 Component List

| Block | Type | Instances | Description |
|---|---|---|---|
| DW 224G Multi-Protocol Ethernet PHY | Synopsys IP | 144 | External SerDes lanes (72 ports × 2 lanes) |
| DW 200G/400G/800G Ethernet MAC+PCS | Synopsys IP | 72 | Port MAC, FEC (KP4), framing |
| Protocol Parser | Custom RTL | 1 (72-port wide) | ESUN AFH-G2 or UALink DL/TL extraction |
| Cell Segmentation Engine | Custom RTL | 72 | Variable payload → 128B cells |
| Ingress VOQ Array | Custom RTL | 1 (32 queues) | 4 dst_groups × 8 VCs; 32 MB SRAM |
| CBFC Credit Manager | Custom RTL | 1 | L1 fabric + L2 per-port credit counters |
| LLR Replay Buffer | Custom RTL | 72 | Per-egress-port replay; 256 cells each |
| 72×72 Local Crossbar | Custom RTL | 1 | Intra-chiplet switching |
| Egress Reassembly | Custom RTL | 72 | Cells → ESUN packet or UALink DL flit |
| DW UCIe PHY | Synopsys IP | 16 (8 per link) | Die-to-die PHY to Core_0 and Core_1 |
| DW UCIe Controller | Synopsys IP | 2 (1 per link) | UCIe streaming, link management |
| Caliptra RoT | Custom RTL | 1 | RISC-V management, secure boot, VC7 |

### 3.2 Datapath Pipeline

![Datapath Pipeline](diagrams/02_datapath_pipeline.svg)

### 3.3 Ingress Datapath (per port, left to right)

```
External SerDes lane
  → DW 224G PHY  ×2
  → DW MAC+PCS+FEC (400G, KP4)
  → Protocol Parser (ESUN or UALink mode)
  → Cell Segmentation Engine
  → VOQ[dst_group][vc]
  → (local: 72×72 crossbar) OR (remote: CBFC gate → UCIe Controller → UCIe PHY → Core)
```

### 3.4 Egress Datapath (per port, right to left)

```
From UCIe PHY ← Core  (remote cells)
OR from 72×72 local crossbar  (local cells)
  → Egress Reassembly
  → LLR replay buffer
  → CBFC egress enforcer (hold if credit exhausted)
  → DW MAC+PCS+FEC (400G, KP4)
  → DW 224G PHY ×2
  → External SerDes lane
```

---

## 4. Protocol Support

### 4.1 Supported Protocols

| Protocol | Wire format | Standard | Config |
|---|---|---|---|
| ESUN / SUE-T | AI Fabric Header Gen 2 (6B AFH-G2) + payload | OCP SUE 1.0.0 (2025-09-05) | Static; set at deployment |
| UALink | 200G DL flit (640B = 10 × 64B TL flits) | UALink 200G DL/PL 2.0 (2026-04) | Static; set at deployment |

No protocol negotiation occurs at runtime. The parser block is hardened for one mode
at synthesis. Mixed-mode (per-port protocol) is not supported in v1.0.

### 4.2 ESUN / SUE-T Mode — AFH Gen 2

#### 4.2.1 Wire Frame Structure

```
+--------+--------+-----------+-----+-----+
|Preamble|  SFD   | AFH-G2    | SUE-T PDU | FCS |
| 7 bytes| 1 byte | 6 bytes   | 64B–1024B | 4B  |
+--------+--------+-----------+-----------+-----+
```

The EtherType field identifying AFH-G2 frames is a 2-byte value located
in the preamble region per SUE 1.0. **Value: [TBD — pull from OCP SUE 1.0.0
§X.Y; requires OCP member download].** The parser uses this constant to
distinguish AFH-G2 from standard Ethernet frames. Frames with unrecognized
EtherType are dropped at ingress with an error counter increment.

**12B AFH (extended variant) is not supported in v1.0.** Frames carrying a
12B AFH are dropped at ingress and flagged via `esun_parser_err` counter.
12B AFH support is a v2.0 candidate.

#### 4.2.2 AFH Gen 2 Field Encoding (6 bytes)

```
Byte   0       1       2       3       4       5
    +-------+-------+-------+-------+-------+-------+
    | dst_xpu[15:0] | src_xpu[15:0] |TC |VC |Rsvd/Seq|
    +-------+-------+-------+-------+-------+-------+
```

| Field | Bits | Width | Description |
|---|---|---|---|
| dst_xpu | [47:32] | 16 bits | Destination XPU identifier |
| src_xpu | [31:16] | 16 bits | Source XPU identifier |
| tc | [15:12] | 4 bits | Traffic class |
| vc | [11:9] | 3 bits | Virtual channel (0–7) |
| seq | [8:0] | 9 bits | Per-(src, dst, VC) sequence number (mod 512) |

**Maximum PDU size:** 1024B (8 cells at 128B/cell). The cell header `cell_seq`
field is 4 bits (0–15), supporting up to 2048B without header change; however,
the parser enforces a 1024B payload cap in v1.0. SUE 1.0 supports PDUs up
to 4096B; support beyond 2048B requires extending `cell_seq` to 5 bits (v2.0).

**ESUN sequence window:** The 9-bit seq field (mod 512) limits the per-
(src, dst, VC) in-flight window to 512 packets. In multi-switch fabrics,
source XPUs must not exceed 256 outstanding ESUN packets per (src, dst, VC)
per switch to allow unambiguous wrap detection at destination reorder buffers.

### 4.3 UALink 200G DL/PL 2.0 Mode

This implementation targets **UALink 200G Data Link and Physical Layers 2.0**
(April 2026), specifically the 640B DL flit structure (10 × 64B TL flits).
Future DL/PL versions that change DL flit size or TL flit packing require
parser re-evaluation and are not covered by this spec.

**Note on lane rate terminology:** "400G (2 × 224G SerDes)" in this spec refers
to two lanes at 224 Gbps raw signaling rate (IEEE 802.3ck / OIF CEI-112G-VSR),
delivering ~200 Gbps net data rate per lane after 64B/66B encoding overhead.
This is electrically equivalent to UALink's "400G (2 × 200G/lane)" per
IEEE P802.3dj. No silicon difference; the naming follows industry convention.

#### 4.3.1 DL Flit Structure

```
+-----------------------------------------------------------+
| DL Header | TL[0] | TL[1] | TL[2] | ... | TL[9] | DL CRC |
|  (MAC)    |  64B  |  64B  |  64B  |     |  64B  |        |
+-----------------------------------------------------------+
               640B payload = 10 × 64B TL flits
```

DL CRC is verified and stripped by the MAC (DW 200G/400G/800G Ethernet
MAC+PCS with CBFC detection enabled). TL flits arrive at the parser CRC-clean.

#### 4.3.2 TL Flit Header Fields (first 32 bytes, control half-flit)

| Field | Width | Description |
|---|---|---|
| opcode | 8 bits | Read, write, atomic, completion, vendor-defined |
| flags | 8 bits | Ordering, poison, security |
| vc | 4 bits | Virtual channel (0–15) |
| tag | 12 bits | Per-port transaction tag |
| dst_acc_id | 10 bits | Destination accelerator ID (0–1023) |
| src_acc_id | 10 bits | Source accelerator ID |
| address | 57 bits | Physical address in destination accelerator memory space |
| seq | 16 bits | Per-(src, dst, VC) sequence number |
| length | 8 bits | Payload length in 64B units |

The switch consumes only `dst_acc_id`, `src_acc_id`, `vc`, and `seq`. All
other fields (opcode, flags, tag, address, data) are treated as opaque payload.

**UALink VC mapping:** The 4-bit UALink vc field (0–15) maps to the 3-bit
internal vc (0–7) via a 16-entry programmable mapping table. Default mapping:
UALink vc[2:0] → internal vc[2:0] (identity for vc 0–7). UALink VCs 8–15
with no mapping table entry are **dropped at ingress** with a
`ualink_vc_drop[15:8]` counter increment per port. The mapping table can be
reprogrammed; VCs 8–15 may be assigned to internal VCs 0–7 if needed.

### 4.4 Protocol Parser

The protocol parser is a hardened block covering all 72 ingress ports in
parallel. Its mode (ESUN or UALink) is set by a static configuration register
at power-on and cannot be changed at runtime without a chiplet reset.

#### 4.4.1 ESUN Parse Sequence (per port, per frame)

1. Detect AFH-G2 EtherType in preamble position. If not present, drop frame
   and increment `esun_parser_err`.
2. If EtherType matches 12B AFH variant: drop and increment `esun_12b_drop`.
3. Extract from AFH-G2: `dst_xpu[15:0]`, `src_xpu[15:0]`, `tc[3:0]`,
   `vc[2:0]`, `seq[8:0]`.
4. Look up `dst_xpu[9:0]` → `dst_port[8:0]` in 1024-entry forwarding table.
   If no entry: drop, increment `fwd_miss_drop`.
5. Map `tc[3:0]` → scheduling priority (programmable; default: tc maps to vc).
6. Pass extracted fields + PDU payload to cellification engine.

#### 4.4.2 UALink Parse Sequence (per port, per DL flit)

1. DL flit received CRC-clean from MAC.
2. Unpack DL flit into up to 10 TL flits.
3. For each TL flit:
   a. Extract `dst_acc_id[9:0]`, `src_acc_id[9:0]`, `vc[3:0]`, `seq[15:0]`,
      `opcode[7:0]` (last used only for `ord` bit derivation).
   b. Map `vc[3:0]` → internal `vc[2:0]` via mapping table.
      VCs with no entry: drop flit, increment `ualink_vc_drop[vc]`.
   c. Set `ord` field:
      - opcode = completion → `ord = 10` (unordered)
      - opcode = request → `ord = 00` (strict)
   d. Look up `dst_acc_id[9:0]` → `dst_port[8:0]` in 1024-entry forwarding table.
   e. Pass TL flit to cellification engine.
4. Packing optimization: if two consecutive TL flits share the same
   (dst_port, vc), pack both into a single 128B cell (see Section 5).

#### 4.4.3 Forwarding Table

Single 1024-entry SRAM, indexed by 10-bit destination ID
(`dst_xpu[9:0]` in ESUN mode; `dst_acc_id[9:0]` in UALink mode).
Each entry: 9-bit physical port number (0–287 system-wide; 0–71 local).
Populated by Caliptra management RISC-V at boot; runtime-updatable via VC7.

### 4.5 Common Cell Header (8 bytes)

![Cell Header Format](diagrams/05_cell_header_format.svg)


Both protocol parsers produce a unified 8-byte cell header prepended to each
128B cell payload. All downstream logic (VOQs, schedulers, crossbar, credit
managers, egress) operates exclusively on this header.

```
Bit  63      55 54    52 51 50    47 46 45  44 43     35 34           19 18      7 6    0
  +---------+--------+---+--------+---+------+---------+---------------+---------+-------+
  | dst_port|  vc    |sop|cell_seq|eop|  ord | src_port|   pkt_seq     | pad_len | rsvd  |
  | [9 bits]|[3 bits]|   |[4 bits]|   |[2b]  | [9 bits]|  [16 bits]    |[12 bits]|[7 bits]|
  +---------+--------+---+--------+---+------+---------+---------------+---------+-------+
```

| Field | Bits | Width | Description |
|---|---|---|---|
| dst_port | [63:55] | 9 | Destination port (0–287 system-wide). From forwarding table. |
| vc | [54:52] | 3 | Virtual channel (0–7). From protocol header. |
| sop | [51] | 1 | Start-of-packet; set on first cell of a packet or TL flit. |
| cell_seq | [50:47] | 4 | Cell sequence within packet (0–15). Multi-cell reassembly. |
| eop | [46] | 1 | End-of-packet; set on last cell of a packet or TL flit. |
| ord | [45:44] | 2 | Ordering mode: 00=strict, 01=relaxed, 10=unordered. |
| src_port | [43:35] | 9 | Source port (0–287). For credit return routing. |
| pkt_seq | [34:19] | 16 | Packet sequence. ESUN: zero-extended from 9-bit AFH seq. UALink: 16-bit TL seq. Transparent; switch never modifies. |
| pad_len | [18:7] | 12 | Padding bytes in last cell (0–127). Meaningful only when eop=1. |
| reserved | [6:0] | 7 | Reserved; zero on egress. |

**Key invariants:**
- `pkt_seq` enters at ingress and exits at egress bit-identical. The switch
  never generates, modifies, or consumes it.
- All cells of a multi-cell packet share identical `dst_port`, `vc`,
  `src_port`, `pkt_seq`, and `ord`. They are pinned to the same Core.
- A single-cell packet (e.g., 128B ESUN or single TL flit): `sop=1`, `eop=1`,
  `cell_seq=0`.

---

## 5. Cell Segmentation Engine

One instance per ingress port. Segments protocol payloads into 128B cells
and prepends the 8B cell header.

### 5.1 ESUN Cellification

| Payload size | Cell count | Padding |
|---|---|---|
| 64B | 1 | 64B |
| 128B | 1 | 0 |
| 256B | 2 | 0 |
| 512B | 4 | 0 |
| 1024B | 8 | 0 |

### 5.2 UALink Cellification

| Source | Cell count | Notes |
|---|---|---|
| Single TL flit (64B), unique dst | 1 | 64B pad |
| Two TL flits (2×64B), same (dst, vc) | 1 | Packed; 0 pad |
| DL flit (10 × 64B TL flits), 5 pairs with same dst | 5 | Optimal packing |
| DL flit (10 × 64B TL flits), all unique dst | 10 | Worst case; 1 cell/flit |

**Packing rule:** Two consecutive TL flits from the same DL flit are packed
into one 128B cell only when they share the same `(dst_port, vc)`. Packing
is opportunistic (one-pass, no lookahead). When packing occurs, the cell
header reflects the first flit's `sop` and the second flit's `eop` markers,
with both `pkt_seq` fields concatenated in the 32B data region per flit layout.

**Performance note:** This switch is optimized for 128B and larger payloads.
Unpacked single UALink TL flits (1 flit/cell) and 64B ESUN packets each
occupy one full 128B cell at 50% utilization. These cases are fully supported
but are not performance design targets. Throughput claims in Section 13 apply
to 128B+ effective payload sizes.

---

## 6. Ingress VOQ Arrays

![VOQ Organization](diagrams/03_voq_organization.svg)

### 6.1 Organization

Each IO die maintains a single VOQ array indexed by destination group and
virtual channel:

**VOQ[dst_group][vc]** — 4 groups × 8 VCs = 32 queues per IO die

| dst_group | Description |
|---|---|
| 0 (local) | Same IO die; cells bypass UCIe and Core chiplets |
| 1 | Remote IO_1 (via Core chiplets) |
| 2 | Remote IO_2 (via Core chiplets) |
| 3 | Remote IO_3 (via Core chiplets) |

The `dst_group` is determined from `dst_port[8:7]` (2 upper bits of the
9-bit port number identify which IO die owns the destination port).

**SRAM:** 32 MB total, 1 MB per queue = 8,192 cells per queue (128B cells).

### 6.2 Scheduling

Cells are admitted to the VOQ upon passing both L1 and L2 credit checks
(Section 7). Cells are drained from VOQs by the iSLIP scheduler that governs
the UCIe links to Core chiplets (for remote dst_groups) or the local crossbar
(for dst_group=local).

iSLIP scheduler parameters:
- 4 input VOQ groups × 2 UCIe links (one per Core): 4 iterations per cycle
- Grant: 16 cells per cycle per UCIe link (1.0 GHz × 16 cells × 128B = 16.384 Tbps)
- VC7 strict priority: scheduler always checks VC7 queues before VC0–6

---

## 7. CBFC Credit Management

![CBFC Credit Flow](diagrams/04_cbfc_credit_flow.svg)

### 7.1 Two-Level Credit Scheme

#### Level 1 — Per-(dst_group, vc) Fabric Credits

Controls IO→Core flow. Prevents internal fabric overcommitment.

| Parameter | Value |
|---|---|
| Counters | 4 dst_groups × 8 VCs = 32 per IO die |
| Unit | 1 credit = 1 cell (128B) |
| Default depth | 256 credits per (dst_group, vc) |
| Range | Programmable 64–1024 |
| Decrement | On cell transfer to Core chiplet via UCIe |
| Increment | On cell dequeue at destination IO die egress |

#### Level 2 — Per-Destination-Port Credits

Controls admission at switch boundary. Prevents any single hot port from
consuming unbounded fabric resources.

| Parameter | Value |
|---|---|
| Counters | 288 per IO die (one per system port, 0–287) |
| Unit | 1 credit = 1 cell (128B) |
| Default depth | 64 credits per port |
| Range | Programmable 32–256 |
| Decrement | On cell admission to switch (before VOQ enqueue) |
| Increment | On cell exit from egress port |
| On exhaustion | Cell rejected at ingress; CBFC backpressure to source |

**Sizing rationale:** Pipeline RTT ≈ 160 ns. At 400G, BDP = 160 ns /
2.56 ns/cell ≈ 63 cells. 64 credits per port sustains line rate. Under N:1
incast, limits total in-fabric cells for the victim port to 64.

**VC7 guaranteed budget:** VC7 management traffic has a 4-cell guaranteed
buffer allocation per dst_group per IO die (= 4 × 4 = 16 cells = 2 KB
reserved headroom). VC7 is served at strict priority and cannot be blocked
by data plane congestion.

### 7.2 CBFC Wire Encoding (Credit Return)

Credit returns are signaled via **ordered sets injected into the 64B/66B
stream** in accordance with SUE 1.0, consistent with the existing PFC
ordered-set mechanism (IEEE 802.3-2022 §76). Each credit return ordered set
carries:

- VC index (3 bits)
- Credit count (8 bits; up to 255 credits returned per ordered set)
- Direction (L1 fabric credit vs. L2 per-port credit, 1 bit)

Ordered sets are inserted by the egress MAC block at the point of cell
dequeue. In UALink mode, the same ordered-set mechanism is used for internal
credit returns between the IO die and connected XPUs; this is a switch
implementation choice and does not conflict with the UALink TL-level credit
mechanism (which is endpoint-to-endpoint and passed transparently as payload).

**Encoding constants:** [TBD — align with SUE 1.0 §X.Y ordered-set
definition upon obtaining OCP member access to the specification PDF].

---

## 8. LLR Replay Buffer

Per egress port (72 instances per IO die).

| Parameter | Value |
|---|---|
| Depth | **256 cells** (32 KB) per port |
| Cell size | 128 bytes |
| SRAM per port | 32 KB |
| SRAM total (72 ports) | ~2.25 MB (allocation: 12 MB — see Section 12) |
| Error detection | CRC per cell (verified at peer MAC before delivery) |
| Acknowledgment | Per-cell or per-group ACK from peer on successful receipt |
| On error | Replay from last good ACK position; port is not stalled during replay (new cells continue if buffer not full) |
| Shared mode | Same LLR mechanism used for both ESUN and UALink modes |

**Sizing rationale:** At 400G full line rate, BDP = 640 ns RTT × 400 Gbps /
8 bits per byte = 32 KB = 256 cells. 256 cells guarantees full coverage of
the pipeline round-trip even under sustained 400G transmission before the
first ACK returns. The prior 128-cell allocation (16 KB) was insufficient
at 400G; this corrected allocation supersedes the original 6 MB LLR budget
in predecessor specs.

---

## 9. Local Switching (72×72 Crossbar)

When source and destination ports both reside on the same IO die
(`dst_group = 0`), cells bypass UCIe and Core chiplets entirely.

| Parameter | Value |
|---|---|
| Crossbar size | 72 × 72 (ports) at cell granularity |
| Cell granularity | 1 cell (128B) per crossbar slot |
| Scheduling | iSLIP (matching ingress local-VOQ to egress port) |
| Latency | ~80 ns (parse + local switch + egress) |
| Core load reduction | ~25% under uniform traffic (statistical) |
| CBFC | Local credit scheme mirrors remote; CBFC backpressure from egress into local VOQ |

---

## 10. Egress Path

### 10.1 Egress Receive and Reassembly

Cells arrive at the IO die egress from:
- UCIe PHY (remote traffic from Core chiplets), or
- Local crossbar (intra-IO-die traffic)

Each cell is tagged with its destination port in `dst_port[8:0]` (local port
0–71). The egress reassembly engine collects cells belonging to the same
packet using `{src_port, pkt_seq, vc, sop, eop, cell_seq}` markers.

Reassembly holds cells in the 2 MB egress reassembly SRAM until:
- All cells of the packet have arrived (sop→eop), and
- Egress CBFC credit is available for the destination link.

### 10.2 Protocol Reframing

On reassembly completion, the internal cell header is stripped and the
payload is reframed:

**ESUN mode:** Reconstruct AFH-G2 frame from cell header fields.
Write `dst_xpu`, `src_xpu`, `vc`, `tc`, `seq` (from `pkt_seq[8:0]`)
back into AFH-G2. Apply Ethernet FCS. Hand to MAC for transmission.

**UALink mode:** Reconstruct TL flit (or packed TL flit pair) from cell
payload. Pack up to 10 TL flits into a DL flit. Compute DL CRC. Hand to
MAC for 64B/66B encoding and SerDes transmission.

### 10.3 Egress CBFC Enforcement

The egress enforcer holds a reassembled frame/flit until sufficient downstream
CBFC credits are available. Credit availability is checked per-VC.

The LLR replay buffer sits between the egress enforcer and the MAC: frames
are buffered post-CBFC-gate and are retransmitted upon MAC CRC error
notification from the far end.

### 10.4 Telemetry Injection (VC6)

Switch-generated telemetry packets are injected at the egress path of the
local IO die, after the VC6 scheduling arbiter, and do not consume ingress
VOQ or credit resources. Telemetry injection is rate-limited:

- Default: ≤ 100 Mbps per IO die (programmable)
- On VC6 egress queue full: telemetry packet silently dropped
  (best-effort; next interval carries updated state)
- Endpoint VC6 packets transiting through the switch are never preempted
  by local telemetry injection

---

## 11. Virtual Channels

| VC | Purpose | Scheduling Priority |
|---|---|---|
| VC0 | Bulk data (collectives, tensor transfers) | Normal |
| VC1 | Bulk data (second traffic class) | Normal |
| VC2 | KV-cache transfers | Normal |
| VC3 | Atomic operations (RL reward updates) | Normal |
| VC4 | Reserved / future | Normal |
| VC5 | Reserved / future | Normal |
| VC6 | Control plane (telemetry, buffer occupancy) | Elevated |
| VC7 | Management (Caliptra, link control, FW config) | Highest (strict priority) |

### 11.1 Deadlock Freedom

The IO die switching path is deadlock-free by construction. Deadlock requires
a circular resource dependency. Every cell's resource chain is strictly linear:

```
ingress port → VOQ[dst_group][vc] → UCIe → Core B_in → crossbar
  → B_out → UCIe → egress reassembly → egress port
```

Each cell holds exactly one resource and waits for exactly one downstream
resource. No cell holds a downstream resource while waiting for an upstream
one. No recirculation. The dependency graph is a DAG with no cycles.

Per-VC buffer and credit isolation eliminates all cross-VC dependencies.

---

## 12. SRAM Allocation

| Block | SRAM | Notes |
|---|---|---|
| Ingress VOQ arrays | 32 MB | 32 queues × 1 MB |
| LLR replay buffers | 12 MB | 72 ports × 32 KB (256 cells); rounded to 12 MB block for alignment |
| Egress reassembly | 2 MB | 72 ports; holds partial multi-cell packets |
| **Total per IO die** | **46 MB** | |

---

## 13. Power Budget (Preliminary)

| Block | Power | Notes |
|---|---|---|
| DW 224G SerDes PHY × 144 | ~60 W | Full-duplex; TX+RX per lane at N5 |
| DW MAC+PCS+FEC × 72 | ~12 W | 0.17 W per 400G instance at N5 |
| DW UCIe PHY × 16 modules | ~8.2 W | IO-die side only; 0.25 pJ/bit |
| DW UCIe Controller × 2 | ~1 W | Digital only |
| Protocol Parser | ~3 W | Hardened 72-port parallel block |
| Cell Segmentation Engine × 72 | ~2 W | Combinational path-heavy |
| Ingress VOQ + iSLIP | ~8 W | SRAM-heavy; 32 MB at 1.0 GHz |
| CBFC Credit Manager | ~1 W | 320 counters + ordered-set gen |
| LLR Replay Buffer × 72 | ~5 W | 12 MB SRAM; sparse access |
| 72×72 Local Crossbar | ~4 W | Cell-granularity fabric |
| Egress Reassembly × 72 | ~3 W | 2 MB SRAM + reframing logic |
| Caliptra RoT | ~0.5 W | RISC-V, low activity |
| Clocking, PDN, misc | ~2 W | PLLs, clock distribution |
| **Total (per IO die)** | **~110–120 W** | |

Four IO dies: ~440–480 W aggregate (preliminary; before sign-off).

---

## 14. Clocking Architecture

| Domain | Frequency | Location | CDC Boundary |
|---|---|---|---|
| SerDes lane clock | 224 Gbps (analog, per lane) | IO die PHY | SerDes ↔ MAC (Synopsys DW MAC handles CDC) |
| IO die core | 1.0 GHz | IO die digital | MAC ↔ core (async FIFO in DW MAC IP) |
| UCIe forwarded clock | Per UCIe 2.0 spec | IO ↔ Core boundary | UCIe PHY handles CDC internally |
| Caliptra / RISC-V | 500 MHz | IO_0 die (primary host) | Sideband bus to other chiplets |

**CDC strategy:** All clock domain crossings occur at IP block boundaries
(DW SerDes, DW MAC, DW UCIe PHY) where Synopsys handles synchronization.
Custom RTL operates within a single 1.0 GHz domain per IO die. No custom
CDC logic is required in the datapath.

The IO and Core dies may share a 1.0 GHz PLL source distributed through
the package, with per-die clock trees. Alternatively, each die runs an
independent PLL with UCIe's forwarded clock managing the mesochronous
relationship. The UCIe spec supports both; the choice is package-level.

---

## 15. UCIe Interface

![UCIe Topology](diagrams/06_ucie_topology.svg)

See [specs/synopsys_ip_reference.md](specs/synopsys_ip_reference.md) §3–4 for
UCIe PHY and Controller IP details. Key IO-die–level parameters:

| Parameter | Value |
|---|---|
| Links per IO die | 2 (one to Core_0, one to Core_1) |
| Modules per link | 8 (at 32 GT/s UCIe 2.0) |
| Bandwidth per link | 8 × 64 lanes × 32 GT/s = 16.384 Tbps |
| Protocol | UCIe Streaming (lowest latency; no PCIe/CXL framing) |
| Packaging | CoWoS-L LSI bridge at each IO↔Core boundary |
| Bump pitch | 45 µm |
| Upgrade path | UCIe 3.0 (64 GT/s) halves module count to 4/link; same bandwidth; firmware-enable only |

UCIe link training and management are handled by the DW UCIe Controller.
The IO die's Cell DMA / VOQ drain logic connects to the controller via the
FDI (Flit Data Interface) using a 512-bit bus at cell rate.

---

## 16. Caliptra RoT and Management

The Caliptra RISC-V Root of Trust subsystem is instantiated in IO die 0
(IO_0) of the four-die system. All IO and Core dies expose a sideband
management port to Caliptra IO_0 via an out-of-band control bus.

**Caliptra functions:**
- Secure boot (firmware authentication for all six dies)
- Forwarding table population and runtime updates
- Per-(link, VC) credit depth reconfiguration
- Telemetry collection command scheduling
- UCIe link training coordination across dies
- Error reporting and fault isolation
- VC7 traffic injection and receipt (management packets)
- UALink Manageability 1.0 adapter interface (see Section 17)

**VC7 path:** Management packets from Caliptra enter the switch via VC7
ingress on the IO_0 local port. The VC7 strict-priority scheduler ensures
management packets are never blocked by data plane congestion. VC7 packets
to remote endpoints traverse the full switch pipeline at highest priority.

---

## 17. Management Plane Interface

### 17.1 Internal Management (VC7 / Caliptra)

Internal management uses VC7 as described in Section 16. All runtime-
configurable parameters (Section 18) are accessible via VC7 register writes
to the IO die's management register file.

### 17.2 UALink Manageability 1.0 Adapter

UALink Manageability 1.0 (April 2026) defines standardized management via
gNMI, YANG data models, SAI APIs, and Redfish for UALink switch devices.
The IO die exposes a Management Plane Adapter (MPA) block that translates
between the UALink management interface and internal Caliptra VC7 commands.

**MPA northbound interface (external):**
- gNMI over gRPC (management Ethernet port on package; out-of-band)
- YANG models: UALink Switch YANG (defined in Manageability 1.0)
- SAI API surface: port enable/disable, forwarding table CRUD, credit config,
  buffer occupancy query, fault reporting

**MPA southbound interface (to Caliptra):**
- Translates gNMI Set/Get/Subscribe to VC7 management packets
- Maps UALink SAI objects to IO die register file entries (Section 18)
- Redfish firmware update API → Caliptra secure firmware download flow

**Scope:** The MPA block is a stateless protocol translator. It does not
implement or modify the management policy — all state lives in the IO die
register file, accessed via VC7 by Caliptra. The MPA is only active in
UALink deployment mode; in ESUN mode, management uses a proprietary
out-of-band protocol (specification TBD by system integrator).

---

## 18. Programmability

### 18.1 Static (set at power-on; require chiplet reset to change)

- Protocol mode: ESUN / UALink
- Port speed: 400G (2×224G) or 200G (1×224G, higher port count mode)
- UCIe speed: 32 GT/s (v1.0) or 64 GT/s (v2.0 PHY upgrade, firmware-enable)
- AFH EtherType constant (ESUN mode)
- UALink VC mapping table (16 entries)

### 18.2 Runtime-Configurable

- Per-(link, VC) L1 fabric credit depth (64–1024)
- Per-port L2 credit depth (32–256)
- Buffer occupancy reporting interval (default 1 µs)
- Congestion flag threshold (L2 credits remaining before flagging)
- VC6 telemetry rate limit (default 100 Mbps per IO die)
- Forwarding table entries (1024 entries, host-managed via VC7)
- UALink VC 8–15 drop policy (drop vs. remap per entry)

---

## 19. Ordering Model

### 19.1 Single-IO-Die Guarantee

For a given (src_port, dst_port, VC), packets are delivered in the order
admitted. VOQs are strict FIFO per (dst_group, vc). No ordering guarantee
exists across VCs by design — VC independence prevents head-of-line blocking.

### 19.2 Intra-Packet Cell Order

All cells of a packet travel the same path (same CoreID for remote traffic)
and are delivered in `cell_seq` order. Egress reassembly verifies `cell_seq`
before reframing. This guarantee is unconditional.

### 19.3 Multi-Switch Ordering

In multi-switch fabrics, the source XPU may spray packets across switches.
Per-VC order is preserved within each switch independently. Reordering across
switches is the destination XPU's responsibility. The switch provides
buffer-occupancy telemetry via VC6 to support adaptive spraying.

### 19.4 Buffer Occupancy Reporting

| Field | Description | Update rate |
|---|---|---|
| `egress_port_occ[port][vc]` | Cells queued at egress for (port, vc) | Periodic (default 1 µs) |
| `voq_occ[dst_group][vc]` | Cells in ingress VOQ for dst_group, vc | Periodic |
| `port_credit_avail[port]` | L2 per-port credits remaining | On-change |
| `congestion_flag[port]` | Port is backpressured (L2 credits < threshold) | On-change |

On-change fields may be piggybacked on normal credit return ordered sets
for lower latency signaling.

---

## 20. Verification Requirements

1. **No buffer overflow:** Under all admissible traffic patterns (uniform,
   incast, bursty), no cell is dropped. CBFC credits must prevent overcommitment.
2. **No deadlock:** Verify all five structural conditions in Section 11.1 hold
   in RTL: single-hop, VOQ isolation, per-VC credit independence,
   deterministic routing, no recirculation.
3. **Bounded tail latency:**
   - Local (intra-IO-die): P99 ≤ 100 ns at 80% load
   - Remote (IO→Core→IO): P99 ≤ 400 ns at 50% load; ≤ 1,000 ns at 80% load
4. **Ordering correctness:**
   a. Intra-packet: cells exit in `cell_seq` order (unconditional)
   b. Single-IO-die: packets between (src_port, dst_port, VC) exit in admission order
   c. `pkt_seq` in protocol header is not modified by switch
   d. Cross-VC: no spurious ordering imposed (VCs are independent)
5. **Telemetry correctness:** Buffer occupancy reports reflect actual state
   within one reporting interval. Congestion flags set/cleared within one
   cycle of threshold crossing.
6. **Credit conservation:** Credits are neither created nor destroyed — sum
   invariant across all L1 and L2 credit pools.
7. **LLR correctness:** No silent data corruption. All bit errors detected
   and replayed. 256-cell buffer covers full 400G BDP RTT.
8. **VC7 delivery under load:** VC7 management packets delivered within
   10 µs under 100% data plane load on all other VCs.
9. **CBFC ordered-set integrity:** Credit return ordered sets are injected
   without corrupting the 64B/66B stream alignment.
10. **Protocol isolation:** In ESUN mode, UALink-formatted frames are dropped
    cleanly (no parser hang). In UALink mode, AFH-G2 frames are dropped cleanly.

---

## 21. Related Documents

| Document | Description |
|---|---|
| [specs/synopsys_ip_reference.md](specs/synopsys_ip_reference.md) | Synopsys DesignWare IP blocks for this IO die |
| [specs/custom_rtl_spec.md](specs/custom_rtl_spec.md) | Custom RTL block microarchitecture detail |
| [specs/gap_analysis.md](specs/gap_analysis.md) | Gap analysis vs. ESUN/SUE 1.0 and UALink 2.0 |
| [specs/esun_sue_reference.md](specs/esun_sue_reference.md) | ESUN/SUE protocol reference |
| [specs/ualink_reference.md](specs/ualink_reference.md) | UALink protocol reference |

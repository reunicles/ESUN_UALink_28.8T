# IO Chiplet Spec Gap Analysis
## vs. ESUN/SUE 1.0 and UALink 2.0

**Date:** June 2026  
**Scope:** io_chiplet_spec.md v1.0 vs. SUE 1.0 (OCP, Sept 2025), ESUN Network Operator
Requirements 1.0, and UALink 2.0 (April 2026).  
**INC exclusion:** UALink 2.0 in-network compute (INC) features are out of scope.

**Predecessor:** This analysis builds on and supersedes the system-level gap analysis
in [switch_115T/specs/gap_analysis.md]. Items resolved by io_chiplet_spec.md v1.0
are marked RESOLVED. Remaining items and new findings are tracked here.

---

## Legend

| Symbol | Meaning |
|---|---|
| RESOLVED | Previously a gap; addressed in this spec version |
| GAP | Feature or requirement in the standard not covered by this spec |
| PARTIAL | Partially addressed; needs clarification or extension |
| OK | Consistent; no action required |
| NOTE | No spec change needed; informational awareness |

---

## Part 1: ESUN / SUE 1.0

### 1.1 AFH 12B Variant — GAP (deferred)

**Standard:** SUE 1.0 defines a 12B AFH extended variant for multi-hop / security contexts.  
**This spec (§4.2):** Explicitly unsupported. Parser drops 12B AFH frames with
`esun_12b_drop[port]` counter; no parser hang.  
**Status:** GAP — documented as unsupported in v1.0; v2.0 candidate.  
**Action for v2.0:** Add second static parse mode for 12B AFH. Evaluate whether 12B AFH
adds routing fields that require cell header changes (currently all 7 reserved bits in
cell header are available for extension).

---

### 1.2 PDU Size 2048B–4096B — PARTIAL

**Standard:** SUE 1.0 supports PDUs up to 4096B via transaction packing.  
**This spec (§4.2):** Maximum PDU size 1024B (8 cells). The 4-bit `cell_seq` supports
up to 16 cells = 2048B without header change; parser enforces 1024B cap.  
**PDU > 2048B:** Requires extending `cell_seq` from 4 to 5 bits (1 reserved bit).  
**Status:** PARTIAL — 2048B accessible without header change in v2.0; 4096B needs
`cell_seq` extension.  
**Action for v2.0:** Extend `cell_seq` to 5 bits, consuming 1 reserved bit from
cell header `reserved[6:0]`. Update parser, cellifier, and reassembly to handle
cell_seq 0–31.

---

### 1.3 EtherType / AFH-G2 Frame Delimiter — GAP (open)

**Standard:** SUE 1.0 specifies a 2-byte EtherType (or preamble marker) to identify
AFH-G2 frames.  
**This spec (§4.2, §1.4):** Parser uses `ESUN_ETHERTYPE` register whose value is
`[TBD — from SUE 1.0 §X.Y; requires OCP member download]`.  
**Status:** GAP — **must be resolved before tapeout.** Parser is non-functional without
the correct constant.  
**Action:** Obtain SUE 1.0 spec PDF (OCP member access). Extract EtherType value.
Write to `ESUN_ETHERTYPE` register default in RTL. Add to custom_rtl_spec.md §1.2
Stage 1 constants.

---

### 1.4 CBFC Wire Mechanism — RESOLVED

**Previous status:** PARTIAL — credit return mechanism described but wire encoding
not specified.  
**This spec (§7.2, custom_rtl_spec.md §4.3):** Fully specified. Credit returns use
ordered sets injected into the 64B/66B stream, carrying VC index (3 bits), credit
count (8 bits), credit type (1 bit), and destination port (9 bits for L2 credits).
Ordered sets are batched in ≤8-return windows at ≤1 µs flush interval.  
**Remaining open item:** The `CBFC_OS_MARKER` constant (ordered-set byte 0 per
SUE 1.0 §[TBD]) must be confirmed from the spec PDF. Marked as `[TBD]` in
custom_rtl_spec.md §4.3.

---

### 1.5 LLR Replay Buffer Sizing at 400G — RESOLVED

**Previous status:** PARTIAL — 128-cell buffer insufficient for 400G BDP.  
**This spec (§8, custom_rtl_spec.md §5):** LLR buffer increased to **256 cells
(32 KB) per egress port**. BDP at 400G = 640 ns × 400 Gbps / 8 = 32 KB = 256 cells.
Buffer is correctly sized for 400G BDP coverage.  
**SRAM impact:** Total SRAM per IO die increased from 40 MB to 46 MB
(LLR allocation: 12 MB, up from 6 MB). Overall IO die SRAM budget is 46 MB.

---

### 1.6 SUE-T Transport Sub-Layer — NOTE

**Standard:** SUE-T adds end-to-end reliability, scheduling, and transaction packing
as an endpoint function.  
**This spec:** Switch passes SUE-T PDU as opaque payload. No switch-level change
required until SUE-T defines switch-observable fields.  
**Action:** Monitor SUE-T finalization. No spec change at this time.

---

### 1.7 Bandwidth Efficiency at 128B — OK

SUE reports 81–91% efficiency. This spec's 128B cell (8B header + 128B payload =
128/136 = 94% cell utilization; wire-level overhead reduces this, consistent with
SUE's numbers). No inconsistency.

---

## Part 2: UALink 2.0

### 2.1 UALink Manageability 1.0 — RESOLVED

**Previous status:** GAP — no gNMI/YANG/SAI/Redfish interface defined.  
**This spec (§17.2, custom_rtl_spec.md §8):** Management Plane Adapter (MPA) block
specified. Northbound: gNMI/YANG/Redfish over management Ethernet port (out-of-band).
Southbound: translates to Caliptra VC7 commands. SAI API surfaces mapped to IO die
register file.  
**Remaining:** MPA RTL design and YANG model authoring are not in scope of this
microarchitecture spec; they are tracked as separate work items.  
**Status:** Spec gap resolved; RTL implementation pending.

---

### 2.2 UALink Chiplet 1.01 (UCIe 3.0 Compliance) — PARTIAL

**Standard:** UALink Chiplet 1.01 requires UCIe 3.0 compliance.  
**This spec (§15):** UCIe 2.0 at 32 GT/s; PHY analog front-end supports 64 GT/s
(UCIe 3.0) via firmware enable.  
**Status:** PARTIAL — hardware compliant; full Chiplet 1.01 bump-map and protocol
validation requires comparing our UCIe-A implementation against Chiplet 1.01 signaling
and discovery requirements.  
**Action:** Obtain UALink Chiplet 1.01 (via Consortium registration). Verify UCIe-A
bump map (8 modules × 64 lanes × 45 µm pitch per link) and UCIe controller protocol
stack against Chiplet 1.01 annex requirements.

---

### 2.3 UALink 128G DL/PL Option — NOTE

**Standard:** UALink 128G DL/PL 1.0 (April 2026) defines a lower-bandwidth option.  
**This spec:** 400G ports only (2 × 224G lanes). 128G endpoints not natively supported.  
**Accommodation path:** 200G port mode (1 × 224G SerDes per port, configured via
`PORT_SPEED` register) covers 128G UALink endpoints with margin. Not a v1.0 requirement.  
**Action:** Confirm whether target market requires 128G support. If yes, add to v2.0.

---

### 2.4 DL/PL Spec Version Targeting — RESOLVED

**Previous status:** PARTIAL — spec did not identify which UALink DL/PL version is targeted.  
**This spec (§4.3):** Explicitly targets **UALink 200G Data Link and Physical Layers 2.0**
(640B DL flit, 10 × 64B TL flits). Future DL/PL changes require parser re-evaluation.  
**Status:** RESOLVED.

---

### 2.5 VC Mapping — VC 8–15 Behavior — RESOLVED

**Previous status:** PARTIAL — VC 8–15 with no mapping entry was undefined behavior.  
**This spec (§4.3, custom_rtl_spec.md §1.3):** UALink VCs 8–15 with no mapping table
entry are dropped at ingress with a `ualink_vc_drop[vc]` counter increment per port.
Default mapping: VCs 8–15 map to DROP_SENTINEL. Mapping table can be reprogrammed to
assign VCs 8–15 to internal VCs 0–7.  
**Status:** RESOLVED.

---

### 2.6 Transaction Size 256B — OK

UALink 256B write transactions are split into multiple 64B TL flits before the switch.
Switch sees only 64B flits regardless of transaction size. No gap.

---

### 2.7 UALink 2.0 Ordering Model Alignment — OK

UALink 2.0 maintains same ordering as 1.0. This spec's `ord` field and completion
unordering are consistent. No gap.

---

### 2.8 224G SerDes vs. IEEE P802.3dj Terminology — RESOLVED

**Previous status:** PARTIAL — terminology could cause confusion.  
**This spec (§4.3):** Explicit note added: "224G SerDes" = 224 Gbps raw signaling
rate (IEEE 802.3ck / OIF CEI-112G-VSR), delivering ~200 Gbps net = UALink's P802.3dj
"200G/lane". No silicon difference.  
**Status:** RESOLVED.

---

### 2.9 UALink INC Opcodes — NOTE (new finding)

**Standard:** UALink 2.0 adds in-network compute (INC) opcodes. Our switch treats all
opcodes as opaque routing fields.  
**Risk:** If an INC-enabled XPU sends INC opcodes expecting switch-level processing,
the switch will forward them transparently to the destination port. This is only a
problem if INC requires switch intervention (e.g., opcode-directed local computation).  
**Assessment:** INC is explicitly out of project scope. INC opcodes received are
forwarded as normal TL flits.  
**Action:** Add a note in the IO die deployment guide: "UALink 2.0 INC opcodes are
forwarded transparently; no INC processing is performed. Do not attach INC-requiring
workloads to this switch fabric without explicit INC chiplet support."

---

## Summary Table

| # | Area | Severity | Protocol | Status |
|---|---|---|---|---|
| 1.1 | AFH 12B variant | Medium | ESUN/SUE | GAP — document unsupported; v2.0 candidate |
| 1.2 | PDU max 2048B / 4KB | Low–Med | ESUN/SUE | PARTIAL — 2048B w/o header change; 4KB needs cell_seq extension |
| **1.3** | **EtherType value unspecified** | **High** | **ESUN/SUE** | **GAP — must resolve before tapeout** |
| 1.4 | CBFC wire encoding | Medium | ESUN/SUE | RESOLVED (ordered-set format specified; marker constant TBD) |
| 1.5 | LLR buffer undersized | High | ESUN/SUE | RESOLVED (256 cells; 12 MB allocation) |
| 1.6 | SUE-T sub-layer | Low | ESUN/SUE | NOTE — endpoint function; no change needed |
| 2.1 | UALink Manageability (gNMI/YANG) | High | UALink | RESOLVED (MPA specified; RTL pending) |
| 2.2 | UCIe 3.0 / Chiplet 1.01 | Medium | UALink | PARTIAL — verify bump map + protocol vs. Chiplet 1.01 |
| 2.3 | 128G UALink option | Low | UALink | NOTE — 200G port mode covers if needed |
| 2.4 | DL/PL spec version | Low | UALink | RESOLVED |
| 2.5 | VC 8–15 drop behavior | Medium | UALink | RESOLVED |
| 2.6 | 256B transaction size | None | UALink | OK |
| 2.7 | Ordering model | None | UALink | OK |
| 2.8 | 224G SerDes / P802.3dj naming | Low | UALink | RESOLVED |
| 2.9 | INC opcodes passthrough | Low | UALink | NOTE — out of scope; deployment note needed |

---

## Priority Actions

**Must resolve before tapeout:**
1. **1.3** — Obtain AFH-G2 EtherType from OCP SUE 1.0 spec PDF. Hard-code in
   `ESUN_ETHERTYPE` register default in RTL; update custom_rtl_spec.md §1.2.
   Also resolve `CBFC_OS_MARKER` constant (tied to same document).

**Should resolve before first silicon:**
2. **2.2** — Obtain UALink Chiplet 1.01 spec (Consortium registration).
   Verify UCIe-A bump map (8 modules × 45 µm × 64 lanes per link) against
   Chiplet 1.01 signaling and module discovery requirements.

**Deferred to v2.0:**
3. **1.1** — 12B AFH parser support
4. **1.2** — 4096B PDU support (5-bit `cell_seq` extension)

**No action (tracked for awareness):**
5. **1.6** — SUE-T sub-layer (monitor finalization)
6. **2.3** — 128G UALink option (assess market need)
7. **2.9** — INC opcode deployment note (add to integration guide)

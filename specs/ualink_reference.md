# UALink Protocol Reference

**As of:** June 2026  
**Primary standard body:** UALink Consortium  
**Full specs (free download after registration):** https://ualinkconsortium.org/specification/

---

## Specification Versions

| Document | Version | Released | Status |
|---|---|---|---|
| UALink Common Specification | 1.0 | 2025-04 | Final |
| UALink 200G 1.0 (full DL/PL/TL/PL) | 1.0 | 2025-04 | Final |
| UALink 128G Data Link and Physical Layers | 1.0 | 2026-04 | Final |
| **UALink Common Specification** | **2.0** | **2026-04** | **Final** |
| **UALink 200G Data Link and Physical Layers** | **2.0** | **2026-04** | **Final** |
| UALink Chiplet Specification | 1.01 | 2026-04 | Final |
| UALink Manageability Specification | 1.0 | 2026-04 | Final |

**UALink 2.0** (April 2026) is the latest release. Full silicon availability expected H2 2026; product deployment 2027. v3.0 expected ~April 2027 for performance parity with competing proprietary fabrics.

---

## Protocol Stack

```
+-----------------------------+
|  UPLI (UALink Protocol      |  Memory semantics: load/store/atomic
|  Level Interface)           |
+-----------------------------+
|  Transaction Layer (TL)     |  64B TL flits, credit management, packing/unpacking
+-----------------------------+
|  Data Link Layer (DL)       |  640B DL flits (10 × TL flits), CRC, LLR
+-----------------------------+
|  Physical Layer (PL)        |  200G/lane, 64B/66B + KP4 FEC, IEEE 802.3dj-based
+-----------------------------+
```

---

## Transaction Layer (TL) Flit — 64 Bytes

Each TL flit is 64 bytes split into two 32-byte half-flits:

```
Bytes 0–31:  Control half-flit (header + routing fields)
Bytes 32–63: Data half-flit (payload, present if data-carrying)
```

### Known TL Flit Header Fields

| Field | Width (approx.) | Description |
|---|---|---|
| opcode | 8 bits | Operation: read, write, atomic, completion, vendor-defined |
| flags | 8 bits | Ordering, poison, security |
| vc | 4 bits | Virtual channel (0–15) |
| tag | 12 bits | Per-port transaction tag for request/completion matching |
| dst_acc_id | 10 bits | Destination accelerator ID (0–1023) |
| src_acc_id | 10 bits | Source accelerator ID |
| address | 57 bits | Physical address in destination accelerator memory space |
| seq | 16 bits | Per-(src, dst, VC) sequence number |
| length | 8 bits | Payload length in 64B units |

Note: Field widths are derived from the publicly available UALink 1.0 evaluation copy and white papers. Verify exact bit positions against the full specification PDF.

---

## Data Link Layer (DL) Flit — 640 Bytes

```
+--------------------------------------------------------+
| DL Header | TL flit 0 | TL flit 1 | ... | TL flit 9 | DL CRC |
| (varies)  |   64B     |   64B     |     |   64B     |        |
+--------------------------------------------------------+
               640B payload = 10 × 64B TL flits
```

- DL receives up to 10 TL flits, adds CRC + header
- Physical layer maps this to a **680-byte RS FEC codeword**
- DL implements link-level retransmission for lost/corrupted frames
- CRC is stripped at MAC; TL flits arrive CRC-clean at the switch parser

---

## Physical Layer

| Parameter | Value |
|---|---|
| Per-lane speed | 200 Gbps |
| Line encoding | 64B/66B |
| FEC | KP4 (Reed-Solomon) |
| IEEE base | P802.3dj (draft, now progressing to standard) |
| Port configurations | x1 (200G), x2 (400G), x4 (800G) |
| Max bandwidth per station | 800 Gbps (4 lanes) in v1.0 |

---

## Addressing and Scale

| Parameter | v1.0 | v2.0 |
|---|---|---|
| Max accelerators per pod | 1,024 | 1,024 (potential 4,096 future) |
| Address space | 57-bit physical (vendor-defined) | Same |
| dst_acc_id width | 10 bits (0–1023) | Same |
| Routing | Source/destination-based | Same |

---

## Virtual Channels

UALink defines up to 16 VCs (4-bit vc field in TL flit). Our switch maps UALink vc[3:0] → internal vc[2:0] via a programmable 16-to-8 mapping table.

| VC use | Notes |
|---|---|
| Read requests | Strict order per (src, dst, VC) |
| Write requests | Strict order per (src, dst, VC) |
| Completions | Unordered per spec |
| Atomics | Strict order |

Exact VC assignment is workload/deployment defined.

---

## Flow Control

- **Credit-based flow control:** Per-port, per-virtual-channel end-to-end credits between accelerator pairs
- **Link-level retry (LLR):** In DL layer; replay buffer per link; CRC-triggered retransmit
- No CBFC (credit-based Ethernet flow control) — UALink uses its own credit mechanism, not PFC/CBFC as in ESUN/SUE

---

## UALink 2.0 Changes vs. 1.0

| Feature | v1.0 | v2.0 |
|---|---|---|
| In-network compute | Not supported | Added (reduces GPU-to-GPU messages for collective scheduling) |
| DL/PL spec structure | Monolithic Common spec | Separated DL/PL spec for faster updates at new speeds |
| 128G DL/PL | Not defined | New spec delivered |
| 200G DL/PL | Part of Common spec | Separate 200G DL/PL 2.0 spec |
| Chiplet integration | Not defined | Chiplet 1.01 spec (UCIe 3.0 compliant) |
| Manageability | Not defined | Manageability 1.0 (gNMI, YANG, SAI, Redfish) |

---

## Transaction Model

- **Two-sided** (request + response, unlike SUE which is one-sided)
- Supports: read, write, atomic memory operations (RMW)
- Transaction sizes: 64B to 256B
- "Split request/response" messaging model: completions are unordered

---

## Latency (from public sources)

| Condition | Measured |
|---|---|
| UALink unloaded round-trip | ~942 ns |
| SUE unloaded round-trip (for comparison) | ~992 ns |

---

## Key Changes vs. Prior Switch Spec Assumptions

| Assumption in switch_spec.md | Latest UALink 2.0 status |
|---|---|
| TL flit = 64B, DL flit = 640B (10 × TL flits) | Confirmed for v1.0 and v2.0 |
| dst_acc_id = 10 bits (0–1023) | Confirmed |
| vc = 4 bits in TL header | Confirmed |
| DL CRC stripped at MAC, TL arrives clean | Confirmed |
| seq = 16 bits | Consistent with public info |
| Switch does not interpret opcode/address/tag/data | Consistent with spec intent |
| UALink vc[3:0] mapped to internal vc[2:0] | Design choice; v2.0 still 4-bit VC field |
| In-network compute | NOT in v1.0 — added in v2.0. Switch design may need to consider INC port/slot in v2.0 environments |

**Action item for v2.0 compatibility:** UALink 2.0 in-network compute (INC) introduces a new opcode class for INC operations. Our switch currently treats opcode as opaque. Verify that INC opcodes do not require switch-level processing in the switch-connected-to-INC-chiplet scenario.

---

## Where to Get the Full Specs

| Document | URL |
|---|---|
| UALink Specification page | https://ualinkconsortium.org/specification/ |
| UALink Consortium homepage | https://ualinkconsortium.org/ |
| UALink 1.0 White Paper (PDF, public) | https://ualinkconsortium.org/wp-content/uploads/2025/04/UALink-1.0-White_Paper_FINAL.pdf |
| UALink 2.0 White Paper (PDF, public) | https://ualinkconsortium.org/wp-content/uploads/2026/01/UALink_White_Paper_Publication_Candidate_FINAL_VERSION.pdf |

Note: Full specification PDFs require free registration at the UALink Consortium website.

---

## Sources

- [UALink Consortium Specification Page](https://ualinkconsortium.org/specification/)
- [The Register: UALink 2.0 spec delivered before v1.0 silicon ships](https://www.theregister.com/on-prem/2026/04/07/ualink-delivers-20-spec-before-v-10-silicon-ships/5228485)
- [HPCwire: UALink Consortium Releases 200G 1.0](https://www.hpcwire.com/off-the-wire/ualink-consortium-releases-the-ultra-accelerator-link-200g-1-0-specification/)
- [Cadence / ChipEstimate: UALink 200G 1.0 Overview](https://www.chipestimate.com/UALink-200G-10-Specification-Overview/Cadence/Technical-Article/2025/07/22)
- [APNIC Blog: Scale-Up Fabrics](https://blog.apnic.net/2025/06/03/scale-up-fabrics/)
- [UALink 1.0 White Paper (PDF)](https://ualinkconsortium.org/wp-content/uploads/2025/04/UALink-1.0-White_Paper_FINAL.pdf)

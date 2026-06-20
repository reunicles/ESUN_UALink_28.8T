# ESUN / SUE Protocol Reference

**As of:** June 2026  
**Primary standard body:** Open Compute Project (OCP)  
**Full specs (registration/download required):** https://www.opencompute.org

---

## Specification Versions

| Document | Version | Released | Status |
|---|---|---|---|
| Scale-Up Ethernet (SUE) | 1.0.0 | 2025-07-16 (submitted) / 2025-09-05 (published) | Final |
| ESUN Network Operator Requirements – Base Specification | 1.0 | 2026 Q1 | Final |
| SUE-T (Scale-Up Ethernet Transport) | In progress | — | Draft/WIP |

**ESUN** (Ethernet for Scale-Up Networking) is the OCP workstream umbrella, launched at OCP Global Summit 2025 (Oct 13, 2025). SUE is the framework specification contributed by Broadcom and ratified by OCP. SUE-T is the transport sub-layer workstream seeded from the same contribution.

---

## Protocol Overview

### SUE Architecture Layers

```
+-----------------------------+
|  Application / Collective   |
+-----------------------------+
|  SUE-T Transport Layer      |  (WIP: reliability, scheduling, load-balance, tx packing)
+-----------------------------+
|  SUE Frame Layer            |  AI Fabric Header (AFH) + payload
+-----------------------------+
|  LLR + CBFC                 |  Link-level retry, credit-based flow control
+-----------------------------+
|  Ethernet PHY (802.3)       |  Existing 400G/800G SerDes
+-----------------------------+
```

### Transaction Model
- **One-sided** memory-semantic model (PUT/GET, not split request/response)
- Variable payload size: 64B minimum, up to 4KB PDU (SUE supports transaction packing)
- Packing multiple transactions into one PDU is a key throughput feature

---

## AI Fabric Header (AFH)

Two AFH variants are defined. Our switch_spec.md uses the 6B form (AFH-G2).

### AFH 6B (Compressed — scale-up optimized)

```
Byte   0       1       2       3       4       5
    +-------+-------+-------+-------+-------+-------+
    | dst_xpu[15:0] | src_xpu[15:0] |TC |VC |Rsvd/Seq|
    +-------+-------+-------+-------+-------+-------+
```

Replaces the standard 14B Ethernet L2 header. Carries only fields scale-up needs: 16-bit XPU IDs, ordering hints, traffic class.

### AFH 12B (Extended)

12-byte variant for environments needing additional fields (multi-hop, security bits). Field layout not yet publicly detailed beyond header size.

### Wire Overhead (per frame)

| Component | Size |
|---|---|
| Preamble | 7B |
| SFD (delimiter) | 1B |
| Inter-packet gap | 12B |
| AFH (6B compressed) | 6B |
| Reliable header (SUE-T) | 8B |
| Payload | 64B – 4096B |
| R-CRC | 4B |
| FCS | 4B |
| **Fixed non-payload overhead** | **42B** |

**Bandwidth efficiency:**
- Single 256B transaction: ~81%
- Five 256B transactions packed: ~91%
- Note: AFH 6B vs standard 14B Ethernet saves 8B per frame

---

## Flow Control

### CBFC (Credit-Based Flow Control)
- Receiver-advertised credits; sender transmits only when buffer space exists
- Per-link, per-traffic-class credits
- Ordered sets injected into 64B/66B stream (same mechanism as PFC but credit-based)
- Prevents head-of-line blocking across traffic classes

### LLR (Link-Layer Retry)
- Replay buffer at each link endpoint
- CRC-based per-frame error detection
- Replay from last good ACK on error
- Shared with UALink mode when switch is ESUN/SUE-only instance

---

## Virtual Channels / Traffic Classes

SUE defines traffic classes (TC) mapped from the TC field in AFH. Specific TC-to-queue mapping is deployment-defined. The 4-bit TC field supports up to 16 classes. Our switch implements 8 VCs (VC0–7) mapped from the 3-bit VC field in AFH-G2.

---

## Addressing

- **XPU address width:** 16 bits (supports up to 65,535 XPUs) in 6B AFH
- **Forwarding:** Switch looks up dst_xpu → physical port via a 1024-entry table (10-bit index, dst_xpu[9:0])
- For deployments with >1024 XPUs, upper bits require additional routing hierarchy

---

## Key Changes vs. Prior Switch Spec Assumptions

| Assumption in switch_spec.md | Latest SUE 1.0 status |
|---|---|
| AFH Gen 2 is the wire format | Confirmed. SUE 1.0 defines 6B AFH (our "AFH-G2") and 12B AFH |
| CBFC + LLR for lossless | Confirmed as the SUE mechanism |
| EtherType marker in preamble | SUE uses 64B/66B framing; exact EtherType marker not publicly detailed — verify against spec PDF |
| Payload 64B–1024B | SUE supports up to 4KB PDU (transaction packing to 4KB). Our 1024B cap may be conservative |
| No length field in AFH | Consistent: SUE derives packet boundary from Ethernet FCS |
| seq field 9 bits | Field width not publicly confirmed in SUE 1.0. Verify against spec PDF |

---

## SUE-T (Transport Sub-Layer) — Status: WIP

SUE-T adds to the SUE base:
- Reliability (end-to-end ACK/NACK beyond LLR)
- Scheduling and load balancing across paths
- Transaction packing coordination
- Relevant to endpoint XPU design, not necessarily the switch datapath

---

## Where to Get the Full Specs

| Document | URL |
|---|---|
| SUE 1.0.0 PDF | https://www.opencompute.org/documents/ocp-sue-spec-final-pdf-1 |
| ESUN 1.0 Network Operator Requirements | https://www.opencompute.org/documents/ocp-esun-network-operator-requirements-base-specification-rev-1-0-final-pdf |
| OCP ESUN workstream page | https://www.opencompute.org/blog/introducing-esun-advancing-ethernet-for-scale-up-ai-infrastructure-at-ocp |

Note: OCP document downloads may require OCP member login.

---

## Sources

- [Synopsys: Ethernet Standards for Scale-Up AI](https://www.synopsys.com/articles/ethernet-standards-scale-up-ai.html)
- [OCP: Introducing ESUN](https://www.opencompute.org/blog/introducing-esun-advancing-ethernet-for-scale-up-ai-infrastructure-at-ocp)
- [OCP: ESUN 1.0 Released](https://www.opencompute.org/blog/the-ocp-esun-10-specification-has-been-released)
- [APNIC Blog: Scale-Up Fabrics](https://blog.apnic.net/2025/06/03/scale-up-fabrics/)
- [Arista: The Sun Rises on Scale-Up Ethernet](https://blogs.arista.com/blog/the-sun-rises-on-scale-up-ethernet)

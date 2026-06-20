# Synopsys DesignWare IP Reference — IO Die 28.8T
## For: ESUN_UALink Switch IO Chiplet (5nm)

---

## 1. DW 224G Multi-Protocol Ethernet PHY

**Product page:** https://www.synopsys.com/designware-ip/interface-ip/ethernet/224g-ethernet-phy-ip.html

### Overview

Full-duplex, multi-rate, multi-standard PHY for hyperscale data center and AI networking.
Used for the 144 external SerDes lanes (72 ports × 2 lanes/port) on the IO die.

### Specifications

| Parameter | Value |
|---|---|
| Data rate range | 1.25 Gbps to 224 Gbps per lane |
| Supported Ethernet rates | 200G, 400G, 800G, 1.6T (via multi-lane bonding) |
| Modulation | PAM-4 (primary) + NRZ (lower speeds) |
| Standards | IEEE 802.3 (200G/400G/800G), OIF-224G, UALink 200G |
| Receiver equalization | CTLE, FFE, DFE, MLSD (Maximum Likelihood Sequence Detection) |
| Channel loss support | 8 dB to 45 dB (VSR through optical) |
| TX architecture | DAC-based PAM-4 transmitter with adaptive FFE |
| RX architecture | ADC + advanced DSP-based digital equalizer |
| Calibration | CCA (Continuous Calibration & Adaptation) — auto-compensates for VT variation |
| BER (post-FEC) | Zero post-FEC BER (with KP4 RS-FEC) |
| Built-in test | Embedded BER tester, internal eye monitor |
| Process nodes | N5, N3E, N3P (silicon proven; 12+ designs in production) |
| Applications | AI accelerators, NICs, optical modules, switches, retimers |

### Configuration for IO Die

| Config | Value |
|---|---|
| Instances per IO die | 144 (one per lane) |
| Lane grouping | 2 lanes per 400G port = 72 groups |
| Protocol mode | IEEE 802.3bs (400GBase-KR4 / KP4 FEC) or UALink 200G |
| Reach target | ≤30 dB (short-reach/direct-attach copper / active optical) |
| Interface to MAC | PCS interface (CDMII), 512-bit bus per 400G port |

### Power Estimate

- Typical: ~1 pJ/bit at N5 for short-reach PAM4 (TX + RX combined, per lane)
- Per lane at 224G: 224 Gbps × 1 pJ/bit = 224 mW
- All 144 lanes (TX + RX): ~32 W TX-only; ~60 W full-duplex
- **IO die allocation: ~60 W for 144 SerDes lanes**

### Sources
- https://www.synopsys.com/designware-ip/interface-ip/ethernet/224g-ethernet-phy-ip.html
- https://www.synopsys.com/designware-ip/technical-bulletin/224g-ethernet-phy-ip-article.html
- https://www.synopsys.com/articles/high-bandwidth-interconnects-224g-phy-ip.html

---

## 2. DW 200G/400G/800G Ethernet MAC and PCS

**Product page:** https://www.synopsys.com/designware-ip/interface-ip/ethernet/200g-400g-800g-ethernet-mac-pcs.html  
**Datasheet:** https://www.synopsys.com/resources/200g-400g-and-800g-ethernet-mac-and-pcs-ip-datasheet.html

### Overview

Full-featured, multi-rate Ethernet MAC and PCS implementing IEEE 802.3 for
200G, 400G, and 800G. Handles framing, FEC encoding/decoding, flow control
detection, and error monitoring. Used for all 72 ports on the IO die.

### Specifications

| Parameter | Value |
|---|---|
| Supported rates | 200G, 400G, 800G (programmable per port) |
| Host interface | 512-bit CDMII @ ~800 MT/s for 400G; 1024-bit CDMII for 800G |
| FEC | RS(544,514) KP4 (400G); RS(528,514) for 200G; configurable |
| PCS | IEEE 802.3bs: 64B/66B, 4-lane AM, deskew, alignment marker |
| Flow control | IEEE 802.3x PAUSE, PFC (802.1Qbb), and CBFC ordered-sets |
| Frame sizes | 64B to 16KB (jumbo frames supported) |
| Error monitoring | Per-frame FCS check, FEC symbol error count, lane BER monitor |
| Ordering | Full-duplex symmetric; maintains frame ordering within a flow |
| Standards | IEEE 802.3bs (400G), 802.3cd (200G), 802.3ck (100G/lane) |

### Key Feature: CBFC Support

The MAC detects CBFC ordered sets injected into the 64B/66B stream and
passes credit information to the link-layer credit manager. This is the
mechanism used by ESUN/SUE for per-VC credit return.

### Configuration for IO Die

| Config | Value |
|---|---|
| Instances per IO die | 72 (one per 400G port) |
| Operating rate | 400G (fixed; port mode programmable to 200G) |
| FEC mode | KP4 RS(544,514) per IEEE 802.3bs |
| Host interface | 512-bit CDMII |
| CBFC detection | Enabled for ESUN mode (credit ordered sets) |
| DL CRC verification | Enabled for UALink mode (DL flit CRC check before TL delivery) |

### Power Estimate

- MAC+PCS+FEC: ~0.15–0.2 W per 400G instance at N5 (digital, FEC-dominant)
- 72 instances × 0.17 W = ~12 W
- **IO die allocation: ~12 W for 72 MAC+PCS blocks**

### Sources
- https://www.synopsys.com/designware-ip/interface-ip/ethernet/200g-400g-800g-ethernet-mac-pcs.html
- https://www.synopsys.com/resources/200g-400g-and-800g-ethernet-mac-and-pcs-ip-datasheet.html

---

## 3. DW UCIe PHY

**Product page:** https://www.synopsys.com/designware-ip/interface-ip/die-to-die/ucie-phy-ip.html  
**Datasheet:** https://www.synopsys.com/dw/doc.php/ds/c/dwc_ucie_phy.pdf

### Overview

High-bandwidth, low-power, low-latency UCIe PHY IP for multi-die package
connectivity. Supports advanced packaging (CoWoS-L, EMIB, RDL fanout) and
standard package (organic substrate). Used to connect the IO die to both
Core chiplets.

### Specifications

| Parameter | Value |
|---|---|
| Max data rate | **64 Gbps per pin** (UCIe 3.0 / vendor extension) |
| UCIe standard rate | 32 GT/s (UCIe 2.0 Advanced Package compliant) |
| Bandwidth density | **21 Tbps/mm** (at 64 GT/s) |
| Lanes per module | 64 (UCIe-A standard module width) |
| Bandwidth per module | 64 × 64 GT/s = 4.096 Tbps (at 64 GT/s) |
| Bandwidth per module | 64 × 32 GT/s = 2.048 Tbps (at 32 GT/s) |
| Reference clock | 100 MHz (single reference per link) |
| Signaling | Low-voltage differential (advanced package), forwarded clock |
| Bump pitch | 45 µm (UCIe-A Advanced Package) |
| Packaging support | Silicon interposer, LSI bridge, RDL fanout, organic substrate |
| Calibration | Embedded training, adaptation algorithms |
| Health monitoring | Mission mode signal integrity monitors |
| Standards | UCIe 2.0 compliant; PHY supports up to 64 GT/s |

### UCIe Speed Modes for IO Die

| Mode | GT/s | Modules per IO-Core link | BW per link | Beachfront per link |
|------|------|--------------------------|-------------|---------------------|
| UCIe 2.0 (standard) | 32 | 8 | 16.384 Tbps | ~9.6 mm |
| UCIe 3.0 / 64G (upgrade) | 64 | 4 | 16.384 Tbps | ~0.78 mm |

The 64 GT/s mode halves module count and beachfront while maintaining the
same 16.384 Tbps per-link bandwidth target. **This design targets UCIe 2.0
(32 GT/s, 8 modules/link) for v1.0 compliance, with the bump map and PHY
analog front-end designed to support 64 GT/s activation via firmware.**

### Configuration for IO Die

| Config | Value |
|---|---|
| Links per IO die | 2 (one to Core_0, one to Core_1) |
| Modules per link (v1.0) | 8 at 32 GT/s |
| Total UCIe modules per IO die | 16 |
| Aggregate BW (per IO die) | 2 × 16.384 = 32.768 Tbps |
| Beachfront per link | 8 × 1.2 mm = 9.6 mm |
| Total UCIe beachfront (per IO die) | ~19.2 mm |
| Bump pitch | 45 µm |
| Packaging | CoWoS-L LSI bridge at each IO↔Core boundary |

### Power Estimate

- At 0.25 pJ/bit per PHY end (IO side only):
- 2 links × 16.384 Tbps × 0.25 pJ/bit = **8.2 W per IO die**
- (Core-side PHY accounts for the other 0.25 pJ/bit)

### Sources
- https://www.synopsys.com/designware-ip/interface-ip/die-to-die/ucie-phy-ip.html
- https://www.synopsys.com/dw/doc.php/ds/c/dwc_ucie_phy.pdf

---

## 4. DW UCIe Controller

**Product page:** https://www.synopsys.com/designware-ip/interface-ip/die-to-die/ucie-controller-ip.html  
**Datasheet:** https://www.synopsys.com/resources/ucie-controller-ip-datasheet.html

### Overview

Complete UCIe controller integrating the Die-to-Die Adapter Layer and Protocol
Layer. Manages link training, error detection, retry, and NoC-to-NoC
connectivity. Used to drive the 16 UCIe PHY modules on the IO die.

### Specifications

| Parameter | Value |
|---|---|
| Max data rate | 64 Gbps |
| Supported protocols | UCIe Streaming, AXI, CXS, CHI C2C, PCIe, CXL |
| FDI interface | Die-to-Die Adapter ↔ Protocol Layer (for NoC integration) |
| RDI interface | Raw Die Interface ↔ UCIe PHY |
| Error detection | CRC or parity checks per flit |
| Error correction | Optional FEC (low-latency mode), ECC |
| Retry | Hardware-based link retry on CRC failure |
| Chiplet management | UCIe MTP (Management Transfer Protocol) support |
| Module configs | Single-module and multi-module (up to 8 modules per controller) |
| Sideband | Sideband signaling for link init and vendor messages |

### Protocol Selection for IO Die

The IO die uses **UCIe Streaming protocol** over the UCIe link. This provides:
- Lowest latency (no PCIe/CXL framing overhead)
- Direct cell-granularity streaming between IO and Core chiplets
- FDI connects to the IO die's Cell DMA / VOQ drain logic
- 128B internal cells map directly to UCIe streaming payload chunks

### Configuration for IO Die

| Config | Value |
|---|---|
| Instances per IO die | 2 (one per Core chiplet link) |
| Modules per controller | 8 (at 32 GT/s; 4 at 64 GT/s) |
| Protocol | UCIe Streaming |
| FDI host interface | 512-bit wide @ cell rate (to VOQ drain / egress receive) |
| Error detection | CRC per UCIe module flit |
| Retry | Enabled; replay buffer separate from LLR |
| MTP | Enabled for link-level management via VC7 path |

### Power Estimate

- Digital controller: ~0.5 W per instance (low power at N5)
- 2 instances × 0.5 W = **~1 W per IO die**

### Sources
- https://www.synopsys.com/designware-ip/interface-ip/die-to-die/ucie-controller-ip.html
- https://www.synopsys.com/resources/ucie-controller-ip-datasheet.html

---

## IP Instance Summary (per IO Die)

| IP Block | Instances | Function |
|---|---|---|
| DW 224G Multi-Protocol Ethernet PHY | 144 | External SerDes lanes |
| DW 200G/400G/800G Ethernet MAC+PCS | 72 | Port MAC, FEC, framing |
| DW UCIe PHY | 16 (8/link × 2 links) | Die-to-die interconnect PHY |
| DW UCIe Controller | 2 (one/link) | UCIe link management |

All other blocks (protocol parser, cell segmentation, VOQ arrays, credit
managers, LLR replay buffers, local crossbar, Caliptra RoT) are custom RTL.

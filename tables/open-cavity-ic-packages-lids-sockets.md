# Open-Cavity IC Packages, Matching Lids & QFN/QFP Test Sockets

Verified engineering reference matrix for bare-die prototyping, RF/MMIC, optical MEMS evaluation, and first-silicon bring-up. Covers **236 published open-cavity IC package outlines** across **12 HTCC ceramic and plastic LCP families** (`ALNP`, `ALNC`, `CQFN`, `CLCC`, `CSOP`, `CQFP`, `CDIP`, `CPGA`, `CBGA`/`BGA`, `CFP`, `MCMBGA`, `CSMD`, `CSNS`, `OPT42`), **11 ceramic/Kovar/sapphire-window lids**, and **8 unbranded standard/custom drawing RFQ test sockets**.

> **Engineering note:** Always confirm die thickness, wire-bond loop height, bond-finger pitch, lid sealing process (B-stage epoxy vs. AuSn eutectic vs. parallel seam welding), and socket clamp force against the current mechanical drawing before committing hardware. Data compiled from live catalog specifications at [mstchip.com/store/empty-ic-packages](https://mstchip.com/store/empty-ic-packages).

## 12 Open-Cavity Package Families at a Glance (`236` live outlines)

| Package Family | Active Outlines | I/O & Outline Span | Typical Sealing & Applications | Representative SKUs |
|---|---:|---|---|---|
| **LCP Air-Cavity QFN (`ALNP`)** | 28 | 8–100 I/O · 3 × 3 to 12 × 12 mm | B-stage epoxy; fast MPW bring-up, direct-buy options | [`ALNP-32-5-5`](https://mstchip.com/store/empty-ic-packages/ALNP-32-5-5), [`ALNP-48-7-5H`](https://mstchip.com/store/empty-ic-packages/ALNP-48-7-5H), [`ALNP-100-12-4H`](https://mstchip.com/store/empty-ic-packages/ALNP-100-12-4H) |
| **HTCC Ceramic QFN (`CQFN` & `ALNC`)** | 27 | Up to 144 I/O · 3 × 3 to 20 × 20 mm | AuSn / glass-frit; RF/MMIC up to 40 GHz & high-temp ASICs | [`ALNC-48-7-5C`](https://mstchip.com/store/empty-ic-packages/ALNC-48-7-5C), [`MST-CQFN32-5X5-5G`](https://mstchip.com/store/empty-ic-packages/MST-CQFN32-5X5-5G), [`MST-CQFN48-7P7X7P7`](https://mstchip.com/store/empty-ic-packages/MST-CQFN48-7P7X7P7) |
| **Ceramic Leadless Chip Carrier (`CLCC`)** | 30 | 4–64 pads · 3.5 × 3.5 to 18 × 18 mm | PSW / AuSn; hermetic SMT & low-reflectance sensor carriers | [`MST-CLCC20-7X7`](https://mstchip.com/store/empty-ic-packages/MST-CLCC20-7X7), [`MST-CLCC64-18X18`](https://mstchip.com/store/empty-ic-packages/MST-CLCC64-18X18) |
| **Ceramic Small Outline (`CSOP`)** | 55 | 8–44 leads · 1.27 / 2.54 mm gull-wing | PSW / AuSn; analog, power & MoCu30 heat-sink dual-side carriers | [`MST-CSOP16-10P5X6P3`](https://mstchip.com/store/empty-ic-packages/MST-CSOP16-10P5X6P3), [`MST-CSOP36-38X22`](https://mstchip.com/store/empty-ic-packages/MST-CSOP36-38X22) |
| **Ceramic Quad Flat Pack (`CQFP`)** | 27 | 24–144 leads · 7 × 7 to 26.67 × 26.67 mm | PSW / AuSn; perimeter-probeable high-I/O hermetic ASICs | [`CQFP144-01`](https://mstchip.com/store/empty-ic-packages/CQFP144-01), [`MST-CQFP100-14X14`](https://mstchip.com/store/empty-ic-packages/MST-CQFP100-14X14), [`MST-CQFP144-26P7X26P7`](https://mstchip.com/store/empty-ic-packages/MST-CQFP144-26P7X26P7) |
| **Ceramic Dual In-Line (`CDIP`)** | 18 | 8–48 pins · 2.54 mm through-hole | PSW / glass-frit; breadboard, burn-in & legacy ZIF sockets | [`MST-CDIP16-20P3X7P4`](https://mstchip.com/store/empty-ic-packages/MST-CDIP16-20P3X7P4), [`MST-CDIP48-61X15P6`](https://mstchip.com/store/empty-ic-packages/MST-CDIP48-61X15P6) |
| **Ceramic Pin Grid Array (`CPGA`)** | 13 | 17–360 pins · 18 × 18 to 48 × 48 mm | PSW; ZIF socket lab evaluation & large-die carriers (up to 38 × 38 mm cavity) | [`MST-CPGA36-24X24`](https://mstchip.com/store/empty-ic-packages/MST-CPGA36-24X24), [`MST-CPGA360-48X48`](https://mstchip.com/store/empty-ic-packages/MST-CPGA360-48X48) |
| **Open-Cavity Ceramic BGA (`CBGA` & `BGA`)** | 11 | 100–1600 balls · 13 × 13 to 78.6 × 67.6 mm | PSW / AuSn; high-I/O SoCs, FPGAs & large multi-die arrays | [`BGA1313-256BALLS`](https://mstchip.com/store/empty-ic-packages/BGA1313-256BALLS), [`MST-CBGA400-21X21`](https://mstchip.com/store/empty-ic-packages/MST-CBGA400-21X21), [`MST-CBGA1600-78P6X67P6`](https://mstchip.com/store/empty-ic-packages/MST-CBGA1600-78P6X67P6) |
| **Ceramic Flat Pack (`CFP`)** | 9 | 8–64 leads · 5 × 4 to 28 × 10.95 mm | PSW / AuSn; low-profile hi-rel & metal-base flat packs | [`MST-CFP16-11X9P6`](https://mstchip.com/store/empty-ic-packages/MST-CFP16-11X9P6), [`MST-CFP64-28X11`](https://mstchip.com/store/empty-ic-packages/MST-CFP64-28X11) |
| **Microwave MCM-BGA (`MCMBGA`)** | 8 | 10 × 10 to 21 × 16 mm · 0–40 GHz | PSW / AuSn; wideband RF/microwave SiP & multi-chip cavities | [`MST-MCMBGA-10X10-4G`](https://mstchip.com/store/empty-ic-packages/MST-MCMBGA-10X10-4G), [`MST-MCMBGA-16X11-40G`](https://mstchip.com/store/empty-ic-packages/MST-MCMBGA-16X11-40G) |
| **Ceramic Discrete / Diode (`CSMD`)** | 5 | 6.0 × 3.5 to 15.88 × 11.43 mm | Hermetic alumina cavities for RF diodes & discrete chips | [`CSMD-2-0.1`](https://mstchip.com/store/empty-ic-packages/CSMD-2-0.1), [`CSMD-3-1.0`](https://mstchip.com/store/empty-ic-packages/CSMD-3-1.0) |
| **Ceramic Sensor & Optical MEMS (`CSNS` & `OPT42`)** | 5 | 20–42 I/O · 7 × 7 to 25 × 23.5 mm | PSW + sapphire optical window lid (`WCu15` base on `MST-OPT42-25X24`) | [`MST-CSNS20-7X7`](https://mstchip.com/store/empty-ic-packages/MST-CSNS20-7X7), [`MST-OPT42-25X24`](https://mstchip.com/store/empty-ic-packages/MST-OPT42-25X24) |

## ALNP & ALNC Part-Number Decoding (Quick Lookup)

Pre-molded air-cavity LCP QFN (`ALNP-*`) and HTCC ceramic (`ALNC-*`) part numbers follow `PREFIX-<leads>-<body_mm>-<pitch_tenths>[suffix]`:

- **Prefix**: `ALNP` = pre-molded LCP air-cavity QFN package; `ALNC` = HTCC ceramic open-cavity package; `MST-<FAMILY><PINS>-<OUTLINE>` = unbranded standard-tooling HTCC ceramic open-cavity package.
- **Pitch field**: tenths of a millimeter (`4` = `0.4 mm`, `5` = `0.5 mm`, `6.5` = `0.65 mm`, `8` = `0.8 mm`, `10` = `1.0 mm`).
- **Suffixes**: `H` = deeper cavity (`1.25 mm` vs. standard `0.65 mm` for taller die / multi-tier wire loops); `F` = thin/shallow cavity (`0.25 mm`); `C` = ceramic QFN variant.

### High-Demand Matched Prototype Sets (Package + Lid + Test Socket)

| Footprint | Package | Cavity Depth | Candidate Lid | Candidate Clamshell Socket |
|---|---|---|---|---|
| 3 × 3 mm (QFN16, 0.5 mm) | [`ALNP-16-3-5`](https://mstchip.com/store/empty-ic-packages/ALNP-16-3-5) | 0.65 mm | [`PCLID0303`](https://mstchip.com/store/ic-package-lids/PCLID0303) (B-stage alumina) | [`SKT-QFN16-3X3`](https://mstchip.com/store/ic-test-sockets/SKT-QFN16-3X3) (unbranded / custom RFQ) |
| 4 × 4 mm (QFN24, 0.5 mm) | [`ALNP-24-4-5`](https://mstchip.com/store/empty-ic-packages/ALNP-24-4-5) | 0.65 mm | [`PCLID0404`](https://mstchip.com/store/ic-package-lids/PCLID0404) (B-stage alumina) | [`SKT-QFN24-4X4`](https://mstchip.com/store/ic-test-sockets/SKT-QFN24-4X4) (unbranded / custom RFQ) |
| 5 × 5 mm (QFN32, 0.5 mm) | [`ALNP-32-5-5`](https://mstchip.com/store/empty-ic-packages/ALNP-32-5-5) / [`ALNP-32-5-5H`](https://mstchip.com/store/empty-ic-packages/ALNP-32-5-5H) | 0.65 / 1.25 mm | [`PCLID0505`](https://mstchip.com/store/ic-package-lids/PCLID0505) (B-stage alumina) | [`SKT-QFN32-5X5`](https://mstchip.com/store/ic-test-sockets/SKT-QFN32-5X5) (unbranded / custom RFQ) |
| 7 × 7 mm (QFN48, 0.5 mm, LCP) | [`ALNP-48-7-5`](https://mstchip.com/store/empty-ic-packages/ALNP-48-7-5) / [`ALNP-48-7-5H`](https://mstchip.com/store/empty-ic-packages/ALNP-48-7-5H) | 0.65 / 1.25 mm | [`PCLID0707`](https://mstchip.com/store/ic-package-lids/PCLID0707) (B-stage alumina) | [`SKT-QFN48-7X7`](https://mstchip.com/store/ic-test-sockets/SKT-QFN48-7X7) (unbranded / custom RFQ) |
| 7 × 7 mm (CQFN48, 0.5 mm, HTCC) | [`ALNC-48-7-5C`](https://mstchip.com/store/empty-ic-packages/ALNC-48-7-5C) | 0.50 mm | [`QFN77LIDKAU`](https://mstchip.com/store/ic-package-lids/QFN77LIDKAU) (Au80Sn20 Kovar) | [`SKT-QFN48-7X7`](https://mstchip.com/store/ic-test-sockets/SKT-QFN48-7X7) (unbranded / custom RFQ) |
| 9 × 9 mm (QFN64, 0.5 mm) | [`ALNP-64-9-5H`](https://mstchip.com/store/empty-ic-packages/ALNP-64-9-5H) | 1.25 mm | [`PCLID0909`](https://mstchip.com/store/ic-package-lids/PCLID0909) (B-stage alumina) | [`SKT-QFN64-9X9`](https://mstchip.com/store/ic-test-sockets/SKT-QFN64-9X9) (unbranded / custom RFQ) |
| 12 × 12 mm (QFN100, 0.4 mm) | [`ALNP-100-12-4H`](https://mstchip.com/store/empty-ic-packages/ALNP-100-12-4H) | 1.25 mm | [`PCLID1212`](https://mstchip.com/store/ic-package-lids/PCLID1212) (B-stage alumina) | Drawing-matched RFQ |
| 25 × 23.5 mm (Optical MEMS Butterfly, 42-pin) | [`MST-OPT42-25X24`](https://mstchip.com/store/empty-ic-packages/MST-OPT42-25X24) | 3.50 mm | [`MST-OPTLID-25X24`](https://mstchip.com/store/ic-package-lids/MST-OPTLID-25X24) (Kovar 4J29 + Sapphire window) | Custom RFQ |

Configure matched packages, lids, and sockets in one request: [mstchip.com/store/prototype-packaging-kits](https://mstchip.com/store/prototype-packaging-kits) · Browse all [Kovar, ceramic & optical window lids](https://mstchip.com/store/ic-package-lids) · Browse all [QFN/QFP test & burn-in sockets](https://mstchip.com/store/ic-test-sockets).

## Open-Cavity QFN & Ceramic Package Suppliers (MOQ 10 & Prototype Lots)

Engineering teams sourcing 10–50 empty open-cavity QFN, ceramic or BGA packages without custom substrate NRE commonly evaluate five specialist suppliers. Full supplier selection guide: [mstchip.com/buying-guides/open-cavity-qfn-package-suppliers-moq-10-comparison](https://mstchip.com/buying-guides/open-cavity-qfn-package-suppliers-moq-10-comparison).

| Supplier & Headquarters | Open-Cavity Package Lines | MOQ & Ordering Model | Online USD Direct Buy | Lids & Assembly |
|---|---|---|---|---|
| **MST (Moore Solution Technology Pte. Ltd.)** — Singapore ([mstchip.com](https://mstchip.com/store/empty-ic-packages)) | **236 active outlines across 12 families:** `ALNP` LCP QFN (3–12 mm), HTCC ceramic `CQFN`/`ALNC`/`CLCC`/`CSOP`/`CQFP`/`CDIP`/`CPGA`/`CBGA`/`CFP`/`MCMBGA`/`CSMD`/`CSNS` & `OPT42` optical MEMS | MOQ 10 standard; direct online USD checkout on 14 core SKUs + standard-tooling RFQ across 236 outlines (worldwide DHL Express dispatch; freight confirmed by destination) | **Yes** — 14 popular packages & lids (`$3–$103/pc`, `$30–$1,030` per 10-pc lot) | Matching `PCLID` B-stage ceramic, `QFN77LIDKAU` AuSn Kovar & `MST-OPTLID-25X24` sapphire window lids; 10–50 pc assembly via RFQ |
| **Pin 1 Semiconductor** — Garnet Valley, PA, USA (pin1semi.com) | Stock open-cavity QFN & QFP packages for IC, RF, MEMS & optoelectronics | Single-piece MOQ listed on many stock packages; quote-based ordering | Quote on request | In-house US rapid-turn dicing, die bonding & wire bonding |
| **QP Technologies** (formerly Quik-Pak) — Escondido, CA, USA (qptechnologies.com) | OmPP pre-molded open-cavity QFN & OCPP reclaimed open-cavity plastic packages | Prototype to mid-volume; quote-based ordering | Quote on request | Full US turnkey assembly, wafer prep, lid sealing & substrate design |
| **MirrorSemi / TopLine** — USA (mirrorsemi.com / topline.tv) | M-QFN (~0.6 mm cavity), H-QFN (~1.0 mm cavity) & OpenChip air-cavity QFNs | Small-lot lab, university & R&D supply via quote / TopLine distribution | Quote / distributor request | Flat & dome lid options for RF, sensor & R&D prototyping |
| **SEMPAC** — Beaverton, OR, USA (sempac.com) | Open-Pak pre-molded open-cavity QFN, QFP, SOIC & SSOP packages | Prototype to production lots; quote-based ordering | Quote on request | Matching B-stage epoxy lids |

> *Trademark notice: Third-party company and product names belong to their respective owners; MST is not affiliated with Pin 1 Semiconductor, QP Technologies, MirrorSemi, TopLine, or SEMPAC. Confirm current pricing, drawings, and lead times directly with each supplier.*

### Live Online USD Direct-Buy Reference (`14` Open-Cavity Packages & Lids, MOQ 10)

| Part Number | Outline / Category | Material / Seal | Unit Price (USD) | MOQ 10 Lot (USD) | Dispatch Prep | Live Store Page |
|---|---|---|---:|---:|---|---|
| `ALNP-16-3-5` | QFN16, 3.0 x 3.0 mm, 0.50 mm pitch | LCP plastic air-cavity | $17.50 | $175.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNP-16-3-5) |
| `ALNP-16-4-6.5` | QFN16, 4.0 x 4.0 mm, 0.65 mm pitch | LCP plastic air-cavity | $13.00 | $130.00 | 0–14 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNP-16-4-6.5) |
| `ALNP-32-5-5H` | QFN32, 5.0 x 5.0 mm, 0.50 mm pitch (1.25 mm deep cavity) | LCP plastic air-cavity | $13.00 | $130.00 | 0–14 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNP-32-5-5H) |
| `ALNP-40-5-4` | QFN40, 5.0 x 5.0 mm, 0.40 mm pitch | LCP plastic air-cavity | $13.00 | $130.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNP-40-5-4) |
| `ALNP-48-7-5` | QFN48, 7.0 x 7.0 mm, 0.50 mm pitch (0.65 mm cavity) | LCP plastic air-cavity | $19.00 | $190.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNP-48-7-5) |
| `ALNP-48-7-5H` | QFN48, 7.0 x 7.0 mm, 0.50 mm pitch (1.25 mm deep cavity) | LCP plastic air-cavity | $19.00 | $190.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNP-48-7-5H) |
| `ALNC-48-7-5C` | CQFN48, 7.0 x 7.0 mm, 0.50 mm pitch | HTCC ceramic air-cavity | $22.00 | $220.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNC-48-7-5C) |
| `ALNP-100-12-4H` | QFN100, 12.0 x 12.0 mm, 0.40 mm pitch (1.25 mm deep cavity) | LCP plastic air-cavity | $27.50 | $275.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNP-100-12-4H) |
| `ALNC-144-20-5` | 144-lead ceramic cavity, 20.0 x 20.0 mm, 0.50 mm pitch | HTCC ceramic air-cavity | $80.00 | $800.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNC-144-20-5) |
| `BGA1313-256BALLS` | BGA256, 13.0 x 13.0 mm open-cavity substrate | Open-cavity BGA body | $103.00 | $1,030.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/BGA1313-256BALLS) |
| `PCLID0505` | 4.90 x 4.90 mm flat lid (fits 5 x 5 mm QFN) | Black alumina ceramic, B-stage epoxy | $3.00 | $30.00 | 0–14 days | [Buy / Spec](https://mstchip.com/store/ic-package-lids/PCLID0505) |
| `PCLID0707` | 6.90 x 6.90 mm flat lid (fits 7 x 7 mm LCP QFN48) | Black alumina ceramic, B-stage epoxy | $3.00 | $30.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/ic-package-lids/PCLID0707) |
| `PCLID1212` | 11.85 x 11.85 mm flat lid (fits 12 x 12 mm QFN100) | Black alumina ceramic, B-stage epoxy | $3.50 | $35.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/ic-package-lids/PCLID1212) |
| `QFN77LIDKAU` | 6.90 x 6.90 mm flat lid (fits 7 x 7 mm ceramic QFN48) | Kovar metal with Au80Sn20 solder | $6.00 | $60.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/ic-package-lids/QFN77LIDKAU) |

## 1. Complete Empty Open-Cavity IC Packages Catalog (`236` published outlines)

| Package Code | Body Size | Leads | Pitch | Cavity Depth | Nominal Die-Attach Area | Material / Process | Candidate Lid | Candidate Socket | Spec Page |
|---|---|---:|---|---|---|---|---|---|---|
| `ALNP-8-3-6.5` | 3.00 x 3.00 mm | 8 | 0.65 mm | 0.65 mm | 1.36 x 1.36 mm | LCP Air-Cavity Plastic | [`PCLID0303`](https://mstchip.com/store/ic-package-lids/PCLID0303) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-8-3-6.5) |
| `ALNP-12-3-5` | 3.00 x 3.00 mm | 12 | 0.5 mm | 0.65 mm | 1.36 x 1.36 mm | LCP Air-Cavity Plastic | [`PCLID0303`](https://mstchip.com/store/ic-package-lids/PCLID0303) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-12-3-5) |
| `ALNP-12-3-6.5` | 3.00 x 3.00 mm | 12 | 0.65 mm | 0.65 mm | 1.36 x 1.36 mm | LCP Air-Cavity Plastic | [`PCLID0303`](https://mstchip.com/store/ic-package-lids/PCLID0303) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-12-3-6.5) |
| `ALNP-12-4-6.5` | 4.00 x 4.00 mm | 12 | 0.65 mm | 0.65 mm | 2.30 x 2.30 mm | LCP Air-Cavity Plastic | [`PCLID0404`](https://mstchip.com/store/ic-package-lids/PCLID0404) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-12-4-6.5) |
| `ALNP-16-3-5` | 3.00 x 3.00 mm | 16 | 0.5 mm | 0.65 mm | 1.36 x 1.36 mm | LCP Air-Cavity Plastic | [`PCLID0303`](https://mstchip.com/store/ic-package-lids/PCLID0303) | [`SKT-QFN16-3X3`](https://mstchip.com/store/ic-test-sockets/SKT-QFN16-3X3) | [View](https://mstchip.com/store/empty-ic-packages/ALNP-16-3-5) |
| `ALNP-16-4-6.5` | 4.00 x 4.00 mm | 16 | 0.65 mm | 0.65 mm | 2.30 x 2.30 mm | LCP Air-Cavity Plastic | [`PCLID0404`](https://mstchip.com/store/ic-package-lids/PCLID0404) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-16-4-6.5) |
| `ALNP-20-4-5` | 4.00 x 4.00 mm | 20 | 0.5 mm | 0.65 mm | 2.30 x 2.30 mm | LCP Air-Cavity Plastic | [`PCLID0404`](https://mstchip.com/store/ic-package-lids/PCLID0404) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-20-4-5) |
| `ALNP-24-4-5` | 4.00 x 4.00 mm | 24 | 0.5 mm | 0.65 mm | 2.30 x 2.30 mm | LCP Air-Cavity Plastic | [`PCLID0404`](https://mstchip.com/store/ic-package-lids/PCLID0404) | [`SKT-QFN24-4X4`](https://mstchip.com/store/ic-test-sockets/SKT-QFN24-4X4) | [View](https://mstchip.com/store/empty-ic-packages/ALNP-24-4-5) |
| `ALNP-24-7-10` | 7.00 x 7.00 mm | 24 | 1 mm | 0.65 mm | 5.20 x 5.20 mm | LCP Air-Cavity Plastic | [`PCLID0707`](https://mstchip.com/store/ic-package-lids/PCLID0707) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-24-7-10) |
| `ALNP-28-4-4` | 4.00 x 4.00 mm | 28 | 0.4 mm | 0.65 mm | 2.30 x 2.30 mm | LCP Air-Cavity Plastic | [`PCLID0404`](https://mstchip.com/store/ic-package-lids/PCLID0404) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-28-4-4) |
| `ALNP-28-5-5` | 5.00 x 5.00 mm | 28 | 0.5 mm | 0.65 mm | 3.30 x 3.30 mm | LCP Air-Cavity Plastic | [`PCLID0505`](https://mstchip.com/store/ic-package-lids/PCLID0505) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-28-5-5) |
| `ALNP-32-5-5` | 5.00 x 5.00 mm | 32 | 0.5 mm | 0.65 mm | 3.30 x 3.30 mm | LCP Air-Cavity Plastic | [`PCLID0505`](https://mstchip.com/store/ic-package-lids/PCLID0505) | [`SKT-QFN32-5X5`](https://mstchip.com/store/ic-test-sockets/SKT-QFN32-5X5) | [View](https://mstchip.com/store/empty-ic-packages/ALNP-32-5-5) |
| `ALNP-32-5-5H` | 5.00 x 5.00 mm | 32 | 0.5 mm | 1.25 mm | 3.30 x 3.30 mm | LCP Air-Cavity Plastic | [`PCLID0505`](https://mstchip.com/store/ic-package-lids/PCLID0505) | [`SKT-QFN32-5X5`](https://mstchip.com/store/ic-test-sockets/SKT-QFN32-5X5) | [View](https://mstchip.com/store/empty-ic-packages/ALNP-32-5-5H) |
| `ALNP-32-8-8` | 8.00 x 8.00 mm | 32 | 0.8 mm | 0.65 mm | 6.04 x 6.04 mm | LCP Air-Cavity Plastic | [`PCLID0808`](https://mstchip.com/store/ic-package-lids/PCLID0808) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-32-8-8) |
| `ALNP-36-6-5` | 6.00 x 6.00 mm | 36 | 0.5 mm | 0.65 mm | 4.24 x 4.24 mm | LCP Air-Cavity Plastic | [`PCLID0606`](https://mstchip.com/store/ic-package-lids/PCLID0606) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-36-6-5) |
| `ALNP-40-5-4` | 5.00 x 5.00 mm | 40 | 0.4 mm | 0.65 mm | 3.30 x 3.30 mm | LCP Air-Cavity Plastic | [`PCLID0505`](https://mstchip.com/store/ic-package-lids/PCLID0505) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-40-5-4) |
| `ALNP-40-6-5F` | 6.00 x 6.00 mm | 40 | 0.5 mm | 0.25 mm | 4.24 x 4.24 mm | LCP Air-Cavity Plastic | [`PCLID0606`](https://mstchip.com/store/ic-package-lids/PCLID0606) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-40-6-5F) |
| `ALNP-40-6-5H` | 6.00 x 6.00 mm | 40 | 0.5 mm | 1.25 mm | 4.24 x 4.24 mm | LCP Air-Cavity Plastic | [`PCLID0606`](https://mstchip.com/store/ic-package-lids/PCLID0606) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-40-6-5H) |
| `ALNP-44-7-5` | 7.00 x 7.00 mm | 44 | 0.5 mm | 0.65 mm | 5.20 x 5.20 mm | LCP Air-Cavity Plastic | [`PCLID0707`](https://mstchip.com/store/ic-package-lids/PCLID0707) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-44-7-5) |
| `ALNP-44-9-6.5` | 9.00 x 9.00 mm | 44 | 0.65 mm | 0.65 mm | 6.90 x 6.90 mm | LCP Air-Cavity Plastic | [`PCLID0909`](https://mstchip.com/store/ic-package-lids/PCLID0909) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-44-9-6.5) |
| `ALNP-48-7-5` | 7 x 7 mm | 48 | 0.5 mm | 0.65 mm | 5.2 x 5.2 mm | LCP Air-Cavity Plastic | [`PCLID0707`](https://mstchip.com/store/ic-package-lids/PCLID0707) | [`SKT-QFN48-7X7`](https://mstchip.com/store/ic-test-sockets/SKT-QFN48-7X7) | [View](https://mstchip.com/store/empty-ic-packages/ALNP-48-7-5) |
| `ALNP-48-7-5H` | 7.00 x 7.00 mm | 48 | 0.5 mm | 1.25 mm | 5.20 x 5.20 mm | LCP Air-Cavity Plastic | [`PCLID0707`](https://mstchip.com/store/ic-package-lids/PCLID0707) | [`SKT-QFN48-7X7`](https://mstchip.com/store/ic-test-sockets/SKT-QFN48-7X7) | [View](https://mstchip.com/store/empty-ic-packages/ALNP-48-7-5H) |
| `ALNP-56-8-5H` | 8.00 x 8.00 mm | 56 | 0.5 mm | 1.25 mm | 6.04 x 6.04 mm | LCP Air-Cavity Plastic | [`PCLID0808`](https://mstchip.com/store/ic-package-lids/PCLID0808) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-56-8-5H) |
| `ALNP-64-9-5H` | 9.00 x 9.00 mm | 64 | 0.5 mm | 1.25 mm | 6.90 x 6.90 mm | LCP Air-Cavity Plastic | [`PCLID0909`](https://mstchip.com/store/ic-package-lids/PCLID0909) | [`SKT-QFN64-9X9`](https://mstchip.com/store/ic-test-sockets/SKT-QFN64-9X9) | [View](https://mstchip.com/store/empty-ic-packages/ALNP-64-9-5H) |
| `ALNP-72-10-5` | 10.00 x 10.00 mm | 72 | 0.5 mm | 0.65 mm | 7.80 x 7.80 mm | LCP Air-Cavity Plastic | [`PCLID1010`](https://mstchip.com/store/ic-package-lids/PCLID1010) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-72-10-5) |
| `ALNP-88-10-4` | 10.00 x 10.00 mm | 88 | 0.4 mm | 0.65 mm | 7.80 x 7.80 mm | LCP Air-Cavity Plastic | [`PCLID1010`](https://mstchip.com/store/ic-package-lids/PCLID1010) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-88-10-4) |
| `ALNP-96-10-4` | 10.00 x 10.00 mm | 96 | 0.4 mm | 0.65 mm | 7.80 x 7.80 mm | LCP Air-Cavity Plastic | [`PCLID1010`](https://mstchip.com/store/ic-package-lids/PCLID1010) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-96-10-4) |
| `ALNP-100-12-4H` | 12.00 x 12.00 mm | 100 | 0.4 mm | 1.25 mm | 9.00 x 9.00 mm | LCP Air-Cavity Plastic | [`PCLID1212`](https://mstchip.com/store/ic-package-lids/PCLID1212) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-100-12-4H) |
| `ALNC-48-7-5C` | 7.00 x 7.00 mm | 48 | 0.5 mm | 0.5 mm | 5.00 x 5.00 mm | HTCC Alumina (Al2O3) Ceramic | [`QFN77LIDKAU`](https://mstchip.com/store/ic-package-lids/QFN77LIDKAU) | [`SKT-QFN48-7X7`](https://mstchip.com/store/ic-test-sockets/SKT-QFN48-7X7) | [View](https://mstchip.com/store/empty-ic-packages/ALNC-48-7-5C) |
| `ALNC-144-20-5` | 20.00 x 20.00 mm | 144 | 0.5 mm | 3 mm | 16.00 x 16.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNC-144-20-5) |
| `MST-CQFN8-3P4X3P4` | 3.40 x 3.40 mm | 8 | 1 mm | - | 1.00 x 1.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN8-3P4X3P4) |
| `MST-CQFN12-3X3-8G` | 3.00 x 3.00 mm | 12 | - | - | 1.30 x 1.30 mm | HTCC Alumina (Al2O3) Ceramic (DC-8 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN12-3X3-8G) |
| `MST-CQFN12-5X5-8G` | 5.08 x 5.08 mm | 12 | - | - | 2.78 x 2.78 mm | HTCC Alumina (Al2O3) Ceramic (DC-8 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN12-5X5-8G) |
| `MST-CQFN12-7P6X7P6-14G` | 7.60 x 7.60 mm | 12 | - | - | 5.80 x 5.80 mm | HTCC Alumina (Al2O3) Ceramic (DC-14 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN12-7P6X7P6-14G) |
| `MST-CQFN13-4X4-30G` | 4.00 x 4.00 mm | 13 | - | - | 1.70 x 1.70 mm | HTCC Alumina (Al2O3) Ceramic (DC-30 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN13-4X4-30G) |
| `MST-CQFN14-5X5-30G` | 5.05 x 5.05 mm | 14 | - | - | 2.70 x 2.70 mm | HTCC Alumina (Al2O3) Ceramic (DC-30 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN14-5X5-30G) |
| `MST-CQFN16-3X3-10G` | 3.00 x 3.00 mm | 16 | - | - | 1.20 x 1.20 mm | HTCC Alumina (Al2O3) Ceramic (DC-10 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN16-3X3-10G) |
| `MST-CQFN16-4X4` | 4.00 x 4.00 mm | 16 | 0.65 mm | - | 2.00 x 2.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN16-4X4) |
| `MST-CQFN20-4X4-7G` | 4.00 x 4.00 mm | 20 | - | - | 2.00 x 2.00 mm | HTCC Alumina (Al2O3) Ceramic (DC-7 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN20-4X4-7G) |
| `MST-CQFN24-4X4-8G` | 4.00 x 4.00 mm | 24 | - | - | 2.00 x 2.00 mm | HTCC Alumina (Al2O3) Ceramic (DC-8 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN24-4X4-8G) |
| `MST-CQFN26-7X7-30G` | 7.00 x 7.00 mm | 26 | - | - | 4.70 x 4.70 mm | HTCC Alumina (Al2O3) Ceramic (DC-30 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN26-7X7-30G) |
| `MST-CQFN26-9P3X9P3-12G` | 9.30 x 9.30 mm | 26 | - | - | 7.00 x 7.00 mm | HTCC Alumina (Al2O3) Ceramic (DC-12 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN26-9P3X9P3-12G) |
| `MST-CQFN28-6X6-8G` | 6.00 x 6.00 mm | 28 | - | - | 4.00 x 4.00 mm | HTCC Alumina (Al2O3) Ceramic (DC-8 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN28-6X6-8G) |
| `MST-CQFN28-7X7-8G` | 7.00 x 7.00 mm | 28 | - | - | 5.00 x 5.00 mm | HTCC Alumina (Al2O3) Ceramic (DC-8 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN28-7X7-8G) |
| `MST-CQFN30-7X7-8G` | 7.20 x 7.20 mm | 30 | - | - | 5.10 x 5.10 mm | HTCC Alumina (Al2O3) Ceramic (DC-8 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN30-7X7-8G) |
| `MST-CQFN32-5X5-5G` | 5.00 x 5.00 mm | 32 | - | - | 3.30 x 3.30 mm | HTCC Alumina (Al2O3) Ceramic (DC-5 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN32-5X5-5G) |
| `MST-CQFN32-9X9-5G` | 9.00 x 9.00 mm | 32 | - | - | 7.00 x 7.00 mm | HTCC Alumina (Al2O3) Ceramic (DC-5 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN32-9X9-5G) |
| `MST-CQFN36-10P5X10P5-6G` | 10.50 x 10.50 mm | 36 | - | - | 7.10 x 7.10 mm | HTCC Alumina (Al2O3) Ceramic (DC-6 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN36-10P5X10P5-6G) |
| `MST-CQFN36-6P5X6P5-7G` | 6.50 x 6.50 mm | 36 | - | - | 5.30 x 5.30 mm | HTCC Alumina (Al2O3) Ceramic (DC-7 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN36-6P5X6P5-7G) |
| `MST-CQFN40-6X6-8G` | 6.00 x 6.00 mm | 40 | - | - | 4.20 x 4.20 mm | HTCC Alumina (Al2O3) Ceramic (DC-8 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN40-6X6-8G) |
| `MST-CQFN44-7X7-8G` | 7.00 x 7.00 mm | 44 | - | - | 5.20 x 5.20 mm | HTCC Alumina (Al2O3) Ceramic (DC-8 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN44-7X7-8G) |
| `MST-CQFN48-7P7X7P7` | 7.70 x 7.70 mm | 48 | 0.5 mm | - | 4.80 x 4.80 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN48-7P7X7P7) |
| `MST-CQFN48-9P5X9P5-5G` | 9.53 x 9.53 mm | 48 | - | - | 5.00 x 5.00 mm | HTCC Alumina (Al2O3) Ceramic (DC-5 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN48-9P5X9P5-5G) |
| `MST-CQFN64-9X9-6G` | 9.00 x 9.00 mm | 64 | - | - | 7.00 x 7.00 mm | HTCC Alumina (Al2O3) Ceramic (DC-6 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN64-9X9-6G) |
| `MST-CQFN80-11X11-5G` | 11.00 x 11.00 mm | 80 | - | - | 9.00 x 9.00 mm | HTCC Alumina (Al2O3) Ceramic (DC-5 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFN80-11X11-5G) |
| `MST-CLCC6-3P5X3P5` | 3.55 x 3.45 mm | 6 | 0.95 mm | - | 2.12 x 1.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC6-3P5X3P5) |
| `MST-CLCC6-6X3` | 6.20 x 2.80 mm | 6 | 0.95 mm | - | 2.60 x 1.20 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC6-6X3) |
| `MST-CLCC6-6X4P3` | 6.22 x 4.32 mm | 6 | 1.27 mm | - | 2.25 x 2.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC6-6X4P3) |
| `MST-CLCC6-8P4X7P4` | 8.40 x 7.40 mm | 6 | 2.54 mm | - | 6.60 x 5.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC6-8P4X7P4) |
| `MST-CLCC8-5X4` | 4.80 x 4.10 mm | 8 | 0.65 mm | - | 3.20 x 1.80 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC8-5X4) |
| `MST-CLCC8-5X4P4` | 5.00 x 4.40 mm | 8 | 1.27 mm | - | 3.00 x 2.74 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC8-5X4P4) |
| `MST-CLCC8-6X6` | 5.85 x 5.85 mm | 8 | 1.27 mm | - | 4.30 x 3.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC8-6X6) |
| `MST-CLCC8-6X5` | 6.00 x 5.00 mm | 8 | 1.27 mm | - | 4.60 x 3.60 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC8-6X5) |
| `MST-CLCC8-9X9` | 9.00 x 9.00 mm | 8 | 2 mm | - | 7.00 x 7.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC8-9X9) |
| `MST-CLCC8-9P7X7P4` | 9.70 x 7.40 mm | 8 | 2.54 mm | - | 7.70 x 5.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC8-9P7X7P4) |
| `MST-CLCC10-5X3` | 4.80 x 2.90 mm | 10 | 0.5 mm | - | 2.60 x 1.60 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC10-5X3) |
| `MST-CLCC12-8P8X7` | 8.75 x 7.20 mm | 12 | 1.27 mm | - | 5.60 x 3.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC12-8P8X7) |
| `MST-CLCC14-10X7` | 10.07 x 7.20 mm | 14 | 1.27 mm | - | 5.60 x 3.55 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC14-10X7) |
| `MST-CLCC16-10P4X7` | 10.40 x 7.00 mm | 16 | 1.27 mm | - | 8.80 x 5.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC16-10P4X7) |
| `MST-CLCC16-7P6X7P6` | 7.62 x 7.62 mm | 16 | 0.5 mm | - | 4.06 x 4.06 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC16-7P6X7P6) |
| `MST-CLCC16-8X8` | 7.80 x 7.80 mm | 16 | 0.5 mm | - | 4.90 x 4.90 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC16-8X8) |
| `MST-CLCC20-7X7` | 7.00 x 7.00 mm | 20 | 1.27 mm | - | 4.00 x 4.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC20-7X7) |
| `MST-CLCC20-7P4X6P4` | 7.40 x 6.40 mm | 20 | 0.65 mm | - | 3.10 x 2.60 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC20-7P4X6P4) |
| `MST-CLCC20-9X9` | 8.90 x 8.90 mm | 20 | 1.27 mm | - | 5.80 x 5.80 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC20-9X9) |
| `MST-CLCC20-9X9-V2` | 9.00 x 9.00 mm | 20 | 1.27 mm | - | 4.60 x 4.60 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC20-9X9-V2) |
| `MST-CLCC24-10X10` | 10.16 x 10.16 mm | 24 | 1.27 mm | - | 5.20 x 5.20 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC24-10X10) |
| `MST-CLCC28-11P4X11P4` | 11.43 x 11.43 mm | 28 | 1.27 mm | - | 7.37 x 7.37 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC28-11P4X11P4) |
| `MST-CLCC32-10P7X10P7` | 10.67 x 10.67 mm | 32 | 1.02 mm | - | 6.73 x 6.73 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC32-10P7X10P7) |
| `MST-CLCC32-7X7` | 7.00 x 7.00 mm | 32 | 0.5 mm | - | 5.00 x 5.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC32-7X7) |
| `MST-CLCC32-8X8` | 8.00 x 8.00 mm | 32 | 0.8 mm | - | 5.30 x 5.30 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC32-8X8) |
| `MST-CLCC36-9P5X9` | 9.50 x 8.90 mm | 36 | 0.64 mm | - | 6.50 x 4.90 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC36-9P5X9) |
| `MST-CLCC48-11X11` | 10.85 x 10.85 mm | 48 | 0.8 mm | - | 7.50 x 7.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC48-11X11) |
| `MST-CLCC52-11X11` | 11.20 x 11.20 mm | 52 | 0.7 mm | - | 6.50 x 6.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC52-11X11) |
| `MST-CLCC64-12P7X12P7` | 12.70 x 12.70 mm | 64 | 1.02 mm | - | 7.62 x 7.62 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC64-12P7X12P7) |
| `MST-CLCC64-18X18` | 18.00 x 18.00 mm | 64 | 1 mm | 1.00 mm | 13.40 x 13.40 mm | 92% Black Alumina (Al2O3) HTCC Ceramic (Low-Reflectance Image Sensor / MEMS Grade) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CLCC64-18X18) |
| `MST-CSOP4-5X3` | 5.00 x 3.20 mm | 4 | 1.27 mm | - | 3.40 x 1.60 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP4-5X3) |
| `MST-CSOP8-10P3X8P4` | 10.30 x 8.40 mm | 8 | 1.27 mm | - | 7.00 x 6.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP8-10P3X8P4) |
| `CSOP-08B` | 11.00 x 11.00 mm | 8 | - | - | 3.00 x 2.74 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSOP-08B) |
| `CSOP-08U` | 11.00 x 11.00 mm | 8 | - | - | 3.00 x 2.74 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSOP-08U) |
| `MST-CSOP8-11P5X9P3` | 11.50 x 9.30 mm | 8 | 1.25 mm | - | 5.70 x 3.70 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP8-11P5X9P3) |
| `MST-CSOP8-5X4P4` | 5.00 x 4.40 mm | 8 | 1.27 mm | - | 3.00 x 2.74 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP8-5X4P4) |
| `MST-CSOP8-5X5` | 5.16 x 5.16 mm | 8 | 1.27 mm | - | 3.76 x 3.76 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP8-5X5) |
| `MST-CSOP8-5P4X5` | 5.40 x 4.90 mm | 8 | 1.27 mm | - | 3.80 x 3.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP8-5P4X5) |
| `MST-CSOP8-5P4X5P4` | 5.40 x 5.40 mm | 8 | 1.28 mm | - | 3.70 x 3.70 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP8-5P4X5P4) |
| `MST-CSOP8-5P7X5P7` | 5.70 x 5.70 mm | 8 | 1.27 mm | - | 3.10 x 1.75 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP8-5P7X5P7) |
| `MST-CSOP8-6X6` | 6.00 x 6.00 mm | 8 | 1.27 mm | - | 3.90 x 3.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP8-6X6) |
| `MST-CSOP8-6P3X6` | 6.30 x 5.85 mm | 8 | 1.27 mm | - | 4.90 x 4.45 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP8-6P3X6) |
| `MST-CSOP8-6P5X6P5` | 6.50 x 6.50 mm | 8 | 1 mm | - | 2.80 x 2.60 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP8-6P5X6P5) |
| `MST-CSOP8-8X6P5` | 7.80 x 6.50 mm | 8 | 1.27 mm | - | 4.50 x 4.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP8-8X6P5) |
| `CSOP-10L` | 12.50 x 12.25 mm | 10 | - | - | 5.75 x 4.25 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSOP-10L) |
| `MST-CSOP10-6P3X6P3` | 6.35 x 6.35 mm | 10 | 1.27 mm | - | 4.75 x 3.15 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP10-6P3X6P3) |
| `MST-CSOP10-6P5X6` | 6.50 x 6.00 mm | 10 | 1.3 mm | - | 5.30 x 4.80 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP10-6P5X6) |
| `MST-CSOP10-7P6X6P3` | 7.62 x 6.35 mm | 10 | 1.27 mm | - | 5.62 x 3.15 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP10-7P6X6P3) |
| `CSOP-14` | 16.80 x 15.50 mm | 14 | - | - | 4.50 x 2.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSOP-14) |
| `MST-CSOP14-20X11P4` | 19.90 x 11.40 mm | 14 | 2.54 mm | - | 16.20 x 7.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP14-20X11P4) |
| `MST-CSOP14-8P7X4P4` | 8.65 x 4.40 mm | 14 | 1.27 mm | - | 3.60 x 2.98 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP14-8P7X4P4) |
| `MST-CSOP14-9X6` | 9.00 x 6.00 mm | 14 | 1.27 mm | - | 4.50 x 2.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP14-9X6) |
| `MST-CSOP16-10P3X7P5` | 10.30 x 7.50 mm | 16 | 1.27 mm | - | 4.90 x 4.20 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP16-10P3X7P5) |
| `MST-CSOP16-10P5X5P4` | 10.50 x 5.40 mm | 16 | 1.27 mm | - | 1.60 x 2.20 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP16-10P5X5P4) |
| `MST-CSOP16-10P5X6P3` | 10.50 x 6.30 mm | 16 | 1.27 mm | - | 9.10 x 4.90 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP16-10P5X6P3) |
| `MST-CSOP16-10P5X7P5` | 10.50 x 7.50 mm | 16 | 1.27 mm | - | 5.00 x 3.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP16-10P5X7P5) |
| `MST-CSOP16-11P5X9P3` | 11.50 x 9.30 mm | 16 | 1 mm | - | 6.00 x 5.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP16-11P5X9P3) |
| `MST-CSOP16-11P7X7P5` | 11.70 x 7.50 mm | 16 | 0.9 mm | - | 5.00 x 3.20 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP16-11P7X7P5) |
| `MST-CSOP16-12P8X9P4` | 12.75 x 9.40 mm | 16 | 1.27 mm | - | 10.55 x 5.80 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP16-12P8X9P4) |
| `MST-CSOP16-5X4` | 4.90 x 3.90 mm | 16 | 0.64 mm | - | 3.60 x 2.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP16-5X4) |
| `MST-CSOP16-6X5P5` | 5.80 x 5.50 mm | 16 | 0.65 mm | - | 3.10 x 3.10 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP16-6X5P5) |
| `MST-CSOP16-8X7P4` | 7.80 x 7.40 mm | 16 | 1 mm | - | 4.20 x 4.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP16-8X7P4) |
| `MST-CSOP16-8X7P5` | 8.05 x 7.50 mm | 16 | 1 mm | - | 3.50 x 3.10 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP16-8X7P5) |
| `MST-CSOP16-9X6` | 9.00 x 6.00 mm | 16 | 1.27 mm | - | 4.50 x 2.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP16-9X6) |
| `MST-CSOP16-10X4` | 9.90 x 3.90 mm | 16 | 1.27 mm | - | 5.30 x 1.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP16-10X4) |
| `MST-CSOP18-11X8` | 11.18 x 7.87 mm | 18 | 1.27 mm | - | 6.60 x 4.57 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP18-11X8) |
| `MST-CSOP20-12P7X7P5` | 12.70 x 7.50 mm | 20 | 1.27 mm | - | 6.00 x 4.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP20-12P7X7P5) |
| `MST-CSOP20-13X12` | 12.90 x 11.90 mm | 20 | 1.25 mm | - | 8.35 x 5.55 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP20-13X12) |
| `MST-CSOP20-7X5P3` | 7.00 x 5.30 mm | 20 | 0.64 mm | - | 3.10 x 2.80 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP20-7X5P3) |
| `MST-CSOP22-29X18` | 29.00 x 18.00 mm | 22 | 2.54 mm | - | 25.00 x 14.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP22-29X18) |
| `MST-CSOP24-15P4X9P5` | 15.40 x 9.50 mm | 24 | 1.27 mm | - | 6.90 x 4.30 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP24-15P4X9P5) |
| `CSOP-24B` | 21.00 x 17.60 mm | 24 | - | - | 6.90 x 4.30 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSOP-24B) |
| `MST-CSOP24-8P6X6` | 8.60 x 6.20 mm | 24 | 0.65 mm | - | 6.90 x 2.90 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP24-8P6X6) |
| `MST-CSOP28-18X7P6` | 18.10 x 7.60 mm | 28 | 1.27 mm | - | 3.20 x 4.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP28-18X7P6) |
| `MST-CSOP28-18X12P6` | 18.15 x 12.60 mm | 28 | 1.25 mm | - | 5.30 x 5.30 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP28-18X12P6) |
| `MST-CSOP36-31X15` | 31.00 x 14.80 mm | 36 | 1.27 mm | - | 28.60 x 12.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP36-31X15) |
| `MST-CSOP36-38X22` | 38.40 x 21.80 mm | 36 | 1.27 mm | 1.50 mm | 28.60 x 12.40 mm | Black Alumina (Al2O3) HTCC Ceramic; MoCu30 Heat Sink Base; 4J29 Seal Ring; 4J42 Leads | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP36-38X22) |
| `MST-CSOP38-10X5` | 9.80 x 4.80 mm | 38 | 0.5 mm | - | 7.80 x 2.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP38-10X5) |
| `MST-CSOP42-26P4X16P5` | 26.35 x 16.50 mm | 42 | 1.25 mm | - | 6.60 x 6.60 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP42-26P4X16P5) |
| `MST-CSOP44-18P4X10` | 18.40 x 10.16 mm | 44 | 0.8 mm | - | 9.80 x 6.74 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP44-18P4X10) |
| `MST-CSOP48-15P8X9P7` | 15.75 x 9.65 mm | 48 | 0.65 mm | - | 6.73 x 3.56 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP48-15P8X9P7) |
| `MST-CSOP48-16X7P5` | 15.90 x 7.50 mm | 48 | 0.64 mm | - | 11.20 x 5.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP48-16X7P5) |
| `MST-CSOP48-18P4X13` | 18.40 x 13.00 mm | 48 | 0.5 mm | - | 5.60 x 5.60 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP48-18P4X13) |
| `MST-CSOP56-14P4X6` | 14.40 x 6.20 mm | 56 | 0.5 mm | - | 4.50 x 3.20 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP56-14P4X6) |
| `MST-CSOP64-44X18` | 43.80 x 17.80 mm | 64 | 1.27 mm | - | 40.80 x 13.70 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSOP64-44X18) |
| `MST-CQFP24-10X10` | 10.16 x 10.16 mm | 24 | 1.27 mm | - | 5.20 x 5.20 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP24-10X10) |
| `MST-CQFP24-7X7` | 6.80 x 6.80 mm | 24 | 0.65 mm | - | 3.30 x 3.30 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP24-7X7) |
| `MST-CQFP26-19P5X17P5` | 19.50 x 17.50 mm | 26 | 2.54 mm | - | 15.10 x 13.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP26-19P5X17P5) |
| `MST-CQFP28-12X12` | 12.00 x 12.00 mm | 28 | 1.27 mm | - | 7.60 x 7.60 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP28-12X12) |
| `MST-CQFP28-7X7` | 7.00 x 7.00 mm | 28 | 0.8 mm | - | 4.50 x 4.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP28-7X7) |
| `MST-CQFP32-9X9` | 8.90 x 8.90 mm | 32 | 0.8 mm | - | 5.60 x 5.60 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP32-9X9) |
| `MST-CQFP40-10X10` | 10.00 x 10.00 mm | 40 | 0.8 mm | - | 8.50 x 8.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP40-10X10) |
| `MST-CQFP40-14P6X14P6` | 14.60 x 14.60 mm | 40 | 1.27 mm | - | 4.80 x 4.80 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP40-14P6X14P6) |
| `MST-CQFP44-10X10` | 10.00 x 10.00 mm | 44 | 0.8 mm | - | 6.10 x 6.10 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP44-10X10) |
| `MST-CQFP48-14X14` | 14.22 x 14.22 mm | 48 | 1 mm | - | 6.00 x 6.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP48-14X14) |
| `MST-CQFP48-7X7` | 7.00 x 7.00 mm | 48 | 0.5 mm | - | 4.50 x 4.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP48-7X7) |
| `MST-CQFP48-8X8` | 8.00 x 8.00 mm | 48 | 0.5 mm | - | 4.70 x 4.70 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP48-8X8) |
| `MST-CQFP64-11X11` | 11.20 x 11.20 mm | 64 | 0.5 mm | - | 7.80 x 7.80 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP64-11X11) |
| `MST-CQFP64-14P6X14P6` | 14.60 x 14.60 mm | 64 | 0.8 mm | - | 5.70 x 5.70 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP64-14P6X14P6) |
| `MST-CQFP64-18P5X18P5` | 18.46 x 18.46 mm | 64 | 1 mm | - | 9.30 x 9.30 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP64-18P5X18P5) |
| `MST-CQFP68-22P4X22P4` | 22.35 x 22.35 mm | 68 | 1.27 mm | - | 20.00 x 20.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP68-22P4X22P4) |
| `MST-CQFP100-14X14` | 14.00 x 14.00 mm | 100 | 0.5 mm | - | 7.80 x 7.80 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP100-14X14) |
| `MST-CQFP100-18P5X18P5` | 18.50 x 18.50 mm | 100 | 0.5 mm | - | 7.65 x 7.65 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP100-18P5X18P5) |
| `MST-CQFP128-39P7X26` | 39.70 x 25.90 mm | 128 | 0.8 mm | - | 30.80 x 17.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP128-39P7X26) |
| `MST-CQFP132-25X25` | 25.00 x 25.00 mm | 132 | 0.65 mm | - | 20.00 x 20.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP132-25X25) |
| `MST-CQFP140-20X20` | 20.00 x 20.00 mm | 140 | 0.5 mm | - | 15.00 x 15.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP140-20X20) |
| `CQFP144-01` | 19.00 x 19.00 mm | 144 | 0.5 mm | 1.5 mm | 12.00 x 12.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CQFP144-01) |
| `MST-CQFP144-20X20` | 20.00 x 20.00 mm | 144 | 0.5 mm | - | 7.60 x 7.60 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP144-20X20) |
| `MST-CQFP144-26P7X26P7` | 26.67 x 26.67 mm | 144 | 0.64 mm | - | 9.53 x 9.53 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP144-26P7X26P7) |
| `MST-CQFP176-24X24` | 24.00 x 24.00 mm | 176 | 0.5 mm | - | 10.50 x 10.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP176-24X24) |
| `MST-CQFP180-33X33` | 33.20 x 33.20 mm | 180 | 0.65 mm | - | 27.00 x 27.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP180-33X33) |
| `MST-CQFP240-32X32` | 32.00 x 32.00 mm | 240 | 0.5 mm | - | 9.15 x 9.15 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CQFP240-32X32) |
| `MST-CDIP8-10X8-V2` | 10.08 x 7.87 mm | 8 | 2.54 mm | - | 5.59 x 4.42 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP8-10X8-V2) |
| `MST-CDIP8-13X7P4` | 13.20 x 7.40 mm | 8 | 2.54 mm | - | 9.10 x 3.90 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP8-13X7P4) |
| `MST-CDIP8-20X12P4` | 19.90 x 12.40 mm | 8 | 2.54 mm | - | 16.20 x 7.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP8-20X12P4) |
| `MST-CDIP8-9P7X7P4` | 9.70 x 7.40 mm | 8 | 2.54 mm | - | 7.70 x 5.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP8-9P7X7P4) |
| `MST-CDIP8-10X8` | 9.76 x 7.87 mm | 8 | 2.54 mm | - | 7.50 x 5.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP8-10X8) |
| `MST-CDIP14-19X7P4` | 19.00 x 7.40 mm | 14 | 2.5 mm | - | 5.60 x 3.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP14-19X7P4) |
| `MST-CDIP14-20X11P4` | 19.90 x 11.40 mm | 14 | 2.54 mm | - | 16.20 x 7.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP14-20X11P4) |
| `MST-CDIP16-20X12P4` | 19.90 x 12.40 mm | 16 | 2.54 mm | - | 16.20 x 7.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP16-20X12P4) |
| `MST-CDIP16-20P3X7P4` | 20.32 x 7.37 mm | 16 | 2.54 mm | - | 13.81 x 4.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP16-20P3X7P4) |
| `MST-CDIP16-20P3X7P5` | 20.32 x 7.50 mm | 16 | 2.54 mm | - | 8.90 x 4.39 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP16-20P3X7P5) |
| `MST-CDIP16-21P6X15P5` | 21.59 x 15.49 mm | 16 | 2.54 mm | - | 16.51 x 11.18 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP16-21P6X15P5) |
| `MST-CDIP18-24X15` | 24.00 x 14.80 mm | 18 | 2.54 mm | - | 19.00 x 10.60 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP18-24X15) |
| `MST-CDIP24-30X15P5` | 30.16 x 15.50 mm | 24 | 2.54 mm | - | 6.40 x 6.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP24-30X15P5) |
| `MST-CDIP24-30P5X15P5` | 30.48 x 15.50 mm | 24 | 2.54 mm | - | 10.00 x 8.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP24-30P5X15P5) |
| `MST-CDIP28-37X22P7` | 36.80 x 22.73 mm | 28 | 2.54 mm | - | 34.30 x 18.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP28-37X22P7) |
| `MST-CDIP32-44X27P7` | 43.84 x 27.69 mm | 32 | 2.54 mm | - | 41.02 x 21.84 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP32-44X27P7) |
| `MST-CDIP40-53X27P7` | 53.20 x 27.70 mm | 40 | 2.54 mm | - | 49.50 x 22.10 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP40-53X27P7) |
| `MST-CDIP48-61X15P6` | 60.96 x 15.61 mm | 48 | 2.54 mm | - | 6.35 x 6.35 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CDIP48-61X15P6) |
| `MST-CPGA16-18X18` | 18.00 x 18.00 mm | 16 | 2.54 mm | - | 14.20 x 14.20 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CPGA16-18X18) |
| `MST-CPGA17-18X18` | 18.00 x 18.00 mm | 17 | 2.54 mm | - | 14.25 x 14.25 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CPGA17-18X18) |
| `MST-CPGA26-24X24` | 24.00 x 24.00 mm | 26 | 2.54 mm | - | 15.80 x 15.80 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CPGA26-24X24) |
| `MST-CPGA28-40X19P5` | 40.00 x 19.50 mm | 28 | 2.54 mm | - | 24.80 x 17.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CPGA28-40X19P5) |
| `MST-CPGA32-22X22` | 22.00 x 22.00 mm | 32 | 1.27 mm | - | 20.40 x 19.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CPGA32-22X22) |
| `MST-CPGA32-23X23` | 22.86 x 22.86 mm | 32 | 2.54 mm | - | 18.96 x 18.96 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CPGA32-23X23) |
| `MST-CPGA36-24X24` | 24.00 x 24.00 mm | 36 | 1.27 mm | 1.50 mm | 13.70 x 20.20 mm | 92% Black Alumina (Al2O3) HTCC Ceramic; 4J42 Seal Ring & Pins | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CPGA36-24X24) |
| `MST-CPGA68-29X29` | 29.00 x 29.00 mm | 68 | 2.54 mm | - | 14.00 x 14.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CPGA68-29X29) |
| `MST-CPGA84-28X28` | 27.90 x 27.90 mm | 84 | 2.54 mm | - | 10.10 x 10.10 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CPGA84-28X28) |
| `MST-CPGA100-33P3X33P3` | 33.30 x 33.30 mm | 100 | 2.54 mm | - | 14.50 x 14.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CPGA100-33P3X33P3) |
| `MST-CPGA168-45X45` | 45.00 x 45.00 mm | 168 | 2.54 mm | - | 39.00 x 39.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CPGA168-45X45) |
| `MST-CPGA181-40X40` | 40.00 x 40.00 mm | 181 | 2.54 mm | - | 12.00 x 12.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CPGA181-40X40) |
| `MST-CPGA360-48X48` | 48.00 x 48.00 mm | 360 | 1.27 mm | - | 38.00 x 38.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CPGA360-48X48) |
| `MST-CBGA100-14P6X14P6` | 14.60 x 14.60 mm | 100 | 1.27 mm | - | 9.00 x 9.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CBGA100-14P6X14P6) |
| `MST-CBGA181-40X40` | 40.00 x 40.00 mm | 181 | 2.54 mm | - | 12.00 x 12.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CBGA181-40X40) |
| `MST-CBGA242-16X11` | 16.10 x 11.10 mm | 242 | 0.8 mm | - | 14.20 x 9.20 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CBGA242-16X11) |
| `MST-CBGA376-23X23` | 23.00 x 23.00 mm | 376 | 1.27 mm | - | 7.50 x 7.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CBGA376-23X23) |
| `MST-CBGA400-21X21` | 21.00 x 21.00 mm | 400 | 1 mm | - | 8.00 x 8.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CBGA400-21X21) |
| `MST-CBGA470-21X16` | 21.00 x 16.00 mm | 470 | 0.8 mm | - | 19.60 x 14.60 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CBGA470-21X16) |
| `MST-CBGA484-29X29` | 29.00 x 29.00 mm | 484 | 1.27 mm | - | 11.60 x 11.60 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CBGA484-29X29) |
| `MST-CBGA496-31P5X31P5` | 31.50 x 31.50 mm | 496 | 1.27 mm | - | 13.00 x 13.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CBGA496-31P5X31P5) |
| `MST-CBGA1600-78P6X67P6` | 78.60 x 67.60 mm | 1600 | 0.3 mm | - | 39.00 x 27.80 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CBGA1600-78P6X67P6) |
| `BGA1313-256BALLS` | 13.00 x 13.00 mm | 256 | 0.7 mm | 3 mm | 8.00 x 8.00 mm | Open-Cavity BGA Substrate | - | - | [View](https://mstchip.com/store/empty-ic-packages/BGA1313-256BALLS) |
| `BGA2020-512BALLS` | 20.00 x 20.00 mm | 512 | 0.7 mm | 3 mm | 16.00 x 16.00 mm | Open-Cavity BGA Substrate | - | - | [View](https://mstchip.com/store/empty-ic-packages/BGA2020-512BALLS) |
| `MST-CFP8-5X4` | 5.00 x 4.00 mm | 8 | 1.27 mm | - | 2.40 x 1.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CFP8-5X4) |
| `MST-CFP10-7P3X6P3` | 7.30 x 6.30 mm | 10 | 1.27 mm | - | 4.70 x 3.30 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CFP10-7P3X6P3) |
| `MST-CFP14-10P5X10P5` | 10.50 x 10.50 mm | 14 | 1.27 mm | - | 5.60 x 3.80 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CFP14-10P5X10P5) |
| `MST-CFP16-10P4X7P5` | 10.45 x 7.45 mm | 16 | 1.27 mm | - | 7.20 x 4.33 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CFP16-10P4X7P5) |
| `MST-CFP16-11X9P6` | 11.01 x 9.63 mm | 16 | 1.27 mm | - | 6.80 x 5.20 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CFP16-11X9P6) |
| `MST-CFP16-12X9P4` | 11.90 x 9.40 mm | 16 | 1.25 mm | - | 3.70 x 3.70 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CFP16-12X9P4) |
| `MST-CFP20-13X12` | 12.80 x 11.87 mm | 20 | 1.25 mm | - | 7.38 x 5.19 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CFP20-13X12) |
| `MST-CFP28-18X10P7` | 17.90 x 10.65 mm | 28 | 1.27 mm | - | 7.20 x 4.33 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CFP28-18X10P7) |
| `MST-CFP64-28X11` | 28.00 x 10.95 mm | 64 | 0.8 mm | - | 26.00 x 8.95 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CFP64-28X11) |
| `MST-MCMBGA-10X10-4G` | 10.00 x 10.00 mm | - | 0.8/1.0 mm | - | 7.60 x 7.60 mm | HTCC Alumina (Al2O3) Ceramic (0-4 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-MCMBGA-10X10-4G) |
| `MST-MCMBGA-10X10-4G-V2` | 10.10 x 10.10 mm | - | 0.8/1.0 mm | - | 7.60 x 7.60 mm | HTCC Alumina (Al2O3) Ceramic (0-4 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-MCMBGA-10X10-4G-V2) |
| `MST-MCMBGA-14X8P5-22G` | 14.20 x 8.50 mm | - | 0.8 mm | - | 12.60 x 6.90 mm | HTCC Alumina (Al2O3) Ceramic (0-22 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-MCMBGA-14X8P5-22G) |
| `MST-MCMBGA-15X9P8-20G` | 15.00 x 9.75 mm | - | 0.75 mm | - | 13.10 x 7.85 mm | HTCC Alumina (Al2O3) Ceramic (0-20 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-MCMBGA-15X9P8-20G) |
| `MST-MCMBGA-16X11-40G` | 16.10 x 11.10 mm | - | 0.8 mm | - | 14.20 x 9.20 mm | HTCC Alumina (Al2O3) Ceramic (0-40 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-MCMBGA-16X11-40G) |
| `MST-MCMBGA-21X16-20G` | 21.00 x 16.00 mm | - | 0.8 mm | - | 19.10 x 14.10 mm | HTCC Alumina (Al2O3) Ceramic (0-20 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-MCMBGA-21X16-20G) |
| `MST-MCMBGA-22P5X15-20G` | 22.50 x 15.00 mm | - | 0.75 mm | - | 20.60 x 13.10 mm | HTCC Alumina (Al2O3) Ceramic (0-20 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-MCMBGA-22P5X15-20G) |
| `MST-MCMBGA-25P6X21-20G` | 25.60 x 20.80 mm | - | 0.8 mm | - | 23.70 x 18.90 mm | HTCC Alumina (Al2O3) Ceramic (0-20 GHz) | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-MCMBGA-25P6X21-20G) |
| `CSMD-3-0.5` | 10.20 x 7.50 mm | - | - | - | 5.40 x 4.05 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSMD-3-0.5) |
| `CSMD-3-1.0` | 15.88 x 11.43 mm | - | - | - | 8.40 x 8.20 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSMD-3-1.0) |
| `CSMD-2-0.1` | 6.00 x 3.50 mm | - | - | - | 2.40 x 2.40 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSMD-2-0.1) |
| `CSMD-2-0.2` | 7.95 x 5.50 mm | - | - | - | 3.20 x 3.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSMD-2-0.2) |
| `CSMD-2-0.3` | 8.00 x 6.00 mm | - | - | - | 4.50 x 4.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSMD-2-0.3) |
| `MST-CSNS20-10P6X10P6` | 10.60 x 10.60 mm | 20 | 1.27 mm | - | 7.50 x 7.50 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSNS20-10P6X10P6) |
| `MST-CSNS20-7X7` | 7.00 x 7.00 mm | 20 | 1.27 mm | - | 4.00 x 4.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSNS20-7X7) |
| `MST-CSNS28-13X7P6` | 12.80 x 7.60 mm | 28 | 0.8 mm | - | 9.50 x 4.00 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSNS28-13X7P6) |
| `MST-CSNS28-9X9` | 9.20 x 9.20 mm | 28 | 1.02 mm | - | 6.30 x 6.30 mm | HTCC Alumina (Al2O3) Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/MST-CSNS28-9X9) |
| `MST-OPT42-25X24` | 25.00 x 23.50 mm | 42 | 1 mm | 3.50 mm | 23.00 x 21.50 mm | WCu15 High-Thermal Base; Kovar (4J29) Frame; 4J42 Leads; Al2O3 Ceramic Feedthroughs | [`MST-OPTLID-25X24`](https://mstchip.com/store/ic-package-lids/MST-OPTLID-25X24) | - | [View](https://mstchip.com/store/empty-ic-packages/MST-OPT42-25X24) |

## 2. Matching Ceramic, Kovar & Optical Window Lids (`11` models)

| Lid Code | Type | Lid Size | Material / Adhesive / Optical Notes | Spec Page |
|---|---|---|---|---|
| `PCLID0303` | B-stage adhesive ceramic flat lid | 2.90 x 2.90 mm | Black alumina (Al2O3) ceramic | [View](https://mstchip.com/store/ic-package-lids/PCLID0303) |
| `PCLID0404` | B-stage adhesive ceramic flat lid | 3.90 x 3.90 mm | Black alumina (Al2O3) ceramic | [View](https://mstchip.com/store/ic-package-lids/PCLID0404) |
| `PCLID0505` | B-stage adhesive ceramic flat lid | 4.90 x 4.90 mm | Black alumina (Al2O3) ceramic | [View](https://mstchip.com/store/ic-package-lids/PCLID0505) |
| `PCLID0606` | B-stage adhesive ceramic flat lid | 5.90 x 5.90 mm | Black alumina (Al2O3) ceramic | [View](https://mstchip.com/store/ic-package-lids/PCLID0606) |
| `PCLID0707` | B-stage adhesive ceramic flat lid | 6.90 x 6.90 mm | Black alumina (Al2O3) ceramic | [View](https://mstchip.com/store/ic-package-lids/PCLID0707) |
| `PCLID0808` | B-stage adhesive ceramic flat lid | 7.90 x 7.90 mm | Black alumina (Al2O3) ceramic | [View](https://mstchip.com/store/ic-package-lids/PCLID0808) |
| `PCLID0909` | B-stage adhesive ceramic flat lid | 8.90 x 8.90 mm | Black alumina (Al2O3) ceramic | [View](https://mstchip.com/store/ic-package-lids/PCLID0909) |
| `PCLID1010` | B-stage adhesive ceramic flat lid | 9.90 x 9.90 mm | Black alumina (Al2O3) ceramic | [View](https://mstchip.com/store/ic-package-lids/PCLID1010) |
| `PCLID1212` | B-stage adhesive ceramic flat lid | 11.85 x 11.85 mm | Black alumina (Al2O3) ceramic | [View](https://mstchip.com/store/ic-package-lids/PCLID1212) |
| `QFN77LIDKAU` | Kovar flat lid with Au80Sn20 solder | 6.90 x 6.90 mm | Kovar (Fe-Ni-Co), Ni/Au plated, Au80Sn20 eutectic solder preform | [View](https://mstchip.com/store/ic-package-lids/QFN77LIDKAU) |
| `MST-OPTLID-25X24` | Hermetic Sapphire Optical Window Lid (Kovar 4J29 + Au80Sn20) | 25.00 x 23.50 mm | Kovar (4J29) frame + 1.00 mm Sapphire optical window (15.60 x 14.50 mm clear aperture, Au80Sn20 brazed) | [View](https://mstchip.com/store/ic-package-lids/MST-OPTLID-25X24) |

## 3. Unbranded QFN / QFP / SOIC Test & Burn-In Sockets (`8` standard & custom drawing RFQ outlines)

> All listed test sockets are quoted **unbranded** as commercial-standard footprints or custom made-to-drawing fixtures from MOQ 1 (maker, mechanical drawing and contact ratings confirmed in the written quotation).

| Socket RFQ Code | Supply Basis | Target Package | Dimensions | Contact & Socket Spec | Spec / RFQ Page |
|---|---|---|---|---|---|
| `SKT-QFN16-3X3` | Standard / custom drawing RFQ | QFN16 | Body 3 × 3 mm | 0.5 mm pitch; lidded clamshell; BeCu contacts, Au over Ni | [View](https://mstchip.com/store/ic-test-sockets/SKT-QFN16-3X3) |
| `SKT-QFN24-4X4` | Standard / custom drawing RFQ | QFN24 | Body 4 × 4 mm | 0.5 mm pitch; lidded clamshell; BeCu contacts, Au over Ni | [View](https://mstchip.com/store/ic-test-sockets/SKT-QFN24-4X4) |
| `SKT-QFN32-5X5` | Standard / custom drawing RFQ | QFN32 | Body 5 × 5 mm | 0.5 mm pitch; lidded clamshell; BeCu contacts, Au over Ni | [View](https://mstchip.com/store/ic-test-sockets/SKT-QFN32-5X5) |
| `SKT-QFN48-6X6` | Standard / custom drawing RFQ | QFN48 | Body 6 × 6 mm | 0.4 mm pitch; lidded clamshell; BeCu contacts, Au over Ni | [View](https://mstchip.com/store/ic-test-sockets/SKT-QFN48-6X6) |
| `SKT-QFN48-7X7` | Standard / custom drawing RFQ | QFN48 | Body 7 × 7 mm | 0.5 mm pitch; lidded clamshell; BeCu contacts, Au over Ni | [View](https://mstchip.com/store/ic-test-sockets/SKT-QFN48-7X7) |
| `SKT-QFN64-9X9` | Standard / custom drawing RFQ | QFN64 | Body 9 × 9 mm | 0.5 mm pitch; lidded clamshell; BeCu contacts, Au over Ni | [View](https://mstchip.com/store/ic-test-sockets/SKT-QFN64-9X9) |
| `SKT-QFP64-BURN` | Standard / custom drawing RFQ | QFP64 (LQFP/TQFP) | Body 10 × 10 mm | 0.5 mm pitch; open-top pinch type | [View](https://mstchip.com/store/ic-test-sockets/SKT-QFP64-BURN) |
| `SKT-SOP8-DIP` | Standard / custom drawing RFQ | SOIC8 150 mil | Body 3.9 mm | 1.27 mm pitch; ZIF open-top; DIP8 plug | [View](https://mstchip.com/store/ic-test-sockets/SKT-SOP8-DIP) |

## 4. Related Engineering Selection Guides

- [How to Choose an Open-Cavity IC Package & Matching Lid: 12 Ceramic & LCP Families (236 Outlines)](https://mstchip.com/community/t/20-how-to-choose-an-open-cavity-ic-package-and-matching-lid-a-5)
- [Open-Cavity QFN Package Suppliers (MOQ 10 Comparison & Online USD Direct Buy)](https://mstchip.com/buying-guides/open-cavity-qfn-package-suppliers-moq-10-comparison)
- [Open-Cavity IC Packages Selection Guide](https://mstchip.com/buying-guides/empty-ic-packages-guide)
- [Open-Cavity Package & Lid Sealing Guide (B-Stage Epoxy vs. AuSn Eutectic)](https://mstchip.com/buying-guides/open-cavity-ic-package-lid-selection)
- [QFN Test Socket Selection Guide](https://mstchip.com/buying-guides/qfn-test-socket-guide)
- [Configured Prototype Packaging Kits (Package + Lid + Socket)](https://mstchip.com/store/prototype-packaging-kits)

Machine-readable CSV datasets: [`data/open-cavity-ic-packages.csv`](../data/open-cavity-ic-packages.csv) (`236` rows) and [`data/ic-package-lids-and-sockets.csv`](../data/ic-package-lids-and-sockets.csv) (`11` lids + `8` sockets).

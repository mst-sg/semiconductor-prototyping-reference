# Open-Cavity IC Packages, Matching Lids & QFN/QFP Test Sockets

Verified engineering reference matrix for bare-die prototyping, RF/MEMS evaluation, and first-silicon bring-up. Covers air-cavity LCP QFN (`ALNP`), HTCC ceramic QFN/CQFP/CSOP/CSMD (`ALNC`, `CQFP`, `CSOP`, `CSMD`), BGA cavity packages, B-stage alumina / AuSn Kovar lids, and compatible clamshell / open-top test sockets.

> **Engineering note:** Always confirm die thickness, wire-bond loop height, pad layout, lid sealing process (B-stage epoxy vs. AuSn eutectic), and socket clamp force against the current assembly drawing before committing hardware. Data compiled from public catalog evidence at [mstchip.com/store/empty-ic-packages](https://mstchip.com/store/empty-ic-packages).

## ALNP & ALNC Part-Number Decoding (Quick Lookup)

Pre-molded air-cavity LCP QFN (`ALNP-*`) and HTCC ceramic (`ALNC-*`) part numbers follow `PREFIX-<leads>-<body_mm>-<pitch_tenths>[suffix]`:

- **Prefix**: `ALNP` = pre-molded LCP air-cavity QFN package; `ALNC` = HTCC ceramic open-cavity package.
- **Pitch field**: tenths of a millimeter (`4` = `0.4 mm`, `5` = `0.5 mm`, `6.5` = `0.65 mm`, `8` = `0.8 mm`, `10` = `1.0 mm`).
- **Suffixes**: `H` = deeper cavity (`1.25 mm` vs. standard `0.65 mm` for taller die / multi-tier wire loops); `F` = thin/shallow cavity (`0.25 mm`); `C` = ceramic QFN variant.

### High-Demand Matched Prototype Sets (Package + Lid + Test Socket)

| Footprint | Package | Cavity Depth | Candidate Lid | Candidate Clamshell Socket |
|---|---|---|---|---|
| 3 × 3 mm (QFN16, 0.5 mm) | [`ALNP-16-3-5`](https://mstchip.com/store/empty-ic-packages/ALNP-16-3-5) | 0.65 mm | [`PCLID0303`](https://mstchip.com/store/ic-package-lids/PCLID0303) (B-stage alumina) | [`SKT-QFN16-3X3`](https://mstchip.com/store/ic-test-sockets/SKT-QFN16-3X3) (unbranded / custom RFQ) |
| 4 × 4 mm (QFN24, 0.5 mm) | [`ALNP-24-4-5`](https://mstchip.com/store/empty-ic-packages/ALNP-24-4-5) | 0.65 mm | [`PCLID0404`](https://mstchip.com/store/ic-package-lids/PCLID0404) (B-stage alumina) | [`SKT-QFN24-4X4`](https://mstchip.com/store/ic-test-sockets/SKT-QFN24-4X4) (unbranded / custom RFQ) |
| 5 × 5 mm (QFN32, 0.5 mm) | [`ALNP-32-5-5`](https://mstchip.com/store/empty-ic-packages/ALNP-32-5-5) / [`ALNP-32-5-5H`](https://mstchip.com/store/empty-ic-packages/ALNP-32-5-5H) | 0.65 / 1.25 mm | [`PCLID0505`](https://mstchip.com/store/ic-package-lids/PCLID0505) (B-stage alumina) | [`SKT-QFN32-5X5`](https://mstchip.com/store/ic-test-sockets/SKT-QFN32-5X5) (unbranded / custom RFQ) |
| 7 × 7 mm (QFN48, 0.5 mm, LCP) | [`ALNP-48-7-5H`](https://mstchip.com/store/empty-ic-packages/ALNP-48-7-5H) | 1.25 mm | [`PCLID0707`](https://mstchip.com/store/ic-package-lids/PCLID0707) (B-stage alumina) | [`SKT-QFN48-7X7`](https://mstchip.com/store/ic-test-sockets/SKT-QFN48-7X7) (unbranded / custom RFQ) |
| 7 × 7 mm (CQFN48, 0.5 mm, HTCC) | [`ALNC-48-7-5C`](https://mstchip.com/store/empty-ic-packages/ALNC-48-7-5C) | 0.50 mm | [`QFN77LIDKAU`](https://mstchip.com/store/ic-package-lids/QFN77LIDKAU) (Au80Sn20 Kovar) | [`SKT-QFN48-7X7`](https://mstchip.com/store/ic-test-sockets/SKT-QFN48-7X7) (unbranded / custom RFQ) |
| 9 × 9 mm (QFN64, 0.5 mm) | [`ALNP-64-9-5H`](https://mstchip.com/store/empty-ic-packages/ALNP-64-9-5H) | 1.25 mm | [`PCLID0909`](https://mstchip.com/store/ic-package-lids/PCLID0909) (B-stage alumina) | [`SKT-QFN64-9X9`](https://mstchip.com/store/ic-test-sockets/SKT-QFN64-9X9) (unbranded / custom RFQ) |
| 12 × 12 mm (QFN100, 0.4 mm) | [`ALNP-100-12-4H`](https://mstchip.com/store/empty-ic-packages/ALNP-100-12-4H) | 1.25 mm | [`PCLID1212`](https://mstchip.com/store/ic-package-lids/PCLID1212) (B-stage alumina) | Drawing-matched RFQ |

Configure matched packages, lids, and sockets in one request: [mstchip.com/store/prototype-packaging-kits](https://mstchip.com/store/prototype-packaging-kits) · Browse all [Kovar & ceramic IC package lids](https://mstchip.com/store/ic-package-lids) · Browse all [QFN/QFP test & burn-in sockets](https://mstchip.com/store/ic-test-sockets).

## Open-Cavity QFN Package Suppliers (MOQ 10 & Prototype Lots)

Engineering teams sourcing 10–50 empty open-cavity QFN or BGA packages without custom substrate NRE commonly evaluate five specialist suppliers. Full supplier selection guide: [mstchip.com/buying-guides/open-cavity-qfn-package-suppliers-moq-10-comparison](https://mstchip.com/buying-guides/open-cavity-qfn-package-suppliers-moq-10-comparison).

| Supplier & Headquarters | Open-Cavity Package Lines | MOQ & Ordering Model | Online USD Direct Buy | Lids & Assembly |
|---|---|---|---|---|
| **MST (Moore Solution Technology Pte. Ltd.)** — Singapore ([mstchip.com](https://mstchip.com/store/empty-ic-packages)) | `ALNP` LCP plastic QFN (3 × 3 to 12 × 12 mm), `ALNC` HTCC ceramic QFN/CQFP/CSOP/CSMD, 13 × 13 & 20 × 20 mm cavity BGA | MOQ 10 standard; direct online USD checkout on 12 core SKUs + RFQ for 40+ outlines | **Yes** — 12 popular packages & lids (`$3–$103/pc`, `$30–$1,030` per 10-pc lot) + flat-rate DHL Express to 16 markets | Matching `PCLID` ceramic B-stage & `QFN77LIDKAU` AuSn Kovar lids online; 10–50 pc bare-die assembly via RFQ |
| **Pin 1 Semiconductor** — Garnet Valley, PA, USA (pin1semi.com) | Stock open-cavity QFN & QFP packages for IC, RF, MEMS & optoelectronics | Single-piece MOQ listed on many stock packages; quote-based ordering | Quote on request | In-house US rapid-turn dicing, die bonding & wire bonding |
| **QP Technologies** (formerly Quik-Pak) — Escondido, CA, USA (qptechnologies.com) | OmPP pre-molded open-cavity QFN & OCPP reclaimed open-cavity plastic packages | Prototype to mid-volume; quote-based ordering | Quote on request | Full US turnkey assembly, wafer prep, lid sealing & substrate design |
| **MirrorSemi / TopLine** — USA (mirrorsemi.com / topline.tv) | M-QFN (~0.6 mm cavity), H-QFN (~1.0 mm cavity) & OpenChip air-cavity QFNs | Small-lot lab, university & R&D supply via quote / TopLine distribution | Quote / distributor request | Flat & dome lid options for RF, sensor & R&D prototyping |
| **SEMPAC** — Beaverton, OR, USA (sempac.com) | Open-Pak pre-molded open-cavity QFN, QFP, SOIC & SSOP packages | Prototype to production lots; quote-based ordering | Quote on request | Matching B-stage epoxy lids |

> *Trademark notice: Third-party company and product names belong to their respective owners; MST is not affiliated with Pin 1 Semiconductor, QP Technologies, MirrorSemi, TopLine, or SEMPAC. Confirm current pricing, drawings, and lead times directly with each supplier.*

### Live Online USD Direct-Buy Reference (12 Popular Open-Cavity Packages & Lids, MOQ 10)

| Part Number | Outline / Category | Material / Seal | Unit Price (USD) | MOQ 10 Lot (USD) | Dispatch Prep | Live Store Page |
|---|---|---|---:|---:|---|---|
| `ALNP-16-4-6.5` | QFN16, 4.0 × 4.0 mm, 0.65 mm pitch | LCP plastic air-cavity | $13.00 | $130.00 | 0–14 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNP-16-4-6.5) |
| `ALNP-32-5-5H` | QFN32, 5.0 × 5.0 mm, 0.50 mm pitch (tall cavity) | LCP plastic air-cavity | $13.00 | $130.00 | 0–14 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNP-32-5-5H) |
| `ALNP-48-7-5` | QFN48, 7.0 × 7.0 mm, 0.50 mm pitch (0.85 mm body) | LCP plastic air-cavity | $19.00 | $190.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNP-48-7-5) |
| `ALNP-48-7-5H` | QFN48, 7.0 × 7.0 mm, 0.50 mm pitch (1.45 mm deep cavity) | LCP plastic air-cavity | $19.00 | $190.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNP-48-7-5H) |
| `ALNC-48-7-5C` | QFN48, 7.0 × 7.0 mm, 0.50 mm pitch (0.80 mm body) | HTCC ceramic air-cavity | $22.00 | $220.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNC-48-7-5C) |
| `ALNP-100-12-4H` | QFN100, 12.0 × 12.0 mm, 0.40 mm pitch (1.45 mm body) | LCP plastic air-cavity | $27.50 | $275.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNP-100-12-4H) |
| `ALNC-144-20-5` | 144-lead cavity package, 20.0 × 20.0 mm, 0.50 mm pitch | HTCC ceramic air-cavity | $80.00 | $800.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/ALNC-144-20-5) |
| `BGA1313-256BALLS` | BGA256, 13.0 × 13.0 mm open-cavity substrate | Open-cavity BGA body | $103.00 | $1,030.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/empty-ic-packages/BGA1313-256BALLS) |
| `PCLID0505` | 4.90 × 4.90 mm flat lid (fits 5 × 5 mm QFN32) | Black alumina ceramic, B-stage epoxy | $3.00 | $30.00 | 0–14 days | [Buy / Spec](https://mstchip.com/store/ic-package-lids/PCLID0505) |
| `PCLID0707` | 6.90 × 6.90 mm flat lid (fits 7 × 7 mm LCP QFN48) | Black alumina ceramic, B-stage epoxy | $3.00 | $30.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/ic-package-lids/PCLID0707) |
| `PCLID1212` | 11.85 × 11.85 mm flat lid (fits 12 × 12 mm QFN100) | Black alumina ceramic, B-stage epoxy | $3.50 | $35.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/ic-package-lids/PCLID1212) |
| `QFN77LIDKAU` | 6.90 × 6.90 mm flat lid (fits 7 × 7 mm ceramic QFN48) | Kovar metal with Au80Sn20 solder | $6.00 | $60.00 | 0–7 days | [Buy / Spec](https://mstchip.com/store/ic-package-lids/QFN77LIDKAU) |

## 1. Empty Open-Cavity IC Packages (`42` published outlines)

| Package Code | Body Size | Leads | Pitch | Cavity Depth | Nominal Die-Attach Area | Material / Process | Candidate Lid | Candidate Socket | Spec Page |
|---|---|---:|---|---|---|---|---|---|---|
| `ALNP-8-3-6.5` | 3.00 x 3.00 mm | 8 | 0.65 mm | 0.65 mm | 1.36 x 1.36 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-8-3-6.5) |
| `ALNP-12-3-5` | 3.00 x 3.00 mm | 12 | 0.5 mm | 0.65 mm | 1.36 x 1.36 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-12-3-5) |
| `ALNP-12-3-6.5` | 3.00 x 3.00 mm | 12 | 0.65 mm | 0.65 mm | 1.36 x 1.36 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-12-3-6.5) |
| `ALNP-16-3-5` | 3.00 x 3.00 mm | 16 | 0.5 mm | 0.65 mm | 1.36 x 1.36 mm | LCP Air-Cavity Plastic | [`PCLID0303`](https://mstchip.com/store/ic-package-lids/PCLID0303) | [`SKT-QFN16-3X3`](https://mstchip.com/store/ic-test-sockets/SKT-QFN16-3X3) | [View](https://mstchip.com/store/empty-ic-packages/ALNP-16-3-5) |
| `ALNP-12-4-6.5` | 4.00 x 4.00 mm | 12 | 0.65 mm | 0.65 mm | 2.30 x 2.30 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-12-4-6.5) |
| `ALNP-16-4-6.5` | 4.00 x 4.00 mm | 16 | 0.65 mm | 0.65 mm | 2.30 x 2.30 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-16-4-6.5) |
| `ALNP-20-4-5` | 4.00 x 4.00 mm | 20 | 0.5 mm | 0.65 mm | 2.30 x 2.30 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-20-4-5) |
| `ALNP-24-4-5` | 4.00 x 4.00 mm | 24 | 0.5 mm | 0.65 mm | 2.30 x 2.30 mm | LCP Air-Cavity Plastic | [`PCLID0404`](https://mstchip.com/store/ic-package-lids/PCLID0404) | [`SKT-QFN24-4X4`](https://mstchip.com/store/ic-test-sockets/SKT-QFN24-4X4) | [View](https://mstchip.com/store/empty-ic-packages/ALNP-24-4-5) |
| `ALNP-28-4-4` | 4.00 x 4.00 mm | 28 | 0.4 mm | 0.65 mm | 2.30 x 2.30 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-28-4-4) |
| `ALNP-28-5-5` | 5.00 x 5.00 mm | 28 | 0.5 mm | 0.65 mm | 3.30 x 3.30 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-28-5-5) |
| `ALNP-32-5-5` | 5.00 x 5.00 mm | 32 | 0.5 mm | 0.65 mm | 3.30 x 3.30 mm | LCP Air-Cavity Plastic | [`PCLID0505`](https://mstchip.com/store/ic-package-lids/PCLID0505) | [`SKT-QFN32-5X5`](https://mstchip.com/store/ic-test-sockets/SKT-QFN32-5X5) | [View](https://mstchip.com/store/empty-ic-packages/ALNP-32-5-5) |
| `ALNP-32-5-5H` | 5.00 x 5.00 mm | 32 | 0.5 mm | 1.25 mm | 3.30 x 3.30 mm | LCP Air-Cavity Plastic | [`PCLID0505`](https://mstchip.com/store/ic-package-lids/PCLID0505) | [`SKT-QFN32-5X5`](https://mstchip.com/store/ic-test-sockets/SKT-QFN32-5X5) | [View](https://mstchip.com/store/empty-ic-packages/ALNP-32-5-5H) |
| `ALNP-40-5-4` | 5.00 x 5.00 mm | 40 | 0.4 mm | 0.65 mm | 3.30 x 3.30 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-40-5-4) |
| `ALNP-36-6-5` | 6.00 x 6.00 mm | 36 | 0.5 mm | 0.65 mm | 4.24 x 4.24 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-36-6-5) |
| `ALNP-40-6-5H` | 6.00 x 6.00 mm | 40 | 0.5 mm | 1.25 mm | 4.24 x 4.24 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-40-6-5H) |
| `ALNP-40-6-5F` | 6.00 x 6.00 mm | 40 | 0.5 mm | 0.25 mm | 4.24 x 4.24 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-40-6-5F) |
| `ALNP-24-7-10` | 7.00 x 7.00 mm | 24 | 1 mm | 0.65 mm | 5.20 x 5.20 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-24-7-10) |
| `ALNP-44-7-5` | 7.00 x 7.00 mm | 44 | 0.5 mm | 0.65 mm | 5.20 x 5.20 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-44-7-5) |
| `ALNP-48-7-5` | 7.00 x 7.00 mm | 48 | 0.5 mm | 0.65 mm | 5.20 x 5.20 mm | LCP Air-Cavity Plastic | [`PCLID0707`](https://mstchip.com/store/ic-package-lids/PCLID0707) | [`SKT-QFN48-7X7`](https://mstchip.com/store/ic-test-sockets/SKT-QFN48-7X7) | [View](https://mstchip.com/store/empty-ic-packages/ALNP-48-7-5) |
| `ALNP-48-7-5H` | 7.00 x 7.00 mm | 48 | 0.5 mm | 1.25 mm | 5.20 x 5.20 mm | LCP; Cu 194 with nickel/gold plating | [`PCLID0707`](https://mstchip.com/store/ic-package-lids/PCLID0707) | [`SKT-QFN48-7X7`](https://mstchip.com/store/ic-test-sockets/SKT-QFN48-7X7) | [View](https://mstchip.com/store/empty-ic-packages/ALNP-48-7-5H) |
| `ALNP-32-8-8` | 8.00 x 8.00 mm | 32 | 0.8 mm | 0.65 mm | 6.04 x 6.04 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-32-8-8) |
| `ALNP-56-8-5H` | 8.00 x 8.00 mm | 56 | 0.5 mm | 1.25 mm | 6.04 x 6.04 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-56-8-5H) |
| `ALNP-44-9-6.5` | 9.00 x 9.00 mm | 44 | 0.65 mm | 0.65 mm | 6.90 x 6.90 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-44-9-6.5) |
| `ALNP-64-9-5H` | 9.00 x 9.00 mm | 64 | 0.5 mm | 1.25 mm | 6.90 x 6.90 mm | LCP Air-Cavity Plastic | [`PCLID0909`](https://mstchip.com/store/ic-package-lids/PCLID0909) | [`SKT-QFN64-9X9`](https://mstchip.com/store/ic-test-sockets/SKT-QFN64-9X9) | [View](https://mstchip.com/store/empty-ic-packages/ALNP-64-9-5H) |
| `ALNP-72-10-5` | 10.00 x 10.00 mm | 72 | 0.5 mm | 0.65 mm | 7.80 x 7.80 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-72-10-5) |
| `ALNP-88-10-4` | 10.00 x 10.00 mm | 88 | 0.4 mm | 0.65 mm | 7.80 x 7.80 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-88-10-4) |
| `ALNP-96-10-4` | 10.00 x 10.00 mm | 96 | 0.4 mm | 0.65 mm | 7.80 x 7.80 mm | LCP Air-Cavity Plastic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-96-10-4) |
| `ALNP-100-12-4H` | 12.00 x 12.00 mm | 100 | 0.4 mm | 1.25 mm | 9.00 x 9.00 mm | LCP Air-Cavity Plastic | [`PCLID1212`](https://mstchip.com/store/ic-package-lids/PCLID1212) | - | [View](https://mstchip.com/store/empty-ic-packages/ALNP-100-12-4H) |
| `CSMD-2-0.1` | 6.00 x 3.50 mm | - | - | - | 2.40 x 2.40 mm | HTCC Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSMD-2-0.1) |
| `CSMD-2-0.2` | 7.95 x 5.50 mm | - | - | - | 3.20 x 3.00 mm | HTCC Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSMD-2-0.2) |
| `CSMD-2-0.3` | 8.00 x 6.00 mm | - | - | - | 4.50 x 4.50 mm | HTCC Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSMD-2-0.3) |
| `CSMD-3-0.5` | 10.20 x 7.50 mm | - | - | - | 5.40 x 4.05 mm | HTCC Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSMD-3-0.5) |
| `CSMD-3-1.0` | 15.88 x 11.43 mm | - | - | - | 8.40 x 8.20 mm | HTCC Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSMD-3-1.0) |
| `CSOP-08B` | 11.00 x 11.00 mm | 8 | - | - | 3.00 x 2.74 mm | HTCC Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSOP-08B) |
| `CSOP-08U` | 11.00 x 11.00 mm | 8 | - | - | 3.00 x 2.74 mm | HTCC Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSOP-08U) |
| `CSOP-10L` | 12.50 x 12.25 mm | 10 | - | - | 5.75 x 4.25 mm | HTCC Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSOP-10L) |
| `CSOP-14` | 16.80 x 15.50 mm | 14 | - | - | 4.50 x 2.40 mm | HTCC Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSOP-14) |
| `CSOP-24B` | 21.00 x 17.60 mm | 24 | - | - | 6.90 x 4.30 mm | HTCC Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CSOP-24B) |
| `BGA1313-256BALLS` | 13.00 x 13.00 mm | 256 | 0.7 mm | 3 mm | 8.00 x 8.00 mm | BGA Cavity | - | - | [View](https://mstchip.com/store/empty-ic-packages/BGA1313-256BALLS) |
| `BGA2020-512BALLS` | 20.00 x 20.00 mm | 512 | 0.7 mm | 3 mm | 16.00 x 16.00 mm | BGA Cavity | - | - | [View](https://mstchip.com/store/empty-ic-packages/BGA2020-512BALLS) |
| `ALNC-144-20-5` | 20.00 x 20.00 mm | 144 | 0.5 mm | 3 mm | 16.00 x 16.00 mm | HTCC Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/ALNC-144-20-5) |
| `CQFP144-01` | 19.00 x 19.00 mm | 144 | 0.5 mm | 1.5 mm | 12.00 x 12.00 mm | HTCC Ceramic | - | - | [View](https://mstchip.com/store/empty-ic-packages/CQFP144-01) |
| `ALNC-48-7-5C` | 7.00 x 7.00 mm | 48 | 0.5 mm | 0.5 mm | 5.00 x 5.00 mm | Alumina (Al2O3), HTCC | [`QFN77LIDKAU`](https://mstchip.com/store/ic-package-lids/QFN77LIDKAU) | [`SKT-QFN48-7X7`](https://mstchip.com/store/ic-test-sockets/SKT-QFN48-7X7) | [View](https://mstchip.com/store/empty-ic-packages/ALNC-48-7-5C) |

## 2. Matching Ceramic & Kovar Package Lids (`10` models)

| Lid Code | Type | Lid Size | Material / Adhesive Notes | Spec Page |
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
| `QFN77LIDKAU` | Kovar flat lid with Au80Sn20 solder | 6.90 x 6.90 mm | Kovar (Fe-Ni-Co) with Au80Sn20 eutectic solder preform | [View](https://mstchip.com/store/ic-package-lids/QFN77LIDKAU) |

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

- [Open-Cavity QFN Package Suppliers (MOQ 10 Comparison & Online USD Direct Buy)](https://mstchip.com/buying-guides/open-cavity-qfn-package-suppliers-moq-10-comparison)
- [Open-Cavity IC Packages Selection Guide](https://mstchip.com/buying-guides/empty-ic-packages-guide)
- [Open-Cavity Package & Lid Sealing Guide (B-Stage Epoxy vs. AuSn Eutectic)](https://mstchip.com/buying-guides/open-cavity-ic-package-lid-selection)
- [QFN Test Socket Selection Guide](https://mstchip.com/buying-guides/qfn-test-socket-guide)
- [Configured Prototype Packaging Kits (Package + Lid + Socket)](https://mstchip.com/store/prototype-packaging-kits)

Machine-readable CSV datasets: [`data/open-cavity-ic-packages.csv`](../data/open-cavity-ic-packages.csv) and [`data/ic-package-lids-and-sockets.csv`](../data/ic-package-lids-and-sockets.csv).

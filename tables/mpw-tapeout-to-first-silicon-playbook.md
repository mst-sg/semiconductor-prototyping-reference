# Mature-Node MPW Tapeout-to-First-Silicon Playbook (Pre-NDA Screening to Bench Bring-Up)

Open engineering playbook for IC design leads, startup CTOs, university PIs, and semiconductor procurement teams planning `180nm`, `130nm`, `90nm`, or `55nm` Multi-Project Wafer (MPW) shuttles.

> **Scope & IP protection notice:** Never send confidential GDSII, OASIS, RTL, netlists, or foundry PDKs during initial screening. Use the 14-field non-confidential intake template below first; NDA and PDK gating happen only after a feasible shuttle route and planning budget are agreed. Indicative cost ranges are public industry planning benchmarks — always confirm formal pricing, minimum tile dimensions, mask options, and deadlines in writing with the named shuttle operator.

## 1. MPW vs. Full-Mask Break-Even Planning Matrix (`180nm`–`55nm`)

| Node | Indicative MPW Rate *(USD/mm²)* | Indicative MPW Entry *(USD)* | Indicative Full-Mask NRE *(USD)* | Typical Break-Even Guidance | Typical First-Silicon Use Cases | Reference |
|---|---|---|---|---|---|---|
| **`180nm`** | `$1,000–$2,000` | `$5K–$20K` | `$60K–$150K` | Hundreds to low thousands of packaged units *(die-size dependent)* | PMIC, analog front-ends, MEMS readout, industrial IoT, academic runs | [BCD Guide](https://mstchip.com/mpw/guides/bcd-mpw-shuttle-guide) |
| **`130nm`** | `$1,500–$3,000` | `$10K–$30K` | `$100K–$250K` | Low thousands of packaged units *(die-size dependent)* | Automotive/industrial BCD (`5–40 V`), RF switches, mixed-signal | [BCD Guide](https://mstchip.com/mpw/guides/bcd-mpw-shuttle-guide) |
| **`90nm`** | `$2,500–$4,500` | `$20K–$50K` | `$150K–$400K` | Several thousand to tens of thousands *(often 2 MPW spins first)* | MCUs, low-power wireless, mixed-signal SoCs, eFlash controllers | [90nm Page](https://mstchip.com/mpw/90nm) |
| **`55nm`** | `$4,000–$7,000+` | `$40K–$90K` | `$300K–$700K+` | Tens of thousands+ units *(MPW strongly preferred for first silicon)* | Edge-AI MCUs, BLE/IoT SoCs, embedded flash, RF/analog SoCs | [55nm Page](https://mstchip.com/mpw/55nm) |

Machine-readable CSV: [`data/mpw-vs-full-mask-and-rfq-checklist.csv`](../data/mpw-vs-full-mask-and-rfq-checklist.csv).

## 2. Five Decisions Before Requesting Any MPW Quote

1. **Separate *reservation cutoff* from *GDSII data-in deadline*:** Foundries lock seats and execute NDAs/export screening weeks before tapeout. Treat reservation cutoff as your true internal schedule gate.
2. **Watch the rectangular die aspect-ratio billing trap:** A narrow `2.0 × 8.0 mm` die has the exact same `16 mm²` area as `4.0 × 4.0 mm`, yet can trigger a larger billable reticle tile once seal-ring and scribe-line allowances are added.
3. **Normalize deliverable status across quotes:** Never compare an untested bare-die shuttle quote against a turnkey packaged/tested unit quote. Track bare-die count, dicing/backgrind, packaging, lids, wire-bonding, wafer probe, and freight as **separate line items**.
4. **Plan sample yield buffer upfront:** Example allocation for **20 incoming bare dice**: `2` incoming visual/optical inspection + `2` failure-analysis reserve + `16` assembly = `20`. Receiving `20` untested dice does **not** guarantee `20` passing packaged chips.
5. **Pre-order open-cavity packages, lids & sockets 3–4 weeks *before* wafer-out:** Avoid letting fresh silicon sit idle waiting for assembly hardware. Online USD MOQ-10 benchmarks on MST Store cover 14 popular open-cavity QFN/BGA packages (`$13–$103/pc`) and matching lids (`$3–$6/pc`), alongside **236 open-cavity outlines across 12 ceramic/LCP families** and **8 unbranded standard/custom QFN/QFP test sockets**.

## 3. 14-Field Non-Confidential Pre-NDA MPW Intake Matrix

| # | Field | Share Pre-NDA? | Owner | Quote Trap Prevented |
|---:|---|---|---|---|
| 1 | Target node & process option | Yes | Design Lead | Wrong shuttle quoted (logic vs. BCD/RF/eFlash) |
| 2 | Est. die `X × Y` (mm) incl. seal ring | Yes | Layout Lead | Aspect-ratio min-tile billing shock |
| 3 | Target & backup shuttle quarter | Yes | Program Mgr / PI | Missing reservation cutoff ahead of GDSII |
| 4 | Foundry account & PDK access status | Yes | Legal / Ops | Commercial vs. academic eligibility mismatch |
| 5 | Metal stack & option layers | Yes | Design Lead | Hidden specialty-mask cost adders |
| 6 | Hard IP / macro dependencies | Yes | Design Lead / Buyer | Unbudgeted IP license NRE vs. royalties |
| 7 | Export jurisdiction & end-use | Yes | Legal / Compliance | Late compliance hold before tapeout |
| 8 | Deliverable status (bare die vs. packaged) | Yes | Validation Lead | Non-comparable broker quotes |
| 9 | Backgrind thickness, dicing & carrier | Yes | Packaging Eng | Cavity depth & ESD carrier mismatch |
| 10 | Sample allocation reserve | Yes | Validation Lead | Shortfall of working bench samples |
| 11 | Open-cavity package & lid match | Yes | Packaging Eng | Wire-loop interference / wrong lid seal |
| 12 | Test socket & bring-up PCB plan | Yes | Bench Lead | 3–4 week idle delay post wafer-out |
| 13 | Wafer probe / final test scope | Yes | Validation Lead | Unquoted loadboard / handler NRE |
| 14 | Entity, PO terms & currency | Yes | Procurement | Freight, GST/VAT & milestone surprises |

Downloadable CSV worksheet: [`data/mpw-non-confidential-rfq-template.csv`](../data/mpw-non-confidential-rfq-template.csv).

## 4. End-to-End Post-Tapeout Hardware Chain (MST Canonical Links)

- **MPW Screening Hub (no direct foundry account needed for initial screening):** [mstchip.com/mpw](https://mstchip.com/mpw)
- **HHGrace `55nm` & `90nm` Screening Pages:** [55nm](https://mstchip.com/mpw/55nm) · [90nm](https://mstchip.com/mpw/90nm)
- **Interactive MPW Readiness Checklist:** [mstchip.com/tools/mpw-readiness](https://mstchip.com/tools/mpw-readiness)
- **2027 Mature-Node Shuttle Calendar CSV:** [`data/mpw-2027-mature-node-shuttles.csv`](../data/mpw-2027-mature-node-shuttles.csv)
- **Bare-Die Handling (Waffle-Pack / Gel-Box / Wafer Carriers):** [mstchip.com/store/mpw-sample-handling](https://mstchip.com/store/mpw-sample-handling)
- **Open-Cavity Packages (236 outlines, 12 families, MOQ 10 direct buy on 14 SKUs):** [mstchip.com/store/empty-ic-packages](https://mstchip.com/store/empty-ic-packages)
- **Matching Ceramic / Kovar / Sapphire Window Lids (11 SKUs):** [mstchip.com/store/ic-package-lids](https://mstchip.com/store/ic-package-lids)
- **Clamshell & Open-Top QFN/QFP Test Sockets (MOQ 1):** [mstchip.com/store/ic-test-sockets](https://mstchip.com/store/ic-test-sockets)
- **Small-Lot Packaging & Test RFQ:** [mstchip.com/services/packaging-test-rfq](https://mstchip.com/services/packaging-test-rfq)

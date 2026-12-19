# Semiconductor Prototyping & Fab Consumables Engineering Reference

Open, machine-readable engineering reference tables (Markdown + CSV) for IC design teams, test labs, university microelectronics groups, and semiconductor equipment engineers.

Compiled and maintained by **Moore Solution Technology Pte. Ltd. (MST, Singapore UEN 202315239E)** from public catalog specifications and assembly drawings at [mstchip.com](https://mstchip.com/).

**Web Reference Portal (GitHub Pages):** [mst-sg.github.io/semiconductor-prototyping-reference](https://mst-sg.github.io/semiconductor-prototyping-reference/)

## Included Engineering Tables

| Topic | Markdown Table | CSV Dataset | Primary Reference |
|---|---|---|---|
| **Open-Cavity IC Packages (12 HTCC Ceramic & LCP Families), Kovar/Ceramic/Sapphire Lids, and Unbranded QFN/QFP Test Sockets** (236 live open-cavity outlines across ALNP/ALNC/CQFN/CLCC/CSOP/CQFP/CDIP/CPGA/CBGA/CFP/MCMBGA/CSMD/CSNS/OPT42, 14 live MOQ-10 USD direct-buy packages & lids, 5-supplier MOQ 10 comparison, 11 lids, 8 unbranded standard/custom drawing RFQ sockets) | [`tables/open-cavity-ic-packages-lids-sockets.md`](tables/open-cavity-ic-packages-lids-sockets.md) | [`data/open-cavity-ic-packages.csv`](data/open-cavity-ic-packages.csv)<br>[`data/ic-package-lids-and-sockets.csv`](data/ic-package-lids-and-sockets.csv) | [ALNP / Empty IC Packages](https://mstchip.com/store/empty-ic-packages) · [MOQ 10 Supplier Comparison](https://mstchip.com/buying-guides/open-cavity-qfn-package-suppliers-moq-10-comparison) · [Kovar & Ceramic Lids](https://mstchip.com/store/ic-package-lids) |
| **Molded Power Inductor Candidate Cross-Reference** (569 datasheet-screened Coilcraft XAL/XGL, Vishay IHLP, Bourns SRP, Würth, Cyntec → MAZO rows) | [`tables/power-inductor-cross-reference.md`](tables/power-inductor-cross-reference.md) | [`data/power-inductor-cross-reference.csv`](data/power-inductor-cross-reference.csv) | [mstchip.com/alternatives](https://mstchip.com/alternatives) |
| **AS568 FFKM & FKM Semiconductor O-Rings** (process media compatibility matrix + 72 published AS568 dash sizes) | [`tables/as568-semiconductor-o-rings.md`](tables/as568-semiconductor-o-rings.md) | [`data/as568-semiconductor-o-rings.csv`](data/as568-semiconductor-o-rings.csv) | [mstchip.com/store/as568-o-rings](https://mstchip.com/store/as568-o-rings) |
| **Monocrystalline Silicon Chamber Parts & Diffusion Boats** (11 made-to-print families: focus rings, edge rings, RTP guard rings, showerheads, Si vs. Quartz vs. SiC boats + FAI checklist) | [`tables/silicon-chamber-parts-and-diffusion-boats.md`](tables/silicon-chamber-parts-and-diffusion-boats.md) | [`data/silicon-chamber-parts-matrix.csv`](data/silicon-chamber-parts-matrix.csv) | [mstchip.com/store/silicon-parts](https://mstchip.com/store/silicon-parts) · [Reverse Engineering & FAI Guide](https://mstchip.com/buying-guides/silicon-focus-ring-rtp-guard-ring-reverse-engineering-fai-guide) |
| **2027 Mature-Node MPW Shuttles, Break-Even & Pre-NDA Playbook** (HHGrace 55/90nm, TSMC 55nm Europractice, X-FAB XT018, DB HiTek BD130/180, GF GlobalShuttle, MOSIS 2.0, Muse + 180–55nm break-even planning ranges + 14-field non-confidential RFQ worksheet) | [`tables/2027-mature-node-mpw-shuttles.md`](tables/2027-mature-node-mpw-shuttles.md)<br>[`tables/mpw-tapeout-to-first-silicon-playbook.md`](tables/mpw-tapeout-to-first-silicon-playbook.md) | [`data/mpw-2027-mature-node-shuttles.csv`](data/mpw-2027-mature-node-shuttles.csv)<br>[`data/mpw-vs-full-mask-and-rfq-checklist.csv`](data/mpw-vs-full-mask-and-rfq-checklist.csv)<br>[`data/mpw-non-confidential-rfq-template.csv`](data/mpw-non-confidential-rfq-template.csv) | [mstchip.com/mpw](https://mstchip.com/mpw) · [2027 Schedule](https://mstchip.com/mpw/guides/2027-mature-node-mpw-schedule) · [Cost Guide](https://mstchip.com/mpw/guides/2027-mpw-cost-die-area-budget-55nm-90nm) |
| **4-Track Semiconductor Procurement & Routing Guide** (buyer roles, search intent, MOQs, and minimum RFQ inputs for packages/lids, test sockets, silicon chamber parts, and MPW) | [`tables/semiconductor-buyer-personas-and-rfq-guide.md`](tables/semiconductor-buyer-personas-and-rfq-guide.md) | — | [mstchip.com/store](https://mstchip.com/store) · [mstchip.com/rfq](https://mstchip.com/rfq) |

## Additional Engineering Resources

- **12-Family Open-Cavity Ceramic & LCP IC Package Selection Guide (236 Outlines):** [mstchip.com/community/t/20-how-to-choose-an-open-cavity-ic-package-and-matching-lid-a-5](https://mstchip.com/community/t/20-how-to-choose-an-open-cavity-ic-package-and-matching-lid-a-5)
- **Open-Cavity QFN Package Suppliers (MOQ 10 Comparison & Online USD Direct Buy):** [mstchip.com/buying-guides/open-cavity-qfn-package-suppliers-moq-10-comparison](https://mstchip.com/buying-guides/open-cavity-qfn-package-suppliers-moq-10-comparison)
- **Mature-Node MPW Shuttle Planning & 2027 55nm/90nm Cost Guide:** [mstchip.com/mpw](https://mstchip.com/mpw) · [2027 MPW Schedule](https://mstchip.com/mpw/guides/2027-mature-node-mpw-schedule) · [2027 55nm/90nm Cost & Die Area Budget](https://mstchip.com/mpw/guides/2027-mpw-cost-die-area-budget-55nm-90nm)
- **Silicon Focus Ring & RTP Edge Guard Ring Reverse Engineering / FAI Checklist:** [mstchip.com/buying-guides/silicon-focus-ring-rtp-guard-ring-reverse-engineering-fai-guide](https://mstchip.com/buying-guides/silicon-focus-ring-rtp-guard-ring-reverse-engineering-fai-guide)
- **Interactive Molded Power Inductor Selector:** [mstchip.com/tools/mazo-inductor-selector](https://mstchip.com/tools/mazo-inductor-selector)
- **All Engineering Buying Guides:** [mstchip.com/buying-guides](https://mstchip.com/buying-guides)
- **AI / Machine-Readable Catalog Summary:** [mstchip.com/llms.txt](https://mstchip.com/llms.txt) · [mstchip.com/llms-full.txt](https://mstchip.com/llms-full.txt)

## Verification & Disclaimer

- Tables are provided for **initial engineering screening and cross-reference lookup only**.
- Always verify final mechanical drawings, die-attach / wire-bond limits, PCB pad footprints, DCR / Isat / Irms curves, elastomer compound certifications, and chamber tolerances against current manufacturer datasheets before production design-in.

## License

Data and Markdown documentation in this repository are released under [CC-BY-4.0](LICENSE).

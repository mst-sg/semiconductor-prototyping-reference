# Semiconductor Prototyping & Fab Consumables Engineering Reference

Open, machine-readable engineering reference tables (Markdown + CSV) for IC design teams, test labs, university microelectronics groups, and semiconductor equipment engineers.

Compiled and maintained by **Moore Solution Technology Pte. Ltd. (MST, Singapore UEN 202315239E)** from public catalog specifications and assembly drawings at [mstchip.com](https://mstchip.com/).

**Web Reference Portal (GitHub Pages):** [mst-sg.github.io/semiconductor-prototyping-reference](https://mst-sg.github.io/semiconductor-prototyping-reference/)

## Included Engineering Tables

| Topic | Markdown Table | CSV Dataset | Primary Reference |
|---|---|---|---|
| **Open-Cavity IC Packages (`ALNP` / `ALNC`), Kovar & Ceramic Lids, and QFN/QFP Test Sockets** (42 open-cavity outlines, 10 B-stage ceramic & AuSn Kovar lids, 8 Plastronics/Enplas/Elnec sockets) | [`tables/open-cavity-ic-packages-lids-sockets.md`](tables/open-cavity-ic-packages-lids-sockets.md) | [`data/open-cavity-ic-packages.csv`](data/open-cavity-ic-packages.csv)<br>[`data/ic-package-lids-and-sockets.csv`](data/ic-package-lids-and-sockets.csv) | [ALNP / Empty IC Packages](https://mstchip.com/store/empty-ic-packages) · [Kovar & Ceramic Lids](https://mstchip.com/store/ic-package-lids) · [QFN Test Sockets](https://mstchip.com/store/ic-test-sockets) |
| **Molded Power Inductor Candidate Cross-Reference** (569 datasheet-screened Coilcraft XAL/XGL, Vishay IHLP, Bourns SRP, Würth, Cyntec → MAZO rows) | [`tables/power-inductor-cross-reference.md`](tables/power-inductor-cross-reference.md) | [`data/power-inductor-cross-reference.csv`](data/power-inductor-cross-reference.csv) | [mstchip.com/alternatives](https://mstchip.com/alternatives) |
| **AS568 FFKM & FKM Semiconductor O-Rings** (process media compatibility matrix + 72 published AS568 dash sizes) | [`tables/as568-semiconductor-o-rings.md`](tables/as568-semiconductor-o-rings.md) | [`data/as568-semiconductor-o-rings.csv`](data/as568-semiconductor-o-rings.csv) | [mstchip.com/store/as568-o-rings](https://mstchip.com/store/as568-o-rings) |
| **Monocrystalline Silicon Chamber Parts & Diffusion Boats** (focus rings, edge rings, showerheads, Si vs. Quartz vs. SiC wafer boats) | [`tables/silicon-chamber-parts-and-diffusion-boats.md`](tables/silicon-chamber-parts-and-diffusion-boats.md) | — | [mstchip.com/store/silicon-parts](https://mstchip.com/store/silicon-parts) |
| **SECS/GEM PLC Gateway & Legacy Equipment Interface Checklist** (SEMI E4/E5/E30/E37 layers + 5 DIN-rail/Modbus serial-to-Ethernet hardware models) | [`tables/secs-gem-plc-gateway-checklist.md`](tables/secs-gem-plc-gateway-checklist.md) | — | [SECS/GEM Hardware](https://mstchip.com/store/secs-gem-interface-hardware) · [Integration Inquiry](https://mstchip.com/services/secs-gem-integration) |

## Additional Engineering Resources

- **Mature-Node MPW Shuttle Access & Readiness:** [mstchip.com/mpw](https://mstchip.com/mpw)
- **Interactive Molded Power Inductor Selector:** [mstchip.com/tools/mazo-inductor-selector](https://mstchip.com/tools/mazo-inductor-selector)
- **All Engineering Buying Guides:** [mstchip.com/buying-guides](https://mstchip.com/buying-guides)
- **AI / Machine-Readable Catalog Summary:** [mstchip.com/llms.txt](https://mstchip.com/llms.txt) · [mstchip.com/llms-full.txt](https://mstchip.com/llms-full.txt)

## Verification & Disclaimer

- Tables are provided for **initial engineering screening and cross-reference lookup only**.
- Always verify final mechanical drawings, die-attach / wire-bond limits, PCB pad footprints, DCR / Isat / Irms curves, elastomer compound certifications, and chamber tolerances against current manufacturer datasheets before production design-in.

## License

Data and Markdown documentation in this repository are released under [CC-BY-4.0](LICENSE).

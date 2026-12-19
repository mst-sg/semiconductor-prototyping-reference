# 2027 Mature-Node MPW Shuttle Schedule, Routes & First-Silicon Budget Guide

Open engineering reference comparing public 2027 Multi-Project Wafer (MPW) shuttle routes across `55nm`, `90nm`, `130nm`, and `180nm` (CMOS, RF, BCD, and eFlash), plus the five real cost blocks from tape-out to first bench power-on.

> **Verification note:** Always verify exact reservation cut-offs, final GDSII deadlines, eligible process options, minimum billable block dimensions, NDA/PDK approvals, and written pricing directly with the named shuttle operator. HHGrace 2027 months listed below are **indicative planning windows** reviewed on `2026-11-16`.

## 1. Public 2027 Mature-Node MPW Routes & Milestones

| Foundry / Operator | Node | Process Options | Public 2027 Windows / Milestones | Account & PDK Path | Reference |
|---|---|---|---|---|---|
| **HHGrace** (via MST Singapore) | `55nm` | CMOS / eFlash / RF (confirm per project) | Jan, May, Sep 2027 *(indicative)* | No direct foundry account required for initial screening | [55nm Page](https://mstchip.com/mpw/55nm) |
| **HHGrace** (via MST Singapore) | `90nm` | CMOS / BCD / eFlash enquiry (confirm per project) | Jan, May, Sep 2027 *(indicative)* | No direct foundry account required for initial screening | [90nm Page](https://mstchip.com/mpw/90nm) |
| **TSMC** (via Europractice) | `55nm` | CMOS Logic / Mixed-Signal / RF | **16 May 2027** final-data deadline *(general table)* | Apply via Europractice; commercial & NDA/PDK terms apply | [Schedule](https://europractice-ic.com/schedules-prices-2027-2/) |
| **X-FAB** | `180nm` | XT018 BCD-on-SOI (5.5–28 V MV Gen 2 NLDMOS) | 1 Feb tape-in · 15 Feb release · 26 Jul samples out *(example run)* | Direct foundry / broker | [X-FAB](https://www.xfab.com/manufacturing/prototyping) |
| **DB HiTek** | `130nm` | BD130 / RS13 (Fab 2 grouped row) | 24 Feb · 28 Apr 2027 tapeout starts *(example runs)* | Direct foundry / broker | [DB HiTek](https://www.dbhitek.com/en/customer-support/yourfab/shuttlechip) |
| **DB HiTek** | `180nm` | BD180XH / BD180XA Analog & BCD | Published in 2027 calendar | Direct foundry / broker | [DB HiTek](https://www.dbhitek.com/en/customer-support/yourfab/shuttlechip) |
| **GlobalFoundries** | `55 / 130 / 180nm` | GlobalShuttle (incl. 55BCD & 130BCD 5–40 V) | Planning months marked on public calendar | GF Connect / authorized channel | [GF](https://gf.com/manufacturing/services/multi-project-wafer-program/) |
| **MOSIS / USC** (MOSIS 2.0) | `55 / 90nm` *(confirm)* | Industry / academic / government broker | Check current operator calendar | Broker NDA & eligibility screening | [MOSIS 2.0](https://www.isi.edu/proxy-dreamsmicrochips/mosis-2-0/) |
| **Muse Semiconductor** | TSMC routes *(confirm)* | Prototype shuttle & packaging broker | Check current operator calendar | Mutual NDA + 3-way foundry NDA | [Muse FAQ](https://www.musesemi.com/faq) |

## 2. Five Cost Blocks in a 2027 Mature-Node MPW First-Silicon Budget

| Cost Block | What Operators Typically Bill | Key Trap to Avoid |
|---|---|---|
| **1. Wafer Shuttle Slot** | Minimum billable tile (`X × Y` incl. seal ring & scribe allowance) + specialty mask layers (`BCD` / `eFlash`) | A narrow `2 × 8 mm` die can force a bigger billed tile than `4 × 4 mm` despite identical `16 mm²` area |
| **2. PDK, NDA & IP Macros** | Applicant vetting, foundry NDA, third-party or foundry macro licenses (`eFlash`, PLL, memory compilers) | Confirm one-time NRE vs. per-tapeout royalties before committing a quarter |
| **3. Dicing, Probe & Samples** | Usually a fixed count of unpackaged, untested bare dice (often 20–50 pcs); probe & extra dice billed separately | Always compare quotes on identical deliverable status (untested bare die vs. electrically passing packaged units) |
| **4. Open-Cavity Packages & Lids** | Low-MOQ open-cavity QFN / ceramic / BGA packages + sealing lids + small-lot wire-bond assembly (10–50 pcs) | Live MST Store online USD benchmark: open-cavity QFN/BGA packages **$13–$103/pc (MOQ 10)**, matching lids **$3–$6/pc (MOQ 10)** |
| **5. Test Socket & Bring-Up PCB** | Reusable clamshell QFN test socket (MOQ 1) + 4-layer validation board | Order packages (7–14 days) and sockets 3–4 weeks before wafer-out so bench testing starts day one |

Machine-readable CSV dataset: [`data/mpw-2027-mature-node-shuttles.csv`](../data/mpw-2027-mature-node-shuttles.csv).

## 3. Related MST MPW & First-Silicon Bring-Up Guides

- [MPW Hub & Non-Confidential Feasibility Screening](https://mstchip.com/mpw)
- [2027 Mature-Node MPW Schedule Guide](https://mstchip.com/mpw/guides/2027-mature-node-mpw-schedule)
- [2027 55nm & 90nm MPW Cost & Die Area Budget Guide](https://mstchip.com/mpw/guides/2027-mpw-cost-die-area-budget-55nm-90nm)
- [BCD MPW Shuttle Guide (180nm–55nm)](https://mstchip.com/mpw/guides/bcd-mpw-shuttle-guide)
- [55nm & 90nm eFlash MPW Selection Guide](https://mstchip.com/mpw/guides/55nm-90nm-eflash-mpw-guide)
- [Commercial MPW Alternatives: MOSIS, Europractice, Muse & HHGrace](https://mstchip.com/mpw/guides/commercial-mpw-alternatives-mosis-europractice-muse)
- [MPW vs. MLM vs. Full Mask at 55nm & 90nm](https://mstchip.com/mpw/guides/mpw-vs-mlm-vs-full-mask-55nm-90nm)
- [First-Silicon Bring-Up: Direct-Solder PCB vs. Clamshell QFN Socket](https://mstchip.com/buying-guides/mpw-chip-bringup-direct-solder-vs-clamshell-qfn-socket)
- [236 Open-Cavity Ceramic & LCP IC Package Outlines (CSV)](../data/open-cavity-ic-packages.csv)

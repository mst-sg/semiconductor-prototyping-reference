# Monocrystalline Silicon Plasma-Etch Chamber Parts & Diffusion Furnace Boats

Engineering reference for fab equipment engineers, 200 mm / 300 mm legacy tool owners, and process engineers sourcing drawing-based monocrystalline silicon replacement consumables.

> **Trademark & sourcing notice:** All parts are **made-to-print / sample-verified third-party consumables** quoted strictly via RFQ (no placeholder pricing). Equipment platform names (`Applied Materials / AMAT`, `Lam Research`, `Tokyo Electron / TEL`, `Kokusai Electric`, `ASM`, `Mattson`) are listed strictly as engineering reference families; MST is not affiliated with those OEMs. Always confirm exact OEM part number, drawing revision, resistivity, surface finish, and cleanliness packaging before manufacture.

## 1. Silicon Chamber Parts by Process & Reference OEM Tool Family (`11` live RFQ families)

| MST SKU | Process | Component | Wafer Scope | Reference OEM Tool Families *(verify P/N & rev on RFQ)* | Spec / RFQ |
|---|---|---|---|---|---|
| `SI-FOCUS-RING-RFQ` | Plasma Etch | Silicon Focus Ring | 200 mm / 300 mm | AMAT Centura (MxP/MxP+/eMax/DPS/Enabler), Precision 5000; Lam TCP 9100/9400/9600, Alliance, Exelan, Kiyo, Flex; TEL Unity/DRM, Telius, Tactras | [View](https://mstchip.com/store/silicon-parts/SI-FOCUS-RING-RFQ) |
| `SI-EDGE-RING-RFQ` | Plasma Etch | Silicon Edge / Ground Ring | 200 mm / 300 mm | AMAT Centura (MxP/eMax/DPS/Enabler); Lam Alliance, Exelan, Kiyo, Flex; TEL Unity/DRM, Telius, Tactras | [View](https://mstchip.com/store/silicon-parts/SI-EDGE-RING-RFQ) |
| `SI-UPPER-GROUND-RING-RFQ` | Plasma Etch | Silicon Upper Ground Ring | 200 mm / 300 mm | AMAT Centura (MxP/eMax/DPS); Lam Exelan, Kiyo, Flex; TEL Unity/DRM, Telius, Tactras | [View](https://mstchip.com/store/silicon-parts/SI-UPPER-GROUND-RING-RFQ) |
| `SI-SHOWERHEAD-RFQ` | Plasma Etch | Silicon Showerhead / Upper Electrode | 200 mm / 300 mm | AMAT Centura (MxP/eMax/Producer); Lam Exelan, Kiyo, Flex; TEL Unity/DRM, Telius, Tactras | [View](https://mstchip.com/store/silicon-parts/SI-SHOWERHEAD-RFQ) |
| `SI-C-SHROUD-RFQ` | Plasma Etch | Silicon C-Shroud / C-Section | 200 mm / 300 mm | Lam Exelan/Flex/Kiyo confinement ring architectures; AMAT Centura etch chambers; TEL Unity/Telius | [View](https://mstchip.com/store/silicon-parts/SI-C-SHROUD-RFQ) |
| `SI-GUARD-RING-RFQ` | RTP | Silicon Edge & Guard Ring | 200 mm / 300 mm | AMAT Centura XE / Vantage Radiance RTP; legacy 200 mm RTP (Mattson Helios / Steag-class) | [View](https://mstchip.com/store/silicon-parts/SI-GUARD-RING-RFQ) |
| `SI-BOAT-RFQ` | Vertical Diffusion / LPCVD | Silicon Wafer Boat / Tower | 150 mm / 200 mm / 300 mm | Kokusai DD-8xx/Vertron (200 mm), Quixace (300 mm); TEL Alpha-8SE (200 mm), Telindy (300 mm); ASM A400/A412 (200 mm), Sonora (300 mm) | [View](https://mstchip.com/store/silicon-parts/SI-BOAT-RFQ) |
| `SI-INJECTOR-RFQ` | Vertical Diffusion / LPCVD | Silicon Gas Injector | 150 mm / 200 mm / 300 mm | Kokusai DD-8xx/Vertron, Quixace; TEL Alpha-8SE, Telindy; ASM A400/A412, Sonora | [View](https://mstchip.com/store/silicon-parts/SI-INJECTOR-RFQ) |
| `SI-PEDESTAL-RFQ` | Vertical Diffusion / LPCVD | Silicon Pedestal / Cap | 150 mm / 200 mm / 300 mm | Kokusai DD-8xx/Vertron, Quixace; TEL Alpha-8SE, Telindy; ASM A400/A412, Sonora | [View](https://mstchip.com/store/silicon-parts/SI-PEDESTAL-RFQ) |
| `SI-FIN-RFQ` | Vertical Diffusion / LPCVD | Silicon Fin | 150 mm / 200 mm / 300 mm | Kokusai DD-8xx/Vertron, Quixace; TEL Alpha-8SE, Telindy; ASM A400/A412, Sonora | [View](https://mstchip.com/store/silicon-parts/SI-FIN-RFQ) |
| `SI-TRAY-RFQ` | PVD / CVD | Silicon Process Tray | 200 mm / 300 mm | AMAT Endura (PVD), Centura, Producer (CVD); Lam Vector (PECVD 300 mm) | [View](https://mstchip.com/store/silicon-parts/SI-TRAY-RFQ) |

## 2. Vertical Diffusion & LPCVD Wafer Boats: Silicon vs. Quartz vs. SiC

| Boat Material | Typical Max Operating Temp | Strengths | Main Trade-Offs | Typical Use Cases |
|---|---:|---|---|---|
| **Fused Quartz (`SiO2`)** | ~1,050–1,150 °C (sag risk rises above ~1,100 °C) | Lowest upfront cost; very high purity; easy wet chemical stripping | Devitrification & sagging at high temp; CTE mismatch with thick `Si3N4`/poly films causes particle flaking | Standard thermal oxidation, lower-temp LPCVD, budget 150/200 mm furnaces |
| **Monocrystalline / Polysilicon Boat** (`SI-BOAT-RFQ`) | ~1,150–1,250 °C | Exact CTE match with silicon wafers and poly-Si films (minimal film flaking & slip lines); ultra-low metal contamination | Higher upfront cost than quartz; brittle under mechanical impact; limited above ~1,250 °C | High-temp diffusion, poly-Si / `Si3N4` LPCVD where particle & slip control matter |
| **CVD-Coated SiC Boat** | 1,300 °C+ | Highest mechanical stiffness & thermal shock resistance; longest cycle life in heavy-load / extreme-temp furnaces | Highest upfront cost; requires high-purity CVD SiC overcoat to seal sintered SiC pores | Ultra-high-temp anneals (>1,200 °C), SiC epitaxy/anneal, high-throughput 300 mm furnaces |

## 3. Reverse-Engineering & First-Article Inspection (FAI) Checklist

When replacing an obsolete or second-source 200 mm / 300 mm etch focus ring or RTP edge guard ring without OEM CAD:
1. **Dimensional CMM baseline:** ID, OD, step heights, slot widths, chamfers, concentricity, and flatness across thermal contact planes.
2. **Material verification:** Monocrystalline ingot purity, dopant type (n/p), electrical resistivity range (Ω·cm), and crystal orientation.
3. **Surface & edge quality:** Surface roughness (`Ra`), micro-crack / chip inspection under optical magnification, and cleanroom wet-clean packaging (double-bagged vacuum seal).
4. **Chamber fit & RF match:** Run a 1–5 pc first-article trial to verify wafer-edge etch rate uniformity, RF impedance stability, and particle baseline before committing batch volume.

Machine-readable CSV dataset: [`data/silicon-chamber-parts-matrix.csv`](../data/silicon-chamber-parts-matrix.csv).

## 4. Deep-Dive Engineering Guides

- [Silicon Focus Ring & Edge Ring Guide for Plasma Etch Chambers](https://mstchip.com/buying-guides/silicon-focus-ring-edge-ring-plasma-etch-guide)
- [Silicon Focus Ring & RTP Guard Ring: Reverse Engineering & FAI Guide](https://mstchip.com/buying-guides/silicon-focus-ring-rtp-guard-ring-reverse-engineering-fai-guide)
- [Silicon Wafer Boat vs. Quartz vs. SiC for Diffusion & LPCVD Furnaces](https://mstchip.com/buying-guides/silicon-boat-vs-quartz-vs-sic-diffusion-furnace)
- [200 mm Legacy Equipment Spare Parts Checklist](https://mstchip.com/buying-guides/200mm-legacy-equipment-spare-parts-checklist)
- [Monocrystalline Silicon Chamber Parts Catalog](https://mstchip.com/store/silicon-parts)

# Monocrystalline Silicon Plasma-Etch Chamber Parts & Diffusion Furnace Boats

Engineering reference for fab equipment engineers, 200 mm / 300 mm legacy tool owners, and process engineers sourcing drawing-based monocrystalline silicon replacement consumables.

> **Important sourcing note:** Silicon chamber consumables are **made-to-print / drawing-based parts** (not generic commodity catalog items). Always quote against the OEM part number/revision or a controlled dimensional drawing specifying resistivity, crystal orientation, surface finish, and cleanliness packaging.

## 1. Plasma-Etch, RTP, PVD/CVD & Diffusion Silicon Consumables (`11` published families)

| MST SKU | Chamber / Process | Component Family | Typical Scope | Critical Parameters to Specify on RFQ | Spec / RFQ Page |
|---|---|---|---|---|---|
| `SI-FOCUS-RING-RFQ` | Plasma Etch | Silicon Focus Ring | 200 / 300 mm made-to-print | OEM P/N & rev, ID/OD, step height, cross-section, resistivity (Ω·cm), flatness/roughness | [View](https://mstchip.com/store/silicon-parts/SI-FOCUS-RING-RFQ) |
| `SI-EDGE-RING-RFQ` | Plasma Etch | Silicon Edge / Ground Ring | 200 / 300 mm made-to-print | Chamber position, edge profile, contact face, chamfer tolerance, dopant & resistivity | [View](https://mstchip.com/store/silicon-parts/SI-EDGE-RING-RFQ) |
| `SI-UPPER-GROUND-RING-RFQ` | Plasma Etch | Silicon Upper Ground Ring | 200 / 300 mm made-to-print | Upper assembly interface, mounting holes, contact faces, OEM rev, resistivity | [View](https://mstchip.com/store/silicon-parts/SI-UPPER-GROUND-RING-RFQ) |
| `SI-SHOWERHEAD-RFQ` | Plasma Etch | Silicon Showerhead / Upper Electrode | 200 / 300 mm made-to-print | Gas-hole diameter, hole count/pattern tolerance, gas-side face, flatness, bonding readiness | [View](https://mstchip.com/store/silicon-parts/SI-SHOWERHEAD-RFQ) |
| `SI-C-SHROUD-RFQ` | Plasma Etch | Silicon C-Shroud / C-Section | 200 / 300 mm made-to-print | Installed position, slot width, mating profile, assembly drawing or OEM P/N | [View](https://mstchip.com/store/silicon-parts/SI-C-SHROUD-RFQ) |
| `SI-GUARD-RING-RFQ` | RTP | Silicon Edge & Guard Ring | 200 / 300 mm made-to-print | RTP tool model, wafer diameter, ring support geometry, thermal cycle | [View](https://mstchip.com/store/silicon-parts/SI-GUARD-RING-RFQ) |
| `SI-BOAT-RFQ` | Vertical Diffusion / LPCVD | Silicon Wafer Boat / Tower | 150 / 200 mm made-to-print | Wafer diameter, slot count & pitch, wafer contact points, base interface | [View](https://mstchip.com/store/silicon-parts/SI-BOAT-RFQ) |
| `SI-INJECTOR-RFQ` | Vertical Diffusion / LPCVD | Silicon Gas Injector | Made-to-print | Inlet connection, tube length, outlet-hole diameters & positions | [View](https://mstchip.com/store/silicon-parts/SI-INJECTOR-RFQ) |
| `SI-PEDESTAL-RFQ` | Vertical Diffusion / LPCVD | Silicon Pedestal / Cap | Made-to-print | Upper/lower mating faces, support height, locating features | [View](https://mstchip.com/store/silicon-parts/SI-PEDESTAL-RFQ) |
| `SI-FIN-RFQ` | Vertical Diffusion / LPCVD | Silicon Fin | Made-to-print | Installation position, fin profile, thickness, mating edge tolerances | [View](https://mstchip.com/store/silicon-parts/SI-FIN-RFQ) |
| `SI-TRAY-RFQ` | PVD / CVD | Silicon Process Tray | Made-to-print | Support profile, contact points, alignment features, lift interface | [View](https://mstchip.com/store/silicon-parts/SI-TRAY-RFQ) |

## 2. Vertical Diffusion & LPCVD Wafer Boats: Silicon vs. Quartz vs. SiC

| Boat Material | Typical Max Operating Temp | Strengths | Main Trade-Offs | Typical Use Cases |
|---|---:|---|---|---|
| **Fused Quartz (`SiO2`)** | ~1,050–1,150 °C (sag risk rises above ~1,100 °C) | Lowest upfront cost; very high purity; easy wet chemical stripping | Devitrification & sagging at high temp; CTE mismatch with thick `Si3N4`/poly films causes particle flaking | Standard thermal oxidation, lower-temp LPCVD, budget 150/200 mm furnaces |
| **Monocrystalline / Polysilicon Boat** (`SI-BOAT-RFQ`) | ~1,150–1,250 °C | Exact CTE match with silicon wafers and poly-Si films (minimal film flaking & slip lines); ultra-low metal contamination | Higher upfront cost than quartz; brittle under mechanical impact; limited above ~1,250 °C | High-temp diffusion, poly-Si / `Si3N4` LPCVD where particle & slip control matter |
| **CVD-Coated SiC Boat** | 1,300 °C+ | Highest mechanical stiffness & thermal shock resistance; longest cycle life in heavy-load / extreme-temp furnaces | Highest upfront cost; requires high-purity CVD SiC overcoat to seal sintered SiC pores | Ultra-high-temp anneals (>1,200 °C), SiC epitaxy/anneal, high-throughput 300 mm furnaces |

## 3. Reverse-Engineering & First-Article Inspection (FAI) Checklist

When replacing an obsolete or multi-sourced 200 mm etch focus ring or RTP edge guard ring without OEM CAD:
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

# Open Expansion Joint Engineering Reference Data & 3D CAD Models

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24970402.svg)](https://doi.org/10.5281/zenodo.24970402)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-0369a1.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Format: CSV | JSON | STEP AP242 | STL | GLB](https://img.shields.io/badge/Formats-CSV%20%7C%20JSON%20%7C%20STEP%20AP242%20%7C%20STL%20%7C%20GLB-0284c7.svg)](#repository-structure)

- **Published by:** [BundleTec Industrial Products Ltd.](https://www.bundletec.com/en/) (*BundleTec Endüstriyel Ürünler Makina Sanayi ve Ticaret Limited Şirketi*, Arnavutköy / İstanbul, Türkiye — 30 years of fabric expansion joint manufacturing heritage since 1996)
- **Technical Lead & Author:** [Nayri Akbuğa](https://www.bundletec.com/en/author-nayri-akbuga) ([ORCID: 0009-0004-4324-7000](https://orcid.org/0009-0004-4324-7000)) — Managing Director & Technical Author
- **Permanent Archival DOI (CERN Zenodo):** [https://doi.org/10.5281/zenodo.24970402](https://doi.org/10.5281/zenodo.24970402) (v1.0.0 Record: [https://zenodo.org/records/24970403](https://zenodo.org/records/24970403))
- **Interactive Engineering Platform:** [BundleSim™ Engineering Suite](https://www.bundletec.com/en/fabricsim) (`FabricSim™`, `CyclePro™`, `RubberPro™`, `HosePro™`)

---

## Overview & Purpose

This open engineering dataset provides **structured, machine-readable reference tables** and **10 zero-clash ISO 10303-21 STEP AP242 / Binary STL / glTF 2.0 (.glb) 3D CAD reference assemblies** for non-metallic fabric expansion joints, metallic bellows, hydrotest blind flanges, elastomeric expansion joints, and corrugated metal hose assemblies.

All tabular values are curated from BundleTec's Single Source of Truth engineering specifications aligned with published international standards:
- **RAL-GZ 719 (March 2017)** — Non-metallic fabric expansion joint quality assurance (`Single-Layer` and `Multi-Layer` classes; EN 1593 Nekal® ≥50 hPa, DIN 53508, ISO 132, DIN EN ISO 13934-1)
- **FSA Non-Metallic Expansion Joint Technical Handbook (Chapters 3–5)** & **FSA-DSJ-401** (Terpolymer Fluoroelastomer FKM)
- **EN 13480-3 / ASME B31.3 Appendix C (Table C-1)** — Mean thermal expansion coefficients $\alpha(T)$
- **ISO 13732-1** (<60°C insulated outer skin touch safety) & **ISO 12241 / ASTM C680** (industrial thermal insulation)
- **EJMA 10th/11th Ed.**, **EN 14917:2021**, **ASME VIII-1 Mandatory Appendix 26 & Appendix 13**, **ASME VIII-1 UG-34**, **EN 1993-1-5**, **DIN 4809**, and **BS EN ISO 10380:2012**

> **Scope & Intellectual Property Boundary:** This dataset contains strictly public engineering reference envelopes, material temperature ceilings, standard bolt torque matrices, compliance boundary notes, and nominal 3D CAD reference assemblies. Proprietary solver algorithms, internal costing/pricing logic, and customer project data are intentionally excluded.

---

## Repository Structure

```text
open-expansion-joint-engineering-data/
├── README.md
├── CITATION.cff
├── LICENSE                                  # Creative Commons Attribution 4.0 International (CC-BY-4.0)
├── dataset_card_huggingface.md              # Hugging Face Datasets card with YAML frontmatter
├── data/
│   ├── fabric_series_envelopes.csv          # 5 fabric expansion joint series operating envelopes
│   ├── fabric_series_envelopes.json
│   ├── alloy_cte_reference.csv              # EN 13480-3 / ASME B31.3 mean CTE alpha(T) (10 alloys)
│   ├── alloy_cte_reference.json
│   ├── polymer_textile_temp_ceilings.csv    # Polymer, elastomer, textile & insulation ceilings
│   ├── polymer_textile_temp_ceilings.json
│   ├── fsa_bolt_torque_matrix.csv           # FSA M10–M20 clamping bar & bolt torque matrix
│   ├── fsa_bolt_torque_matrix.json
│   └── standards_compliance_boundaries.json # Regulatory & standard boundaries (PED, ATEX, RAL-GZ 719, ASME)
└── cad/
    ├── manifest.json                        # Checksums, dimensions, body counts & OCCT clash audit
    ├── fantec-dn800.{step,stl,glb}
    ├── chemtec-dn1000-ptfe.{step,stl,glb}
    ├── armintec-dn1000-abrasion.{step,stl,glb}
    ├── fluetec-1200x800-rect.{step,stl,glb}
    ├── gttec-1500x1000-turbine.{step,stl,glb}
    ├── cyclepro-circular-tied.{step,stl,glb}
    ├── cyclepro-rectangular-camera.{step,stl,glb}
    ├── hydrotest-upn-blind-flange.{step,stl,glb}
    ├── rubberpro-eccentric-reducer.{step,stl,glb}
    └── hosepro-iso10380-90deg.{step,stl,glb}
```

---

## Quick Summary of Tabular Datasets

### 1. Fabric Expansion Joint Operating Envelopes (`data/fabric_series_envelopes.*`)
| Series | Code | Continuous Temp (°C) | Peak Temp (°C) | Design Pressure (Pa / mbar) | Max Velocity (m/s) | Insulated (<60°C ISO 13732-1) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **FanTec™** | `FEXJ-FAN` | -35 to +250 | +280 (15 min) | ±15,000 Pa (±150 mbar) | 30 | No |
| **ChemTec™** | `FEXJ-CHEM` | -40 to +260 | +300 (15 min) | ±35,000 Pa (±350 mbar) | 25 | No (pH 0–14 PTFE) |
| **ArminTec™** | `FEXJ-ARM` | -30 to +550 | +600 (15 min) | ±15,000 Pa (±150 mbar) | 45 | Yes |
| **FlueTec™** | `FEXJ-FLUE` | +100 to +750 | +800 (30 min) | ±35,000 Pa (±350 mbar) | 40 | Yes |
| **GtTec™** | `FEXJ-GT` | +400 to +1000 | +1050 (15 min) | ±15,000 Pa (±150 mbar) | 65 | Yes |

### 2. Alloy Thermal Expansion Coefficients (`data/alloy_cte_reference.*`)
Mean thermal expansion coefficient $\alpha \times 10^{-6}\ \mathrm{m/(m\cdot^\circ C)}$ from $20^\circ\mathrm{C}$ to $T$ per **EN 13480-3 / ASME B31.3 Appendix C (Table C-1)** across 10 industrial ducting and piping alloys: Carbon Steel, Corten, AISI 304, AISI 316L, AISI 321, AISI 310S (`1.4845`), Inconel 625 (`2.4856`), Hastelloy C-276 (`2.4819`), Duplex 2205, and Aluminum 6061.

### 3. Polymer, Textile & Metallurgy Ceilings (`data/polymer_textile_temp_ceilings.*`)
Verified continuous and peak service ceilings for EPDM, FKM/Viton (`FSA-DSJ-401`, ≤204°C continuous), Silicone VMQ, Cross-Laminated Pure Sintered PTFE (≤260°C continuous, melt 327°C), E-Glass Needlemat, 1200°C REACH-compliant CMS-Bio ceramic fiber blankets, and Inconel 625 wire-reinforced high-silica textiles — plus liner metallurgy ceilings (notably **Hardox 400/500 strictly ≤250°C**).

### 4. FSA Bolt Torque & Clamping Bar Matrix (`data/fsa_bolt_torque_matrix.*`)
M10–M20 clamping bolt torques (soft virgin PTFE/elastomer vs. standard multi-ply belts), minimum clamping bar cross-sections, maximum bolt pitch (≤100 mm), 3-pass cross-star tightening (`30% → 60% → 100%`), mandatory 24-hour hot retorque, and stainless A4-70 anti-seize derating (`-20% to -25%`).

### 5. Standards & Compliance Boundaries (`data/standards_compliance_boundaries.json`)
Explicit technical boundaries preventing common engineering specification errors (EU PED 2014/68/EU exclusion for ≤0.5 bar non-metallic fabric joints, ATEX 2014/34/EU Category 3G/3D vs. 2G/2D Zone 1/21 & Gas Group IIC rules, RAL-GZ 719 official Single/Multi-Layer classes, ASME VIII-1 Appendix 26 individual ply rule $e_p \le 5.0\text{ mm}$ and $n_p \le 5$, EN 14917:2021 valid editions, and acid dew point correlation attribution).

---

## 3D CAD Quality Verification (`cad/`)

Every 3D CAD assembly in `cad/` was generated deterministically from BundleTec's **BundleSim™** B-Rep pipeline and audited for:
1. Solid topological validity (`BRepCheck_Analyzer::IsValid() === true` on every body)
2. Positive finite solid volume (`> 0.01 mm³` per body)
3. **Zero pairwise solid intersection** (`0.000 mm³` overlap via exact B-Rep boolean intersection audit)
4. Valid ISO 10303-21 **STEP AP242** (1:1 mm), **Binary STL** (1:1 mm), and multi-material PBR **Binary glTF 2.0 (`.glb`)** (1:1 m, Y-up)

For custom project calculations and downloadable project dossiers, use the interactive web platform at **[https://www.bundletec.com/en/fabricsim](https://www.bundletec.com/en/fabricsim)**, **[https://www.bundletec.com/en/thermal-duct-expansion-calculator](https://www.bundletec.com/en/thermal-duct-expansion-calculator)**, and **[https://www.bundletec.com/en/acid-dew-point-chemical-resistance](https://www.bundletec.com/en/acid-dew-point-chemical-resistance)**.

---

## Citation & License

This dataset and all included 3D CAD models are licensed under **Creative Commons Attribution 4.0 International (CC-BY-4.0)** — see [`LICENSE`](./LICENSE).

- **CERN Zenodo Concept DOI (always resolves to latest version):** [https://doi.org/10.5281/zenodo.24970402](https://doi.org/10.5281/zenodo.24970402)
- **Version 1.0.0 Archival Record (CERN Zenodo):** [https://zenodo.org/records/24970403](https://zenodo.org/records/24970403) (`https://doi.org/10.5281/zenodo.24970403`)

Please cite this dataset using [`CITATION.cff`](./CITATION.cff) or the BibTeX record below:

```bibtex
@dataset{akbuga_2026_bundletec_open_ej_data,
  author       = {Akbuğa, Nayri},
  title        = {BundleTec Open Expansion Joint Engineering Reference Data and 3D CAD Pack},
  year         = 2026,
  publisher    = {Zenodo / BundleTec Industrial Products Ltd.},
  version      = {1.0.0},
  doi          = {10.5281/zenodo.24970403},
  url          = {https://zenodo.org/records/24970403},
  note         = {Concept DOI (always resolves to latest version): https://doi.org/10.5281/zenodo.24970402}
}
```

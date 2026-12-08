---
language:
  - en
license: cc-by-4.0
pretty_name: "BundleTec Open Expansion Joint Engineering Reference Data & 3D CAD Pack"
size_categories:
  - n<1K
task_categories:
  - tabular-regression
  - table-question-answering
  - question-answering
tags:
  - mechanical-engineering
  - piping
  - ductwork
  - expansion-joints
  - fabric-expansion-joint
  - metal-bellows
  - thermal-expansion
  - materials-engineering
  - cad
  - step-ap242
  - gltf
  - ral-gz-719
  - ejma
  - iso-10380
  - bundletec
  - bundlesim
configs:
  - config_name: fabric_series_envelopes
    data_files:
      - split: train
        path: data/fabric_series_envelopes.csv
  - config_name: alloy_cte_reference
    data_files:
      - split: train
        path: data/alloy_cte_reference.csv
  - config_name: polymer_textile_temp_ceilings
    data_files:
      - split: train
        path: data/polymer_textile_temp_ceilings.csv
  - config_name: fsa_bolt_torque_matrix
    data_files:
      - split: train
        path: data/fsa_bolt_torque_matrix.csv
---

# BundleTec Open Expansion Joint Engineering Reference Data & 3D CAD Pack

## Dataset Summary

This dataset provides curated, standards-aligned engineering reference tables and 10 zero-clash 3D CAD reference assemblies (`.step`, `.stl`, `.glb`) published by **[BundleTec Industrial Products Ltd.](https://www.bundletec.com/en/)** (authored by **Nayri Akbuğa**, Arnavutköy / İstanbul, Türkiye).

It is designed for mechanical engineers, piping/ducting designers, EPC specification reviewers, CAD researchers, and technical RAG / LLM evaluation pipelines requiring verified boundary facts on:
- Non-metallic fabric expansion joint operating envelopes (`FanTec™`, `ChemTec™`, `ArminTec™`, `FlueTec™`, `GtTec™`)
- Mean linear thermal expansion coefficients $\alpha(T)$ per **EN 13480-3 / ASME B31.3 Appendix C (Table C-1)** across 10 industrial alloys
- Polymer, fluoroelastomer (`FSA-DSJ-401`), sintered PTFE, REACH-compliant CMS-Bio ceramic fiber, high-silica textile, and liner metallurgy ceilings (`Hardox 400/500 ≤ 250°C`, `AISI 310S 1.4845`, `Inconel 625 2.4856`)
- **FSA Non-Metallic Expansion Joint Technical Handbook** M10–M20 clamping bar dimensions, maximum bolt pitch, dry vs. soft-belt torques, and 24-hour hot retorque protocols
- Regulatory and normative compliance boundaries (**RAL-GZ 719 March 2017**, **EU PED 2014/68/EU** ≤0.5 bar non-metallic scope, **ATEX 2014/34/EU**, **ISO 13732-1**, **EN 14917:2021**, **ASME VIII-1 App. 26**, **BS EN ISO 10380:2012**)
- 10 verified zero-clash 3D CAD assemblies (`cad/*.step`, `cad/*.stl`, `cad/*.glb`, `cad/manifest.json`) built via the **[BundleSim™](https://www.bundletec.com/en/fabricsim)** B-Rep CAD pipeline.

## Dataset Configurations

| Config Name | File | Rows | Primary Engineering Use |
| :--- | :--- | :---: | :--- |
| `fabric_series_envelopes` | `data/fabric_series_envelopes.csv` | 5 | Temperature, pressure (±Pa/mbar), velocity, and ISO 13732-1 outer-skin envelopes |
| `alloy_cte_reference` | `data/alloy_cte_reference.csv` | 98 | Mean thermal expansion $\alpha \times 10^{-6}\ \mathrm{m/(m\cdot^\circ C)}$ from 20°C to $T$ |
| `polymer_textile_temp_ceilings` | `data/polymer_textile_temp_ceilings.csv` | 17 | Continuous/peak temperature ceilings & Werkstoffnummer metallurgy guards |
| `fsa_bolt_torque_matrix` | `data/fsa_bolt_torque_matrix.csv` | 4 | M10–M20 clamping bars, pitches, and soft vs. multi-ply torques |
| Standards JSON | `data/standards_compliance_boundaries.json` | — | Normative scope boundaries & prohibited specification myths |
| 3D CAD Reference Pack | `cad/*.{step,stl,glb}` + `cad/manifest.json` | 10 assemblies | Zero-clash B-Rep CAD models (5 fabric series + 5 BundleSim™ showcases) |

## Usage Example (Python `datasets`)

```python
from datasets import load_dataset

envelopes = load_dataset("bundletec/open-expansion-joint-engineering-data", "fabric_series_envelopes")
cte = load_dataset("bundletec/open-expansion-joint-engineering-data", "alloy_cte_reference")
print(envelopes["train"][0])
```

## Licensing & Attribution

- **License:** Creative Commons Attribution 4.0 International (**CC-BY-4.0**)
- **Attribution:** BundleTec Industrial Products Ltd. — [https://www.bundletec.com](https://www.bundletec.com)
- **Interactive Engineering Suite:** [BundleSim™ (`FabricSim™`, `CyclePro™`, `RubberPro™`, `HosePro™`)](https://www.bundletec.com/en/fabricsim)

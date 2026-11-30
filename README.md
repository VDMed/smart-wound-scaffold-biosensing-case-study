# Smart Electrospun Scaffolds for Chronic Wound Healing and Real-Time Biosensing: A Critical Analysis

**A critical engineering analysis of a bioelectronic wound scaffold that both supports tissue repair and monitors healing in real time through electrical impedance.**

![Type](https://img.shields.io/badge/Type-Case%20Study-6f42c1)
![Field](https://img.shields.io/badge/Field-Biomaterials%20%7C%20Bioelectronics-0a7ea4)
![Level](https://img.shields.io/badge/Level-MSc%20Biomedical%20Engineering-2e7d32)

> 📄 This is a **literature-based case study** written during my MSc in Biomedical Engineering (Biomaterials stream). It critically evaluates a published study by Cohen-Gerassi et al. (2025). All experimental work and data belong to the original authors; the analysis, evaluation and proposed improvements are my own.

---

## At a glance

| | |
|---|---|
| **Study analysed** | Cohen-Gerassi et al. (2025), *Real-Time, Label-Free Monitoring of Cell Behavior on a Bioelectronic Scaffold*, Advanced Functional Materials |
| **Problem** | Wound scaffolds can support healing but cannot report on it; wound sensors can report but are rigid and non-porous |
| **Device** | Electrospun polycaprolactone (PCL) nanofibre scaffold functionalised with the Fmoc-FRGD peptide, with a surface-confined MXene (Ti₃C₂Tₓ) electrode |
| **Sensing method** | Electrical impedance spectroscopy (0.1 Hz – 1 MHz), modelled with a modified Randles circuit |
| **Key readout** | Charge-transfer resistance (R<sub>ct</sub>) |
| **My contribution** | Critical evaluation of methods and results, 4 limitations, and a proposed design extension |

### Skills demonstrated

Biomaterials and scaffold design · electrospinning · bioelectronics · electrochemical impedance spectroscopy · equivalent-circuit modelling · critical appraisal of scientific literature · medical device regulatory awareness · translational and manufacturing thinking · technical writing

---

## 1. The engineering problem

Chronic wounds need two things at once: a material that **supports tissue repair**, and a way to **monitor healing without disturbing it**.

- Most wound-monitoring devices are built on **rigid, non-porous substrates**. They do not conform to tissue and are not stable in wet environments.
- **Electrospun scaffolds** mimic the extracellular matrix and are highly porous (around 90%), but they are **passive**: they cannot sense anything.

**The challenge:** add a conductive sensing layer to a soft electrospun scaffold **without** damaging its porosity, structure or compliance, so it can measure healing in real time, without labels and without destructive tests.

---

## 2. How the device works

![Device concept: scaffold cross-section and equivalent circuit](figures/device_concept.svg)

```mermaid
flowchart LR
    A["Electrospun PCL nanofibre scaffold<br/>+ Fmoc-FRGD peptide (~90% porous)"] --> B["MXene drop-cast on the surface only<br/>(conductive top layer, porous base kept)"]
    B --> C["Cells grow on the scaffold<br/>and cover the electrode"]
    C --> D["Impedance spectroscopy<br/>0.1 Hz – 1 MHz"]
    D --> E["Randles circuit fit<br/>→ charge-transfer resistance (Rct)"]
    E --> F["Rct rises as cell coverage increases<br/>= real-time, label-free monitoring"]
```

**Key design decisions and why they were made:**

| Decision | Reasoning |
|---|---|
| **Electrospinning** | Scalable, mimics the extracellular matrix, and gives a stable base for a conductive coating (more stable than a hydrogel) |
| **MXene (Ti₃C₂Tₓ)** | High conductivity and high surface capacitance, well suited to bioelectronics |
| **Surface-confined coating** | Coated regions are conductive (about 70 Ω) while uncoated regions stay insulating (gigaohm range). Keeping MXene on the surface preserves porosity, transport and compliance. SEM imaging and EDS elemental mapping confirmed the layer did not penetrate the fibres. |
| **R<sub>ct</sub> as the main readout** | Low-frequency impedance is dominated by charge transfer at the interface, and R<sub>ct</sub> is a known sensitive marker of interface blockage |

The equivalent-circuit model used:

$$Z(\omega) = R_s + \frac{1}{\frac{1}{R_{ct} + CPE} + j\omega C_{dl}}$$

where R<sub>s</sub> is solution resistance, R<sub>ct</sub> charge-transfer resistance, C<sub>dl</sub> double-layer capacitance and CPE a constant phase element.

---

## 3. Key findings (from the original study)

- **The surface-only conductive layer worked.** The scaffold kept its structure while giving stable impedance measurements.
- **R<sub>ct</sub> had a large dynamic range.** It rose from several hundred ohms to **more than 5,000 Ω** as cells covered the electrode, showing high sensitivity to changes at the interface.
- **Scaffold-only controls changed very little**, especially at low frequencies. This shows the signal came from cells blocking ion transport at the interface, not from drift in the bulk material.
- **R<sub>ct</sub> was a more reliable readout than capacitance.** C<sub>dl</sub> varied over time, a known issue in impedance biosensors caused by noise and uneven interfaces.
- **The response followed an S-shaped (sigmoidal) curve**, consistent with the sensor saturating once the interface is heavily covered.

---

## 4. Critical evaluation (my analysis)

| # | Limitation | Why it matters |
|---|---|---|
| 1 | **MXene degrades over time** | Ti₃C₂Tₓ slowly oxidises in water and oxygen at body temperature, losing conductivity. Even scaffold-only controls showed slow impedance drift, which threatens calibration. |
| 2 | **Tested only in a simple, static lab setting** | Real wounds have changing moisture, ion levels, protein build-up and movement, all of which change impedance on their own. |
| 3 | **Manual fabrication is not reproducible** | Drop-casting by hand gives uneven film thickness and shape, and impedance depends strongly on electrode geometry. This is a barrier to clinical translation. |
| 4 | **Sensitivity was traded against durability** | Thin surface films are highly responsive, but prone to delamination, cracking when the scaffold swells, and electrochemical wear. |

---

## 5. Proposed improvement (my design idea)

1. **A microelectrode array:** several small electrodes across the scaffold instead of one. This would produce a **spatial map** of healing across the wound, rather than a single overall R<sub>ct</sub> value.
2. **Polymer encapsulation of the MXene:** a thin protective polymer layer, which the literature suggests can slow MXene oxidation while keeping it conductive (Protyai and Rashid, 2024). This targets limitation 1 directly, while keeping the scaffold flexible and sensitive.

![My proposed design: protected microelectrode array producing a spatial healing map](figures/proposed_design.svg)

---

## 6. Industry and regulatory perspective (my analysis)

Turning this lab prototype into a real wound-care product would need more than good sensing. Drawing on my MSc module in medical device regulatory requirements, these are the questions a medtech company would ask next:

![Roadmap from lab prototype to wound-care product](figures/lab_to_clinic_roadmap.svg)

| Area | Question to answer |
|---|---|
| **Biocompatibility** | Are MXene and its oxidation products safe in prolonged contact with wound tissue? This would be assessed under the ISO 10993 series. |
| **Electrical safety** | Is the device safe as an electrically active product applied to the body? This is relevant to IEC 60601-1. |
| **Stability and shelf life** | Can the conductive layer survive sterilisation, storage and several days of wear without drifting? |
| **Manufacturing** | Can drop-casting be replaced by a controlled, scalable process (for example printing) with tight tolerances? |
| **Clinical value** | Does a rising R<sub>ct</sub> actually predict healing, or infection, in real patients better than current visual checks? |

---

## 7. What I learned

- How **material choices** (fibre architecture, coating location) directly control **sensor performance**.
- How to **interpret impedance data** and choose meaningful parameters from an equivalent-circuit model.
- How to judge a promising lab result against the **realities of clinical translation**: stability, environment and manufacturing.

---

## Repository contents

```
smart-wound-scaffold-biosensing-case-study/
├── README.md                     ← this summary
├── LICENSE                       ← CC BY 4.0 for my written analysis
└── figures/
    ├── device_concept.svg        ← how the device works (original schematic)
    ├── proposed_design.svg       ← my proposed microelectrode array design
    └── lab_to_clinic_roadmap.svg ← my translational roadmap
```

*Figures and data from the original paper are not reproduced here for copyright reasons. All three diagrams in `figures/` were drawn for this summary. To see the original SEM images and impedance results, view the [published article](https://doi.org/10.1002/adfm.202523540) or the open [bioRxiv preprint](https://www.biorxiv.org/content/10.1101/2025.09.04.674270).*

---

## References

1. Cohen-Gerassi, D. *et al.* (2025). Real-Time, Label-Free Monitoring of Cell Behavior on a Bioelectronic Scaffold. *Advanced Functional Materials*. [doi:10.1002/adfm.202523540](https://doi.org/10.1002/adfm.202523540)
2. Barsoukov, E. and Macdonald, J.R. (2005). *Impedance Spectroscopy*. Wiley. [doi:10.1002/0471716243](https://doi.org/10.1002/0471716243)
3. Bhardwaj, N. and Kundu, S.C. (2010). Electrospinning: A fascinating fiber fabrication technique. *Biotechnology Advances*, 28(3), 325–347. [doi:10.1016/j.biotechadv.2010.01.004](https://doi.org/10.1016/j.biotechadv.2010.01.004)
4. Garg, R. and Vitale, F. (2023). Latest advances on MXenes in biomedical research and health care. *MRS Bulletin*, 48(3), 283–290. [doi:10.1557/s43577-023-00480-0](https://doi.org/10.1557/s43577-023-00480-0)
5. Gizaw, M. *et al.* (2019). The Role of Electrospun Fiber Scaffolds in Stem Cell Therapy for Skin Tissue Regeneration. *Med One*, 4. [doi:10.20900/mo.20190002](https://doi.org/10.20900/mo.20190002)
6. Grieshaber, D. *et al.* (2008). Electrochemical Biosensors – Sensor Principles and Architectures. *Sensors*, 8(3), 1400–1458. [doi:10.3390/s80314000](https://doi.org/10.3390/s80314000)
7. Protyai, M.I.H. and Rashid, A.B. (2024). A comprehensive overview of recent progress in MXene-based polymer composites: Their fabrication processes, advanced applications, and prospects. *Heliyon*, 10(17), e37030. [doi:10.1016/j.heliyon.2024.e37030](https://doi.org/10.1016/j.heliyon.2024.e37030)
8. Lisdat, F. and Schäfer, D. (2008). The use of electrochemical impedance spectroscopy for biosensing. *Analytical and Bioanalytical Chemistry*, 391(5), 1555–1567. [doi:10.1007/s00216-008-1970-7](https://doi.org/10.1007/s00216-008-1970-7)
9. Mostafalu, P. *et al.* (2018). Smart Bandage for Monitoring and Treatment of Chronic Wounds. *Small*, 14(33), 1703509. [doi:10.1002/smll.201703509](https://doi.org/10.1002/smll.201703509)
10. Nasser, R.A. *et al.* (2024). Conducting polymer scaffolds: a new frontier in bioelectronics and bioengineering. *Trends in Biotechnology*, 42(6), 760–779. [doi:10.1016/j.tibtech.2023.11.017](https://doi.org/10.1016/j.tibtech.2023.11.017)
11. Place, E.S., Evans, N.D. and Stevens, M.M. (2009). Complexity in biomaterials for tissue engineering. *Nature Materials*, 8(6), 457–470. [doi:10.1038/nmat2441](https://doi.org/10.1038/nmat2441)
12. Someya, T., Bao, Z. and Malliaras, G.G. (2016). The rise of plastic bioelectronics. *Nature*, 540(7633), 379–385. [doi:10.1038/nature21004](https://doi.org/10.1038/nature21004)
13. Soomro, R.A. *et al.* (2023). Progression in the Oxidation Stability of MXenes. *Nano-Micro Letters*, 15(1). [doi:10.1007/s40820-023-01069-7](https://doi.org/10.1007/s40820-023-01069-7)
14. Wang, C. *et al.* (2024). Wound management materials and technologies from bench to bedside and beyond. *Nature Reviews Materials*, 9, 550–566. [doi:10.1038/s41578-024-00693-y](https://doi.org/10.1038/s41578-024-00693-y)

---

## Author

**Vishnu D A** ([@VDMed](https://github.com/VDMed))

See also: [Brain tumour classification from MRI using hybrid radiomics](https://github.com/VCircuitX/hybrid-radiomics-brain-tumor-classification)

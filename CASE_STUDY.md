# Critical Analysis of Smart Electrospun Scaffolds for Chronic Wound Healing and Real-Time Biosensing

*Full text of my MSc Biomedical Engineering case study. This version corrects one results sentence and two citations from the original. A shorter summary with diagrams is in the [README](README.md).*

## Section 1: Engineering Problem

Chronic wound care does not have scaffolds that can repair tissue and monitor the process of healing in real-time. Most of the existing wound-monitoring systems are fabricated on rigid and non-porous substrates, which restrict their conformability, mechanical compatibility and long-term electrochemical stability in hydrated environments (Mostafalu et al., 2018; Wang et al., 2024). Electrospun scaffolds, on the other hand, are morphologically like the extracellular matrix; they are porous with a porosity of about 90%, but they are in general passive materials without sensing capability (Gizaw et al., 2019). The engineering challenge that Cohen-Gerassi et al. (2025) tackled was to incorporate a conductive sensing interface into a mechanically compliant electrospun scaffold, without compromising the scaffold's porosity, conductivity, or structural integrity. The engineering goal was to have a scaffold that could measure impedance in real‐time and with no labels that would alter the architecture of the scaffold or require destructive biochemical assays (Cohen‐Gerassi et al., 2025).

> 🖼️ **Figure 1: Surface-confined MXene electrode integration on electrospun scaffold architecture enabling real-time impedance monitoring** (Cohen-Gerassi et al., 2025)  
> *This figure belongs to the original authors and is not reproduced here. View it in the [published article](https://doi.org/10.1002/adfm.202523540) or the [open preprint](https://www.biorxiv.org/content/10.1101/2025.09.04.674270).*

## Section 2: Methods and Rationale

The scaffold was constructed using an electrospinning approach, which leaves behind a porous nanofibrous matrix with 2.5% (w/w) of Fmoc-FRGD peptide. As the method was seen to be scalable to ECM and flexible with manufacturability (Bhardwaj and Kundu, 2010), electrospinning was chosen. Electrospun scaffolds also offer increased scaffold stability for deposition of conductive layers compared with hydrogel systems. The MXene Ti3C2Tx was applied to the surface by localised drop-casting, resulting in regions of the surface with an electrical resistance of approximately 70 Ω, and non-coated regions with a conductivity of gigaohm-scale. For bioelectronics, the use of MXenes is extended due to their high surface capacitance and high conductivity (Garg and Vitale, 2023). SEM and EDS analysis showed that the conductive layer did not penetrate the fibre network but was only deposited on the surface and bound to the scaffold. As shown in Figure 1, the MXene layer successfully created a separate upper conductive interface and maintained a porous structure in the scaffold. This was an engineering decision as conductive infiltration would decrease transport efficiency and would affect scaffold compliance (Place et al., 2009). Electrical Impedance Spectroscopy (EIS) was conducted between 0.1 Hz and 1 MHz by using modified Randles equivalent circuit model, which comprises solution resistance (Rs), charge transfer resistance (Rct), double-layer capacitance (Cdl), and constant phase element (CPE):

$$Z(\omega) = R_{s} + \frac{1}{\frac{1}{R_{ct} + CPE} + j\omega C_{dl}}$$

The authors chose Rct due to the domination of the low-frequency impedance behaviour by interfacial charge-transfer processes (Grieshaber et al., 2008). The same electrochemical biosensor studies also revealed that the obstruction of the interface causes a change in the value of Rct which is also considered as a sensitive marker for the obstruction of the interface (Varshney and Li, 2009).

## Section 3: Results Interpretation

The most notable engineering result was the proof that a surface confined conductive architecture could maintain functionality of the scaffold while providing stable monitoring of the impedance. With cells present, the Rct of the MXene-coated scaffold increased from approximately 370–800 Ω to more than 5000 Ω during operation, while the scaffold-only control changed only slightly (Cohen-Gerassi et al., 2025). The large dynamic range exhibited good sensitivity to changes at the interface.

Both experimental results and the electrochemical sensing literature suggested that the capacitance-based parameters should not be the primary focus. Temporal variability was observed in Cdl while the correlation of Rct with interface occupation was more stable and better. Such capacitance instability behaviour has been observed in the past in impedance biosensors due to frequency dependent noise and uneven interfaces (Lisdat and Schäfer, 2008). Scaffold only controls had very small changes in impedance, especially at low frequencies, while scaffold electrodes had significant changes in impedance, particularly at the low frequencies (Cohen-Gerassi et al., 2025). This means that the predominant electrical response was from the interfacial obstruction of ionic transport pathways instead of the bulk conductivity drift.

> 🖼️ **Figure 2: Time-dependent impedance spectra and Rct progression demonstrating increased interfacial resistance during scaffold occupation** (Cohen-Gerassi et al., 2025)  
> *This figure belongs to the original authors and is not reproduced here. View it in the [published article](https://doi.org/10.1002/adfm.202523540) or the [open preprint](https://www.biorxiv.org/content/10.1101/2025.09.04.674270).*

The sigmoidal response indicates that the sensor is saturated in the transport-limited regime at high proportions of interface occupation, as would be expected for an impedance-controlled electrochemical system (Barsoukov and Macdonald, 2005).

## Section 4: Critical Evaluation

### Limitation 1: MXene Electrochemical Instability

The first limitation is the electrochemical instability for MXene. One of the drawbacks is the long-term electrochemical instability of Ti3C2Tx MXene in the presence of water and oxygen. The results in the past revealed that MXene gradually oxidizes at physiological temperatures and its conductivity decreases over time, adding in structural defects (Soomro et al., 2023; Protyai and Rashid, 2024). The drift in the oxidation state of the interface may affect the reliability of calibration for impedance sensing. Even with no obstructions in the way, the scaffold-only controls did demonstrate a gradual drift in impedance, as shown in Figure 2 (Cohen‐Gerassi et al., 2025).

### Limitation 2: Simplified Electrochemical Environment

The sensing platform was tested only in static in vitro environment. However, impedance spectroscopy is highly susceptible to hydration variability, ionic concentration change, protein adsorption and motion artifacts (Nasser et al., 2024). The exudates and interfaces in real wound environments are not only dynamic and variable but can also change impedance regardless of the presence of the scaffold.

### Translational Challenge: Manufacturing Reproducibility

The electrodes of MXene were fabricated manually by drop-casting the film, causing variations in the thickness and surface geometry. Studies on flexible electronics have shown that impedance behaviour is strongly influenced by electrode morphology and the consistency of the conductive path (Someya, Bao and Malliaras, 2016).

### Trade-Off and Oversight

Sensitivity of the sensor was the main consideration in the scaffold design. Surface-confined conductive layers enhanced interface responsiveness and maintained porosity; however, thin conductive surfaces are prone to delamination, cracking due to cell swelling, and electrochemical degradation under physiological conditions (Cohen‐Gerassi et al., 2025).

## Section 5: Innovation and Follow-Up

One extension of the logic of the engineering design is to imagine a microelectrode array with multiple sensing interfaces that could be integrated into the surface of the scaffold. Distributed electrodes could produce spatial impedance maps throughout the scaffold rather than having to produce one global Rct value. Protyai and Rashid (2024) reported that polymer encapsulation can help decrease the oxidation of MXenes while maintaining their conductivity. This modification would directly address the conductivity drift issue and keep the scaffold flexible and sensing without compromising any of the performance aspects.

## Reference List

- Barsoukov, E. and Macdonald, J.R. (2005). Impedance Spectroscopy. Wiley. doi:https://doi.org/10.1002/0471716243.

- Bhardwaj, N. and Kundu, S.C. (2010). Electrospinning: A fascinating fiber fabrication technique. Biotechnology Advances, 28(3), pp.325–347. doi:https://doi.org/10.1016/j.biotechadv.2010.01.004.

- Cohen‐Gerassi, D., Loboda, O., Jog, A., Messer, O., Goldstein, D.A., Reuveni, T., Aviv, M., Sitt, A., Shacham‐Diamand, Y., Sokol, M. and Adler‐Abramovich, L. (2025). Real‐Time, Label‐Free Monitoring of Cell Behavior on a Bioelectronic Scaffold. Advanced Functional Materials, 36(30). doi:https://doi.org/10.1002/adfm.202523540.

- Garg, R. and Vitale, F. (2023). Latest advances on MXenes in biomedical research and health care. MRS Bulletin, 48(3), pp.283–290. doi:https://doi.org/10.1557/s43577-023-00480-0.

- Gizaw, M., Faglie, A., Pieper, M., Poudel, S. and Chou, S. (2019). The Role of Electrospun Fiber Scaffolds in Stem Cell Therapy for Skin Tissue Regeneration. Med one, 4. doi:https://doi.org/10.20900/mo.20190002.

- Grieshaber, D., MacKenzie, R., Vörös, J. and Reimhult, E. (2008). Electrochemical Biosensors - Sensor Principles and Architectures. Sensors, 8(3), pp.1400–1458. doi:https://doi.org/10.3390/s80314000.

- Protyai, M.I.H. and Rashid, A.B. (2024). A comprehensive overview of recent progress in MXene-based polymer composites: their fabrication processes, advanced applications, and prospects. Heliyon, 10(17), pp.e37030–e37030. doi:https://doi.org/10.1016/j.heliyon.2024.e37030.

- Lisdat, F. and Schäfer, D. (2008). The use of electrochemical impedance spectroscopy for biosensing. Analytical and Bioanalytical Chemistry, 391(5), pp.1555–1567. doi:https://doi.org/10.1007/s00216-008-1970-7.

- Mostafalu, P., Tamayol, A., Rahimi, R., Ochoa, M., Khalilpour, A., Kiaee, G., Yazdi, I.K., Bagherifard, S., Dokmeci, M.R., Ziaie, B., Sonkusale, S.R. and Khademhosseini, A. (2018). Smart Bandage for Monitoring and Treatment of Chronic Wounds. Small, 14(33), p.1703509. doi:https://doi.org/10.1002/smll.201703509.

- Nasser, R.A., Arya, S.S., Alshehhi, K.H., Teo, J.C.M. and Pitsalidis, C. (2024). Conducting polymer scaffolds: a new frontier in bioelectronics and bioengineering. Trends in Biotechnology, 42(6), pp.760–779. doi:https://doi.org/10.1016/j.tibtech.2023.11.017.

- Place, E.S., Evans, N.D. and Stevens, M.M. (2009). Complexity in biomaterials for tissue engineering. Nature Materials, 8(6), pp.457–70. doi:https://doi.org/10.1038/nmat2441.

- Someya, T., Bao, Z. and Malliaras, G.G. (2016). The rise of plastic bioelectronics. Nature, 540(7633), pp.379–385. doi:https://doi.org/10.1038/nature21004.

- Soomro, R.A., Zhang, P., Fan, B., Wei, Y. and Xu, B. (2023). Progression in the Oxidation Stability of MXenes. Nano-Micro Letters, 15(1). doi:https://doi.org/10.1007/s40820-023-01069-7.

- Varshney, M. and Li, Y. (2009). Interdigitated array microelectrodes based impedance biosensors for detection of bacterial cells. Biosensors and Bioelectronics, 24(10), pp.2951–2960. DOI: https://doi.org/10.1016/j.bios.2008.10.001.

- Wang, C., Shirzaei Sani, E., Shih, C.-D., Lim, C.T., Wang, J., Armstrong, D.G. and Gao, W. (2024). Wound management materials and technologies from bench to bedside and beyond. Nature Reviews Materials, [online] pp.1–17. doi: https://doi.org/10.1038/s41578-024-00693-y.

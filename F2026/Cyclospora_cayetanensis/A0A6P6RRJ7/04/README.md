# _Cyclospora cayetanensis_ L-lactate Dehydrogenase
# A0A6P6RRJ7


## Description of the protein 

L-lactate dehydrogenase (LDH) in the obligate intracellular apicomplexan parasite _Cyclospora cayetanensis_ is an enzyme that catalyzes the reversible conversion of (S)-lactate and NAD+ into pyruvate, NADH, and H+. UniProt and published literature report no annotated post-translational modification sites on this enzyme. Inside the host small intestinal cells, _C. cayetanensis_ lacks a standard mitochondrial Complex I and relies heavily on glycolysis for ATP production. During active glycolysis, _C. cayetanensis_ LDH runs in the reverse direction to regenerate NAD+ and maintain the anaerobic metabolic steady state required for parasite replication.


1. Labeled _C. cayetanensis_ LDH dimer and active-site residues (His187, Arg100, Asn132, Arg163, Ile20, Asp40, Ile130)
![Labeled dimer and active site](images/fig1_dimer_active_site.png)

## Comparison of the protein with the human isoforms
2. Multiple sequence alignment comparing _C. cayetanensis_ LDH against human LDH isoforms (LDHA, LDHB, LDHC, and LDHC)
![Multiple Sequence Alignment](images/fig3_msa_isoforms.png)

3. 3D structural superposition of _C. cayetanensis_ LDH with human LDH isoform dimers and tetramers (A), monomers (B) and human LDHA (C)
![3D Structural Superposition](images/fig4_structural_overlay.png)
## Predicted druggable site
Pocketeer identified Pocket 1 (_C. cayetanensis_ coordinates: x = 5.56, y = 10.34, z = 3.30) as the top druggable cavity. Pocket 1 sits inside each subunit away from the central dimer interface.

4. Annotated dimer location, interacting pocket residues, and local secondary structure of Pocket 1
![Predicted Druggable Pocket](images/fig5_pocket_location.png)



## GNINA data

5. Summary of GNINA docking, picolinate derivatization, and human LDHA selectivity

| Compound | Target Receptor | Affinity (kcal/mol) | CNN Pose Score | CNN Affinity (pK) |
| :--- | :--- | :---: | :---: | :---: |
| Picolinate (#1 hit after round one) | _C. cayetanensis_ LDH | -5.28 | 0.6669 | 3.10 |
| Picolinate_N (#1 hit after round two) | _C. cayetanensis_ LDH | -5.69 | 0.7034 | 3.39 |
| Picolinate_N_OH (Final inhibitor chosen, #1 hit overall) | _C. cayetanensis_ LDH | -6.05 | 0.6467 | 3.47 |
| Picolinate_N_OH (Docked to LDHA) | Human LDHA | -5.31 | 0.3403 | 3.27 |


6. Docked `picolinate_N_OH` pose and surrounding pocket interactions within _C. cayetanensis_ LDH using Boltz-2 (A) and GNINA (B)
![Docked inhibitor in _C. cayetanensis_ LDH](images/fig2_boltz_gnina_site.png)

7. 2D Chemical evolution of (`picolinate` -> `picolinate_N` -> `picolinate_N_OH`) (A) and 3D overlay of evolving inhibitor from DeepFrag and GNINA
![Chemical Evolution of picolinate](images/fig6_picolinate_evolution.png)


8. Structural superposition of Boltz-2 and GNINA poses for `picolinate_N_OH` in _C. cayetanensis_ LDH (A) and human LDHA (B)
![Selectivity Overlay](images/fig7_selectivity_overlay.png)

9. Boltz-2 binding confidence and affinity predictions for `picolinate_N_OH`

| Target Receptor | Confidence Score | Ligand ipTM | Predicted Affinity (log10 IC50) | Binding Probability |
| :--- | :---: | :---: | :---: | :---: |
| _C. cayetanensis_ LDH | 0.948 | 0.977 | 1.45 | 0.569 |
| Human LDHA | 0.952 | 0.954 | 1.94 | 0.533 |


## Conclusions and key takeaways
Yes, the final inhibitor (`picolinate_N_OH`) is selective for _Cyclospora cayetanensis_ LDH over human LDHA. Both docking methods consistently supported this selectivity. In GNINA, `picolinate_N_OH` showed a stronger binding affinity (-6.05 kcal/mol vs -5.31 kcal/mol), nearly double the CNN pose score (0.6467 vs 0.3403), and higher CNN affinity (3.47 pK vs 3.27 pK) in _C. cayetanensis_ LDH compared to human LDHA. Boltz-2 reinforced these findings with a stronger predicted affinity (1.45 vs 1.94 log10 IC50), higher ligand ipTM confidence (0.977 vs 0.954), and higher binding probability (0.569 vs 0.533) for the parasite enzyme. Structurally, the addition of an amino group at C6 and a hydroxyl group at C3 enabled favorable hydrogen-bonding and electrostatic interactions with subtle loop and side-chain differences in Pocket 1 of _C. cayetanensis_ LDH. This shows promise for selectively disrupting glycolysis in the parasite while not harming the healthy human host cells.


## Author

Sarah Cook


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

## References

* Almeria, S., Cinar, H. N., & Dubey, J. P. (2019). *Cyclospora cayetanensis* and cyclosporiasis: An update. *Microorganisms*, 7(9), 317. [DOI](https://doi.org)

* Boucher, J. I., Jacobowitz, J. R., Beckett, B. C., Classen, S., & Theobald, D. L. (2014). An atomic-resolution view of neofunctionalization in the evolution of apicomplexan lactate dehydrogenases. *eLife*, 3, e02304. [DOI](https://doi.org)

* Centers for Disease Control and Prevention. (2026, September 18). *Clinical overview of cyclosporiasis*. [Link](https://cdc.gov)

* Cleveland Clinic. (n.d.). *What is cyclosporiasis?* Retrieved December 10, 2026. [Link](https://clevelandclinic.org)

* EMBL-EBI. (n.d.). *α-helix | Foundations of protein structure*. Retrieved December 10, 2026. [Link](https://ebi.ac.uk)

* He, L., Bastos, R. G., Yu, L., Laughery, J. M., & Suarez, C. E. (2022). Lactate dehydrogenase as a potential therapeutic drug target to control *Babesia bigemina*. *Frontiers in Cellular and Infection Microbiology*, 12, 870852. [DOI](https://doi.org)

* Jakubowski, H., & Flatt, P. (2026). 13.2: Fates of Pyruvate under Anaerobic Conditions—Fermentation. *Biology LibreTexts*. [Link](https://libretexts.org)

* Kayamba, F., Faya, M., Pooe, O. J., Kushwaha, B., Kushwaha, N. D., Obakachi, V. A., Nyamori, V. O., & Karpoormath, R. (2021). Lactate dehydrogenase and malate dehydrogenase: Potential antiparasitic targets for drug development studies. *Bioorganic & Medicinal Chemistry*, 50, 116458. [DOI](https://doi.org)

* Lipinski, C. A., Lombardo, F., Dominy, B. W., & Feeney, P. J. (2001). Experimental and computational approaches to estimate solubility and permeability in drug discovery and development settings. *Advanced Drug Delivery Reviews*, 46(1–3), 3–26. [DOI](https://doi.org)

* Liu, S., Wang, L., Zheng, H., Xu, Z., Roellig, D. M., Li, N., Frace, M. A., Tang, K., Arrowood, M. J., Moss, D. M., Zhang, L., Feng, Y., & Xiao, L. (2016). Comparative genomics reveals *Cyclospora cayetanensis* possesses coccidia-like metabolism and invasion components but unique surface antigens. *BMC Genomics*, 17(1), 316. [DOI](https://doi.org)

* McNutt, A. T., Francoeur, P., Aggarwal, R., Masuda, T., Meli, R., Ragoza, M., Sunseri, J., & Koes, D. R. (2021). GNINA 1.0: Molecular docking with deep learning. *Journal of Cheminformatics*, 13(1), 43. [DOI](https://doi.org)

* McNutt, A. T., Li, Y., Meli, R., Aggarwal, R., & Koes, D. R. (2025). GNINA 1.3: The next increment in molecular docking with deep learning. *Journal of Cheminformatics*, 17(1), 28. [DOI](https://doi.org)

* Neurosnap. (n.d.). *Boltz-2 online: Guide & workflow*. Retrieved December 11, 2026. [Link](https://neurosnap.ai)

* Passaro, S., Corso, G., Wohlwend, J., Reveiz, M., Thaler, S., Somnath, V. R., Getz, N., Portnoi, T., Roy, J., Stark, H., Kwabi-Addo, D., Beaini, D., Jaakkola, T., & Barzilay, R. (2025). Boltz-2: Towards accurate and efficient binding affinity prediction. *bioRxiv*. [DOI](https://doi.org)

* Pineda, J. R. E. T., Callender, R., & Schwartz, S. D. (2007). Ligand binding and protein dynamics in lactate dehydrogenase. *Biophysical Journal*, 93(5), 1474–1483. [DOI](https://doi.org)

* Sebaugh, J. L. (2011). Guidelines for accurate EC50/IC50 estimation. *Pharmaceutical Statistics*, 10(2), 128–134. [DOI](https://doi.org)

* UniProt Consortium. (2025). *UniProtKB – A0A6P6RRJ7, P00338, P07195, P07864, and Q86WU2*. Retrieved November 30, 2026. [Link](https://uniprot.org)

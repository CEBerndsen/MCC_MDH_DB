# Homo sapiens and MDH2
# P40926
# phosphorylation of T180 (T204 in structure)


## Description

# Malate dehydrogenase is an homodimeric enzyme that is necessary for the TCA cycle by catalyzing reversible oxidation of malate and NAD+ to oxaloacetate and NADH leading to ATP. This enzyme is essential for cellular respiration and is located in the mitochondrial matrix (Minárik et al., 2002). There are two types of malate dehydrogenase which are known as MDH1 (cytoplasm) and MDH2 (mitochondria). Biologically MDH1 regulates the redox state of cytosol which helps maintain glycolysis, metabolism, and cellular energy. This enzyme undergoes a redox reaction that converts malate to oxaloacetate producing NADH or oxaloacetate to malate consuming NADH (Lo et al., 2005). The enzyme MDH2 directly supports the TCA cycle helping support human cellular respiration. On a structural level the L-lactate dehydrogenase is a homodimer that converts malate to oxaloacetate providing NADH for oxidative phosphorylation. When OAA is produced by malate it decides if the mitochondria should burn succinate or NADH for ATP (Molinié et al., 2022). MDH2 is responsible for its hydride transfer to NAD+ and is located in the central metabolic position. This enzyme is energy demanding for high capacity tissues like the lungs, heart, skeletal muscle, and brain. If there is even a small mutation/modification in the amino acid sequence it could lead to decreased ATP production and an impaired TCA cycle. 

1. image of the unmodified site
![The Unmodified site sequence in molstar with THR-204 having four weak interactions with ALA-201, GLY-199, and ASN-145.](images/Original_ MDH2.png)

2. image of modification site
![The modification site for MDH2. The newly added TPO-204 replacing THR-204 has hydrogen bonding with GLY-199, ALA-201, and ASN-145.](images/Modified_Image.png)


## Effect of the sequence variant and PTM on MDH dynamics

Part 3 from the Project 4 report

1. Image of aligned PDB files (no solvent)
![The RMSD of the final frame from MD simulations of MDH2 and MDHT180D was 1.488744 Å. The unmodified MDH2 is shown in green and yellow while the modified form is purple and pink.](images/MDH2_Modified_and_Unmodified_Alignment.png)

2. Image of the site with the aligned PDB files (no solvent)
![After simulation, the overall protein structures are similar as well as the area surrounding the modification sites. The newly added TPO-204 replacing THR-204 has hydrogen bonding with GLY-199, ALA-201, and ASN-145. The phosphorylated THR-204 had all four of the original MDH2 interactions.](images/Modified_and_Unmodified_R204_Alignment.png)

3. Annotated RMSF plot showing differences between the simulations
![The mimic dimer has a N-terminus at subunit 1 at residue 1 with a C-terminus at subunit 338. Subunit 2 spans residues 339-676, while the N-terminus starts at residue 339 the C-terminus ends at residue 676. This graph demonstrates a continuous numbering throughout all 676 residues, while the subunits depict two polypeptide chains. The RMSF value shows that residues around 115 and 450 have flexibility with values greater than 5 angstrom. This is assuming the same amino acid in both subunits. Residues near 115 and 450 likely are located in a loop region for better substrate access.](images/rmsf_plot.png)

4. Annotated plots of pKa for the key amino acids
![Overall the modification did affect the pKa values of the active site histidine. The original MDH2 active site has a basic pH of 7.4 and the mimic amino acid with ASP-204 has a pKa of 6.39. The mimicked amino acid sidechain is deprotonated carrying a negative charge. The active site histidine had a higher pKa with the mimic in comparison to the original.](images/pka_plots.png)

5. If needed, show ligand bound images and how modification affects substrate binding

Description of the data and changes


## Comparison of the mimic and the authentic PTM
![The mimic variant and TPO-204 do not match well when looking at the structures aligned. The modified sequence is oriented outward from the active site and has the same four interactions (ASN-145, ALA-201, GLY-199)  as the unmodified MDH2. This is different from the mimic variant that converts the neutral polar alcohol group to a negatively charged carboxylate. Ultimately not maintaining the weak interaction with ASN-145 and keeping the hydrogen bonding with ALA-201 and GLY-199. The mimic disrupts the catalytic process by constraining the active site. Looking at the RMSF values simulated from the mimic variant there were higher angstrom peaks indicating more flexibility. This is different from the modified one assuming that it has similar RMSF values as the original MDH2 indicating a more rigid loop and stable active site.](images/Modified_and_Mimic_R204_Alignment.png)
Part 4 from the Project 4 report outline
include images as needed


### Colab notebook links

Provide file names of completed colab notebooks
CoLab_1


## Authors

Eric Price

## Deposition Date

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Molinié, T., Cougouilles, E., David, C., Cahoreau, E., Portais, J.-C., & Mourier, A. (2022). MDH2-produced OAA is a metabolic switch rewiring the fuelling of respiratory chain and TCA cycle. Biochimica et Biophysica Acta (BBA) – Bioenergetics, 1863(3), 148532. ![10.1016](j.bbabio.2022.148532)

* Lo, A. S.-Y.; Liew, C.-T.; Ngai, S.-M.; Tsui, S. K.-W.; Fung, K.-P.; Lee, C.-Y.; Waye, M. M.-Y. Developmental regulation and cellular distribution of human cytosolic malate dehydrogenase (MDH1). Journal of Cellular Biochemistry 2005, 94 (4), 763–773 ![10.1002](jcb.20343)


# Malate Dehydrogenase from *Cochliomyia hominivorax*
# ACRADG_001551


Malate dehydrogenase (MDH) is an enzyme that helps the body’s cells produce energy. It works by converting malate into oxaloacetate and using NAD⁺ to produce NADH. This reaction is part of the citric acid cycle, which is important for making energy in cells. MDH also plays a role in the malate-aspartate shuttle, which helps move energy-related molecules between different parts of the cell. In humans, there are two main types of MDH: MDH1, which is found in the cytoplasm, and MDH2, which is found in the mitochondria. Even though they are found in different parts of the cell, both enzymes do the same general job. Comparing the screwworm MDH protein to human MDH1 and MDH2 can help us understand how similar or different their protein sequences, structures, and binding sites are.


1. 
![Protein structure of Cochliomyia hominivorax malate dehydrogenase](images/protein.png)

## Comparison of the protein with the human isoforms
2. alignment figure
![Sequence alignment comparing screwworm MDH with human MDH1 and MDH2](images/comparison.png)
The amino acid sequences of ACRADG_001551 were compared with human MDH1 and MDH2 to identify similarities and differences. The alignment showed conserved regions as well as differences in amino acids. One important difference was a glycine residue in ACRADG_001551 at a position corresponding to a catalytic histidine in human MDH2. This difference could affect enzyme activity and the chemical properties of the binding pocket.

3. image(s) different sites
![Comparison of different binding pockets in screwworm and human malate dehydrogenase](images/pockets.png)## Predicted druggable site
The protein structures were compared using Mol*. Although the proteins showed similarities in their overall structures, differences in amino acids may affect the shape and chemical properties of their binding pockets. These differences are important when considering whether a molecule could bind more favorably to the screwworm protein than to the human proteins.
4. Annotated image(s) of druggable site comparison

Pocketeer was used to identify potential binding pockets in the predicted structure of ACRADG_001551. One pocket was selected for molecular docking with GNINA. The docking region was centered at X = -6.899, Y = 0.676, and Z = 0.270, with box dimensions of 37.13 × 40.17 × 62.76. The selected pocket was used to screen small molecules and investigate possible inhibitors.


## GNINA data

5. Table of relevant interaction data
Pocketeer was used to identify a potential binding pocket in ACRADG_001551. GNINA was then used to screen a library of 19 small molecules based on their predicted binding affinities and CNN scores. Benzenesulfonamide was selected as the strongest initial hit and was modified using DeepFrag. The modified molecules were docked again using GNINA to compare their predicted binding affinities.
| Molecule | Predicted affinity (kcal/mol) |
|---|---:|
| Benzenesulfonamide | -5.91 |
| Benzoic acid | -5.50 |
| Phenylurea | -5.37 |
| Trifluoromethylbenzene | -5.30 |
| Picolinate | -5.16 |
Benzenesulfonamide had the most favorable predicted binding affinity during the initial screening and was selected for further modification using DeepFrag. More negative docking scores generally indicate more favorable predicted binding.
### DeepFrag optimization results

| Molecule | Predicted affinity (kcal/mol) |
|---|---:|
| Original benzenesulfonamide | -5.91 |
| Modification 1 | -5.68 |
| Modification 2 | -5.27 |
| Modification 3 | -6.01 |
| Second-round modification 1 | -4.57 |
| Second-round modification 2 | -5.19 |
| Second-round modification 3 | -6.03 |
Modification 3 from the first round was selected for further investigation because it had a predicted affinity of -6.01 kcal/mol and a CNN pose score of approximately 0.901. Although one second-round modification had a slightly more favorable affinity of -6.03 kcal/mol, its CNN pose score was only approximately 0.318. Therefore, the -6.01 kcal/mol molecule was selected for the final comparison.
6. Image of initial molecule bound to non-human protein

7. Images showing the new molecules from DeepFrag and GNINA workflow
![DeepFrag visualization showing a modified fragment in the protein binding pocket](images/deepfrag_molecules.png)

8. Images showing human and non-human protein bound to ultimate molecule

9. Table of final affinities
| Protein | Predicted affinity (kcal/mol) |
|---|---:|
| Screwworm ACRADG_001551 | -6.01 |
| Human MDH1 | -6.33 |
| Human MDH2 | -6.53 |
The final modified molecule did not show the desired selectivity for the screwworm protein. Both human MDH1 and MDH2 had more favorable predicted binding affinities than ACRADG_001551. This suggests that the molecule may bind more favorably to the human proteins rather than selectively targeting the screwworm protein.
The final candidate's SMILES string is:

c1(cc(cc(c1)F)C=O)S(=O)(=O)N

The final candidate file is included in the data folder.
## Conclusions and key takeaways
The goal of this project was to develop a potential inhibitor for ACRADG_001551 that would bind more favorably to the screwworm protein than to human MDH1 and MDH2. Initial screening identified benzenesulfonamide as the strongest-scoring compound, with a predicted affinity of -5.91 kcal/mol. After several rounds of modification using DeepFrag and GNINA, a modified molecule was identified with an improved predicted affinity of approximately -6.01 kcal/mol.

However, the final molecule did not show the desired selectivity. Its predicted affinity was -6.01 kcal/mol for ACRADG_001551, compared with -6.33 kcal/mol for human MDH1 and -6.53 kcal/mol for human MDH2. This means that the molecule was predicted to bind more favorably to both human proteins.

If ACRADG_001551 functions as a malate dehydrogenase-like enzyme, inhibiting it could potentially affect metabolism in the screwworm. However, its exact function and the effects of inhibiting it are still uncertain. The molecule would also need further testing because it may interact with human MDH proteins.

One advantage of this project approach was that computational tools allowed a smaller group of molecules to be screened and modified without testing millions of compounds. However, screening only 19 molecules limited the variety of compounds available. Computational predictions also cannot confirm actual binding or inhibition, so laboratory testing would be necessary.

Overall, the project showed that improving predicted binding affinity does not always improve selectivity. Additional modifications and experimental testing would be needed to develop a more selective inhibitor.


## Avery Green


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* de Lorenzo, L., Stack, T. M. M., Fox, K. M., & Walstrom, K. M. (2024). Catalytic mechanism and kinetics of malate dehydrogenase. *Essays in Biochemistry, 68*(2), 73–82. [DOI](https://doi.org/10.1042/EBC20230086)

* Eo, Y., Duong, M. T. H., & Ahn, H.-C. (2022). Structural comparison of hMDH2 complexed with natural substrates and cofactors: The importance of phosphate binding for active conformation and catalysis. *Biomolecules, 12*(9), 1175. [DOI](https://doi.org/10.3390/biom12091175)

* Goward, C. R., & Nicholls, D. J. (1994). Malate dehydrogenase: A model for structure, evolution, and catalysis. *Protein Science, 3*(10), 1883–1888. [DOI](https://doi.org/10.1002/pro.5560031027)

* McNutt, A. T., et al. (2021). GNINA 1.0: Molecular docking with deep learning. *Journal of Cheminformatics, 13*, 43. [DOI](https://doi.org/10.1186/s13321-021-00522-2)

* Green, H., Koes, D. R., & Durrant, J. D. (2021). DeepFrag: A deep convolutional neural network for fragment-based lead optimization. *Chemical Science, 12*, 8036–8047. [DOI](https://doi.org/10.1039/D1SC00163A)

* OpenAI. (2026). ChatGPT. Used to help explain sequence alignments, structural comparisons, binding pocket identification, docking results, and protein selectivity, and to organize and improve wording throughout the project.

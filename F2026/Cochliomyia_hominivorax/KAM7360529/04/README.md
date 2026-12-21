# *Cochliomyia hominivorax* (ScrewWorm) — Malate Dehydrogenase (MDH2)
# UniProt/GenBank number: 334-residue AlphaFold3 model


## Description of the protein

Malate dehydrogenase (MDH) catalyzes the reversible NAD/NADH-dependent oxidation of malate to oxaloacetate, playing a central role in cellular energy metabolism and central carbon metabolism. This project examines *Cochliomyia hominivorax* (screwworm) MDH2 (334 residues, 2,468 atoms in Chain A from the AlphaFold3 model) and evaluates small-molecule binding at **Pocket 6** (centroid: `14.733, 1.799, 13.022`; volume: `5225.875`; Pocketeer score: `0.9839`; 54 residues) using GNINA docking and DeepFrag optimization.


1. image of the protein with annotations
![ScrewWorm MDH2 homodimer architecture and target pocket](images/Figure1_ScrewWorm_MDH2_Homodimer_Architecture_Target_Pocket.jpeg)

## Comparison of the protein with the human isoforms
2. alignment figure
![Structural and sequence alignment of ScrewWorm MDH2 with human MDH homologs](images/Figure2_Structural_Sequence_Alignment_Human_Homologs.jpeg)

3. image(s) different sites
![Sequence and structural alignment comparisons](images/RealAlignment.png)
## Predicted druggable site
4. Annotated image(s) of druggable site comparison
![Pocket 6 compound leaderboard and druggable site analysis](images/Pocket6_CompoundList_ScreenshotForDeepFrag.png)



## GNINA data

5. Table of relevant interaction data

| Compound Name | SMILES | Target / Pocket | Best Affinity (kcal/mol) | CNN Pose Score | CNN Affinity (pK) | CNN VS Score |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| `phenylurea` (initial lead) | `NC(=O)Nc1ccccc1` | ScrewWorm MDH2 (Pocket 6) | -5.80825 | 0.8852 | 3.9438 | 3.4910 |
| `F-phen.` (DeepFrag hit) | `NC(=O)Nc1cc(ccc1)F` | ScrewWorm MDH2 (Pocket 6) | -5.94955 | 0.8956 | 4.1693 | 3.7341 |
| `Cl-phen` (Cl-Phenylurea, top hit) | `NC(=O)Nc1cc(ccc1)Cl` | ScrewWorm MDH2 (Pocket 6) | -6.05981 | 0.8614 | 4.1592 | 3.5827 |
| `Cl-phen` (Cl-Phenylurea, Pose 1) | `NC(=O)Nc1cc(ccc1)Cl` | Human MDH2 (Pocket 3) | -5.73544 | 0.8493 | 3.9806 | 3.3808 |
| `Cl-phen` (Cl-Phenylurea, Pose 1) | `NC(=O)Nc1cc(ccc1)Cl` | Human MDH1 (Pocket 4) | -4.44737 | 0.5979 | 3.2308 | 1.9316 |

6. Image of initial molecule bound to non-human protein
![Binding pose and interactions of phenylurea in ScrewWorm MDH2](images/Figure3_Binding_Pose_Interactions_Phenylurea_ScrewWorm_MDH2.jpeg)

7. Images showing the new molecules from DeepFrag and GNINA workflow
![Affinity enhancement with Cl-phenylurea derivative](images/Figure4_Affinity_Enhancement_Cl-phenylurea_Derivative.jpeg)


8. Images showing human and non-human protein bound to ultimate molecule
![Species selectivity of Cl-phenylurea across ScrewWorm MDH2 and human isoforms](images/Figure5_Species_Selectivity_Cl-Phenylurea.jpeg)
9. Table of final affinities

| Ligand | ScrewWorm MDH2 (Pocket 6) Affinity | Human MDH2 (Pocket 3) Affinity | Human MDH1 (Pocket 4) Affinity | Notes |
| :--- | :---: | :---: | :---: | :--- |
| Phenylurea (`NC(=O)Nc1ccccc1`) | -5.81 kcal/mol (`-5.80825`) | — | — | Initial lead compound |
| Cl-Phenylurea (`NC(=O)Nc1cc(ccc1)Cl`) | -6.06 kcal/mol (`-6.05981`) | -5.74 kcal/mol (`-5.73544`) | -4.45 kcal/mol (`-4.44737`) | Strongest affinity on ScrewWorm MDH2 (-6.06 kcal/mol) vs. Human MDH2 (-5.74 kcal/mol) and Human MDH1 (-4.45 kcal/mol) |

## Conclusions and key takeaways
-- **Is the molecule specific?** `Cl-phen` (Cl-Phenylurea) shows more favorable predicted binding affinity for *Cochliomyia hominivorax* MDH2 Pocket 6 (`-6.06 kcal/mol`) than for Human MDH2 (`-5.74 kcal/mol`) or Human MDH1 (`-4.45 kcal/mol`), though wet-lab/experimental validation is still needed to confirm biological specificity.
-- **How do you know?** In GNINA docking, `Cl-phen` achieved `-6.05981 kcal/mol` (CNN pose score `0.8614`, CNN affinity `4.1592 pK`) on ScrewWorm MDH2 Pocket 6, outperforming the starting `phenylurea` scaffold (`-5.80825 kcal/mol`) and showing a more negative binding energy than on Human MDH2 Pocket 3 (`-5.73544 kcal/mol`) and Human MDH1 Pocket 4 (`-4.44737 kcal/mol`).
-- **Supporting evidence:**
  * Screening DeepFrag hits on ScrewWorm MDH2 Pocket 6 ranked `Cl-phen` (`-6.05981 kcal/mol`) and `F-phen.` (`-5.94955 kcal/mol`) ahead of `phenylurea` (`-5.80825 kcal/mol`).
  * Across targets in `Comparison_Project4.xlsx`, `Cl-Phenylurea` reached `-6.06` on ScrewWorm MDH2 (Pocket 6), `-5.74` on Human MDH2 (Pocket 3), and `-4.45` on Human MDH1 (Pocket 4).
  * Structural complex files (`pose_phenylurea_complex_ScrewWorm.pdb`, `pose_Cl-phenylurea_complex_ScrewWorm.pdb`, `pose_1_complex_Human_MDH2.pdb`, and `pose_1_complex_Human_MDH1.pdb`) and raw pose images are included for visual verification.


## Author

Jessica Gearhart


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* McNutt, A. T. et al. GNINA 1.0: molecular docking with deep learning. *Journal of Cheminformatics* (2021) [DOI](https://doi.org/10.1186/s13321-021-00522-2)

* Le Guilloux, V., Schmidtke, P. & Tuffery, P. Fpocket: An open source platform for ligand pocket detection. *BMC Bioinformatics* (2009) [DOI](https://doi.org/10.1186/1471-2105-10-168)

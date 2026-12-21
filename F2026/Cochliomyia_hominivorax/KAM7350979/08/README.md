# Cochliomyia hominivorax - Malate Dehydrogenase 1 (MDH1)
# GenBank: KAM7350979.1


## Description of the protein 

Describe MDH/LDH and what is known about the protein and its biochemistry

Malate dehydrogenase is an enzyme involved in several metabolic pathways, including the citric acid cycle, glyconeogenesis, and the malate-aspartate shuttle. It catalyzes the reversible conversion of L-malate to oxaloacetate using NAD+ and producing NADH and H+. Humans have two major forms of this enzyme, MDH1, which is found in the cytosol, and MDH2, which is located in the mitochondria. MDH generally exists as a homodimer, and its overall structure is highly conserves across many species (Takahashi-Íñiguez et al., 2016; Minárik et al., 2002).The protein analyzed in this project was malate dehydrogenase 1 (MDH1) from Cochliomyia hominivorax, commonly known as the New World screwworm. This parasitic fly is responsible for myiasis, a condition that occurs where larvae infect living tissue (CDC, 2025). Inhibiting MDH1 in the New World screwworm may disrupt key metabolic processes and reduce the parasite's ability to produce energy, ultimately affecting its growth and survival.


1. image of the protein with annotations
![Structure of screwworm MDH1 showing chain A in purple, chain B in pink, the dimer interface and the ligand in orange.](images/MDH1_dimer.png)

## Comparison of the protein with the human isoforms
A multiple sequence alignment was performed using Biotite in Google Colab to compare the amino acid sequences of screwworm MDH1, human MDH1, and human MDH2. The proteins consist of 333, 334, and 338 amino acids. Many regions were highly conserved among all  three proteins, although several amino acid substitutions and alignment gaps were identified. Screwworm MDH1 showed greater sequence similarity to MDH1. 
2. alignment figure
![Multiple amino acid sequence alignment of screwworm MDH1, human MDH1, and human MDH2. Green shading represents sequence similarity, while dashes represent gaps in the alignment](images/alignment.png)

3. image(s) different sites
Structural alignments were performed using TM-align in Mol* to compare screwworm MDH1 with human MDH1 (PDB ID: 7RM9) and human MDH2 (PDB ID: 4WLU). 
The alignment with human MDH1 produced an RMSD of 0.98 Å and TM-scores of 0.9772 and 0.9715. The alignment with human MDH2 produced an RMSD 2.37 Å and TM-scores of 0.8323 and 0.8791. These results indicate that screwworm MDH1 is more structurally similar to human MDH1. 
![Structural alignment of screwworm MDH1 and human MDH1 showing similarities in the overall protein structures](images/screwworm_human_MDH1_alignment.png)
![Structural alignment of screwworm MDH1 and human MDH2 showing differences in their protein structures.](images/Screwworm_Human_MDH1_Alignment.png)
## Predicted druggable site
4. Annotated image(s) of druggable site comparison
Potential ligand-binding sites were identified using Pocketeer, which ranks pockets 3,6, and 8 as the most promising candidates (Le Guilloux et al., 2009).
![Three highest ranked predicted binding pockets of screwworm MDH1. Pocket 3 is shown in red, pocket 6 in green, and pocket 8 in blue. ](images/Screwworm_MDH1_Dimer_Top_3_Pockets.png)

The final modified nicotinamide molecule was located within a binding pocket on chain A along the outer surface of the dimer rather than at the interface between the two subunits. Nearby amino acids include Asp194, Ala195, Ser196, Lys220, and Asp305. The combination of charged, polar, and nonpolar residues may influence ligand orientation and binding affinity. 
![Close up of the predicted binding pocket showing modified nicotinamide and surrounding amino acid residues.](images/Screwworm_MDH1_Fragment2_Binding_Pocket_Labeled.png)

Structural superimposition of screwworm MDH1, human MDH1, and human MDH2 revealed different predicted ligand binding positions. Differences in amino acid composition and the pocket geometry may influence ligand binding and provide opportunities for selective inhibitor development. 
![Comparison of predicted modified nicotinamide binding positions among screwworm MDH1 and the human MDH isoforms.](images/GNINA_Fragment2_Binding_Location_Comparison.png)

The binding pocket is located within a region including alpha helices, beta strands and connecting loops. These secondary structures contribute to the three dimensional shape of the pocket 
![Secondary structure of screwworm mDH1 surrounding the predicted binding pocket.](images/Screwworm_MDH1_Fragment2_Overall_Binding_Location.png)

## GNINA data

5. Table of relevant interaction data

An initial library of 19 fragments was screened against screwworm MDH1 using GNINA (McNutt et al., 2021). Phenylurea and nicotinamide were selected for further modification based on their combination of predicted binding affinity and CNN pose scores. 


**Table 1. GNINA docking results for the seven highest ranked fragments against screwworm MDH1.**

| Compound | Binding affinity (kcal/mol) | CNN pose score | CNN affinity (pK) | 
|---|---:|---:|---:|
| Quinoline | -5.27 | 0.7501 | 3.38 |
| Phenylurea | -5.19 | 0.8665 | 3.90 | 
| Trifluoromethylbenzene | -5.15 | 0.7464 | 3.21 |
| Benzoic acid | -5.07 | 0.5784 | 3.08 |
| Benzofuran | -5.03 | 0.6974 | 3.17 | 
| Picolinate | -5.01 | 0.7054 | 3.31 |
| Nicotinamide | -4.97 | 0.9405 | 3.85 |

Although nicotinamide ranked seventh based on predicted binding affinity, it had a high CNN pose score of 0.9405. Phenylurea also demonstrated favorable predicted binding affinity and a CNN pose score of 0.8665. Both molecules were selected for further modification using DeepFrag. 

6. Image of initial molecule bound to non-human protein

The predicted binding interactions of unmodified phenyl urea and nicotinamide with screwworm MDH1 were visualized using Mol*. Both molecules were located near Asp194, Ala195, and Lys220. Phenylurea was also located near Asp305, while nicotinamide was located near Ser196. Both molecules contain aromatic rings and functional groups capable of participating in hydrogen bonding.
![Predicted binding interactions between unmodified phenylurea and screwworm MDH1. Phenylurea is shown in orange, surround amino acids n green and the blue dashed lines represent predicted non-covalent interactions.](images/phenylurea_binding.png)
![Predicted binding interactions between unmodified nicotinamide and screwworm MDH1. Nicotinamide is shown in orange, surround amino acids n green and the blue dashed lines represent predicted non-covalent interaction](images/nicotinamide_binding.png)

7. Images showing the new molecules from DeepFrag and GNINA workflow

Phenylurea was modified using DeepFrag and Fuser by attaching additional fragments to its aromatic ring. This modification introduced additional ring structures, nitrogen atoms, and a hydroxyl group. 
![Chemical structure of modified phenyl urea generated using DeepFrag and Fuser, showing additional fragments attached to the original aromatic ring. ](images/Phenylurea_Fragment1.png)

**Table 2. Comparison of original and modified phenyl urea docking results.**

| Docking measurement | Original phenylurea | Modified phenylurea |
|---|---:|---:|
| Best affinity (kcal/mol) | -5.19 | -6.72 |
| CNN pose score | 0.8665 | 0.5217 |
| CNN affinity (pK) | 3.90 | 5.24 |

Although the modification improved predicted binding affinity, the CNN pose score decreased, suggesting lower confidence in the predicted binding orientation.

Nicotinamide underwent two rounds of modification using DeepFrag. During the first round, an amino group (-NH2) was added to the aromatic ring, creating Fragment 1. During the second round, a fluorine atom was added, creating Fragment 2.

![Chemical structures of modified nicotinamide showing fragment 1 with an additional amino group and fragment 2 with an additional fluorine atom.](images/nicotinamide_fragments1_and_2.png)

**Table 3. Comparison of original nicotinamide and modified fragments.**

| Docking measurement | Original | Fragment 1 | Fragment 2 |
|---|---:|---:|---:|
| Best affinity (kcal/mol) | -4.971 | -5.347 | -5.724 |
| CNN pose score | 0.940 | 0.931 | 0.891 |
| CNN affinity (pK) | 3.846 | 4.069 | 4.062 |

Both rounds of modification improved the predicted binding affinity of nicotinamide. Fragment 2 was selected for further analysis because it had the strongest predicted binding affinity among the nicotinamide compounds while maintaining a high CNN pose score.

8. Images showing human and non-human protein bound to ultimate molecule
Nicotinamide Fragment 2 was docked against screwworm MDH1, human MDH1, and human MDH2 using GNINA to investigate potential selectivity (McNutt et al., 2021). The predicted binding locations were visualized using Mol*

![Predicted binding interactions between nicotinamide fragment 2 and screwworm MDH1. The ligand is shown in orange, surrounding amino acid residues are shown in green, and the blue dotted lines represent predicted molecular interactions.](images/screwworm_MDH1_Fragment2_Binding_Pocket_Labeled.png)

![Predicted binding interactions between nicotinamide fragment 2 and human MDH1. The ligand is shown in orange and the protein in green.](images/human_MDH1_fragment2.png)

![Predicted binding interactions between nicotinamide fragment 2 and human MDH2. The ligand is shown in orange and the protein in green.](images/human_MDH2_fragment2.png)

Differences in the predicted binding locations and local binding environments may influence how Fragment 2 interacts with each protein. Although the docking results suggest a potential binding preference for screwworm MDH1, equivalent binding pockets were not confirmed across all three proteins

9. Table of final affinities
**Table 4. Comparison of GNINA docking results for nicotinamide Fragment 2 across screwworm MDH1 and human MDH isoforms.**

| Docking measurement | Screwworm MDH1 | Human MDH1 | Human MDH2 |
|---|---:|---:|---:|
| Best affinity (kcal/mol) | -5.72 | -3.98 | -5.08 |
| CNN pose score | 0.8906 | 0.7288 | 0.8637 |
| CNN affinity (pK) | 4.06 | 3.24 | 4.06 |

Nicotinamide Fragment 2 demonstrated the strongest predicted binding affinity and highest CNN pose score for screwworm MDH1. The similar CNN affinity scores between screwworm MDH1 and human MDH2 suggest that the molecule may still interact with human MDH2. These results suggest a potential binding preference for screwworm MDH1.

## Conclusions and key takeaways

Nicotinamide fragment 2 was identified as a strong candidate for targeting screwworm MDH1. The addition of an amino acid and a fluorine atom improved its predicted binding affinity from -4.97 kcal/mol to -5.72 kcal/mol while maintaining a high CNN pose score of 0.8906.

The final molecule demonstrated stronger predicted binding affinity for screwworm MDH1 (-5.72 kcal/mol) than human MDH1 (-3.98 kcal/mol) and human MDH2 (-5.08 kcal/mol). Differences in amino acid composition and binding pocket geometry may contribute to this potential binding preference.

The molecule cannot be considered specific to screwworm MDH1 because it also demonstrated favorable predicted binding to human MDH2. If fragment 2 successfully inhibits screwworm MDH1. It could disrupt the NAD+/NADH balance and cellular energy production, affecting larval growth and survival. 

## Author

Kylie Jenkins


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

* Centers for Disease Control and Prevention (CDC). (2025). *New World screwworm myiasis.* [Website](https://www.cdc.gov/dpdx/newworldscrewwormmyiasis/index.html)

* DeepFrag. (n.d.). *DeepFrag web application.* [Website](https://durrantlab.pitt.edu/deepfrag/)

* Eo, Y. M., Han, B. G., & Ahn, H. C. (2015). *Crystal structure of L-malate and NAD bound MDH2* (PDB ID: 4WLU). Protein Data Bank. [DOI](https://doi.org/10.2210/pdb4WLU/pdb)

* Kunzmann, P., Müller, T. D., Greil, M., Krumbach, J. H., Anter, J. M., Bauer, D., Islam, F., & Hamacher, K. (2023). Biotite: New tools for a versatile Python bioinformatics library. *BMC Bioinformatics, 24*, 1–19. [DOI](https://doi.org/10.1186/s12859-023-05345-6)

* Le Guilloux, V., Schmidtke, P., & Tufféry, P. (2009). Fpocket: An open source platform for ligand pocket detection. *BMC Bioinformatics, 10*, 168. [DOI](https://doi.org/10.1186/1471-2105-10-168)

* McCue, W., & Finzel, B. C. (2022). *Human malate dehydrogenase I (MDHI)* (PDB ID: 7RM9). Protein Data Bank. [DOI](https://doi.org/10.2210/pdb7RM9/pdb)

* McNutt, A. T., Francoeur, P., Aggarwal, R., Masuda, T., Meli, R., Ragoza, M., Sunseri, J., & Koes, D. R. (2021). GNINA 1.0: Molecular docking with deep learning. *Journal of Cheminformatics, 13*, 43. [DOI](https://doi.org/10.1186/s13321-021-00522-2)

* Minárik, P., Tomásková, N., Kollárová, M., & Antalík, M. (2002). Malate dehydrogenases—Structure and function. *General Physiology and Biophysics, 21*(3), 257–265. [PubMed](https://pubmed.ncbi.nlm.nih.gov/12537350/)

* Mol\*. (n.d.). *Mol\* Viewer.* [Website](https://molstar.org/viewer/)

* National Center for Biotechnology Information (NCBI). (n.d.). *Protein sequence record KAM7350979.1.* GenBank. [Database entry](https://www.ncbi.nlm.nih.gov/protein/KAM7350979.1)

* Passaro, S., Corso, G., Wohlwend, J., Reveiz, M., Thaler, S., Somnath, V. R., Getz, N., Portnoi, T., Roy, J., Stark, H., Kwabi-Addo, D., Beaini, D., Jaakkola, T., & Barzilay, R. (2025). Boltz-2: Towards accurate and efficient binding affinity prediction. *bioRxiv*. [DOI](https://doi.org/10.1101/2025.06.14.659707)

* Takahashi-Íñiguez, T., Aburto-Rodríguez, N., Vilchis-González, A. L., & Flores, M. E. (2016). Function, kinetic properties, crystallization, and regulation of microbial malate dehydrogenase. *Journal of Zhejiang University-SCIENCE B, 17*(4), 247–261. [DOI](https://doi.org/10.1631/jzus.B1500219)

* The UniProt Consortium. (2025). UniProt: The Universal Protein Knowledgebase in 2025. *Nucleic Acids Research, 53*, D609–D617. [Website](https://www.uniprot.org/)
  * [Human MDH1 — P40925](https://www.uniprot.org/uniprotkb/P40925/entry)
  * [Human MDH2 — P40926](https://www.uniprot.org/uniprotkb/P40926/entry)

# Cochliomyia hominivorax MDH2

# GenBank: KAM7360529.1



## Description of the protein

Cochliomyia hominivorax Malate dehydrogenase 2 (MDH2) is a mitochondrial enzyme that catalyzes the reversible oxidation of L-malate to oxaloacetate through the reduction of NAD+ to NADH. MDH2 plays an important role in cellular energy metabolism through its involvement in the citric acid cycle and the malate-aspartate shuttle, contributing to ATP production through oxidative phosphorylation (de Lorenzo et al., 2024). Cochliomyia hominivorax, commonly known as the primary screw-worm or new world screwworm (NIH, 2026), is a parasitic fly whose larvae feed on the living tissue of warm-blooded animals, including humans, which can cause myiasis (CDC, 2026).



1. Cochliomyia hominivorax MDH2 shown in Molstar.
![alt text](images/parasitic_MDH2.png)


## Comparison of the protein with the human isoforms

2. Superimposed Molstar image of AlphaFold3 folds of Human MDH2 and our MDH2 dimers. Orange is chain B of our MDH2, and teal is chain A of our MDH2. Yellow is chain B of human MDH2, and light green is chain A of human MDH2. 
![alt text](images/AF3_ourMDH_MDH2_superpose_annotated.png)
3. Superimposed Molstar image of AlphaFold3 folds of Human MDH2 and our MDH2 monomers. Orange is our MDH2 and teal is human MDH2. 
![alt text](images/AF3_superpose.png)

## Predicted druggable site

4. Pockets in our MDH2. Pocket 1 is visualized in red, Pocket 4 in orange, and Pocket 8 in blue. Pocket 1 was chosen as the final druggable site. 
![alt text](images/pocketeer_ourMDH.png)



## GNINA data

5\. Table of relevant interaction data. GNINA scores for parasitic MDH2’s pocket 1. Phenylurea’s scores are highlighted in yellow, as they led to Phenylurea being chosen as the initial molecule for derivatizing.
![alt text](images/relevant_interaction_data.png)

6\. Image of initial molecule bound to non-human protein. (Phenylurea bound to parasitic MDH2).
![alt text](images/phenylurea_parasitic_MDH2.png)

7\. Images showing the new molecules from DeepFrag and GNINA workflow. (2bab bound to parasitic MDH2).
![alt text](images/2bab_parasitic_MDH2.png)



8\. Images showing human and non-human protein bound to ultimate molecule.
Boltz outputs for human and parasitic MDH2 in Molstar. The orange ligand (2bab) is from human MDH2, and the yellow ligand (2bab) is from parasitic MDH2. Blue indicates very high confidence, light blue indicates high confidence, yellow indicates low confidence, and orange indicates very low confidence. 
![alt text](images/Boltz_superpose.png)
9\. Table of final affinities

Affinities for parasitic MDH2![alt text](images/final_affinities_parasitic.png)
Affinities for human MDH2![alt text](images/final_affinities_human.png)



## Conclusions and key takeaways

To evaluate the selectivity of Compound 2bab, the ligand was also docked into Pocket 4 of human MDH2 using GNINA. As previously discussed, Pocket 4 was selected because it is spatially similar to Pocket 1 of our MDH2, despite differences in the amino acids lining the two pockets. Docking Compound 2bab into both pockets allowed for an assessment of whether these differences could contribute to preferential binding to our MDH2. Compound 2bab had a predicted binding affinity of -4.45 kcal/mol for human MDH2, compared to -6.69 kcal/mol for our MDH2 (Figure 11). This 2.24 kcal/mol difference suggests that Compound 2bab preferentially binds to parasitic MDH2. The original phenylurea also showed a stronger predicted affinity for our MDH2 (-5.72 kcal/mol) than human MDH2 (-3.88 kcal/mol). However, the difference in predicted binding affinity increased from 1.84 kcal/mol to 2.24 kcal/mol following derivatization, suggesting that derivatization improved both binding affinity and selectivity.




## Author

Natalie Cook


## License

Shield: [!\[CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License](https://creativecommons.org/licenses/by-nc/4.0/).

[!\[CC BY-NC 4.0](https://licensebuttons.net/l/by-nc/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc/4.0/)



## References
* Centers for Disease Control and Prevention. (2026, February 24). Clinical overview of New World screwworm. https://www.cdc.gov/new-world-screwworm/hcp/clinical-overview/ 
* de Lorenzo, L., Stack, T. M. M., Fox, K. M., & Walstrom, K. M. (2024). Catalytic mechanism and kinetics of malate dehydrogenase. Essays in biochemistry, 68(2), 73–82. https://doi.org/10.1042/EBC20230086 
* Haddad, A., & Mohiuddin, S. S. (2023). Biochemistry, citric acid cycle. In StatPearls. StatPearls Publishing. https://www.ncbi.nlm.nih.gov/books/NBK541072/

# _Cochliomyia hominivorax_ MDH (New World Screwworm)
# GenBank ID: KAM7355523.1


## Description of the protein 

_Cochliomyia hominivorax_ is an obligate parasite of mammals and humans during their early larval stages. During this stage, larvae feed on skin and underlying tissues of the host, causing wounds or traumatic myiasis which can be fatal. Infestations are often acquired at areas of previous wounds. (World Organisation for Animal Health [WOAH], n.d.)

Malate dehydrogenase is important to this organism because energy metabolism is necessary for cell growth and development. My target protein from _C. hominivorax_ is similar to MDH, meaning it would likely have a role similar to the human MDH2. The citric acid cycle occurs to break down molecules containing carbon to generate energy. MDH catalyzes the final step of the cycle in which malate is converted to oxaloacetate, NADH is produced and oxaloacetate continues on to combine with acetyl-CoA to continue the cycle (de Lorenzo et al., 2024). My target protein, within _C. hominivorax_, would participate in this process in theory, but within my research has shown not to occur. Although MDH typically functions in the citric acid cycle to convert malate, this would not occur in my protein due to the absence of a histidine amino acid in the active site replaced by an asparagine (Figure 1). This substitution may disrupt its catalytic activity and potentially prevent it from performing the typical MDH reaction. However, this change in the amino acid sequence between my protein and the human MDH2 does not mean that the protein is completely nonfunctional, possibly meaning that the protein could be a pseudoenzyme. Pseudoenzymes are proteins that lack or have altered conserved amino acids and are generally considered to be catalytically inactive. These proteins can carry out other non-enzymatic functions (Goldberg & Sreelatha, 2023).

![alt text](images/CatalyticMechanism.png)
**Figure 1.** A predicted catalytic mechanism drawing of C. hominivorax MDH protein is shown above, a reaction would not occur.

## Comparison of the protein with the human isoforms


![alt text](images/AlignedMDHStructures.png)
**Figure 2.** Structural alignment of human MDH1 (red), human MDH2 (blue), and _C. hominivorax_ MDH (purple) dimers are shown. Dynamic regions are highlighted in yellow and specific mismatching residues are circled in black. (A) Residue 334 contains LYS, ALA, and VAL in the three proteins, with differences in secondary structure. (B) Residue 307 contains TYR, LYS, and ASP within the three proteins, with differences in secondary structure.

![alt text](images/Colab_1_Image1.png)
**Figure 3.** Colored comparison of _C. hominivorax_ MDH, human MDH1, and human MDH2. Darker green represents the same amino acid among three sequences, light green is the same amino acid among two sequences, and colorless represents no match.

## Predicted druggable site
The predicted binding pocket #10 in C. hominivorax MDH is formed by 18 amino acids. The pocket has a combination of beta sheets and loops with a mixture of chemical properties including charged, polar, and hydrophobic side chains. This variety could allow it to form different interactions with the potential ligand. Additionally, 15 out of 18 residues differed between the parasite MDH and human MDH2, the lack of alignment making the pocket a good candidate for a druggable site.
![alt text](images/BindingPocketComb_Figure.png)
**Figure 4.** Predicted binding pocket in _C. hominivorax_ MDH, highlighted in yellow. (A) Overall view of the MDH dimer showing the location of the predicted binding pocket. (B) Magnified view of the binding pocket, with 17 of the 18 amino acid residues labeled.

**Table 1.** Sequence-aligned corresponding residues (9/18) in Pocket 10 of C. hominivorax MDH, Human MDH1, and Human MDH2.
![alt text](images/Table1.png)


## GNINA data

**Table 2.** The top five fragments from the initial GNINA screening, ranked by CNN Affinity (pK). Purine demonstrated the highest CNN affinity to C. hominivorax MDH.
5. Table of relevant interaction data
![alt text](images/Table2.png)

![alt text](images/DeepFragLigand.png)
**Figure 5.** Purine ligand bound to parasite MDH within DeepFrag.


The measured distances between the three ligands ranged from 20.39 Å to 34.67 Å, indicating that the ligands are in different positions within each MDH structure.
![alt text](images/AlignedBoltzLigand.png)
**Figure 6.** Aligned Human MDH1 (red), Human MDH2 (blue), and C. hominivorax MDH (purple) with ligands circled in black.

![alt text](images/CombinedBoltzInt.png)
**Figure 7.** (A) Interactions shown between ligand and Human MDH1. The purine ligand forms a hydrogen bond with GLY-88 as well as Van der Waals forces. (B) Figure X. Interactions shown between Purine ligand and Human MDH2. The purine ligand is likely stabilized by Van der Waals forces with surrounding amino acids, ARG-15 and GLU-72. (C) Interactions shown between Purine ligand and C. hominivorax MDH.  The purine ligand forms a hydrogen bond with GLU-240 as well as Van der Waals forces.


Final Affinities:

**Table 3.** Predicted binding affinities of TestMolecule-2-PurineC with C. hominivorax MDH and Human MDH2 from GNINA screening. Parasite MDH is shown to have a higher binding affinity and CNN pose score with the derivative.
![alt text](images/Table4.png)

## Conclusions and key takeaways
This inhibitor could serve as a good therapeutic because it was designed and researched to target a binding pocket specifically within _C. hominivorax_ MDH. First, the pocket in the parasite protein contains differences in amino acid residues compared to the two human MDH proteins. These differences may allow the inhibitor to bind more selectively to the parasite protein, minimizing strong interactions and binding affinities with the human proteins. Additionally, if the _C. hominivorax_ MDH participates in important non-catalytic functions, inhibiting its activity could potentially interfere with the growth, development, and overall survival of the parasite. However, additional research would be necessary to determine the actual function of this protein to further understand the effect of inhibiting it. 


## Author

Emily Pereira


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* de Lorenzo, L., Stack, T. M. M., Fox, K. M., & Walstrom, K. M. (2024). Catalytic mechanism and kinetics of malate dehydrogenase. Essays in Biochemistry, 68(2), 73–82. https://doi.org/10.1042/EBC20230086

* Goldberg, T., & Sreelatha, A. (2023-5-19). Emerging functions of pseudoenzymes. Biochemical Journal, 480(10), 715–728. https://doi.org/10.1042/BCJ20220373

* Mace, P. D., & Murphy, J. M. (2021-4-22). There’s more to death than life: Noncatalytic functions in kinase and pseudokinase signaling. The Journal of Biological Chemistry, 296, 100705. https://doi.org/10.1016/j.jbc.2021.100705

* New world screwworm (Cochliomyia hominivorax). (n.d.). WOAH - World Organisation for Animal Health. Retrieved December 10, 2026, from https://www.woah.org/en/disease/new-world-screwworm-cochliomyia-hominivorax/

* OpenAI. (2026, December 10). ChatGPT conversation about malate dehydrogenase (MDH2) project feedback [Large language model conversation]. https://chatgpt.com/

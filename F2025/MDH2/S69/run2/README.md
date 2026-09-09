# Homo Sapiens MDH2
# Uniprot ID: P40926
# Variation: Phosphorylation of S69 (SEP69 in structure)


## Description

Malate dehydrogenase 2 is the mitochondrial variant of malate dehydrogenase. It catalyzes the oxidation reaction that completes the tricarboxylic acid cycle, also known as the Krebs cycle. This reaction is used to regenerate NADH from NAD+ as well as convert malate to oxaloacetate in order to continue the Krebs cycle. This is a vital step in aerobic energy production. MDH2 is also a homodimer, and each subunit binds NAD+ for the reaction. MDH2 also plays a key role in redox shuttling between the cytosol and mitochondria. MDH2 operates within the malate-aspartate shuttle in order to balance NADH levels and maintain glycolytic flux. For all of these reasons, MDH2 is a crucial enzyme in tissues with a high oxygen demand, such as the heart, skeletal muscle, and the brain (Diamant et al., 2024). The regeneration of NADH supports continuous ATP production and maintains mitochondrial activity as well as overall homeostasis, which makes MDH2 vital for human biochemistry. The position being modified in both the mimic and phosphorylated variants is position 69. This position is located on an alpha helix that is very close to the center of the protein where the dimer interface is located.

1. Image of the unmodified site (Figure 2)
![unmodified MDH2 S69](images/Figure2.png)

3. Image of mimic site (Figure 3)
![Mimic MDH2 ASP69](images/Figure3.png)

3. Image of modification site (Figure 4)
![Modified MDH2 SEP69](images/Figure4.png)


## Effect of the sequence variant and PTM on MDH dynamics

The effect both changes would have on the structure and function of MDH2 are largely dependent on the properties of serine, aspartate, and phosphorylated serine. Serine, which is the normal amino acid in position 69 of the unmodified MDH2, is small, neutral, and polar. This is very different from aspartate, the amino acid in position 69 of the mimic variant, which is larger in size and negatively charged. This change in charge would most likely repel nearby negatively charged amino acids and attract positive amino acids. Also, switching serine's -OH group for the COO- group that aspartate has could affect which amino acids have weak interactions with position 69. Even with all these changes, I predict that this substitution will not cause large-scale structure changes across the whole protein or misfolding. Furthermore, position 69 is far enough away from the active site that I also predict that this change is unlikely to have a strong effect on ligand binding or active site structure. If this change did negatively affect ligand binding, however, this would impact the metabolic pathway MDH2 is involved in. Specifically, MDH2 would become less effective at regenerating NADH and converting malate to oxoacetate. This could even affect ATP generation as a whole through downstream effects. As for the modified variant, phosphorylating Serine-69 would likely have a similar effect to substituting with aspartate, but with a stronger effect. This is because the phosphate group is much larger than either serine or aspartate, and also carries two negative charges unlike aspartate's one. 

1. Image of aligned PDB files (no solvent)
![Unmodified, Modified, and Mimic Aligned Models](images/AlignedModel.png)

2. Image of the site with the aligned PDB files (no solvent)
![Unmodified, Modified, and Mimic Aligned Models with Focus on Modification Site](images/AlignedSite.png)

3. Annotated RMSF plot showing differences between the simulations (Figure 6)
![Scatterplot comparing RMSF values of mimic and unmodified](images/Figure6.png)

4. Annotated plots of RMSF for the key amino acids (Table 1)
![Table showing RMSF values of unmodified and mimic at key sites](images/Table1.png)

5. Annotated plots of pKa for the key amino acids (Table 2)
![Table showing pKa values of unmodified and mimic at key sites](images/Table2.png)

As can be seen in figures 2, 3, and 4, both the mimic and the PTM variant have clear differences in weak interactions when compared to the unmodified MDH2. For reference, in the unmodified MDH2, serine-69 has weak interactions with the neutrally charged alanine-65 and alanine-66. However, when serine-69 is substituted with aspartate-69 in the mimic variant, the only weak interaction is between aspartate-69 and alanine-65. This change is likely caused by the loss of the alcohol group normally present in serine, which binds with alanine-66 in the unmodified MDH2. The modified variant's SEP-69 has weak interactions with both alanine-65 and alanine-66, like the unmodified, but also with histidine-70. This makes sense as histidine has a slight positive charge at physiological pH, which would attract it to the negatively charged SEP-69. This new weak interaction actually has a much larger effect which will be explained more in figures 7 and 8.

The Colab was able to identify key pKa values of the enzyme, specifically of the substituted amino acid, ASP 69.The natural pH of MDH2 is 7.4. Since ASP 69's pKa is around 4.9, it will be deprotonated. This will cause it to interact with and pull positively charged amino acid side chains and positively charged ligands. This is reflected in the RMSF values as the higher values seen in the mimic indicate higher flexibility than the original. The higher flexibility would mean the protein has a looser active site and weaker binding affinity, as predicted earlier in the paper. While the difference in pKa at the active site appears minimal, the difference in RMSF is fairly large and could affect ligand binding, which differs from the earlier prediction.


## Comparison of the mimic and the authentic PTM

Overall, the mimic and modified variants appear to be fairly similar. However, SEP-69's weak interactions with HIS-70 appear to cause many weak interaction differences between the modified and the mimic. This chain reaction that pulls PHE-180 and other nearby amino acids towards HIS-70 could cause major differences in function that the mimic would not experience. However, literature shows that substituting an aspartate for a serine is a common example of phosphomimetics, which is a technique where substituting an amino acid is done to simulate phosphorylation. Since phosphorylation is a common way of regulating if a protein is active or inactive, phosphomimetics can be used to maintain a higher activity (He et al., 2016). Due to the differences seen in the models though, Position 69 of MDH2 may be a case where phosphomimetics is insufficient in accurately simulating how phosphorylation affects protein structure and function.


### Colab notebook links

Data obtained from the completed colabs is visible in the folder Mucarella_F/data/Colab 



## Authors

Frank Muscarella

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

* Diamant, I.; Clarke, D. B.; Evangelista, J.; Lingam, N.; Ma'ayan, A. Harmonizome 3.0: Integrated Knowledge about Genes and Proteins from Diverse Multi-Omics Resources. Nucleic Acids Research 2024 ![10.1093/nar/gkae1080](https://doi.org/10.1093/nar/gkae1080)

* Ochoa, D.; Jarnuczak, A. F.; Vieitez, C.; Gehre, M.; Soucheray, M.; Mateus, A.; Kleefeldt, A. A.; Hill, A.; Garcia-Alonso, L.; Stein, F.; Krogan, N. J.; Savitski, M. M.; Swaney, D. L.; Vizcaino, J. A.; Noh, K.-M.; Beltrao, P. The Functional Landscape of the Human Phosphoproteome. Nature Biotechnology 2019, 38 (3), 365-373. ![10.1038/s41587-019-0344-3](https://doi.org/10.1038/s41587-019-0344-3)

* He, E.; Yan, G.; Zhang, J.; Wang, J.; Li, W. Effects of Phosphorylation on the Intrinsic Propensity of Backbone Conformations of Serine/Threonine. Journal of Biological Physics 2016, 42 (2), 247–258 ![10.1007/s10867-015-9405-0](https://doi.org/10.1007/s10867-015-9405-0)

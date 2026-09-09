# Homo sapiens MDH2
# Uniprot ID: P40926
# Variation: Phosphorylation of T224 (pT248 in structure)


## Description

# In human cells, MDH2 is located inside the mitochondria of cells. Its primary function is to convert malate into oxaloacetate, using the co-factor NAD⁺, which becomes NADH in the process.[^1] [^2] This reaction is part of the Citric Acid Cycle, otherwise known as the Krebs Cycle. Through the production of oxaloacetate and NADH, MDH2 helps the cell generate energy. The cell uses oxaloacetate in the next step of the cycle, while NADH feeds into the mitochondrial electron transport chain to make ATP.[^3] [^4] MDH2 also plays a role in the malate–aspartate shuttle, a system that moves NADH electrons, as energy, from the cell’s cytosol to the mitochondria. NADH can’t cross the mitochondrial inner membrane itself, the cell converts oxaloacetate to malate in the cytosol, transports malate into mitochondria, then MDH2 converts it back to oxaloacetate, allowing NADH inside the mitochondria.[^1] [^3] [^5] Structurally, MDH2 works as a dimer, which is a structure with two identical subunits. Each subunit has a domain for binding NAD⁺/NADH and another for binding malate/oxaloacetate.[^1] [^3] Because MDH2 influences how cells generate energy, how they balance oxidized/reduced forms of NAD, and how cytosolic energy is linked to mitochondrial energy, it is a crucial element in cellular metabolism.[^1] [^3]

1. Unmodified T248 in MDH2
![Unmodified site at T248 in MDH2](images/original_molstar.png)

2. Modification site at position 248 in MDH2
![Modification site at position 248 in MDH2](images/modification_molstar.png)

3. Mimic D248 in MDH2
![Mimic site at D248 in MDH2](images/mimic_molstar.png)



## Effect of the sequence variant and PTM on MDH dynamics

The specific modification of that occurs at position 248 is the phosphorylation of threonine to aspartic acid. Phosphorylation is a biochemical modification in which a phosphate group is chemically attached to a molecule, a protein. This addition is catalyzed by enzymes called protein kinases, using a phosphate donor such as ATP.[^6] In proteins, the phosphate is usually added to specific amino acids that carry a hydroxyl group, like the target threonine residue.[^6] [^7] Phosphorylation can do a variety of things to the target protein such as change the protein’s shape or charge, create new “docking sites”, and regulate protein function.[^6] [^7] Phosphorylation allows cells to quickly respond to signals, adjust metabolic pathways, control cell division, and regulate many vital processes such as growth, stress responses, and communication.[^8] This specific instance of phosphorylation has not been studied to an extent in which there is available literature or data on its effects. Some research suggests phosphorylation of MDH2 may potentially regulate its activity or interaction with other molecules due to its key role in certain metabolic pathways.[^9] [10] The data on the phosphorylation of threonine 248 to aspartic acid suggests that the modification could both change the function of MDH2 or leave the molecule’s function unchanged. There is more data to support that this variant would lead to a change in function of MDH2. However, even though the details of the variant suggest a change in function, there is no research or literature to suggest exactly what that change would entail in terms of impacting cell function. Therefore, this change could either inhibit or promote cellular function.

1. Image of aligned PDB files (no solvent)
![alt text](images/pdb_alignment.png)

2. Image of the site with the aligned PDB files (no solvent)
![alt text](images/pdb_site_alignment.png)

3. Annotated RMSF plot showing differences between the simulations
![alt text](images/figure_three.png)

The RMSF plots indicate the flexibility of the molecule's residues over time. The peaks indicate regions of high flexibility and valleys show more rigid areas. On the mimic, there is a smaller peak around the 400 mark compared to the original. When 330 (around the total number of base pairs in the original) is subtracted from 400, a difference in binding is indicated to occur around position 70 in the mimic. There is a weak interaction with the target site, position 248, and position 67 which is probably why there is a reduced RMSF value. This suggests a potential change in function in the protein because of the missing active site due to the other weak interactions occurring. While the threonine at position 248 in the original structure also interacts with the amino acid at position 67, there are differences in structure that may indicate the aspartic acid interacts differently with the position 67 than threonine. This then supports the idea that the smaller RMSF value is due to position 248 interacting with position 67, but the difference in RMSF value being due to a difference in the type of interaction and where it occurs on the molecules.

4. Weak interaction at the active site in the original and variants of MDH2
![Weak interaction at the active site in the original and variants of MDH2](images/table_three.png)

5. Annotated plots of pKa for the Active Site
![pKa vs time graphs for the active site in MDH2](images/figure_two.png)

On the active site, the mimic contains an extra weak interaction that may alter the function of the active site compared to the modification. The difference in weak interactions implies that this mimic may not be a good alternative to simulating the effects of the modification. However, the active site on the modified structure forms weak interactions with the same sites as the original. This would suggest that the function of MDH2 would remain unchanged. When comparing the pKa values of the active site in the mimic and modification, a large difference can be observed. The original active site is slightly acidic while the mimic’s active site is basic. This would also imply that there is a change in function in the mimic due to the different properties of the active site despite interacting with the same sites as the original.

6. Image of ligand binding in the original and mimic MDH2
![alt text](images/figure_four.png)

The ligand does not interact with position 248 in both the original MDH2 structure and the mimic structure. This suggests that there would be no change in function when comparing the original and mimic because of the lack of involvement the ligand has at this site. The ligand does seem to interact with amino acids around position 248. This could be part of the reason why the original and mimic form weak interactions with one varied amino acid between the two of them. The original interacts with LEU249 while the mimic interacts with SER246. These two amino acids are close in position and due to the structural change of position 248 likely interact in areas of position 248 that change in favor of the ligand. This would suggest a change in function of MDH2, just not specific at the target position but influenced by the target position.


## Comparison of the mimic and the authentic PTM

When comparing the mimic to the modification, the target site laid directly in the same position when the structure was aligned. This suggests that the function of MDH2 would remain unchanged in the variant structures because the structure of the molecule as a whole remained the same. While the structure of the amino acid at position 248 changed with phosphorylation, it allowed the integrity and overall structure of the molecule to remain unchanged. The main difference occurs in the modification due to the phosphate group that is attached. While the mimic and original align almost perfectly, the comparisons to the modification align but contain the phosphate group that sticks out. This could cause the function to remain unchanged if it doesn’t interact with other sites nearby, but could also affect function.

1. Comparison of position 248 superposed in Mol* modeled variant structures of MDH2
![Comparison of position 248 superposed in Mol* modeled variant structures of MDH2](images/figure_five.png)

2. Image comparison of weak interaction sites with position 248
![Visualized position 248 on MDH2 and its weak interactions](images/figure_one.png)

3. Comparison of weak interaction sites with position 248
![Amino acid interactions at position 248 in the original and variants of MDH2](images/table_one.png)

In the original structure, THR248 has weak interactions with ASP67, LEU249, and ALA252. In the modification, position 248 has weak interactions with ASP67, LYS241, SER246, and ALA 252. In the mimic, ASP248 has weak interactions with ASP 67, SER246, and ALA252. The modification indicates a change in structure and weak interactions when compared to the original which suggests a change in function as well. The mimic may show different effects than modification because it does not have the same weak interactions as the modification.





### Colab notebook links

[NMA MD Analysis](https://colab.research.google.com/drive/1Suri-HA7MCkNJzI-rIaCLGQiyHUeSUbe?usp=sharing)

[Docking Converter](https://colab.research.google.com/drive/15mfrBwDJXCY2ViBYupXdWN1v5NbhbnL9?usp=sharing)


## Authors

Emma L. Moulin

## Deposition Date

12/05/2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

[^1]: Minárik, P.; Tomásková, N.; Kollárová, M.; Antalík, M. Malate Dehydrogenases--Structure and Function. Gen Physiol Biophys 2002, 21 (3), 257–265.

[^2]: MDH2 gene information - The Human Protein Atlas. https://www.proteinatlas.org/ENSG00000146701-MDH2/summary/gene (accessed 2025-11-30).

[^3]:  Eo, Y.; Duong, M. T. H.; Ahn, H.-C. Structural Comparison of hMDH2 Complexed with Natural Substrates and Cofactors: The Importance of Phosphate Binding for Active Conformation and Catalysis. Biomolecules 2022, 12 (9), 1175. https://doi.org/10.3390/biom12091175.


[^4]: Molinié, T.; Cougouilles, E.; David, C.; Cahoreau, E.; Portais, J.-C.; Mourier, A. MDH2 Produced OAA Is a Metabolic Switch Rewiring the Fuelling of Respiratory Chain and TCA Cycle. Biochim Biophys Acta Bioenerg 2022, 1863 (3), 148532. https://doi.org/10.1016/j.bbabio.2022.148532.


[^5]: Lu, M.; Zhou, L.; Stanley, W. C.; Cabrera, M. E.; Saidel, G. M.; Yu, X. Role of the Malate-Aspartate Shuttle on the Metabolic Response to Myocardial Ischemia. J Theor Biol 2008, 254 (2), 466–475. https://doi.org/10.1016/j.jtbi.2008.05.033.


[^6]: Phosphorylation - US. https://www.thermofisher.com/us/en/home/life-science/protein-biology/protein-biology-learning-center/protein-biology-resource-library/pierce-protein-methods/phosphorylation.html (accessed 2025-12-01).

[^7]: Nestler, E. J.; Greengard, P. Protein Phosphorylation Is of Fundamental Importance in Biological Regulation. In Basic Neurochemistry: Molecular, Cellular and Medical Aspects. 6th edition; Lippincott-Raven, 1999.

[^8]: Seok, S.-H. Structural Insights into Protein Regulation by Phosphorylation and Substrate Recognition of Protein Kinases/Phosphatases. Life 2021, 11 (9), 957. https://doi.org/10.3390/life11090957.

[^9]: PTM: Phosphorylation. MCC. https://www.mdhcures.org/mdh-projects/blog-post-title-four-fyg4m (accessed 2025-12-01).

[^10]: Provost, J. J.; Cornely, K. A.; Mertz, P. S.; Peterson, C. N.; Riley, S. G.; Tarbox, H. J.; Narasimhan, S. R.; Pulido, A. J.; Springer, A. L. Phosphorylation of Mammalian Cytosolic and Mitochondrial Malate Dehydrogenase: Insights into Regulation. Essays in Biochemistry 2024, 68 (2), 183–198. https://doi.org/10.1042/EBC20230079.


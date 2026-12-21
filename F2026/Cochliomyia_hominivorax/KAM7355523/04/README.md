# New World screwworm fly MDH
# Protein ACRADG_001551
# Genbank ID: KAM7355523.1


### Description of the protein
The New World screwworm is a flying parasite and can cause the myiasis disease. Screwworms infestation can spread this disease from the larvae feeding on host’s skin and tissue, which can lead to a fatal end (WOAH, 2024). Malate dehydrogenase is a crucial part of glutamine metabolism within mammalian tissue metabolism, especially when it comes to physiology. MDH catalyzes the reversible reaction of transforming malate to oxaloacetate while reducing NAD⁺ to NADH (Parente, Bolland, et al., 2024). 

The constant consumption of oxaloacetate during citrate synthase drives the reaction forward in the citric acid cycle which then allows the continued metabolic flux and supports ATP production. When it comes to MDH in humans, there are two variants, MDH1, which can be found in the cytosol, and MDH2, which is used in the mitochondria. Modifications of the MDH refer to a post-translational modification that converts malate to oxaloacetate (UniPro, 2026). When modified, the acetylation will increase and differentiate. The metabolic pathway that MDH is found in is the citric acid cycle as mentioned before, which supports cellular energy production of ATP. It can also be useful in malate-aspartate shuttle which maintains the NAD⁺/NADH balance, glutamine metabolism in which the MDH processes the downstream metabolic intermediates, and gluconeogenesis where the MDH participates in malate and oxaloacetate interconversion to support glucose production (CN, K, et al., 2024). By understanding the processes MDH is used within the human body, modifying it to inhibit a response from the screwworm protein could mean less fatalities from the screwworm disease myiasis. 

![The labeled dimer of ACRADG protein with the conserved sites labeled at the positions found in the ACRADG protein loci and the active site present that is also conserved. There are no modifictions in this protein.](images/annotated_protein.png)

The labeled dimer of ACRADG protein with the conserved sites labeled at the positions found in the ACRADG protein loci and the active site present that is also conserved. There are no modifictions in this protein.

## Comparison of the protein with the human isoforms
![Aligned figure of ACRADG MDH1 and MDH2 with the human fold MDH](images/aligned_MDH_with_human_molstar.png)

Aligned figure of ACRADG MDH1 and MDH2 with the human fold MDH to show the mismtaches caused by different sequences.

![The color scale comparison of the screwworm protein, human MDH1, and human MDH2. Dark green represents the same amino acid in the three sequences; light green shows the same amino acid in two of the three sequences.](images/color_scale.png)

The color scale comparison of the screwworm protein, human MDH1, and human MDH2. Dark green represents the same amino acid in the three sequences; light green shows the same amino acid in two of the three sequences.

![Top 3 pocket locations mapped from the Pocketer. Pocket 10, the one studied for this project, is seen in the red bubble at its respective location.](images/parasite_pocket_locations_annotated.png)

Top 3 pocket locations mapped from the Pocketer. Pocket 10, the one studied for this project, is seen in the red bubble at its respective location.

## Predicted druggable site
![The dehydrogenase binding regions are superimposed from human MDH2 (green) at pocket location 2 and screwworm MDH (orange) at pocket 11 location. This shows a similar structure of each pocket which makes for a good selection. The highlighted regions represent the starting amino acid of each pocket at Leu-44 for the parasite and Leu-43 for human](images/druggable_site.png)

The dehydrogenase binding regions are superimposed from human MDH2 (green) at pocket location 2 and screwworm MDH (orange) at pocket 11 location. This shows a similar structure of each pocket which makes for a good selection. The highlighted regions represent the starting amino acid of each pocket at Leu-44 for the parasite and Leu-43 for human.


## GNINA data

The new scores of the fragment library with benzene sulfonamide molecule 1 and molecule 2 added. The new scores suggest a higher CNN affinity of molecule 2 than molecule 1, but both have a greater CNN affinity than any other fragment.
![The new scores of the fragment library with benzene sulfonamide molecule 1 and molecule 2 added. The new scores suggest a higher CNN affinity of molecule 2 than molecule 1, but both have a greater CNN affinity than any other fragment.](images/table_2.png)

![Aligned image of the parasite MDH dimer to illustrate the sequences recieved from AlphaFold3 and visualized in Mol*](images/ACRADG_MDH_aligned.png)

Aligned image of the parasite MDH dimer to illustrate the sequences recieved from AlphaFold3 and visualized in Mol*.

![The benzene sulfonamide ligand present in the screwworm MDH before modifications. Shows a cyclohexane ring with sulfide and two oxygen atoms at the end with a nitrogen atom hidden](images/annotated_benzenesulfonamide_pocket_deepfrag.png)

The benzene sulfonamide ligand present in the screwworm MDH before modifications. Shows a cyclohexane ring with sulfide and two oxygen atoms at the end with a nitrogen atom hidden.


![Final ligands bound to the MDH1 and MDH2 of human and the MDH of the parasite. 1 represents MDH2, 2 represents MDH1, and 3 represents parasite MDH.](images/final_ligand_interaction.png)

Final ligands bound to the MDH1 and MDH2 of human and the MDH of the parasite. 1 represents MDH2, 2 represents MDH1, and 3 represents parasite MDH.

The binding affinity for the fragments provided by GNINA. Benzene sulfonamide had the highest CNN affinity to the parasite MDH and triazole had the highest overall affinity to the parasite MDH.
![The binding affinity for the fragments provided by the project through GNINA. Benzene sulfonamide had the highest CNN affinity to the parasite MDH and triazole had the highest overall affinity to the parasite MDH](images/table_1.png)

## Conclusions and key takeaways
The inhibitor could affect the broader metabolic pathway by disrupting the citric acid cycle and reducing NADH production since it is malate dehydrogenase that would stop working. This could cause the pathways to indirectly slow down and decrease ATP production through the oxidative phosphorylation. The effects on the organism would include less ATP and energy available, an unbalanced NAD⁺ to NADH ratio, and the pausing of cycles like the citric acid cycle or processes like glutamine metabolism would all affect how well the parasite could survive and how long it would be able to withstand an environment that it can no longer make certain functional important processes work. This would be a good therapy option for myiasis disease because it targets the enzyme MDH uses to complete the metabolic cycle. This means it could disrupt the parasite’s metabolic development and inhibit a response while not interfering as much with the normal human functions. It depends on the ability to inhibit the parasite’s metabolism without disrupting human cellular functions as a means of living.  


## Author

Ava Flournoy


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Michigan State University. (2026). New World screwworm & myiasis. https://cvm.msu.edu/vdl/news/2026/new-world-screwworm-myiasis 

* Pan, Y., Zhang, K., Qi, J., Yue, J., Springer, T. A., & Chen, J. (2010). Cation-π interaction regulates ligand-binding affinity and signaling of integrin α4 β7. Proceedings of the National Academy of Sciences, 107(50), 21388–21393. https://doi.org/10.1073/pnas.1015487107 

* Parente, A. D., Bolland, D. E., Huisinga, K. L., & Provost, J. J. (2024). Physiology of malate dehydrogenase and how dysregulation leads to disease. Essays in Biochemistry, 68(2), 121–134. https://doi.org/10.1042/EBC20230085 

* Peterson, C. N., Cornely, K., Parente, A. D., Springer, A. L., & Provost, J. J. (2024). Uncovering malate dehydrogenase: Structure, function and role in disease. Essays in Biochemistry, 68(2), 53–55. https://doi.org/10.1042/EBC20240044 

* World Organisation for Animal Health. (n.d.). New World screwworm (Cochliomyia hominivorax). https://www.woah.org/en/disease/new-world-screwworm-cochliomyia-hominivorax/

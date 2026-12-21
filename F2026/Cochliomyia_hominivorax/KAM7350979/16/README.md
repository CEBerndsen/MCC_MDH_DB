# _Cochliomyia_ _hominivorax_ Malate Dehydrogenase 1 (MDH1)
# GenBank: KAM7350979.1


## Description of the protein 

Malate dehydrogenase (MDH) is an enzyme that catalyzes the reversible conversion of malate to oxaloacetate using NAD+ and NADH. Although this reaction has a standard Gibbs free energy change (ΔG°′) of approximately +30 kJ/mol the use of oxaloacetate by citrate synthase in the citric acid cycle helps drive the reaction forward under steady state conditions (Jakubowski & Flatt, 2026). MDH plays an important role in cellular metabolism and maintaining balance between NAD+ and NADH. The protein studied in this project is MDH1 from Cochliomyia hominivorax, a parasitic fly that causes myiasis in humans and animals. Cytosolic MDH1 participates in the malate aspartate shuttle and contributes to cellular energy production. Inhibiting MDH1 may disrupt the metabolic processes that support larval growth and survival. (Springer et al.,2024; CDC, 2026; Guerrero et al.,2009)


1. image of the protein with annotations
![Annotated parasite MDH1 structure](images/Parasite_MDH1_Overall_Structure.png)

## Comparison of the protein with the human isoforms
A multiple sequence alignment showed that the parasite MDH1 shared more sequence similarities with human MDH1 than human MDH2. Several amino acids were conserved across all three proteins. The structural alignment showed similarities in the overall structure of the three proteins, including overlapping alpha helices and beta sheets. However, differences were observed in the loop regions and the positioning of some secondary structures. These differences may provide opportunities for selective inhibitor binding. 

2. alignment figure
![Multiple sequence alignment](images/alignment.png)

3. image(s) different sites
![Structural alignment of MDH dimers](images/MDH_Dimer_Structural_Alignment.png)

## Predicted druggable site
Pocketeer was used to identify and compare potential binding pockets within the three proteins.The predicted binding pocket in the parasite MDH1 appears to be located near the dimer interface and is surrounded by alpha helices, beta sheets, and loop regions. Several of the same amino acids were identified in the predicted binding pockets of the parasite MDH1 and human MDH1, including Gly14, Gln15, Tyr18 and Tyr22. However, differences in the number and types of amino acids within the predicted binding pockets may influence how an inhibitor binds to each protein.
 
4. Annotated image(s) of druggable site comparison

Parasite MDH1
![Parasite MDH1 predicted binding pocket](images/Parasite_MDH1_Annotated_Structure.png)
Human MDH1
![Human MDH1 predicted binding pocket](images/human_MDH1_Annotated_Structure.png)
Human MDH2
![Human MDH2 predicted binding pocket](images/Human_MDH2_Annotated_Structure.png)



## GNINA data
An initial library of 19 fragments were screened using GNINA to identify potential inhibitors of parasite MDH1. Trifluoromethylbenzene and phenylurea were selected for further modification based on their predicted binding affinities and CNN scores. DeepFrag was used to modify both fragments to determine whether additional functional groups could improve predicted binding. Although phenylurea Rank 3 had a more favorable binding affinity its CNN pose score and CNN affinity decreased. Therefore trifluoromethylbenzene Rank 1 was selected for further modification. Hydroxyl, methoxy and ethoxy groups were added to trifluoromethylbenzene Rank 1. The ethoxy modification was selected as the final molecule because it had the highest CNN pose score,CNN affinity and CNN VS score in the second round of modification. A predicted π-π stacking interaction with Tyr18 was also observed. 
 
5. Table of relevant interaction data

| Molecule | Binding affinity (kcal/mol) | CNN pose score | CNN affinity (pK) | CNN VS score |
|---|---:|---:|---:|---:|
| Original phenylurea | -4.89 | 0.808 | 3.669 | 2.963 |
| Phenylurea Rank 3 | -7.49 | 0.482 | 3.589 | 1.729 |
| Original trifluoromethylbenzene | -5.19 | 0.835 | 3.258 | 2.719 |
| Trifluoromethylbenzene Rank 1 | -5.26 | 0.782 | 3.779 | 2.953 |
| Hydroxyl modification | -5.52 | 0.729 | 4.052 | 2.956 |
| Methoxy modification | -5.31 | 0.747 | 4.049 | 3.025 |
| Ethoxy modification | -5.49 | 0.825 | 4.344 | 3.585 |

6. Image of initial molecule bound to non-human protein

Phenylurea binding interactions
![Original phenylurea binding interactions](images/Phenylurea_Original_Binding_Interactions.png)

Trifluoromethylbenzene binding interactions
![Original trifluoromethylbenzene binding interactions](images/Trifluoromethylbenzene_Original_Binding_Interactions.png)

7. Images showing the new molecules from DeepFrag and GNINA workflow

Phenylurea Rank 3 binding interactions
![Phenylurea Rank 3 binding interactions](images/Phenylurea_Rank3_Binding_Interactions.png)
Trifluoromethylbenzene compared to Rank 1 derivative
![Original trifluoromethylbenzene compared to Rank 1 derivative](images/Trifluoromethylbenzene_Original_vs_Rank1.png)
Previous lead compared to final ethoxy molecule
![Previous lead compared to final ethoxy molecule](images/Previous_Lead_vs_Ethoxy_Closeup.png)
Ethoxy interaction with Tyr18
![Ethoxy interaction with Tyr18](images/Ethoxy_TYR18_PiStacking.png)

8. Images showing human and non-human protein bound to ultimate molecule

Human MDH1 vs. Parasite ethoxy superposition
![Human MDH1 vs parasite ethoxy superposition](images/Human_MDH1_vs_Parasite_Ethoxy_Superposition.png)
Human MDH2 vs. Parasite ethoxy superposition
![Human MDH2 vs parasite ethoxy superposition](images/Human_MDH2_vs_Parasite_Ethoxy_Superposition.png)
Parasite MDH1 Boltz2 and GNINA comparison
![Parasite MDH1 Boltz2 and GNINA comparison](images/Parasite_MDH1_Boltz2_vs_GNINA_Superposition.png)
Human MDH1 Boltz2 and GNINA comparison
![Human MDH1 Boltz2 and GNINA comparison](images/Human_MDH1_Boltz2_vs_GNINA_Superposition.png)
Human MDH2 Boltz2 and GNINA comparison
![Human MDH2 Boltz2 and GNINA comparison](images/Human_MDH2_Boltz2_vs_GNINA_Superposition.png)

9. Table of final affinities

| Binding Metric | Parasite MDH1 | Human MDH1 | Human MDH2 |
|---|---:|---:|---:|
| GNINA binding affinity (kcal/mol) | -5.49 |-5.16 | -6.06 |
| CNN pose score | 0.825 | 0.745 | 0.738 |
| CNN affinity (pK) | 4.34 | 4.32 | 4.35 |
| CNN VS score | 3.585 | 3.219 | 3.207 |
| Boltz2 predicted affinity log10(IC50 in μM) | 1.8156 | 1.8688 | 1.1948 |

## Conclusions and key takeaways
The final ethoxy molecule did not demonstrate clear selectivity for the parasite MDH1. Although the parasite MDH1, had the highest CNN pose score and CNN VS score, human MDH2 had the most favorable  predicted binding affinity and lowest predicted IC50. Differences in the predicted binding positions were also observed between GNINA and Boltz2. Further modifications and experimental testing would be needed to develop a selective inhibitor for the parasite MDH1. 

## Author

Nicole Salameh 


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* CDC. (2026). Clinical overview of New World screwworm. [Link](https://www.cdc.gov/new-world-screwworm/hcp/clinical-overview/index.html)

* Guerrero, F. D., et al. (2009). A database of expressed genes from Cochliomyia hominivorax (Diptera: Calliphoridae). Journal of Medical Entomology, 46(5), 1109–1116. [DOI](https://doi.org/10.1603/033.046.0518)

* Jakubowski, H., & Flatt, P. (2026). 16.2: Reactions of the citric acid cycle. Fundamentals of Biochemistry. Biology LibreTexts.  [Textbook link](https://bio.libretexts.org/Bookshelves/Biochemistry/Fundamentals_of_Biochemistry_(Jakubowski_and_Flatt)/02%3A_Unit_II-_Bioenergetics_and_Metabolism/16%3A_The_Citric_Acid_Cycle/16.02%3A__Reactions_of_the_Citric_Acid_Cycle)

* McCue, W. M., & Finzel, B. C. (2021). Structural characterization of the human cytosolic malate dehydrogenase I. ACS Omega, 7(1), 207–214. [DOI](https://doi.org/10.1021/acsomega.1c04385)

* Springer, A. L., Agrawal, S., & Chang, E. P. (2024). Malate dehydrogenase in parasitic protozoans: roles in metabolism and potential therapeutic applications. Essays in Biochemistry, 68(2), 235–251. [DOI](https://doi.org/10.1042/EBC20230075)

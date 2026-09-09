# Human MDH1
# P40925
# phosphorylation of S207 (pS188 in structure)


## Description



# Part 1 from Project 4 report outline (with citations as appropriate)

Malate dehydrogenase (MDH) is an enzyme that is necessary for metabolic pathways within the mitochondria and cytoplasm. There are two isoforms of MDH in humans, MDH1 and MDH2. MDH1 is found in the cytosol where it is responsible for the malate/aspartate shuttle, while MDH2 is found in the mitochondria and mainly assists in the citric acid cycle. This project will be focusing on the structure and function of MDH1. This enzyme is responsible for the reversible reduction of oxaloacetate to malate. MDH1 has also been found to be overexpressed in some cancers, which has led some to believe that a MDH1 inhibitor could lead to repressed tumor growth. Importantly, this protein is a nucleotide-binding protein, which is reflected through its role in binding NAD+, a key molecule needed in the reaction mechanism. A conserved structure in the MDH1 protein that has an important role is the Rossmann Fold. A Rossmann fold is a tertiary fold found in proteins that is known to bind and stabilize nucleotide cofactors such as NAD+, FAD, and NADP+. They are composed of alternating beta-sheets, typically six strands in total. This is an especially important part of the protein because of the activity of NAD+ binding to MDH1 (McCue & Finzel, 2022). The goal of this project is to further characterize MDH1’s structure and function by manipulating the protein sequence and analyzing the effect on the protein, or lack thereof.  
In the review article, “Phosphorylation of mammalian cytosolic and mitochondrial malate dehydrogenase: insights into regulation”, it discusses potential phosphorylation sites within the protein by drawing parallels to lactase dehydrogenase, which is a homologous enzyme to MDH1. This paper points out that the most common pathway for phosphorylation is converting hydroxyl groups from serine, threonine, or tyrosine to a negatively charged phosphodieter group. This project does just that as it will focus on the effects of a phosphorylation serine (S188). Due to this bulky negative charger getting added onto the residue, it will subsequently alter the interactions between the amino acid and its environment as well as with other amino acids. While post-translational modifications in MDH1 are still being studied, the first phosphorylated MDH1 was seen in a bovine heart. In this study, it showed that phosphorylated MDH1 was three times more active in converting oxaloacetate to malate than non-phosphorylated MDH1. Additionally, the potential phosphorylation sites in MDH1 and 2 vary significantly enough to propose that the isoforms have distinct regulation patterns due to the phosphorylation sites. Through mass spectrometry, and phosphometric substitution mutants, the S188 site was confirmed to undergo phosphorylation, but the effect of this was not studied(Provost et al., 2024). 
The serine 188 site is located on the loop of the MDH1 protein, adjacent to the catalytic histidine active site. The modification that this project will be focusing on is the phosphorylation of this site. This will be explored by making two models: a post-translational modification mimic and a modified enzyme model. After creating these models, they will be analyzed to see how this modification affects the function or structure of the protein.


1. image of the unmodified site
![The image shows the MDH1 protein unmodified. All of the weak interactions of serine 188 are labeled.](images/images_in_paper/unmodified_weak_interactions.png)

2. image of modification site
![The image shows the MDH1 protein with the PTM Mimic (S188D).All of the weak interactions of serine 188 are labeled.](images/images_in_paper/mimic_weak_interactions.png)

![The image shows the MDH1 protein modified enzyme (SEP).All of the weak interactions of serine 188 are labeled.](images/images_in_paper/modified_weak_interactions.png)

## Effect of the sequence variant and PTM on MDH dynamics

Part 3 from the Project 4 report

1. Image of aligned PDB files (no solvent)
![Alignment of Unmodified, S188D, and phosphoS 188 Models. The yellow is the unmodified model, the green is S188D and the blue is the phosphoS 188.](images/molstar_images/allmodels.png)

2. Image of the site with the aligned PDB files (no solvent)
![Unmodified model showing showing the weak interactions of serine 188](images/images_in_paper/unmodified_weak_interactions.png)

![Modified model showing showing the weak interactions of serine 188](images/images_in_paper/mimic_weak_interactions.png)

![Unmodified model showing showing the weak interactions of serine 188](images/images_in_paper/unmodified_weak_interactions.png)


3. Annotated RMSF plot showing differences between the simulations
![The graph shows the MDH1PTM mimic in purple and the unmodified protein in red. The peaks in the graph typically correspond to flexible loops while the valleys correspond to rigid alpha helices and beta-sheets. Between the two subunits they share the same flexibility patterns. Between the two models most of the peaks and valleys are shared, but there are some areas that do not.](images/images_in_paper/rmsf_S188D.png)

4. Annotated plots of pKa for the key amino acids

(images/images_in_paper_pka_over_traj_modified.png)
![ The pKA values over time (nanoseconds) were analyzed from the Collab. The red is the unmodified model and the purple is the S180D mimic model. This graph shows the pKA values of the active site, histidine 187. There is a clear change in the active site pKA in the mimic compared to the unmodified model through the entire simulation. In the unmodified, the pKA stays in a neutral range, while in the mimic model, the pKA ranges from 2-4.](images/images_in_paper/pkas_over_traj_S188D.png)

5. If needed, show ligand bound images and how modification affects substrate binding
![Below is malate bound to the MDH1 protein from PrankWeb. The green arrow points to the predicted binding for malate in the WT protein and the pink arrow points to the predicted binding site for malate in the protein with the S188D change.](images/images_in_paper/S188D_unmodified_align_malatebinding.png)

![In the S188D model, the malate is not even localizing at the active site of the MDH1 protein, so ultimately, the product cannot be made anymore.](images/images_in_paper/malate_S188D_interactions.png)

Description of the data and changes


## Comparison of the mimic and the authentic PTM

![The graph shows the MDH1 mimic (S188D) in purple and the modified protein in blue. The graph shows an overlap of the data.](images/images_in_paper/rmsf_modified.png)
Part 4 from the Project 4 report outline
include images as needed

![The pKA values over time (nanoseconds) were analyzed from the Collab. The blue is the modified model and the purple is the S180D mimic model. This graph shows the pKA values of the active site, histidine 187. There is a clear change in the active site pKA in the mimic compared to the modified model through the entire simulation.]


### Colab notebook links

Provide file names of completed colab notebooks



## Authors

Abigail Hodges 

## 12/6/2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Broeks, M. H., van Karnebeek, C. D. M., Wanders, R. J. A., Jans, J. J. M., & Verhoeven‐Duif, N. M. (2021). Inborn disorders of the malate aspartate shuttle. Journal of Inherited Metabolic Disease, 44(4), 792–808. https://doi.org/10.1002/jimd.12402 
 ![10.1002](https://doi.org/10.1002/jimd.12402)

* McCue, W. M., & Finzel, B. C. (2022). Structural characterization of the human cytosolic malate dehydrogenase i. ACS Omega, 7(1), 207–214. https://doi.org/10.1021/acsomega.1c04385     ![10.1021](https://doi.org/10.1021/acsomega.1c04385)

* Provost, J. J., Cornely, K. A., Mertz, P. S., Peterson, C. N., Riley, S. G., Tarbox, H. J., Narasimhan, S. R., Pulido, A. J., & Springer, A. L. (2024). Phosphorylation of mammalian cytosolic and mitochondrial malate dehydrogenase: Insights into regulation. Essays in Biochemistry, 68(2), 183–198. https://doi.org/10.1042/EBC20230079 
 ![10.1042](https://doi.org/10.1042/EBC20230079)

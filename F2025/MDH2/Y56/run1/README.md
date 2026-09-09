# Human Malate Dehydrogenase 2
# Uniprot ID: P49026
# Variation: Phosphorylation of TYR56


## Description

# Human Malate Dehydrogenase 2 is an enzyme located in the mitochondrial matrix, involved in the TCA cycle and malate aspartate shuffle. It is responsible for the production of oxaloacetate from L-malate, coupled with the reduction of NAD+ to form NADH. The activity of hMDH2 en vivo is controlled by many post translational modifications (PTMs), but the effects on biological effects of many PTMs are not well known. The purpose of this project was to predict if an experimental variant of hMDH2 (Tyr56 --> Asp56) would accurately mimic the structure of the PTM modified structure, determining whether the variant is a good experimental model for elucidation of the effects of the PTM on hMDH2. Three protein models were created: An unmodified protein, a mimic variant (Try --> Asp56), and a modified protein (Tyr56 --> PTR56). All predictions of structure and function were made through comparison of structural models and molecular dynamics simulations of RMSF and pKa. 

1. image of the unmodified site
!Unmodified Site(images/superposed_models.png)

2. image of modification site
![alt text](images/Image_of_modification_site.png)


## Effect of the Asp56 variant and PTM on MDH dynamics

Dynamics simulations were completed on non-L-malate bound hMDH2 unmodified and mimic models to see how relevant active site AAs move, and fluctuations of the pKa for His176 was measured across time. AAs 80, 86, 118, 152, and 222 in the mimic model had about the same RMSF values as the unmodified model. Before simulations, structural analysis of the active site showed a very similar active site conformation between the unmodified and mimic models. Since each AA is capable of the same flexibility between models, this is further evidence the active site conformation is accurate. pKa analysis of His176 revealed the His176 in the mimic model is more acidic across all equivalent points in time than the unmodified variant. Since the first step of the hMDH2 mechanism requires His176 to act as a base, this shows mimic hMDH2 may require more energy to complete the first step of the mechanism, which could lower the turnover rate of the enzyme despite the first mechanistic step not being the rate limiting one. 

1. Image of aligned PDB files (no solvent) ![alt text](images/superposed_models.png)

2. Image of the site with the aligned PDB files (no solvent) ![alt text](images/Aligned_PDB_files.png)

3. Annotated RMSF plot showing differences between the simulations
![alt text](images/RMSF_plots.png)

4. Annotated plots of pKa for the key amino acids ![alt text](images/pKa_plots.png)

5. If needed, show ligand bound images and how modification affects substrate binding

Description of the data and changes ![alt text](images/Ligand_bound_models.png)


## Comparison of the Asp56 mimic and the authentic PTM

The mimic variant needs some improvement to fully replicate the structure of the PTM modified hMDH2. The PTM modified model had some changes to the active site relative to the control. Arg152 did not mobilize to the active site, and had increased flexibility of the active site loop holding Arg80 and Arg86. Because Arg80 and Arg86 contributed more significantly to the predicted active site of the PTM model, it's plausible the active site conformation is more variable across time, leading to a reduced binding affinity and ability to orient L-malate, leading to reduced turnover in comparison to the control. In contrast, active site AAs at the mimic model were well oriented, including high pLDDT confidence of Arg80 and Arg86 at the active site. Its high similarity with the control active site, and similar binding affinity, is evidence the mimic functions very similarly to the control, but doesn't possess active site structure differences presented in the PTM. 

![alt text](images/Ligand_bound_models.png)
![alt text](images/Active_site_AAs_pLDDT.png)

### Colab notebook links

Provide file names of completed colab notebooks

[Unbound_Mimic_Colab]: https://jmuedu-my.sharepoint.com/:u:/r/personal/berndsce_jmu_edu/Documents/Work/Teaching/CHEM361/F2025/project_work/PROJECT%204/Mast_S/Mast_S/Data/Colab_2/NMA_colab_mimic.ipynb?csf=1&web=1&e=rFzOxl

[Unbound Unmodified Colab]: https://jmuedu-my.sharepoint.com/:u:/r/personal/berndsce_jmu_edu/Documents/Work/Teaching/CHEM361/F2025/project_work/PROJECT%204/Mast_S/Mast_S/Data/Colab_2/Unmodified_NMA_Colab.ipynb?csf=1&web=1&e=pzceXI

## Authors

Samuel Mast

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

* Citation1 ![10.1101/2025.07.15.665002](https://www.biorxiv.org/content/10.1101/2025.07.15.665002v1.full)

* Citation2 ![10.1042/EBC20230086](https://pmc.ncbi.nlm.nih.gov/articles/PMC11461317/)

* Citation3 ![10.3390/biom12091175](https://pmc.ncbi.nlm.nih.gov/articles/PMC9496400/)

* Citation4 ![10.1002/pro.2877](https://pmc.ncbi.nlm.nih.gov/articles/PMC4941211/)

* Citation5 ![https://doi.org/10.1042/BJ20050641](https://portlandpress.com/biochemj/article-abstract/392/1/39/44054/Characterization-of-the-functional-role-of?redirectedFrom=fulltext)

* Citation6 ![10.1042/EBC20230082](https://pubmed.ncbi.nlm.nih.gov/39113569/)

* Citation7 ![10.1016/j.jmb.2020.166788](https://pmc.ncbi.nlm.nih.gov/articles/PMC7870570/)






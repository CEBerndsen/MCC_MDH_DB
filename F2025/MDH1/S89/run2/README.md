# Homo Sapiens MDH1
# Uniprot ID: P40925
# Variation: phosphorylation of S89 (pS89 in structure)


## Description

# Malate dehydrogenase 1 (MDH1) is a cytosolic enzyme that has been studied throughout numerous softwares to predict protein structure and function. MDH1 is proven to contain weak interactions, Van Der Waals, and ionic interactions. The various types of interactions help the protein to become stabilized and it helps influence the overall function of the protein. MDH1 is important in generating the citric acid cycle. This cycle catalyzes the reversible conversion between malate and oxaloacetate while converting NAD+ into NADH. This protein is highly expressed in energy-demanding tissues such as the heart and the brain. 

1. image of unmodified site
![This image is a representation of the regular MDH1 in humans without any modifications.](images/ScreenshotsProject2_unmodifiedsite.png)

2. image of modification site
![This image is a representation of the modified amino acid sequence change at residue 89. It shows a phosphorylation alteration from serine 89 to SEP 89.](images/ScreenshotModified_site.png)


## Effect of the sequence variant and PTM on MDH dynamics

Part 3 from the Project 4 report

1. Image of aligned PDB files (no solvent)
![alt text](images/mimic_modified_original_superposed.png)

2. Image of the site with the aligned PDB files (no solvent)
![Malate is shown to have no interactions between the modified or the mimic variant. In project 3, there was no proof of interactions taking place at the sequence SER 89, meaning that this indicates that malate does not bind to that specific location or that there is no serious error that would contain a function change for position 89. There is no proof that this change in amino acid sequences would result in an allosteric effect.](images/superposed_mimic_modified_unmodified.png)
3. Annotated RMSF plot showing differences between the simulations
![alt text](images/rmsf_plot_project4.png)

4. Due the RMSF value being similar in values, if there was a difference in flexibility this would result in the protein structure becoming altered. This would result in a change in function, but since the values present are not drastic there is no foreseeable change in structure or function. This supports the prediction that residue 89 is not a key functional site. Th positions to look for on this figure are 1.738 which is serine 89 without any alterations, then look at aspartic acid at position 89, the RMSF value is 1.719 which is very similar to serines.

5. If needed, show ligand bound images and how modification affects substrate binding![Table obtained from PrankWeb along with DeltaG values between the mimic variant and the unmodified protein amino acid sequence.](images/PrankWeb_DeltaG.png)


Description of the data and changes

By running the software PrankWeb, this provided another useful set of data to be analyzed for the importance of proving that the function doesn’t change from these modifications to the original MDH1 amino acid sequence. Since the DeltaG values are similar numerically, this means that the mimic and the unmodified proteins’ are thermodynamically similar. The DeltaG value measures spontaneity and by having these values so close to each other it means that the spontaneity was not affected by the switch of serine 89 to aspartic acid 89. 

## Comparison of the mimic and the authentic PTM

In this image it shows that malate isn’t directly interacting with anything other than the active site (HIS 187). The interactions that are being shown are staying consistent with the interactions previously shown without malate present. ASN 131 has a hydrogen bond interaction with SEP 89 and ASP 89. This is significant because it proves that the modified model and mimic have similar interactions, proving that with malate being present the position 89 remains unchanged indicating that the active site is unaffected. The almost identical RMSF values show that neither the modified model nor the mimic variant show alters in protein structure, stability, or function. 
![alt text](images/comparison_mimic_modified_malate.png)


### Colab notebook links

Provide file names of completed colab notebooks
NMA_MDanalysis.ipynb
Docking_converter.ipynb


## Authors

Miranda McCoy

## Deposition Date
December 6, 2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Citation1 [10.1042](https://doi.org/10.1042/EBC20230082)

* Citation2 [10.1182](https://doi.org/10.1182/blood.2019003940)
* Citation3 [10.1002](https://doi.org/10.1002/jcb.20343)
* Citation4 [Malate Dehydrogenase Overview](https://www.sciencedirect.com/topics/biochemistry-genetics-and-molecular-biology/malate-dehydrogenase.)
* Citation5 [Krebs cycle, PubMed](https://www.ncbi.nlm.nih.gov/books/NBK556032/)
* Citation6 [MDH1 malate dehydrogenase 1](https://www.ncbi.nlm.nih.gov/gene/4190#gene-expression)
* Citation7 [Intellifold](https://server.intfold.com/.)
* Citation8 [Mol\*](https://molstar.org/viewer/)
* Citation9 [PrankWeb](Prankweb.cz)
* Citation10 [UniProt](https://www.uniprot.org/uniprotkb/P40925/entry) 


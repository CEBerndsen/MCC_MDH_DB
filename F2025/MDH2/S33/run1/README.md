# Human Malate Dehydrogenase 2
# Uniprot ID: P49026
# Variation: Phosphorylation of SER33


## Description

Malate Dehydrogenase 2 (MDH2) works to oxidize S-malate to oxaloacetate to regenerate the substrate to drive the TCA cycle. NAD+ is reduced to NADH which allows the cycle to continue oxidative phosphorylation to produce energy in the form of ATP. Changes in specific amino acids within the protein chain, known as variant or mimic strands, and post-translational modifications (PTMs), can impact weak interactions between amino acid residues, and overall how ligands can bind and carry out the protein function. The purpose of this project is to model structural and functional impacts of a variant/mimic strand and a PTM strand on key functional residues of MDH2, and to compare these results to each other, as well as to the unmodified sequence. To create a variant, residue Serine 33 (SER33) was altered as Aspartic Acid 33 (ASP33). A PTM strand was constructed by phosphorylating this residue. The shifts within the protein structurally and impacts on function were determined by analyzing 3D models, RMSF plots, and pKa.

1. Image of the Unmodified Site
![Unmodified Site](Images/Unmodified_Site.png)

2. Image of Modification Site
![Modification Site](Images/Modification_Site.png)


## Effect of the Sequence Variant and PTM on MDH Dynamics

1. Image of Aligned PDB Files (no solvent)
![Aligned PDB files](Images/Aligned_PDBs.png)

2. Image of the Site with the Aligned PDB Files (no solvent)
![Site with Aligned PDB files](Images/Aligned_Site.png)

3. Annotated RMSF Plot Showing Differences Between the Simulations
![RMSF Plots](Images/RMSF.png)

4. Annotated Plots of pKa for the Key Amino Acids
![pKa Plots](Images/pKa_Plots.png)

5. Ligand Bound Images and How Modification Affect Substrate Binding
![Ligand Bound Models](Images/Ligands_Bound.png)

##Description of the Data and Changes
Data is presented across all databases, including IntelliFold, Mol*, PrankWEB, PLIP, Google Colab, and AlphaMissese to analysze the variant with the SER33 to ASP33 modification and phosphorylated PTM. Subtle variation was found in overall structure of the MDH2 protein and the introduction of local disruptions in residue interaction, flexibility, and environmental pKa was found. The local changes observed, including increased disorder around the modified residue 33 and alterations in interactions in the active site around residue 200, indicate that reduced activity of MDH2 may occur.

## Comparison of the Mimic and the Authentic PTM
It can be concluded that the mimic variant of MDH2 replacing SER33 with ASP33 is an approximately good structural representation of the PTM model including phosphorylated SER33. The variant and the PTM sequences both include a newly formed cation-pi bind interaction between HIS200 and ARG110. The weak interactions between residues are similar around the site of modification and the active site. The only observed difference is the interaction  of SER33 with HIS60, due to the varying interactions that came with adding a negatively charged phosphate group. To further verify that the rest of the structures are similar, the IntelliFold sequenced for the variant and PTM were superimposed in Mol*, conferring an RMSD close to 1 of 1.38 Å. This suggests that the models are structurally similar. These findings illustrate that introducing a negative charge, whether that be in the form of a negatively charged amino acid (ASP33) or through a negatively charged phosphate group (phosphorylation of SER33), results in similarly structured models, specifically around the active site. As mentioned, the mimic is limited, including flaws as a predictor of the PTM when analyzing the differences in the interactions local to residue 33, the modification site. The difference in local interactions in these chains may lead to variation in protein stability and flexibility. These differences between the mimic and PTM represent aspects of these protein sequences that have the possibility to lead to impairment to the enzyme's catalytic efficiency in the specific reaction required to carry out its role in the TCA cycle, and overall reducing ATP production. 

[Active Site Interactions](Data/Active_Site_PTM_Variant.png)
[Modification Site Interactions](Data/Modification_PTM_Variant.png)
[Superimposition of PTM and Variant](Data/Superimpose_PTM_Variant.png)

### Colab Notebook Links
[Oxaloacetate Docking Converter]:<https://colab.research.google.com/drive/1ap5t-ZoBOpHsdf9rlJTKy2OeVcuUTI2r?usp=sharing>

[Malate Docking Converter]:<https://colab.research.google.com/drive/1xqIwN2SHzSyrNmJQuGu7kJqv0VSHR_4J?usp=sharing>

[NMA Dynamics Simulation]:<https://colab.research.google.com/drive/14e1Do7jaArO9_hCzMu5tSMgNbauB_i8D?usp=sharing>

### Colab Notesbooks File Names

\*File1: OAA_Docking_Converter.ipynb

\*File2: MLT_Docking_Converter.ipynb

\*File3: NMA_MDanalysis.ipynb


## Authors

Gabrielle Salomone

## Deposition Date
December 3, 2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Citation1 [10.1016](https://doi.org/10.1016/j.ymgmr.2022.100931)

* Citation2 [10.1016](https://doi.org/10.1016/bs.mie.2024.07.025)

* Citation3 [10.1038](https://doi.org/10.1038/s41392-024-01886-1)

* Citation4 [10.1021](https://doi.org/10.1021/acsomega.1c04385)

* Citation5 [10.3390](https://doi.org/10.3390/biom12091175)

* Citation6 [Analysis of Ligand Binding to MDH2](https://docs.google.com/document/d/1l-w2AvXk4IMaqW_HoKHgzVmvh3mz_U0CZ4zUW5opvXk/edit?usp=sharing)

* Citation7 [Google Colab](https://colab.research.google.com/drive/1vKxP4MJhdIODzScluSeU73)

* Citation8 [Mol*](https://molstar.org/viewer/)

* Citation9 [UniProt](https://www.uniprot.org/)

* Citation10 [IntelliFold](https://server.intfold.com/)

* Citation11 [PrankWeb](https://prankweb.cz/)

* Citation12 [AlphaMissense](https://alphamissense.hegelab.org/hotspot)

* Citation13 [PLIP](https://plip-tool.biotec.tu-dresden.de/plip-web/plip/index)

* Citation14 [RCSB Protein Database](https://www.rcsb.org/)

* Citation15 [PubChem](https://pubchem.ncbi.nlm.nih.gov/)
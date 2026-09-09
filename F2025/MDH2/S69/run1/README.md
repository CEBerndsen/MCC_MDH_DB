# Homo sapiens MDH2
# Uniprot ID: P40926
# Variation: phosphorylation of S69


## Description

Serine 69 of human MDH2 was identified as a phosphorylated site by [Provost and coworkers](https://pubmed.ncbi.nlm.nih.gov/38864157/) in 2024. Observed effects of post-translational modification and a mimic of the post-translational modification are compared. There are no functional studies of SER-69 on human metabolism, but there are noted effects on catalytic activity. SER-69 is located at the dimer interface in MDH2 and plays a role in MDH2 stability. 

# Part 1 from Project 4 report outline (with citations as appropriate)

1. image of the unmodified site
![Unmodified Site](images/MDH2.png)

2. image of modification site
![Modification site](images/modifiedsite.png)


## Effect of the sequence variant and PTM on MDH dynamics

1. Image of aligned PDB files (no solvent)
![Aligned PDB Files](images/modifiedaligned.png)

2. Image of the site with the aligned PDB files (no solvent)
![ALigned PDB Files - SER69 site](images/modifiedalignedsite.png)

3. Annotated RMSF plot showing differences between the simulations
![RMSF Plots ](images/RMSFplotscompared.png)

4. Annotated plots of pKa for the key amino acids
![Mimic pKa chart](images/mimicpKachart.png)
![Unmodified pKa chart](images/unmodifiedpKachart.png)

Description of the data and changes

This project analyzed three MDH2 models: unmodified, modified (SER-69 to SEP-69), and mimic (SER-69 to ASP-69). These models were phosphorylated at residue 69 to see how a change in structure would affect function and stabilization. Using Intellifold, Mol*, PLIP, PrankWeb, Uniprot, and Google Colab, these models were analyzed. It was concluded that both the mimic and modified residues introduced negative charges, changes in bonding, destabilization, pKa differences at HIS-200, a major component of the ligand bonding site, and reduced catalytic activity. 

## Comparison of the mimic and the authentic PTM

![Mimic vs Modified](images/mimicvmodified.png)
When comparing the PTM modified protein and the mimic protein, there are key structural differences and interactions between amino acids to note. As observed in the Mol* figure above, the mimic residue of ASP-69 only has one hydrogen bond with ALA-65. By losing hydrogen bonds, compared to both the modified and unmodified residues, there is a key lack of stabilization. The loss of stabilization at the dimer interface contributes to the decrease in enzymatic activity. The differences in bonding indirectly affect enzyme productivity through destabilization.
The modified residue of SEP-69 gains a hydrogen bond with HIS-70 in addition to hydrogen bonds with ALA-66 and ALA-65. However, it does lack a hydrogen bond with ALA-65 that the unmodified residue has. SEP-69 also introduces a charged phosphate group. This charged phosphate group directly interferes with overall stability at the dimer interface. This new hydrogen bond between SEP-69 and HIS-70 is specifically between one of the oxygens of the newly introduced phosphate group of SEP-69 and the ring of HIS-70. This phosphate group’s charge and size negatively impact dimer interface stability.


### Colab notebook links

![Mimic Colab](data/ColabMimic.zip)
![Unmodified Colab](data/ColabUnmodified.zip)

## Authors

Contributors names: Kennedy Curtis

## Deposition Date

December 4, 2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Citation1 ![DOI](10.1016/j.jbc.2024.106197)

* Citation2 ![DOI](10.1016/j.ajhg.2016.11.014)

* Citation3 ![AtomicPT](https://atomicpt.com/blog/atp)

* Citation4 ![DOI](10.1042/EBC20230082)

* Citation5 ![Analysis of Malate Dehydrogenase 2 Structures Generated from Bioinformatic Databases](https://docs.google.com/document/d/1l-w2AvXk4IMaqW_HoKHgzVmvh3mz_U0CZ4zUW5opvXk/edit?usp=sharing)

* Citation6 ![Analysis and Prediction of Ligand Binding in Mechanism of Malate Dehydrogenase](https://docs.google.com/document/d/1aHvHDfM_bYBGlnhFBb2GhUeaEjKu3ub-CW22l226mCI/edit?usp=sharing)

* Citation7 ![DOI](10.1042/EBC20230086)

* Citation8 ![DOI](10.1042/EBC20230081)

* Citation9 ![DOI](10.1016/j.ymgmr.2022.100931)

* Citation10 ![DOI](10.1042/EBC20230079)

* Citation11 ![Google Colab](https://colab.research.google.com/drive/1Suri-HA7MCkNJzI-rIaCLGQiyHUeSUbe?usp=sharing)

* Citation12 ![Intellifold](https://server.intfold.com/)

* Citation13 ![Mol*](https://molstar.org/viewer/)

* Citation14 ![PLIP](https://plip-tool.biotec.tu-dresden.de/plip-web/plip/index)

* Citation15 ![PrankWeb](https://prankweb.cz/)

* Citation16 ![UniProt](https://www.uniprot.org/)
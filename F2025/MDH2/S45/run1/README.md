# Malate Dehydrogenase 2
# P40926
# SER45 to PTM (SEP45) and mimic variant (ASP45)


## Description

# Part 1 from Project 4 report outline (with citations as appropriate)

1. image of the unmodified site
![Structure of the unmodified MDH2](images/unmodified_structure.png)

2. image of modification site
![Unmodified site within MDH2. Representing SER45.](images/molstar_original_structure.png)


## Effect of the sequence variant and PTM on MDH dynamics

Part 3 from the Project 4 report

1. Image of aligned PDB files (no solvent) ![Superposed models of original, PTM, and mimic variant of MDH2](images/Superposed_overall_structure.png)

2. Image of the site with the aligned PDB files (no solvent) ![Site of sequence 45 with the aligned MDH2 models for comparison. The gray represents the original protein, green represents the mimic variant (ASP45), and teal represents the PTM (SEP45).](images/superposed_site.png)

3. Annotated RMSF plot showing differences between the simulations
![Graphs of the RMSF values for residue 45. From left to right: original, modified, and variant MDH2 structures. The RMSF values represent the ability for a residue to move or be flexible over time. Peaks, circled in red to mark as similar to each other. Blue circle represents the peak for original protein.](images/annotated_RMSF_plot.png)

4. Annotated plots of pKa for the key amino acids ![Table of the predicted pKa for each modified amino acid.](images/pka_tables.png)

5. If needed, show ligand bound images and how modification affects substrate binding

Description of the data and changes
![UNL ligand bound to phosphorylated SEP45](images/PLIP_Modified_Ligand_UNL.png)

![UNL ligand bound to mimic variant ASP45](images/PLIP_Variant_Ligand_UNL.png)


## Comparison of the mimic and the authentic PTM
The mimic variant only partly matches the behavior of the PTM-modified SEP45 model. Structurally, the SEP45 model forms a new hydrogen bond with ARG229 while losing the original interactions with ALA41 and ALA42, but the ASP45 variant does not form those stabilizing interactions and maintains only the nitrogen interactions. The SEP45 site will gravitate towards a positively charged residue while the ASP45 site is more destabilized and flexible. Functionally, both the changed enzymes had similar RMSF analysis, as they both displayed peaks up to 6. However, the SEP45 change is driven by the added negative charge and phosphate group. There are also slightly different pKa values as ASP45 has a higher pKa of 7.56. Meaning that the two residues have different chemical environments that could influence the changes near the active site. 

Part 4 from the Project 4 report outline
include images as needed
Overall, the data from Molstar, RMSF analysis, and pKa predictions show clear differences among the original MDH2 enzyme, the PTM-modified model, and the mimic variant. The original enzyme is the most stable as it had RMSF values below 2 A across the protein, a high pKa of 9.65 at SER45, and stable hydrogen bonds with ALA41 and ALA42. The multiple ligands that are bound to it such as LMR, MLT, NAI, OAA, and UNL, stabilize the active site and support catalytic cycling between malate and oxaloacetate.

### Colab notebook links

Provide file names of completed colab notebooks
colab_1
colab_2


## Authors

Kaitlyn Sourinhong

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

* Citation1 ![MolStar](https://molstar.org/viewer/)

* Citation2 ![Uniprot](https://www.uniprot.org/uniprotkb/P40926/entry)

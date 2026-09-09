Homo sapiens MDH1
Uniprot ID: P40925
phosphorylation of S328 (pS309 in structure)


## Description

# Human malate dehydrogenase (MDH1) is an essential enzyme in the malate–aspartate shuttle, where it regenerates NAD⁺ by catalyzing the reversible interconversion of malate and oxaloacetate. This reaction is critical for maintaining mitochondrial redox balance and supporting ATP production during aerobic metabolism. MDH1 is highly conserved across tissues, particularly in metabolically active organs such as the liver, heart, and skeletal muscle.

1. image of the unmodified site
![The image shows the unmodified MDH1site surrounding Ser309 with AlphaFold3 and IntelliFold models being superimposed. The blue dashed lines highlight that Ser309 forms only a small number of weak interactions, primarily backbone hydrogen bonds. When comparing the two models of the structure, the main surrounding structure, the nearby helix and β-strand, did not move or change their position relative to each other. Due to this lack of change, it is suggested that unmodified residue lies in a relatively flexible surface region with minimal stabilizing contacts.](images/unmodified.png)

2. image of modification site
![The image shows modified Ser309 (pS309) site revealing a network of weak interactions created by the phosphate group. The blue dashed lines indicates the orange phosphate moiety makes several hydrogen bonds and electrostatic interactions with surrounding resides. Compared to the unmodified or S309D mimic models, the increased local structural influence of phosphorylation is reflected in the greater number and wider distribution of these interactions. ](images/modified.png)


## The S309D mimic produced only moderate structural changes, with residue 309 shifting slightly and its interactions remaining localized. In contrast, the phosphorylated model formed many more weak interactions, leading to a larger structural shift around residue 309 and greater movement in nearby secondary-structure elements. RMSF analysis also showed changes in flexibility, suggesting that the modification influences loop dynamics more strongly than the mimic.

Part 3 from the Project 4 report

1. Image of aligned PDB files (no solvent)
![The image shows the overlay of Project 2 MDH1. It includes the AlphaFold3 and IntelliFold unmodified structure, the S309D mimic, and the phosphorylated pS309 models. By superimposing these structures, it shows the overall MDH1 fold remains constant across all models. Surface exposed loops are where differences are most noticeable. Comparing the unmodified, mimic, and phosphorylated states reveals subtle but noticeable shifts occur around residue 309. This highlights the localized structural impact of introducing a negative charge or a phosphate group.](images/alignedPDB.png)

2. Image of the site with the aligned PDB files (no solvent)
![The image shows the S309D mimic site which illustrates weak interactions formed by the Asp309 side chain. The blue dashed lines highlight the new introduction of the negatively charged carboxylate group produced several electrostatic interactions and hydrogen bonds with neighboring residues. When comparing to the unmodified model, the interaction network is modestly expanded, though still less extensive than in the fully phosphorylated pS309 model.
](images/mimic.png)

3. Annotated RMSF plot showing differences between the simulations
![The plot maps residue flexibility (Å) on the y-axis against the MDH1 sequence position on the x-axis. Regions with higher RMSF values represent more flexible regions. The vertical green dashed line at His187, a key catalytic reside in the active site, highlights this catalytic residue’s moderate fluctuation compared to surrounding loop regions. Stable α-helices and β-strands are indicated by lower values in the plot, whereas flexible loops and terminal regions are represented by the peaks.
](images/RMSF.png)

4. Annotated plots of pKa for the key amino acids
![The x-axis represents simulation frames (time), and the y-axis shows the estimated pKa of His187. The plot shows an early drop followed by values that steady around 6, indicating that His187 remains near its typical protonation range. This indicates that the S309D mutation does not cause a large shift in the chemical environment of this active site residue.
](images/PKA.png)

5. If needed, show ligand bound images and how modification affects substrate binding
![The ligand, which is shown in orange and red, stays in a similar spot across all models, but the shape of the surrounding pocket changes based on the state of residue 309. In the phosphorylated model, the loop near the active site shifts because of extra hydrogen bonds and ionic interactions from the phosphate, which slightly changes the pocket's shape. The S309D mimic shows slight changes, keeping the loop and catalytic residues more aligned with the unmodified structure. These differences in structure suggest that phosphorylation might affect how well the ligand fits and could potentially reduce catalytic efficiency, while the S309D substitution has a less intense impact.](images/Ligand.png)


The three models show clear, stepwise differences in weak interactions around residue 309, with the phosphorylated model displaying the largest shift and the mimic forming several additional electrostatic contacts. Overlaying the models shows subtle but detectable movement in the loop near residue 309. The RMSF plot shows that the region around residue 309 becomes more flexible, and key active-site residues show slight increases in fluctuations. Overall, these data indicate that the substitution influences loop flexibility and the environment of nearby catalytic residues.


The phosphorylated model represents the enzyme with a phosphoserine at position 309, which I generated in Intellifold by enabling modifications and selecting the phosphorylated form of serine. This is the authentic PTM model, and it shows a much larger number of weak interactions, including hydrogen bonds, salt bridges, and electrostatic contacts, compared to both the unmodified enzyme and the S309D mimic.

Part 4 from the Project 4 report outline
include images as needed


### Colab notebook links
https://jmuedu-my.sharepoint.com/:f:/g/personal/berndsce_jmu_edu/IgA99FOQwm8RRalyj-SjVREAAU0tJmOz-qTG-WCm9tBnRi4?e=woblDl

Provide file names of completed colab notebooks
NMA colab



## Authors

Sarah Kennedy

## 12/06/25

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Citation1 ![10.1093](https://doi.org/10.1093/nar/gku1267)

* Citation2 ![10.1021](https://doi.org/10.1021/acsomega.1c04385)

* Citation3 ![10.1016](https://doi.org/10.1016/j.cell.2006.09.026)

* Citation4 ![10.1042](https://doi.org/10.1042/EBC20230079)

* Citation5 ![10.1007](https://doi.org/10.1007/s00439-019-02063-z)

 

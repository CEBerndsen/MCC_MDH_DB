---
editor_options: 
  markdown: 
    wrap: 72
---

Human malate dehydrogenase 1 (MDH1) P40925 S162D

## Description

Malate dehydrogenase, typically referred to as MDH, is a widely
conserved enzyme found across many organisms and serves as an essential
component of central oxidative metabolism, catalyzing the reversible
conversion of malate to oxaloacetate while using NAD+ or NADP+ as a
cofactor. (1) From a biological and biochemical perspective, malate
dehydrogenase supports both the tricarboxylic acid, commonly known as
TCA, cycle and the malate-aspartate shuttle. (2) Structurally, malate
dehydrogenase typically functions as a homodimer, enabling efficient
binding of substrate and cofactor to mediate hydride transfer. (2) In
humans, there are two major MDH isoforms, which consist of MDH1 and
MDH2. (3) MDH1 primarily supports cytosolic metabolism, including the
transfer of reducing equivalents to mitochondria and assisting in
biosynthetic processes such as lipid formation. (4) MDH2 carries out the
same reaction within the mitochondria as part of the citric acid cycle,
helping generate energy through aerobic respiration. (4) Both isoforms
function as dimers and rely on NAD+/NADH for their reversible catalytic
activity, but they act in distinct cellular compartments to coordinate
metabolism between the cytosol and mitochondria. (3) MDH1 and MDH2 are
broadly expressed across tissues, with particularly high levels in
organs with elevated energy demands, such as the heart, skeletal muscle,
and brain. This reflects the importance of maintaining cellular energy
balance and metabolic homeostasis. (3) By operating in separate
compartments yet contributing to linked metabolic pathways, MDH1 and
MDH2 ensure that cells have both the energy and reducing power needed
for essential biosynthetic and physiological functions.

1.  Image of the unmodified site ![Unmodified model with Ser142
    highlighted](images/UnmodifiedSite.png)

2.  Image of modification site ![PTM modified model with Sep143
    highlighted](images/ModifiedSite.png)

## Effect of the sequence variant and PTM on MDH dynamics

1.  Image of aligned PDB files (no solvent) ![Aligned models with target
    residues highlighted](images/AlignedPDBFull.png)

2.  Image of the site with the aligned PDB files (no solvent) ![Aligned
    models of the site with target residues
    highlighted](images/SiteAlignedPDB.png)

3.  Annotated RMSF plot showing differences between the simulations
    ![RMSF comparison between unmodified and mimic MDH1 models for each
    analyzed residue](images/RMSFPlot.png)

4.  Annotated plots of pKa for the key amino acids ![pKa comparison
    between unmodified and mimic MDH1 residues](images/pKaPlot.png)

5.  Image of spatial distance of modification site from the active site
    ![The modification site is spatially distinct from the active site
    of MDH1](images/SpatiallyDistant.png)

6.  Image of active site interactions ![Active-site interactions of HIS
    in unmodified, mimic, and modified enzymes](images/ActiveSite.png)

The aligned models show that the modification site occupies the same
spatial position in all three structures, but the local secondary
structure differs. The unmodified and mimic models transition into a
loop at the end of the helix, while the PTM-modified model maintains a
continuous helical conformation. RMSF comparisons indicate that none of
the analyzed residues differ by an amount approaching the threshold for
meaningful mobility changes, showing that the mimic does not alter
backbone flexibility. The pKa analysis provides additional insight into
how the mimic substitution influences the chemical environment of the
active site. In the unmodified enzyme, His186, Arg97, Arg161, and Asp158
have average pKa values of 4.45, 9.19, 11.75, and 2.20, whereas in the
mimic model the corresponding residues shift to 6.12 for His187, 12.64
for Arg98, 11.67 for Arg162, and 3.24 for Asp159. These differences show
that introducing a negatively charged Asp at position 143 increases the
predicted protonated state of histidine and arginine while weakening the
acidity of the aspartate, effectively increasing the net positive
character of the active site. The images also confirm that the
modification site is spatially separate from the active-site pocket.
Finally, interactions involving the active-site histidine differ between
models: in the mimic, His187 forms hydrogen bonds with Asn134, Asp159
twice, and Arg98 twice, while in the PTM-modified enzyme His187 forms
hydrogen bonds with Asn134, Asp159 twice, and Arg98, along with an
additional cation–π interaction with Arg98. These differences show that
although the mimic aligns structurally with the PTM, it does not fully
reproduce the interaction network created by true phosphorylation.

## Comparison of the mimic and the authentic PTM

1.  Image of ![Local secondary structure at the modification
    site](images/SecondaryStructures.png)

The mimic variant forms a loop at the end of the helix, while the
PTM-modified model maintains a continuous helix in the same region. The
mimic preserves the same hydrogen-bonding interactions at the
active-site histidine as the unmodified model, but the PTM-modified
model introduces a cation–π interaction in addition to the hydrogen
bonds, altering the local interaction network around His187. These
differences show that the mimic approximates the overall positioning of
the modification site, but it does not fully replicate the specific
interactions present in the PTM-modified structure.

### Colab notebook links

unmodified of NMA_MDanalysis.ipynb

mimic of NMA_MDanalysis.ipynb

## Authors

Emma McCullouch

## Deposition Date

## License

Shield: [![CC BY-NC
4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

This work is licensed under a [Creative Commons
Attribution-NonCommercial 4.0 International
License](https://creativecommons.org/licenses/by-nc/4.0/).

[![CC BY-NC
4.0](https://licensebuttons.net/l/by-nc/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc/4.0/)

## References

-   Citation1 ![Takahashi-Íñiguez, T.; Aburto-Rodríguez, N.;
    Vilchis-González, A. L.; Flores, M. E. Function, Kinetic Properties,
    Crystallization, and Regulation of Microbial Malate Dehydrogenase. J
    Zhejiang Univ Sci B 2016, 17 (4),
    247–261.](https://doi.org/10.1631/jzus.B1500219)

-   Citation2 ![Minárik, P.; Tomášková, N.; Kollárová, M.; Antalík, M.
    Malate Dehydrogenases – Structure and Function. General physiology
    and biophysics 2002, 21 (3),
    257–265.](http://www.gpb.sav.sk/2002_03_257.pdf)

-   Citation3 ![Haberman, A.; Peterson, C. N. Genetics of MDH in Humans.
    Essays in Biochemistry 2024, 68 (2),
    107–119.](https://doi.org/10.1042/EBC20230078.)

-   Citation4 ![Zhou, S.; Li, M.; Li, Q.; Guan, J.; Li, X. Differential
    Expression Analysis of Porcine MDH1, MDH2 and ME1 Genes in Adipose
    Tissues. Genetics and Molecular Research 2012, 11 (2),
    1254–1259.](https://doi.org/http://dx.doi.org/10.4238/2012.May.9.4.)

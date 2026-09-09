---
editor_options: 
  markdown: 
    wrap: 72
---

# Homo sapiens MDH2

# Uniprot ID: P40926

# Variation: phosphorylation of T85

## Description

# Malate dehydrogenase is an enzyme that is involved in cellular respiration and is found everywhere. MDH has many structures and represents species from archaea, bacteria and eukaryotes. MDH can form either dimeric or a tetrameric enzyme. For example, there are two isoenzymes of MDH, MDH1 and MDH2, which are both dimers. This means they have two subunits that touch each other. In humans, depending on the isoenzyme, MDH is found in the cytoplasm for MDH1 or the mitochondria for MDH2. This location will determine its function; in the cytoplasm it will participate in the malate/aspartate shuttle by catalyzing the interconversion of malate and oxaloacetate using the coenzyme NAD/NADH. In the mitochondria, it will take part in the TCA/Krebs cycle by oxidizing malate to oxaloacetate and reducing NAD+ to NADH. This generates energy because it produces oxaloacetate which is needed to keep the cycle going, and produces NADH which promotes the production of ATP. In addition, the location also determines if the transit peptide needs to be cleaved. If an enzyme has a N-terminal presequence which directs them to an organelle, such as the mitochondria, the transit peptide is needed for transportation across the membranes from their site of synthesis in the cytoplasm. If they don’t have a N-terminal presequence and are not trying to leave the cytoplasm where they are synthesized, then they don’t require the transit peptide. Therefore, MDH1 doesn’t have a transit peptide, and MDH2 does. Because MDH2 has one, it needs to be cleaved from the mature protein. This is required to allow for proper folding and assembly of the pre-proteins into functional protein complexes.

1.  image of the unmodified site ![This image shows MDH2 at T85 without
    any modifications done.](images/MDH2_single_unmodified_T85.png)

2.  image of mimic modification site ![This image shows the mimic at the
    modification site ASP85.](images/MDH2_single_mimic_ASP85.png)

3.  image of modified modification site ![This image shows the modified
    at the modification site
    TPO85.](images/MDH2_single_modified_TPO85.png)

## Effect of the sequence variant and PTM on MDH dynamics

Part 3 from the Project 4 report

1.  Image of aligned PDB files (no solvent) ![This image shows the 5
    aligned models at the modification site T85 for the
    unmodified.](images/Molstar_MDH2_unmodified_5models.png)

2.  Image of aligned PDB files (no solvent) ![This image shows the 5
    aligned models at the modification site ASP85 for the
    mimic.](images/Molstar_PTM_mimic_5models.png)

3.  Image of the site with the aligned PDB files (no solvent) ![This
    image shows the 5 aligned models at the modification site TPO85 for
    the modified.](images/Molstar_modified_5models.png)

4.  Annotated RMSF plot showing differences between the simulations
    ![This image shows annotated RMSF plots for the unmodified(“old”)
    and
    mimic(“new”).](images/RMSF_plots_comparing_HIS176(active_site)_and_ASP85(modification_site).png)

5.  Annotated plots of pKa for the key amino acids ![This image shows
    the pKa plots for the active site HIS176 and ARG86 from the
    unmodified(old) and the
    mimic(new).](images/pKa_comparison_of_HIS176_and_ARG86_from_the_unmodified(old)\_and_mimic(new.png)

6.  If needed, show ligand bound images and how modification affects
    substrate binding

Description of the data and changes

The data provided shows that curved models 1 and 2 makes the most sense
over the straight models because the positive, protonated, and high pKa
ARG86 pulls the site towards itself making it curved. When looking at
the weak interactions for the unmodified, modified, and mimic form, they
all bind to the same amino acids ASP88 and LEU89, and the modified and
mimic also share ASP87. In addition, the modified also binds to ARG86
which none of the rest bind to. The RMSF plots show that 2 subunits for
the unmodified and the 2 subunits for the mimic are not equal as the 2nd
subunit for the unmodified is closed, but it is open for subunit 2 for
the mimic. This could suggest that the modification may affect the
function. However, the pKa graphs show that since the averages for the
unmodified and mimic are very similar for the active site HIS176, this
supports that it is less likely the modification causes a significant
functional effect.

## Comparison of the mimic and the authentic PTM

The data shows that the mimic and modified are similar but not exactly
the same. They both are not close to the dimer interface, where the two
subunits of MDH touch each other, which means the modification site is
less likely to affect MDH2’s ability to form a dimer. When looking at
the 5 models that IntelliFold predicted, model 1 and 2 was curved away
from the other 3 for the modified, and model 2 was also curved for the
mimic as well. In addition, they both form weak interactions with ASP88,
LEU89 and ASP87, however the modified also binds to ARG86.

### Colab notebook links

## Authors

Carson Jay

## Deposition Date

December 6, 2025

## License

Shield: [![CC BY-NC
4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

This work is licensed under a [Creative Commons
Attribution-NonCommercial 4.0 International
License](https://creativecommons.org/licenses/by-nc/4.0/).

[![CC BY-NC
4.0](https://licensebuttons.net/l/by-nc/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc/4.0/)

## References

-   Citation1 ![10.1042](https://doi.org/10.1042/EBC20230082)

-   Citation2 ![10.1016](https://doi.org/10.1016/j.bbrc.2025.151535)

-   Citation3 ![10.1042](https://doi.org/10.1042/ebc20230076)

-   Citation4 !(<https://www.ncbi.nlm.nih.gov/books/NBK26882/>)

-   Citation5 ! (<https://doi.org/10.1093/nar/gkae1010>)

-   Citation6 ![10.3390](https://doi.org/10.3390/ijms23031297)

-   Citation7 ![10.7717](https://doi.org/10.7717/peerj.1)

-   Citation8 ![10.1042](https://doi.org/10.1042/EBC20230082)

# Species and enzyme: Human Cytoplasmic MDH (MDH1)
# Uniprot ID: P40925
# Variation: Phosphorylation of THR44


## Description

# Uniprot and other research databases did not provide a description for the modification of Threonine to Aspartic Acid at amino acid number 44. This modification site is located not far from the dimer interface, at the end of an alpha helix, and away from the active site. It is, however, in close proximity to an MDH binding site. Uniprot identified Aspartic Acid 42 (ASP 42) as being involved as a binding site in MDH and, when visualized in mol*, has weak interactions with Isoleucine 43 (ILE 43), Threonine 71 (THR 71), and Alanine 13 (ALA 13). Threonine 44 (THR 44), Aspartic Acid 44 (ASP 44) , and TPO 44 did not have any direct weak interactions with ASP 42 in the presence of substrate-binding and without it.The amino acids that interact with Aspartic Acid 44 (ASP 44) in the unmodified site include Aspartic Acid 72 (ASP 72), Methionine (MET 46), and MET 47. The amino acids that interact with TPO 44 in the modified site include MET 46 and MET 47, but not ASP 72. The same interactions for the modified site were also seen in the mimic.


1. image of the unmodified site
![Unmodified Site](images/Unmodified.jpg)

2. image of modification site
![Modified Site](images/Modified.jpg)
![Mimic Site](images/Mimic.jpg)



## Effect of the sequence variant and PTM on MDH dynamics
The PTM and mimic variation relative to the unmodified enzyme were very similar. The overall structure and function of the PTM and mimic to the unmodified remained relatively the same with the exception of the weak interaction between Aspartic Acid 72 (ASP 72) and the altered amino acid was missing in the PTM and mimic. The overall interactions in the modified and mimic are similar to those in the unmodified structure, as seen by the loss of one interaction but preservations of other reactions. Even when the ligand malate was introduced into the structure, no differences were noted in any of the structures. Due to THR 44 and its complementary altered amino acid (TPO and ASP 44) being so far away from the active site and not actively a part of the substrate binding site (ASP 42), this loss in one weak interaction likely does not have a significant effect on the structure and function. The Root Mean Square Fluctuations (RMSF) and pKa values of the key amino acids involved in the un/altered amino acid, substrate binding, and active site did not change in a significant way to affect structure and function. Due to the PTM and mimic models being very similar to the unmodified model, this change likely does not affect the broader metabolic pathway that MDH participates in. Specifically, the oxidation of malate to oxaloacetate and the reduction of NAD+ to NADH likely remains conserved and functional.

1. Image of aligned PDB files (no solvent)
![Structure Comparison of Unmodifed, Modified, and Mimic](images/Structure_Comparison.jpg)


2. Image of the site with the aligned PDB files (no solvent)
![Structure Comparison of Unmodifed Model with Malate](images/Unmodified_Visualization.jpg)
![Structure Comparison of Modifed Model with Malate](images/Modified_Visualization.jpg)
![Structure Comparison of Mimic Model with Malate](images/Mimic_Visualization.jpg)


3. Annotated RMSF plot showing differences between the simulations
![RMSF Plot Showing Differences Between Unmodified and Mimic](images/RMSF_Plot.jpg)

4. Annotated plots of pKa for the key amino acids
![Annotated Plot of pKa for Unmodified Key Amnio Acids](images/pka_Unmodified.jpg)
![Annotated Plot of pKa for Mimic Key Amnio Acids](images/pka_Mimic.jpg)

5. If needed, show ligand bound images and how modification affects substrate binding
![Zoomed Out Structure Comparison of Unmodified Model with Malate](images/Unmodified_Malate.jpg)
![Zoomed Out Structure Comparison of Modified Model with Malate](images/Modified_Malate.jpg)
![Zoomed Out Structure Comparison of Mimic Model with Malate](images/Mimic_Malate.jpg)

The substrate binding site, Aspartic Acid 42 (ASP 42), in the unmodified structure had a mean pKa value of 4.77, while the mimic had a mean pKa value of 4.71. This small difference in pKa does not have an effect on changing the acid/base form, with ASP 42 still being in the base form at pH 7. Aspartic Acid 44 is ionizable and can be deprotonated which is why the pKa was provided in Figure 11 as 4.29 (base form under these conditions), in contrast to Threonine 44 which is not and why it does not show up within the pKa chart. Although the mean pKa value of the active site amino acid, Histidine 187, did increase from the unmodified (4.25) to mimic structure (6.17), the pKa is still under the pH value of 7. This means that the amino acid would still prefer the base form (pH>pKa), even with the increase in pKa. Overall, the pKa values of the important sites (substrate binding, un/altered amino acid, and active site) in the mimic structure did not change drastically in a way that they had an impact changing the acid/base form from the unmodified state. This means that there is no change in the mimic structure for how the amino acids would normally interact, like in the unmodified structure.
When comparing the RMSF values, they are all very similar, with changes occurring at the hundredth place. When plotted, the values also show similar characteristics, with minimal changes in the RMSF value. Having this similarity in RMSF values for the unmodified and mimic structure means that there is a similar level of movement and flexibility for both structures. Furthermore, there is a greater chance that the mimic structure will fold and appear like the unmodified structure. Overall, the unmodified and mimic structures did not change much in a way that would affect the structure and function. The only main difference found was that a weak interaction present in the unmodified structure between THR 44 and ASP 72 was present, but that interaction was not present between ASP 44 and ASP72. Although this hydrogen bond is not present, it again did not seem to have much of an impact on the overall key sites.


## Comparison of the mimic and the authentic PTM
The mimic variant did seem to be a good approximation of the modified model. The mimic closely approximated the phosphorylated threonine modification (TPO) in the overall structure and dynamics. The unmodified model showed a weak interaction (hydrogen bond) between THR 44 and ASP 72, which was lost in both the modified and mimic structure. The interactions, however, with MET 46 and 47 in the modified and mimic models stayed the same. The overall interactions in the modified closely resemble those in the mimic, as demonstrated by the absence of a weak interaction between TPO/ASP44 and ASP 72 and preservation of the other weak interactions. Even when malate was introduced to the mimic and modified, no changes were observed between the two structures. Although the mimic was not able to fully reproduce the bulkiness of the phosphate group in the TPO modified structure, this did not appear to cause any issues in comparison. Overall, the mimic variant closely reproduced a structure like the PTM modified model due to similar structure and function (even with the introduction of malate), and shared and loss of weak interactions.



### Colab notebook links
Copy of NMA_MDanalysis Unmodified.ipynb
Copy of NMA_MDanalysis Mimic.ipynb



## Authors
Isabella Klimavicz

## Deposition Date
12/05/2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Christopher E. Berndsen, Jessica K. Bell; The structural biology and dynamics of malate dehydrogenases. Essays Biochem 3 October 2024; 68 (2): 57–72.  ![10.1042/EBC202C0082](https://doi.org/10.1042/EBC20230082 )

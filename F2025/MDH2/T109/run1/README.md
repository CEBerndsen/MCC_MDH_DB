# Homo Sapiens MDH2
# Uniprot ID: P40926
# Variation: phosphorylation of T109


## Description

# The phosphorylation of threonine 109 in Human MDH2 has been identified as a post-translational modified site. MDH2 functions in the last step of the citric acid cycle by making oxaloacetate from malate. This modification site has not been previously studied in the literature in humans.

1. Image of the unmodified site
![Weak interactions at the unmodified site](Images/MolStar/MDH2.png)

2. Image of modification site
![Weak interactions at the modification site](Images/MolStar/Modified_Enzyme_MDH2.png)


## Effect of the sequence variant and PTM on MDH dynamic

The RMSF plot that was given for the mimic structure is very similar in appearance to the unmodified structure plot. Looking at the graphs, it can be seen that there are very slight differences in the graphs, one of which is that the mimic structure graph appears to have more elongated peaks and valleys compared to the unmodified structure. 

There is very little difference between the mean pKa for the unmodified structure at His 200 and the mimic structure at His 200. For the unmodified structure, the mean pKa is 4.63 and the mimic structure mean pKa is 4.71. This difference is very insignificant and shows there is not a significant change at the active site.

1. Image of aligned PDB files (no solvent)
![Superposed image of modified enzyme and unmodified enzyme.](Images/MolStar/Superposed_Normal_and_Modified.png)

2. Image of the site with the aligned PDB files (no solvent)
![Superposed image of modified enzyme and mimic in relation to the active site, specifically His 200, which is highlighted green in the center of the photo. The highlighted amino acid in the bottom left corner is where the mimic and modified enzyme is.](Images/MolStar/Close_up_near_His200.png)

3. RMSF plots showing differences between the simulations
![This graph shows RMSF plot of original MDH2.](Images/Colab/RMSF_Value_Plot_Normal.png)
![This graph shows RMSF plot of mimic MDH2, T109D.](Images/Colab/RMSF_Value_Plot_Mimic.png)

4. Plots of pKa for amino acid His 200
![pKa values plot over time at Histidine 200 for normal MDH2. The mean pKa was 4.63, the minimum pKa was 1.97, and the maximum pKa was 5.92.](Images/Colab/pKa_Plot_Normal.png)
![pKa values plot over time at Histidine 200 for the mimic MDH2, T109D. The mean pKa was 4.71, the minimum pKa was 2.08, and the maximum pKa was 5.98.](Images/Colab/pKa_Plot_Mimic.png)



## Comparison of the mimic and the authentic PTM

1. ligand bound images and how modification affects substrate binding
![Superposed image of modified structure with NADH with RMSD value of 1.49.](Images/MolStar/Superposed_Modified_with_NADH.png)
![Superposed image of mimic structure with NADH with RMSD value of 1.48.](Images/MolStar/Superposed_Mimic_with_NADH.png)
![Superposed image of modified structure with malate with RMSD value of 1.49.](Images/MolStar/Superposed_Modified_with_Malate.png)
![Superposed image of mimic structure with malate with RMSD value of 1.48.](Images/MolStar/Superposed_Mimic_with_Malate.png)

The superposed images of the modified structure with NADH has an RMSD value of 1.49, and the mimic with NADH has an RMSD value of 1.48 (Figure 8). Then, the images of the modified structure with malate also has an RMSD value of 1.49, and the mimic with malate also has an RMSD value of 1.48 (Figure 9). This data shows that the structures themselves are very similar to one another due to the low RMSD values, but also that the binding of the substrates does not appear to have any meaningful difference between the mimic structure and modified structure.  Therefore, the mimic variant seems to be a good approximation for the PTM modified enzyme. This substitution will make it easier to study effects of the change of this amino acid in the lab.


### Colab notebook links

(Data/NMAColab/NMA_MDanalysis_Mimic.ipynb)



## Authors

Emma Fout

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

* Haberman, A.; Peterson, C. N. Genetics of MDH in Humans. Essays Biochem 2024, 68 (2), 107–119. https://doi.org/10.1042/EBC20230078.

* 16.2: Reactions of the Citric Acid Cycle. Biology LibreTexts. https://bio.libretexts.org/Bookshelves/Biochemistry/Fundamentals_of_Biochemistry_(Jakubowski_and_Flatt)/02%3A_Unit_II-_Bioenergetics_and_Metabolism/16%3A_The_Citric_Acid_Cycle/16.02%3A__Reactions_of_the_Citric_Acid_Cycle. 

* Ait-El-Mkadem, S.; Dayem-Quere, M.; Gusic, M.; Chaussenot, A.; Bannwarth, S.; François, B.; Genin, E. C.; Fragaki, K.; Volker-Touw, C. L. M.; Vasnier, C.; Serre, V.; van Gassen, K. L. I.; Lespinasse, F.; Richter, S.; Eisenhofer, G.; Rouzier, C.; Mochel, F.; De Saint-Martin, A.; Abi Warde, M.-T.; de Sain-van der Velde, M. G. M.; Jans, J. J. M.; Amiel, J.; Avsec, Z.; Mertes, C.; Haack, T. B.; Strom, T.; Meitinger, T.; Bonnen, P. E.; Taylor, R. W.; Gagneur, J.; van Hasselt, P. M.; Rötig, A.; Delahodde, A.; Prokisch, H.; Fuchs, S. A.; Paquis-Flucklinger, V. Mutations in MDH2, Encoding a Krebs Cycle Enzyme, Cause Early-Onset Severe Encephalopathy. Am J Hum Genet 2017, 100 (1), 151–159. https://doi.org/10.1016/j.ajhg.2016.11.014.

* Mol* Viewer. https://molstar.org/viewer/.

* Intellifold Server. https://server.intfold.com/.

* UniProt. UniProt. https://www.uniprot.org/uniprotkb/P40926/entry (accessed 2025-12-05).

* AlphaMissense. https://alphamissense.hegelab.org/hotspot.

* NMA_MDanalysis developed by Christopher Berndsen at James Madison University Google Colab. https://colab.research.google.com/drive/1Suri-HA7MCkNJzI-rIaCLGQiyHUeSUbe?usp=sharing.

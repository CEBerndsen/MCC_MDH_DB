# Human MDH2
# Uniprot ID: P40926
# Variation: phosphorylation of S250


## Description

Malate dehydrogenase, or MDH, is an enzyme in animals that helps cells manage and
produce energy. Looking specifically into humans for this project, there are two forms of MDH
that are in the cell. The first form of MDH is called MDH1 and is found in the cytoplasm of the
cell, and the other form is called MDH2 and is found inside of the mitochondria of the cell.
These two forms of MDH work together in different parts of the cell to keep the balance of
NAD+ and NADH so that they do not get backed up and have the necessary amount of each to
produce energy for the cell. In MDH1, oxaloacetate is changed to malate and is coupled with a
process that changes NADH into NAD+.1 The NAD+ is used in glycolysis to make energy for
the cell by using it as a fuel source to break down glucose and make a small amount of ATP. In
MDH2, malate is changed back to oxaloacetate and is coupled with the changing of NAD+ back
to NADH. The NADH is used in the electron transport cycle in the mitochondria as fuel to make
large amounts of ATP for the cell. MDH2 is also considered as the last part of the citric acid
cycle before it starts over, which is when malate is changed to oxaloacetate and creates the
NADH for the electron transport cycle.1 MDH is essential for cells to survive and to keep
everything running smoothly, and both forms of MDH rely on each other to continue making
energy.

1. image of the unmodified site
![Visualization of the unmodified enzyme's active site and interactions with other amino acids. Dotted blue lines indicate hydrogen bonds.](images/humanmdh2_active_site.png)

2. image of modification site
![Visualization of the modified enzyme's active site and interactions with other amino acids. Dotted blue lines indicate hydrogen bonds.](images/humanmdh2sep250_active_site.png)


## Effect of the sequence variant and PTM on MDH dynamics

Mol* was used to visualize and compare the unmodified MDH2 from a previous project and the new IntelliFold structure for the modified variant where SER250 became SEP250 in the amino acid sequence. You can see in the figure that although the structures themselves are very similar to each other, the alignment of the modified and unmodified variants is slightly off from each other. It is most closely aligned around the SER250/SEP250 modification site and active site and becomes less aligned towards the outer areas of the enzyme. Looking directly into the modification area you can see the variants both interact with ALA254 and ASP67, but the modified variant has formed hydrogen bonds with ARG176, a substrate binding site, and HIS70, a residue in the binding pocket. By interacting with these residues, the binding pocket is condensed and can make it harder for the malate to be positioned in the pocket correctly. It can also cause an issue with the binding affinity of the malate to ARG176 due to the highly negative phosphate group raising the pKa of the residue and making it harder for the malate to stabilize. If the malate has trouble binding for either of these reasons, it can cause a huge decrease in ATP production by slowing down or stopping production of the NADH that is coupled with the malate reaction.1 The NADH is used as fuel for the electron transport chain and the oxaloacetate converted from the malate is used for the citric acid cycle, and without either of them the electron transport chain and the citric acid cycle are unable to continue. This disrupts the cell’s main aerobic energy pathway and can lead to many additional problems due to the lack of energy being created.

The same unmodified MDH2 was compared to the mimic variant where the SER250 was changed to ASP250 to mimic the post translational modification in the modified variant. The results of the comparison are about the same as the modified was to the unmodified, with the key difference being the interaction with MET251 instead of HIS70. This interaction helps to keep the helix intact while also keeping the binding pocket a little less condensed than the modified variant did. Although the ASP250 also interacts with ARG176 and raises the pKa, the residue is not as negative as the phosphate and has a weaker interaction, making it more likely for the malate to still be able to bind to the active site. Even though the interaction is not as strong, there can still be interference with how the malate binds and could slow down ATP production of the electron transport cycle by making NADH less efficiently.1 This would also disrupt the citric acid cycle by producing less oxaloacetate that is needed to restart the cycle, which further cripples the production of energy in the cell.

These predictions are supported by the PrankWeb docking of malate to the mimic variant. In the unmodified MDH2, malate binds to the active site ARG176 in the pocket to start the conversion from malate to oxaloacetate. You can see that in one of the models from the docking that the ligand did not interact with the active site as it should have but interacted with different amino acids. This does not mean that the reaction cannot happen at all, but it does affect the orientation of the malate and can cause the reaction not to happen in some cases or take longer for it to orient and complete the process. Out of the nine models created from the Colab 2, two of the models did not interact with the active site, suggesting that the ASP250 in the mimic variant does affect the ability of the active site to interact with the malate. 
Looking at the RMSF plot data for the unmodified and mimic variants in the figure, you can see that they look very similar to each other. Although it looks this way, there are small differences that can change how stable parts of the structure are. Starting at the first residues on the left of the plots, you can see that there are higher spikes on the mimic variant than the unmodified. This suggests that the N-terminal on the mimic variant may have weaker folding stability than the unmodified variant. Looking further around residue 250 you can see the spike goes up a little more on the mimic than the unmodified variant, which suggests that that area is more loose and less stable, which further supports the idea that ligand binding has been affected by the change in the amino acid.2 Throughout the rest of the RMSF plots, you can see that the mimic has consistently slightly higher peaks all the way to the end of the plot, ending with the C-terminal having a higher peak as well. Each of these suggests that the mimic has a less stable structure overall compared to the unmodified variant, especially in the second half of the plot data.2 This could make it harder for the malate to bind in the appropriate spot when the different sites are moving around or are farther apart and can make the MDH2 less efficient and slow down energy production.

Looking at the scatterplot, the unmodified variant’s active site ARG176 has a pKa value of about 5.5-6, with a couple of outliers around 3. In the mimic variant, the pKa value is much higher for the active site at around 11.5-13. This can cause major issues with binding in the mimic variant. Although the pKa value that was found for the unmodified is lower than usual for arginine, it allows for the charge to be stabilized by the malate and starts the process MDH2 is meant to do. In the mimic variant, the pKa is what arginine would normally be at but in this case causes the arginine to interact with the aspartic acid and bind tightly, making it less likely that the malate would be able to bind to the arginine as it is supposed to. This can prevent or slow down the MDH2 from converting the malate to oxaloacetate, which could heavily impact the production of ATP in the cell. 

1. Image of aligned PDB files and site for mimic and unmodified (no solvent)
![Aligned IntelliFold models of MDH2 visualized in Mol* to see structural differences. Mimic enzyme is yellow/light green, unmodified enzyme is blue/pink. The dotted blue lines indicate hydrogen bonds. i) Aligned mimic and unmodified MDH2 models. ii) Aligned active sites of mimic and unmodified MDH2 models.](images/humanmdh2_humanmdh2s250d_MolStar_comparison.png)

2. Image of aligned PDB files and site for modified and unmodified (no solvent)
![Aligned IntelliFold models of MDH2 visualized in Mol* to see structural differences. Modified enzyme is orange/green, unmodified enzyme blue/pink. The dotted blue lines indicate hydrogen bonds. i) Aligned PTM modified and unmodified MDH2 models. ii) Aligned active sites of PTM modified and unmodified MDH2 models.](images/humanmdh2_humanmdh2sep250_MolStar_comparison.png)

3. Annotated RMSF plot showing differences between the simulations
![Comparison of RMSF plots between unmodified MDH2 and the mimic variant. Higher values are more flexible and less stable, while lower values are more rigid and stable.2 i) unmodified MDH2. ii) mimic variant](images/humanmdh2_humanmdh2s250d_RMSF_plots_comparison.png)

4. Annotated plots of pKa for ARG176 (active site)
![Scatterplot showing the pKa values over time for the unmodified MDH2 (orange) and the mimic variant (blue).](images/humanmdh2_humanmdh2s250d_pKa_comparison_graph.png)

5. Ligand bound image for mimic variant
![PrankWeb docking of malate in the mimic variant. The dotted blue lines indicate hydrogen bonds and dotted orange lines indicate cation-pi interactions.](images/humanmdh2s250d_malate_binding.png)


## Comparison of the mimic and the authentic PTM

When comparing the mimic variant to the PTM modified variant, you can see in Figure 7 that the aligned modified variant and mimic variant look identical when zoomed out and do not have any noticeable structural differences. This shows that most of the structure has been affected in the same ways when using the SEP250 versus the ASP250. When looking closer at the site that was modified in the enzyme, you can see that the sites also look very similar, with exceptions to one of the amino acids from each that were interacted with. Both the modified variant and mimic interacted with ALA254, ARG176, and ASP 67, but the mimic interacted with MET251 while the modified interacted with HIS70. This does not affect anything visibly in the structure of the enzyme when compared to each other. Based on what can be seen in the figure, it seems that the mimic variant with the ASP250 in place of SER250 is a good approximation of the PTM modified variant where SER250 was phosphorylated to SEP250. They both affect the active site ARG176 and pull the entire structure in towards the malate binding pocket where the site is located, which means they both do almost the exact same thing and shows that the mimic is a good representation of the PTM modified variant. 

1. Image of aligned PDB files and site for modified and mimic (no solvent)
![Aligned IntelliFold models of MDH2 visualized in Mol* to see structural differences. Mimic enzyme is yellow/light green, modified enzyme is orange/green. The dotted blue lines indicate hydrogen bonds. i) Aligned mimic and modified MDH2 models. ii) Aligned active sites of mimic and modified MDH2 models.](images/humanmdh2s250d_malate_binding.png)

### Colab notebook links

[Colab 1 Notebook](https://colab.research.google.com/drive/1-MEYkhSTUdHcnD6wd-aNwTP1zQMBdW8i) 

[Colab 2 Notebook](https://colab.research.google.com/drive/1hvdHN1oZZq1yCDPQwUoL_O1jkkrUifBf) 


## Authors

Gavin Ferguson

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

* (1) Berndsen, C., & Bell, J. (2024). The structural biology and dynamics of malate dehydrogenases. Essays in Biochemistry, 68(2). ![10.1038/s41467-024-49858-x](https://doi.org/10.1038/s41467-024-49858-x)

* (2) Song, X.; Bao, L.; Feng, C.; Huang, Q.; Zhang, F.; Gao, X.; Han, R. Accurate Prediction of Protein Structural Flexibility by Deep Learning Integrating Intricate Atomic Structures and Cryo-EM Density Information. Nat Commun 2024, 15 (1), 5538. ![10.1042/ebc20230082](https://doi.org/10.1042/ebc20230082)

# Human malate dehydrogenase 1 (MDH1)
# P40925
# T193D

## Description
Malate dehydrogenase (MDH) is an essential enzyme that plays key roles in aerobic respiration and metabolic homeostasis in nearly all forms of life. MDH catalyzes the reversible conversion of malate to oxaloacetate, reducing NAD⁺ to NADH, as part of the tricarboxylic acid (TCA) cycle that operates in the mitochondria of eukaryotic cells.1 In humans, the cytosolic isoform MDH1 (Human Malate Dehydrogenase I) is necessary for maintaining redox balance, lipid synthesis, and glutamine metabolism.2 MDH1 is also a critical component of the malate-aspartate shuttle (MAS), a system that is essential for intracellular redox homeostasis of NAD(H). Since NAD(H) cannot cross through the mitochondrial inner membrane, the MAS moves reducing equivalents between the cytosol and mitochondria, helping maintain redox balance, which is crucial for cell growth and division.3 MDH1 also is expressed at different levels across tissues, with the highest abundance in cardiac and skeletal muscle and intermediate levels in organs such as the liver, kidney and brain, reflecting its role in supporting tissue metabolic needs.4 When MDH1 is out of balance, the consequences can be very detrimental. The overexpression of MDH1 is observed with cancers such as breast, prostate, and pancreatic ductal adenocarcinoma.2 This can occur because the cells are now rapidly dividing, which increases metabolic and redox demands. On the flip side, loss of MDH1 activity has been shown to be linked to metabolic disorders and early onset neurological problems.3 These examples demonstrate the importance of MDH1’s normal physiology and maintenance. In this project, there is a focus on a variant of MDH1 (hMDH1V3, T193), which aligns with T192 in Intellifold and Mol* predictions, to explore how site-specific modifications may affect enzyme structure and function. 


1.Unmodified site where THR192 is located. THR192 is associated with having three hydrogen bonds with Asp 195. 
![Unmodified site where THR192 is located](images/Unmodified_weak_interaction.png)

2.Modified site where TPO192 is located. This modification results in the addition of more electronegativity in the environment. Due to this there is an addition of two hydrogen bonds with Lys 84. 
![Modified site where TPO192 is located](images/Modified_weak_interaction.png)

3.Mimic variant site where T192D is located. The modification expresses the reduction of weak interaction. T192D is capable of one hydrogen bond with Asp 195. 
![Mimic variant site where T192D is located. The modification expresses the reduction of weak interaction. T192D is capable of one hydrogen bond with Asp 195. ](images/Mimic_weak_interaction.png)


## Effect of the sequence variant and PTM on MDH dynamics


1. Structural alignment of unmodified, PTM modified, and mimic variant of MDH1
![Structural alignment of unmodified, PTM modified, and mimic variant of MDH1](images/aligned_full_structure/.png)

2. Structural alignment highlighting modification sites across unmodified, PTM modified, and mimic of MDH1
![Structural alignment highlighting modification sites across unmodified, PTM modified, and mimic of MDH1](images/aligned_structure_modification_site.png)

3. Annotated RMSF plot highlighting differences at the modification site of the unmodified and variant structures
![Annotated RMSF plot highlighting differences at the modification site of the unmodified and variant structures](images/RMSF_plot.png)

4. Comparison of average pKa values for unmodified and mimic MDH1 variants
![Comparison of average pKa values for unmodified and mimic MDH1 variants](images/RMSF_plot.png)


In the PTM modified model, the addition of the negatively charged phosphate group changes the electrostatic environment of the loop. Similar to the unmodified Thr 192, which participates in several stabilizing hydrogen bonds with Asp 195, the phosphorylated model forms a more extensive hydrogen bonding network. In addition to retaining the bonds with Asp 195, the negative charge from the phosphate creates a new interaction with Lys 84, a positively charged amino acid. This newly formed electrostatic interaction suggests that the loop is now a part of a more stabilized formation which can reduce flexibility needed for proper function. The addition of the negative charges from the phosphate group not only impacts the loop but the active site. In the unmodified model, the active site is shown to have four hydrogen bonds, two between His 205 and Asp 177 and two between His 205 and Arg 116. The PTM model shows the loss of hydrogen bonds between His 205 and Arg 116. This reduction in hydrogen bonding at His 205 may impact the ability to facilitate proton transfer during malate oxidation/oxaloacetate reduction. In contrast, the mimic fails to produce enough hydrogen bonds in the modification site. The aspartate side chain, while negatively charged, is shorter and unable to produce as many bonds as PTM and the unmodified structure. Due to this, only one hydrogen bond is maintained with Asp 195. This suggests that the mimic does not stabilize the loop in the same way as phosphorylation, giving the reverse effect of leaving the loop more flexible. The mimic had a similar impact as the PTM regarding the active site. His 205 only showed two hydrogen bonds with Arg 177. Due to this, the mimic would likely share similar effects as the PTM.These structural differences may influence MDH1 function within broader metabolic pathways. MDH1 is essential in processes such as MAS. If T192 decreases catalytic activity and remodels active site geometry, it could impair the enzyme’s ability to regenerate cytosolic NAD⁺, thereby reducing MAS efficiency.  


## Comparison of the mimic and the authentic PTM

6. Comparison of mimic and PTM modified enzyme’s secondary structure
![Comparison of the mimic and PTM modified enzyme’s secondary structure](images/Mimic_and_modified_secondary_structure.png)

The comparison of the PTM modified model and the variant shows that the mimic only partially reflects the behavior of the true PTM. Although each of the alterations introduces a new negative charge, there are still many key differences shown by their structural effects, weak interaction, and predicted dynamic outputs. Overall, the mimic captures the presence of the negative charge of the phosphorylation though fails to reproduce the same structural size and stabilizing interaction of the PTM. Thus, the mimic is not the best approximation of the PTM and does not fully represent its impact at Thr 192.




### Colab notebook links

Mimic_NMA_MDanalysis.ipynb



Unmodified_NMA_MDanalysis.ipynb



## Authors

Olivia Long 

## Deposition Date
12/06/2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Wolyniak, M. J.; Frazier, R. H.; Gemborys , P. K.; Loehr, H. E. Malate Dehydrogenase: A Story of Diverse Evolutionary Radiation. Essays in Biochemistry 2024. https://doi.org/10.1042/ebc20230076. ![DOI](https://doi.org/10.1042/ebc20230076)

* Parente, Amy D.; Bolland, Danielle E.; Huisinga, Kathryn L.; Provost, Joseph J. Physiology of Malate Dehydrogenase and How Dysregulation Leads to Disease. Essays in Biochemistry 2024, 68 (2). https://doi.org/10.1042/ebc20230085. ![DOI](https://doi.org/10.1042/ebc20230085)

* Broeks, M. H.; Shamseldin, H. E.; Alhashem, A.; Hashem, M.; Abdulwahab, F.; Alshedi, T.; Alobaid, I.; Zwartkruis, F.; Westland, D.; Fuchs, S.; Verhoeven-Duif, N. M.; Jans, J. J. M.; Alkuraya, F. S. MDH1 Deficiency Is a Metabolic Disorder of the Malate-Aspartate Shuttle Associated with Early Onset Severe Encephalopathy. Human Genetics 2019, 138 (11-12), 1247–1257. https://doi.org/10.1007/s00439-019-02063-z. ![DOI](https://doi.org/10.1007/s00439-019-02063-z)

* Lo, A. S.-Y.; Liew, C.-T.; Ngai, S.-M.; Tsui, S. K.-W.; Fung, K.-P.; Lee, C.-Y.; Waye, M. M.-Y. Developmental Regulation and Cellular Distribution of Human Cytosolic Malate Dehydrogenase (MDH1). Journal of Cellular Biochemistry 2005, 94 (4), 763–773. https://doi.org/10.1002/jcb.20343. 
![DOI](https://doi.org/10.1002/jcb.20343)


# Human MDH2
# P40926
# T211D


## Description

The human MDH2 gene encodes mitochondrial malate dehydrogenase 2, an enzyme dependent on NAD+ to catalyze the reversible oxidation of L-malate to oxaloacetate within the citric acid cycle. This process generates NADH for oxidative phosphorylation which is essential for maintaining the citric acid cycle, supporting ATP production, and redox balance (Ait-El-Mkadem et al., 2017). Along with its metabolic role, MDH2 functions in the malate-aspartate shuttle, which transfers energy from cytosolic NADH into the mitochondria to be used efficiently, linking glycolysis to respiration (Abbrescia et at., 2012). Together, the role of MDH2 in the citric acid cycle and the malate-aspartate shuttle, keeps an individual’s energy levels stable and metabolism running smoothly.
Beyond these functions, there has been recent evidence uncovering non-classical roles for MDH2 in human physiology and disease. For example, MDH2 physically interacts with glutathione peroxidase 4 (GPX4) in cancer cells, helping protect the cancer cells from ferroptosis- a type of cell death caused by its loss of balance in iron and fat oxidation (Yu et al., 2024). MDH2 has also been linked to chemoresistance in prostate cancer, where its overexpression modifies a process called JNK signaling and affects mitochondrial metabolism (Liu et al., 2013). This JNK pathway in cells controls stress response, cell growth, and sometimes cell death. These findings support the idea that MDH2 doesn’t just help make energy, it helps control the cell’s redox reactions and affects how and when cells die.  Because of this, MDH2 plays an important role in how cells adapt their metabolism and how cancer can grow or survive.
Scientists have studied the proteins that interact with MDH2 and found that MDH2 connects with other proteins and even some RNA molecules, which is unusual for a metabolic enzyme. Normally, MDH2 binds to NAD+ as a cofactor when converting malate to oxaloacetate in the mitochondria but it’s been found to also bind to RNA molecules that aren’t in the mitochondria (Noble et al., 2024). This suggests a moonlighting function, or side job, in the RNA metabolism or stress response that occurs outside of the mitochondria. This highlights the enzyme’s versatility making it capable of playing an essential role in both the mitochondrial matrix and cytosol under certain stress or signaling conditions.


1. image of the unmodified site
![alt text](images/Molstar_MDH2.png)

2. image of modification site
![alt text](images/Molstar_MDH2Modified.png)


## Effect of the sequence variant and PTM on MDH dynamics

Part 3 from the Project 4 report

1. ![alt text](images/aligned_pdb_files.png)

2. ![alt text](images/Aligned_SITE_pdb_file.png)

Both the T235→TPO modification and the T211→D sequence variant alter MDH2 dynamics by disrupting the stability of the helix–loop region adjacent to the active site. Phosphorylation introduces a highly charged phosphate group that reorganizes local hydrogen-bonding networks and shifts the loop toward nearby basic residues, producing increased but structured flexibility around the catalytic pocket. In contrast, the T→D mimic removes native stabilizing interactions without creating new ones, leading to greater, less controlled mobility in the same region.

3. Annotated RMSF plot showing differences between the simulations
![alt text](images/RMSF_Comparisons.png)
RMSF analysis shows that both modifications increase flexibility near the active-site loop compared to the unmodified enzyme, supporting the prediction that each variant disrupts the conformational transitions required for efficient substrate binding and catalysis.

4.![alt text](images/pKa_Comparison.png)
The pKa results show that the variant and PTM change the charge environment around the active-site loop in different ways. The T→D mimic has a low pKa (~4.4), meaning it stays negatively charged under normal conditions. The unmodified and phosphorylated versions have much higher pKa values (~14–15), but phosphorylation lowers the value slightly, showing that the phosphate changes the local electrostatics more than the mimic does. This shift likely affects nearby catalytic residues and may influence how well the enzyme stabilizes its substrate.

5. If needed, show ligand bound images and how modification affects substrate binding

Description of the data and changes


## Comparison of the mimic and the authentic PTM
6. ![alt text](images/Mimic_and_Original_Superimposed.png)

The T→D mimic only partly matches what phosphorylation actually does to MDH2. The phosphate group is bigger and carries more negative charge, allowing it to form new interactions that the mimic cannot. This gives the phosphorylated enzyme a more organized but altered loop structure, while the mimic mostly makes the loop less stable. Both cause changes, but the phosphate has a stronger and more specific effect, while the mimic is a rough approximation that doesn’t fully copy the real PTM.

Part 4 from the Project 4 report outline
include images as needed


### Colab notebook links

Provide file names of completed colab notebooks



## Authors

Glaury Tavarez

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

* Citation1 ![https://doi.org/10.1016/j.abb.2011.12.021]
Abbrescia, D. I., La Piana, G., & Lofrumento, N. E. (2012). Malate-aspartate shuttle and exogenous 
NADH/cytochrome c electron transport pathway as two independent cytosolic reducing equivalent transfer systems. Archives of Biochemistry and Biophysics, 518(2), 157–163. 

* Citation3 ![https://doi.org/10.1016/j.ajhg.2016.11.014]
Ait-El-Mkadem, S., Dayem-Quere, M., Gusic, M., Chaussenot, A., Bannwarth, S., François, B., Genin, E. 
C., Fragaki, K., Volker-Touw, C. L. M., Vasnier, C., Serre, V., van Gassen, K. L. I., Lespinasse, F., Richter, S., Eisenhofer, G., Rouzier, C., Mochel, F., De Saint-Martin, A., Abi Warde, M.-T., & de Sain-van der Velde, M. G. M. (2017). Mutations in MDH2, encoding a krebs cycle enzyme, cause early-onset severe encephalopathy. American Journal of Human Genetics, 100(1), 151–159. https://doi.org/10.1016/j.ajhg.2016.11.014

* Citation4 ![https://doi.org/10.1093/jnci/djv053]
Cascón, A., Iñaki Comino-Méndez, María Currás-Freixes, Aguirre, Contreras, L., Richter, S., Mirko 
Peitzsch, Mancikova, V., Lucía Inglada-Pérez, Andrés Pérez-Barrios, Calatayud, M., Sharona Azriel, Villar-Vicente, R., Aller, J., Setién, F., Moran, S., Garcia, J. F., Río-Machín, A., Rocío Letón, & Álvaro Gómez-Graña. (2015). Whole-Exome sequencing identifies MDH2 as a new familial paraganglioma gene. JNCI: Journal of the National Cancer Institute, 107(5). https://doi.org/10.1093/jnci/djv053


* Citation5 ![https://doi.org/10.1002/pros.22650]
Liu, Q., Harvey, C. T., Geng, H., Xue, C., Chen, V., Beer, T. M., & Qian, D. Z. (2013). Malate 
dehydrogenase 2 confers docetaxel resistance via regulations of JNK signaling and oxidative metabolism. The Prostate, 73(10), 1028–1037. https://doi.org/10.1002/pros.22650


* Citation6 ![ https://doi.org/10.1261/rna.079925.123]
Noble, M., Chatterjee, A., Thileepan Sekaran, Schwarzl, T., & Hentze, M. W. (2024). Cytosolic RNA 
binding of the mitochondrial TCA cycle enzyme malate dehydrogenase (MDH2). RNA, 30(7), rna.079925.123–rna.079925.123. https://doi.org/10.1261/rna.079925.123



* Citation7 ![https://doi.org/10.3390/ijms252111604]
Yu, W., Li, Y., Gao, C., Li, D., Chen, L., Dai, B., Yang, H., Han, L., Deng, Q., & Bian, X. (2024). MDH2 
Promotes Hepatocellular Carcinoma Growth Through Ferroptosis Evasion via Stabilizing GPX4. International Journal of Molecular Sciences, 25(21), 11604. https://doi.org/10.3390/ijms252111604
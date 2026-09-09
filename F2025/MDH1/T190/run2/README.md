# Human MDH1
# P40925 
# Phosphorylation of D190 (T190 in structure)


## Description

# Malate dehydrogenase is a protein that is essential to aerobic metabolism in the human body. The active site is Histidine 187, where a ligand called malate can be oxidated to form oxaloacetate; a necessary intermediate of the Kreb’s cycle. This section of interaction with malate is a loop with various amino acids that stabilize it and have interactions with one another. When malate binds to the protein, the loop completely closes [^1]. The oxidation of malate is most favorable at high pH values, although the equilibrium of the reaction favors oxaloacetate reduction. Malate dehydrogenase, which is present in many living organisms, such as plants, bacteria, fungi, and animals. This research is based on malate dehydrogenase in the human body. In addition to conversion of malate into oxaloacetate, NAD+ is reduced into NADH, which is essential for the electron transport chain [^1]. Overall, malate dehydrogenase is extremely important for energy production in the body, as the Kreb’s cycle and the electron transport chain are some of the highest yielding ATP systems that the body can use. 

1. Image of the unmodified site (T190)
![alt text](images/unmodifiedsite.png)

2. Image of modification site (D190)
![alt text](images/modifiedsite.png)

The variant protein shares the bond Ser 188 with the original but differs in that it has a bond with Thr 316, which is not present in the original. The RMSD for the superposition of these models was 0.92, indicating high levels of similarity.


## Effect of the sequence variant and PTM on MDH dynamics

1. Image of aligned PDB files (no solvent)
![alt text](images/alignedpdb.png)

The superposition of the unmodified, variant, modified proteins reveal that there are no major changes to the tertiary structure. The RMSD values of their superposition was 1.53 for the variant and 1.55 for the PTM, indicating that the models are similar, but there are some differences present.

2. Image of the site with the aligned PDB files (no solvent)
![alt text](images/alignedpdbsite.png)

Upon closer observation, the location of the ligand malate shifts slightly in the variant and modified from its original location in the unmodified.

3. RMSF Plot for Variant
![alt text](images/rmsfmodified.png)

4. RMSF Plot for Unmodified
![alt text](images/rmsforiginal.png)

In the RMSF plots, the areas of flexibility (peaks) differ between the variant and the modified. The areas of rigidity (valleys), however, remain the same in both proteins.

5. pKa Plot of Active Site (His 187) in the Variant and the Unmodified
![alt text](images/mimicpka.png)
The pKa of the active site in the variant is significantly lower than that of the unmodified, possibly causing changes in functionality.


## Comparison of the Variant and the Authentic PTM

1. Superposition of Variant (Pink) and PTM (Green)
![alt text](images/mimicvsmodified.png)

The RMSD value for the superposition of the variant and PTM models was 0.15, indicating that the two are highly similar.


### Colab notebook links

[Mimic Protein Flexibility and pKa Analysis](https://colab.research.google.com/drive/1gCR1jcdwanIGQLPVKeC6BzyMXhWioH1H?usp=sharing)

[Mimic and Malate Bonding](https://colab.research.google.com/drive/1gzqVuotOQJLaKUcu0DoQ__YYXhmglfBR?usp=sharing)

[Modified and Malate Bonding](https://colab.research.google.com/drive/1gzqVuotOQJLaKUcu0DoQ__YYXhmglfBR?usp=sharing)


## Miriana Lewandowski

## 12/5/2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* 1. De Lorenzo, L.; Stack, T. M. M.; Fox, K. M.; Walstrom, K. M. Catalytic Mechanism and Kinetics of Malate Dehydrogenase. Essays in Biochemistry 2024, 68 (2), 73–82. https://doi.org/10.1042/EBC20230086.  ![10.1042/EBC20230086](https://doi.org/10.1042/EBC20230086)

* 2. Takahashi-Íñiguez, T.; Aburto-Rodríguez, N.; Vilchis-González, A. L.; Flores, M. E. Function, Kinetic Properties, Crystallization, and Regulation of Microbial Malate Dehydrogenase. J. Zhejiang Univ. Sci. B 2016, 17 (4), 247–261. https://doi.org/10.1631/jzus.B1500219.  ![10.1631/jzus.B1500219](https://doi.org/10.1631/jzus.B1500219)

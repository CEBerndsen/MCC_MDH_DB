# Human malate dehydrogenase MDH2
# Uniprot ID: P40926
# Variation: phosphorylation of T49


## Description

Malate dehydrogenase catalyzes the oxidation of malate to oxaloacetate by using NAD+ and NADH as its cofactor (Bernstein and Everse, 1978). This process is reversible and is a key component of the tricarboxylic acid (TCA) cycle and is classified as an oxidoreductase. This enzyme is composed of either a dimer or a tetramer depending on its location and the organism it is in. The optimal pH for oxaloacetate conversion is 7.6 while the optimal pH for malate conversion is 9.6. (Goward, 1883-1888). It creates a high source of energy for the electron transport chain that makes ATP. There are many different forms of malate dehydrogenase across all domains of life, but in humans specifically, there are two common forms. These are the cytosolic form, MDH1, and the mitochondrial form, MDH2. MDH2 functions as a malate-aspartate shuttle, transferring the NADH into the mitochondria and creating a balance of the energy metabolism. These two isoforms are seen to share only 20% sequence identity while still being structurally similar (Wolyniak et al., 2024). 
In these structures, most of the conformational differences arise from the quaternary structure and the active site (Berndsen and Bell, 2024). During the malate conversion, a conformational change happens on the binding of the substrate, where a loop flips to block the active site from the solvent. This causes other residues in the active site to be brought closer to the substrate and the malate complex is stabilized due to hydrogen bonding. After the complex is stabilized, a proton transfer from NADH is made. (Goward, 1883-1888)


1. Alignment of MDH2 (yellow), MDH2 with pT49 (blue), and T49D (pink).
![Alignment of MDH2 (yellow), MDH2 with pT49 (blue), and T49D (pink).](images/Superimpose_ALL.png)

2. Modification site alignment within MDH2
![Modification site, residue 49, of MDH2, MDH2 with pT49, and MDH2 with T49D.](images/MDH2_modification_site.png)


## Effect of the sequence variant and PTM on MDH dynamics

The changes made in both the PTM and mimic variant models do not directly affect the substrate binding or active site residues of MDH2. Each of the different models have slightly different local contacts in regards to the modification site. The unmodified site, T49, had hydrogen bonds with Lys-21 and Ile-47. Lys-21 has two contact points to T49. This model has the least amount of different amino acid interactions which is characteristic to the flexible loop it makes up. The mimic modification site had three hydrogen bonds with Lys-21, Ile-47 and Asn-22. Changing Thr to Asp in the mimic model results in a negative charge which is responsible for the modification sites additional contact with Asn-22. The phosphorylated modification site had quite a lot of hydrogen bonds including Lys-21, Ile-47, Asn-22, and Ser-23. The addition of phosphate in the loop of the N-terminal domain likely influences the loop conformation, resulting in slight changes in its orientation.
	The differences in these sites can result in subtle changes in the residues that interact with NAD, including its ribose and phosphate groups. The high number of interactions that result from the phosphate group gives the loop more rigidity. The bond between Ser-23 and one of the phosphate oxygen atoms is notable due to it being the only unique interaction between the three models. With an increase in rigidity, it is likely that the affinity for NAD would be decreased. The mimic model indicates similar results, but with a higher chance of the change being less prominent. The reason for this is that Asp cannot produce as many interactions as phosphate can. On a broader metabolic scale, these modifications could lead to a decrease in production of oxaloacetate and NADH thus making the process less efficient. 


1. Interactions of the modification site, T49, in the unmodified MDH2 model.
![alt text](images/Unmodified_interactions.png)

2. Interactions of the modification site, phosphorylated T49, in the PTM MDH2 model.
![alt text](images/PTM_interactions.png)

3. Interactions of the modification site, T49D, in the mimic MDH2 model.
![alt text](images/Mimic_interactions.png)

4. AMDH2 Mimic RMSF plot for residues.
![alt text](images/MDH2_MIMIC_rmsf_plot.png)

5. MDH2 PTM RMSF plot for residues.
![alt text](images/MDH2_MODIFIED_rmsf_plot.png)

6. Histidine 176, active site, pKa values per frame of mimic, modified and unmodified (OG) models.
![alt text](images/MDH2_combined_His176pKa_plot.png)



## Comparison of the mimic and the authentic PTM

The pKa data of His 176, the active site of MDH2, for all three models shows that the mimic pKa is around 3.5 which is a lot lower than both the PTM and unmodified models. The PTM data is closer to the correct physiological value of histidine. The low pKa of the mimic model indicates a decrease of catalytic ability. Although the RMSF and fluctuation plots of the mimic and PTM are generally similar, both introducing a negative charge at residue 49, there are some significant differences. There is a slightly greater dip in RMSF around residue 49 from the PTM model than the mimic model, likely due to the addition of a Ser-23 contact the PTM model possesses. This further indicates the likelihood of it having increased rigidity. Between the two fluctuation plots, the mimic plot shows a higher RMSF value at around the 200 position than the PTM plot does. This suggests that the mimic modification increases global destabilization while the PTM increases local changes. Between the two, the mimic modification is more likely to impair the function of the model. So, the mimic modification of MDH2 does not function well enough to be a good alternative to phosphorylation.

1. MDH2 mimic fluctuation plot for amino acids.
![alt text](images/MDH2_MIMIC_fluctuation_plot.png)

2. MDH2 PTM fluctuation plot for amino acids.
![alt text](images/MDH2_MODIFIED_fluctuation_plot.png)


### Colab notebook links

https://colab.research.google.com/drive/1EBKMkywu3G2bABRAx7H4o0VHsya2ui4C?usp=drive_open



## Authors

Olivia Shifflett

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

Wolyniak, M. J.; Frazier, R. H.; Gemborys, P. K.; Loehr, H. E. Malate Dehydrogenase: A Story of Diverse Evolutionary Radiation. Essays Biochem 2024, 68 (2), 213–220. https://doi.org/10.1042/EBC20230076. 

Goward, C. R.; Nicholls, D. J. Malate Dehydrogenase: A Model for Structure, Evolution, and Catalysis. Protein Science 1994, 3 (10), 1883–1888. https://doi.org/10.1002/pro.5560031027. 

Christopher E. Berndsen, Jessica K. Bell; The structural biology and dynamics of malate dehydrogenases. Essays Biochem 3 October 2024; 68 (2): 57–72. doi: https://doi.org/10.1042/EBC20230082.

Bernstein, L. H.; Everse, J. Studies on the Mechanism of the Malate Dehydrogenase Reaction. Journal of Biological Chemistry 1978, 253 (24), 8702–8707. https://doi.org/10.1016/S0021-9258(17)34234-5.

Google Colab. https://colab.research.google.com/drive/1Suri-HA7MCkNJzI-rIaCLGQiyHUeSUbe?usp=sharing (accessed 2025-10-30).

https://server.intfold.com/ (accessed 2025-11-20).

Sehnal, D.; Bittrich, S.; Deshpande, M.; Svobodová, R.; Berka, K.; Bazgier, V.; Velankar, S.; Burley, S. K.; Koča, J.; Rose, A. S. Mol* Viewer: Modern Web App for 3D Visualization and Analysis of Large Biomolecular Structures. Nucleic Acids Research 2021, 49 (W1), W431–W437. https://doi.org/10.1093/nar/gkab314.

## Human MDH1
## Uniprot number: P40925
## Variation: Phospohorylation of S261 (Structure Position S242)


## Description
Malate dehydrogenase (MDH) is a ubiquitous enzyme involved in cellular respiration and metabolism, catalyzing the reversible oxidation of malate to oxaloacetate with NAD+/NADH serving as a cofactor.1 In humans, there are two isoforms: MDH1in the cytosol and MDH2 in mitochondria. Despite sharing 26 percent sequence identity, the two enzymes maintain a strong tertiary structure.2 MDH2 is a key component in the citric acid cycle, converting malate to oxaloacetate during the final step to complete the cycle.4 It also helps regenerate NADH for oxidative phosphorylation. On the other hand, MDH1is important in the malate-aspartate shuttle, which transports electrons from cytosolic NADH into the mitochondria to be used in oxidative phosphorylation.4 MDH1 also plays a role in the regeneration of NAD+ from NADH in the cytosol, which is necessary for glycolysis.  This integration between the two enzymes allows them to cooperate in maintaining the cell’s NAD+/NADH ratio, which is crucial for sustaining glycolysis, aerobic respiration, and overall redox balance.1 Other metabolic pathways in which MDH is actively involved are gluconeogenesis, lipid synthesis, and glutamine metabolism.3 Through this combination of structural conservation, enzymatic specific roles, and cooperative redox maintenance, MDH1 and MDH2 function as metabolic bridges in humans, linking the cytosol and mitochondrial organelles. Recent studies in bioinformatics have shown that MDH1 has been modified at a lot of different positions by post-translational modifications such as phosphorylation, acetylation, and methylation.3 These modifications can change the protein structure, enzyme activity, and its interaction with other molecules. In this project, the phosphorylation site at SER242 is examined to evaluate how modifying this residue influences the structure of MDH in both the modified and mimic variants.


## Part 1 from Project 4 report outline (with citations as appropriate)
There are no publications or uniprot annotations that describe the post-translational modification at SER242 position in human MDH1, so its role has not been experimentally defined. In the modified model, SEP 242 (modified site) is found in an α helix surrounded by SER241 and ALA243, hydrogen-bonded to ARG162 (Figure 1). In the variant model, ASP242 (site) is found in an α helix next to SER241 and ALA243, while being hydrogen-bonded to ARG162, SER245, and ALA246 (Figure 3). In the unmodified model, SER242 (unmodified site) is surrounded by the same structures that surrounded the sites in the modified and mimic models, SER241 and ALA243, in an α helix (Figure 5). Looking at the active site, HIS187, the interactions differ between the models. In the modified model, HIS187 has a cation-pi interaction and 1 hydrogen bond with ARG98, and 2 hydrogen bonds with ASP159 (Figure 2). In the mimic and unmodified model, HIS187 only has two hydrogen bonds with ASP 159, showing the same interactions (Figures 3,4). All models are in close proximity to HIS187, which can affect enzyme activity and alter pKa values. All model sites are located on the outside of the structure, away from the dimer interface, which means that it is unlikely to affect the stability of the dimer or the folding of the protein. 


1. image of the unmodified site
![alt text](images/Unmodified.png)
Unmodified structure from Intellifold depicting SER242 within an alpha helix and no hydrogen bonds

2. image of modification site
![alt text](images/Modified.png)
 Modified structure depicting SEP 242 in an alpha helix with 4 hydrogen bonds to ARG162.


3. image of mimic site
![alt text](images/Mimic.png)
Mimic structure depicting ASP242 3 hydrogen bonds with ARG162, SER245, and ALA246.






## Effect of the sequence variant and PTM on MDH dynamics
All structures are found to be very similar to each other, with the mimic and unmodified model being the most similar because the Ser→Asp substitution introduces only a small change in size and charge, preserving the backbone geometry far more closely than the bulkier phosphate group.6 When superimposed together, the RMSD value was 0.18; with this very low value, it supports that they are structurally very similar (Figure 8). The modified and unmodified models were also similar, with an RMSD value of 0.51 (Figure 7). It is slightly higher than the mimic model because the addition of the full phosphate group introduces greater steric bulk and a stronger negative charge, causing small local shifts in the surrounding loop region.6 In the modified model, a new cation–pi interaction forms between HIS187 and Arg98 (Figure 2). This added interaction can restrict the mobility of His187 and subtly alter its orientation, which is critical for positioning the substrate and stabilizing intermediates during catalysis.2 The positive charge of Arg98 interacting with the aromatic ring of HIS187can also influence HIS187 protonation state and shift the geometry of the active-site pocket, collectively contributing to altered catalytic behavior compared to the unmodified enzyme. This structural change alters the biochemical pathway by reducing MDH1's catalytic efficiency, which slows the malate aspartate shuttle and limits systolic NAD+ regeneration.4 As HIS187 becomes restricted by the new cation–pi interaction, the enzyme’s ability to process malate decreases, leading to downstream effects such as poorer glycolysis, reduced mitochondrial NADH supply, and decreased ATP production due to lower flux through the TCA cycle.5


## Part 3 from the Project 4 report

1. Image of aligned PDB files (no solvent)
![alt text](images/Unmodified_mimic_compare.png)
 Unmodified and the mimic structure superimposed on Mol* with RMSD 0.18.


2. Image of the site with the aligned PDB files (no solvent)
![alt text](images/Unmodified_modified_compare.png)
Unmodified and modified structure superimposed on Mol* with RMSD 0.51.


3. Annotated RMSF plot showing differences between the simulations
![alt text](images/RMSF_compare.png)
RMSF plot from Colab of project 2 (left), RMSF plot from Colab of project 4 (right)
4. Annotated plots of pKa for the key amino acids
![alt text](images/pKa_plot.png)
 pKa Vs. Time plot for active site (HIS187)


In the RMSF plot taken from Project 2, the results found residues 100 and 440 to be the most dynamic in the unmodified structure (Figure 10). These dynamic regions are likely loops or terminal ends that help the protein bind to other molecules. In the RMSF plot taken from Project 4, the results found residues 200 and 550 to be the most dynamic in the mimic structure (Figure 10). The RMSF score also increased at the active site HIS187 from 1.7 in the unmodified model to 2.5 in the mimic model, indicating a greater flexibility at this catalytic position (Figure 10).  Active-site flexibility influences substrate binding and catalytic efficiency.¹ The RMSF score increased at the variant site 242 from 1.8 in the unmodified model to 2.1 in the mimic model, showing a very minimal change in structure (Figure 10). The serine to aspartate substitution only produced a minor increase in local flexibility and largely preserves the native dynamics of this surface loop. Using the PKa of HIS187, it shows a 6.83 (Table 1). When comparing this to the pH of 7, HIS187 is found to be deprotonated since the pKa is lower than the neutral pH. The same findings were discovered in Project 3, with the pKa of HIS187 being 6.06, slightly lower than the mimic model pKa. These results do not indicate a major chemical change, as HIS187 remains in its deprotonated state at physiological pH over time (Figure 11). Since both pKa values lie very close to pH 7, HIS187 would still fluctuate between protonated and neutral forms. 




## Part 4 from the Project 4 report outline
include images as needed
![alt text](images/Mimic_Modified_compare.png)
 Modified and mimic structure superimposed on Mol* with RMSD 0.55.

## Comparison of the mimic and the authentic PTM
After superimposing the mimic and modified structures together, they are also very similar to each other, with an RMSD value of 0.55 (Figure 9). This is a very low value, indicating that the backbones of both structures align very similarly, but the weak interaction in the modified and active sites within these structures was altered. As mentioned before in the comparison between the modified and unmodified model, the modified model introduced a new cation-pi bond and a hydrogen bond with ARG98, which can restrict its orientation in the active site. The mimic structure does not possess these bonds in the active site; it only has 2 hydrogen bonds connected to ASP159, which the modified structure also has (Figure 4). At the modified site, both structures possess bonds to ARG162. SEP242 has 4 hydrogen bonds with ARG162 in the modified structure, creating a strong electrostatic clamp, and in the mimic structure, ASP242 has 1 hydrogen bond with ARG162, SER245, and ALA246 (Figures 2,4). These changes indicate that modification at the site 242S reorganizes local bonding patterns more substantially than the Serine to Aspartate substitution, explaining why there is a larger effect on the enzyme activity in the modified structure.6 The proximity of the RMSF values and pKa values found in the mimic simulation remains closer to the unmodified model, the mimic variant is predicted to have only minor effects on MDH1 catalytic efficiency further supporting that there isn’t much change in enzymatic activity, in the mimic structure, only a minor increase in local flexibility.



### Colab notebook links
https://jmuedu-my.sharepoint.com/:f:/r/personal/berndsce_jmu_edu/Documents/Work/Teaching/CHEM361/F2025/project_work/PROJECT%204/Abdurazzokov_J/data/NMA%20colab/Colab%201?csf=1&web=1&e=jPYGZz
https://jmuedu-my.sharepoint.com/:f:/r/personal/berndsce_jmu_edu/Documents/Work/Teaching/CHEM361/F2025/project_work/PROJECT%204/Abdurazzokov_J/data/NMA%20colab/Colab%202?csf=1&web=1&e=ruFnZl

Provide file names of completed colab notebooks

Colab 1
Colab 2

## Authors

Javokhir Abdurazzokov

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

* Christopher E. Berndsen, Jessica K. Bell; The structural biology and dynamics of malate dehydrogenases. Essays Biochem 3 October 2024; 68 (2): 57–72. ![Essays in Biochem](https://doi.org/10.1042/EBC20230082)

* Goward, C. R.; Nicholls, D. J. Malate Dehydrogenase: A Model for Structure, Evolution, and Catalysis. Protein Sci. 1994, 3 (10), 1883–1888. ![10.1002/pro.5560031015](https://pubmed.ncbi.nlm.nih.gov/7849603/)

* iPTMnet: An Integrated Resource for Protein Post-Translational Modification Network Discovery. University of Delaware.  ![iPTmnet](https://research.bioinformatics.udel.edu/iptmnet/entry/P40925/?utm_source=chatgpt.com)

* Lisa M. Baird, Christopher E. Berndsen, Jonathan D. Monroe; Malate dehydrogenase in plants: evolution, structure, and a myriad of functions. Essays Biochem 3 October 2024; 68 (2): 221–233.  ![Portland Press](https://doi.org/10.1042/EBC20230089)

* Minárik, P.; Tomásková, N.; Kollárová, M.; Antalík, M. Malate Dehydrogenases—Structure and Function. Gen. Physiol. Biophys. 2002, 21 (3), 257–265. ![ 10.1023/A:1021873617811](https://pubmed.ncbi.nlm.nih.gov/12537350/)

* Nishi, H.; Shaytan, A.; Panchenko, A. R. Physicochemical Mechanisms of Protein Regulation by Phosphorylation. Front. Genet. 2014, 5, 270 ![10.3389/fgene.2014.00270](https://www.frontiersin.org/journals/genetics/articles/10.3389/fgene.2014.00270/full)
# Homo sapiens MDH1
# P40925
# phosphorylation of T156


## Description

# Malate dehydrogenase enzymes are found in the cytosol and the mitochondrial matrix of human cells. This enzyme is a homodimer that facilitates the conversion of oxaloacetate to malate in both directions in the presence of NADH/NAD+.1 Specific amino acids in the protein make up the active site as they stabilize surrounding amino acids, participate in proton transfer, or bind the substrate/cofactor during the reaction. There are two isozymes of malate dehydrogenase, MDH1 found in the cytosol and MDH2 found in the intermembrane space of the mitochondria. The conversion of oxaloacetate to malate by MDH1 allows it to cross the mitochondrial membrane via the malate aspartate shuttle. Malate is then converted back to oxaloacetate by MDH2 and regenerates NADH which is used in the electron transport chain to generate ATP.2 Certain mutations or post-translational modifications could inhibit enzymatic function or affect the ability to regulate metabolic functions. While research about known variants is minimal, an article from the National Library of Medicine talks about two patients with a harmful variant of MDH. The variant affected amino acids that bind NAD+. The physiological result of this variant led to global developmental delay, epilepsy, and progressive microcephaly.3 Level of gene expression of MDH1 is an interesting topic, but it has not been effectively researched. However, a research article from Frontiers in Immunology says that MDH1 expression levels that are elevated could be a sign of malignancy, more specifically, cancer. This is because cancer cells demand a higher rate of glycolysis, so MDH1 activity must increase to keep up with the anabolic demands.4 When researching enzymes that are crucial to important bodily processes, like MDH, understanding the effects of specific post-translational modifications and mutations can be very impactful in the field of enzymology. This outline will focus on the predicted effects of phosphorylating the threonine at the 156th residue in MDH1. Scientific research on the phosphorylation of T156, or aspartic acid acting as a phosphomimic of this PTM has not been previously described. 

1. image of the unmodified site
![Original MDH1 sequence](images/Unmod_Site.png)

2. image of modification site
![T156 phosphorylated to TPO156](images/Mod_Site.png)


## Effect of the sequence variant and PTM on MDH dynamics

The change in dynamics was identified by analyzing differences in the RMSF plots from each structure. The majority of the data on each graph was roughly the same. However, the large peak (4Å+) on the unmodified structure dropped significantly on the mimic structure. The RMSF value of the ARG 98 residue dropped by –1.74Å and was the largest change of all residues. The increasing rigidity of this residue makes sense because it formed that new interaction with HIS 187. Google Collab also provided pKa values for the side chains of each reside, but none of the values at the key sites fluctuated enough to make an assumption about the effects. 

1. Image of aligned PDB files (no solvent)
![Screenshot from MolStar showing the α-chains of the Intellifold structures: modified (red), unmodified (green), and phosphomimic variant (blue) after superposition.](images/Superposed_Models.png)

2. Image of the site with the aligned PDB files (no solvent)
![alt text](images/Mimic_Modified_Project2_Aligned.png)

3. Annotated RMSF plot showing differences between the simulations
![Comparison of RMSF plot outputs from Google Collab between the mimic (A) and the unmodified (B). The red arrows point to the approximate locations of the substrate binding residues that are listed in the table below.](images/RMSF_Plot.png)

4. Annotated plots of pKa for the key amino acids
pKa unchanged between variations


## Comparison of the mimic and the authentic PTM

In the mimic, the two residues interact with the backbone of HIS 187. In the PTM modified, the two residues interact with the imidazole ring of HIS 187. While these interactions don’t occur on the exact same residues, they still introduce a strong negative charge to the 156th residue that causes the environment around the histidine to become more negative, which attracts the positively charged arginine. It is important to consider that there is minimal research on the effects of enzymatic variation and replicating authentic PTMs. Despite the lack of research and fully accurate models, it can be confidently assumed that T156D is a good approximation of THR 156 being phosphorylated through post-translational modification of human MDH1. 

1. Image of aligned mimic and PTM
![Screenshot from MolStar comparing the mimic (blue) to the phosphorylated (red) that focuses on the β4-α4, β6-α6, and β7-β8 loops. The blue dashed lines indicate hydrogen bonds. The orange dashed line indicates a cation-π interaction](images/Mimic_TPO_Compare.png)


### Colab notebook links

* NMA MD_Analysis (https://colab.research.google.com/drive/1Suri-HA7MCkNJzI-rIaCLGQiyHUeSUbe?usp=sharing)


## Authors

Noah Urquhart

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

* 1 “UniProt.” UniProt, (https://www.uniprot.org/uniprotkb/P40925/entry)

* 2 MDH1 malate dehydrogenase 1 [Homo sapiens (human)] - Gene - NCBI(https://www.ncbi.nlm.nih.gov/gene/4190)

* 3 Broeks, Melissa H., et al. “MDH1 Deficiency Is a Metabolic Disorder of the Malate-Aspartate Shuttle Associated with Early Onset Severe Encephalopathy.” Human Genetics, vol.138, nos. 11–12, Dec. 2019, pp. 1247–57. PubMed, ![10.1007](https://doi.org/10.1007/s00439-019-02063-z)

* 4 Lou, Yunchen, et al. “Panoramic View of MDH1: Driving Cancer Progression and Shaping the Tumor Immune Microenvironment.” Frontiers in Immunology, vol. 16, Aug. 2025, p. 1631449. PubMed Central, ![10.3389](https://doi.org/10.3389/fimmu.2025.1631449)

* 5 Provost, J.; Cornely, K.; Mertz, P.; Peterson, C.; Riley, S.; Tarbox, H.; Narasimhan, S.; Pulido, A.; Springer, A. Phosphorylation of Mammalian Cytosolic and Mitochondrial Malate Dehydrogenase: Insights into Regulation. Essays in Biochemistry 2024, 68 (2).![10.1042](https://doi.org/10.1042/ebc20230079)

* 6 Gaude, E.; Schmidt, C.; Gammage, P. A.; Dugourd, A.; Blacker, T.; Chew, S. P.; Saez-Rodriguez, J.; O’Neill, J. S.; Szabadkai, G.; Minczuk, M.; Frezza, C. NADH Shuttling Couples Cytosolic Reductive Carboxylation of Glutamine with Glycolysis in Cells with Mitochondrial Dysfunction. Molecular Cell 2018, 69 (4), 581-593.e7. ![10.1016](https://doi.org/10.1016/j.molcel.2018.01.034)

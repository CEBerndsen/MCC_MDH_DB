# Cytoplasmic MDH1
# Uniprot number: P40925
# Variation: Phosphorylation of S130 (pS111 in structre)


## Description

# Phosphorylation is a post transitional modification that regulates enzyme activity by attaching a negatively charged phosphate group to serine, threonine, or tyrosine residues. In human cytosolic dehydrogenase (MDH1), there have been multiple phosphorylation sites reported in studies; however, Ser130 has not been experimentally characterized in detail. Ser 130 is a putative site whose structural and functional consequences remain unclear. Ser130 lies in a flexible loop of the cofactor binding domain. Its position suggests that modification could influence both the substrate affinity and dimer stability, due to its place near residues that stabilize NAD(H) binding and the dimer interface.When unmodified, Ser 130 helps maintain local secondary structure by forming hydrogen bonds with nearby polar residues and backbone atoms. However, when phosphorylated, the bulky dianionic phosphate group may disrupt the weak interactions, push away acidic residues, and attract positively charged side chains like arginine and lysine, ultimately changing local conformational dynamics. In order to estimate phosphorylation experimentally, the S130D mimic variant substitutes serine with aspartate, introducing a permanent negative charge. This in turn partially replicates the electrostatic effect of phosphorylation, but lacks the steric bulk and dynamic reversibility of a phosphate group. Looking at the unmodified, phosphorylated, and S130D mimic model can reveal whether modification at this site alters weak interactions, conformational flexibility, or catalytic efficiency.


1. image of the unmodified site
![Image of the modification site of MDH1 that shows the interactions and bonds directly bonded to the modified site. The red structure represents the modification site, and the connected green structures represent the bonded surrounded amino acids.The Image shows the original site, SER 111, and its three bonds to GLU74, ALA115,LYS107.](mdh1-unmodifed_site.png)

2. image of modification site
![Image of the modification site of MDH1 that shows the interactions and bonds directly bonded to the modified site. The red structure represents the modification site, and the connected green structures represent the bonded surrounded amino acids.The image shows the modified enzyme site ,SEP 111, and its three bonds LYS107, ILE108, ALA115. ](mdh1-modifed_site.png)

3. image of modification site
![Image of the modification site of MDH1 that shows the interactions and bonds directly bonded to the mimic variation site. The red structure represents the modification site, and the connected green structures represent the bonded surrounding amino acids .The Image above shows the original site, ASP 111, and its two bonds ALA115,LYS107. ](mdh1-mimic_site.png)


##A summary of the predicted effects of the PTM and mimic variant relative to the unmodified enzyme

Altogether, the data collected suggest that the phosphorylation at Ser130 alters the structure of MDH1 through shifting local interactions and helix orientations, changes that potentially could have downstream effects on dimer stability and cofactor binding. While the mimic variant reproduced certain aspects of phosphorylation, it overall appeared less stabilized, emphasizing the crucial process of comparing mimic variants with authentic modifications.

1. image of the aligned models
![Image of the three variants (unmodified, modified, and mimic) superposed in mol* to highlight orientation changes. The red color residue represents the unmodified Ser111. The Green residue represents the modified Sep 111, and the blue residue represents the mimic variant Asp111.](modified_site_superposed.png)

## Effect of the sequence variant and PTM on MDH dynamics

Analysis of the Root Mean Square Function (rmsf) showed that the mimic variant behaved fairly similarly to the unmodified model across most regions. The general pattern of the rmsf plot was preserved; however, the tallest peaks for the mimic variant were slightly lower, suggesting that the flexibility was decreased. This change in peak height suggests that the mimic variant stabilizes specific regions more rigidly than phosphorylation, possibly restricting dynamic motions that are needed for substrate binding and catalysis. The active site however, showed no major divergence, suggesting that the substrate docking domain stayed intact. The Pka analysis revealed more obvious differences between the unmodified and the  mimic. For the mimic variant, the Pka graph showed flatter line trends than compared to the unmodified graph, which had steeper trends throughout residues. The entire mimic graph was also shifted upwards, suggesting a consistently higher baseline pka across active site and substrate binding residues. This shift upwards implies the mimic variant alters the electrostatic environment more severely than the authentic phosphorylation, possibly affecting protonation states and catalytic chemistry. Overall, the data collected from simulations imply that the S130D mimic reproduces certain aspects of phosphorylation, such as residual flexibility, but differs in its impact on electrostatics. 


1. Annotated RMSF plot showing differences between the simulations
![Image showing the Root Mean Square Function (rmsf) plot for the unmodified model (left) and the mimic variant(right). This comparison of graphs highlights a similar trend in data, except for a slight decrease in peak height for the mimic variant graph.](rmsf_compared.png)

2. Annotated plots of pKa for the key amino acids ![Graphs made by Excel from Pka data collected for the unmodified model (left) and the mimic variant (right) using Google Colab. The comparison of graphs highlights differences in line trends as well as an upward shift in overall Pka values for the mimic variant.](Pka_Comparison.png)


The decreased RMSF peaks suggest slightly less dynamic behavior, while the upward shifted, flatter pka trends suggest altered protonation equilibrium at the active site. This data suggests there are limitations to mimic variations; they approximate phosphorylation, but do not fully represent its nuanced structure and functional consequences.



## Comparison of the mimic and the authentic PTM

Collectively, the mimic variant can be deemed as a useful but imperfect estimate of phosphorylation at Ser130. While it is successful in replicating aspects such as altered bonding and orientation, it fails to display the steric bulk and electrostatic subtleties the phosphate group possesses. Consequently, the mimic variant exaggerates destabilization and misrepresents the true functional impact of phosphorylation. 

1. Annotated RMSF plot showing differences between the simulations
![Image of the PMT modified structure(green) superposed with the mimic variant(blue). In red are the bonds and amino acids connected to them that are present in both the modified and mimic variant. The pink bond and amino acid represent Ile 108, the interaction that is present in the modified model but absent in the mimic variation.](PTM_&_Mimic_superposed.png)



## Authors
Matthew Hickey

## Deposition Date
12/3/2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Citation1 ![Peterson, C. N., Cornely, K., Parente, A. D., Springer, A. L., and Provost, J. J. Uncovering malate dehydrogenase: Structure, function and role in disease. Essays in Biochemistry 2024, 68, 53–55.](https://doi.org/10.1042/EBC20240044)

* Citation2 ![McCue, W. M., and Finzel, B. C. Structural characterization of the human cytosolic malate dehydrogenase I. ACS Omega 7,2021, 207–214. ](https://doi.org/10.1021/acsomega.1c04385)

* Citation3 ![Provost, J. J., Cornely, K. A., Mertz, P. S., Peterson, C. N., Riley, S. G., Tarbox, H. J., Narasimhan, S. R., Pulido, A. J., and Springer, A. L. Phosphorylation of mammalian cytosolic and mitochondrial malate dehydrogenase: Insights into regulation. Essays in Biochemistry 2024, 68, 183–198.](http://dx.doi.org/10.1042/EBC20230079)

* Citation4 ![Riley, S., Sardelli, A., Kayll, A., Thompson, C., Berndsen, C., and Provost, J. Abstract 1712 unveiling key sites and functional impact of putative phosphorylation on human cytosolic malate dehydrogenase. Journal of Biological Chemistry 2024,300, 106960. ](https://doi.org/10.1016/j.jbc.2024.106960)

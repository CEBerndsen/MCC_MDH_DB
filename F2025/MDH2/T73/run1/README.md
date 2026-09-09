# Homo sapiens and MDHM
# P40926
# Phosphorylation of T49 (S73 in structure)


##

# Threonine 73 (Thr-73) of human MDH2 was identified as a post-translationally modified site (phosphorylation) through large-scale phosphoproteomics analysis based on Uniprot data. The study identified proteins with a phosphorylation role involved in human energy metabolism and mitochondrial function. This modification site is located on a surface-exposed loop of MDH2 and is not part of the catalytic or substrate-binding region. Although the amino acid  has been experimentally detected, no functional studies have yet described its specific role in regulating MDH2 activity or human metabolism. Entry started 11/30/2025 CEB


1. image of the unmodified site
![In the original Mol* structure, the THR at 73 residue is bound to LYS 45 and ILE 71. When viewing the mimicked sequence in Mol*, which includes a change from “T” to “D”at residue 73, the structure now includes ASP instead of THR at residue 73 compared to the original MDH. The mimic is only directly bonded to one amino acid, ILE 71, while the original includes ILE 71 and LYS 45. Regarding the function, my idea is that it is now less stable due to differences in binding and enzyme folding (1vs2) compared to the original. When viewing the modified sequence in Mol*, which includes the switch from THR to TPO at residue 73, compared to the original MDH sequence. As phosphorylation occurs in this structure, the bonds are affected. In the original, the THR73 is directly bonded to ILE 71 and LYS 45, while the modified is bonded directly to ILE 71 as well, but also to SER 47 and LYS 74. In regard to function, my idea is that the new modified sequence now forms new bonds as discussed, and therefore possibly hints at the idea that the enzyme is more connected and possibly more rigid, as well as potentially adding to the enzyme's flexibility and shape due to new connections compared to the original.](images/originial-mhd.png)

2. image of modification site
![Figure 2. Mol* of the modified sequence
When viewing the modified sequence in Mol* which includes the switch from THR to TPO at residue 73 compared to the original MDH sequence. This occurred due to the sequence code input of TPO at residue 73. As phosphorylation occurs in this structure the bonds are affected. In the original the THR73 is directly bonded to ILE 71 and LYS 45 while the modified is bonded directly to ILE 71 as well but also SER 47 and LYS 74. Due to these new interactions, the protein can be pulled into a slightly different position and held tightly, ultimately altering the local shape and stabilizing the protein into a new position. The Phosphorylation and formation of the new bonds alter the substrate binding and enzyme chemistry by slightly reshaping and recharging the region around residue 73. The phosphate can form H-bonds and ionic interactions that were not possible before the modification, and shifts the positions or pKa values of nearby catalytic residues. In regards to function my idea is that the new modified sequence now forms new bonds as discussed and therefore possibly hinting at the idea that the enzyme is more connected and possibly more rigid as well as potentially adding to the enzyme's flexibility and shape due to new connections compared to the original.](images/modified.png)


## Effect of the sequence variant and PTM on MDH dynamics

Part 3 from the Project 4 report

1. Image of aligned PDB files (no solvent)
![Figure 4. Mol* aligned of both structures
In the Aligned structures for both the modified and mimicked sequences, the phosphorylation TPO is seen in the turquoise circle. Due to differences in weak interaction bindings for both structures, this affects their rigidity/flexibility or function as a whole compared to the original. In short the mimic does not match the PTM modified protein. Although both create a negative charge at residue 73, they differ in weak interactions. The mimic keeps ILE 71 and loses LYS 45 which creates fewer bonds and more flexibility, while the PTM keeps ILE 75 yet gains SER 47 and LYS 74 which creates more bonds and a tighter/rigid loop. Ultimately the mimic is not a good approximation of the PTM since although they are similar in the charge they form they differ in a major aspect since they create different bonds and have different functions.](images/aligned.png)

2. Image of the site with the aligned PDB files (no solvent)

3. Annotated RMSF plot showing differences between the simulations
![According to the graph, the first peak (N/C terminus) is highly flexible as it’s shown spiking up to around 4 RMSF. Since many of the preceding values lie within the 0.2-3 RMSF as well as residue values that span between 0-700 which means the protein is stable, but with a spike at around 350 residue we’re able to tell it’s a dimer/multimeric as it also spikes close to 4 RMSF. 
](images/rmsf-colab.plot.png)

4. Annotated plots of pKa for the key amino acids
![The RMSF values of the mimicked for the key sites fell mainly within the 0.8-1.5 region meaning they’re dynamically stable and moderately flexible at their exact amino acid protein regions. Their corresponding pKa values hint at the fact that these amino acids are either being protonated like 91 or deprotonated like 73. Which affects their ultimate binding and geometry.](images/plot of pka + rmsf.png)

5. If needed, show ligand bound images and how modification affects substrate binding

Description of the data and changes


## Comparison of the mimic and the authentic PTM

Part 4 from the Project 4 report outline
include images as needed


### https://jmuedu-my.sharepoint.com/:f:/r/personal/berndsce_jmu_edu/Documents/Work/Teaching/CHEM361/F2025/project_work/PROJECT%204/Smysom_J/Data/Colab%20(11-11-2025)?csf=1&web=1&e=iK2tif

Provide file names of completed colab notebooks
Colab (11-11-2025)


## Authors

Jay Smysom

## 12/06/2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Arnold, P. K., & Finley, L. W. S. (2022). Regulation and function of the mammalian tricarboxylic acid cycle. Journal of Biological Chemistry, 299(2). https://doi.org/10.1016/j.jbc.2022.102838 ![10.1016/j.jbc.2022.102838](https://doi.org/10.1016/j.jbc.2022.102838)

* Priestley, J. R. C., Pace, L. M., Sen, K., Aggarwal, A., Alves, C. A. P. F., Campbell, I. M., Cuddapah, S. R., Engelhardt, N. M., Eskandar, M., Jolín García, P. C., Gropman, A., Helbig, I., Hong, X., Gowda, V. K., Lusk, L., Trapane, P., Srinivasan, V. M., Suwannarat, P., & Ganetzky, R. D. (2022). Malate dehydrogenase 2 deficiency is an emerging cause of pediatric epileptic encephalopathy with a recognizable biochemical signature. Molecular Genetics and Metabolism Reports, 33, 100931. https://doi.org/10.1016/j.ymgmr.2022.100931 ![10.1016/j.ymgmr.2022.100931](https://doi.org/10.1016/j.ymgmr.2022.100931)

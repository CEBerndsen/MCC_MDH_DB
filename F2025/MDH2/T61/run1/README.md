# Human Mitochondrial Malate Dehydrogenase 2 (hMDH2)
# P40926
# T37 (T61) to Phosphorylation (P) Mimic D61
## This project investigates the structural effects of post-translational modification (PTM) of phosphorylation at residue **Threonine 37 (T37/T61)** of hMDH2, and compares the full PTM model to a computational **mimic variant (T37D)**. 
# Part 1 
The T61 site (corresponding to T37) is located on the surface-exposed loop by an H-bond network involving D57 and H60. The D61 substitution was used to mimic the crucial negatively charged effect of the pT37 post-translational modification.
1. image of the unmodified site
![Unmodified MDH2 Structure] (images/Unmodified_Intellifold_Fig1.png)
2. image of modification site
![Modified MDH2 Structure] (images/Mimic_Intellifold_Fig2.png)
## Effect of the sequence variant and PTM on MDH dynamics
The image displays superposition of Unmodified, D61 Mimic, and TPO61 PTM at the T61 site.
1. image of the aligned PDB files
![Aligned Models] (images/Superposed_Image_Fig4.png)
2. image of superposed modification sites 
! [Superposed Modification Sites](images/Superposed_Modification_Sites.png)
The unmodified, mimic, and PTM RMSF plots show comparison of the overall flexibility of the protein, highlighting how residue 61 and the surrounding loop respond to each modification.
3. Annotated RMSF plot showing differences between simulations
![Unmodified RMSF Plot] (images/rmsf_plot.unmod_Fig10.png)
![Mimic RMSF Plot] (images/rmsf_plot.mimic_Fig1.png)
![PTM RMSF Plot] (images/rmsf_plot.phospho.png)
4. Ligand bound images and changes
![T61 Interactions] (images/T61_Interactions_Fig5.png)
![D61 Interactions] (images/D61_Interactions_Fig6.png)
![PTM Interactions] (images/TPO_Interactions_Fig7.png)
The structural models show that changing residue 61 reshapes the local loop around it. In the unmodified enzyme, Thr61 makes small stabilizing interactions. When it’s substituted for Asp, those interactions disappear and new ones form because of the added negative charge, slightly shifting the loop. The phosphorylated version causes the biggest change, the phosphate adds bulk and strong charge, pulling in different nearby residues. Distance measurements also show small shifts toward His200, suggesting these changes could affect how well MDH2 lines up its catalytic residues.

## Comparison of the mimic and authentic PTM
The D61 mimic was created to see whether a simple amino acid swap could reproduce the effects of the full TPO61 phosphorylation. Overall, it does this very well. The mean pKa of His60 in the mimic (~6.29) is nearly identical to the phosphorylated model (~6.26), showing that the substitution successfully captures the strong negative-charge environment produced by the phosphate group.

Where the mimic differs is in local structure. Because D61 is smaller, it can’t fully reproduce the steric bulk of the phosphate. The TPO61 model forms extra interactions, such as with Gln85 and Pro62, that the mimic cannot, leading to slightly larger loop shifts in the phosphorylated state. This means the mimic gets the chemistry right but slightly underestimates the conformational impact of the real PTM.

Functionally, the mimic is still highly useful. It models the major chemical consequences of phosphorylation, including the drop in His60 pKa and the predicted reduction in catalytic efficiency. Overall, D61 is a good approximation of TPO61 for studying local environment and functional effects, as long as small structural differences are kept in mind.
## Authors
Brynn McHenry
## References 
* Citation 1 ![UniProt](https://www.uniprot.org/uniprotkb/P40926/entry#function)
* Citation 2 ![Intellifold](https://server.intfold.com/) 
*Citation 3 ![PubChem](https://pubchem.ncbi.nlm.nih.gov/)
*Citation 4 ![Mol*] (https://molstar.org/)
*Citation 5 ![Google Colab](https://colab.research.google.com/drive/1Suri-HA7MCkNJzI-rIaCLGQiyHUeSUbe?usp=sharing)




# Homo Sapiens MDH2
# P40926
# Phosphorylation of Ser237


## Description
 
# This project explores the predicted structural and functional effects of phosphorylation at Ser237 in human mitochondrial malate dehydrogenase (MDH2). No previous literature describes experimental phosphorylation at this site, though computational analyses have been previously described.
 
Many computational methods were used to describe the phosphorylation of Ser237. First, Intellifold was used to generate structures of hMDH2 with an S237D mutation or pSer237 modification, and variation from unaltered hMDH2 were documented. Next, COLAB was used to examine effects of mutation on hMDH2 structure and dynamics (RMSF plot), as well as changes/differences in pKa values. Results were compared with those of unaltered hMDH2. (Dynamics simulations [pKa values and RMSF plot] could not be run on the pSer237 modification. Lastly, Prankweb as used to show malate docking patterns in the mutated hMDH2 structure, and compared to normal hMDH2.

Combined, these computational methods could indicate the similarity of pSer237 to S237D, and how these alterations affect structure and function of hMDH2.

1. aligned PDB image of the modification, mimic, and unaltered Ser237 site with interactions shown
![aligned PDB image of the modification, mimic, and unaltered Ser237 site with interactions shown](images/Ser_Interact1.png)

2. aligned PDB image of structural differences between mimic, mod, and unaltered structure
![aligned PDB image of structural differences between mimic, mod, and unaltered structure](images/Arg_Compare23.png)

3. aligned PDB image of active site residues superposed
![aligned PDB image of active site residues superposed](images/Active_Compare4.png)

## Effect of the sequence variant and PTM on MDH dynamics

The dynamics simulations showed that overall flexibility was lower in the S237D mimic structure. Flexibility around ser237 increased in the mimic structure. The pKa prediction results showed that the S237D structure had lower pKa values in active site residues, most importantly His176. Ligand docking showed nearly identical patterns between the S237D and the unmodified MDH2 structures. 

1. Image of aligned PDB files (no solvent)
![Image of aligned PDB files (no solvent)](images/modelalign.png)

2. Annotated RMSF plot showing differences between the simulations
![Annotated RMSF plot showing differences between the simulations](images/RMSF_7.png)

3. Annotated plot of pKa for key amino acids
![Annotated plot of pKa for key amino acids](images/pKa_Chart5.png)

4. PDB image of ligand-bound structures of unaltered and mimic MDH2 structures
![PDB image of ligand-bound structures of unaltered and mimic MDH2 structures](images/MLT6.png)


## Comparison of the mimic and the authentic PTM

Structural comparison of pSer237 and S237D models of MDH2 showed minimal differences. S237D and pSer237 experienced different weak interactions between surrounding residues. S237D had two hydrophobic interactions between Val248 and Glu250, and pSer237 had one hydrogen bond with between Glu250.

1. ![PDB aligned image of S237D and pSer237 with weak interactions shown](images/Ser_compare8.png)
2. ![PDB aligned image of mimic and mod structures with focus o active site residues](images/DPh_Compare9.png)

### Colab notebook links

Provide file names of completed colab notebooks
![Colab 1 outputs](data/Colab1/Colab1_Outputs/ensemble.pdb)
![Colab 2 Outputs](data/Colab2)

## Authors

Nicholas Hopper

## Deposition Date
12/6/2025
## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

# None Cited

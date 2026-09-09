# HUMAN MDH2
# P40926
# Variation: phosphorylation of S222


## This project examines the predicted structural and functional effects of a phosphorylation event at Ser222 in human mitochondrial malate dehydrogenase (MDH2). No prior literature describes phosphorylation at this site, and an extensive search returned no experimental evidence that Ser222 is an established PTM site in human MDH2.

To investigate its potential impact, two structural models were generated in Intellifold: an authentically phosphorylated MDH2 model and a phosphomimetic S222D variant, created by substituting Ser222 with Asp. These models were analyzed using molecular dynamics simulation, RMSF comparison, pKₐ prediction, and ligand-binding alignment. Weak interactions, local electrostatics, and substrate positioning were quantified to assess whether the mimic accurately reproduces the structural consequences of the true PTM.

Together, these approaches allowed prediction of how Ser222 modification may alter MDH2 stability, active-site geometry, and catalytic function, and whether the S222D mimic is a reliable surrogate for the authentic phosphorylation event.

# Comparison of MDH2 models and phospho modified MDH2

1. image of the unmodified site
![Molstar view of unmodified Ser222 showing its native position and hydrogen-bonding interaction with Lys217](images/ser222_unmodified.png)

2. image of modification site
![Local interactions surrounding phosphorylated Ser222 (SEP222) in MDH2. SEP222 forms expanded hydrogen-bond interactions with Arg80 and Lys217](images/mod_interactions.png)


## Effect of the sequence variant and PTM on MDH dynamics
Molecular dynamics simulations showed that the S222D mimic and the phosphorylated SEP222 variant both preserve the overall structural stability of MDH2 but alter local flexibility near residue 222. pKₐ predictions revealed that both variants lower the pKₐ of His176, shifting the electrostatic environment of the active site. 

Part 3 from the Project 4 report

1. Image of aligned PDB files (no solvent)
![Structural alignment of the S222D mimic (purple/pink) with the unmodified MDH2 model (green/orange)](images/aligned_pdb.png)

2. Image of the site with the aligned PDB files (no solvent)
![Molstar overlay of the unmodified MDH2 residue Ser222 (green) and the S222D mimic (purple) showing their local alignment](images/aligned_ser_pdb.png)

## Comparison of the enzyme dynamics

1. Annotated RMSF plot showing differences between the simulations
![RMSF comparison of unmodified MDH2 and the S222D mimic shows overall similar flexibility profiles, with the mimic displaying slightly reduced motion in the 75–85 loop region and a modest increase in fluctuations around residue 222](images/rmsf_compare.png)

2. Annotated plots of pKa for the key amino acids
![Comparison of His176 pKa values in the S222D mimic and unmodified MDH2](images/his176_pka.png)

3. Image of NAI aligned with mimic
![Molstar visualization of the S222D mimic variant showing partial steric intrusion into the NAI/NAD⁺ binding pocket](images/mim_nai.png)

4. Image of NAI aligned with modified
![Molstar visualization of the SEP222-modified MDH2 model highlighting the larger phosphate group extending into the NAI/NAD⁺ binding site](images/mod_nai.png)

5. Image of MLT aligned with mimic
![Molstar visualization of MLT binding in the S222D mimic MDH2 variant. PLIP interactions; Hydrogen bonds: GLY 77, ARG 80, ASN 118 (two interactions), ASP 222](images/mim_mlt.png)

6. Image of MLT aligned with unmodified
![ Molstar image of the MLT ligand binding to the unmodified MDH2 molecule. PLIP interactions; Hydrogen bonds: ASN 118, ARG 152, GLY 210. Salt bridges: ARG 80, ARG 86, ARG 152, HIS 176](images/unmod_mlt.png)



Description of the data and changes


## Comparison of the mimic and the authentic PTM

1. Image of modified and mimic Ser222 interactions aligned
![The RMSD between the S222D mimic and the phosphorylated SEP222 MDH2 model was 0.29 Å, indicating a very high degree of structural similarity. Both modified forms maintain nearly identical backbone conformations with no major differences in global structure or residue positioning.](images/mim_mod_aligned.png)



## Authors
Aspen Burton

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

* Citation1 ![DOI](DOI link)

* Citation2 ![DOI](DOI link)

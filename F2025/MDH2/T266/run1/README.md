# Human MDH2
# P40926
# Phosphorylation of T266 (T290)


## Description
# The specific mutation on the amino acid T266, or T290 with the inclusion of the 24 amino acid transit peptide chain, has not been described in the literature. The phosphorylation of threonine to aspartic , T to D, is found on a beta pleated sheet. This position does not interact with the dimer interface or the active site, and contains no amino acids that interact with substrate binding. The unmodified MDH2 sequence had interactions with CYS 275, ASN 302, ILE 305, and PHE 288. The variant sequence had interactions with CYS 275 only. The modified sequence had interactions with CYS 275, ASN 302, ILE 305, PHE 288 and SER 280.


1. Original Site Residues
![alt text](images/OriginalResidues.png)

2. Phosphorylated Modified Site Residues
![alt text](images/ModifiedResidues.png)

3.Variant Site Residues
![alt text](images/VariantResidues.png)

## Effect of the sequence variant and PTM on MDH dynamics

There is very little difference between the original RMSF values and the variant RMSF values. The differences that do occur are on loop areas that already have high dynamic fluctuation. The pKa values of HIS 200, the amino acid that is responsible for most of the chemistry in the active site, are aligned between the variant and original protein as well. The only difference is a sudden drop in pKa in the original beginning at time stamp 60. A sudden drop in pKa is associated with a molecule becoming more acidic. In the mechanism HIS 200 will deprotonate malate, the addition of a proton to HIS 200 could lower the pKa, however the active site is identical in both the variant and original so this may not have an effect. 

1. Superimposed Structure of the Original and Variant
![alt text](images/SuperimposedOriginalAndVarient.png)

2. Superimposed Structure of the Original, Variant, and Modified Proteins
![alt text](images/SuperimposedAllModels.png)

3. RMFS Plot of the Original vs the Variant
![alt text](images/RMSF.png)

4. pKa Plot of the Original vs the Variant
![alt text](images/pKa.png)

5.Modified Active Site
![alt text](images/ModifiedActiveSite.png)

6. Original and Variant Active Site
![alt text](images/OriginalAndVariantActiveSite.png)

The variant and original active site are identical, but the active site of the modified protein lacks a cation-pi bond from HIS 200 to ARG 110. To determine if this played a role in the active site chemistry, the ligand MLT was bound to the modified protein. The ligand did not have the same interactions as the original MLT.

7. MLT in the Modified Active Site
![alt text](images/MLTModifiedActiveSite.png)

8. MLT in the Original Active Site
![alt text](images/OriginalMLT.png)


## Comparison of the mimic and the authentic PTM

The modified PTM has more of the same amino acid interactions than the variant, however the overall structure of the variant is more similar to the original. 

1. Image of Mimic
![alt text](images/VariantModified.png)


### Colab notebook links

Provide file names of completed colab notebooks



## Authors

Samantha Dann

## 12/05/2025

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

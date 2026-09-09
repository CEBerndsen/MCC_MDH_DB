# Homo sapiens, Mitochondrial Malate Dehydrogenase 2 (MDH2)
# P40926
# T235D (phosphomimetic mutation at Thr235) 


## Description

# Malate dehydrogenase 2 (hMDH2) is a vital mitochondrial enzyme in the Tricarboxylic Acid Cycle (TCA cycle), and catalyzes the reversible oxidation of L-malate to oxaloacetat via the NAD+/NADH cofactor system (Gu et al., 2020). Specifically, hMDH2 functions as a homodimer, meaning each subunit contains conserved catalytic residues (i.e His200 and Asp173) and specific binding pockets for NAD+ and substrates. Addtionally, this enzyme plays a key role in the malate-aspartate shuttle, regulating mitochondrial's redox position. Within this varient, T235D, and PTM modification, pT235, it's clear why Thr235 matters (Laura de Lorenzo, et al., 2024). Due to T235 being located at the C-terminal end of helix H9, it's close to the substrate-binding domain and near the dimer interface. However, it is not directly held in the catalytic triad, but within the secondary shell; therefore, influencing active-stire conformation. Although T235 variants and modifcations have not be structurally characterized, clinical reports have linked MDH2 varients (including T235D) to intense metabolic disorders. For example, recently it has been found that hMDH2 is relevant in breast cancer metabolism and has been suggested as a promising target for cancer therapies, where it would target growth and metabolism (Pan, et al., 2025). 

1. image of the unmodified site
![Unmodified hMDH2, T211, showing it's position away from the active site of the enzyme](Images/Unmodified.jpg)

2. image of modification site
![pT235 modification showing the repositioning of the varient side chain within the alpha-helix and its subsequent altered hydrogen-bonding network with neighboring residues near the active-site region](images/T235D.jpg)
![superimposed of T235D varient, pT235, and unmodified hMDH2](Images/superimpose.jpg)


## Effect of the sequence variant and PTM on MDH dynamics

Part 3 from the Project 4 report

1. Image of aligned PDB files (no solvent)
![Close-up structural view to show Asp235, mutation site, forming a strong ionic interaction with His200 in the adjacent subunit, closer to the active site. T235D varient (right) unmodified T235 (left)](Images/His200Compare.png)

2. Image of the site with the aligned PDB files (no solvent)
![PDB files aligned in mol* of unmodified hMDH2 and T235D varient hMDH2(green=varient, purple=unmodified)](Images/AlignedSite.png)

3. Annotated RMSF plot showing differences between the simulations
![RMSF Plot for C-alpha residues of the T2345D varient (left) and unmodified hMDH2 (right). These vales indicate the average atomic displacement, peaks corresponding to flexible regions (loops), and valleys represent stable ridgid parts (secondary structure elements). This compariosn reveals that the T235 variant shows a general increase in overall flexibility. The most notable differences are in the catalytic mobile loop (residues 100-120), inter-subunit interface (peaks around 200 and 400), and residue 235 region (adjacent surface loops maintain significant flexibility)](Images/RMSF.jpg)

4. Annotated plots of pKa for the key amino acids
![This plot compares the pKa values, obtained from Colba, of the His200 residues in the unmodified hMDH2 (blue line) and the T235D varient (red line) over a series of MD simulation frames. Changes in pKa values relfect changes in the local electrostatic environment, and the overall pKa values determine the protonation state of the residues](Images/His200_pKa.jpg)

5. Ligand bound images and how modification affects substrate binding
![To illustrate the repositioning of the His200 amino acid residue, T235D varient (left), unmodified hMDH2 (right). The repositioning of His200 leads to functional differences.](Images/His200Compare.png)
Description of the data and changes


## Comparison of the mimic and the authentic PTM

1. Comparison of the mimic and the authentic PTM 
![Four images comparing PTM modified, pT235, vs T235D mimic of hMDH2.It's clear the two structures differ in nearby residues, the models suggest that pT235 alters its allosteric regulation, while T235D has changes in its localized structural environment. Overall, suggesting that T235D could be a partial mimic of pT235.](Images/pT235vVari.jpg)
![Intellifold data on pT235.](Images/PTMAF3.jpg)
![Intellifold data on T235D varient.](Images/T235DAF3.jpg)


### Colab notebook links

1. https://colab.research.google.com/drive/1LjMpCYLFrz0IS_H8eRR-eRRz7zU3hU5n#scrollTo=u77m5v6ie-0Z 
![Colab_1 Files Name.](Data_Colab_1)

2. https://colab.research.google.com/drive/1UA1EQpBAa9w6OLY3RGBj2ley1Z2q9i3n#scrollTo=gsRNoz47q6ii%0A 
Provide file names of completed colab notebooks
![Colab_2 File Name.](Data/Colab_2)

## Authors

Nora Meyer 

## Deposition Date

December 6, 2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Citation1 ![10.1016](https://doi.org/10.1016/j.ajhg.2016.11.014.)

* Citation2 ![10.1042](https://doi.org/10.1042/EBC20230086)

* Citation3 ![10.1182](https://doi.org/10.1182/blood.2019003940.)

* Citation4 ![10.1038](https://doi.org/10.1038/s42003-023-04930-y.)

* Citation5 ![10.32604](https://doi.org/10.32604/or.2025.068119.)

* Citation6 ![10.3109](https://doi.org/10.3109/09687688.2013.842657.)

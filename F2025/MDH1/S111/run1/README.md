# Human MDH1
# Uniprot number: P40925
# Variation: phosphorylation of S111 (pS111 in structure)


## Description


# Malate Dehydrogenase 1 (MDH1) in humans is a gene that encodes a metabolic enzyme that catalyzes the conversion of malate to oxaloacetate (National Institude of Health). It is a component of many cellular metabolic and energy producing processes. MDH1 exists in the cytosol of cells and allows malate to enter the mitochondrial matrix, where it is oxidized to form oxaloacetate. This process is known as the malate-aspartate shuffle. The mitochondrial matrix is also where the citric acid cycle occurs. MDH1 plays an important role in this process, enabling organisms to carry out cellular metabolism and produce energy in the form of ATP. MDH1 catalyzes the reversible oxidation of malate to form oxaloacetate, reducing NAD+ to form NADH, which then contributes to the electron transport chain to produce a majority of the ATP in humans (Haddad & Mohiuddin).
The modification site serine 111 has not been previously described in MDH1 in humans. Serine 111 in MDH1 is located in an alpha helix. Relative to the dimer interface, Serine 111 is not in close proximity to the area in which the two subunits of the dimer bind; it is on the outer edge of the protein’s structure. Relative to the modification site, the protein’s substrate binding site and active site (Histidine 187) are not physically close together, nor is the modification site a component of the binding site.  
This study investigates the modification site of serine (S) and the substitution of aspartic acid (D) in the mimic variant state. For the authentically modified protein, the serine was phosphorylated to phosphoserine using the code SEP.

1. image of the unmodified site
![Unmodified site (serine 111) showing the weak interactions with Ala 115, Lys 107, and Glu 74](images/Unmodified_serine_111_site.png)

2. image of modification site
![Location of modification site (serine 111) within the MDH1 dimer](images/Modification_site_unmodified_MDH1.png)

3. image of authentically modified site
![Weak interactions between residues and authentically phosphorylated serine 111](images/modified_site_phosphorylated_serine.png)

4. image of mimic variant site
![Weak interactions between residues and mimic variant enzyme with aspartic acid 111](images/mimic_variant_site_aspartic_acid_111.png)


## Effect of the sequence variant and PTM on MDH dynamics

Compared to the unmodified MDH1, the biggest difference is that Glu 74 is not seen interacting with either the modified or the mimic variant site. Additionally, there is an interaction with Ile 108 in the modified that is not seen in either the mimic variant or unmodified. Serine is uncharged, and Glu 74 has a negative charge that interacts and hydrolyzes the hydroxyl group of serine. On the other hand, both aspartic acid and phosphoserine have negative charges at physiological pH, which prevents them from interacting with glutamic acid. The interaction between Ile 108 and the phosphoserine of the modified can be attributed to the positive charge on the amino group of isoleucine. The protonated amino group of phosphoserine interacts with the hydroxyl group of isoleucine and forms a weak interaction.

1. ![Aligned PDB files of the mimic variant enzyme with unmodified MDH1](images/Aligned_PDB_Files.png)

2. ![Overlaid modification site of mimic variant and unmodified showing S111 and D111](images/aligned_site.png)


RMSF values are also an important marker to distinguish the difference between the unmodified and mimic proteins. Running the Google CoLab on the mimic variant with the substitution of Serine 111 with Aspartic Acid 111 visualizes the changes in the RMSF compared to unmodified MDH1. The RMSF, or root mean square fluctuation, provides a measure of molecular dynamics by comparing the level of movement or flexibility, measured in angstroms (Å), with each residue position of the protein. In MDH1 with no modifications, it is seen that the highest RMSF values and levels of movement are at around 4.8 Å, and these are in the range of residue positions ~95 and ~430. When visualizing these residue sequences in AlphaFold and Mol*, it is seen that they are components of loops and coils, which supports that they have greater flexibility in their structure.
Comparing the RMSF plots of unmodified MDH1 with the mimic variant of MDH1, there are very little differences in the angstrom values measuring residue flexibility. Both the unmodified MDH1 and the mimic enzyme’s RMSF peaks are at ~4.7 Å and occur at residues ~95 and ~430. In both enzymes, these regions are components of a coil and have greater flexibility because of their lack of stabilizing hydrogen bonds.

1. ![RMSF analysis of unmodified MDH1](images/RMSF_ unmodified.png)

2. ![RMSF analysis of mimic variant protein](images/RMSF_mimic_variant.png)

By comparing the pKa tables, we can see that there is a significant difference in the pKa values of the active site in the unmodified and the mimic variant enzymes. In the unmodified, histidine 187’s pKa is 4.25, while in the mimic, histidine 187’s pKa is 7.27. At biological pH (pH = 7), the unmodified active site’s pKa is lower than pH, and is preferred to be in the base form. The pKa of the mimic variant enzyme’s active site is slightly greater than the pH, and will be favored to be slightly acidic. We can use this information to infer what interactions will form between the protonated and deprotonated active sites, and whether or not the active site will be favorable for the conversion of malate to oxaloacetate to occur. The mechanism of the interaction between the unmodified enzyme’s binding site and malate shows the nitrogen in the imidazole side chain of histidine forming an ionic interaction with malate. The mechanism for the mimic enzyme’s binding site shows the now acidic histidine forming an ionic interaction between its NH3 group and malate. Previous structural analysis through Mol* and Plip supports this finding; in the mimic, malate no longer interacts with the nitrogen in the imidazole side chain, and it now forms an interaction with the newly acidic NH3 group.

1. ![pKas of active and binding site amino acids in unmodified enzyme](images/pKas_unmodified.png)

2. ![pKas of active and binding site amino acids in mimic variant enzyme](images/pKas_mimic_variant.png)

When overlaying the malate-bound protein of unmodified MDH1 with both the mimic variant and the authentically modified, there are some notable differences in the binding sites. In the mimic/variant, Arg 92 and Arg 98 are not seen in the same position in the binding site as they are in the unmodified state. They are no longer located within the binding site, and are farther away where it cannot stabilize the substrate. This change in structure may prevent the ligand from binding effectively to the binding site of the mimic/variant state. This is a clear difference in the structure of the mimic/variant compared to the unmodified. Both Arginines are in different positions and are no longer a part of the substrate binding site. Overlaying the modified enzyme with the unmodified malate-bound protein shows the same inconsistency: Arg 92 and Arg 98 are both no longer in close proximity to the substrate binding-site when compared to the unmodified enzyme.

1. ![Mimic variant overlaid with binding site of malate-bound unmodified MDH1](images/overlaid_mimic.png)

2. ![Modified enzyme overlaid with binding site of malate-bound unmodified MDH1](images/overlaid_modified.png)

In the mimic variant, malate is no longer interacting with the same area of the active site, Histidine 187, like it was in the unmodified enzyme. There is still an interaction, but it is now forming a salt bridge with the amine group in its backbone, instead of the nitrogen in histidine’s imidazole side chain. Additionally, other interactions between the ligand and amino acids in the binding site were interrupted by the mimic substitution. These missing interactions include Arg 92, Ser 242, and Arg 162. These missing amino acid residues are important in the binding site to stabilize the ligand, and without them the ligand will not be able to bind properly as it did in the unmodified state. These findings provide further evidence to support the previous structural analysis from overlaying both the mimic and modified with the ligand-bound unmodified enzyme, which showed that Arg 92 was no longer in proximity with the substrate binding site.

1. ![Malate bound to mimic variant binding site](images/Mimic_variant_ligand_bound.png)

2. ![Malate bound to unmodified binding site](images/Unmodified_ligand_bound.png)

## Comparison of the mimic and the authentic PTM

When comparing the structure of the mimic variant with the PTM authentically modified protein, there are some similarities. The only structural difference between phosphoserine and aspartic acid is the addition of the phosphate group onto aspartic acid’s sidechain. Both phosphoserine and aspartic acid are negatively charged molecules at pH=7.4 Because of this property, they have similar weak interactions with the surrounding residues, as previously shown. Structural analysis showed that phosphoserine and aspartic acid had the same weak interactions with surrounding residues including Ala 115 and Lys 107. In both the mimic and modified, Glu 74 is not seen forming weak interactions, unlike it did in the unmodified enzyme. Glutamic acid is also a negatively charged molecule at pH=7, and this is why interactions between it and both phosphoserine and aspartic acid are blocked; proton transfer cannot occur between these molecules. In the PTM modified state, there is an additional interaction seen with Ile 108. Looking at the extra interaction between phosphoserine and isoleucine 108, this is because of the extra oxygen on phosphoserine’s side chain that aspartic acid doesn’t have. This negatively charged oxygen forms another ionic interaction with the positively charged NH3 group in isoleucine 108.

1. ![Structures of aspartic acid and phosphoserine at physiological pH](images/Phosphoserine_aspartic_acid_structures.png)


### Colab notebooks

![Colab 1](data/Colab1/Copy_of_NMA_MDanalysis.ipynb)

![Colab 2](data/Colab2/Copy_of_Docking_converter.ipynb)


## Authors

Morgan Rosenkrantz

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

* MDH1 malate dehydrogenase 1 [Homo sapiens (human)] - Gene - NCBI. Nih.gov. !(https://www.ncbi.nlm.nih.gov/gene/4190#gene-expression)

* Haddad, A.; Mohiuddin, S. S. Biochemistry, citric acid cycle. National Library of Medicine. !(https://www.ncbi.nlm.nih.gov/books/NBK541072/)

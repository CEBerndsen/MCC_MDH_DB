# Cyclospora cayetanensis L-lactate dehydrogenase
# A0A6P5WFA9

## Description of the protein 

Describe LDH and what is known about the protein and its biochemistry: Lactate dehydrogenase (LDH) plays a role in the anaerobic metabolic pathway where it catalyzes lactate conversion to pyruvate and pyruvate back to lactate as well as Nicotinamide Adenine Dinucleotide [H+] (NAD+) to 1,4-Dihydronicotinamide adenine dinucleotide (NADH) and NADH to NAD+. This enzyme allows glycolysis to occur when there are low oxygen levels and supports metabolism of lactate when levels are high, so LDH can oxidize NADH to NAD+, allowing glycolysis and production of ATP (Alkhatib, 2019). Human LDH also undergoes a catalytic reaction with NAD+, NADH, substrate (S)-lactate, and pyruvate. The parasite LDH plays a role in the same reversible catalytic mechanism as the human LDH with NAD+, NADH, lactate, and pyruvate. 


1. image of the protein with annotations
![Dimer structure of L-lactate dehydrogenase with annotated amino acids and their functions.](images/Annotated_parasite_LDH.png)

## Comparison of the protein with the human isoforms
2. alignment figure
![Superimposed image of our L-lactate dehydrogenase with human LDH chains A-D](images/Alignment_Parasite_Human_Isoforms.png)

3. image(s) different sites
![Pockets for L-lactate dehydrogenase. Pocket 1 will be visualized as a RED sphere. Pocket 5 will be visualized as an ORANGE sphere. Pocket 2 will be visualized as a BLUE sphere.](images/Parasite_Pockets.png)

3. image(s) different sites
![Pockets for Human LDH. Pocket 1 will be visualized as a RED sphere. Pocket 2 will be visualized as an ORANGE sphere. Pocket 8 will be visualized as a BLUE sphere.](images/Human_Pockets.png)

## Predicted druggable site
4. Annotated image(s) of druggable site comparison
![Alignment of our protein monomer and human LDH in Mol*, showing the pockets. The green structure is our protein with the purple being pocket 1. The orange structure is the human LDH with the blue being pocket 9.](images/Aligned_Human_Parasite_Pockets.png)



## GNINA data

5. Table of relevant interaction data
![GNINA output of the fragment library hits for the 3 highest-affinity molecules for the parasite LDH.](images/Fragment_Top_Hits.png)

5. Table of relevant interaction data
![4 human LDH isoform (Chains A-D) sequences with Parasite LDH sequence, L-lactate dehydrogenase](images/alignment_gray_with_adjusted_dimensions.png)

6. Image of initial molecule bound to non-human protein
![Parasite LDH with the ligand quinolene before being modified in DeepFrag.](images/intial_molecule.png)

7. Images showing the new molecules from DeepFrag and GNINA workflow
![DeepFrag altered Quinolene Ligand with Human LDH structure. Generated from GNINA](images/DeepFrag_NewMolecule_Human_GNINA.png)

7. Images showing the new molecules from DeepFrag and GNINA workflow
![DeepFrag altered Quinolene Ligand with Parasite LDH structure. Generated from GNINA](images/DeepFrag_NewMolecule_Parasite_GNINA.png)

8. Images showing human and non-human protein bound to ultimate molecule
![Parasite LDH and the ligand quinolene interactions. Hydrogen bonds formed with Asp 34, Arg 152, and His 176](images/Annotated_Parasite_Target_Ligand.png)

8. Images showing human and non-human protein bound to ultimate molecule
![Human LDH and the ligand quinolene. Note there are no interactions.](images/human_ultimate.png)


9. Table of final affinities
![Image of the affinity scores from GNINA for human LDH (A) and our protein LDH (B). Showing human LDH with a lower affinity than our protein LDH.](images/Fragment_Quinolene_Affinities_Parasite&Human.png)

## Conclusions and key takeaways
Quinolene has a moderate binding preference for Cyclospora cayetanensis LDH instead of with Human LDHA. This can be seen when comparing the GNINA affinity scores from the Pocketeer outputs, which show that the human and parasite pockets don't share the same residues. This is supported by quinolene having a stronger affinity in the parasite LDH, which was -5.96 kcal/mol, than human LDH, which was -4.54 kcal/mol. Additionally, the quinolene ligand was modified in DeepFrag to allow for the drug to have stronger interactions with the parasite LDH ligand than the human LDH ligand in the host. 


## Author

Contributor names: Emilee Smith


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

# Cyclospora cayetanensis lactate dehyrogenase
# A0A6P6RRJ7


## Description of the protein 

Lactate dehydrogenase (LDH) is an enzyme with key influence on metabolism with a reaction that reversibly turns lactate into pyruvate. During anaerobic respiration, NADH accumulates in glycolysis, but LDH is able to convert pyruvate back into lactate, simultaneously regenerating NAD⁺ to allow the glycolytic pathway to continue (Jakubowski & Flatt, 2018). When under aerobic conditions, the pyruvate formed can be turned into acetyl-CoA to feed into the Citric Acid Cycle for generation of ATP (Liu et al., 2016).


1. Cyclospora LDH dimer with annotated features
![Figure of Cyclospora LDH dimer showing termini of chains A and B, the dimer interface, and relation of the target pocket (pink) to the whole dimer.](images/cyclo_dimer_pocket_model.png)

## Comparison of the protein with the human isoforms
2. Alignment of Cyclospora LDH (green), LDHA (blue), LDHB (orange), and LDHC (yellow) with possible unique region in Cyclospora highlighted
![This figure shows 4 LDH structures including Cyclospora LDH (green), human LDHA (blue), LDHB (orange), and LDHC (yellow) all superposed. There is a section of loop in the Cyclospora structure highlighted in lime green that stands out as unique from the human structures.](images/4_aligned_structures_loop.png)

3. Image of top pockets by Pocketeer with top pocket in red, second in orange, and third in blue.
![This figure shows the top 3 pockets in the Cyclospora LDH monomer as identified by Pocketeer. The red sphere was the top pocket, followed by orange, then blue.](images/top3_pocketeer.png)
## Predicted druggable site
4. Aligned LDHA and Cyclospora monomers with highlighted potential pocket region based on sequence alignment and features. Monomers colored by hydrophobicity.
![Close-up MolStar alignment of the identified region in LDHA and Cyclospora LDH monomers colored by hydrophobicity. More hydrophobic amino acids are colored in shades of green (green) and polar or charged amino acids are colored in reds (red). Asp95 is annotated for reference. Differences in secondary structure are notable with a stretch of beta sheet in LDHA and complete loop in Cyclospora.](images/hydrophobicity_ldha_cyclo_pocket.png)



## GNINA data

5. Table representing binding affinities of initial ligand and DeepFrag Ligand A as quantified by GNINA.
![Table showing the binding affinities presented by GNINA between the initial ligand quinoline with Cyclospora and the DeepFrag generated Ligand A with both Cyclospora and LDHA. Quinoline had a best affinity of -4.94, Ligand A with Cyclospora had a best affinity of -5.32 and with LDHA a -5.51. The CNN affinity in that order was 3.45, 3.76, and 3.61.](images/affinity_table.png)


6. Structure of Ligand A from DeepFrag and GNINA workflow
![This image shows the structure of Ligand A generated through DeepFrag.](images/new_ligand_structure.png)

7. Boltz-generated complex showing Ligand A interacting with Cyclospora LDH monomer within pocket. Notable amino acids in Cyclospora LDH annotated for weak interactions.
![Boltz-generated structure in MolStar depicting Ligand A interacting with amino acids in the binding pocket.](images/molstar_pocket_ligandAcomplex.png)


8. Images showing Cyclospora LDH and human LDHA bound to Ligand A superposed. Notable amino acids in LDHA labelled for weak interactions.
![Boltz-generated complexes of Ligand A bound to Cyclospora LDH and superposed over the Ligand A and LDHA complex. Interactions with LDHA amino acids are depicted with notable amino acids labelled.](images/ligandA_cyclo_LDHA.png)


## Conclusions and key takeaways
This ligand would not be an effective drug because of its ability to not only disrupt Cyclospora metabolism, but also the metabolism of human cells through the same mechanism.In an ideal outcome, the affinity of the chosen ligand would be significantly more negative when combined with Cyclospora LDH compared to LDHA so that if used as a treatment, the drug would selectively target Cyclospora metabolism, leaving human cells unaffected.

Because Ligand A competes with NADH for the pocket in LDH, Ligand A has the potential to disrupt Cyclospora metabolism through competitive inhibition. Asp40’s deprotonated carboxylic acid typically forms two hydrogen bonds from its negatively charged oxygens to the ribose hydroxyls on NADH. This specific binding site would be effectively disrupted and prevent proper positioning of the substrate. Without NADH able to bind properly, conformational binding couldn’t occur for pyruvate to bind and the reaction would be inhibited. However, to test selectivity, Ligand A was run through GNINA with LDHA, and Ligand A was found to have an affinity of -5.51 in human LDHA compared to Cyclospora (-5.32), rendering it non-selective.


## Jenna Massar

## Date
12/11/2026


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Fallingborg J. Intraluminal pH of the human gastrointestinal tract. Dan Med Bull. 
1999;46(3):183-196.
 
This resource was used to identify the pH of the small intestine to understand the environment in which amino acids in the enzyme exist. 
* Jakubowski, H., & Flatt, P. (2018). Bioenergetics and Metabolism. In Fundamentals of 
Biochemistry: II (V). LibreTexts. https://bio.libretexts.org/Bookshelves/Biochemistry/Fundamentals_of_Biochemistry_(Jakubowski_and_Flatt)/02%3A_Unit_II-_Bioenergetics_and_Metabolism/13%3A_Glycolysis_Gluconeogenesis_and_the_Pentose_Phosphate_Pathway/13.01%3A_Glycolysis

The reversible reaction of LDH and mechanism are depicted and described in this source. It discusses how LDH regenerates NAD⁺ supply to keep glycolysis going and maintain a metabolic steady-state. 
* J. D. Hunter, "Matplotlib: A 2D Graphics Environment", Computing in Science & Engineering, 
vol. 9, no. 3, pp. 90-95, 2007

Resource referenced in use of LDH isoforms and sequence alignment colab with BioTite package.
* Kunzmann, P., Müller, T. D., Greil, M., Krumbach, J. H., Anter, J. M., Bauer, D., Islam, F., 
Hamacher, K., "Biotite: new tools for a versatile Python bioinformatics library," BMC Bioinformatics, vol. 24, pp. 1--19, June 2023. doi: 10.1186/s12859-023-05345-6

Resource referenced in use of LDH isoforms and sequence alignment colab.
* Liu, S., Wang, L., Zheng, H., Xu, Z., Roellig, D. M., Li, N., Frace, M. A., Tang, K., Arrowood, 
M. J., Moss, D. M., Zhang, L., Feng, Y., & Xiao, L. (2016). Comparative genomics reveals Cyclospora cayetanensis possesses coccidia-like metabolism and invasion components but unique surface antigens. BMC genomics, 17, 316. https://doi.org/10.1186/s12864-016-2632-3

This resource defines Cyclospora LDH as an enzyme important to anaerobic metabolism in particular. It reports finding that the parasite Cyclospora is also capable of utilizing aerobic metabolism.
* Mathison, B. A., & Pritt, B. S. (2021). Cyclosporiasis-Updates on Clinical Presentation, 
Pathology, Clinical Diagnosis, and Treatment. Microorganisms, 9(9), 1863. https://doi.org/10.3390/microorganisms9091863

Information on the clinical presentation of Cyclosporiasis and how the parasite infects the human body physiologically was summarized.
* McNutt, A. T.; Francoeur, P.; Aggarwal, R.; Masuda, T.; Meli, R.; Ragoza, M.; Sunseri, J.; Koes, 
D. R. GNINA 1.0: Molecular Docking with Deep Learning. J. Cheminform. 2021, 13 (1), 43. https://doi.org/10.1186/s13321-021-00522-2.

This colab was utilized to identify potential ligands that could fit into a pocket in the monomer. It provided a list of ligands with associated affinities for a pocket that could be downloaded and imported into DeepFrag for modification.
* Passaro, S., Corso, G., Wohlwend, J., et al. (2025).
Boltz-2: Towards Accurate and Efficient Binding Affinity Prediction. bioRxiv.
https://doi.org/10.1101/2025.06.14.659707

The Boltz colab allowed the combination of the newly generated ligand with each Cyclospora and human LDH monomer. These AI-generated files could be placed into MolStar for visualization.
* Saberi Fathi SM, Tuszynski JA. A simple method for finding a protein's ligand-binding pockets. 
BMC Structural Biology 14, 18 (2014). https://doi.org/10.1186/1472-6807-14-18

This Pocket Finder colab identified potential pockets in the monomer and quantitatively described their ability to bind. Amino acids of each pocket were also generated.
* UniProt. (n.d.) UniProt. UniProt. Retrieved December 9, 2026, from 
https://www.uniprot.org/uniprotkb/A0A6P6RRJ7/entry

This database provided amino acids involved in binding sites of the Cyclospora LDH enzyme.
* Wohlwend, J., Corso, G., Passaro, S., et al. (2024).
Boltz-1: Democratizing Biomolecular Structure Prediction. bioRxiv.

The Boltz colab allowed the combination of the newly generated ligand with each Cyclospora and human LDH monomer. These AI-generated files could be placed into MolStar for visualization.

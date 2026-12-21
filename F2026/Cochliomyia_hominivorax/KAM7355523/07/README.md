---

editor_options: 
  markdown: 
    wrap: 72
---

# Malate Dehdyrogenase (*Chochliomyia species*)

# GenBank number: KAM7355523.1
Parasite MDH: GenBank protein KAM7355523.1 (locus tag ACRADG_001551; labeled "ACRADG" in the Pocketeer files). [NCBI record](https://www.ncbi.nlm.nih.gov/protein/KAM7355523.1). Human comparators: MDH1 (cytosolic) and MDH2 (mitochondrial).

## Description of the protein
ACRADG_001551 is a dehydrogenase protein derived from body tissue found in *Cochliomyia homnivorax*,or the New World Screw-worm that has not been widely analyzed or studied in published material. ACRADG has 337 residues and is similar to malate dehydrogenase found in humans. Human MDH has two isoforms, one found in the cytosol(MDH1) and the other found in mitochondria (MDH2). MDH participates in the citric acid Krebs cycle and produces NADH from NAD+ by using malate as a primary substrate. MDH is usually a dimer with an N-terminal Rossman fold that binds NAD+ and a C-terminal containing catalytic residues.



1.ACRADG malate dehydrogenase dimer with the dimer interface, subunits, and termini labeled
![ACRADG malate dehydrogenase dimer with the dimer interface, subunits, and termini labeled](images/ACRADG_dimer.png)

## Comparison of the protein with the human isoforms

2.  Alignment of sequence ACRADG with human MDH2 and human MDH1 
![alignment table](images/Alignment.png)

3.  Structural alignment of ACRADG(Yellow), with MDH1(red) and MDH2(blue) 
![alt text](images/model_alignment_labeled.png) \
## Predicted druggable site
Pocket 6 was chosen as it is large enough to dock fragments (volume 2,353) and is mostly hydrophobic (12 of 17 lining residues) with a few polar groups, which suits small-molecule binding. It also differs from the closest human pocket (MDH2 pocket 5) in size, about 60% larger, and in charge. It has no acidic residues, while the MDH2 pocket has one acidic and three basic residues. These differences give a basis for selectivity over the human isoforms.

4. Pocket 6 (centroid x = 2.80, y = -11.92, z = -8.21) with lining residues labled: Ala40, Met43, Leu44, Leu173, Met176, Arg177, Ala180, Val181, Arg230, Ile231, Ser234, Pro235, Ile236, Leu244, Ser245, Ala247, Tyr248. 
![alt text](images/pocket6.png)

## GNINA data

5.  Fragments from common fragments were docked into parasite pocket 6 with GNINA. Results are sorted by best affinity (most negative first).
 
| Index | Compound | Best affinity (kcal/mol) | CNN pose score | CNN affinity (pK) | CNN VS score |
|---|---|---|---|---|---|
| 0 | benzoic_acid | -4.61 | 0.7785 | 2.62 | 2.0376 |
| 1 | quinoline | -4.54 | 0.8198 | 3.49 | 2.8594 |
| 2 | benzenesulfonamide | -4.43 | 0.7680 | 3.14 | 2.4107 |
| 3 | trifluoromethylbenzene | -4.40 | 0.8141 | 2.90 | 2.3639 |
| 4 | picolinate | -4.39 | 0.8890 | 2.74 | 2.4349 |
| 5 | indole | -4.34 | 0.8531 | 3.25 | 2.7702 |
| 6 | benzimidazole | -4.26 | 0.6493 | 3.24 | 2.1033 |
| 7 | phenylurea | -4.14 | 0.7580 | 2.96 | 2.2474 |
| 8 | nicotinamide | -4.11 | 0.6823 | 3.11 | 2.1189 |
| 9 | purine | -4.02 | 0.7219 | 3.57 | 2.5775 |
| 10 | benzofuran | -3.91 | 0.7530 | 2.86 | 2.1558 |
| 11 | thiazole-4-carboxylate | -3.83 | 0.8363 | 2.78 | 2.3283 |
| 12 | tetrazole | -3.80 | 0.7068 | 2.49 | 1.7630 |
| 13 | oxamate | -3.59 | 0.7502 | 2.29 | 1.7204 |
| 14 | iodobenzene | -3.58 | 0.8124 | 3.16 | 2.5645 |
| 15 | pyridone | -3.52 | 0.8023 | 2.67 | 2.1391 |
| 16 | isoxazole | -3.47 | 0.9048 | 3.27 | 2.9553 |
| 17 | methylphosphonate | -3.46 | 0.8069 | 2.48 | 2.0032 |
| 18 | triazole | -3.22 | 0.7451 | 3.16 | 2.3545 |

**Why quinoline was chosen as the starting fragment :** Quinoline had the best balance of docking and CNN scores. Its best affinity (-4.54 kcal/mol) is second only to benzoic acid (-4.61), a difference of 0.07 kcal/mol that is within the noise of docking. Quinoline also has the highest CNN affinity prediction of any fragment (3.49 pK) and the second-highest CNN VS score (2.86), plus a good pose score (0.82). Benzoic acid ranks first on Vina affinity but scores much lower on all three CNN measures (pK 2.62, VS 2.04), so its top rank is less reliable. Quinoline is a rigid, hydrophobic bicyclic aromatic, which fits the largely hydrophobic lining of pocket 6 and gives several ring positions where DeepFrag can attach new groups. Isoxazole has the highest pose score (0.90) but binds more weakly (-3.47 kcal/mol) and is a small single ring with less room to build on.

6.  Image of quinalone bound to non-human protein ACRADG. Non-covalent interactions are represented by dotted lines  
![alt text](images/Quinoline_complex.png)

7.  Images showing the new molecules from DeepFrag and GNINA workflow from test 1 to test 4 
![alt text](images/Deepfragtests.png)

8.  Images showing human and non-human protein bound to ultimate molecule. Inferred binding was created using Boltz2. 
![alt text](images/Boltz2.png)

9.  GNINA results for the DeepFrag molecules (Test_1 to Test_4) for ACRADG and both human MDH isoforms, sorted by best affinity (most negative first). Test_1 to Test_4 build up from quinoline.
![alt text](images/Finalaffinity.png)

## Conclusions and key takeaways

The final molecule derived from quinolone is specific to the parasite dehydrogenase based on structural alignment and final affinity scores. The molecule from an interaction standpoint loses several key weak interactions from its binding to ACRADG when moved to either of the two human MDH isoforms, including 2 hydrogen bonds. Specificity was also confirmed by final affinity scores of the final molecule to each of the proteins. Affinity (kcal/mol) for ACRADG was 0.936 points better than that of MDH1 and 1.537 better than MDH2. CNN affinity was also, on average, 0.568 points better than the isoforms and CNN VS Score was, on average, 1.741 points better than the two isoforms. The final molecule's affinity to ACRADG excels in all measures compared to human MDH and further confirms specific binding to the parasite MDH.

## Author

Curtis Lee

## License

Shield: [![CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

This work is licensed under a [Creative Commons Attribution-NonCommercial 4.0 International License](https://creativecommons.org/licenses/by-nc/4.0/).

[![CC BY-NC 4.0](https://licensebuttons.net/l/by-nc/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc/4.0/)

## References

* Springer AL, Agrawal S, Chang EP. Malate dehydrogenase in parasitic protozoans: roles in metabolism and potential therapeutic applications. Essays Biochem. 2024. [DOI](https://doi.org/10.1042/EBC20230075)

* McNutt AT, Francoeur P, Aggarwal R, Masuda T, Meli R, Ragoza M, Sunseri J, Koes DR. GNINA 1.0: molecular docking with deep learning. J Cheminform. 2021;13:43. [DOI](https://doi.org/10.1186/s13321-021-00522-2)

* Green H, Koes DR, Durrant JD. DeepFrag: a deep convolutional neural network for fragment-based lead optimization. Chem Sci. 2021;12:8036-8047. [DOI](https://doi.org/10.1039/d1sc00163a)

* Minarik P, Tomaskova N, Kollarova M, Antalik M. Malate dehydrogenases - structure and function. Gen Physiol Biophys. 2002;21(3):257-265. [Link](https://typeset.io/pdf/malate-dehydrogenases-structure-and-function-1gem6kggcn.pdf)

# Parasitic lactate dehydrogenase (LDH)
# A0A6P5WFA9


## Description of the protein 

Lactate dehydrogenase (LDH) is an oxidoreductase that catalyzes the reversible conversion of pyruvate to lactate through the oxidation of NADH to NAD⁺. The regeneration of NAD⁺ allows glycolysis to continue, particularly under conditions where oxidative metabolism is limited. LDH therefore plays an important role in cellular energy production and carbohydrate metabolism. In parasites that rely heavily on glycolysis, inhibition of LDH may disrupt energy metabolism and reduce parasite survival. However, because humans also express LDH, developing an inhibitor that selectively targets the parasite protein without interfering with human LDH activity is important. LDH contains a nucleotide-binding region involved in NADH binding and a catalytic region responsible for substrate binding and conversion. The protein contains both α-helices and β-sheets that contribute to its overall three-dimensional structure. Differences in amino acid composition and binding pocket geometry between parasite and human LDH may provide opportunities for selective drug development. 


1. image of the protein with annotations
![Figure 1. Location and local structure of the selected binding pocket within the Cyclospora cayetanensis LDH dimer. The two protein subunits are displayed as green and orange ribbon representations, with the amino acid residues associated with Pocket 1 displayed as gray ball-and-stick representations. The selected residues are primarily located within the green subunit and are surrounded by α-helices, β-sheets, and connecting loops.](images/Pocket_1_Residues.png)
Figure 1. Location of Pocket 1 within the Cyclospora cayetanensis LDH dimer. Binding pocket residues are displayed in gray and are primarily located within the green subunit.

## Comparison of the protein with the human isoforms
The amino acid sequence of parasite LDH was compared with human LDHA, LDHB, LDHC, and LDHD through multiple sequence alignment. Human LDHA, LDHB, and LDHC share several conserved regions with the parasite protein, consistent with similarities in their biochemical functions. However, differences in amino acid identity and sequence length were also observed. Human LDHD showed greater sequence divergence and contained considerably more amino acids than the other proteins. LDHD is functionally distinct from the conventional L-lactate dehydrogenases and was included in the initial sequence comparison but was not carried forward into the final docking analysis.


2. alignment figure
![Figure 2. Multiple sequence alignment of parasite LDH and human LDH isoforms. The amino acid sequence of parasite LDH was aligned with human LDHA, LDHB, LDHC, and LDHD. Green shading highlights conserved or similar amino acids, while dashes represent gaps introduced during alignment.](images/Alignment_Green.png)
Figure 2. Multiple sequence alignment of parasite LDH and human LDHA, LDHB, LDHC, and LDHD. Green shading indicates conserved or similar amino acids, while dashes represent alignment gaps.


3. image(s) different sites
![Figure 3. Structural superposition of parasite LDH and human LDH isoforms in Mol*. Overlapping ribbon representations demonstrate similarities in the overall protein folds, including conserved α-helices and β-sheets. Differences in local conformation may contribute to variations in ligand binding.](images/LDH_Alignment.png)
Figure 3. Structural superposition of parasite and human LDH isoforms in Mol*. Conserved α-helices and β-sheets demonstrate structural similarities, while local conformational differences may influence ligand binding.

## Predicted druggable site
Pocketeer was used to identify potential druggable binding pockets within parasite LDH and the human LDH isoforms. Binding pockets were evaluated based on their predicted druggability, volume, amino acid composition, and potential to form favorable interactions with small molecules. A total of 28 potential binding pockets were identified within parasite LDH. Pocket 1 was selected for subsequent molecular docking and ligand development because of its relatively high predicted druggability score and large pocket volume. Pocket 1 demonstrated a predicted druggability score of 0.8356 and a volume of 5,118 Å³. Sequence comparison identified conserved residues, including His176 and Asp178, alongside differences involving Gly175, Ala179, and Met180. These differences may influence binding pocket geometry, polarity, and potential ligand selectivity.

4. Annotated image(s) of druggable site comparison
![Figure 4. Predicted druggable binding pockets in parasite LDH relative to dimer interface identified using Pocketeer. The protein is displayed as a purple ribbon representation, with the three highest-ranked predicted binding pockets represented by red, orange, and blue spheres. The pockets are located near a central region of the protein surrounded by secondary structural elements. Pocket 1, with a predicted volume of 5,118 Å³, was selected for further ligand docking and optimization.](images/Pocketeer_Predicted_Binding_Pockets.png)
Figure 4. Predicted druggable binding pockets in parasite LDH identified using Pocketeer, represented by red, orange, and blue spheres. Pocket 1, with a predicted volume of 5,118 Å³, was selected for ligand docking and optimization.



## GNINA data
GNINA was used to dock several initial molecular fragments into the selected parasite LDH binding pocket. The fragments were evaluated using predicted docking affinity, CNN pose score, CNN affinity, and CNN virtual screening score.


5. Table of relevant interaction data
![Table 1. GNINA docking results for the initial fragment library screened against parasite LDH. Fragments were ranked according to their predicted binding affinities. Benzoic acid and benzimidazole demonstrated the most favorable predicted binding energies and were selected for further ligand optimization using DeepFrag.](images/First_Deep_Frag_Run.png)
Table 1. Initial GNINA fragment screening results ranked by predicted binding affinity. Benzoic acid and benzimidazole demonstrated the most favorable binding energies and were selected for optimization.


6. Image of initial molecule bound to non-human protein
![Figure 5. Predicted binding pose of the original benzimidazole fragment within Cyclospora cayetanensis LDH prior to ligand optimization using DeepFrag. The protein is displayed as a rainbow-colored ribbon representation, with amino acid side chains shown as thin sticks and the ligand displayed in a ball-and-stick representation. Benzimidazole demonstrated a predicted GNINA binding affinity of −4.22 kcal/mol and was selected for further optimization using DeepFrag to improve its predicted binding affinity.](images/Deep_Frag_Benzim.png)
Figure 5. Predicted binding pose of the original benzimidazole fragment within parasite LDH, with the protein displayed as a rainbow ribbon and the ligand in ball-and-stick representation. Benzimidazole demonstrated a predicted binding affinity of −4.22 kcal/mol.

7. Images showing the new molecules from DeepFrag and GNINA workflow
![Figure 6. Chemical structure of the optimized benzimidazole derivative following ligand optimization using DeepFrag. The added hydroxyl (–OH) and carboxylic acid (–COOH) functional groups are highlighted in green. These modifications may provide additional opportunities for hydrogen bonding and electrostatic interactions with surrounding amino acid residues within the selected binding pocket. The SMILES string used for molecular docking was c1(ccc2[nH]cnc2c1O)C(=O)O.](Images/benzimidazole_test_3.png)
Figure 6. Optimized benzimidazole derivative with added hydroxyl (–OH) and carboxylic acid (–COOH) groups highlighted in green, potentially enhancing noncovalent interactions. SMILES: c1(ccc2[nH]cnc2c1O)C(=O)O.


8. Images showing human and non-human protein bound to ultimate molecule
![Figure 7. Structural superposition of GNINA and Boltz-2 predicted binding poses of the optimized benzimidazole derivative. Protein–ligand complexes were superposed in Mol* for (A) parasite LDH, (B) human LDHA, (C) human LDHB, and (D) human LDHC. The parasite protein structures demonstrated greater structural overlap than the human LDH structures. Differences in predicted ligand positioning were observed between the two computational methods. The GNINA ligand was not visible in the human LDHB superposition, preventing direct comparison of its predicted binding position.](images/GNINA_Boltz2_Predictions.png)
Figure 7. Structural superposition of GNINA and Boltz-2 predicted protein–ligand complexes for parasite LDH (A), human LDHA (B), LDHB (C), and LDHC (D). Differences in ligand positioning demonstrate limited agreement between the computational methods, with the GNINA ligand not visible for LDHB.


9. Table of final affinities
![Table 2. GNINA docking results following derivatization of benzoic acid and benzimidazole using DeepFrag. Predicted binding affinities and CNN scores were compared between the original fragments and their derivatives to evaluate the effects of chemical modifications on predicted binding. Benzimidazole Test 3 demonstrated the most favorable predicted binding energy and was selected for further selectivity analysis.](images/Final_Deep_Frag_Run2.png)
Table 2. GNINA docking results following DeepFrag optimization of benzoic acid and benzimidazole. Benzimidazole Test 3 demonstrated the most favorable predicted binding energy and was selected for selectivity analysis.


| Protein | GNINA affinity (kcal/mol) | CNN affinity (pK) | Boltz-2 log10(IC50 in µM) | Ligand ipTM |
|---|---:|---:|---:|---:|
| Parasite LDH | −5.34 | 3.67 | 1.9429 | 0.9101 |
| Human LDHA | −3.40 | 3.05 | 1.7228 | 0.2009 |
| Human LDHB | 0.00 | 3.14 | 2.0517 | 0.2740 |
| Human LDHC | −3.51 | 3.64 | 1.7253 | 0.2985 |

**Table 3.** Comparison of GNINA and Boltz-2 predictions for
the optimized benzimidazole derivative across parasite and
human LDH isoforms.

## Conclusions and key takeaways

The optimized benzimidazole derivative demonstrated potential selectivity for Cyclospora cayetanensis LDH, although its specificity could not be definitively established. Following optimization using DeepFrag, the predicted GNINA binding affinity improved from −4.22 kcal/mol to −5.34 kcal/mol. The optimized derivative demonstrated more favorable predicted binding to parasite LDH than to human LDHA (−3.40 kcal/mol) and LDHC (−3.51 kcal/mol). However, the unreliable docking result for human LDHB limited further comparison.

Boltz-2 predicted a substantially higher ligand ipTM score for parasite LDH (0.9101) than for the human isoforms (0.2009–0.2985), indicating greater confidence in the predicted parasite protein–ligand interface. However, the lower predicted IC₅₀ values for human LDHA and LDHC did not support parasite specificity. Structural superpositions also revealed differences in predicted ligand positioning between GNINA and Boltz-2.

Overall, the optimized benzimidazole derivative represents a promising starting point for selective inhibitor development. However, conflicting computational predictions prevent a definitive conclusion regarding specificity. Further ligand optimization and experimental validation are necessary to confirm inhibitory activity and selectivity for parasite LDH.


## Author

##### Zoe Verbanas



## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Centers for Disease Control and Prevention. “Clinical Overview of Cyclosporiasis.” CDC. [Website](https://www.cdc.gov/cyclosporiasis/hcp/clinical-overview/)

* Green, Harrison, et al. “DeepFrag: A Deep Convolutional Neural Network for Fragment-Based Lead Optimization.” Chemical Science, vol. 12, no. 23, 2021, pp. 8036–8047. [DOI](https://doi.org/10.1039/D1SC00163A)

* Liu, Shiyou, et al. “Comparative Genomics Reveals Cyclospora cayetanensis Possesses Coccidia-Like Metabolism and Invasion Components but Unique Surface Antigens.” BMC Genomics, vol. 17, 2016, article 316. [DOI](https://doi.org/10.1186/s12864-016-2632-3)

* McNutt, Andrew T., et al. “GNINA 1.0: Molecular Docking with Deep Learning.” Journal of Cheminformatics, vol. 13, 2021, article 43. [DOI](https://doi.org/10.1186/s13321-021-00522-2)

* Passaro, Saro, et al. “Boltz-2: Towards Accurate and Efficient Binding Affinity Prediction.” bioRxiv, 2025. [DOI](https://doi.org/10.1101/2025.06.14.659707)

* UniProt Consortium. L-lactate dehydrogenase, Cyclospora cayetanensis, accession A0A6P5WFA9. [UniProt](https://www.uniprot.org/uniprotkb/A0A6P5WFA9/entry)

* RCSB Protein Data Bank. Human Lactate Dehydrogenase A (LDHA), PDB ID: 4L4R. [PDB](https://www.rcsb.org/structure/4L4R)

* RCSB Protein Data Bank. Human Lactate Dehydrogenase B (LDHB), PDB ID: 1T2F. [PDB](https://www.rcsb.org/structure/1T2F)

* RCSB Protein Data Bank. Human Lactate Dehydrogenase C (LDHC), PDB ID: 8ZKJ. [PDB](https://www.rcsb.org/structure/8ZKJ)

* Mol*. Molecular Visualization and Structural Analysis Tool. [Website](https://molstar.org/)

* Pocketeer. Binding Pocket Identification and Analysis. [Google Colab](https://colab.research.google.com/drive/1icUX7TrzOza-ga1gdqwh3FDgfSwqc2St?usp=sharing)

* OpenAI. ChatGPT (GPT-6.2), 2026. Used for literature searches, coding assistance, and interpretation of computational results. [Website](https://chatgpt.com/)

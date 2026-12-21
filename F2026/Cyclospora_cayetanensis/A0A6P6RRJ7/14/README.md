# L-lactate dehydrogenase (LDH) from *Cyclospora cayetanensis*
# Target L-lactate dehydrogenase: A0A6P6RRJ7, Human LDHA: P00338


## Description of the protein 

L-lactate dehydrogenase (LDH) is an enzyme that catalyzes the reversible conversion of pyruvate to L-lactate while interconverting NADH and NAD⁺ (Pyruvate + NADH + H⁺ ⇌ L-lactate + NAD⁺). This reaction connects carbohydrate metabolism with cellular redox balance by regenerating NAD⁺, which allows glycolysis to continue when cells rely on this pathway for energy production (UniProt, A0A6P6RRJ7). The target protein investigated in this project is an LDH identified in *Cyclospora cayetanensis*, a coccidian protozoan parasite that causes cyclosporiasis, an intestinal infection transmitted through contaminated food and water. The parasite infects epithelial cells of the small intestine and can cause abdominal cramping, loss of appetite, weight loss, and fatigue (Centers for Disease Control and Prevention, n.d.). The parasite LDH structure was modeled using ESMFold2 and represented as a dimer, while human LDHA was obtained from the RCSB Protein Data Bank (PDB ID: 4OKN) and represented as a tetramer. Structural superposition in Mol* showed that both proteins share a similar overall fold and conserved residues associated with substrate recognition and catalysis, including parasite His187, Arg163, and Asn132, which correspond to human His193, Arg169, and Asn138, respectively. However, differences were also identified, including parasite Ile130 and Thr131 corresponding to human Val136 and Ser137. These substitutions may alter local interactions and the surrounding binding region, potentially providing opportunities to develop inhibitors that interact more favorably with parasite LDH while limiting interactions with human LDHA. Therefore, inhibiting parasite LDH could potentially interfere with its metabolic balance, although computational predictions alone cannot establish enzyme inhibition or therapeutic effectiveness.

1. image of the protein with annotations
![**Figure 1. Predicted three-dimensional structure of *Cyclospora cayetanensis* L-lactate dehydrogenase (LDH).** The ESMFold2-predicted LDH dimer is displayed as a cartoon, with chains A (orange) and B (green). Selected functionally important amino acid residues, including Arg100, Asp160, Arg163, and His187, are highlighted and labeled on chain A. These residues are associated with substrate binding and catalytic activity and provide structural context for the subsequent binding-pocket and inhibitor analyses.](images/LDHStructure.png)
**Figure 1. Predicted three-dimensional structure of *Cyclospora cayetanensis* L-lactate dehydrogenase (LDH).** The ESMFold2-predicted LDH dimer is displayed as a cartoon, with chains A (orange) and B (green). Selected functionally important amino acid residues, including Arg100, Asp160, Arg163, and His187, are highlighted and labeled on chain A. These residues are associated with substrate binding and catalytic activity and provide structural context for the subsequent binding-pocket and inhibitor analyses.

## Comparison of the protein with the human isoforms
2. alignment figure
![**Figure 2. Sequence and structural comparison of *Cyclospora cayetanensis* L-lactate dehydrogenase (LDH) and human lactate dehydrogenase A (LDHA).** (A) Pairwise amino acid sequence alignment of target LDH (UniProt A0A6P6RRJ7) and human LDHA (UniProt P00338), highlighting conserved and variable residues. (B) The ESMFold2-predicted *Cyclospora cayetanensis* LDH structure (orange) was superimposed with the human LDHA tetramer (PDB: 4OKN) using Mol*. Human LDHA chains A, B, C, and D are shown in dark blue, green, blue-gray, and pink, respectively. The superposition illustrates similarities in the overall protein structures and provides a basis for comparing their potential ligand-binding regions.](images/AlignmentAndSuperimposed.png)
Figure 2. Sequence and structural comparison of *Cyclospora cayetanensis* L-lactate dehydrogenase (LDH) and human lactate dehydrogenase A (LDHA).** (A) Pairwise amino acid sequence alignment of target LDH (UniProt A0A6P6RRJ7) and human LDHA (UniProt P00338), highlighting conserved and variable residues. (B) The ESMFold2-predicted *Cyclospora cayetanensis* LDH structure (orange) was superimposed with the human LDHA tetramer (PDB: 4OKN) using Mol*. Human LDHA chains A, B, C, and D are shown in dark blue, green, blue-gray, and pink, respectively. The superposition illustrates similarities in the overall protein structures and provides a basis for comparing their potential ligand-binding regions.

3. image(s) different sites
![**Figure 3. Comparison of substrate-binding and catalytic residues in *Cyclospora cayetanensis* L-lactate dehydrogenase (LDH) and human lactate dehydrogenase A (LDHA).** Close-up views of corresponding amino acid residues in the superimposed target LDH and human LDHA structures. Target LDH residues are highlighted in magenta, while corresponding human LDHA residues are highlighted in green. The comparisons include Arg100/Arg106, Asn132/Asn138, Arg163/Arg169, Asp160/Asp166, and His187/His193. These residues are associated with substrate binding and catalytic activity and illustrate similarities in the functional regions of the two proteins.](images/AminoAcids.png)
Figure 3. Comparison of substrate-binding and catalytic residues in *Cyclospora cayetanensis* L-lactate dehydrogenase (LDH) and human lactate dehydrogenase A (LDHA).** Close-up views of corresponding amino acid residues in the superimposed target LDH and human LDHA structures. Target LDH residues are highlighted in magenta, while corresponding human LDHA residues are highlighted in green. The comparisons include Arg100/Arg106, Asn132/Asn138, Arg163/Arg169, Asp160/Asp166, and His187/His193. These residues are associated with substrate binding and catalytic activity and illustrate similarities in the functional regions of the two proteins.
## Predicted druggable site

4. Annotated image(s) of druggable site comparison
![**Figure 4. Predicted ligand-binding pockets in *Cyclospora cayetanensis* LDH and human LDHA.** Pocketeer was used to identify potential ligand-binding pockets in the *C. cayetanensis* LDH structure (B) and human LDHA structure (A). Predicted pockets are represented as colored spheres: red, yeallow, and blue. In human LDHA, Pockets 4, 21, and 10 are shown in red, yellow, and blue, respectively, with Pocketeer scores of 1.00, 1.00, and 0.99. In parasite LDH, Pockets 4, 7, and 11 are shown in red, yellow, and blue, respectively, with scores of 0.99, 0.93, and 0.91. Pocket 4 was selected as the primary docking region in both proteins based on its high Pocketeer score. The additional pockets represent other high-ranking predicted binding regions and provide context for comparing potential ligand-binding sites between the two proteins.](images/Pocketeer.png)
**Figure 4. Predicted ligand-binding pockets in *Cyclospora cayetanensis* LDH and human LDHA.** Pocketeer was used to identify potential ligand-binding pockets in the *C. cayetanensis* LDH structure (B) and human LDHA structure (A). Predicted pockets are represented as colored spheres: red, yeallow, and blue. In human LDHA, Pockets 4, 21, and 10 are shown in red, yellow, and blue, respectively, with Pocketeer scores of 1.00, 1.00, and 0.99. In parasite LDH, Pockets 4, 7, and 11 are shown in red, yellow, and blue, respectively, with scores of 0.99, 0.93, and 0.91. Pocket 4 was selected as the primary docking region in both proteins based on its high Pocketeer score. The additional pockets represent other high-ranking predicted binding regions and provide context for comparing potential ligand-binding sites between the two proteins.


## GNINA data

5. Table of relevant interaction data

| Compound               | Parasite LDH affinity (kcal/mol) | Human LDHA affinity (kcal/mol) | Difference (kcal/mol) |
|:-----------------------|---------------------------------:|-------------------------------:|----------------------:|
| Quinoline              |                           -4.688 |                         -4.204 |                +0.484 |
| Benzenesulfonamide     |                           -4.638 |                         -4.191 |                +0.448 |
| Phenylurea             |                           -4.580 |                         -4.296 |                +0.284 |
| Trifluoromethylbenzene |                           -4.552 |                         -4.422 |                +0.130 |
| Nicotinamide           |                           -4.429 |                         -4.050 |                +0.380 |
| Benzofuran             |                           -4.264 |                         -4.074 |                +0.190 |
| Benzimidazole          |                           -4.241 |                         -3.930 |                +0.311 |
| Purine                 |                           -4.233 |                         -3.605 |                +0.628 |
| Benzoic acid           |                           -4.121 |                         -4.169 |                -0.047 |
| Indole                 |                           -4.057 |                         -4.091 |                -0.034 |
| Picolinate             |                           -3.817 |                         -3.889 |                -0.072 |
| Thiazole-4-carboxylate |                           -3.796 |                         -3.516 |                +0.279 |
| Pyridone               |                           -3.674 |                         -3.499 |                +0.175 |
| Iodobenzene            |                           -3.237 |                         -3.358 |                -0.121 |
| Tetrazole              |                           -2.766 |                         -2.706 |                +0.060 |
| Isoxazole              |                           -2.655 |                         -2.452 |                +0.203 |
| Triazole               |                           -2.624 |                         -2.648 |                -0.024 |
| Methylphosphonate      |                           -2.500 |                         -2.667 |                -0.167 |
| Oxamate                |                           -2.483 |                         -3.053 |                -0.570 |


6. Image of initial molecule bound to non-human protein
![**Figure 6. Initial phenylurea docking pose in *Cyclospora cayetanensis* L-lactate dehydrogenase (LDH).** The original phenylurea molecule was docked into the predicted binding region of parasite LDH using GNINA. The protein structure is displayed as a cartoon, with the docked phenylurea molecule represented as sticks. This initial docking result was used as a starting point for subsequent molecular modification using DeepFrag.](images/PhenylureaAndLDH.png)
**Figure 6. Initial phenylurea docking pose in *Cyclospora cayetanensis* L-lactate dehydrogenase (LDH).** The original phenylurea molecule was docked into the predicted binding region of parasite LDH using GNINA. The protein structure is displayed as a cartoon, with the docked phenylurea molecule represented as sticks. This initial docking result was used as a starting point for subsequent molecular modification using DeepFrag.

7. Images showing the new molecules from DeepFrag and GNINA workflow
![**Figure 7. GNINA-predicted binding poses of DeepFrag-derived phenylurea derivatives in parasite LDH and human LDHA.** The predicted binding poses of three phenylurea derivatives (O, OC, and OO) were compared in *Cyclospora cayetanensis* LDH and human LDHA. The top row shows the derivatives docked into human LDHA, while the bottom row shows the corresponding derivatives docked into parasite LDH. Ligands are displayed as sticks, with nearby amino acid residues labeled. Dashed lines and distance measurements indicate close contacts between ligand atoms and surrounding protein residues. These structural comparisons were used to examine differences in predicted ligand positioning and interactions between the two proteins.](images/Phenylurea_ON.png)
**Figure 7. GNINA-predicted binding poses of DeepFrag-derived phenylurea derivatives in parasite LDH and human LDHA.** The predicted binding poses of three phenylurea derivatives (O, OC, and OO) were compared in *Cyclospora cayetanensis* LDH and human LDHA. The top row shows the derivatives docked into human LDHA, while the bottom row shows the corresponding derivatives docked into parasite LDH. Ligands are displayed as sticks, with nearby amino acid residues labeled. Dashed lines and distance measurements indicate close contacts between ligand atoms and surrounding protein residues. These structural comparisons were used to examine differences in predicted ligand positioning and interactions between the two proteins.


8. Images showing human and non-human protein bound to ultimate molecule
![**Figure 8. Comparison of GNINA-predicted binding poses of the final phenylurea derivative in parasite LDH and human LDHA.** PhenylureaON_OO was docked into L-lactate dehydrogenase (LDH) and human lactate dehydrogenase A (LDHA) using GNINA. The ligand is displayed within each protein's predicted binding region, with nearby amino acid residues labeled. Dashed lines and distance measurements indicate the proximity of ligand atoms to surrounding amino acid residues, with distances reported in angstroms (Å). The predicted binding affinity was −5.57445 kcal/mol for parasite LDH and −0.11618 kcal/mol for human LDHA, with corresponding CNN pose scores of 0.453673 and 0.917955, respectively. These computational results allow comparison of the predicted ligand poses and docking scores between the two proteins.](images/PhenylureaON_OO.png)
**Figure 8. Comparison of GNINA-predicted binding poses of the final phenylurea derivative in parasite LDH and human LDHA.** PhenylureaON_OO was docked into L-lactate dehydrogenase (LDH) and human lactate dehydrogenase A (LDHA) using GNINA. The ligand is displayed within each protein's predicted binding region, with nearby amino acid residues labeled. Dashed lines and distance measurements indicate the proximity of ligand atoms to surrounding amino acid residues, with distances reported in angstroms (Å). The predicted binding affinity was −5.57445 kcal/mol for parasite LDH and −0.11618 kcal/mol for human LDHA, with corresponding CNN pose scores of 0.453673 and 0.917955, respectively. These computational results allow comparison of the predicted ligand poses and docking scores between the two proteins.

9. Table of final affinities

| Compound           | Parasite LDH affinity (kcal/mol) | Human LDHA affinity (kcal/mol) | Difference (kcal/mol) |
|:-------------------|---------------------------------:|-------------------------------:|----------------------:|
| PhenylureaON_*OO   |                           -5.574 |                         -0.116 |                -5.458 |
| PhenylureaON_*O    |                           -5.212 |                         -0.015 |                -5.197 |
| PhenylureaON_*OC   |                           -4.347 |                         -0.154 |                -4.193 |

## Conclusions and key takeaways
This project identified PhenylureaON_OO as the strongest candidate for further investigation based on its predicted docking affinity against parasite L-lactate dehydrogenase (LDH). GNINA predicted an affinity of −5.574 kcal/mol for PhenylureaON_OO, compared with −5.212 kcal/mol for PhenylureaON_O and −4.347 kcal/mol for PhenylureaON_OC. All three derivatives had more favorable predicted affinities against parasite LDH than human LDHA, with differences of −5.458, −5.197, and −4.193 kcal/mol, respectively. However, PhenylureaON_OO did not have the highest CNN pose score; PhenylureaON_OC scored 0.596 compared with 0.454 for PhenylureaON_OO. This demonstrates that the strongest predicted docking affinity does not necessarily correspond to the highest-scoring predicted pose.   
The results also suggest that predicted selectivity is molecule-specific because the three derivatives did not produce identical results across the two proteins. Their predicted docking affinities, pose scores, and nearby amino acid contacts varied. For example, PhenylureaON_O was positioned near Arg163 and His187 in parasite LDH, while PhenylureaON_OO was positioned near Asn132, Arg163, and His187. In comparison, PhenylureaON_OO was positioned near Arg169 and Thr248 in human LDHA. Boltz2 predictions further demonstrated differences between the derivatives: PhenylureaON_O and PhenylureaON_OC had slightly higher binary probabilities for parasite LDH, whereas PhenylureaON_OO had a higher probability for human LDHA (0.415 compared with 0.364). Therefore, the results do not consistently establish parasite-selective binding across computational methods.   
Overall, PhenylureaON_*OO is the leading candidate based on GNINA docking affinity, but its selectivity and ability to inhibit parasite LDH is still not confirmed. The differences in predicted affinities and residue contacts suggest that modifications to the molecule influence how it interacts with each protein. However, computational docking and structure predictions cannot establish actual binding, enzyme inhibition, or therapeutic effectiveness. Experimental binding and enzyme activity assays would be necessary to determine whether PhenylureaON_OO, or either of the other derivatives, can selectively inhibit parasite LDH while minimizing effects on human LDHA.


## Author

Audra Porter


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Centers for Disease Control and Prevention. (n.d.). *DPDx: Cyclosporiasis.* [Link](https://www.cdc.gov/dpdx/cyclosporiasis/)

* Centers for Disease Control and Prevention. (2026, September 18). *Clinical overview of cyclosporiasis.* [Link](https://www.cdc.gov/cyclosporiasis/hcp/clinical-overview/)

* McNutt, A. T., Francoeur, P., Aggarwal, R., Masuda, T., Meli, R., Ragoza, M., Sunseri, J., & Koes, D. R. (2021). GNINA 1.0: Molecular docking with deep learning. Journal of Cheminformatics, 13*, 43. [DOI](https://doi.org/10.1186/s13321-021-00522-2)

* Green, H., Koes, D. R., & Durrant, J. D. (2021). DeepFrag: A deep convolutional neural network for fragment-based lead optimization. *Chemical Science, 12*(23), 8036–8047. [DOI](https://doi.org/10.1039/d1sc00163a)

* Liu, S., Wang, L., Zheng, H., et al. (2016). Comparative genomics reveals *Cyclospora cayetanensis* possesses coccidia-like metabolism and invasion components but unique surface antigens. *BMC Genomics, 17*, 316. [DOI](https://doi.org/10.1186/s12864-016-2632-3)

* Passaro, S., Corso, G., Wohlwend, J., et al. (2025). Boltz-2: Towards accurate and efficient binding affinity prediction. *bioRxiv.* [DOI](https://doi.org/10.1101/2025.06.14.659707)

* Ratanghayra, N. (2024, January 8). *Understanding binding kinetics to optimize drug discovery.* Technology Networks. [Link](https://www.technologynetworks.com/tn/articles/understanding-binding-kinetics-to-optimize-drug-discovery-382373)

* UniProt. *L-lactate dehydrogenase, accession A0A6P6RRJ7.* [Link](https://www.uniprot.org/uniprotkb/A0A6P6RRJ7/entry)

* UniProt. *L-lactate dehydrogenase A, human, accession P00338.* [Link](https://www.uniprot.org/uniprotkb/P00338/entry)

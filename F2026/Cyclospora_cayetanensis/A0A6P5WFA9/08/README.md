# Cyclospora cayetanensis - Putative L-lactate dehydrogenase (LDH)
# UniProt accession: A0A6P5WFA9


## Description of the protein 

L-lactate dehydrogenase (LDH) catalyzes the reversible conversion of pyruvate and lactate using NADH and NAD+. During the reduction of pyruvate to lactate, NADH is oxidized to NAD+, helping regenerate the NAD+ needed for glycolysis. 

The assigned Cyclospora cayetanensis protein is annotated as putative LDH in UniProt. Its function has not been experimentally confirmed. Because glycolysis has been identified as a metabolic pathway in Cyclospora, I investigated this protein as a possible drug target. 


1. Annotated protein structure 

I compared the modeled Cyclospora LDH dimer with the human LDHA tetramer (PDB 4OJN). The structures shared a similar subunit fold in the superimposed region. 

![Figure 2- Human and Cyclospora LDH structural alignment](images/cyclospora_human_ldha_structure_alignment.png)

## Comparison of the protein with the human isoforms
2. Sequence alignment 

I aligned Cyclospora LDH with four human LDH-related sequences: LDHA, LDHB, LDHC, and LDHAL6B. Several residues associated with LDH catalysis were conserved, including parasite Arg152 and His176, which aligned with human LDHA Arg169 and His193.

![Figure 1 - Cyclospora and human LDH sequence alignment](images/cyclospora_human_ldh_alignment.png)

3. Comparison of different sites 

The parasite and human proteins showed conserved regions, substitutions, and gaps. These differences were examined further in the predicted binding pockets to identify amino acid properties that could influence ligand interactions. 

These differences in the predicted binding-pocket regions are illustrated in Figure 4 below. 

## Predicted druggable site
4. Annotated image(s) of druggable site comparison

Pocketeer identified Pocket 3 in isolated parasite LDH chain A. The pocket contained 20 residues and received a score of 0.596. This pocket was selected for the initial GNINA fragment screening and mapped onto the modeled dimer. 

![Figure 3- Predicted Pocket 3 in Cyclospora LDH](images/cyclospora_ldh_dimer_pocket3_overview.png)

I compared the selected parasite pocket with human LDHA Pocket 31, which received a score of 0.512 and included 7 of the 15 sequence-mappable parasite pocket positions. Parasite Leu148 and Arg152 aligned with human Leu165 and Arg169. Other positions differed, including parasite Ala234 and human Thr248. These substitutions could affect ligand interactions, although they do not establish binding selectivity. 

![Figure 4- Cyclospora and human LDHA binding-pocket residue comparison ](images/cyclospora_human_pocket_residue_comparison.png) 


## GNINA data

5. Initial fragment screening and interaction data 

I used GNINA to dock 19 initial fragments against the selected parasite LDH pocket. Phenylurea and benzoic acid were two promising fragments based on their predicted docking scores and nearby amino acid contacts. 

| Initial fragment | GNINA score (kcal/mol) | Nearby residue | Distance (Å) |
|---|---:|---|---:|
| Phenylurea | -4.91 | Ala170 backbone N | 3.12 |
| Benzoic acid | -4.80 | Ala234 backbone N | 2.85 |
| Benzoic acid | -4.80 | Phe233 backbone N | 2.88 |

The reported scores and contacts were obtained from the GNINA poses with the most favorable affinity scores. 

6. Initial molecule bound to the parasite protein

Benzoic acid was selected for modification. Its predicted GNINA binding pose placed one carboxyl oxygen near Ala234 and Phe233. 

![Original benzoic acid bound to Cyclospora LDH](images/cyclospora_benzoic_acid_gnina_pose.png)

7. DeepFrag modifications and GNINA redocking

I used DeepFrag to explore modifications to benzoic acid and phenylurea. The highest-CNN-pose-score structures were used as the DeepFrag inputs, and the modified compounds were evaluated using GNINA.

Adding a hydroxyl group at the para position of benzoic acid produced 4-hydroxybenzoic acid (4-HBA), improving the parasite docking score from -4.80 to -4.99 kcal/mol. 

Other tested modifications included hydroxyl, fluorine, chlorine, methoxy, and ethoxy substitutions.

![Modified 4-HBA bound to Cyclospora LDH](images/parasite_4hba_gnina_contacts.png)


8. Final ligand comparison in parasite and human LDH 

I selected 4-HBA for closer analysis. Its predicted docking pose showed nearby contacts with Leu119 (2.96 Å) and Arg152 (2.95 Å) in parasite LDH. In human LDHA, the measured contacts included Ser161 (2.73 Å) and Arg169 (2.94 Å). 

**Human LDHA- 4-HBA binding interactions**

![4-HBA bound to human LDHA](images/human_4hba_gnina_contacts_rerun.png)

**Cyclospora LDH- 4-HBA binding interactions**

![4-HBA bound to Cyclospora LDH](images/parasite_4hba_gnina_contacts.png)

The predicted poses showed nearby contacts in both proteins, but these distances do not establish binding strength or parasite selectivity. 

I also compared the GNINA and Boltz2 predictions of 4-HBA in parasite LDH. After aligning the protein structures using chain A, the protein RMSD was approximately 1.62 Å. The predicted ligand positions occupied similar regions but differed somewhat in orientation. 

**GNINA vs. Boltz2- Parasite LDH**

![GNINA and Boltz2 predicted positions of 4-HBA](images/parasite_4hba_gnina_boltz2_compare.png) 

For human LDHA, I compared the final GNINA pose of 4-HBA with the saved Boltz2 model. I aligned 331 corresponding Cα atoms from chain A and obtained a protein RMSD of 1.64 Å. After alignment, the centers of the two predicted ligand poses were 2.23 Å apart. This comparison describes ligand position. The saved Boltz2 results did not include affinity values, so they could not be used to assess selectivity.

9. Final GNINA docking scores

I compared six modified compounds against Cyclospora LDH and human LDHA using GNINA. The table below shows the best predicted affinity scores for each compound.

| Modified compound | Parasite LDH (kcal/mol) | Human LDHA (kcal/mol) |
|---|---:|---:|
| 4-Hydroxybenzoic acid | -4.99 | -5.32 |
| 4-Fluorophenylurea | -4.90 | -5.31 |
| 4-Methoxybenzoic acid | -4.72 | -5.23 |
| 4-Hydroxyphenylurea | -5.09 | -5.28 |
| 4-Chlorophenylurea | -4.97 | -5.06 |
| 4-Ethoxybenzoic acid | -4.72 | -5.39 |

These values represent GNINA Best Affinity docking scores, not experimentally measured binding affinities. 

Among the six modified compounds, 4-hydroxyphenylurea had the most favorable parasite score at -5.09 kcal/mol. All six compounds received more negative scores against human LDHA, but the different receptor models and docking boxes prevent a direct determination of binding selectivity. 

## Conclusions and key takeaways 

Adding a hydroxyl group to benzoic acid improved its predicted parasite GNINA docking score from -4.80 to -4.99 kcal/mol. Among the six modified compounds, 4-hydroxyphenylurea received the most favorable parasite score at -5.09 kcal/mol.

However, my results did not establish parasite-selective binding. All six compounds received more negative docking scores against human LDHA, although the different docking setups prevent a direct determination of selectivity.

Further experimental testing would be needed to determine whether these compounds inhibit parasite LDH and whether they affect parasite growth or normal human cells.

## Author

Krystiana Kingsada 


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

- Centers for Disease Control and Prevention. (2026, September 18). *Clinical overview of cyclosporiasis*. [CDC](https://www.cdc.gov/cyclosporiasis/hcp/clinical-overview/index.html)

- Green, H., Koes, D. R., & Durrant, J. D. (2021). DeepFrag: A deep convolutional neural network for fragment-based lead optimization. *Chemical Science, 12*(23), 8036–8047. [DOI](https://doi.org/10.1039/D1SC00163A)

- Jakubowski, H., & Flatt, P. (n.d.). *Fundamentals of biochemistry*. Biology LibreTexts. [Textbook](https://bio.libretexts.org/Bookshelves/Biochemistry/Fundamentals_of_Biochemistry_%28Jakubowski_and_Flatt%29)

- Kolappan, S., & Craig, L. (2014). Crystal structure of human muscle L-lactate dehydrogenase (PDB ID: 4OJN) [Data set]. Protein Data Bank. [DOI](https://doi.org/10.2210/pdb4OJN/pdb)

- Liu, S., Wang, L., Zheng, H., Xu, Z., Roellig, D. M., Li, N., Frace, M. A., Tang, K., Arrowood, M. J., Moss, D. M., Zhang, L., Feng, Y., & Xiao, L. (2016). Comparative genomics reveals Cyclospora cayetanensis possesses coccidia-like metabolism and invasion components but unique surface antigens. *BMC Genomics, 17*(1), 316. [DOI](https://doi.org/10.1186/s12864-016-2632-3)

- Lyu, J., Wang, S., Balius, T. E., Singh, I., Levit, A., Moroz, Y. S., O'Meara, M. J., Che, T., Algaa, E., Tolmachova, K., Tolmachev, A. A., Shoichet, B. K., Roth, B. L., & Irwin, J. J. (2019). Ultra-large library docking for discovering new chemotypes. *Nature, 566*(7743), 224–229. [DOI](https://doi.org/10.1038/s41586-019-0917-9)

- McNutt, A. T., Francoeur, P., Aggarwal, R., Masuda, T., Meli, R., Ragoza, M., Sunseri, J., & Koes, D. R. (2021). GNINA 1.0: Molecular docking with deep learning. *Journal of Cheminformatics, 13*(1), 43. [DOI](https://doi.org/10.1186/s13321-021-00522-2)

- Passaro, S., Corso, G., Wohlwend, J., Reveiz, M., Thaler, S., Somnath, V. R., Getz, N., Portnoi, T., Roy, J., Stark, H., Kwabi-Addo, D., Beaini, D., Jaakkola, T., & Barzilay, R. (2025). *Boltz-2: Towards accurate and efficient binding affinity prediction*. bioRxiv. [DOI](https://doi.org/10.1101/2025.06.14.659707)

- Sehnal, D., Bittrich, S., Deshpande, M., Svobodová, R., Berka, K., Bazgier, V., Velankar, S., Burley, S. K., Koča, J., & Rose, A. S. (2021). Mol* Viewer: Modern web app for 3D visualization and analysis of large biomolecular structures. *Nucleic Acids Research, 49*(W1), W431–W437. [DOI](https://doi.org/10.1093/nar/gkab314)

- UniProt Consortium. (n.d.). *L-lactate dehydrogenase—Cyclospora cayetanensis (UniProtKB accession A0A6P5WFA9)* [Protein sequence record]. UniProt. [Protein entry](https://www.uniprot.org/uniprotkb/A0A6P5WFA9/entry)

# *Cyclospora cayetanensis* L-lactate dehydrogenase
# UniProt A0A6P5WFA9

## Description of the protein 

*Cyclospora cayetanensis* is a parasite that causes cyclosporiasis, an intestinal illness acquired through contaminated food or water. The first line of treatment is trimethoprim-sulfamethoxazole (TMP-SMX), but there are quite few alternatives for those who can't take that drug. Lactate dehydrogenase (LDH) converts pyruvate to lactate while oxidizing NADH to NAD⁺, allowing glycolysis to continue producing ATP.

Studies of other related parasites (*Toxoplasma* and *Cryptosporidium*) have indicated that LDH could be a viable therapeutic target (Abdelbaset et al., 2017; Li et al., 2019). Whether LDH inhibition is effective in Cyclospora has not been established. The protein investigated in this project (UniProt: A0A6P5WFA9) is a BoltZ-predicted dimer that was produced as part of Project 2. Project 2 aimed to develop an inhibitor that would bind preferentially to Cyclospora LDH over human LDHS by exploiting differences in the binding pockets. 

1. Image of the protein with annotations
![alt text](images/cyclosporacayetanensis.LDH.dimer.png) 
**Figure 1.**  L-lactate dehydrogenase dimer. 
The structure has Molecule A on the left and Molecule B on the right. The dimer interface, which is where the two subunits contact each other, is highlighted in purple. The arrows indicate the N- and C-termini of each subunit. The structure is colored by model confidence, with dark blue indicating high confidence and yellow indicating low confidence.

## Comparison of the protein with the human isoforms
2. Alignment figure
![](images/seq_align_human_ccay.png)
**Figure 2.** Multiple sequence alignment of C. cayetanensis LDH with the four human LDH isoforms (generated with Biotite). Green shading indicates similarity.

3. image(s) different sites
![alt text](images/struct_align_ccay_1i10.png)

**Figure 3.** Superposition of the parasite model on human LDHA (1I10 chain A).

![alt text](images/pocket_1i10.png)

**Figure 4.** The human pocket, Pocketeer pocket 7.

![alt_text](images/pocket_ccay_labeled.png)

**Figure 5.** The parasite pocket, with its catalytic and substrate-positioning residues labeled. The pocket lies in the cleft between the N-terminal NAD+ binding domain and the C-terminal substrate-binding domain.
 
The two monomers superpose with an RMSD of 2.25Å (TM-score 0.9, 27% identity over 296 aligned residues. RCSB pairwise structure alignment). The fold is conserved, so there is no gross structural difference to exploit. Selectivity must come from individual side chains lining the binding pocket.

## Predicted druggable site
 
Pocketeer was run on each monomer separately.
 
| | Parasite | Human LDHA |
|---|---|---|
| Pocket | 9 | 7 |
| Score | 0.977 | 0.897 |
| Volume | 5602 Å³ | 4563 Å³ |
| Lining residues | 50 | 41 |
 
Of the 50 residues lining the parasite pocket, 21 match those lining the human pocket, and 29 differ. Leu226 has no human counterpart. The parasite pocket is larger and more hydrophobic (23 hydrophobic residues against 17). Three substitutions are chemically consequential: Ser230→Tyr246, Ala231→Thr247 and Gly102→Phe118.


4. Annotated image(s) of druggable site comparison
![alt text](images/pocketcomparisons.png)

**Figure 6.** Superimposed binding pockets with Ser230 labeled against Tyr246. The human tyrosine side chain occupies the space that is open in the parasite pocket.
 
## GNINA data

5. Table of relevant interaction data

Screening the 19-fragment library against the parasite pocket. The four metrics did not agree on a winner:
| Metric | Best compound | Value |
|---|---|---|
| Vina affinity | benzenesulfonamide | −5.41 kcal/mol |
| CNN pose score | pyridone | 0.946 |
| CNN affinity (pK) | benzenesulfonamide | 3.597 |
| CNN virtual screening score | pyridone | 3.320 |

![alt text](images/round0_leaderboard.png)
**Figure 7.** Round 0. GNINA screening leaderboard for the 19-compound fragment library against the parasite enzyme. Benzenesulfonamide leads on Vina affinity and CNN affinity.
 
Benzenesulfonamide was carried forward as it leads in both affinity measures, which are what the optimization targets.
 

6. Image of initial molecule bound to non-human protein
![alt_text](images/benzenesulfonamide_hbonds.png) 

**Figure 8.** Hydrogen bonds between benzenesulfonamide and the parasite pocket in its top-scoring GNINA pose. The sulfonamide makes contacts with Asn121 at 2.87 Å, the Val81 backbone carbonyl at 2.96 Å, the Leu119 backbone carbonyl at 3.07 Å, and the Asn96 side-chain amide at 3.30 Å.


7. Images showing the new molecules from DeepFrag and GNINA workflow
![alt text](images/molecule_evolution_3d.png)
 
**Figure 9.** The three molecules from successive rounds overlaid in the parasite pocket: benzenesulfonamide (round 0), test2 (round 1) and r2d (round 2), sharing the same anchor position.

Two rounds of DeepFrag growth were carried out. Round 1 introduced a 3-hydroxyoxindole at the para position, which improved the affinity from −5.41 to −8.33 kcal/mol. Round 2 introduced a propanoic acid at C11, giving a final affinity of −8.55 kcal/mol.
It won on all four.
 
| Round | Compound | Affinity | CNN pose | CNN affinity | CNN VS |
|---|---|---|---|---|---|
| 0 | benzenesulfonamide | −5.41 | 0.838 | 3.60 | 3.01 |
| 1 | test2 | −8.33 | 0.603 | 4.72 | 2.85 |
| 2 | r2d | −8.55 | 0.738 | 5.51 | 4.07 |
 
![alt text](images/round1_leaderboard.png)
 
**Figure 10.** Round 1. The four DeepFrag derivatives grown at C4 (test1-test4) with the parent benzenesulfonamide as a control. test2 leads at -8.33 kcal/mol.
 
![alt text](images/round2_leaderboard.png)
 
**Figure 11.** Round 2. The four compounds grown at C11 (r2a-r2d) with test2 as an internal control. r2d leads on all four metrics; test2 reproduces its round 1 score exactly.
 
![alt text.](images/r2d_hbonds.png)
 
**Figure 12.** r2d in the parasite pocket. Its carboxylate H-bonds to the backbone amides of the glycine-rich loop: Gln13 at 3.01 Å, Ile14 at 2.86 Å, Gly15 at 2.85 Å and Thr78 at 2.99 Å. These are main-chain contacts, present in human LDHA, which is why the round 2 affinity gain was not selective.

8. Images showing human and non-human proteins bound to the ultimate molecule
![alt_text](images/test2parasitevshuman.png) 
**Figure 13.** test2 docked into both enzymes after superposition. Both poses occupy the same pocket region but differ in orientation, so the preference is due to the contacts with the surrounding residues rather than binding at a different site.

9. Table of final affinities

| Compound | Parasite | Human LDHA | Difference | VS ratio |
|---|---|---|---|---|
| benzenesulfonamide | −5.41 | −5.33 | 0.07 | 1.08× |
| **test2** | **−8.33** | **−7.62** | **0.71** | **1.59×** |
| r2d | −8.55 | −8.55 | 0.01 | 1.31× |

![alt_text](images/human_leaderboard.png)
 
**Figure 14.** The same three compounds docked against human LDHA (1I10 chain A) under identical conditions. test2 drops to -7.62 against the human enzyme while r2d holds at -8.55, which is the whole selectivity result.

Boltz-2 co-folding gave the following:
 
| Complex | Predicted IC50 | P(binder) | ipTM |
|---|---|---|---|
| test2 + parasite | 51.1 µM | 0.210 | 0.918 |
| test2 + human | 28.6 µM | 0.225 | 0.715 |
| r2d + parasite | 14.4 µM | 0.409 | 0.936 |
| r2d + human | 24.0 µM | 0.334 | 0.865 |

![alt_text](images/gnina_vs_boltz_r2d.png)

**Figure 15.** GNINA pose of r2d against the Boltz-2 co-folded pose, after superposition of the two protein chains at a 0.74 Å backbone RMSD. The protein models agree, but the two methods place the ligand 8.82 Å apart, so the affinity disagreement reflects a binding-mode disagreement.

## Conclusions and key takeaways
The molecule is selective but not the most potent. Test2 prefers the parasite enzyme by 0.71 kcal/mol with a 1.59×.
virtual screening ratio and a 1.63× pose-confidence ratio. r2d binds harder to
both enzymes but discriminates between them by only 0.01 kcal/mol, which is no
difference at all.

There are a few pieces of evidence. Both enzymes were docked under identical conditions, with the same box size and parameters, and the box centered on an equivalent pocket in each protein. The selectivity has a structural basis. Test2’s oxindole packs against the
Ser230 side chain, 3.42 Å from ring carbon C6. In human LDHA, this position is
Tyr246, whose ring would occupy the space the oxindole fills. Ala231
(Thr247 in human) contacts the ligand only through its backbone carbonyl at
3.72 Å and makes very little contribution.
The same structural analysis explains the loss of selectivity in round 2. The round 2 carboxylate hydrogen bonds to the backbone amides of the...
dinucleotide-binding loop. Gly15 at 2.85 Å, Ile14 at 2.86 Å, Gln13 at
3.01 Å, rather than any side chain. The backbone amides are present in both
enzymes regardless of sequence, so the interaction is equally available in human LDHA and there's raised affinity against both.

Boltz-2’s interface confidence agrees with the GNINA pose scores, favoring the parasite complex for both compounds. The affinity module disagrees, and the differences reported fall below the 1.5 kcal/mol run-to-run variation documented for the method; the disagreement is not helpful.

The general principle this work shows is that growing toward a residue conserved between parasite and host gives you potency. Growing toward a divergent residue adds selectivity. Each of the two rounds did one or the other.

### Colab notebooks and data

- Sequence alignment: `data/colab_1/`
- GNINA docking: `data/gnina/round0/`, `round1/`, `round2/`, `human/`
- Boltz-2 co-folding: `data/boltz2/`

## Author

Rashika Tak

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Bittrich, S., Segura, J., Duarte, J. M., Burley, S. K., & Rose, Y. (2024). RCSB Protein Data Bank: Exploring protein 3D similarities via comprehensive structural alignments. Bioinformatics, 40(6), btae370. [DOI](https://doi.org/10.1093/bioinformatics/btae370). 
* Centers for Disease Control and Prevention. Clinical Overview of Cyclosporiasis. Reviewed 18 September 2026. [DOI](https://www.cdc.gov/cyclosporiasis/hcp/clinical-overview/)
* Centers for Disease Control and Prevention. Clinical Care of Cyclosporiasis. Reviewed 18 September 2026. [DOI](https://www.cdc.gov/cyclosporiasis/hcp/clinical-care/) 
* Liu, S., Wang, L., Zheng, H., Xu, Z., Roellig, D. M., Li, N., Frace, M. A., Tang, K., Arrowood, M. J., Moss, D. M., Zhang, L., Feng, Y., & Xiao, L. (2016). Comparative genomics reveals Cyclospora cayetanensis possesses coccidia-like metabolism and invasion components but unique surface antigens. BMC Genomics, 17(1), 316. [DOI](https://doi.org/10.1186/s12864-016-2632-3) 
* ​Zhang, H., Guo, F., & Zhu, G. (2015). Cryptosporidium lactate dehydrogenase is associated with the parasitophorous vacuole membrane and is a potential target for developing therapeutics. PLOS Pathogens, 11(11), e1005250. [DOI]( https://doi.org/10.1371/journal.ppat.1005250) 
* UniProt Consortium. UniProt: the Universal Protein Knowledgebase in 2025. Nucleic Acids Research. 2025;53:D609–D617.
* Kunzmann, P., Müller, T. D., Greil, M., Krumbach, J. H., Anter, J. M., Bauer, D., Islam, F., & Hamacher, K. (2023). Biotite: New tools for a versatile Python bioinformatics library. BMC Bioinformatics, 24(1), 236. [DOI](https://doi.org/10.1186/s12859-023-05345-6) 
* Hunter JD. Matplotlib: A 2D graphics environment. Computing in Science & Engineering. 2007;9(3):90–95.
* Wan, S., Zhang, X., Xue, X., & Coveney, P. V. (2026). On the reliability of AI methods in drug discovery: Evaluation of boltz-2 for structure and binding affinity prediction. arXiv. [DOI](https://doi.org/10.48550/ARXIV.2603.05532) 

**Software and structure resources**

* Abramson, J., Adler, J., Dunger, J., Evans, R., Green, T., Pritzel, A., Ronneberger, O., Willmore, L., Ballard, A. J., Bambrick, J., et al. (2024). Accurate structure prediction of biomolecular interactions with AlphaFold 3. Nature, 630, 493–500. [DOI](https://doi.org/10.1038/s41586-024-07487-w) 
* Green, H., Koes, D. R., & Durrant, J. D. (2021). DeepFrag: a deep convolutional neural network for fragment-based lead optimization. Chemical Science, 12(23), 8036–8047. [DOI](https://doi.org/10.1039/D1SC00163A) 
* Le Guilloux, V., Schmidtke, P., & Tuffery, P. (2009). Fpocket: An open-source platform for ligand pocket detection. BMC Bioinformatics, 10, 168. [DOI](https://doi.org/10.1186/1471-2105-10-168) 
* McNutt, A. T., Francoeur, P., Aggarwal, R., Masuda, T., Meli, R., Ragoza, M., Sunseri, J., & Koes, D. R. (2021). GNINA 1.0: Molecular docking with deep learning. Journal of Cheminformatics, 13(1), 43. [DOI](https://doi.org/10.1186/s13321-021-00522-2) 
* Passaro, S., Corso, G., Wohlwend, J., et al. (2025). Boltz-2: Towards Accurate and Efficient Binding Affinity Prediction. bioRxiv. [DOI](https://doi.org/10.1101/2025.06.14.659707) 
* Read, J. A., Winter, V. J., Eszes, C. M., Sessions, R. B., & Brady, R. L. (2001). Structural basis for altered activity of M- and H-isozyme forms of human lactate dehydrogenase. Proteins: Structure, Function, and Genetics, 43(2), 175–185. 
* Sehnal, D., Bittrich, S., Deshpande, M., Svobodová, R., Berka, K., Bazgier, V., Velankar, S., Burley, S. K., Koča, J., & Rose, A. S. (2021). Mol* Viewer: modern web app for 3D visualization and analysis of large biomolecular structures. Nucleic Acids Research, 49(W1), W431–W437. [DOI](https://doi.org/10.1093/nar/gkab314) 
* Wojdyr, M. (2022). GEMMI: A library for structural biology. Journal of Open Source Software, 7(73), 4200. [DOI](https://doi.org/10.21105/joss.04200)

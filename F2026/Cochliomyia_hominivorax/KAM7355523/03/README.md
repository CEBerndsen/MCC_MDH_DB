# Cochliomyia hominivorax (New World screwworm) dehydrogenase ACRADG_001551
# GenBank KAM7355523.1


## Description of the protein

ACRADG_001551 is a 337-amino-acid dehydrogenase from the New World screwworm, a fly whose larvae feed on living tissue. It is similar to malate dehydrogenase (MDH), which converts malate and NAD+ to oxaloacetate and NADH in the citric acid cycle and the malate-aspartate shuttle. The reaction is uphill (standard free energy change +29.7 kJ/mol) and runs forward in cells because citrate synthase uses up oxaloacetate and the respiratory chain reoxidizes NADH. Humans have two MDH forms, cytosolic MDH1 and mitochondrial MDH2, so an inhibitor of the parasite enzyme must spare both. No experimental structure and no inhibitor-binding site have been reported for this protein, so the work here is computational. All structures are AlphaFold3 monomer models.

1. Parasite protein with the predicted druggable site (pocket 9, pink) and the two conserved stretches (yellow)
![Parasite monomer with pocket 9 labeled](images/parasite_pocket9_location.png)

## Comparison of the protein with the human isoforms

The parasite protein is 38.6% identical to human MDH2 (128 of 332 aligned residues) and 26.6% identical to human MDH1 (79 of 297 aligned residues). The TM-score is 0.90 against MDH2 and 0.80 against MDH1, so all three share the same fold.

2. Sequence alignment of the parasite protein with human MDH2 and MDH1
![Sequence alignment](images/alignment_parasite_human.png)

3. Structural superposition of the parasite protein (green), human MDH1 (purple) and human MDH2 (orange)
![Structure superposition](images/superposition_parasite_mdh1_mdh2.png)

## Predicted druggable site

Pocket 9 was chosen from the three highest-scoring Pocketeer pockets on the parasite monomer because it is the most different from human MDH2: only 7 of its 25 lining residues (28%) are identical to the aligned MDH2 residue.

4. Pocket 9 of the parasite protein (green, pink residues) compared with the matching site in human MDH2 (orange, yellow residues)
![Pocket 9 compared with human MDH2](images/pocket9_vs_mdh2.png)

| Parasite residue | Human MDH2 residue |
|---|---|
| Lys172 | Thr171 |
| Thr175 | Ile174 |
| Met176 | Val175 |
| His191 | Ala190 |
| Thr252 | Arg257 |
| Glu289 | Leu293 |
| Phe298 | Asn302 |


## GNINA data

Nineteen fragments were docked into pocket 9 with GNINA using a 24 Å box centered on the pocket centroid (parasite 12.0, -0.5, 8.8; human MDH2 -0.8, 0.4, 13.8). Affinity is in kcal/mol, and more negative means tighter binding.

5. Key interactions of the best poses

| Ligand | Protein | Interactions |
|---|---|---|
| Benzenesulfonamide | Parasite | Hydrogen bonds to Lys172 (3.0 Å) and the backbone oxygen of Thr268 (3.2 Å); ring packs against Thr175 |
| Hydroxyl derivative | Parasite | Added hydroxyl hydrogen-bonds Asn287 (3.0 Å) and Asn196 (3.0 Å) |
| Hydroxyl derivative (Boltz2) | Human MDH2 | Hydrogen bonds to Ser261 (2.8 Å) and Glu274 (3.2 Å) in pocket 9 |
| Hydroxyl derivative (Boltz2) | Parasite | Hydrogen bonds to Arg177 (3.1 Å) and Arg230 (3.1 Å) at a site that is not pocket 9 |

6. Initial molecule (benzenesulfonamide, orange) bound to the parasite protein, affinity -4.93 kcal/mol
![Benzenesulfonamide in pocket 9](images/gnina_benzenesulfonamide_pocket9.png)

7. New molecule from the DeepFrag and GNINA workflow (hydroxyl derivative, orange), affinity -5.13 kcal/mol. The methoxy derivative scored -4.83 kcal/mol. No DeepFrag suggestion for phenylurea scored high enough to dock.
![Hydroxyl derivative in pocket 9](images/gnina_OH_derivative_pocket9.png)

8. Human and parasite protein bound to the hydroxyl derivative (Boltz2, no pocket restriction). In human MDH2 the ligand sits in pocket 9. In the parasite protein it sits at an arginine-rich site about 20 Å from pocket 9.
![Boltz2 hydroxyl derivative in human MDH2](images/boltz2_OH_human_pocket9.png)
![Boltz2 hydroxyl derivative in parasite protein](images/boltz2_OH_parasite_arg_site.png)

9. Final affinities

| Compound | Parasite GNINA | Human MDH2 GNINA | Difference (parasite minus human) |
|---|---|---|---|
| Benzenesulfonamide | -4.93 | -4.99 | +0.06 |
| + hydroxyl | -5.13 | -5.10 | -0.03 |
| + methoxy | -4.83 | Not run | Not run |
| Phenylurea | -4.52 | -3.92 | -0.60 |

| Compound | Parasite Boltz2 | Human MDH2 Boltz2 |
|---|---|---|
| + hydroxyl | 1.78 | 1.46 |
| Phenylurea | 2.17 | 1.94 |

Boltz2 values are the predicted affinity as log10(IC50 in µM), so lower means tighter binding.


## Conclusions and key takeaways

- The molecule is not specific to the parasite protein. The hydroxyl derivative binds the parasite and human MDH2 pockets equally in GNINA (-5.13 and -5.10 kcal/mol), and Boltz2 predicts slightly tighter binding to human MDH2 (1.46 against 1.78).
- Phenylurea prefers the parasite by 0.60 kcal/mol in GNINA but is the weaker binder, and Boltz2 also predicts tighter binding to human MDH2.
- Each pocket supplies similar polar contacts through different residues, so a small ligand does not exploit the sequence differences. Contacts with residues that differ, such as Lys172 and Glu289 (charged in the parasite, Thr and Leu in human MDH2), would be needed.
- Boltz2 placed the ligand at an arginine-rich site in the parasite protein and in pocket 9 in human MDH2, so the two Boltz2 models do not compare the same site.
- All results are predictions. The GNINA pose scores (0.58 to 0.66) are below the 0.7 usually taken as confident, and nothing was measured in the lab.


## Author

Justin Daly


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Berg, J. M., Tymoczko, J. L., Gatto, G. J., Jr., & Stryer, L. (2015). Biochemistry (8th ed.). W. H. Freeman.

* Centers for Disease Control and Prevention. (2026, October 29). New World screwworm outbreak: Situation summary. [Link](https://www.cdc.gov/new-world-screwworm/situation-summary/)

* Scott, M. J., et al. (2020). Genomic analyses of a livestock pest, the New World screwworm, find potential targets for genetic control programs. Communications Biology, 3, Article 424. [DOI](https://doi.org/10.1038/s42003-020-01152-4)

* The UniProt Consortium. (2026). Malate dehydrogenase, mitochondrial (UniProtKB entry P40926). [Link](https://www.uniprot.org/uniprotkb/P40926)

* Zhang, Y., Tornmalm, J., Widengren, J., Vakifahmetoglu-Norberg, H., & Norberg, E. (2017). Malate dehydrogenase 1 and 2 in the malate-aspartate shuttle. Journal of Cancer, 8(11), 2088-2096. [DOI](https://doi.org/10.7150/jca.19373)

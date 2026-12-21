# Cyclospora cayetanensis L-lactate dehydrogenase
# UniProt accession: A0A6P6RRJ7

## Description of the protein

I studied the putative L-lactate dehydrogenase (L-LDH) from *Cyclospora cayetanensis*, the parasite that causes cyclosporiasis. The enzyme sequence was 330 amino acids long. L-LDH converts pyruvate and L-lactate in either direction. When it makes lactate, it regenerates NAD+ that can be used in glycolysis. UniProt annotated His187 as the catalytic histidine in the parasite enzyme.

1. image of the protein with annotations

![Close-up of two protein backbones overlaid in Molstar: Cyclospora LDH in green and human LDHA in magenta. The arrows label three matching positions in a region annotated for NAD+ binding in Cyclospora. Ile130 lines up with Val135, Thr131 with Ser136, and Asn132 with Asn137. The ribbons follow a similar path. Both proteins have asparagine at the third position, and the other two swaps preserve similar side-chain properties.](images/residue_comparison_ldha.png)

**Figure 1. NAD+ binding region in Cyclospora LDH and human LDHA.** The green ribbon is *Cyclospora* LDH, and the magenta ribbon is human LDHA. The arrows mark three corresponding residues: Ile130 and Val135, Thr131 and Ser136, and Asn132 and Asn137. The two backbones follow a similar path through this region. Asparagine is conserved, and the other two pairs have similar side-chain chemistry. The human residue numbers are from the 4L4R structure.

## Comparison of the protein with the human isoforms

I aligned *Cyclospora* LDH with human [LDHA](https://www.uniprot.org/uniprotkb/P00338/entry), [LDHB](https://www.uniprot.org/uniprotkb/P07195/entry), [LDHC](https://www.uniprot.org/uniprotkb/P07864/entry), and [LDHD](https://www.uniprot.org/uniprotkb/Q86WU2/entry). Several residues near the catalytic and NAD-binding regions lined up with LDHA, LDHB, and LDHC. His187 in *Cyclospora* lined up with His193 in human LDHA, which was numbered His192 in the 4L4R structure. LDHD lined up poorly, so I could not confidently match one of its pockets to the parasite pocket used for docking.

2. alignment figure

![Multiple sequence alignment of Cyclospora LDH with LDHA, LDHB, LDHC, and LDHD, with similar residue positions shaded green](images/sequence_alignment.png)

3. image(s) different sites

![Chain A superposition of Cyclospora LDH and human LDHA](images/structure_overlay_ldha.png)

![Chain A superposition of Cyclospora LDH and human LDHB](images/structure_overlay_ldhb.png)

![Chain A superposition of Cyclospora LDH and human LDHC](images/structure_overlay_ldhc.png)

![Cyclospora and human LDHD monomer overlay showing limited backbone overlap](images/structure_overlay_ldhd.png)

## Predicted druggable site

Pocketeer found 12 pockets on the *Cyclospora* monomer. I chose Pocket 7 (score 0.64) because fewer of its lining positions matched the corresponding pockets in LDHA and LDHB. LDHC Pocket 9 was the closest match. In the overlay, *Cyclospora* Lys49 and LDHC Glu61 sat near one another. Their side chains typically carry opposite charges, so I looked at whether the ligand might interact differently with the two pockets.

4. Annotated image(s) of druggable site comparison

![Overlay of the residues lining Cyclospora Pocket 7 and human LDHC Pocket 9](images/pocket7_vs_ldhc_pocket9.png)

![Close-up of Cyclospora Lys49 and human LDHC Glu61 in the aligned pockets](images/pocket_side_chain_comparison.png)

## GNINA data

I screened 19 fragments at Pocket 7. Quinoline had the most favorable initial GNINA affinity, while benzenesulfonamide had the highest combined CNN virtual screening score. I chose benzenesulfonamide to modify and used DeepFrag to propose adding hydroxyl groups to the ring.

5. Table of relevant interaction data

| Ligand | GNINA affinity (kcal/mol) | CNN affinity (pK) | CNN pose score | Example contact in the annotated Molstar pose |
|---|---:|---:|---:|---|
| Parent | -4.94 | 3.51 | 0.80 | Arg31 |
| Round 1 | -5.28 | 3.63 | 0.60 | Lys49 and Met19 |
| Round 2 | -5.66 | 3.90 | 0.57 | Asp52 |
| Round 3 | -5.90 | 3.90 | 0.49 | Gly22 and possible pi stacking with Phe26 |
| Round 4 | -6.18 | 3.99 | 0.44 | Gly22 and possible pi stacking with Phe26 |
| Round 5 | -6.01 | 4.20 | 0.43 | Pose omitted from the figure series |

Round 4 had the most favorable GNINA affinity. Round 5 improved the CNN affinity, but the GNINA affinity and CNN pose score both got worse. I used round 4 for the final comparison. The Molstar figures show DeepFrag-exported poses, which can differ from the poses used for the GNINA affinity scores.

6. Image of initial molecule bound to non-human protein

![Parent benzenesulfonamide docked to Cyclospora LDH, with a possible contact near Arg31](images/gnina_cyclospora_parent.png)

7. Images showing the new molecules from DeepFrag and GNINA workflow

![Parent benzenesulfonamide structure before ring hydroxylation](images/ligand_structure_parent.png)

![Round 1 structure with one hydroxyl group](images/ligand_structure_round_01.png)

![Round 2 structure with two hydroxyl groups](images/ligand_structure_round_02.png)

![Round 3 structure with three hydroxyl groups](images/ligand_structure_round_03.png)

![Round 4 lead structure with four hydroxyl groups](images/ligand_structure_round_04.png)

![Round 5 structure with five hydroxyl groups](images/ligand_structure_round_05.png)

![Round 1 Cyclospora pose with labeled contacts near Lys49 and Met19](images/gnina_cyclospora_round_01.png)

![Round 2 Cyclospora pose with a labeled contact near Asp52](images/gnina_cyclospora_round_02.png)

![Round 3 Cyclospora pose with annotated contacts near Gly22 and Phe26](images/gnina_cyclospora_round_03.png)

![Round 4 Cyclospora pose with possible hydrogen bonding and pi stacking contacts](images/gnina_cyclospora_round_04.png)

In Molstar, the round-4 pose showed more possible hydrogen bonds than the parent pose. The parent had a possible hydrogen bond between its sulfonamide group and Arg31. In round 4, hydroxyl groups on the ring were positioned to make possible hydrogen bonds with Asp52, and I also saw a possible hydrogen bond near the backbone of Gly22. The extra hydroxyl groups may have helped the ligand make more polar contacts in this pose.

8. Images showing human and non-human protein bound to ultimate molecule

![Round 4 Cyclospora pose with possible contacts near Asp52, Gly22, and Phe26](images/gnina_cyclospora_round_04.png)

![Round 4 LDHA pose with possible hydrogen bonding near Ser38 and pi stacking with Trp250](images/gnina_human_ldha_round_04.png)

![Round 4 LDHB pose with possible hydrogen bonds near Ala252 and Tyr248 and pi stacking with Trp251](images/gnina_human_ldhb_round_04.png)

![Round 4 LDHC pose with possible hydrogen bonds near Arg99 and other labeled contacts](images/gnina_human_ldhc_round_04.png)

I also modeled the round-4 ligand with *Cyclospora* LDH and human LDHA in Boltz-2. I did not specify the GNINA pocket coordinates for those runs. The models showed different labeled contacts from the GNINA poses, including possible pi stacking with catalytic His193 in human LDHA.

![Boltz-2 Cyclospora pose with possible hydrogen bonds near Arg196 and Gly206](images/boltz2_cyclospora_round_04.png)

![Boltz-2 human LDHA pose with possible pi stacking between the ligand and catalytic His193](images/boltz2_human_ldha_round_04.png)

9. Table of final affinities

| Receptor | GNINA affinity (kcal/mol) | CNN affinity (pK) | CNN pose score |
|---|---:|---:|---:|
| *Cyclospora* LDH | -6.18 | 3.99 | 0.44 |
| Human LDHA | -5.68 | 3.89 | 0.64 |
| Human LDHB | -5.34 | 3.89 | 0.73 |
| Human LDHC | -6.11 | 4.56 | 0.72 |

| Receptor | Boltz-2 affinity score | Predicted binding probability |
|---|---:|---:|
| *Cyclospora* LDH | 1.40 | 51% |
| Human LDHA | 1.41 | 56% |

## Conclusions and key takeaways

Round 4 scored about 1.25 kcal/mol more favorably than the parent on the *Cyclospora* model. GNINA favored the parasite over LDHA and LDHB, but the LDHC score was within 0.07 kcal/mol of the parasite score. Boltz-2 gave nearly the same affinity scores for the parasite and LDHA. I found a derivative with a better parasite docking score, with limited evidence that it preferred the parasite enzyme over the human enzymes.

Colab notebooks

- Sequence alignment Colab
- Pocketeer Colab for Cyclospora
- Pocketeer Colab for LDHA
- Pocketeer Colab for LDHB
- Pocketeer Colab for LDHC
- Pocketeer Colab for LDHD
- GNINA Cyclospora Colab
- GNINA final-run Colab
- Boltz-2 Colab

## Author

Aaron Kinitz

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg

## References

- Lin, Y., Wang, Y., & Li, P. (2022). Mutual regulation of lactate dehydrogenase and redox robustness. *Frontiers in Physiology, 13*, 1038421. [10.3389/fphys.2022.1038421](https://doi.org/10.3389/fphys.2022.1038421)
- Ortega, Y. R., & Sanchez, R. (2010). Update on *Cyclospora cayetanensis*, a food-borne and waterborne parasite. *Clinical Microbiology Reviews, 23*(1), 218–234. [10.1128/CMR.00026-09](https://doi.org/10.1128/CMR.00026-09)
- *Uniprot*. (n.d.-a). UniProt. Retrieved December 11, 2026, from [https://www.uniprot.org/uniprotkb/A0A6P6RRJ7/entry](https://www.uniprot.org/uniprotkb/A0A6P6RRJ7/entry)
- *Uniprot*. (n.d.-b). UniProt. Retrieved December 11, 2026, from [https://www.uniprot.org/uniprotkb/P00338/entry](https://www.uniprot.org/uniprotkb/P00338/entry)
- *Uniprot*. (n.d.-c). UniProt. Retrieved December 11, 2026, from [https://www.uniprot.org/uniprotkb/P07195/entry](https://www.uniprot.org/uniprotkb/P07195/entry)
- *Uniprot*. (n.d.-d). UniProt. Retrieved December 11, 2026, from [https://www.uniprot.org/uniprotkb/P07864/entry](https://www.uniprot.org/uniprotkb/P07864/entry)
- *Uniprot*. (n.d.-e). UniProt. Retrieved December 11, 2026, from [https://www.uniprot.org/uniprotkb/Q86WU2/entry](https://www.uniprot.org/uniprotkb/Q86WU2/entry)

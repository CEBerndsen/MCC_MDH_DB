# Cyclospora cayetanensis L-lactate dehydrogenase (LDH)
# UniProt: A0A6P5WFA9

## Description of the protein

L-lactate dehydrogenase catalyzes the reversible conversion of pyruvate to lactate, regenerating NAD⁺ from NADH and supporting glycolytic ATP production. The target protein from *Cyclospora cayetanensis* contains 317 amino acids. This apicomplexan parasite infects intestinal epithelial cells and causes cyclosporiasis. LDH is a potential therapeutic target because disrupting NAD⁺ regeneration may impair parasite energy metabolism.



## Comparison of the protein with the human isoforms

Sequence alignment of parasite LDH with human LDHA, LDHB and LDHC shows conserved regions as well as substitutions and gaps. Structural alignment with human LDHA (PDB 4OKN) shows a similar overall fold; the report records a chain alignment RMSD of 2.18 Å. The parasite structure is dimeric, and the human docking structure is tetrameric.

![Multiple sequence alignment of parasite LDH and human LDHA, LDHB and LDHC](images/alignment.png)



## Predicted druggable site

Pocketeer identified a central pocket near the parasite dimer interface, surrounded by alpha helices, beta sheets and loops. The report records a pocket score of 0.9992 and volume of 9,061.63 Å³. The human reference also contains a central predicted pocket. Differences in pocket geometry, residue chemistry and subunit arrangement may influence ligand binding.





## GNINA data

### Initial fragment screening

| Fragment | Predicted affinity (kcal/mol) |
| --- | ---: |
| Picolinate | -5.75 |
| Benzenesulfonamide | -5.58 |
| Phenylurea | -5.32 |
| Benzoic acid | -5.11 |

Picolinate was selected for derivatization. Its carboxyl group participates in predicted hydrogen-bonding interactions with surrounding parasite LDH residues.

![GNINA predicted interactions of picolinate with parasite LDH](images/GNINA_Parasite_Picolinate_Interactions.png)

### DeepFrag derivatization and final docking

DeepFrag was used to add a carboxamide group to picolinate, introducing additional hydrogen-bond donor and acceptor sites. GNINA docking predicted improved binding to both parasite and human LDH.

![Original picolinate ligand in the parasite complex](images/GNINA_Parasite_Picolinate_Ligand.png)

![Picolinate carboxamide ligand in the parasite complex](images/GNINA_Parasite_Picolinate_carboxamide_Ligand.png)

![Predicted interactions of picolinate carboxamide with parasite LDH](images/GNINA_Parasite_Picolinate_carboxamide_Interactions.png)

![Predicted interactions of picolinate with human LDHA](images/GNINA_Human_Picolinate_Interactions.png)

![Predicted interactions of picolinate carboxamide with human LDHA](images/GNINA_Human_Picolinate_carboxamide_Interactions.png)

| Compound | Parasite LDH (kcal/mol) | Human LDHA (kcal/mol) |
| --- | ---: | ---: |
| Picolinate | -5.74 | -5.25 |
| Picolinate carboxamide | -6.16 | -6.55 |

### GNINA and Boltz2 comparison

Structural overlays were used to visually compare predicted complexes. The parasite structure is dimeric, and the human docking structure is tetrameric.

![GNINA and Boltz2 overlay for parasite LDH with picolinate](images/Parasite_Picolinate_GNINA_Boltz2_Overlay.png)

![GNINA and Boltz2 overlay for parasite LDH with carboxamide](images/Parasite_Carboxamide_GNINA_Boltz2_Overlay.png)

![GNINA and Boltz2 overlay for human LDH with picolinate](images/Human_Picolinate_GNINA_Boltz2_Overlay.png)

![GNINA and Boltz2 overlay for human LDH with carboxamide](images/Human_Carboxamide_GNINA_Boltz2_Overlay.png)

## Conclusions and key takeaways

The original picolinate showed a small predicted preference for parasite LDH. Derivatization improved predicted affinity for both enzymes, with a greater improvement for human LDHA. Picolinate carboxamide is not an ideal candidate because it did not improve parasite selectivity. Further experimental validation is needed.

## Computational data and notebooks

- [AlphaFold3 structures](data/AlphaFold3/)
- [Pocketeer and initial screening results](data/Pocketeer/)
- [Final docking results](data/Final%20Docking/)
- [Boltz2 results](data/Boltz2/)
- Sequence alignment notebook
- Pocketeer notebook
- Pocket Finder notebook
- Initial GNINA screening notebook
- Final GNINA docking notebook
- Boltz2 notebook

## Author

Daniela Colon

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Bostancioglu, S. M., & Mutlu, O. (2025). Exploring novel inhibitors for Babesia bigemina lactate dehydrogenase: A computational structural biology perspective. Parasitology Research, 124(1), Article 1. [DOI](https://doi.org/10.1007/s00436-024-08433-5)

* Dubey, J. P., Khan, A., & Rosenthal, B. M. (2022). Life cycle and transmission of Cyclospora cayetanensis: Knowns and unknowns. Microorganisms, 10(1), Article 118. [DOI](https://doi.org/10.3390/microorganisms10010118)

* McCaughan, K. J., & Kniel, K. E. (2026). Current knowledge and future directions for Cyclospora cayetanensis research and its surrogates. Comprehensive Reviews in Food Science and Food Safety, 25(1), Article e70327. [DOI](https://doi.org/10.1111/1541-4337.70327)

* UniProt. (n.d.). L-lactate dehydrogenase (A0A6P5WFA9). UniProtKB. Retrieved December 9, 2026, from https://www.uniprot.org/uniprotkb/A0A6P5WFA9/entry

* Kolappan, S., & Craig, L. (2014). Crystal structure of human muscle L-lactate dehydrogenase, ternary complex with NADH and oxalate (PDB ID: 4OKN) [Data set]. Protein Data Bank. [DOI](https://doi.org/10.2210/pdb4OKN/pdb)

* OpenAI. (2026). *ChatGPT*. https://chatgpt.com/ — Used to assist with computational troubleshooting, interpretation, and report organization.

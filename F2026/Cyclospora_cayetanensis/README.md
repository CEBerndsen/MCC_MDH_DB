# *Cyclospora cayetanensis* projects

Student projects from the F2026 biochemistry course: computational drug design against reported **malate dehydrogenase or** **L-lactate dehydrogenases (LDH)** of *Cyclospora cayetanensis*, the apicomplexan parasite that causes cyclosporiasis in humans. Each project follows the course pipeline: sequence alignment → pocket detection (PocketEER) → molecular docking (GNINA) → fragment generation (DeepFrag) → structure/affinity prediction (Boltz-2) → visualization (Mol\*). Human LDH isoforms (LDHA, LDHB, LDHC, LDHD) or MDHs were used as selectivity controls.

## Target sequences

| Folder | Identifier | Source organism | Protein |
|------------------|------------------|------------------|------------------|
| `A0A6P5WFA9/` | A0A6P5WFA9 (TrEMBL) | *Cyclospora cayetanensis* | L-lactate dehydrogenase, 317 aa |
| `A0A6P6RRJ7/` | A0A6P6RRJ7 (TrEMBL) | *Cyclospora cayetanensis* | L-lactate dehydrogenase, 330 aa |

Projects are numbered alphabetically by student surname within each sequence folder. Project folders contain only the project's `README.md`, the figures it references, and curated `data/` (tabular results, sequences, and top-ranked poses). Student names appear only inside each project's README.

## Project index

| Project | Target sequence | Source organism | Top-hit SMILES |
|------------------|------------------|------------------|------------------|
| 01 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `NC(=O)c1ccc(C(=O)O)nc1` |
| 02 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `c1(ccc(cc1)Cc1cc(cc(N)n1)CC1=CC=CC=C1)S(=O)(=O)N` |
| 03 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | — |
| 04 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `NC(=O)Nc1ccc(cc1)C(=O)[O]` |
| 05 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | — |
| 06 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `NC(=O)Nc1ccccc1O` |
| 07 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `NC(=O)c1cccnc1` |
| 08 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `O=C(O)c1ccc(OC)cc1` |
| 09 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `NS(=O)(=O)c1ccc(-c2cnc3c(c2)CCC(=O)N3)cc1` |
| 10 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `NS(=O)(=O)c1cccc(NCC(=O)O)c1` |
| 11 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `FC(F)(F)c1cccc(C(=O)O)c1` |
| 12 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `C1=CC=C2C(=C1)C=C(C(=O)N2)O` |
| 13 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `NS(=O)(=O)c1ccccc1` |
| 14 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `[C@]1(O)(C(=O)Nc2c1cccc2)c1c(cc(cc1)S(=O)(=O)N)CCC(=O)O` |
| 15 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `c1(ccc2[nH]cnc2c1O)C(=O)O` |
| 16 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `NS(=O)(=O)c1ccc(cc1)OCC1=CC(=CC(=N)N1)C` |
| 17 | A0A6P5WFA9 (TrEMBL) | Cyclospora cayetanensis | `NS(=O)(=O)c1ccccc1` |
| 01 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | `CC(CO)Oc1ccc2nc[nH]c2c1` |
| 02 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | `c1(c2c(ncn1)[C@H]([C@@H]([C@@H]2CCc1cc(cc(N)n1)C)O)O)c1cc(cc2c1ncc(c2)C)c1c2c(ncn1)[C@H](C[C@@H]2C)O` |
| 03 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | `c1cn[nH]n1` |
| 04 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | — |
| 05 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | `FC(F)(F)c1ccccc1` |
| 06 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | `O([C@@]1(O)C(=O)N(c2c1cccc2O)C)c1c(cccc1)S(=O)(=O)N` |
| 07 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | `c1(ccc(cn1)O)C(=O)O` |
| 08 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | `O=C(O)c1ccccn1` |
| 09 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | `O=C(O)c1ccccn1` |
| 10 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | — |
| 11 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | `c1ccc2ncccc2c1` |
| 12 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | `c1ccc2ncccc2c1` |
| 13 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | `c1(c(cc(cc1)C(=O)O)O)S(=O)(=O)N` |
| 14 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | `c1ccc2ncccc2c1` |
| 15 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | `[C@]1(O)(C(=O)Nc2c1cccc2)c1c(nc2-c(ncn2)[nH]1)C` |
| 16 | A0A6P6RRJ7 (TrEMBL) | Cyclospora cayetanensis | `NC(=O)Nc1ccccc1O` |

*Note:* project A0A6P5WFA9/07 cites the equivalent TrEMBL entry A0A1D3CZ24; the two accessions share an identical 317-aa sequence.

## Data conventions

- `data/` preserves the student's original sub-folder structure where present.
- `data/from_archives/` contains tabular files (score tables, SMILES lists) extracted from the students' ZIP/TAR.GZ archives; the archives themselves were not kept.
- Docking pose structures are capped at the top 5 ranked per project.
- Top-hit SMILES in the index are the best-scoring final molecules reported in each project's own results tables; "—" indicates the project's tables contained no machine-readable scores.

> **Note:** All docking, fragment-generation, and binding-affinity results in this repository are **computational predictions** (GNINA, DeepFrag, Boltz-2), not experimental measurements. They are intended for educational comparison and hypothesis generation only.

## Companion repository

The parallel student projects targeting Cochliomyia hominivorax (screwworm) malate dehydrogenase are in the [Cochliomyia_hominivorax](../Cochliomyia_hominivorax) repository.

## License

This work is licensed under a [Creative Commons Attribution-NonCommercial 4.0 International License](https://creativecommons.org/licenses/by-nc/4.0/).

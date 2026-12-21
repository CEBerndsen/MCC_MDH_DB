# Cyclospora cayetanensis — L-lactate dehydrogenase (LDH)
# UniProt: A0A6P5WFA9

## Description of the protein

L-lactate dehydrogenase catalyzes the reversible conversion of pyruvate to L-lactate, coupled to oxidation of NADH to NAD+. Regeneration of NAD+ supports glycolysis. Cyclospora cayetanensis is a parasite that causes cyclosporiasis. Inhibiting its LDH could interfere with energy metabolism, although this has not been experimentally demonstrated in this project. The target sequence was identified from the UniProt FASTA record A0A6P5WFA9. The project investigated a potential selective inhibitor using structural comparison and computational docking.

**1. Image of the protein with annotations**



Chain A is green and chain B is orange. The N- and C-termini and dimer interface are annotated.

## Comparison of the protein with the human isoforms

**2. Alignment figure**



Human LDHA (P00338), LDHB (P07195), and LDHC (P07864) were compared with the parasite enzyme. Human LDHD was excluded because it acts on D-lactate.

Single-chain structural alignments in Mol* produced the following results:

| Human counterpart | TM-scores | RMSD (Å) | Aligned residues |
|---|---|---:|---:|
| LDHA | 0.9101 / 0.8735 | 2.30 | 311 |
| LDHB | 0.9091 / 0.8677 | 2.42 | 312 |
| LDHC | 0.8909 / 0.8652 | 2.41 | 308 |

The proteins share a similar overall fold. These alignments compare individual chains rather than complete biological assemblies.

**3. Images of different sites**

![Structural comparison with all three human isoforms](images/Figure_3.png)

Localized structural differences may influence ligand binding; see the residue comparison below.

## Predicted druggable site

**4. Annotated images of druggable site comparison**

![Pocketeer pocket comparison](images/Figure_4.png)

The parasite Pocketeer pocket 1 (score 0.9998) was selected for exploratory docking. Human pockets 13, 11 and 12 were selected for LDHA, LDHB and LDHC, respectively. GNINA used single-chain receptors and a broad docking box (39.44 × 73.18 × 51.72 Å). Equivalent three-dimensional pocket locations have not been established.


## GNINA data

**5. Table of relevant interaction data**

Pocketeer was used to predict candidate pockets. Residues within 4 Å of the final GNINA ligand pose were identified using atomic coordinates.

| Protein | Nearby residues | Hydrophobic residues |
|---|---|---:|
| Parasite LDH | Val9, Phe33, Asp34, Ile35, Phe66, Ala79, Ile99, Val103 | 7/8 |
| Human LDHA | Ala29, Met32, Ala33, Ile36, Ser248, Trp249 | 5/6 |
| Human LDHB | Leu174, Glu177, Lys178, Glu230, Val231, Met234 | 3/6 |
| Human LDHC | Leu166, Ala169, Arg170, Tyr173, Ala252, Leu255, Ser256 | 4/7 |

The parasite ligand environment is predominantly hydrophobic. Sequence comparisons suggest that parasite Phe33 corresponds to valine in the human isoforms, while Phe66 corresponds to tyrosine. These substitutions could influence aromatic contacts, packing, and polarity. Pocket equivalence in three dimensions has not been established, and proximity alone does not establish specific interactions.

**6. Image of initial molecule bound to non-human protein**



GNINA screened 19 fragments. Trifluoromethylbenzene was selected based on its favorable parasite score of -5.62690 kcal/mol.

**7. Images showing the new molecules from DeepFrag and GNINA workflow**



Chemical structure diagram generated using ChatGPT (OpenAI, 2026); docking scores are from the project GNINA runs.


| DeepFrag addition | DeepFrag score | Parasite GNINA affinity (kcal/mol) | SMILES |
|---|---:|---:|---|
| Methyl | 0.7070 | -6.01867 | `FC(F)(F)c1cccc(C)c1` |
| Hydroxymethyl | 0.6469 | -5.99317 | `FC(F)(F)c1cccc(CO)c1` |
| Carboxyl | 0.6319 | -6.45610 | `FC(F)(F)c1cccc(C(=O)O)c1` |

The methyl derivative, 3-(trifluoromethyl)toluene, was selected as the final candidate. Although the carboxyl derivative had a more favorable parasite docking score, it also scored strongly against human LDHB and LDHC. The methyl derivative improved the parasite score by approximately 0.39 kcal/mol.

**8. Images showing human and non-human protein bound to ultimate molecule**

![Final GNINA ligand environments in parasite and human LDH](images/Figure_5.png)

**9. Table of final affinities**

| Protein | Initial fragment GNINA (kcal/mol) | Methyl derivative GNINA (kcal/mol) |
|---|---:|---:|
| Parasite LDH | -5.62690 | -6.01867 |
| Human LDHA | -4.51168 | -4.74344 |
| Human LDHB | -4.12861 | -4.72738 |
| Human LDHC | -4.48514 | -4.82951 |

The LDHA modified leaderboard (screening_leaderboard(20261211-165139).csv) was assigned by matching its parent fragment score and CNN metrics to the initial LDHA screening. The CSV does not explicitly name the receptor. The final parasite score is more favorable than all three human scores; the differences are 1.28, 1.29 and 1.19 kcal/mol for LDHA, LDHB and LDHC, respectively.

### Boltz-2 predictions





Boltz-2 predictions used two protein chains and the final ligand, with one diffusion sample and three recycling steps.

| Protein | Overall confidence | Ligand ipTM | Predicted IC50 (µM) | Binding probability |
|---|---:|---:|---:|---:|
| Parasite LDH | 0.9477 | 0.7831 | 122.1 | 12.74% |
| Human LDHA | 0.9457 | 0.5392 | 145.7 | 11.25% |
| Human LDHB | 0.9171 | 0.6396 | 147.5 | 9.51% |
| Human LDHC | 0.9401 | 0.6926 | 83.4 | 13.44% |

GNINA receptors and Boltz-2 chain A models were aligned in Mol*.

| Protein | RMSD (Å) | Aligned residues |
|---|---:|---:|
| Parasite LDH | 0.79 | 317 |
| Human LDHA | 1.42 | 331 |
| Human LDHB | 1.13 | 333 |
| Human LDHC | 1.14 | 327 |

![GNINA and Boltz-2 ligand pose comparison](images/Figure_10.png)

The protein structures aligned closely, but the ligand poses differed visually between methods. Boltz-2 predicted stronger potency for LDHC than for parasite LDH. Binding probabilities were low for all four targets. The candidate therefore requires further optimization and experimental validation; selective inhibition has not been demonstrated.

## Conclusions and key takeaways

The methyl derivative showed improved predicted docking affinity for parasite LDH compared with the parent fragment and more favorable GNINA scores than all three human LDH isoforms. However, Boltz-2 predicted stronger potency for human LDHC than parasite LDH, and the predicted binding probabilities were low. GNINA and Boltz-2 also produced different ligand poses. Therefore, the molecule cannot be considered a confirmed selective inhibitor. Further pocket verification, optimization and experimental binding and inhibition assays are needed.

### Supporting data and reproducibility

Directory layout based on the OneDrive screenshots; README Figures is the supplemental folder to upload:

```text
Reyes_S/
  README.md
  Data/
    Sequence Alignment/
    Structural Alignment/
    Pocketeer/
    GNINA/
    DeepFrag/
    Boltz2/
  Images/
    Annotated Images/
    README Figures/
```

- Sequence Alignment: input FASTA sequences, alignment results, and Project4_LDH_Sequence_Alignment.ipynb.
- Structural Alignment: original parasite model, human structures (4L4R, 7DBK, 8ZKJ), and alignment results.
- Pocketeer: predicted pockets, coordinates, scores, and docking box settings.
- GNINA: single-chain receptors, fragment_lib.csv, modified ligand libraries, notebooks, docking scores, and poses for all targets.
- DeepFrag: ranked fragments, growing-point JSON, receptor and ligand files.
- Boltz2: input CSV files, notebooks, predicted CIF structures, confidence and affinity outputs.

The folder descriptions above describe expected supporting materials; individual OneDrive file contents have not been audited.

GNINA screening used five output poses, ten generated poses, and seed 0. The exploratory docking box dimensions were approximately 39.44 × 73.18 × 51.72 Å. Refer to the saved notebooks and Pocketeer outputs for target-specific centers and settings. The broad docking box and single-chain receptors limit interpretation of pocket-specific selectivity.

## Author

Sofia Reyes

## Deposition Date

12/06/2026

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

- UniProtKB: [Parasite LDH A0A6P5WFA9](https://www.uniprot.org/uniprotkb/A0A6P5WFA9/entry), [LDHA](https://www.uniprot.org/uniprotkb/P00338/entry), [LDHB](https://www.uniprot.org/uniprotkb/P07195/entry), [LDHC](https://www.uniprot.org/uniprotkb/P07864/entry). Protein sequence identifiers.
- RCSB PDB: [4L4R](https://www.rcsb.org/structure/4L4R), [7DBK](https://www.rcsb.org/structure/7DBK), [8ZKJ](https://www.rcsb.org/structure/8ZKJ). Human structural comparison inputs.
- McNutt et al. (2021). GNINA 1.0: molecular docking with deep learning. [DOI](https://doi.org/10.1186/s13321-021-00522-2).
- Sehnal et al. (2021). Mol* Viewer: modern web app for 3D visualization and analysis of large biomolecular structures. [DOI](https://doi.org/10.1093/nar/gkab314).
- Sievers et al. (2011). Fast, scalable generation of high-quality protein multiple sequence alignments using Clustal Omega. [DOI](https://doi.org/10.1038/msb.2011.75).
- Durrant Lab. [DeepFrag](https://durrantlab.pitt.edu/deepfrag/).
- Passaro et al. (2025). Boltz-2. [DOI](https://doi.org/10.1101/2025.06.14.659707).
- Pocketeer. Course-provided binding pocket prediction workflow.
- OpenAI. (2026). [ChatGPT (GPT-6.2)](https://chatgpt.com/) [Large language model]. Used to generate the Figure 7 chemical structure diagram.

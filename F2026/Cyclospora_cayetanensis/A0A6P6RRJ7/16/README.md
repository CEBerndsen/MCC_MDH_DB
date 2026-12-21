# CHEM 361 Biochemistry Project 4 — Cyclospora LDH inhibitor-design study

**Project title:** Exploratory structure-guided design and selectivity assessment of 2-hydroxyphenylurea against *Cyclospora cayetanensis* lactate dehydrogenase.

**Student:** [ENTER YOUR NAME]  
**Course:** CHEM 361 — Biochemistry, December 2026  
**Target:** Cyclospora LDH (UniProt A0A6P6RRJ7); human comparison proteins LDHA (P00338, PDB 4AJP) and LDHB (P07195, PDB 7DBK).

## Goal

Search for an inhibitor that binds the modeled Cyclospora LDH pocket more favorably than homologous human enzymes. Methods: sequence alignment, structural comparison in Mol*, Pocketeer pocket detection, GNINA fragment screening, DeepFrag modification, GNINA human selectivity comparison, and Boltz2 structural prediction.

## Main outcome

Phenylurea was the top-affinity fragment among 19 molecules tested against the corrected Cyclospora docking box. DeepFrag suggested adding an ortho hydroxyl group (`NC(=O)Nc1ccccc1O`). GNINA predicted the following affinities (kcal/mol):

| Receptor | Phenylurea | 2-hydroxyphenylurea |
|---|---:|---:|
| Cyclospora LDH | -5.12 | -5.60 |
| Human LDHA | -5.68 | -6.29 |
| Human LDHB | -3.59 | -4.63 |

More negative GNINA scores indicate more favorable scores in this specific docking protocol; they are **not experimental binding free energies**. The compound is **not demonstrated parasite-selective**, because human LDHA scored more favorably than Cyclospora LDH. The Boltz2 predictions are monomeric complexes with `predict_affinity=False` and report structure/confidence, not numerical affinity.

## Suggested OneDrive layout

```text
Lastname_Initial/
├── CHEM361_Biochemistry_Project4_Report.docx        # rename final edited draft
├── README.md                                # this file
├── images/
│   ├── Sequence_Alignment.png
│   ├── Cyclospora_vs_Human_Structural_Comparison.png
│   ├── Pocketeer_Pocket11.png
│   ├── Phenylurea_Original_vs_DeepFrag_OH_GNINA.png
│   ├── Boltz2_3Protein_Structural_Alignment.png
│   ├── Boltz2_Cyclospora_Ligand_BindingSite.png
│   ├── Boltz2_Human_LDHA_Ligand_BindingSite.png
│   └── Boltz2_Human_LDHB_Ligand_BindingSite.png
└── data/
    ├── sequence_alignment/                 # target/human FASTA, alignment notebooks/PNG/CSV
    ├── structures/                         # original and comparison PDB/CIF structures
    ├── pocketeer/
    │   ├── cyclospora/                    # notebook, pockets_summary.csv, docking_boxes.csv
    │   ├── human_LDHA/
    │   ├── human_LDHB/
    │   └── comparisons/                   # mapping and pocket-comparison tables
    ├── gnina/
    │   ├── initial_screening/              # original 19-compound library and corrected leaderboard
    │   ├── phenylurea_OH_screening/        # original-vs-OH .csv, notebook, complex PDBs
    │   ├── human_LDHA/                    # leaderboard, receptor, poses, notebook, archive
    │   ├── human_LDHB/
    │   └── troubleshooting/               # failed dock and correction notes, if retained
    ├── deepfrag/                           # parent pose, fused.smi, suggested fragments
    └── boltz2/
        ├── cyclospora/                     # input CSV, notebook, .cif, confidence JSON, manifest, summary
        ├── human_LDHA/                    # same output classes
        ├── human_LDHB/                    # same output classes
        └── comparisons/                   # aligned Mol* PDB and ligand-contact CSV
```

**File tree is a guide, not proof that every named image/file has been uploaded.** Copy original project files into the corresponding folders. Keep the *actual filenames* when possible rather than renaming files without changing references.

## Reproducibility / settings

1. **Alignment:** Compare Cyclospora A0A6P6RRJ7 with human P00338 and P07195; retain input FASTA and notebooks. Note that source alignment maps catalytic candidates Tyr72, Asn132, Asp160, Arg163, His187 to human residues.
2. **Structures:** Use two-chain Cyclospora dimer and human LDH tetramer assemblies for structural comparison. Distinguish oligomeric docking receptors from Boltz2 monomers.
3. **Pocketeer:** Target 24 pockets; human LDHA 41; human LDHB 35. Chosen Cyclospora pocket **11 in summary table**, index **10 in the 0-based docking box output**; centroid (38.138, 53.385, 62.673 Å), score 0.6982. Archive all pocket summary/box tables, not just selected hits.
4. **GNINA initial screening:** Receptor is Cyclospora dimer; 19 fragments; corrected box 24 Å × 24 Å × 24 Å centered at the above centroid. An initial out-of-pocket run was invalid and should not be interpreted.
5. **DeepFrag:** Parent phenylurea `NC(=O)Nc1ccccc1`; selected *O recommendation yields `NC(=O)Nc1ccccc1O` (ortho-hydroxyphenylurea). Preserve the original pose and suggestion output.
6. **GNINA redocking and human counterscreen:** Two molecules screened separately in parasite/LDHA/LDHB. Preserve each docking box, PDB receptor, GNINA notebook, raw SDF poses, and `screening_leaderboard.csv`. Human pocket centers were adapted for the respective aligned structures rather than copied directly from parasite coordinates.
7. **Boltz2:** CSV columns include `gene_name`, `protein_A`, `ligand_G_smiles`, `predict_affinity` (False). Protein chain A plus ligand chain G in original CIF. Confidence JSON files are needed; `ligand_iptm` is interface confidence and is **not affinity**. The project used monomers, unlike the interface-oriented GNINA docking.
8. **Mol* figures:** Saved screenshots of overall alignment and contacts, with explicitly measured atom pairs and approximate distances. Keep raw CIF/PDB alongside all figures.

## Caveats

- Molecular docking scores do not establish IC50, Ki, drug efficacy, or species selectivity.
- Pocketeer identifies geometric cavities, not experimentally proven binding sites; the interface pocket requires validation.
- Atom distances alone do not prove hydrogen bonds. The short 2.23 Å Boltz2 Cyclospora contact deserves geometric scrutiny.
- Boltz2 monomer poses are not directly interchangeable with GNINA dimer-interface poses.
- Only human LDHA and LDHB were modeled directly here. Add other human LDH isoforms if requested in the rubric.

## References

- CDC DPDx, *Cyclosporiasis*: https://www.cdc.gov/dpdx/cyclosporiasis/index.html
- NCBI Gene 34620608 (*Cyclospora* LDH): https://www.ncbi.nlm.nih.gov/gene/34620608
- McNutt, A. T.; Francoeur, P.; Aggarwal, R.; Masuda, T.; Meli, R.; Ragoza, M.; Sunseri, J.; Koes, D. R. GNINA 1.0: Molecular Docking with Deep Learning. *J. Cheminform.* **2021**, *13* (1), 43. https://doi.org/10.1186/s13321-021-00522-2
- DeepFrag: https://pubmed.ncbi.nlm.nih.gov/34194693/
- Boltz-2: https://pubmed.ncbi.nlm.nih.gov/40667369/
- Pocketeer docs: https://pocketeer.readthedocs.io/en/latest/
- Saberi Fathi, S. M.; Tuszynski, J. A. A Simple Method for Finding a Protein’s Ligand-Binding Pockets. *BMC Structural Biology* **2014**, *14*, 18. https://doi.org/10.1186/1472-6807-14-18

## AI assistance

ChatGPT assisted with notebook/path troubleshooting, interpretation drafts, and double checking my work to make sure everything was as chemically correct as it could be. Also, it helped me with the Readme to make sure the formatting was correct and fixed any. The final report includes also includes an AI section.

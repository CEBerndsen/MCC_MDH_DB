# Cochliomyia hominivorax (New World screwworm) malate dehydrogenase 1 (MDH1)
# Uniprot/GenBank number: screwworm KAM7350979.1 (333 aa; sequence from the team Project 3 files) | human MDH1 P40925 | human MDH2 P40926


## Description of the protein

Screwworm MDH1 (333 aa, homodimer, Rossmann fold) is the cytosolic malate dehydrogenase of the New World screwworm, a fly whose larvae feed on living tissue of warm-blooded animals. MDH1 interconverts malate and oxaloacetate with NAD(H) and, with mitochondrial MDH2, forms the malate-aspartate shuttle that moves cytosolic NADH reducing equivalents into mitochondria and regenerates cytosolic NAD+ for glycolysis. In a fly larva, MDH1 is one of several routes for NAD+ regeneration, not the only one. The protein is 67% identical to human MDH1 and 26-30% identical to human MDH2. Human MDH1 and MDH2 are targets of cancer-directed inhibitors, so a parasite inhibitor must discriminate against both human isoforms. No study of MDH1 function in the screwworm itself was found; its role is inferred from homology. Full introduction and references are in the project report.

1. image of the protein with annotations (screwworm MDH1 dimer, C-alpha traces; red = active-site Arg162/His187, green = NAD-binding Gly11/Asp42, purple = groove pocket residues, blue = GNINA pose, red squares = subunit B residues near the pocket)
![Screwworm MDH1 dimer with the groove pocket annotated](images/pocket_location_screwworm_MDH1_dimer_schematic.png)

## Comparison of the protein with the human isoforms
2. alignment figure (screwworm MDH1, human MDH1, human MDH2; course alignment Colab, notebook in colab_1/)
![Three-way alignment](images/alignment_screwworm_humanMDH1_humanMDH2_green.png)

| Comparison | Aligned positions | Identical | C-alpha superposition (chain A) |
| --- | --- | --- | --- |
| Screwworm vs human MDH1 (7RM9) | 332 | 224 (67%) | 317 of 332 within 3 A, core RMSD 1.0 A |
| Screwworm vs human MDH2 (2DFD) | 286 | 86 (30% of aligned) | Mol* TM-align: RMSD 2.73 A, 305 residues aligned, TM-score 0.82 and 0.86 (chain A vs chain A); Mol* Chains (sequence-based) superposition gives 6.54 A |

Active-site residues Gly11, Asp42, Arg92, Arg98, Arg162 and His187 are conserved in all three.

3. image(s) different sites (parasite MDH1: the groove site where GNINA places the ligand, and the active/cofactor-site region where Boltz-2 places it)
![GNINA pose, groove site](images/molstar_parasite_MDH1_GNINA_pose_closeup.png)
![Boltz-2 pose, active-site region](images/molstar_parasite_MDH1_Boltz2_pose_closeup.png)
![Distance between the two poses](images/molstar_parasite_MDH1_GNINA_vs_Boltz2_distance.png)

## Predicted druggable site
4. Annotated image(s) of druggable site comparison (Pocketeer on each dimer; the groove pocket lies next to the active site at the subunit interface, closest ligand atom 13.6 A from His187 NE2)
![Annotated alignment with pocket residues](images/alignment_annotated_pocket1.png)

| Pocketeer result (dimers) | Screwworm Boltz dimer | Human MDH1 (7RM9) | Human MDH2 (2DFD) |
| --- | --- | --- | --- |
| Groove pocket | pockets 21 and 8, 1870 and 1625 A^3, score 0.77 and 0.74 | pockets 5 and 12, 2496 and 3441 A^3, score 0.81 and 0.76 | pocket 15, 5917 A^3, score 0.94 (overlap with the parasite groove ~18-22%) |
| Active-site / NAD pocket | pocket 14, 7419 A^3, score 0.99 | pocket 10, 4805 A^3, score 0.91 | pocket 5, 6540 A^3, score 0.99 |

The groove is 82% identical to human MDH1 and 24% identical to human MDH2 across its 33 lining residues. Residues that differ from both humans: Gln160, Thr164, Val175, His255 (and His265 on the rim). Human MDH1 has His160, Lys164, Arg255, Glu265 at these positions. Pocketeer files: data/Pocketeer/results/.


## GNINA data

5. Table of relevant interaction data

Fragment screen (19 fragments, one-chain dimer receptors; GNINA affinity in kcal/mol, more negative is tighter; margin = tightest human minus parasite, positive favors the parasite). All 19 fragments: data/fragment_selectivity_comparison.csv.

| Fragment | Parasite MDH1 | Human MDH1 | Human MDH2 | Margin |
| --- | --- | --- | --- | --- |
| Benzenesulfonamide | -5.86 | -4.88 | -5.06 | +0.80 |
| Phenylurea | -5.09 | -4.62 | -5.22 | -0.13 |
| Benzimidazole | -5.06 | -4.06 | -4.66 | +0.40 |
| Benzoic acid | -4.95 | -4.13 | -5.48 | -0.52 |
| Nicotinamide | -4.95 | -4.36 | -4.54 | +0.41 |
| Purine | -4.94 | -3.87 | -3.99 | +0.95 |

Key interactions of benzenesulfonamide in the parasite pose (GNINA): sulfonamide N - Asn161 OD1 2.80 A; sulfonamide N - Thr164 OG1 2.97 A; sulfonyl O - Thr164 OG1 3.04 A; sulfonyl O - Gln160 NE2 3.21 A; sulfonyl O - Arg157 NH2 3.25 A. Thr164 and Gln160 correspond to Lys164 and His160 in human MDH1 and to Asn160 and Ile156 in human MDH2.

6. Image of initial molecule bound to non-human protein
Benzenesulfonamide (orange ring, yellow sulfur) at its top GNINA pose in the parasite MDH1 dimer, with residues within 4 A labeled (Arg157, Gln160, Asn161, Thr164, Val175, Asn176, Val178, His265, Ala1061). Source: data/GNINA/fragment_screen_screwworm_MDH1_Boltz_dimer/pose_benzenesulfonamide_top1_complex.pdb
![Benzenesulfonamide in screwworm MDH1](images/molstar_parasite_MDH1_benzenesulfonamide_GNINA_pose.png)

7. Images showing the new molecules from DeepFrag and GNINA workflow
DeepFrag grown from the meta ring carbon (C3); scores were flat (0.41-0.48 across the top 70), so seven substituents were chosen by pocket chemistry and docked with the parent. SMILES: data/GNINA/grown_candidates.csv. Best candidate: N-(3-sulfamoylphenyl)acetamide, NS(=O)(=O)c1cccc(NC(C)=O)c1. The figure below shows the best compound docked in the parasite, human MDH1 and human MDH2 (GNINA pose compared with the Boltz-2 pose in each).
![Best derivative in parasite, human MDH1 and human MDH2](images/Figure_GNINA_vs_Boltz2_parasite_humanMDH1_humanMDH2_3x3.png)

Full-width versions, one per protein: images/Figure2A_screwworm_MDH1.png, images/Figure2B_human_MDH1.png, images/Figure2C_human_MDH2.png

| Compound (3-substituent) | Parasite MDH1 | Human MDH1 | Human MDH2 | Margin |
| --- | --- | --- | --- | --- |
| Acetamide (NHAc) | -6.62 | -5.67 | -5.61 | +0.95 |
| Parent (H) | -5.86 | -4.88 | -5.06 | +0.80 |
| Dimethylamine (NMe2) | -6.21 | -5.13 | -5.42 | +0.79 |
| Carboxamide (CONH2) | -6.72 | -5.57 | -5.95 | +0.77 |
| Methylamine (NHMe) | -6.22 | -5.17 | -5.51 | +0.71 |
| Carboxylic acid (COOH) | -6.76 | -5.75 | -6.19 | +0.58 |
| Formamide (NHCHO) | -6.39 | -5.53 | -6.01 | +0.38 |
| Hydroxyethylamine (NHCH2CH2OH) | -6.31 | -5.85 | -6.14 | +0.16 |

8. Images showing human and non-human protein bound to ultimate molecule (rows: screwworm MDH1, human MDH1, human MDH2; columns: GNINA pose, Boltz-2 pose, distance between the poses; blue = GNINA, orange = Boltz-2; residue numbers above 1000 belong to the second subunit)
![GNINA and Boltz-2 poses in all three proteins](images/Figure_GNINA_vs_Boltz2_parasite_humanMDH1_humanMDH2_3x3.png)

9. Table of final affinities (N-(3-sulfamoylphenyl)acetamide)

| Protein | GNINA affinity (kcal/mol) | Boltz-2 log10 IC50 (uM) | Boltz-2 IC50 (uM) | Boltz-2 binding probability | Boltz-2 ligand ipTM | Boltz-2 ligand site vs GNINA pose (A) |
| --- | --- | --- | --- | --- | --- | --- |
| Screwworm MDH1 | -6.62 | 2.03 | ~108 | 0.33 | 0.61 | 18.6 |
| Human MDH1 | -5.67 | 2.23 | ~170 | 0.34 | 0.80 | 31.3 |
| Human MDH2 | -5.61 | 2.12 | ~131 | 0.28 | 0.61 | 10.5 |

Files: data/boltz2_affinity_comparison.csv, data/grown_selectivity_comparison.csv.

## Conclusions and key takeaways
- **Is the molecule specific?** Only tentatively. In GNINA, N-(3-sulfamoylphenyl)acetamide binds the parasite about 0.95 kcal/mol tighter than the tightest human isoform (parent +0.80), and the parasite pose hydrogen-bonds the divergent residues Gln160 and Thr164 while the human MDH1 pose does not contact Lys164 (5.2 A).
- **How do you know?** Only from docking. A margin of ~1 kcal/mol is within docking error, and Boltz-2 does not support it: it predicts weak binding (~100-170 uM) for all three proteins with a 1.6-fold spread, and places the ligand 10-31 A from the GNINA pose (parasite Boltz-2 ligand ipTM 0.61, low confidence). Selectivity needs enzyme assays against all three proteins.
- **Supporting information:** the three comparison CSVs in data/, per-run GNINA leaderboards in data/GNINA/, Boltz-2 confidence and affinity files in data/Boltz2/, and Mol* sessions in data/Mol_star/sessions/.
- **Caveat:** the primary sulfonamide is the classic carbonic anhydrase zinc-binding group, a real off-target risk for any follow-up.

## Folder contents and settings
- colab_1/ : alignment Colab run and input FASTA files, one folder per protein.
- data/RCSB/ (7RM9, 2DFD), data/Alignment/ (pocket residue comparison CSV), data/Pocketeer/ (inputs, results, notebook), data/GNINA/ (notebook, fragment_lib.csv, grown_candidates.csv, receptors, one folder per run), data/DeepFrag/, data/Boltz2/, data/Mol_star/ (structures and sessions), data/analysis_scripts/ (Python analysis scripts), data/FILE_MAP.md (every original file and where it is now).
- Receptors for GNINA are one-chain dimers: the second subunit is renumbered +1000 (for example Tyr1022), coordinates unchanged.
- GNINA boxes (center x, y, z; edge, A): screwworm Boltz dimer 8.46, -11.28, 12.41; 24 | human MDH1 60.89, 13.40, 169.04; 14 | human MDH2 32.14, 132.54, 20.49; 28.
- DeepFrag: growth atom C3 (meta ring carbon). Boltz-2: homodimer plus ligand, affinity prediction with the MSA server (output is log10 IC50 in uM).
- Software used: Google Colab (course Colabs for alignment, Pocketeer, GNINA and Boltz-2); DeepFrag; Mol* (visualization, distance measurements, Superposition and TM-align).
- AI use: see section 8 of the report.


## Author

Riley Phillips, Project 4, December 2026


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Borst P. The malate-aspartate shuttle (Borst cycle): how it started and developed into a major metabolic pathway. [Link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7693074/)

* Rai et al. The Drosophila melanogaster enzyme glycerol-3-phosphate dehydrogenase 1 is required for oogenesis, embryonic development, and amino acid homeostasis. G3 2022. [Link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9339270/)

* Lee K, Won M, et al. Design, synthesis and biological evaluation of novel MDH inhibitors targeting tumor microenvironment. Pharmaceuticals 2023, 16(5):683. [Link](https://pmc.ncbi.nlm.nih.gov/articles/PMC10263210/)

* A novel malate dehydrogenase 2 inhibitor suppresses hypoxia-inducible factor-1 by regulating mitochondrial respiration. [Link](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5017629/)

* Virtual screening with Gnina 1.0. J Cheminform 2021. [Link](https://pmc.ncbi.nlm.nih.gov/articles/PMC8659095)

* DeepFrag: a deep convolutional neural network for fragment-based lead optimization. Chem Sci 2021. [Link](https://pmc.ncbi.nlm.nih.gov/articles/PMC8208308)

* Boltz-2: towards accurate and efficient binding affinity prediction. [Link](https://pmc.ncbi.nlm.nih.gov/articles/PMC12262699/)

* CDC DPDx, New World Screwworm myiasis. [Link](https://www.cdc.gov/dpdx/newworldscrewwormmyiasis/index.html)

* RCSB PDB 7RM9 (human MDH1) and 2DFD (human MDH2). [Link](https://www.rcsb.org/structure/7RM9)

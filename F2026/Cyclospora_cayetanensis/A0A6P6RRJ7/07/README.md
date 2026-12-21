# Cyclospora cayetanensis Lactate Dehydrogenase (LDH)

# UniProt ID: A0A6P6RRJ7

# Variation: Inhibition by picolinate dihydroxyl

## Description

Lactate dehydrogenase (LDH) is an oxidoreductase that catalyzes the reversible conversion of pyruvate to lactate through the oxidation of NADH to NAD+. This reaction regenerates the NAD+ required for glycolysis and continued ATP production (Gray et al., 2014).

The protein investigated in this project is a predicted L-lactate dehydrogenase from Cyclospora cayetanensis. The protein consists of 330 amino acids and has a molecular weight of approximately 35.5 kDa per subunit. The corresponding gene is LOC34620608.

Cyclospora cayetanensis is an intestinal parasite responsible for cyclosporiasis, a gastrointestinal illness associated with contaminated food and water (CDC, n.d.).

Previous projects identified several residues associated with the predicted catalytic site, including Asn132, Arg163, and His187. The objective of this project was to identify a druggable binding pocket and develop an inhibitor that preferentially binds parasite LDH over human LDH.

## Comparison of parasite LDH and human LDH isoforms

### Sequence alignment

The amino acid sequence of A0A6P6RRJ7 was aligned with human LDHA, LDHB, LDHC, and LDHD. The multiple sequence alignment demonstrated greater conservation between parasite LDH and human LDHA, LDHB, and LDHC. Human LDHD demonstrated considerably greater sequence divergence.

![Multiple sequence alignment of parasite LDH and the four human LDH isoforms](images/LDH_all_five_alignment.png)

### Structural alignment

Structural comparisons were performed in Mol* using the previously predicted parasite LDH structure and human LDH structures obtained from the RCSB Protein Data Bank. An AlphaFold-predicted structure was used for human LDHD.

| Human isoform | UniProt ID | Structure | RMSD (Å) |
| --- | --- | --- | --- |
| LDHA | P00338 | 4ZVV | 4.43 |
| LDHB | P07195 | 1I0Z | 4.16 |
| LDHC | P07864 | 8ZKJ | 3.85 |
| LDHD | Q86WU2 | AlphaFold | 22.83 |

![Structural superposition of parasite LDH in teal with human LDHA in green, LDHB in magenta, and LDHC in purple](images/Structural_Alignment_Parasite_vs_Human_LDHA_LDHB_LDHC.png)

![Structural superposition of parasite LDH in teal and human LDHD in orange](images/Structural_Alignment_Parasite_vs_Human_LDHD.png)

Human LDHC demonstrated the lowest RMSD, followed by LDHB and LDHA. Human LDHD demonstrated a substantially greater RMSD, consistent with the differences observed in the sequence alignment.

The structural similarities between parasite LDH and human LDHA, LDHB, and LDHC present a challenge for selective inhibitor development. Human LDHA was selected for subsequent inhibitor selectivity analysis.

## Identification and analysis of the druggable binding pocket

Pocketeer identified 22 potential binding pockets within the predicted parasite LDH dimer. Although Pocket 5 demonstrated the highest predicted druggability score, it extended across both subunits of the dimer. Pocket 8 was selected because it demonstrated a high predicted druggability score and was suitable for single-chain docking.

![Three highest-scoring binding pockets identified using Pocketeer](images/Pocketeer_Top3Pockets.png)

Pocket 8 was located within Chain B of the parasite LDH dimer. The pocket contained 39 residues and included Asn132, Arg163, and His187, which were previously identified as residues associated with the catalytic region.

The local structure consisted of alpha helices, beta sheets, and connecting loops. Hydrophobic residues contributed to the nonpolar environment, while polar and charged residues provided potential opportunities for hydrogen bonding and electrostatic interactions.

![Location of the selected binding region within the parasite LDH dimer, with Chain A in teal, Chain B in orange, and the final inhibitor in purple](images/Parasite_Pocket8_Dimer.png)

### Comparison of parasite and human binding pockets

| Pocket property | Parasite Pocket 8 | Human Pocket 1 |
| --- | --- | --- |
| Pocketeer score | 0.928 | 0.984 |
| Volume (Å³) | 3758.88 | 9141.50 |
| Number of residues | 39 | 61 |
| Hydrogen bond donors | 14 | 27 |
| Hydrogen bond acceptors | 12 | 25 |
| Basic residues | 6 | 12 |
| Acidic residues | 3 | 6 |
| Hydrophobic residues | 17 | 25 |
| Aromatic residues | 1 | 3 |
| Hydrophobic percentage | 43.6% | 41.0% |

The predicted human binding pocket was approximately 2.4 times larger and contained more hydrogen bond donors and acceptors. The parasite pocket contained a slightly greater proportion of hydrophobic residues.

However, the parasite pocket was identified using a dimer, whereas the human pocket was identified using a single chain. This limits the direct comparison of pocket volumes.

## Methods

Sequences were obtained from UniProt and aligned using the course-provided Google Colab notebook. Structural models were obtained from previous predictions, the RCSB Protein Data Bank, and the AlphaFold Protein Structure Database. Structural superposition and RMSD analysis were performed in Mol*.

Pocketeer was used to identify potential ligand-binding pockets. Chain B of the parasite LDH structure was used as the receptor for GNINA virtual screening. The course-provided library of 19 fragments was screened using the default docking parameters.

Picolinate and benzoic acid were selected for derivatization using DeepFrag. Selected derivatives were exported as SMILES strings and redocked into the same parasite binding region. Two rounds of derivatization evaluated 11 additional compounds.

The final inhibitor was docked into human LDHA using Chain C of structure 4ZVV and a corresponding binding-region search box. Protein-ligand complexes were also predicted using Boltz2. GNINA and Boltz2 structures were compared in Mol*.

## GNINA data and inhibitor development

### Initial fragment screening

The initial GNINA screen evaluated 19 fragments against parasite LDH. Picolinate demonstrated the most favorable predicted docking affinity of -5.47 kcal/mol. Benzoic acid demonstrated the highest CNN pose and virtual screening scores despite having a less favorable docking affinity.

Both fragments were selected for further derivatization.

| Fragment | Affinity (kcal/mol) | CNN pose | CNN affinity (pK) | CNN VS |
| --- | --- | --- | --- | --- |
| Picolinate | -5.47 | 0.7665 | 3.28 | 2.5138 |
| Phenylurea | -5.11 | 0.6561 | 3.42 | 2.2415 |
| Benzofuran | -4.90 | 0.7829 | 2.86 | 2.2386 |
| Quinoline | -4.50 | 0.7335 | 3.22 | 2.3641 |
| Benzenesulfonamide | -4.41 | 0.8320 | 3.70 | 3.0819 |
| Benzoic acid | -4.39 | 0.9389 | 3.40 | 3.1952 |

![GNINA-predicted binding pose of the initial picolinate fragment showing the overall structure of Chain B and an enlarged view of the binding region](images/Initial_Bound_Picolinate.png)

Both selected fragments contained aromatic rings and carboxyl-containing groups. Picolinate additionally contained a nitrogen atom within its aromatic ring, providing another potential hydrogen bond acceptor.

### First round of DeepFrag derivatization

DeepFrag was used to identify potential chemical modifications to picolinate and benzoic acid. Methyl, methoxy, hydroxyl, and hydroxymethyl additions were investigated for each starting compound.

| Derivative | Affinity (kcal/mol) | CNN pose | CNN affinity (pK) |
| --- | --- | --- | --- |
| Picolinate hydroxyl | -5.64 | 0.7801 | 3.66 |
| Benzoic acid methyl | -5.57 | 0.6255 | 3.23 |
| Benzoic acid hydroxymethyl | -5.55 | 0.6551 | 3.35 |
| Benzoic acid methoxy | -5.43 | 0.7150 | 3.38 |
| Picolinate methoxy | -5.42 | 0.4367 | 3.19 |
| Picolinate hydroxymethyl | -5.30 | 0.7468 | 3.43 |
| Picolinate methyl | -5.01 | 0.7947 | 3.38 |
| Benzoic acid hydroxyl | -5.00 | 0.8973 | 3.68 |

![GNINA leaderboard showing the results of the first round of DeepFrag derivatization](images/GNINA_Derivative_Leaderboard.png)

Five of the eight derivatives improved predicted docking affinity relative to their respective parent compounds. Picolinate hydroxyl demonstrated the most favorable docking affinity of -5.64 kcal/mol and was selected for a second round of derivatization.

### Second round of DeepFrag derivatization

A different position on the aromatic ring of picolinate hydroxyl was selected for the second DeepFrag analysis. Hydroxyl, methoxy, and ethoxy additions were selected for further GNINA docking.

| Derivative | Affinity (kcal/mol) | CNN pose | CNN affinity (pK) |
| --- | --- | --- | --- |
| Picolinate dihydroxyl | -5.95 | 0.6779 | 3.87 |
| Picolinate hydroxyl ethoxy | -5.62 | 0.5044 | 3.67 |
| Picolinate hydroxyl methoxy | -5.55 | 0.5244 | 3.61 |

![GNINA leaderboard showing the results of the second round of DeepFrag derivatization](images/GNINA_Round2_Leaderboard.png)

![Chemical structures and GNINA docking affinities of the derivatives investigated during both rounds of DeepFrag optimization](images/DeepFrag_Derivative_Structures.png)

Picolinate dihydroxyl demonstrated the most favorable docking affinity of all 30 compounds investigated.

The addition of two hydroxyl groups improved the predicted docking affinity of picolinate from -5.47 to -5.64 and ultimately -5.95 kcal/mol. CNN affinity increased from 3.28 to 3.87, although the CNN pose score decreased from 0.7665 to 0.6779.

### Predicted interactions between the final inhibitor and parasite LDH

The final inhibitor contained two hydroxyl groups, a carboxyl-containing group, and a nitrogen-containing aromatic ring.

Analysis of the GNINA-docked parasite complex identified close atomic contacts involving Asn132, Ile130, and Ser241, with distances of 2.89 Å, 2.91 Å, and 3.02 Å, respectively.

![Predicted interactions between picolinate dihydroxyl and parasite LDH with labeled distances to surrounding residues](images/Parasite_GNINA_Binding_Interactions.png)

Asn132 and Ser241 contain polar side chains capable of hydrogen bonding. Although Ile130 has a nonpolar side chain, its peptide backbone contains polar groups that may contribute to ligand interactions.

### Predicted interactions between the final inhibitor and human LDHA

GNINA predicted a docking affinity of -5.17 kcal/mol for human LDHA, compared with -5.95 kcal/mol for parasite LDH. The final inhibitor therefore demonstrated a predicted docking preference of 0.78 kcal/mol for parasite LDH.

Analysis of the human LDHA complex identified close contacts with Ser248, Lys244, Ala250, and Arg168, with distances ranging from 2.82 to 2.99 Å.

![Predicted interactions between picolinate dihydroxyl and human LDHA with labeled distances to surrounding residues](images/Human_GNINA_Binding_Interactions.png)

![GNINA leaderboard showing docking results for the final inhibitor against human LDHA](images/GNINA_Human_LDHA_Leaderboard.png)

Although the inhibitor demonstrated a more favorable predicted affinity for parasite LDH, it was still capable of forming favorable contacts with human LDHA.

## Comparison of GNINA and Boltz2 predictions

### Parasite LDH

The GNINA and Boltz2 parasite LDH structures were superimposed in Mol* and demonstrated an RMSD of 3.96 Å.

![Structural superposition of GNINA and Boltz2 predictions for parasite LDH](images/Parasite_GNINA_Boltz2_Alignment.png)

![Enlarged comparison of the GNINA and Boltz2 predicted inhibitor poses within parasite LDH](images/Parasite_GNINA_Boltz2_Ligand_Comparison.png)

The predicted inhibitor poses occupied the same general binding region but demonstrated differences in orientation.

### Human LDHA

The GNINA and Boltz2 human LDHA structures were superimposed in Mol* and demonstrated an RMSD of 1.55 Å.

![Structural superposition of GNINA and Boltz2 predictions for human LDHA](images/Human_GNINA_Boltz2_Alignment.png)

![Enlarged comparison of the GNINA and Boltz2 predicted inhibitor poses within human LDHA](images/Human_GNINA_Boltz2_Ligand_Comparison.png)

Although the human LDHA protein structures demonstrated greater structural similarity, the predicted inhibitor poses exhibited more pronounced spatial separation.

### Comparison of predicted binding affinities

| Measurement | Parasite LDH | Human LDHA |
| --- | --- | --- |
| GNINA affinity (kcal/mol) | -5.95 | -5.17 |
| CNN pose score | 0.6779 | 0.7493 |
| CNN affinity (pK) | 3.87 | 3.50 |
| CNN VS | 2.6237 | 2.6223 |
| Boltz2 confidence score | 0.9358 | 0.9563 |
| Boltz2 ligand ipTM | 0.9412 | 0.9467 |
| Boltz2 log10(IC50 in µM) | 1.585 | 1.675 |
| Predicted IC50 (µM) | 38.5 | 47.3 |
| GNINA/Boltz2 protein RMSD (Å) | 3.96 | 1.55 |

Boltz2 predicted IC50 values of approximately 38.5 µM for parasite LDH and 47.3 µM for human LDHA, corresponding to a 1.23-fold predicted preference for parasite LDH.

Overall, both GNINA and Boltz2 predicted more favorable affinity for parasite LDH than human LDHA. However, the difference was relatively small, and further optimization and experimental testing would be necessary to determine the selectivity of the inhibitor.

## Potential effects on parasite metabolism and physiology

Inhibiting LDH in Cyclospora cayetanensis could limit the regeneration of NAD+ needed for glycolysis, potentially decreasing ATP production (Gray et al., 2014). This could affect the parasite's ability to grow and reproduce within its host.

Since the selected binding pocket contains several residues previously identified as important for catalysis, the inhibitor could potentially compete with pyruvate for binding and reduce enzyme activity.

Although the final compound demonstrated improvements over the original picolinate fragment, I would not consider it a good therapeutic candidate in its current state. The inhibitor demonstrated favorable interactions with human LDHA, and inhibition of human LDH could interfere with normal cellular metabolism.

Further research would be needed to determine the inhibitor's toxicity, ability to enter infected cells, and actual inhibitory activity.

Enzyme activity assays and site-directed mutagenesis of Asn132 and Ser241 could help determine the effectiveness of the inhibitor and the importance of these residues to binding.

## Advantages and disadvantages of the inhibitor development approach

One advantage of the approach used in this project was the ability to consider selectivity before developing an inhibitor. Comparing parasite and human structures early allowed differences in the binding pockets to be considered without screening millions of compounds.

Starting with only 19 fragments, two rounds of derivatization improved the predicted docking affinity of picolinate from -5.47 to -5.95 kcal/mol.

However, the limited number of initial compounds was also a disadvantage. Screening a larger library could have identified compounds with greater affinity or selectivity. Another limitation was the reliance on computational predictions rather than experimental measurements.

If I were to continue this project, my main focus would be improving selectivity rather than binding affinity alone.

## Conclusions

Two rounds of DeepFrag derivatization identified picolinate dihydroxyl as the most favorable candidate based on GNINA docking affinity.

Both GNINA and Boltz2 predicted more favorable affinity for parasite LDH than human LDHA. However, the differences in affinity were relatively small, and the inhibitor still demonstrated favorable interactions with the human enzyme.

Picolinate dihydroxyl provides a starting point for further inhibitor development, but additional optimization and experimental testing are necessary before it can be considered a selective inhibitor.

## Google Colab notebooks

### Sequence alignment

* Multiple sequence alignment notebook

### Pocketeer

* Parasite LDH pocket identification
* Human LDHA pocket identification

### GNINA

* Initial fragment screening
* First round of derivative screening
* Second round of derivative screening
* Human LDHA selectivity analysis

### Boltz2

* Final inhibitor predictions for parasite LDH and human LDHA

## Supporting data

The original input files, computational results, spreadsheets, protein structures, ligand structures, and Google Colab notebooks are organized in the following folders.

* [Sequence alignment data](Data/Sequence_Alignment/)
* [Structural alignment data](Data/Structural_Alignment/)
* [Pocketeer data](Data/Pocketeer/)
* [GNINA data](Data/GNINA/)
* [DeepFrag data](Data/DeepFrag/)
* [Boltz2 data](Data/Boltz2/)

### Pocketeer results

* [Parasite pocket summary](Data/Pocketeer/pockets_summary.csv)
* [Parasite docking box parameters](Data/Pocketeer/docking_boxes.csv)
* [Human LDHA pocket summary](Data/Pocketeer/Human_LDHA/Human_LDHA_Pockets_Summary.csv)

### GNINA results

* [Initial fragment screening results](Data/GNINA/Docking_Results_Initial/)
* [First-round derivative screening results](Data/GNINA/Derivative_Screening/Docking_Results_Derivative/)
* [Second-round derivative screening results](Data/GNINA/Round_2_Screening/Docking_Results_Round2/)
* [Human LDHA docking results](Data/GNINA/Human_LDHA_Selectivity/Docking_Results/)

### DeepFrag results

* [Picolinate derivatives](Data/DeepFrag/Picolinate/Derivatives/)
* [Benzoic acid derivatives](Data/DeepFrag/Benzoic%20Acid/Derivatives/)
* [Second-round picolinate derivatives](Data/DeepFrag/Round_2_Picolinate_Hydroxyl/Derivatives/)
* [First-round derivative SMILES](Data/GNINA/Derivative_Screening/deepfrag_derivatives.csv)
* [Second-round derivative SMILES](Data/GNINA/Round_2_Screening/deepfrag_round2_derivatives.csv)

### Initial bound fragment

* [Picolinate receptor structure](Data/DeepFrag/Picolinate/Picolinate_Receptor.pdb)
* [Picolinate ligand structure](Data/DeepFrag/Picolinate/Picolinate_Ligand.pdb)

### Final inhibitor structures

* [Final parasite receptor](Data/GNINA/Round_2_Screening/Final_Parasite_Receptor.pdb)
* [Final parasite ligand](Data/GNINA/Round_2_Screening/Final_Parasite_Ligand.pdb)
* [Final human receptor](Data/GNINA/Human_LDHA_Selectivity/Final_Human_Receptor.pdb)
* [Final human ligand](Data/GNINA/Human_LDHA_Selectivity/Final_Human_Ligand.pdb)
* [Final inhibitor SMILES](Data/GNINA/Human_LDHA_Selectivity/final_inhibitor.csv)

### Boltz2 results

* [Boltz2 input CSV](Data/Boltz2/Boltz2_Final_Inhibitor.csv)
* [Boltz2 prediction results](Data/Boltz2/Boltz2_Project4_Results/)

## Authors

Matthew Gavin

James Madison University

CHEM 361 - Biochemistry

## Deposition Date

12/11/2026

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg

## References

* Gray, L. R., Tompkins, S. C., & Taylor, E. B. (2014). Regulation of pyruvate metabolism and human disease. Cellular and Molecular Life Sciences, 71(14), 2577–2604. [DOI: 10.1007/s00018-013-1539-2](https://doi.org/10.1007/s00018-013-1539-2)

  Used to obtain information regarding pyruvate metabolism, LDH activity, NAD+ regeneration, and the importance of these processes to cellular metabolism.

* Centers for Disease Control and Prevention (CDC). (n.d.). About cyclosporiasis. [CDC](https://www.cdc.gov/cyclosporiasis/about/index.html)

  Used to obtain background information regarding Cyclospora cayetanensis, cyclosporiasis, and transmission through contaminated food and water.

* National Center for Biotechnology Information (NCBI). LOC34620608. [NCBI Gene](https://www.ncbi.nlm.nih.gov/gene/34620608)

  Used to obtain information regarding the assigned parasite protein and its corresponding gene.

* UniProt Consortium. UniProt Knowledgebase. [UniProt](https://www.uniprot.org/)

  Used to obtain protein sequences, accession numbers, and protein information for parasite LDH and the four human LDH isoforms.

* RCSB Protein Data Bank. Entries 4ZVV, 1I0Z, and 8ZKJ. [RCSB PDB](https://www.rcsb.org/)

  Used to obtain experimentally determined structures of human LDHA, LDHB, and LDHC.

* AlphaFold Protein Structure Database. Human LDHD, Q86WU2. [AlphaFold](https://alphafold.ebi.ac.uk/entry/Q86WU2)

  Used to obtain the predicted structure of human LDHD for structural comparison.

* Durrant Laboratory. DeepFrag. [DeepFrag](https://durrantlab.pitt.edu/deepfrag/)

  Used to identify potential chemical modifications to picolinate and benzoic acid during both rounds of inhibitor optimization.

* Mol*. Molecular visualization and structural analysis. [Mol*](https://molstar.org/)

  Used to perform structural superpositions, obtain RMSD values, visualize ligand-binding regions, and analyze predicted protein-ligand interactions.

* OpenAI. (2026). ChatGPT. [ChatGPT](https://chatgpt.com/)

  Used for computational troubleshooting, assistance with figure preparation, interpretation of docking results, report revision, and README preparation. Individual AI prompts, summaries of responses, and descriptions of their use are included in the Project 4 individual report.

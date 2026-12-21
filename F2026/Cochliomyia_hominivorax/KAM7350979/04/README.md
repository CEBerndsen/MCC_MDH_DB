# Cochliomyia hominivorax (Screwworm Fly) MDH1
# KAM7350979.1


## MDH

Malate dehydrogenase (MDH) is a conserved oxidoreductase that catalyzes the reversible conversion of (S)-malate and NAD+ to oxaloacetate and NADH. In eukaryotes, mitochondrial MDH (MDH2) operates within the mitochondrial matrix as a tricarboxylate acid (TCA) cycle enzyme and contributes to the malate-aspartate shuttle redox transfer between cytosol and mitochondria. 


Cochliomyia hominivorax MDH1
![alt text](images/screwworm_protein.png)

## Comparison of Cochliomyia hominivorax MDH1 with the human isoforms
![alt text](images/superposition_binding_pocket.png)
Sequence alignment of Cochliomyia hominivorax MDH1 (purple) with human MDH 1 (green) and human MDH2 (orange)

## Predicted druggable site
![alt text](images/annotated_binding_pocket.png)
Druggable site in Cochliomyia hominivorax MDH1


## GNINA data

Table 1. DeepFrag Iteration
![alt text](images/comparison_of_iteration.png)

Benzenesulfonamide Docked to Cochliomyia hominivorax MDH1
![alt text](images/benzenesulfonamide_docking.png)

Test Molecule 28 Bound to Cochliomyia hominivorax MDH1 After DeepFrag
![alt text](images/bound_screwworm.png)


Test Molecule 28 Bound to Human MDH1
![alt text](images/human_mdh1_docking.png)

Test Molecule 28 Bound to Human MDH2
![alt text](images/human_mdh2_docking.png)

Table of final affinities
![alt text](images/deepfrag_iteration.png)

## Conclusions and key takeaways
From a therapeutic or antiparasitic perspective, test molecule 28 represents a promising early computational lead rather than a viable drug candidate by itself. Derivatizing the parent benzenesulfonamide scaffold improved GNINA pose confidence (CNNscore from 0.635 to 0.848), CNN affinity (3.714 to 4.619), and predicted binding affinity (-5.18423 to -5.6202 kcal/mol) in C. hominivorax MDH1 while outperforming human MDH1 in both CNNscore (0.848 vs. 0.805) and CNN affinity (4.619 vs. 4.006). However, human MDH2 exhibits a slightly more negative raw binding affinity (-6.01919 kcal/mol) than C. hominivorax MDH1 (-5.6202 kcal/mol) despite its lower CNNscore (0.614) and CNN affinity (4.139), raising off-target concerns because human MDH1 and MDH2 are essential housekeeping enzymes in host energy metabolism. Advancing this scaffold toward therapeutic viability would therefore require selectivity assays, pharmacokinetic and toxicity profiling, and further structure-guided optimization, particularly around the carbon handle and the divergent HIS 265 pocket loop, to improve metabolic stability and achieve robust selectivity over human MDH2.


## Author

Lindey Cochrane


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Borst P. The malate-aspartate shuttle (Borst cycle): How it started and developed into a major metabolic pathway. IUBMB Life. 2020 Nov;72(11):2241-2259. doi: 10.1002/iub.2367. Epub 2020 Sep 11. PMID: 32916028; PMCID: PMC7693074.
* UniProt Consortium. (2026). MDH2 – Malate dehydrogenase, mitochondrial (Homo sapiens, UniProtKB: P40926). UniProt Knowledgebase. https://www.uniprot.org/uniprotkb/P40926/entry

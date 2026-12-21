# Malate Dehdyrogenase (*Cochliomyia hominivorax*)
# GenBank number: KAM7360529.1


## Description of the protein 

Malate dehydrogenase (MDH) is a highly conserved enzyme that plays an important role in cellular metabolism and energy production. It catalyzes the reversible conversion of malate to oxaloacetate through the reduction of NAD⁺ to NADH. In humans, MDH exists in two major isoforms: MDH1, located in the cytoplasm, and MDH2, located in the mitochondria. MDH2 catalyzes the final step of the citric acid cycle, regenerating oxaloacetate and producing NADH, which contributes to ATP production through oxidative phosphorylation. Structurally, MDH typically functions as a homodimer, with each subunit containing a substrate-binding domain and a nucleotide-binding domain. The protein investigated in this project is MDH2 from Cochliomyia hominivorax, commonly known as the New World screwworm. Inhibition of this enzyme could potentially disrupt energy production within the parasite. However, due to the highly conserved nature of MDH, identifying structural differences between screwworm MDH2 and the human isoforms is essential for developing a selective inhibitor that minimizes interference with human metabolism.


1. image of the protein with annotations

Predicted dimeric structure of mitochondrial malate dehydrogenase (MDH2) from Cochliomyia hominivorax. Chain A is shown in green, while Chain B is shown in purple. Predicted binding pocket 10 is highlighted in orange near the dimer interface.


## Comparison of the protein with the human isoforms
2. alignment figure
![Structural alignment of MDH isoforms](images/structural_alignment.png)
 Structural alignment of screwworm MDH2, human MDH2, and human MDH1, demonstrating conservation of the overall protein fold and variation in peripheral regions.

3. 
## Predicted druggable site

Predicted binding pocket of screwworm MDH2, highlighting the optimized ligand in orange, surrounding amino acid residues in blue, and predicted molecular interactions represented by dashed lines.



## GNINA data
can 
5. Table of relevant interaction data
 Predicted ligand interactions with human MDH1.
| Residue | Ligand Group | Distance (Å) | Interaction |
|---|---|---|---|
| GLU56 | Sulfonamide N | 2.98 | Potential H-bond |
| GLU56 | Sulfonamide O | 3.43 | Close atomic contact |
| TYR18 | Sulfonamide O | 3.20 | Potential H-bond |

6. Image of initial molecule bound to non-human protein
![Original benzenesulfonamide bound to screwworm MDH2](images/screwworm_mdh2_original_benzenesulfonamide.png)
Predicted binding orientation of the original benzenesulfonamide fragment within the binding pocket of screwworm MDH2 prior to DeepFrag optimization. The initial GNINA docking affinity was -4.939 kcal/mol.

7. Images showing the new molecules from DeepFrag and GNINA workflow
![Optimized ligand structure](images/optimized_ligand.png.png)
Chemical structure and predicted binding orientation of the optimized ligand generated through the DeepFrag and GNINA workflow. The methyl, sulfonamide, and amide groups are annotated, along with the aromatic benzene ring. The optimized ligand is shown within Pocket 10 of screwworm MDH2, surrounded by amino acid residues.


8. Images showing human and non-human protein bound to ultimate molecule

![Screwworm MDH2](images/screwworm_mdh2_ligand_interactions.png.png)

![Human MDH1](images/mdh_ligand_interaction_comparison.png.webp)
Predicted binding interactions of the optimized ligand with screwworm MDH2 and human MDH1, highlighting surrounding amino acid residues and interatomic distances.
9. Table of final affinities
Final predicted binding affinities of 4-methyl-3-sulfamoylbenzamide.
| Protein | GNINA Affinity (kcal/mol) | Boltz2 Predicted IC50 (μM) |
|---|---|---|
| Screwworm MDH2 | -6.367 | 330.5 |
| Human MDH2 | -5.694 | 39.9 |
| Human MDH1 | -4.597 | 381.1 |

## Conclusions and key takeaways
-- how do you know?
-- keep information supporting your findings
The optimized ligand, 4-methyl-3-sulfamoylbenzamide, demonstrated preferential binding to screwworm MDH2 based on GNINA docking results. The addition of methyl and amide functional groups improved the predicted binding affinity from −4.939 kcal/mol to −6.367 kcal/mol. The optimized ligand demonstrated less favorable predicted binding affinities for human MDH2 (−5.694 kcal/mol) and human MDH1 (−4.597 kcal/mol).

However, the molecule cannot be considered completely specific to screwworm MDH2. Boltz2 predicted a lower IC₅₀ for human MDH2 (39.9 μM) than screwworm MDH2 (330.5 μM), suggesting potential off-target activity. Additionally, potential hydrogen-bonding interactions with GLU56 and TYR18 in human MDH1 further support the possibility of binding to human isoforms.

Overall, ligand optimization improved predicted binding to the target protein, but further structural modifications and experimental validation would be necessary to establish specificity and minimize potential interactions with human MDH isoforms.


## Author



## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* UniProt. Malate dehydrogenase, cytoplasmic (MDH1), 
Homo sapiens. Accession: P40925.
[UniProt](https://www.uniprot.org/uniprotkb/P40925/entry)

* UniProt. Malate dehydrogenase, mitochondrial (MDH2), 
Homo sapiens. Accession: P40926.
[UniProt](https://www.uniprot.org/uniprotkb/P40926/entry)

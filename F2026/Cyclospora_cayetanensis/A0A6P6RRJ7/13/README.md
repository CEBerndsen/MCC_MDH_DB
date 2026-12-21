# *Cyclospora cayetanensis* — L-lactate dehydrogenase (LDH)
# UniProt number: [A0A6P6RRJ7](https://www.uniprot.org/uniprotkb/A0A6P6RRJ7/entry)

## Description of the protein

LDH catalyzes the reversible conversion of pyruvate and NADH to L-lactate and NAD⁺. NAD⁺ regeneration supports glycolysis. The parasite LDH contains 330 amino acids and was modeled as a dimer using AlphaFold3. Its inhibition may disrupt parasite energy metabolism, but this remains untested.

![AlphaFold3 parasite LDH dimer; green and orange represent the two subunits](images/dimer.png)

## Comparison of the protein with the human isoforms

The parasite retains important residues including His187 and Arg163. Human LDHA showed the lowest reported RMSD (3.40 Å), followed by LDHC (3.74 Å) and LDHB (4.12 Å). LDHD is structurally distinct (19.28 Å; not directly comparable).

![Sequence alignment of parasite LDH and human LDHA, LDHB, LDHC and LDHD](images/alignment.png)

![Structural superimpositions with all four human LDH isoforms](images/structural_panel.png)

## Predicted druggable site

Pocketeer identified parasite dimer Pocket 10 and corresponding monomer Pocket 9. The monomer pocket had a druggability score of 0.721 versus 0.339 for human LDHA Pocket 5. The GNINA search boxes covered corresponding regions of the monomer structures.

![Pocketeer pocket comparison: parasite dimer, parasite monomer and human tetramer](images/pockets_panel.png)

## GNINA data

Benzenesulfonamide was selected from 19 initial fragments for optimization. Two rounds of DeepFrag produced four derivatives. Test 4 gave the most favorable parasite docking score.

| Compound | Docking score (kcal/mol) | CNN pose score |
|---|---:|---:|
| Benzenesulfonamide | −4.529 | 0.787 |
| Test 1 | −5.661 | 0.585 |
| Test 2 | −5.980 | 0.799 |
| Test 3 | −5.992 | 0.738 |
| Test 4 | −6.219 | 0.767 |

![Initial benzenesulfonamide pose in parasite LDH](images/GNINA_Parasite_Initial_Benzenesulfonamide.png)

![Chemical structures of the original fragment and four derivatives](images/ligand_series.png)

![GNINA binding poses of the initial fragment and final Test 4 in parasite and human LDH](images/gnina_binding_poses.png)

| Final Test 4 result | Parasite LDH | Human LDHA |
|---|---:|---:|
| GNINA docking score (kcal/mol) | −6.219 | −6.286 |
| CNN affinity (pK) | 4.193 | 3.652 |
| Boltz2 binder probability | 53.26% | 39.72% |
| Boltz2 predicted IC₅₀-like value (µM) | 85.5 | 85.5 |

![Predicted Boltz2 ligand interactions in parasite and human LDH](images/boltz_interactions_panel.png)

![Boltz2 parasite-human comparison and verified GNINA versus Boltz2 ligand poses](images/boltz_pose_panel_verified.png)

## Conclusions and key takeaways

Test 4 improved the parasite docking score by 1.69 kcal/mol. However, human LDHA had a slightly more favorable GNINA score and nearly identical Boltz2 affinity estimate. The GNINA and Boltz2 ligand centers were separated by 4.71 Å in the parasite and 14.37 Å in human LDHA after receptor alignment. These results suggest closer agreement between methods for the parasite, but do not establish selective inhibition. Experimental validation is needed.

Computational notebooks: Sequence alignment, Parasite dimer Pocketeer, Parasite monomer Pocketeer, Human tetramer Pocketeer, Human monomer Pocketeer, Parasite final GNINA, Human LDHA GNINA, Boltz2. Initial GNINA screening results and the original fragment library are stored in the project data folder.

## Author

Andrew McGonegal — December 11, 2026

## License


Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

- CDC. [About Cyclosporiasis](https://www.cdc.gov/cyclosporiasis/about/index.html).
- NCBI Gene. [LOC34620608](https://www.ncbi.nlm.nih.gov/gene/34620608).
- UniProtKB. [A0A6P6RRJ7](https://www.uniprot.org/uniprotkb/A0A6P6RRJ7/entry), [P00338](https://www.uniprot.org/uniprotkb/P00338/entry), [Q86WU2](https://www.uniprot.org/uniprotkb/Q86WU2/entry).
- Boucher, J. I., et al. (2014). An atomic-resolution view of neofunctionalization in the evolution of apicomplexan lactate dehydrogenases. *eLife*, 3, e02304. [DOI](https://doi.org/10.7554/eLife.02304).
- Comparative genomics reveals *Cyclospora cayetanensis* possesses coccidia-like metabolism and invasion components but unique surface antigens. (2016). *BMC Genomics*, 17, 316. [DOI](https://doi.org/10.1186/s12864-016-2632-3).
- RCSB PDB. [4L4R](https://www.rcsb.org/structure/4L4R), [1I0Z](https://www.rcsb.org/structure/1I0Z), [8ZKJ](https://www.rcsb.org/structure/8ZKJ).
- McNutt, A. T., et al. (2021). GNINA 1.0: Molecular docking with deep learning. *Journal of Cheminformatics*, 13, 43. [DOI](https://doi.org/10.1186/s13321-021-00522-2).
- Green, H., Koes, D. R., & Durrant, J. D. (2021). DeepFrag: A deep convolutional neural network for fragment-based lead optimization. *Chemical Science*, 12, 8036. [DOI](https://doi.org/10.1039/D1SC00163A).
- Passaro, S., et al. (2025). Boltz-2: Towards accurate and efficient binding affinity prediction. *bioRxiv*. [DOI](https://doi.org/10.1101/2025.06.14.659707).
- CHEM 361 course notebooks and project-generated data.
- OpenAI. (2026). [ChatGPT](https://chatgpt.com/) (GPT-6.2). Assisted with drafting, data verification, analysis and figure preparation; detailed AI disclosure is in the report.

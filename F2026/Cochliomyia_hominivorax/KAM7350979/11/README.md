# Cochliomyia hominivorax MDH1
# GenBank: KAM7350979.1


## Description of the protein 

Malate dehydrogenase (MDH) interconverts L-malate and oxaloacetate using NAD+/NADH and is in the same superfamily as lactate dehydrogenase, with an N-terminal Rossmann NAD-binding domain and a C-terminal catalytic domain ([de Lorenzo et al. 2024](https://doi.org/10.1042/EBC20230086); [Wolyniak et al. 2024](https://doi.org/10.1042/EBC20230076)). The cytosolic isoform (MDH1) works in the malate-aspartate shuttle, which regenerates cytosolic NAD+ for glycolysis ([Borst 2020](https://doi.org/10.1002/iub.2367)).

*C. hominivorax* larvae feed on living tissue and cause myiasis in livestock, wildlife, and people. The [CDC](https://www.cdc.gov/new-world-screwworm/situation-summary/) reports more than 209,400 animal cases and more than 2,980 human cases in Central America and Mexico. [USDA](https://www.aphis.usda.gov/news/agency-announcements/usda-confirms-presence-new-world-screwworm-united-states) confirmed the first U.S. animal detection of the current outbreak on June 3, 2026.

The screwworm MDH1 has no UniProt entry, so the housefly homolog T1P7W6 was used for domain annotation. It has a Rossmann domain at residues 6–152, a catalytic domain at residues 156–328, and catalytic residues Asp159 and His187. No experimental work exists on the pocket studied here (pocket 11), and the enzyme's role in larvae is inferred from conserved dipteran biochemistry.


1. image of the protein with annotations
![Annotated *C. hominivorax* dimer](images/annotated_parasite_mdh1_dimer.png)

## Comparison of the protein with the human isoforms
2. alignment figure
![Mol* Alignment of *C. hominivorax* MDH1 and Human MDH1](images/Human_MDH1_x_parasite_MDH1_alignment_screenshot.png)
*C. hominivorax* MDH1 dimer structure shown in blue aligned to human MDH1 structure (PDB 7RRL) shown in pink and purple, yielding RMSD 0.87.

3. alignment figure
![Mol* Alignment of *C. hominivorax* MDH1 and Human MDH2](images/Human_MDH2_x_parasite_MDH1_alignment_screenshot.png)
*C. hominivorax* MDH1 dimer shown in blue aligned to human MDH2 tetramer structure (PDB 4WLV) depicted in pink, purple, yellow, and green, yielding RMSD 6.69.

## Predicted druggable site
4. Annotated image(s) of druggable site comparison


5. Annotated image(s) of druggable site comparison
![Top 3 Pocketeer-Predicted Binding Pockets of human MDH1](images/pocketeer_human_mdh1_top_3.png)

6. Annotated image(s) of druggable site comparison
![Top 3 Pocketeer-Predicted Binding Pockets of human MDH2](images/pocketeer_human_mdh2_top_3.png)


## GNINA data

7. Table of relevant interaction data
![Ranked Small Molecule Outputs from GNINA for *C. hominivorax* MDH1](images/GNINA_ranked_outputs.png)

8. Image of initial molecule bound to non-human protein
![Initial benzenesulfonamide (BSA) bound to *C. hominivorax* MDH1 With Labeled Residues](images/BSA_parasite_mdh1.png)

9. Images showing the new molecules from DeepFrag and GNINA workflow
![Predicted binding of benzenesulfonamide fused 1 (BSAF1) to *C. hominivorax* MDH1 pocket 11, modeled in Mol*](images/BSAF1_parasite_mdh1.png)

10. Images showing the new molecules from DeepFrag and GNINA workflow
![Predicted binding of benzenesulfonamide fused 3 (BSAF3) to *C. hominivorax* MDH1 pocket 11, modeled in Mol*](images/BSAF3_parasite_mdh1.png)

11. Images showing the new molecules from DeepFrag and GNINA workflow
![Predicted binding of benzenesulfonamide fused 7 (BSAF7) to *C. hominivorax* MDH1 pocket 11, modeled in Mol*](images/BSAF7_parasite_mdh1.png)


12. Images showing human and non-human protein bound to ultimate molecule
![Predicted binding of benzenesulfonamide fused 9 (BSAF9) to *C. hominivorax* MDH1 pocket 11, modeled in Mol*](images/BSAF9_parasite_mdh1.png)

13. Images showing human and non-human protein bound to ultimate molecule
![Predicted binding of benzenesulfonamide fused 9 (BSAF9) to human MDH1 pocket 11, modeled in Mol*](images/BSAF9_human_mdh1.png)

14. Table of final affinities
![GNINA-Predicted Affinity Table of *C. hominivorax* MDH1 Bound to Fused Molecules](images/GNINA_deriv_4_ranked_outputs.png)

15. Table of final affinities
![GNINA-Predicted Affinity Table of Human MDH1 Bound to BSAF9](images/GNINA_human_MDH1_output.png)

16. Table of final affinities
![Affinity Summary Table of *C. hominivorax* MDH1 and Human MDH1 Bound to BSAF9](images/all_affinity_summary.png)


## Conclusions and key takeaways
- **BSAF9 is not parasite-specific.** GNINA scored it slightly better for human MDH1 (-5.27) than for the parasite (-4.99). CNN affinity was nearly the same (3.59 vs. 3.54). Boltz-2 gave similarly low binding probabilities for both (0.23 and 0.25).
- **Structure suggested a preference.** BSAF9 made four hydrogen bonds to basic and polar residues in the parasite pocket and three to hydroxyl residues in the human pocket. That difference did not show up in the scores.
- **Binding is weak.** A CNN affinity near 3.6 corresponds roughly to a Kd in the hundreds of micromolar. All values are computed and were not measured.
- **Gaps.** BSAF9 was not docked into human MDH2, and no assay shows that pocket 11 affects catalysis.
- **Use.** Human MDH1 loss-of-function variants cause developmental and epileptic encephalopathy 88 ([UniProt P40925](https://www.uniprot.org/uniprotkb/P40925/entry)), so off-target inhibition is a concern. A topical or veterinary use would be more realistic than a systemic drug.



## Author

Alicia Kim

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

* Borst, P. (2020). The malate–aspartate shuttle (Borst cycle). IUBMB Life, 72(11), 2241–2259. [DOI](https://doi.org/10.1002/iub.2367)
* de Lorenzo, L., et al. (2024). Catalytic mechanism and kinetics of malate dehydrogenase. Essays in Biochemistry, 68(2), 73–82. [DOI](https://doi.org/10.1042/EBC20230086)
* McNutt, A. T., et al. (2021). GNINA 1.0: molecular docking with deep learning. Journal of Cheminformatics, 13, 43. [DOI](https://doi.org/10.1186/s13321-021-00522-2)
* Passaro, S., et al. (2025). Boltz-2. bioRxiv. [DOI](https://doi.org/10.1101/2025.06.14.659707)
* Saberi Fathi, S. M., & Tuszynski, J. A. (2014). A simple method for finding a protein's ligand-binding pockets. BMC Structural Biology, 14, 18. [DOI](https://doi.org/10.1186/1472-6807-14-18)
* Wolyniak, M. J., et al. (2024). Malate dehydrogenase: a story of diverse evolutionary radiation. Essays in Biochemistry, 68(2), 213–220. [DOI](https://doi.org/10.1042/EBC20230076)

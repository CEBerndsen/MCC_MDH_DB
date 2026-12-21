# Cyclospora cayetanensis L-lactate dehydrogenase
# UniProt A0A6P5WFA9


## Description of the protein 

L-lactate dehydrogenase is an enzyme that reduces pyruvate to lactate and regenerates NAD+ in glycolysis (Forkasiewicz et al., 2020). In each unit of LDH, there is an N-terminal Rossmann fold that binds to NADH, a feature that is shared among many different enzymes depending on NAD+, and a C-terminal catalytic domain. In humans, there are multiple genes that encode different enzymes; there are 4 different genes that were researched: LDHA, LDHB, LDHC, and LDHD. This is very similar to different enzymes that depend on NAD. Cyclospora cayetanensis is a parasitic organism that lies in the epithelial cells in the intestinal walls (Almeria et al., 2019). This parasitic organism can undergo anaerobic and aerobic respiration and does not solely rely on glycolysis to produce ATP, so an LDH inhibitor may not drastically decrease ATP production (Liu et al., 2016).

1. image of the protein with annotations
![alt text](images/cyclospora_dimer.png)

Figure 3 shows the AlphaFold3 model of Cyclospora cayetanensis LDH dimer. The dimer interface is shown to represent where Molecule A and Molecule B connect. The N-terminus is shown and is the Rossmann fold that will bind to NADH, which is where the pocket is. The C-terminus shows the catalytic domain. These dark blue parts of this structure represent high confidence, while the light blue and yellow represent low confidence. This explains why the core of the subunit has high confidence and the loops have lower confidence.

## Comparison of the protein with the human isoforms
2. alignment figure
![alt text](images/sequence_alignment.png)
3. image different sites
![alt text](images/superimposed_cyclospora_human_LDH.png)

The sequence alignment represented by Figure 1 shows C. cayetanensis LDH compared to the 4 human LDH isoforms. The green marking shows the similar residues. The organism's LDH is very similar to human LDHA, LDHB, and LDHC; LDHD does not align well, as there are a lot more gaps due to the large number of residues. LDHA was the most similar to C. cayetanensis LDH and was used in the remainder of this research. Chain A of the AlphaFold3 structure of the C. cayetanensis LDH dimer was extracted and superimposed with human LDHA (PDB1I10). The sequence conservation shows the conserved fold in similar paths. The pockets were identified based on short distances; Gln13 of the parasitic organism LDH and Ala 29 of the human LDH show a short distance of 1.84 Å. They are equivalent; however, they are different residues. The LDH inhibitor aimed to resolve this mismatch.
## Predicted druggable site
4. Annotated image of druggable site comparison
![alt text](images/cyclospora_LDH_pocketeer_summary.png)
![alt text](images/human_LDH_pocketeer_summary.png)
![alt text](images/superimposed_cyclospora_human_LDH_pockets.png)

Figures 4 and 5 show the results of the Pocketeer analysis to discover the best pockets the LDH inhibitor would fit in. Cylospora cayetanensis LDH chain A showed that pocket 10 had the best results in Figure 4. The human LDH Pocketeer results showed that pocket 8 had the best results in Figure 5. Based on the alignment and other previous data, the pocket selected lies in the N-terminal Rossmann fold where NAD can bind; this has Gln 13 in the parasitic organisms' LDH and Ala 29 in the human LDH. Figure 6 shows the superimposed image of LDH in non-humans and humans to show that the pockets are in the same position and have a similar shape. The residue lining in each LDH shows a mismatch, which is why the pocket was chosen as the target for a selective inhibitor.



## GNINA data



6. Image of initial molecule bound to non-human protein
![alt text](images/cyclospora_LDH_benzenesulfonamide_GNINA.png)

7. Images showing the new molecules from DeepFrag and GNINA workflow
![alt text](images/GNINA_round0.png)
![alt text](images/GNINA_round1.png)
![alt text](images/GNINA_round2.png)

8. Image showing human and non-human protein bound to ultimate molecule
![alt text](images/cyclospora_LDH_carbamate_GNINA.png)
![alt text](images/human_LDH_carbamate_GNINA.png)

Based on the results of Pocketeer, GNINA, and DeepFrag, the LDH inhibitor was created. Round 0, shown in Figure 7, docked a 19-compound fragment library with the predicted pocket. The compound with the best score was consistently at the top of each score was benzenesulfonamide. This compound is shown in Figure 11, as it includes the first compound created. This was further derivatized in DeepFrag to create a new ligand attaching to carbon 3, the meta carbon ring. In addition, this was chosen because it had open space and pointed towards Gln 13. Another fragment library was created with the results from DeepFrag and put into GNINA for round 1; this is shown in Figure 8. The results showed that glycine was the best-performing compound and was analyzed further in round 2. The DeepFrag data was used to create another fragment library and was put back into GNINA. The results of this are represented by Figure 9, showing carbamate as the top compound. After this round, derivatization was complete, and carbamate was the ultimate molecule. In Figures 7-9, the predicted affinity increased by 1.3 pK units. These compounds were derivatized based on the results of the leaderboards. This compound was also docked onto the human LDH. Figure 12 shows the result of the GNINA structure of C. cayetanensis LDH, with the ligand attached. The residues in this pocket with short distances were labeled in this figure as well. Looking at the human LDH in Figure 15, the equivalent residues to those in the parasitic enzyme were also labeled. Based on the positioning of these residues and further distances, affinity was improved throughout each round; however, selectivity was not achieved.

## Conclusions and key takeaways

The molecule created, carbamate, was not selective since it bound more to the human LDH than to Cyclospora cayetanensis LDH. The CNN affinity was lower in the parasitic enzyme than it was in human LDH. Based on the structural data, Cyclospora cayetanensis LDH had smaller distances from oxygen 6 and sulfonamide 1, and the human LDH had greater distances for the equivalent residues and the same atoms. The binding was not weakened in the human enzyme, but it found different binding modes in the pocket. In addition, CNN affinity did improve from round 0 to round 1; however, it decreased by a small amount in round 2. Selectivity was not improved due to optimising binding and selectivity errors. These errors can arise from many issues; however, it is very important to understand that these computational methods are AI-based. These findings are provisional. GNINA and Boltz did not provide the same binding pose, so the structure was different. Overall, these results are only predictive; there was no experimental data.

## Author

Riya Patel


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Almeria, S., Cinar, H. N., & Dubey, J. P. (2019). Cyclospora cayetanensis and Cyclosporiasis: An Update. Microorganisms, 7(9), 317. [https://doi.org/10.3390/microorganisms7090317]

* Forkasiewicz, A., Dorociak, M., Stach, K., Szelachowski, P., Tabola, R., & Augoff, K. (2020). The usefulness of lactate dehydrogenase measurements in current oncological practice. Cellular & molecular biology letters, 25, 35. [https://doi.org/10.1186/s11658-020-00228-]

* Liu, S., Wang, L., Zheng, H., Xu, Z., Roellig, D. M., Li, N., Frace, M. A., Tang, K., Arrowood, M. J., Moss, D. M., Zhang, L., Feng, Y., & Xiao, L. (2016). Comparative genomics reveals Cyclospora cayetanensis possesses coccidia-like metabolism and invasion components but unique surface antigens. BMC genomics, 17, 316. [https://doi.org/10.1186/s12864-016-2632-3]

* Mishra, D., & Banerjee, D. (2019). Lactate Dehydrogenases as Metabolic Links between Tumor and Stroma in the Tumor Microenvironment. Cancers, 11(6), 750 [https://doi.org/10.3390/cancers11060750.]

* Anthropic. (2026). Claude (Opus 5), Large language model.  [https://claude.ai]

* Centers for Disease Control and Prevention. (2024). Clinical care of cyclosporiasis.  [https://www.cdc.gov/cyclosporiasis/hcp/clinical-care/index.html]

* UniProt Consortium. (2026). A0A6P5WFA9: L-lactate dehydrogenase, Cyclospora cayetanensis. UniProtKB. [https://www.uniprot.org/uniprotkb/A0A6P5WFA9/entry]

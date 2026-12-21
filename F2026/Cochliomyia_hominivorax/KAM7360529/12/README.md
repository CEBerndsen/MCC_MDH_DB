# Malate Dehdyrogenase 2 (_Cochliomyia hominivorax_)
# GenBank ID: KAM7360529.1


## Description of Protein

Malate dehydrogenase catalyzes the reversible conversion of L-malate to oxaloacetate with NAD+ and NADH functioning as cofactors. MDH has two major isoforms with differing subcellular locations: MDH1 functioning as the cytosolic isoform and MDH2 acting as the mitochondrial isoform (Springer et al, 2024). MDH2 is vital to completing the final step of the TCA cycle by converting L-malate into oxaloacetate to prime the next round of citrate synthesis. This regeneration of oxaloacetate allows continued production of NADH. NADH drives oxidative phosphorylation in the electron transport chain, which makes ATP (Springer et al ,2024). 
To summarize, MDH is a highly conserved and ubiquitous enzyme that is critical for survival, driving energy production in most living organisms. Because of this, MDH can function as an antiparasitic drug target. Uniprot records for MDH isoforms highlight conserved catalytic and cofactor binding features with parasite C. hominivorax. Developing a target drug to inhibit MDH in parasite C. hominivorax while retaining function in the human isoforms would stop the catalytic conversion of L-malate and NAD+ to oxaloacetate and NADH in the screwworm but would not harm the MDH pathway in the human host-organism. Cochliomyia hominivorax is an obligate parasitic fly whose larvae feed on mammalian tissue. C. Hominivorax consumes the tissue of warm-blooded hosts which can result in myiasis (Delgado-Cuellar et al, 2026). This can cause severe bacterial infections and even death. Additionally, this parasite can negatively impact livestock when outbreaks occur (Hailu et al, 2025). The consequences of this parasite make it relevant to research for targeted drug inhibition.


![alt text](images/screwwormMDH2_labaleddimer.png)

Figure 1. Molstar AlphaFold3 screwworm MDH2 dimer model with key features labeled.

## Comparison of the protein with the human isoforms

![alt text](images/Dimer_Models_Alignment.png)

Figure 2. AlphaFold3 dimer model alignment of Screwworm MDH2 (purple), Human MDH1 (yellow), and Human MDH2 (green). 


![alt text](images/alignment_green.png)

Figure 3. Sequence comparison across screwworm MDH2, human MDH2, and human MDH1 proteins.
## Predicted druggable site
 

![alt text](images/screwworm_key_features.png)

Figure 4. Zoomed in chain A of  _C. hominivorax_ MDH2 AlphaFold3 dimer. Visualized active site pocket (blue), catalytic residue His198 (red), and the allosteric Pocket 7 (purple) from Pocketeer analysis which will be the target site for the development of a selective inhibitor of screwworm MDH2.


## GNINA data


![alt text](images/Affinity_Progression_chart.png)

Figure 5. Interactiuon data for each phenylurea derivative.

![alt text](images/initial_phenylurea_boundtoscrewworm.png)

Figure 6. Image of initial molecule phenylurea bound to screwworm protein.

![alt text](images/Phenyureaderivatives_progression.png)

Figure 7. Images showing the new molecules from DeepFrag and GNINA workflow


![alt text](images/Alignment_GNINA_Labeled_KeyFeatures.png)

Figure 8. Zoomed in alignment of predicted druggable site-allosteric pocket 7 of chain A Screwworm MDH2 (green) and human MDH2 (red). Allosteric pocket residues are pictured in pink for screwworm MDH2 and orange for human MDH2. Labeled regions indicate mismatch or insertion/deletion between screwworm MDH2 and human MDH2. 

![alt text](images/FinalGNINA_Human_screwworm-comparison.png)

Figure 9. GNINA Mol* model of Screwworm and Human MDH2 bound to 1-(5-chloro-2-isopropylphenyl)-3-[2-chloro-5-(1H-tetrazol-5-yl)phenyl]urea with surrounding 5Å residues isolated and ionic and hydrogen bonds visualized. 

 ![alt text](images/Loop47Alignment_Comparison.png)

Figure 10. Left panel shows GNINA screwworm MDH2 residue Asn47 measured to the ligand inhibitor 1-(5-chloro-2-isopropylphenyl)-3-[2-chloro-5-(1H-tetrazol-5-yl)phenyl]urea. Right panel shows Human MDH2 residue Ser47 measured distance to ligand. 
9. ![alt text](images/Affinity_Comparison_BarChart.png)

Figure 11. Bar chart indicating GNINA binding affinity and CNN pose score for final isopropyl lead across screwworm MDH2, human MDH2, and human MDH1.

## Conclusions and key takeaways
The finalized tetrazole-urea lead, 1-(5-chloro-2-isopropylphenyl)-3-[2-chloro-5-(1H-tetrazol-5-yl)phenyl]urea shows early-stage promise as a selective allosteric  inhibitor with a strong screwworm docking affinity (-8.02 kcal/mol) with a selectivity margin of 1.87 kcal/mol over human MDH2 (-6.15 kcal/mol) and 1.37 kcal/mol over human MDH1 (-6.66 kcal/mol). Additionally, the screwworm ligand-protein complex achieved a CNN pose score of 0.632, indicating a highly realistic 3D binding geometry. Conversely, the CNN pose scores were notably lower for both human MDH1 (0.559) and human MDH2 (0.495), demonstrating that the ligand not only binds with lower affinity to human isoforms, but is also less likely to adopt a stable realistic 3D conformation (Figure 5). Additionally, the screwworm complex yielded a CNN affinity score of 5.627, reflecting moderate binding potency (Figure 5). Molstar and GNINA analysis showed how the pecific functional groups and structural motifs of this ligand allow selective weak interactions and steric favorability to occur. Collectively, these computational metrics establish a strong foundation for downstream research, where further lead optimization can be pursued using physical biochemical assays and experimental validation. 


## Author

Frances Spar


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Delgado-Cuellar, O. M., et al. (2026). Human myiasis resulting from reemergence of Cochliomyia 	hominivorax screwworm, Mexico, 2025–2026. Emerging Infectious Diseases, 32(10), 1581–1589. 	https://doi.org/10.3201/eid3210.261235  


* Springer, A. L., Agrawal, S., & Chang, E. P. (2024). Malate dehydrogenase in parasitic protozoans: Roles 	in metabolism and potential therapeutic applications. Essays in Biochemistry, 68(2), 235–251. 	https://doi.org/10.1042/EBC20230075

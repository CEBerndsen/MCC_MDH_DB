# *Cochliomyia hominivorax* Mitochondrial Malate Dehydrogenase 2 (MDH2)
# KAM7360529.1


## Description of the protein 

Mitochondrial MDH2 is an enzyme catalyst for the product formation of oxaloacetate from L-malate and NADH from NAD⁺ inside the mitochondria, as researched in Project 3. Making oxaloacetate and NADH from malate and NAD+ is unfavorable under normal physiological conditions, so a catalyst keeps the reaction moving forward. Because NADH cannot cross the inner mitochondrial membrane on its own, cytosolic MDH1 and mitochondrial MDH2 team up in the malate–aspartate shuttle to move it into mitochondria, supporting electron transport chain activity and ATP production via oxidative phosphorylation (Koch et. al, 2024).

*Cochliomyia hominivorax*, also called the New World screwworm fly, lays its parasitic larvae into exposed parts of mammals (such as eyes, ears, nose, mouth, and open wounds) where they burrow, feeding on the tissues and flesh of their host (CDC, 2026). This can affect humans and livestock, as well as any animal where these flies breed, causing myiasis which leads to a high mortality rate when untreated. Targeting *C. hominivorax* MDH2 with selective inhibitors evaluates whether a ligand disrupts parasite mitochondrial energy metabolism over human MDH2 (P40926).


1. image of the protein with annotations
![Superimposed dimer of C. hominivorax and human MDH2.](images/annotatedDimer.png)

Figure 1. Superimposed dimer of C. hominivorax (blue chain A, magenta chain B) and human (green chain A and orange chain B) MDH2. C. hominivorax MDH2 Pocket 2 is circled in black, with the active site circled in yellow. The Rossman subdomain is highlighted in green and the catalytic active site is circled in pink (but most of it is not shown because it is on the backside of the molecule). N-termini and dimer interface are labelled with black and gray arrows, respectively. 

## Comparison of the protein with the human isoforms
2. alignment figure
![sequence alignment from the Align Colab comparing Human MDH1, Human MDH2, and ourMDH](images/ALIGNgreen.png)

Figure 2. Comparison of sequence alignment from the Align Colab comparing Human MDH1, Human MDH2, and ourMDH (which is *C. hominivorax* MDH2). Align inserts gaps (dashes -) to make the sequences line up vertically and increase the comparison score. Green indicates similarities in the sequences. OurMDH (Parasite MDH2) has a similar sequence to Human MDH2. This was also used  in choosing pocket coordinates.

3. image(s) different sites
![Superimposed dimer of Human MDH2 and *C. hominivorax* MDH2](images/MDH2human+parasiteFig3.png)

Figure 3. Superimposed dimer of Human MDH2 (blue is chain A, purple is chain B) and *C. hominivorax* MDH2 (orange is chain A, red is chain B).

## Predicted druggable site
4. Annotated image of druggable site comparison
![Molstar image of *C. hominivorax* pocket 2](images/Cmdh2Pocket2.png)

Figure 4. Depicts *C. hominivorax* pocket 2 residues highlighted in green.

## GNINA data

5. Table of relevant interaction data
![Table 1. Ligands ranked by best affinity](images/GNINA_scores.png)

Table 1. Ligands ranked by best affinity (kcal/mol), the best affinity being a higher negative number. CNN pose score, CNN Affinity, and CNN VS score are also shown.


6. Image of initial molecule bound to non-human protein
![phenylurea interacting with parasitic MDH2](images/p+ph.png)

Figure 5. Depicts phenylurea interacting with parasitic MDH2, with hydrogen bonds to important amino acids highlighted

7. Images showing the new molecules from DeepFrag and GNINA workflow
![Molstar images of the derivations of phenylurea](images/gnina_deepFrag_iterations.png)

Figure 6. Molstar images of the derivations of phenylurea. In the ball-and-stick ligands, red is Oxygen and blue is Nitrogen. 6.a depicts phenylurea interacting with parasitic MDH2, with hydrogen bonds to important amino acids highlighted. Next, 6.b depicts the oxygen substituent added to phenylurea, adding an additional hydrogen bond, which increased the affinity for the ligand to bind to the enzyme. 6.c is the final derivation of the inhibitor, with the last addition circled in yellow, four hydrogen bonds highlighted, and amino acids interacting with the ligand are annotated. These hydrogen bonds are even stronger than those depicted in 6.b (ARG 257 H-bond to oxygen and nitrogen in 6.c is stronger than the GLU 274 and CYS 275 H-bonds to oxygen in 6.b). Finally, 6.d depicts the inhibitor’s interactions with human MDH2, with four hydrogen bonds and four amino acids it interacts with to form hydrogen bonds

In Molstar, the selectivity difference in GNINA corresponds to a distinct position shift, as seen in Figure 7 below. While both ligands contact ARG 257, the tighter human pocket forces test_4 toward LEU 43 and ASN 46, lowering CNN pose confidence (0.5246 vs. 0.7544, Table 2).

8. Images showing human and non-human protein bound to ultimate molecule
![Molstar image of parasite and human MDH2](images/h+p+test_4+gnina.png)

Figure 7. Molstar image of parasite and human MDH2 specific amino acid interactions with the inhibitor ligand. Parasite is green loops/coils and human loops/coils are brown.

9. Table of final affinities
![Table with Significant GNINA results summarized, comparing *C. hominivorax* MDH2 and human MDH2](images/table2gnina.png)

Table 2. Significant GNINA results summarized, comparing *C. hominivorax* MDH2 and human MDH2 Pocket affinities and pose scores. The parasite affinity for the test_4 inhibitor is stronger than human, emphasizing its use as a potential inhibitor for this parasite.

## Conclusions and key takeaways
When the ligand used as an inhibitor (test_4) binds to the Pocket 2 on *C. hominivorax* MDH2 and interacts with local residues like ARG 257 and GLN 211, the inhibitor stabilizes the inhibitor–pocket complex and restricts local conformational mobility needed for catalysis due to its bulky size and additional hydrogen bonds. This inhibits C. hominivorax MDH2 by disrupting its function in the mitochondria. This would mess up the TCA cycle in addition to the malate-aspartate shuttle which would affect the conversion of malate back into oxaloacetate, as well as reducing NAD+ to NADH, two processes needed to keep the TCA cycle going (Koch, et. al, 2024). This would cause depletion in mitochondrial oxaloacetate, slowing citrate synthase turnover and acetylCoA oxidation (Lopes-Cardozo, 1975). The impeded malate-aspartate shuttle would lead to an accumulation of mitochondrial L-malate and disruption of NAD+/NADH balance across the mitochondrial membrane. This reduced NADH lowers aerobic ATP synthesis, which, in actively feeding C. hominivorax larvae, ATP depletion would impair tissue burrowing, feeding, and survival. 
The test_4 inhibitor is a good start to a drug for this parasitic larva. Its strong GNINA affinity (-8.11 in parasite vs. -7.46 kcal/mol in human), higher CNN pose confidence (0.7544 parasite vs. 0.5246 in human), and a ~6 fold predicted CNN affinity advantage (5.558 vs. 4.758 pK) for *C. hominivorax* MDH2 over human MDH2 is driven by species specific pocket geometry (GLN 211 and ARG 257 contacts) that make this inhibitor more likely to bind to the parasitic MDH2 than human. However, there are several limitations that prevent it from being a perfect drug, such as the lack of pocket strong species separation in Boltz2 suggesting there could be inhibition of human MDH2 with administration of the drug. There would need to be extensive experimentation done to see if the inhibitor works properly, or if it would disrupt human MDH2 alongside the parasitic MDH2. 


## Author

Sierra M. Hancock


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* CDC. (2026, September 8). About new world screwworm. New World Screwworm.
 [https://www.cdc.gov/new-world-screwworm/about/index.html](https://www.cdc.gov/new-world-screwworm/about/index.html)

I utilized this source to obtain information on the Parasitic larvae of the fly researched in this project. The New World Screwworm lays its parasitic larvae into exposed parts of mammals (such as eyes, ears, nose, mouth, and open wounds) where they burrow, feeding on the tissues and flesh of their host.


* GNINA: McNutt, A. T.; Francoeur, P.; Aggarwal, R.; Masuda, T.; Meli, R.; Ragoza, M.; Sunseri, J.; Koes, D. R. GNINA 1.0: Molecular Docking with Deep Learning. J. Cheminform. 2021, 13 (1), 43.
 [10.1186/s13321-021-00522-2](https://doi.org/10.1186/s13321-021-00522-2)

I utilized GNINA to predict ligand binding affinities, pose score, CNN affinity. This was useful in testing derivations of inhibitor. 


* Google. (2026). Gemini. Google. Gemini.Google.Com. 
 [https://gemini.google.com/app](https://gemini.google.com/app)

Prompt: “help me find the homologous pocket in human mdh2 to parasite pocket 2” and I input the .csv outputs from Pocketeer. 
Response summary: Gemini did a Pocketeer analysis and identified Pocket 2 in C. hominivorax MDH2 (score 0.794, centroid [7.736428, 8.962111, 5.982794]) as homologous to Pocket 3 in human MDH2 (score 0.717343, centroid [10.7236, 1.887398, 6.93324]) across 26 lining residues including LEU-42, LEU-43, ASN-46, SER-47, PRO-48, LEU-49), with a distance of 7.74 Å between pocket centroids.
Additional prompt: I inserted a picture from molstar to confirm with the .csv file. 
Response summary: Gemini analyzed the photo and said that aligning the monomers in Molstar placed C. hominivorax Pocket 2 (score 0.794, centroid [7.736428, 8.962111, 5.982794]) and human Pocket 3 (centroid [10.723619, 1.887398, 6.933239]) within 7.74 Å of each other in the same broader structural region, and GNINA docking in Molstar confirmed shared interactions around ARG 257 alongside species-specific flanking contacts (GLN 211 in C. hominivorax MDH2; LEU 43 and ASN 46 in human MDH2).



* Jasmine Koch, Melissa H. Broeks, Matthias Gautschi, Judith Jans, Alexander Laemmle, Inborn errors of the malate aspartate shuttle – Update on patients and cellular models, Molecular Genetics and Metabolism, Volume 142, Issue 4, 2024, 108520, ISSN 1096-7192 [10.1016/j.ymgme.2024.108520](https://doi.org/10.1016/j.ymgme.2024.108520)

The information used from this website was to deduce the affects of the inhibitor on MDH2. MDH2 is used in the TCA cycle and as a malate–aspartate shuttle. MDH2 converts malate back into oxaloacetate, while reducing NAD⁺ to NADH. 


* Lopes-Cardozo, M., Mulder, I., van Vugt, F., Hermans, P. G., van den Bergh, S. G., Klazinga, W., & de Vries-Akkerman, E. (1975). Aspects of ketogenesis: control and mechanism of ketone-body formation in isolated rat-liver mitochondria. Molecular and cellular biochemistry, 9(3), 155–173. [10.1007/BF01751311](https://doi.org/10.1007/BF01751311)

I used this to research oxaloacetate. It is the primary factor controlling the rate of citrate synthesis. When mitochondrial oxaloacetate levels drop (such as from an elevated NADH/NAD⁺ ratio), citrate synthase activity slows down, preventing acetyl-CoA from entering the citric acid cycle and forcing the excess acetyl-CoA to overflow into ketone body synthesis. 


* UniProt. (n.d.). Www.Uniprot.Org. Retrieved December 8, 2026, from https://www.uniprot.org/uniprotkb/P40926/entry
 [https://www.uniprot.org/uniprotkb/P40926/entry](https://www.uniprot.org/uniprotkb/P40926/entry)

Used in comparing Human MDH2 to C. hominivorax MDH2, looking at data given in uniprot for human MDH2.

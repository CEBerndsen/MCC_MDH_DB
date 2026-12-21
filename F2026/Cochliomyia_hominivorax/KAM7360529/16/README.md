# *Cochliomyia hominivorax* MDH2
# KAM7360529.1

/
## Description of the protein 

Cytosolic malate dehydrogenase (MDH1) is an enzyme involved in metabolism, by converting malate to oxaloacetate using NAD+/NADH as cofactors in the TCA cycle. It is an important catalyst in metabolic reactions, converting NAD+ and malate to NADH and oxaloacetate, leading to further use in ATP production. Cytosolic MDH and mitochondrial MDH have specialized functions in their direct environment, involved in the transfer and synthesis of molecules used to generate ATP (de Lorenzo et al., 2024). MDH has an active site containing His177 and Asp150, which work to deprotonate malate, allowing it to be converted to oxaloacetate. Ar g153 and Arg81 work to keep the malate substrate in the correct position using salt bridges, allowing the reaction to occur. Because the formation of NADH and oxaloacetate product are found to be unfavorable in human physiological conditions, MDH is needed to catalyze the reaction. It was found that the reaction still occurs as needed because the products formed are used in abundance by metabolic pathways, so products are still formed even though not favored by equilibrium normally (de Lorenzo et al., 2024). The mitochondrial membrane, however, is impermeable to NADH. Because of this, the cytosolic MDH1 and mitochondrial MDH2 work together using the malate-aspartate shuttle. This shuttle transports cytosolic reducing equivalents (electrons) to mitochondria. In the electron transport chain, during the process of oxidative phosphorylation, this shuttle helps conserve energy (Koch et al., 2024).  

*Cochliomyia hominivorax*, the New World Screwworm, is a parasitic fly that feeds off of animal tissues, causing myasis (CDC, 2025). Though there are therapies available for screwworm treatment, these can be slow acting and heavily restricted (Swiger, 2025). This parasite has high metabolic demands and therefore utilizes MDH in order to catalyze aerobic energy generation. This enzyme is central to growth and development of larvae and the metabolism of host tissue (Springer et al., 2024). As a result, MDH becomes a good target for antiparasitic drugs. Additionally, previous research has shown that MDH is a highly conserved enzyme in terms of sequence and structure among the *C. Hominivorax* (Taylor et al., 1996).  

Select residues in the protein (Arg21, Asn23, Tyr25, Asn92, Ala93, Asp94, Asn131, Cys132, Pro133, Lys134, Ala135, Met136, Arg165, Leu266, and Lys296) are predicted to form a functional pocket in Cochliomyia hominivorax MDH that could be attacked by a potential antiparasitic. By doing this, the MDH enzyme would be inhibited, and the parasite would no longer be able to survive in the host as before. The residues in this proposed pocket also differ from human forms of malate dehydrogenase. To optimize a drug to bind to the parasitic MDH and not the human forms, potential known ligands were derivatized to show selectivity.


![Labeled MDH2 Dimer](images/project_3.png)
Figure 1. Labeled structure of the dimer from Project 2 with the location of the important amino acids listed in table 2, on Chain B (magenta). The nicotinamide ends of the NADH and NAD+ are bound to His 200, and stabilized by Ile 140, Met 251, and Val 169. L-malate and oxaloacetate are also bound to His 200, as well as Arg 176 and Ser 246. The peak active site as noted in table 1 is around the residue 222 area, close to the His 200 binding site where the MDH2 reacts in the proposed mechanism aligned in figure 4. The reciprocal model would be observed on the other monomer in the complex (molecule A) but was not drawn in for purpose of space.

## Comparison of the protein with the human isoforms
Using the align 361 colab, the sequences of parasitic Cochliomyia hominivorax (GenBank KAM7360529.1), human MDH1 (UniProt P40925), and human MDH2 (P40926) were compared to each other in order to highlight differences as observed in figure 2 below. The parasitic MDH and human MDH2 show similarities in the N-termini, with very similar sequences. This is further demonstrated in the superimposed dimer image of figure 3, with the N-termini of the parasite MDH and human MDH2 very structurally similar. MDH1, compared to both the sequence and structure of the other two proteins, however, shows a large difference in sequence of the N-termini. In figure 3, it can be seen that there is no projection of N-termini of loops/turns in the tertiary structure as there is in the other two. The first set of central residues is similar across all three proteins. However, through the rest of the center, there are small sections of differences among all three proteins. In the superimposed image, however, the interface is very structurally similar. These are composed mostly of alpha helices with a short section of beta sheets toward the interface of all three dimers. Toward the C-termini, there are not many observed differences in structure of figure 3, but there are some differences observed in the sequences in figure 2. Though there are scattered similarities and differences at specific residue points, the very end of each sequence differs by a small stretch of amino acids

![Sequence comparison of parasitic MDH, human MDH1, and human MDH2](images/GreenScale.png)
Figure 2. Green scale comparison of the sequences of the parasitic MDH (OurMHD, KAM7360529.1 of GenBank), human MDH1 (MDH1, P40925 of Uniprot), and human MDH2 (MDH2, P40926 of Uniprot) as generated by the alignment Colab. Areas of darker green indicate more similarities across the three sequences at that residue. Areas in lighter green show similarities between only two of the strands. Areas in white/without highlight show differences in sequence among all three strands at the residues in that position.

![Superimposed alphafold3 structures with labels and binding pockets](images/labeled_dimer.png)
Figure 3. Superimposed structure of the parasitic MDH, human MDH1, and human MDH2 dimers in Mol*. Structures were generated using AlphaFold3. The left dark green and right orange represent parasitic MDH. The left light green and right yellow The left purple and right pink represent the MDH2 dimer.

Figure 3 above also displays the pocket for ligand binding that was further analyzed in this project. This pocket is towards the center of the dimer on each side, with binding to both the central beta sheets and the outer alpha helices of the protein. This supports a hydrophobic, buried environment for the ligand to be stabilized by the ionic bonds seen in later models of the drug complex.
## Predicted druggable site
When the parasitic MDH monomer was run through pocketeer, multiple pockets were found for potential ligand binding. The amino acids that were involved in each pocket were compared to the amino acids of the human MDH1 and MDH2 in the same location using a combination of the green scale sequence comparison in figure 2 and the physical sequence comparisons in Mol* as aligned in figure 4 below.

![Superimposed monomer](images/mdh_af3monomer_superimposed.png)
Figure 4. Mol* alignment of the AlphaFold3 generated monomers of parasitic MDH (purple), human MDH1 (green), and human MDH2 (orange).  

Sequence comparisons at the site of the amino acids identified at each pocket by pocketeer were observed and found to be the most different for parasite pocket 6: Center (x, y, z): [-0.9251883 -6.614065 13.004724] Size (x, y, z): [24.312 22.102001 31.015]. This contained the residues ARG-21, ASN-23, TYR-25, ASN-92, ALA-93, ASP-94, ASN-131, CYS-132, PRO-133, LYS-134, ALA-135, MET-136, ARG-165, LEU-266, LYS-296. There were fifteen identified amino acids, and when compared to MDH1, there were only three amino acids that were in the same or adjacent positions in the sequence and physically on the monomer. Compared to MDH2, there were seven of the same or adjacently aligned amino acid residues as parasite pocket 6, but this was still the least similar pocket found. Since there was previous evidence in the previous projects to show that our protein is a non-human MDH2, further outlined by the similarities in structure of the dimer (figure 2) and monomer (figure 3), it was expected that the tertiary structure of the protein would be similar as well. So, this ~50% difference in pocket residues between human and non-human MDH2 was significant enough to proceed with selecting a ligand to bind to this non-human pocket.


## GNINA data
Once the pocket was selected, it was programmed into GNINA with the monomer of the parasitic MDH to test ligand affinity. Of nineteen potential starting ligands, benzenesulfonamide was found to have the highest CNN pose score of 0.903, CNN affinity of 4.27 pK, and CNN VS score of 3.86. This ligand had the second best affinity of –4.96 kcal/mol as well. The high CNN pose score closer to 1 showed confidence in the ligand positioning, with a high CNN affinity demonstrating a good binding affinity to the protein. Furthermore, the benzenesulfonamide holding the highest CNN VS score, a combination of the previous two categories, solidified that this ligand had the highest confidence in position and binding to that particular pocket of the parasitic MDH. While nicotinamide also displayed high CNN scores, it had a low ranking in the best affinity category, deeming the benzenesulfonamide as the best choice of starting ligand. The scores of this ligand compared to the others can be observed in table 1 below. 


![initial ligand affinities](images/parasite_CNN_affinity_ligands.png)
Table 1. Relevant data of the interaction of various ligands to the parasitic MDH monomer. This data is sorted by highest to lowest CNN affinity (pK). Benzenesulfonamide ranked highest among all CNN categories and close to highest for best affinity. 

![original benzenesulfonamide complex](images/benzenesulfonamide_og_2.png)

Figure 4. Initial benzenesulfonamide ligand bound to parasitic MDH. The image shows four hydrogen bonds and an ionic bond stablizing the ligand to the protein. 

This ligand was further derivatized in DeepFrag in order to provide further selectivity for this pocket in the parasitic MDH. Running these back through GNINA, the derivatization of benzenesulfonamide displayed in figure 5 below showed an improved affinity of –6.66 kcal/mol, CNN affinity of 5.64 pK, and CNN VS score of 4.33. While it had a lowered CNN pose score of 0.76, it improved binding in all other categories, and still showed a high CNN VS score which factors the pose in. Further derivatizations did not improve scores of the ligand binding to the monomer.  

![derivatized ligand structure](images/deepfrag_fuse_2.png)

Figure 5. Derivatization of benzenesulfonamide to show improved ligand binding to the parasitic monomer. The first derivatization added a cyclopentanol off the original amide ring, with the second derivatization adding an ether group off of the ring. Atoms selected for DeepFrag were positioned to atoms in most empty pocket space.  

In order to demonstrate selectivity, this ligand was then run with the monomer structures of human MDH1 and MDH2 in GNINA. The pockets selected were the most geographically similar, being pocket 3 in MDH1, being 8.7 Å away and pocket 10 in MDH2 being 11.4 Å away. The resulting complexes are shown in figure 6.1 below, with closer looks at the position of ligands relative to the superimposed structures in figure 6.2.  

![superimposed GNINA structures](images/GNINA_superimposed.png)
![Closeup of superimposed GNINA structures](images/GNINA_ligands_superimposed.png)
Figure 6.1-6.2 Superimposed image of the monomer complexes of parasitic MDH (pink), human MDH1 (green), and human MDH2 (lilac) as generated by GNINA. The figure 6.2 on the right shows a closer look at the ligand positions. The rightmost grey ligand is part of the parasitic complex, the middle orange ligand corresponds to the human MDH1 complex, and the leftmost pink ligand corresponds to the human MDH2 complex.  

Boltz was used to further model the ligand-monomer complex. However, this model did not allow for selectivity on the binding area of the ligand to the protein, and instead docked the ligand in the place that it’s artificial intelligence assumed would be best. This interaction is observed in figure 7. Analyzing this figure, it can be seen that the ligand binding sites are arbitrary compared to each other on the different proteins.  

![Superimposed Boltz Generated Complexes](images/boltz_superimposed.png)

Figure 7. Boltz generated model of derivatized ligand binding with the parasitic MDH (pink monomer, light green ligand), human MDH1 (grey monomer, dark green ligand), and human MDH2 (orange monomer, blue ligand). This model binds the ligand to the protein on the site where it’s AI thinks it would bind best and is not selective for any location on the protein.  

Figure 8 displays the superimposed structures of the GNINA and Boltz complexes relative to ligand placement. Compared to the GNINA models, Boltz places the ligand on completely different pockets in the proteins. Because we are comparing selective inhibition at a specific pocket site on the protein, this Boltz model is not the best to display a specific geographic interaction.  

![Superimposed GNINA and Boltz back](images/superimposed_labeled_back.png)
![Superimposed GNINA and Boltz front](images/superimposed_labeled_front.png)
Figures 8.1-8.2. Superimposed structures of GNINA and Boltz models with ligand complexes. Each ligand is labeled to show differences in positioning from each model. H or P indicate human or parasite, respectively. G or B indicate GNINA or Boltz models, respectively. 

Figures 9.1-9.3 show the weak interactions of the parasitic MDH, human MDH1, and human MDH2 with the optimized ligand using only the previously researched GNINA models. The binding is strongest to the parasitic MDH, as this ligand shows an ionic bond as well as five hydrogen bonds to stabilize it in place. The human MDH1 shows an ionic bond but only two hydrogen bonds to bind the ligand to protein. The human MDH2 shows an ionic bond but four hydrogen bonds to stabilize it. These weak interactions show a higher binding affinity for the parasitic MDH rather than the human isoforms. While it is observed that there are still some weak interactions and ionic bonds docking the ligand on these monomers, the additional hydrogen bond(s) on the parasitic MDH will better bind this ligand.  

![Interactions of parasitic MDH with drug](images/parasite_GNINA_interactions_labeled.png)
![Interactions of human MDH1 with drug](images/MDH1_GNINA_interactions_labeled.png)
![Interactions of human MDH2 with drug](images/MDH2_GNINA_interactions_labeled.png)


Figure 9.1-9.3. Derivatized benzenesulfonamide interacting with three GNINA generated complexes. Figure 9.1 shows the bonding of parasitic MDH; 9.2 shows bonding of MDH1; 9.3 shows bonding of MDH2.  

![Summary of ligand affinities for the three MDH monomers with original and derivatized benzenesulfonamide](images/ligand_affinity_summary.png)
Table 2. Final summary of ligand affinities in all three monomers with the original and derivatized benzenesulfonamides. The highest affinities and scores were shown to the parasitic MDH, and more so with the second derivative. 


## Conclusions and key takeaways
While this inhibitor does not bind to the active site of the MDH, it can act as an allosteric inhibitor by changing the conformation of the protein once bound. The His177 does not directly interact with the ligand, but a change in tertiary structure of the protein could expose this to a different environment that could change its protonation state, and therefore leaving it unable to catalyze reactions for energy and conversion of NAD+/malate into NADH/oxaloacetate. Oxaloacetate is a vital molecule for the Krebs cycle and is an intermediate in the metabolic process of gluconeogenesis (Maio et al., 2026). This lack of glucose production for energy would eventually lead to death in the parasite. While it can bind tightly to the larvae’s MDH, it cannot bind as tightly to human MDH, leading to less MDH inactivation in humans that would not threaten toxicity or death. However, this does still interact with human MDH complexes to some degree, so it should be administered with trials and effects should be closely monitored. In low doses, it should not affect human malate dehydrogenase to the same extent as the parasite’s.  

By using the approach in this project, conditions for selectivity can be controlled before determining interactions of the protein with a drug. This approach allows us to explore only ligands that would serve as a good fit to bind to this specific pocket, and only in the parasite. Finding a ligand binding site that does not exist in humans better limits the risk of toxicity to human MDH. When screening a large number of compounds, this selectivity can not be determined. This was observed in the computer modeling using GNINA and Boltz previously, where GNINA’s derivatized ligand was developed to have strong interactions with a specific binding pocket, and Boltz simply placed the ligands where it believed they “should” go on the molecule. Without a specific target site, there can be no guarantee that the ligand will dock on the protein where it would need to in order to inhibit the molecule. However, by only focusing on a small subset of ligands that can only interact with one specific area of the protein, we are limiting the research on interaction that a drug could have with the protein. Many different complexes can be formed in other areas of the dimer that could potentially have stronger interactions with the drug. Screening many drugs may lead to findings of strong complexes that can better inhibit MDH, and those can later be derivatized to interact best with the parasitic MDH. While this may take longer and lead to more trial and error since there is no guarantee for selectivity, there are limitations to what a researcher could develop if they are limited to only a small pocket in the protein.  


## Author

Sofia Yeshtokina

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* *CDC - DPDx - new world screwworm*. (2025). cdc.gov [https://www.cdc.gov/dpdx/newworldscrewwormmyiasis/index.html ](https://www.cdc.gov/dpdx/newworldscrewwormmyiasis/index.html)


The screwworm is a fly, whos maggots infest and consume living flesh of warm blooded hosts. This causes facultative myiasis. The female deposits eggs around an open wound, where the larvae hatch and feed on flesh. These become pupae in the environment and go on to become flies. Livestock are typical hosts for this parasite.

* Copilot (2026). Large language model. [copilot.ai](https://copilot.cloud.microsoft/chat/share/eyJzaGFyZUlkIjoiNzU5YzVkNzMtMTc2OS00NTFkLWIwOWYtMzljMDE5N2RlYTc3IiwiY29udmVyc2F0aW9uSWQiOiIwZWU0ZWZlNC04MjZmLTRjMDAtOGQ3Ni02OGM1ODQzOGFmOGQifQ%3D%3D) 

Prompt submitted December 7, 2026, Uploaded outputs of pocket summaries and asked “Which are most geographically similar to pocket 6 of monomer? [parasitic monomer]” Response summary: “Monomer pocket 6 most closely corresponds to MDH1 Pocket 3, evidence: closest center (8.7 Å) and similar volume; most closely corresponds to MDH2 pocket 10, evidence: closest center (11.4 Å) among MDH2 pockets.” This information was used to select the closest pocket to run GNINA analysis on derivatized ligand binding with human isoforms of MDH. 
* de Lorenzo, L., Stack, T. M. M., Fox, K. M., & Walstrom, K. M. (2024). Catalytic mechanism and kinetics of Malate dehydrogenase. Essays in Biochemistry, 68(2), 73–82. [DOI: 10.1042/ebc20230086](https://doi.org/10.1042/ebc20230086) 

This paper explained the reaction catalyzed by malate dehydrogenase using NAD+ and malate to form NADH and oxaloacetate which is normally not equilibrium favored. These are used in order to transfer and synthesize molecule in the generation of ATP. This paper discussed the MDH active site at His177 and Asp150, as well as the introduction to the mechanism. Arg153 and Arg81 were discussed to demonstrate residues in MDH that stabilize the substrates in catalysis. There normal product formation because of product usage by metabolic pathways even without catalysis.
* Koch, J., Broeks, M. H., Gautschi, M., Jans, J., & Laemmle, A. (2024). Inborn errors of the malate aspartate shuttle – update on patients and cellular models. Molecular Genetics and Metabolism, 142(4), 108520. [DOI: 10.1016/j.ymgme.2024.108520](https://doi.org/10.1016/j.ymgme.2024.108520)

The Malate Asparatate shuttle (MAS) consists of MDH1, MDH2, GOT1, GOT2, OCG, AGC1/AGC2. Its main function is to move NADH derived electrons to mitochondria to drive the Krebs cycle, glycolysis, and electron transport chain. Without this, cells struggle to regenerate NAD+ to produce ATP.
* Miao, Z., Hu, M., Li, K., Liu, J., Lin, W., Xiong, W., Zhang, H., & Zhang, Y. (2026). The emerging role of oxaloacetate in tumor metabolic reprogramming: Mechanisms and translational perspectives. Cancer Bioscience, 1, Article 100011. [DOI: 10.1016/j.cbs.2026.100011](https://doi.org/10.1016/j.cbs.2026.100011)

MDH produces oxaloacetate (OAA), which is essential for the TCA cycle. Because of this, MDH is needed for aerobic respiration, ATP production, oxidative phosphorylation, cellular energy metabolism. OAA participates in gluconeogenesis by being converted to PEP, ultimately producing glucose. Without OAA, new glucose cannot be synthesized, as it is the “essential intermediate metabolite within the pyruvate carboxylation bypass of gluconeogenesis”.  
* Springer, A. L., Agrawal, S., & Chang, E. P. (2024). Malate dehydrogenase in parasitic protozoans: Roles in metabolism and potential therapeutic applications. Essays in Biochemistry, 68(2), 235–251. [DOI: 10.1042/ebc20230075 ]( https://doi.org/10.1042/ebc20230075)

Parasites can experience dramatic changes in nutrient availability when moving between hosts/life cycle stages. MDH is important in this process because it helps the parasite adapt to changing conditions by regulating NAD+ and NADH balance, contributing to TCA by producing intermediates, and allowing the parasite to survive under aerobic and anaerobic conditions. Because parasites depend on metabolic flexibility, MDH is a good drug target.  
* Swiger, S. L. (2025). New world screwworm. Merck Veterinary Manual. [https://www.merckvetmanual.com/integumentary-system/flies/new-world-screwworm](https://www.merckvetmanual.com/integumentary-system/flies/new-world-screwworm)

To treat livestock, wound care only is often used. There are some topical pyrethroid sprays to use when larvae are present. Some other animals use nitenpyram and lotilaner. Some oral medications like milbemycin is effective. Some oral ones are effective but act more slowly like afoxolaner. Topical lindane and ronnel are less available and restricted because of regulatory concerns.  
* Taylor, D. B., Peterson, R. D., & Moya-Borja, G. E. (1996). Population genetics and gene variation in screwworms (Diptera: Calliphoridae) from Brazil. Biochemical Genetics, 34(1–2), 67–76. [DOI: 10.1007/pl00020597](https://doi.org/10.1007/pl00020597)

Researchers examined the variation of 13 differnet enzyme loci containing MDH, IDH, G3PDH, fumarase, anconitase, and other metabolic enzymes. Across the americas, there was low genetic diversity due to high gene flow between the flies. Furthermore, the MDH locus showed almost no variation among the populations they examined. The dominant MDH allele occured almost every time in Brazil and Costa Rica. This indicates that MDH is highly conserved in the speicies. This is important because the MDH performs essential metabolic functions, and this evidence suggests that the high conservation of enzyme residues in MDH are biologically important and maintained by selection.

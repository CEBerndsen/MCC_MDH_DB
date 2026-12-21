# New World screwworm fly Malate dehydrogenase
# ACRADG_001551
# Genbank ID: KAM7355523.1


## Description of the protein 

Myiasis caused by the New World screwworm fly (Cochilomyia hominivorax) occurs when larvae infest living tissue and feed on the host. This creates severe damage that can turn fatal without intervention (Hailu et al., 2025). Because rapidly growing larvae depend on metabolic energy to survive and continue to develop, enzymes central to metabolism stand out as targets for this antiparasitic research. Malate dehydrogenase (MDH) plays a key part in this network by catalyzing the reversible oxidation of malate to oxaloacetate coupled with the reduction of NAD+ to NADH. In a cell performing near steady state, production and consumption of intermediates stay roughly in balance, and removal of oxaloacetate helps pull the reaction forward to sustain energy flow and ATP generation. Besides its role in the citric acid cycle, malate dehydrogenase acts as an NADH dependent oxidoreductase that links catabolic and anabolic pathways, and supports metabolic shifts across life stages (SPringer et al., 2024). In humans, MDH helps coordinate energy metabolism across cellular compartments. Instead of acting alone, these enzymes support the citric acid cycle, helping move around reducing agents across the membrane to maintain NAD+/NADH balance. They intersect with pathways like gluconeogenesis and glutamine-linked metabolism. Regulatory mechanisms, including post-translational modifications like lysine acetylation, further tune enzyme activity in response to metabolic state. For the New World screwworm MDH, UniProt and other published literature help to give baseline information on sequence features, binding regions, and how energy metabolism supports larval physiology in tissues. Examining how the screwworm enzyme’s binding pocket and metabolic role compare with human MDH1 and MDH2 set up a clear test for whether an inhibitor can disrupt the parasite’s metabolism while leaving the host intact.


1. image of the protein with annotations
![The labeled dimer of ACRADG protein with the conserved sites labeled at the positions found in the ACRADG protein loci and the active site present that is also conserved. There are no modifictions in this protein.](images/annotated_protein.png)
The labeled dimer of ACRADG protein with the conserved sites labeled at the positions found in the ACRADG protein loci and the active site present that is also conserved. There are no modifictions in this protein.

## Comparison of the protein with the human isoforms
2. alignment figure

Aligned image of all three monomer sequences in Mol*. Show is MDH1, MDH2, and ACRADG protein to show the similarities in the structure.

3. image(s) different sites
![The color scale comparison of the screwworm protein, human MDH1 and MDH2. Dark green shows the same amino acid in all three sequences, light green shows the same in two sequences, and white shows no similarity.](images/alignment_green_scale.png)
The color scale comparison of the screwworm protein, human MDH1 and MDH2. Dark green shows the same amino acid in all three sequences, light green shows the same in two sequences, and white shows no similarity.

4. Annotated image(s) of druggable site comparison
![The ideal pocket location for the parasite is obtained from the Pocketeer. The red circle shows pocket 1, the orange shows pocket 11, the focused pocket for this project, and the blue shows pocket 6.](images/pocket_locations_ACRADG.png)
The ideal pocket location for the parasite is obtained from the Pocketeer. The red circle shows pocket 1, the orange shows pocket 11, the focused pocket for this project, and the blue shows pocket 6.

## Predicted druggable site
![The dehydrogenase binding regions are superimposed from human MDH2 (green) and our parasite protein (purple) at pocket 11 location. This shows similarity in structure of each pocket which makes a good selection. LEU 44 shows the starting amino acid for the parasite pocket.](images/druggable_site.png)
The dehydrogenase binding regions are superimposed from human MDH2 (green) and our parasite protein (purple) at pocket 11 location. This shows similarity in structure of each pocket which makes a good selection. LEU 44 shows the starting amino acid for the parasite pocket.

## GNINA data

5. Table of relevant interaction data
![GNINA results after the triazole ligands were added to the library and ran. The affinity increased with molecule 1 being second highest overall.](images/table_4.png)
GNINA results after the triazole ligands were added to the library and ran. The affinity increased with molecule 1 being second highest overall.

6. Image of initial molecule bound to non-human protein
![Aligned image of the parasite MDH dimer recieved from AlphaFold3 and visualized in Mol*](images/aligned_dimer_with_human_molstar.png)
Aligned image of the parasite MDH dimer recieved from AlphaFold3 and visualized in Mol*

7. Images showing the new molecules from DeepFrag and GNINA workflow
![The triazole ligand present in the screwworm MDH before modifications.](images/deepfrag_triazole_derivitize.png)
The triazole ligand present in the screwworm MDH before modifications.


8. Images showing human and non-human protein bound to ultimate molecule
![Final ligands bound to the MDH1 and MDH2 of human and the MDH of the parasite.](images/final_molecule1.png)
Final ligands bound to the MDH1 and MDH2 of human and the MDH of the parasite.
9. Table of final affinities
![The binding affinity for the fragments provided in the given library. Benzene sulfonamide had the highest CNN affinity to the parasite and triazole had the highest overall affinity to the parasite.](images/table_2.png)
The binding affinity for the fragments provided in the given library. Benzene sulfonamide had the highest CNN affinity to the parasite and triazole had the highest overall affinity to the parasite.

## Conclusions and key takeaways
The inhibitor could affect the broader metabolic pathway by disrupting the citric acid cycle and reducing NADH production since it is malate dehydrogenase that would stop working. This could cause the pathways to indirectly slow down and decrease ATP production through oxidative phosphorylation. The effects on the organism would include less ATP and energy available, an unbalanced NAD+ to NADH ration, and the pausing of cycles like the citric acid cycle or processes like glutamine metabolism would all affect how well the parasite could survive and how long it would be able to withstand an environment where it can no longer make certain functionally important processes work. This would be a good therapy option for myiasis disease because it targets the enzyme MDH uses to complete the metabolic cycle, and targeting Pocket 11 on the parasite monomer could disrupt the parasite’s metabolic development and inhibit a response while not interfering as much with human MDH1 or human MDH2. It depends on the ability to inhibit the parasite’s metabolism without disrupting human cellular functions as a means of living. 


## Author

Jenna Glynn


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Hailu, K. T., Kasagga, A., & Haddad, R. R. (2025-10-7). The new world screwworm in the united states: A narrative review anchored to the 2025 travel-associated human case. Cureus. https://doi.org/10.7759/cureus.94039

* Springer, A. L., Agrawal, S., & Chang, E. P. (2024). Malate dehydrogenase in parasitic protozoans: Roles in metabolism and potential therapeutic applications. Essays in Biochemistry, 68(2), 235–251. https://doi.org/10.1042/EBC20230075

* Shimizu, M. (2018). NAD+/NADH homeostasis affects metabolic adaptation to hypoxia and secondary metabolite production in filamentous fungi*. Bioscience, Biotechnology, and Biochemistry, 82(2), 216–224. https://doi.org/10.1080/09168451.2017.1422972

* World Organisation for Animal Health. (n.d.). New World screwworm (Cochliomyia hominivorax). https://www.woah.org/en/disease/new-world-screwworm-cochliomyia-hominivorax/

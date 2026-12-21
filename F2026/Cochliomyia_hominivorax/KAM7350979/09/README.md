# Cochliomyia hominivorax MDH1 Protein
# Genbank: KAM7350979.1


## Description of the protein 

Malate dehydrogenases are found in many living things, all with very similar functions, though the exact structure differs from organism to organism. In general, a malate dehydrogenase oxidizes malate into oxaloacetate by reducing NAD+ to NADH. This reaction is critical to many metabolic pathways, making it a good candidate for drug targeting in parasites.<sup>1</sup> 

In particular, this will talk about the malate dehydrogenase from Cochliomyia hominivorax, also known as the new world screwworm. The screwworm larvae is what passes diseases into warm-blooded mammals. The larvae directly cause myiasis, and though it is generally found in large animals, humans can be infected with this parasite as well. The adult female first lays her eggs around an open wound. The eggs then hatch and the larvae burrow into the wound, feeding on the flesh. The larvae then become pupae and eventually emerge from the host animal as full grown flies.<sup>2</sup>  In these screwworms, malate dehydrogenase (MDH) still plays an important role. As in humans, the malate dehydrogenase in parasites catalyze the reaction between malate and oxaloacetate. In particular, the mitochondrial MDH plays an important role in the tricarboxylic acid cycle while cytoplasmic MDH play important roles in the citric acid cycle, which is crucial to the life of the parasite. Without MDH, the cells of the organism would not be able to grow properly, which points to it being a very good target for potential inhibitor drugs.<sup>3</sup>  

The active site for the screwworm’s MDH protein is already known. The NAD binding site includes residues 11, 13, 14, 15, 16, 42, 87, 88, 89, 90, 108, 129, 131, 155, 187, and 241 and the malate binding site includes residues 2, 98, 131, 158, 162, 187, 235, 242. Together, these two sites form the active site of the MDH1 protein in Cochliomyia hominivorax.<sup>4</sup> 


1. image of the protein with annotations
![active sites on parasitic MDH dimer](images/original_annotated.png) **Figure 1.** Active sites on parasitic MDH dimer

## Comparison of the protein with the human isoforms
2. alignment figure
![Aligned structures of human MDH1 (green and orange), human MDH2 (purple and pink), and parasitic MDH (blue)](images/aligned_mdh1&2&ours.png) **Figure 2.**  Aligned structures of human MDH1 (green and orange), human MDH2 (purple and pink), and parasitic MDH (blue)

3. image(s) different sites
![Binding site on human MDH1](images/mdh1_annotated.png) **Figure 3.** Binding site on human MDH1
![Binding site on parasitic MDH](images/our_protein_annotated.png) **Figure 4.** Binding site on parasitic MDH
## Predicted druggable site
4. Annotated image(s) of druggable site comparison
 **Figure 5.** Predicted binding site on parasitic MDH



## GNINA data

5. Table of relevant interaction data
![GNINA results for our MDH protein with the fragment library.](images/fragment_library_gnina.png) **Figure 6.** GNINA docking results for our MDH protein with the fragment library.
![GNINA results for our MDH protein with the derivatived ligands.](images/derivatized_ligands_gnina.png) **Figure 7.** GNINA results for our MDH protein with the derivatived ligands. Test molecule 1 is a derivatization of purine; test molecules 2, 3, and 4 are derivatives of phenylurea. 

6. Image of initial molecule bound to non-human protein
![Phenylurea bound to our MDH](images/phenylurea_on_our_protein.png) **Figure 8.** Phenylurea bound to the parasitic MDH protein.
![Purine bound to our MDH](images/purine_on_our_protein.png) **Figure 9.** Purine bound to the parasitic MDH protein.

7. Images showing the new molecules from DeepFrag and GNINA workflow
![Test molecule 1 - derivative of purine - on our protein](images/test_molecule_1_our_protein.png) **Figure 10.** Test molecule 1 - derivative of purine - on parasitic MDH protein
![Test molecule 3 - derivative of phenyl urea - on our protein](images/test_molecule_3_our_protein.png) **Figure 11.** Test molecule 3 - derivative of phenyl urea - on parasitic MDH protein.
![Test molecule 4 - derivative of phenyl urea - on our protein.](images/test_molecule_4_our_protein.png) **Figure 12.** Test molecule 4 - derivative of phenyl urea - on parasitic MDH protein.



8. Images showing human and non-human protein bound to ultimate molecule
![Test molecule 2 - derivative of phenyl urea - on our protein.](images/test_molecule_2_on_our_protein.png) **Figure 13.** Test molecule 2 - derivative of phenyl urea - on parasitic MDH protein.
![Test molecule 2 on human MDH1](images/test_molecule_2_on_mdh1.png) **Figure 14.** Test molecule 2 on human MDH1 protein.
9. Table of final affinities
![Final GNINA affinities for human MDH1](images/mdh1_affinities.png) **Figure 15.** Final GNINA affinities for human MDH1 protein - see figure 7 for final GNINA affinities for the parasitic MDH protein.

## Conclusions and key takeaways
Inhibiting parasitic MDH proteins would have a large effect on disrupting the broader metabolic pathway, the citric acid cycle. Because the MDH protein is directly part of this cycle, inhibiting it would block the conversion of malate to oxaloacetate, which is the main function of this protein. With this function being disrupted, the citric acid cycle would be completely stalled. Because no malate would be actively being converted to oxaloacetate, NADH would also not be reduced, causing a buildup and would then limit the parasite ability to complete the critically important citric acid cycle.  

At the level of the entire organism, stopping the citric acid cycle would directly lead to the death of the screwworm. Because the screwworm larvae grow so rapidly by feeding on the flesh of its host, stopping the citric acid cycle would render it unable to create ATP, leading to the death of the parasite and stopping the myiasis in the host.  

Based on the computational experiments done in this project, test molecule 2 was found to be a potential option as a therapeutic. It exhibits high selectivity for the parasitic MDH protein, which would help to stall the citric acid cycle. It also had considerably higher affinity for the parasitic protein, which would help it to stay selective to it rather than also inhibiting the human MDH protein. However, this would need to be further tested with non-computational experiments, which would allow for the true selective nature of this molecule to be tested. 


## Author

Aidan Johnson


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

*(1) Malate Dehydrogenase. https://en.wikipedia.org/wiki/Malate_dehydrogenase 

*(2) New World Screwworm Myiasis. https://www.cdc.gov/dpdx/newworldscrewwormmyiasis/index.html 

*(3) Wang, R.; Hao, J.; Cao, C.; Li, J.; Zhang, X. Molecular Characteristics of the Malate Dehydrogenase (MDH) Gene Family in Spirometra Mansoni (Cestoda: Diphyllobothriidea). Int J Mol Sci 2024-8-13, 25 (16), 8802. https://doi.org/10.3390/ijms25168802  

*(4) Checking your browser - reCAPTCHA. https://www.ncbi.nlm.nih.gov/protein/KAM7350979.1 (accessed 2026-12-10)

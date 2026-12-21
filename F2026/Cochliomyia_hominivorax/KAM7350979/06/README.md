# Species and enzyme
# GenBank number:KAM7350979.1


## Description of the protein 

	Malate Dehydrogenase (MDH) is an oxidoreductase enzyme that catalyzes the reversible conversion of L-malate into oxaloacetate. It is a widely conserved enzyme found across numerous species, including human, Homo sapiens, and the New World screwworm fly, Cochliomyia hominivorax, which are the focus topics here. Despite originating from different spectrums of the animal kingdom, the MDH’s primary catalytic function is preserved. However, amino acid sequences and protein structure do differ slightly when compared side by side, which provides a unique opportunity to influence ligand-binding interactions and specifically target binding pockets in the MDH of the New World screwworm fly.  In humans, MDH exists as two primary isoenzymes, which are the cytosolic MDH1 and the mitochondrial MDH2. Both enzymes still participate in the same malate to oxaloacetate reaction, but occupy different cellular compartments, and have distinct physiological roles (de Lorenzo et al., 2024). Human MDH1 primarily is in the cytoplasm and plays an important role in the malate-aspartate shuttle, which is a pathway that helps transfer reducing equivalents from cytosolic NADH into the mitochondria to support oxidative phosphorylation. Within this pathway, MDH1 catalyzes the conversion of oxaloacetate into malate while oxidizing NADH into NAH+. This reaction generates NAH+, which is essential for the continuation of glycolysis. The malate produced is then transported into the mitochondrial matrix, carry the reduced equivalents of the original NADH It exists as a functional homodimer, meaning it carried two identical protein subunits that interact to form a functional enzyme (Friedrich, 1987). MDH2 exist in the mitochondrial matrix of a cell and is involved heavily in the tricarboxylic acid cycle (TCA), which lends a hand to cellular respiration and creation of NADH, and thus ATP by way of the mitochondrial electron transport chain. MDH2 is responsible for catalyzing oxaloacetate then combines with acetyl-CoA through citrate synthesis, which allows for another round of the TCA to commence. The NADH produced here supplies electrons to the electron transport chain, which leads to the ultimate product, adenosine triphosphate. MDH2 is described in literature as a homodimer as well and it functions as so, but in some cases, it can also exist as a tetramer. If NAH+ is bound to the enzyme, it exists as a tetramer. Studies show that the tetramer version of MDH2 is more active than that of the dimer in the presence of bound NAD+, while the dimer is favored in the events ATP is bound, which acts as an inhibitor of MDH2 activity (de Lorenzo et al., 2024). It is also involved in the malate-aspartate shuttle alongside MDH1, by performing the inverse reaction of its cytosolic counterpart. It does so by converting malate, that is now present in the mitochondria, back into oxaloacetate while producing an NADH. The oxaloacetate is then converted into aspartate, which allows for the malate-aspartate shuttle to continue (de Lorenzo et al., 2024; Pie et al., 2022). The processes described above are conserved when examining the MDH of New World screwworm fly. 
	Malate dehydrogenase contains a substrate binding region which is responsible for recognizing malonate oxaloacetate as well as the cofactor binding region that allows for the attachment of NAD+ and NADH during the enzyme's catalytic reaction. McCue and Finzel (2022) Performed research which investigated the structure of human MDH1 by way of X-ray crystallography and identified malonate which is a substrate analog within the substrate binding pocket. This substrate interacted with several amino acid residues including arginine 92, arginine 98, arginine 162, serine 242, and histone 187. The interaction scene from these residues demonstrates the importance of specific amino acid positionings inside the binding pocket that help stabilize molecules as they enter. Research also characterized that the NAD+ binding region and identified structural differences between human MDH1 and MDH 2 particularly within the loops surrounding the substrate binding pocket. These findings give us insight into the structural features responsible for ligand recognition inside of melee dehydrogenase and establish a strong reference for evaluating predicting sites inside of Cochliomyia hominivorax MDH1. When comparing the amino acid residues and structural arrangements of these binding regions it may help identify differences that could be taken advantage of (McCue & Finzel, 2022).




1. image of the protein with annotations
![Shows a Malate Dehydrogenase One Enzyme isolated from Cochliomyia hominivorax.](images/Annotated_MDH1.png)

## Comparison of the protein with the human isoforms
2. alignment figure
![Displays the isoforms of all MDH's tested during this process aligned by chain.](images/Isomer_Overlay_No_Ligand.png)

3. image(s) different sites
! [Displays the rough bones and inner workings of site](Location_MDH1.png)

## Predicted druggable site
4. Annotated image(s) of druggable site comparison
![Displays the top three binding pockets for each respective simulated enzyme from the Pocketeerv2 program. The red bubble represents the top binding pocket for each individual enzyme while the orange represents the second highest binding, and the blue represents the third highest binding pocket. The red pocket of the first enzyme image was used to determine coordinates for GNINA simulations, based on a geographic overlay of all three enzymes. The blue pocket of the second image was selected, and the yellow pocket of the third image was selected. Binding pocket names/numbers are also attached to their corresponding area](images/Pocket_Comparisons.png)



## GNINA data

5. Table of relevant interaction data
![Table 1. Shows relevant affinity scores of a data base of inhibitors, because Trifluoromethylbenzene scores the best, in this case most negative, affinity score, it was used for simulations and molecule testing.](images/Table_1.png)

6. Image of initial molecule bound to non-human protein
![Shows the final molecule in a 3-Dimensional Space in the hypothesized binding site, in this case those aligned with binding site 12 of Cochliomyia hominivorax's MDH1](images/Original_docked.png)

7. Images showing the new molecules from DeepFrag and GNINA workflow
![Displays the intermediate steps of development to the proposed final molecule](images/Progression_Molecule.png)


8. Images showing human and non-human protein bound to ultimate molecule
![Displays the final test molecule docked in pocket 12 of Cochliomyia hominivorax MDH1's](images/New_Molecule_Pose_Fly.png)
![Displays the final test molecule docked in pocket 5 of Homo sapiens' MDH1](images/New_Model_Pose_Human_MDH1.png)
![Displays the final test molecule docked in pocket 3 of Homo sapiens' MDH2](images/New_Model_Pose_Human_MDH2.png)
9. Table of final affinities
![Table 2. Shows final molecule test(Test C) compared to the original molecule, Trifluoromethyl benzene, Across all MDH samples and their respective organism.](images/Table_2.png)

## Conclusions and key takeaways
Findings from this hypothetical molecule show it to not be as specific as hoped, as binding affinities are very similar among simulations. Based on docking simulation, binding affinity measured in at 5.75 and stayed capped here without completely sacrificing its position. Being that this was the initial affinity for the target MDH, a lesser score would be ideal. Lesser scores were simulated, but the difference essentially falls under negligible. Findings ultimately suggest that while the molecule can occupy the predicted binding pocket it lacks the ability to improve biased binding to Cochliomyia hominivorax's MDH1 binding pockets. 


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

## References

* De Lorenzo, L., Stack, T. M. M., Fox, K. M., & Walstrom, K. M. (2024). Catalytic mechanism and kinetics of malate dehydrogenase. Essays in Biochemistry, 68(2), 73–82. https://doi.org/10.1042/EBC20230086 [10.1042/EBC20230086](https://pmc.ncbi.nlm.nih.gov/articles/PMC11461317/)

* Friedrich, C. A., Morizot, D. C., Siciliano, M. J., & Ferrell, R. E. (1987). The reduction of aromatic alpha-keto acids by cytoplasmic malate dehydrogenase and lactate dehydrogenase. Biochemical Genetics, 25(9–10), 657–669. https://doi.org/10.1007/BF00556210 [] (https://pubmed.ncbi.nlm.nih.gov/2449162/)

* Pei, X., Li, K.-Y., Shen, Y., Li, J.-T., Lei, M.-Z., Fang, C.-Y., Lu, H.-J., Yang, H.-J., Wen, W., Yin, M., Qu, J., & Lei, Q.-Y. (2022). Palmitoylation of MDH2 by ZDHHC18 activates mitochondrial respiration and accelerates ovarian cancer growth. Science China Life Sciences, 65(10), 2017–2030. https://doi.org/10.1007/s11427-021-2048-2 [10.1007/s11427-021-2048-2] (https://pubmed.ncbi.nlm.nih.gov/35366151/)

* McCue, W. M., & Finzel, B. C. (2022). Structural characterization of the human cytosolic malate dehydrogenase i. ACS Omega, 7(1), 207–214. https://doi.org/10.1021/acsomega.1c04385 [10.1021/acsomega.1c04385] (https://pubmed.ncbi.nlm.nih.gov/35036692/)

* Centers for Disease Control and Prevention. (2025, September 10). New World screwworm myiasis. https://www.cdc.gov/dpdx/newworldscrewwormmyiasis/index.html [] (https://www.cdc.gov/dpdx/newworldscrewwormmyiasis/index.html)

* Centers for Disease Control and Prevention. (2024, September13).[] Aboutmyiasis.https ://www.cdc.gov/myiasis/about/index.html](https://www.cdc.gov/myiasis/about/index.html)

* Delgado-Cuellar, O. M., Mosso-González, C., Castañeda-Gómez, J., Vera-Maloof, F. Z., Navarro-Fuentes, K. R., Mejía-Navarro, E. S., & Rincón-León, H. A. (2026). Human Myiasis Resulting from Reemergence of Cochliomyia hominivorax Screwworm, Mexico, 2025–2026. Emerging Infectious Diseases, 32(10). https://doi.org/10.3201/eid3210.261235 [10.3201/eid3210.261235] (https://pubmed.ncbi.nlm.nih.gov/42555514/)

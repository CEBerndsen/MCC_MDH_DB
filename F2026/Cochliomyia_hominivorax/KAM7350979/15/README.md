# Malate dehydrogenase 1 in *Cochliomyia hominivorax* 
# Genbank Number: KAM7350979.1


## Description of Malate Dehydrogenase 

Malate dehydrogenase (MDH) is an oxidoreductase enzyme found in many eukaryotic organisms. It catalyzes the reversible reaction of malate and NAD+ to oxaloacetate and NADH (Springer et al., 2024). It has roles in gluconeogenesis, the Krebb’s cycle, the malate-aspartate shuttle, and the citrate-malate shuttle. There are multiple isoforms of the protein, like cytosolic malate dehydrogenase 1 and mitochondrial malate dehydrogenase 2 found in humans (Öztürk-Çolak et al., 2024).

1. Image of malate dehydrogenase 1 dimer in _Cocliomyia hominivorax_. The C-terminus and N-terminus are labelled. Molecule A and B are the individual monomers. 
![alt text](images/AnnotatedFLYMDH1.png)

The modification site of MDH1 in Cochliomyia hominivorax examined in this study has not been extensively studied as of this point, with the protein only having a computational reconstruction from the whole genome. It has been shown that MDH in Screw Worm flies is relatively conserved between countries in the Isthmus of Panama and South America, providing a potentially useful target for control of this pest (Taylor et al., 1996). 

The aim of this project is to create a molecule that will inhibit the MDH1 of the Screw Worm fly with minimal interactions to the human isoforms. 

## Comparison of the MDH Protein with the Human Isoforms
2. Alignment of Malate dehydrogenase 1 from *Cochliomyia hominivorax* (blue) with Human Cytosolic Malate dehydrogenase 1 (green) and Human Mitochondrial Malate dehydrogenase 2 (orange).
![alt text](images/Mol_ALLMDH.png)

3. Alignment of Malate dehydrogenase 1 from Cochliomyia hominivorax (blue) with Human Cytosolic Malate dehydrogenase 1 (green).
![Alignment of Malate dehydrogenase 1 from Cochliomyia hominivorax (blue) with Human Cytosolic Malate dehydrogenase 1 (green). The proteins are generally aligned, with Human MDH1 appearing closer in structure to Screw Worm Fly MDH1.](images/Mol_HumMDH1FlyMDH1.png)

## Predicted druggable site
4. Image of malate dehydrogenase 1 dimer in Cochliomyia hominivorax with the druggable site. A shows the site in red and B shows important amino acids highlighted.  
![A is the dimer protein, where amino acids involved in one of the binding pockets are highlighted in red. B is a close-up image of the pocket with amino acids involved in binding highlighted in green and labelled. ](images/ABDruggablePocket.png)


## GNINA data

5. Table of best hits from the fragment library, sorted based on Best Affinity. The two best compounds are highlighted in green.
![alt](images/FlyMDH1_BestFragHits.png)

6. DeepFrag Image of Quinoline bound to parasite MDH1.
![alt text](images/QuinolineBound.png)

The quinoline bound to the Fly MDH1 the best out of the given compounds, but still did not have an acceptable affinity for an inhibitor. 

7. Table of DeepFrag and GNINA results from derivatized molecules sorted by Best Affinity. 
![Table of DeepFrag and GNINA results from derivatized molecules sorted by Best Affinity. The final molecule had the best affinity, and was used as the inhibitor.](images/FlyMDH1_GNINAResults.png)

8. Image of the final molecule used as the inhibitor. The molecule was derivatized from quinoline, adding several hydroxyl groups to maximize weak interactions with the surrounding amino acids. 
![Image of the final molecule used as the inhibitor.](images/FinalMolecule.png)

9. Image showing interactions between Screw Worm Fly MDH1 and the final molecule from GNINA. The Fly MDH1 is in yellow, the ligand is in grey, and interactions are labelled. 
![Image showing interactions with the final molecule. The Fly MDH1 is in yellow, the ligand is in grey, and interactions are labelled. Oxygen atoms are labelled in red and nitrogen atoms are labelled in blue.](images/FlyMDH_LigandInteract.png)

10. Image showing interactions between Human MDH1 and the final molecule from GNINA. The Human MDH1 is in red, the ligand is in blue, and interactions are labelled.
![Image showing interactions between Human MDH1 and the final molecule from GNINA. The Human MDH1 is in red, the ligand is in blue, and interactions are labelled. Oxygen atoms are labelled in red and nitrogen atoms are labelled in blue.](images/HumMDH1_LigandInteract.png)

11. Image showing interactions between Human MDH2 and the final molecule from GNINA. The Human MDH1 is in green, the ligand is in purple, and interactions are labelled.
![IImage showing interactions between Human MDH2 and the final molecule from GNINA. The Human MDH1 is in green, the ligand is in purple, and interactions are labelled. Oxygen atoms are labelled in red and nitrogen atoms are labelled in blue.](images/HumMDH2_LigandInteract.png)

12. Table of Best Affinity from the final molecule. 
![Table of Best Affinity from the final molecule. Fly MDH1 is first, Human MDH1 is second, and Human MDH2 is third.](images/FinalAffinityTable.png)

## Conclusions and Key Takeaways
- GNINA results suggest that the developed ligand binds best to the Malate dehydrogenase 1 of _Cochliomyia hominivorax_. 
  - The Best Affinity score was less than -6, and interactions like hydrogen bonding and pi-stacking show that the molecule fits especially well in the protein. 
  - GNINA shows the Human proteins have a lower affinity to the molecule, possibly due to steric hinderance with amino acids. Human MDH2 has a Phenylalanine at position 328 that seems to push the molecule from more favorable interactions. 
- For this reason, the molecule produced in this study may have potential as a therapeutic drug to inhibit malate dehydrogenase 1 of _Cochliomyia hominivorax._

## Author

Kiley Plum


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Öztürk-Çolak, A., Marygold, S. J., Antonazzo, G., Attrill, H., Goutte-Gattat, D., Jenkins, V. K., Matthews, B. B., Millburn, G., Dos Santos, G., Tabone, C. J., FlyBase Consortium, Perrimon, N., Gelbart, S. R., Broll, K., Crosby, M., Dos Santos, G., Falls, K., Gramates, L. S., Jenkins, V. K., … Lovato, T. (2024). FlyBase: Updates to the Drosophila genes and genomes database. GENETICS, 227(1), iyad211.  [DOI](https://doi.org/10.1093/genetics/iyad211)

* Springer, A. L., Agrawal, S., & Chang, E. P. (2024). Malate dehydrogenase in parasitic protozoans: Roles in metabolism and potential therapeutic applications. Essays in Biochemistry, 68(2), 235–251. [DOI](https://doi.org/10.1042/EBC20230075)

* Taylor, D., Peterson, R., & Moya-Borja, G. (1996). Population genetics and gene variation in screwworms (Diptera: Calliphoridae) from Brazil. Department of Entomology: Faculty Publications. [DOI](https://digitalcommons.unl.edu/entomologyfacpub/217)

# Cochliomyia hominivorax and Malate Dehydrogenase 2
# KAM7360529.1 (Genbank)


## Description of the protein 
Malate Dehydrogenase (MDH) is an enzyme present in cells across all domains of life, allowing them to perform aerobic respiration (1). In the citric acid cycle, MDH converts NAD to NADH, in the process creating the oxaloacetate required to restart the cycle and produce more ATP (2). Some life forms also use MDH to perform gluconeogenesis in starvation conditions, converting non-carbohydrate energy sources into glucose (3). 
*Cochliomyia hominivorax*, or the new world screwworm, is a parasitic insect that burrows into and consumes the tissues of living hosts. Myasis, as the condition is called, causes disfigurement and even death if untreated (4). This condition largely affects the poor, elderly, disabled, and those who rear animals, and has been poorly studied historically (5). 
MDH is a promising target for anti-*C. hominivorax* drugs because of its necessity in producing energy. MDH varies greatly in structure even within humans, but the secondary and tertiary structures are largely preserved, allowing the enzyme to operate. For this reason, a drug that binds to *C. hominivorax*-specific amino acids could target these screwworms’ cells and not their human host. 


 1. image of the protein with annotations
 ![Annotated protein image](images/C_hominivoraxAnnotation.png)



 ## Comparison of the protein with the human isoforms

 2. alignment figure
 ![Comparison of *C. hominivorax* MDH (light green) with human MDH1 (blue) and MDH2 (dark green). ](images/Superposition.png)





 3. Image of different sites
 ![Top 5 predicted sites for *C. hominivorax*, circled on the superposition model.](images/SitesSuperposition.png)
 ## Predicted druggable site

 4. Annotated image(s) of druggable site comparison
 ![Image of *C. hominivorax* site 4 (left), location of site (right)](images/C_hominivoraxSite.png)
[Image of location of site (right)](images/C_hominivoraxChosenSite.png)


 ## GNINA data
 5. Table of relevant interaction data

|         Molecule       | CNN Affinity(pK)| 
|-----------------------:|:----------------| 
|NicotinamideIteration2_2|            6.117| 
|NicotinamideIteration2_1|            5.519| 
|NicotinamideIteration1_3|            5.216| 
|NicotinamideIteration2  |            5.118| 
|NicotinamideIteration1_2|            4.786| 
|NicotinamideIteration1  |            4.389| 
|Nicotinamide            |            3.690| 
|Benzoic Acid            |            3.395| 



 6. Image of initial molecule bound to non-human protein
 ![Nicotinamide modeled in *C. hominivorax* pocket 4.](images/Nicotinamide.png)



 7. Images showing the new molecules from DeepFrag and GNINA workflow
 ![Images of Iterations 1.3, 2.1, and 2.2, the final chosen molecule.](images/1_3.png)
[Iteration 2.1](images/2_1.png)
[Iteration 2.2](images/2_2.png)


 8. Images showing human and non-human protein bound to ultimate molecule
 ![Boltz models of the ligand and the MDHs. Purple model is *C. hominivorax*](images/BoltzC_h.png)
[Light green model is MDH1](images/BoltzMDH1.png)
[Blue-green model is MDH2.](images/BoltzMDH2.png)


 9. Table of final affinities

|     Receptor   | Affinity (kcal/mol)| Pose Score | CNN Affinity(pK)|
|---------------:|-------------------:|-----------:|:----------------|
|*C. hominivorax*|              -6.965|       0.637|            6.117|
|Human MDH1      |              -4.701|       0.302|            4.881|
|Human MDH2      |              -5.648|       0.451|            5.956|




 ## Conclusions and key takeaways
This molecule is slightly specific, since it binds better to *C. hominivorax* than to either human MDH, as seen in the Table of final affinities. In particular, it binds much better to *C. hominivorax* than to the human MDH1. Although the The Boltz predictions varied significantly in binding site, leaving the final ligand’s site open in both human MDH models and suggesting it might not bind to the human site location, the binding affinity to MDH2 suggests it may still target human cell MDH in addition to parasitic MDH.
Because MDH plays a major role in the Krebs cycle, enough dispersal of this inhibitor could prevent the cell it enters from producing more ATP. This would eventually kill the cell from lack of energy to perform the tasks it needs to, such as moving in nutrients and moving out waste. If this ligand was sufficiently selective, it could target the screwworm’s cells and not the human patient’s, destroying these so the screwworm is injured or dies. This would prevent the screwworm from burrowing and feeding more, although the potential of an immunological response to these dead screwworms would have to be considered. However, this ligand likely does not have high enough selectivity, and might also target human cells’ MDH, particularly MDH2. 

 


 ## Author

 Eleanor Walsh


 ## License

 Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

 This work is licensed under a
 [Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

 [![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

 [cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
 [cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
 [cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


 ## References


  



Sources:
Akram, M. (2014). Citric acid cycle and role of its intermediates in metabolism. Cell Biochemistry and Biophysics, 68(3), 475–478. https://doi.org/10.1007/s12013-013-9750-1
Failoc-Rojas, V. E., Molina-Ayasta, C., Salazar-Zuloeta, J., Samamé, A., & Silva-Díaz, H. (2018). Case report: Myiasis due to cochliomyia hominivorax and dermatobia hominis: clinical and pathological differences between two species in northern peru. The American Journal of Tropical Medicine and Hygiene, 98(1), 150–153. https://doi.org/10.4269/ajtmh.16-0437 
Berndsen, C.E. GNINA Molecular Docking Workflow. Accessed 11 Dec, 2026.
GNINA: McNutt, A. T.; Francoeur, P.; Aggarwal, R.; Masuda, T.; Meli, R.; Ragoza, M.; Sunseri, J.; Koes, D. R. GNINA 1.0: Molecular Docking with Deep Learning. J. Cheminform. 2021, 13 (1), 43. https://doi.org/10.1186/s13321-021-00522-2.
Hailu KT, Kasagga A, Haddad RR. The New World Screwworm in the United States: A Narrative Review Anchored to the 2025 Travel-Associated Human Case. Cureus. 2025 Oct 7;17(10):e94039. https://doi.org/10.7759/cureus.94039 
Holeček, M. (2023). Roles of malate and aspartate in gluconeogenesis in various physiological and pathological states. Metabolism, 145, 155614. https://doi.org/10.1016/j.metabol.2023.155614
Passaro, S., Corso, G., Wohlwend, J., et al. (2025).
Boltz-2: Towards Accurate and Efficient Binding Affinity Prediction. bioRxiv.
https://doi.org/10.1101/2025.06.14.659707
Pocket Finder: Saberi Fathi SM, Tuszynski JA. A simple method for finding a protein's ligand-binding pockets. BMC Structural Biology 14, 18 (2014). https://doi.org/10.1186/1472-6807-14-18
Wang, R., Hao, J., Cao, C., Li, J., & Zhang, X. (2024). Molecular characteristics of the malate dehydrogenase (Mdh) gene family in spirometra mansoni(Cestoda: Diphyllobothriidea). International Journal of Molecular Sciences, 25(16), 8802. https://doi.org/10.3390/ijms25168802
Wohlwend, J., Corso, G., Passaro, S., et al. (2024).
Boltz-1: Democratizing Biomolecular Structure Prediction. bioRxiv.
Wolyniak, M. J., Frazier, R. H., Gemborys, P. K., & Loehr, H. E. (2024). Malate dehydrogenase: A story of diverse evolutionary radiation. Essays in Biochemistry, 68(2), 213–220. https://doi.org/10.1042/EBC20230076

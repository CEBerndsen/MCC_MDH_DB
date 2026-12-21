# _Cochliomyia hominivorax_ MDH
# GenBank number: KAM7350979.1


## Description of the protein 

Malate dehydrogenase (MDH) is an enzyme that is found in almost all eukaryotic cells and is important as it supports cell proliferation by being involved in lipid synthesis, glutamine metabolism, and redox balance (Parente, et al. 2024). MDH structure and function can be distinct between species due to changes in amino acid sequences, altering the structure of the protein leading to chemical changes. These unique features due to trans-locational modifications in parasitic MDH make them useful for drug targeting, allowing the development of efficient inhibitors in parasites (Springer, et al. 2024).

Metabolic pathway:

**L-Malate + NAD+  ⇌ Oxaloacetate + NADH + H+**

In this reaction, MDH oxidizes malate into oxaloacetate and reduces NAD+ into NADH; NADH is then used as an electron carrier that helps in ATP production (Walker and Tian, 2020). There are two main forms of this reaction that are present in MDH proteins, one being the malate-aspartate shuttle and the other being a part of the TCA cycle. In screwworm flies as well as other eukaryotic species cellular respiration and ATP production is extremely important in carrying out metabolic pathways and being able to function. Flight is a highly energy-demanding activity because of this cellular respiration and ATP production is even more important in flies as they need to survive by gaining nutrients from food and evading predators. 

1. Malate dehydronase parasite structure
![Image of screwworm MDH](images/screwworm_structure.png)

## Comparison of Screwworm MDH & Human MDH1
2. alignment sequences
![Sequence alignment of the two human MDH isoforms and the parasite MDH](images/sequence_alignment_colored.png)
Important binding sites highlighted in green for comparison

3. alignment figure
![Structural alignment of screwworm MDH and human MDH1 dimers](images/structure_alignment.png)
Important active sites are shown within this image and show that the amino acids are conserved between both screwworm and human MDH1. Overall structure and location of specific structures are kept pretty constant and show overall good alignment, meaning that both MDHs should have similar functions.

4. different amino acids observed in binding pockets
![Comparison of identical residue numbers present in the chosen binding pockets of human MDH1 and screwworm MDH](images/table_amino_acids.png)


## Predicted druggable site
5. Annotated image(s) of druggable site comparison
![Observed position of chosen pockets in dimer structure](images/annotated_druggable_site.png)


## GNINA data

6. Table of relevant interaction data
![Best hits in the fragment library of pocket 3 using GNINA](images/table_GNINA.png)
![Derivatization results of isoxazole in pocket 3](images/table_isoxazole.png)
![Derivatization results of tetrazole in pocket 3](images/table_tetrazole.png)


7. Image of initial molecule bound to non-human protein
![Isoxazole molecule bound to screwworm MDH](images/isoxazole.png)
![Tetrazole molecule bound to screwworm MDH](images/tetrazole.png)


8. Images showing human and non-human protein bound to ultimate molecule
![Final derivatized isoxazole and predicted interactions with screwworm MDH pocket](images/final_isoxazole_screwworm.png)
Final derivatized isoxazole and predicted interactions with screwworm MDH pocket
![final derivatized tetrazole and predicted interactions with screwworm MDH pocket](images/final_tetrazole_screwworm.png)
final derivatized tetrazole and predicted interactions with screwworm MDH pocket
![final derivatized isoxazole and predicted interactions with human MDH1 pocket](images/final_isoxazole_human.png)
final derivatized isoxazole and predicted interactions with human MDH1 pocket
![final derivatized tetrazole and predicted interactions with human MDH1 pocket](images/final_tetrazole_human.png)
final derivatized tetrazole and predicted interactions with human MDH1 pocket

9. Table of final affinities
![Comparison of predicted binding affinities of fragments between screwworm MDH and human MDH1](images/final_affinities.png)


## Conclusions and key takeaways
MDH participates in cellular respiration of cells, converting L-malate into oxaloacetate and NAD+ into NADH, an electron carrier that drives oxidative phosphorylation and produces ATP. The steady state is the condition in which metabolic concentrations remain stable through constant reactions, if this is interrupted or disturbed it can cause major problems to cellular function. In this case if the inhibitor was introduced into the MDH of a parasite it could significantly impact the binding sites and steady state, potentially diminishing the amount of oxaloacetate and NADH produced or even blocking it out completely. If this does occur, the low amount of NADH generated will negatively impact the production of ATP, having major effects on the development and survival of parasites, like screwworms. If this is the case, then inhibitor molecules, isoxazole and tetrazole, could be great therapeutic drugs for humans containing parasites like screwworms. If the drug is taken it can have a favorable binding selection for the parasite MDH instead of the human MDH, suppressing ATP production in said parasite and ultimately killing it allowing the human to persist.

Based on the results given to us, we can make an assumption that isoxazole and tetrazole are pretty good inhibitors and could be used for therapeutics. Both of these molecules were predicted to have a higher selectivty for screwworm MDH then human MDH1. There are some differences in results between GNINA and Boltz due to the predicting program that is used in both and also the information that was given to each. But, overall the molecules seemed to have a higher affinity for screwworm MDH which can help with drug targeting and inhibiting cell proliferation.


## Author

Jayden Paranandi


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Parente, Amy D., et al. “Physiology of Malate Dehydrogenase and How Dysregulation Leads to Disease.” Essays in Biochemistry, vol. 68, no. 2, July 2024, https://doi.org/10.1042/ebc20230085.

* Walker, M. A., & Rong, T. (2018). NAD(H) in mitochondrial energy transduction: Implications for health and disease. Mitochondria Biology, 3, 101–109. https://doi.org/10.1016/j.cophys.2018.03.011 

* Springer, Amy L, et al. “Malate Dehydrogenase in Parasitic Protozoans: Roles in Metabolism and Potential Therapeutic Applications.” Essays in Biochemistry, vol. 68, no. 2, June 2024, pp. 235–51, https://doi.org/10.1042/ebc20230075. Accessed 11 Dec. 2026.

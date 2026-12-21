# _Cochliomyia hominivorax_ MDH2
# Genbank: KAM7355523.1


## Description

Malate dehydrogenase (MDH) is present in all living organisms because it is a crucial metabolic enzyme that supports cell and biosynthetic needs, and maintains redox balance (Parente et al., 2024). There are two MDH isoforms: MDH1 that is in the cytoplasm, and MDH2 that is in the mitochondria. The isoform and target organism that this report will focus on is MDH2 that is found in _Cochliomyia hominivorax_ (New World screwworm fly). MDH2 is a component of the citric acid cycle used by cells to produce energy. It catalyzes the conversion of malate into oxaloacetate by reducing NAD+ to NADH. This reaction is step 8 of the citric acid cycle, and promotes the synthesis of ATP and continuation of the overall cycle. MDH2 also helps maintain metabolic steady-state by balancing the amounts of malate, oxaloacetate, and NADH as the cell’s metabolic needs change. Studies on the modification of the MDH2 site show that some mutants exhibited diminished catalytic activity, but with unaffected Km values for malate and oxaloacetate, while some resulted in an increased affinity for several inhibitors over the original enzyme (Wright & Viola, 2001). The parasite, _C. hominivorax_, causes myiasis when its larvae infest the living tissues of warm-blooded animals (CDC, 2025). Symptoms such as wounds, infections, and tissue damage can result from this infestation. There has not been any research done on _C. hominivorax_ that links MDH as a contributor or cause of myiasis. Subsequently, future research could be done to test this hypothesis.


![alt text](images/annotated_proteinstructure.png)
**Figure 1.** Boltz generated dimer of _C. hominivorax_ MDH2 containing molecules A and B. The yellow ribbon-like regions highlight the N- and C- terminus of each molecule. The circled region highlights the dimer interface region. The magenta circled regions highlight the active sites.

## Comparison of the protein with the human isoforms
![alt text](images/greenscale_align.png)
**Figure 2.** Greenscale sequence alignment of _C. hominivorax_ MDH2, human MDH1, and human MDH2.

![alt text](images/protein_isoforms_align.png)
**Figure 3.** Mol* alignment of the dimer structures of _C. hominivorax_ MDH2, human MDH1, and human MDH2. Orange and green show our protein’s structure. Blue represents human MDH1 and MDH2 structures. A), B), C), and D) represent different perspectives of the same alignment. 

## Predicted druggable site

![alt text](images/protein_site.png)
**Figure 4.** Pocket location of _C. hominivorax_ MDH2 based on pocketeer. The red sphere represents the top binding pocket (x = -9.49; y = -6.83; z = 1.68). Dimer interface and C- and N-terminus are also labeled.



## GNINA data

**Table 1.** Top 5 initial GNINA fragment library results of _C. hominivorax_ MDH2.
![alt text](images/initial_lib_hits.png)

![alt text](images/initial_ligand_wi.png)
**Figure 5.** Predicted binding of benzenesulfonamide and pyridone to _C. hominivorax_ MDH2. 


DeepFrag and GNINA workflow
![alt text](images/deriv_benzene.png)
**Figure 6.** Derivatization of benzenesulfonamide to benzenesulfonamide_test1 to benzenesulfonamide_test3. Amino acids surrounding the ligand were labeled, and interactions were annotated. 

![alt text](images/deriv_pyridone1to3.png)
**Figure 7.** Derivatization of pyridone to pyridone_test1 to pyridone_test3. Amino acids surrounding the ligand were labeled, and interactions were annotated. 

![alt text](images/deriv_pyridone2to4.png)
**Figure 8.** Derivatization of pyridone to pyridone_test2 to pyridone_test4. Amino acids surrounding the ligand were labeled, and interactions were annotated. 



![alt text](images/final_cmpd_inparasiteprotein.png)
**Figure 9.** Comparison of GNINA and Boltz generated benzenesulfonamide_test3 ligand in C. hominivorax MDH2. Amino acids surrounding the ligand were labeled, and interactions were annotated

![alt text](images/final_cmpd_inmdh2.png)
**Figure 10.** Comparison of GNINA and Boltz generated benzenesulfonamide_test3 ligand in human MDH2. Amino acids surrounding the ligand were labeled, and interactions were annotated

**Table 2.** Predicted binding affinities between benzenesulfonamide_test3 with _C. hominivorax_ MDH2 and human MDH2.
![alt text](images/final_compare.png)

## Conclusions and key takeaways
Benzenesulfonamide_test3 was chosen as the most promising inhibitor compound based on the predicted binding affinity values, as well as the weak interactions with the surrounding residues. The result of two rounds of derivatization improved the binding affinity from -5.44 to -7.3, CNN affinity from 3.4 to 3.92, and CNN VS score from 1.94 to 2.18. Moreover, benzenesulfonamide_test3 showed a more favorable selectivity for _C. hominivorax_ MDH2 than human MDH2. MDH2 had lower values for ¾ affinities, there was a gap of 1.17 for binding affinity, 0.05 for CNN pose score, and 0.09 for CNN VS score (table 2). The higher observed affinity values would suggest that benzenesulfonamide_test3 binds better in _C. hominivorax_ MDH2 than human MDH2. There are also some slight differences in the weak interactions between the Boltz and GNINA, but overall they are somewhat similar. In the Boltz structure, there are a total of eight residues the ligand interacts with to create nine hydrogen bonds (fig. 9). These interactions can help stabilize the ligand within the binding pocket. A higher number of weak interactions could also mean the ligand binds better and is more selective for _C. hominivorax_ MDH2. In the human MDH2 Boltz structure, there are a total of six residues the ligand interacts with to create seven hydrogen bonds (fig. 10). The differences in the amino acids and their interactions with the ligand may explain why the compound is predicted to bind more favorably to the parasite protein. Overall, by comparing the weak interactions of the ligand in _C. hominivorax_ MDH2 vs. human MDH2, there is support that benzenesulfonamide_test3 is selective for my parasite protein, but it cannot be determined as a confirmed selective inhibitor.



## Author

Vicky Chen


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* CDC. (2025, September 10). New World Screwworm Myiasis. CDC. https://www.cdc.gov/dpdx/newworldscrewwormmyiasis/index.html 

* Parente, A. D., Bolland, D. E., Huisinga, K. L., & Provost, J. J. (2024). Physiology of malate dehydrogenase and how dysregulation leads to disease. Essays in biochemistry, 68(2), 121–134. https://doi.org/10.1042/EBC20230085

* Wright, S. K., & Viola, R. E. (2001). Alteration of the specificity of malate dehydrogenase by chemical modulation of an active site arginine. Journal of Biological Chemistry, 276(33), 31151–31155. https://doi.org/10.1074/jbc.M100892200

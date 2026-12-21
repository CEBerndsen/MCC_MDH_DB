# Lactate Dehydrogenase (_Cyclospora cayetanensis_)
# Uniprot ID: A0A6P6RRJ7


## Description 

The protein, L-lactate dehydrogenase, is a ubiquitous enzyme found in virtually all plants and animals. It plays a key role in the central metabolic pathway of these organisms (Chatterjee et al., 2024). The LDH focused on in this class has been from the parasite Cyclospora cayetanensis (Uniprot, N.D). Cyclospora cayetanensis is an apicomplexan parasite that is known to cause seasonal foodborne outbreaks of the diarrhoeal illness cyclosporiasis (Barratt et al., 2022). In this organism, LDH plays a key role in converting NADH and Pyruvate to (s)-Lactate and NAD+ in a reversible reaction. LDH has both a NAD(P)-binding Rossmann-fold domain and an LDH C-terminal domain-like structure, which together facilitate cofactor binding and substrate positioning (Uniprot, N.D.). When it comes to metabolic pathways, lactate-dehydrogenase plays a crucial role as a terminal enzyme in anaerobic glycolysis. LDH catalyzes the interconversion of pyruvate and lactate alongside nucleotide cofactor recycling of NADH and NAD+ (Liu et al., 2016). LDH is critical in order to sustain uninterrupted glycolytic flux under the fluctuating oxygen tensions found in host tissues (Liu et al., 2016). 


1. The LDH dimer found in Cyclospora cayetanensis is shown highlighting major structural features and binding/active-site regions. Chain A (orange) and Chain B (green) associate across the dimer interface (magenta/purple), with N-termini (M1, dark blue circles) and C-termini (K330, red circles) marked on each subunit. Key binding and catalytic regions are circled on both chains; positions 16–21 (GSGMIG, bright green), 40 (D40, light blue), 107 (N107, tan/peach), 130–132 (ITN, cyan), and 187 (H187, dark brown).
![alt text](images/LDH_dimer_labeled_molstar.png)

## Comparison of the protein with the human isoforms
2. Superimposed image of LDH in Cyclospora cayetanensis and LDHA(B,C,D) in humans using monomer structures Five sequences taken from UniProt, ran in AlphaFold3 as monomers to make it easier to visualize, and then all five folded proteins were superimposed and colorcoded in Mol*. Teal is LDH, orange is LDHA, purple is LDHB, pink is LDHC, and green is LDHD.
![alt text](images/monomer_superimposed_LDH(A,B,C,D)_molstar.png)

## Predicted druggable site
4. Lactate Dehydrogenase in _Cyclospora cayetanensis_ is represented with a pink chain. The chosen druggable pocket was pocket 9. The highlighted and labeled residues in the figure are the amino acids that play a role in the pocket. 
![alt text](images/predicted_druggable_site.png)



## GNINA data

5. Table of the top 18 compounds, their affinity scores, CNN pose scores, CNN affinity, CNN VS scores, and their corresponding SMILES strings.
![alt text](images/GNINA_scores.png)

6. Image of initial molecule (shown in orange) bound to the non-human LDH (shown in blue and pink). The pink dotted lines shown hydrogen bonds between the benzoic-acid ligand and the LDH protein. 
![alt text](images/initial_molecule_bound_LD.png)

7. Images showing the new molecules from DeepFrag and GNINA workflow. A total of three tests were run to modify the chosen benzoic-acid ligand. The first test was named either Test1 or Test2. The second test was either named Test1x or Test2x (depending on which protein part was used for furthur modification). The third and final test was either named Test1xx or Test2xx.
![alt text](images/Test_1_2.png)
![alt text](images/Test_1x_2x.png)
![alt text](images/Test_1xx_2xx.png)

8. Images showing both the human LDHA and the non-human LDH protein bound to the modified benzoic_acid ligand. These weak interactions between the ligand and protein are visualized using Mol*.
![alt text](images/LDH_weak_interactions.png)
![alt text](images/LDHA_weak_interactions.png)

9. Table of final affinities for confidence and ligand scoring of modified benzoic-acid with LDH and LDHA. This was generated using Boltz2.
![alt text](images/final_boltz2_affinities.png)

## Conclusions and key takeaways
In conclusion, the modified benzoic-acid ligand is specific for the lactate dehydrogenase found in the parasite _Cyclospora cayetanensis_. Depending on which colab you view, Boltz suggests there are six hydrogen bonds between the modified benzoic_acid ligand and the parasitic LDH, while GNINA shows two hydrogen bonds and a van der waal force. This suggests that it binds to the chosen pocket well. When compared to the human LDHA, it can be observed that there is only one bond present, and only in the GNINA colab, suggesting that the modified protein does not bind well to the modified ligand. As well, the Boltz ligand_iptm score shows that the modified ligand binds almost 20% better to the parasitic LDH (0.9920) when compared to the human LDHA (0.7443). As a therapeutic candidate, this selective parasitic LDH inhibitor is important because targeting a core metabolic process can severely impair parasite fitness, while the overall lack of hydrogen bonding with the human LDHA reduces the likelihood of off-target toxicity in human host glycolytic tissues. However, the drug cannot be considered fully successful until it can be tested and determined that the parasite is unable to bypass LDH by using alternative NAD+ regenerative pathways. Since LDHA was specifically researched, another issue that could arise could be if there is a cross-reactivity with other isoforms, such as LDHB, LDHC, or LDHD.

## Author

Katie Ferrell


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Chatterjee Y, Bhowal B, Gupta KJ, Pareek A, Singla-Pareek SL. Lactate Dehydrogenase Superfamily in Rice and Arabidopsis: Understanding the Molecular Evolution and Structural Diversity. Int J Mol Sci. 2023 Mar 21;24(6):5900. [doi: 10.3390/ijms24065900.](DOI link)

* Uniprot. (n.d.). UniProt. Retrieved November 9, 2026, from https://www.uniprot.org/uniprotkb/A0A6P6RRJ7/entry 

* Barratt JLN, Shen J, Houghton K, Richins T, Sapp SGH, Cama V, Arrowood MJ, Straily A, Qvarnstrom Y. Cyclospora cayetanensis comprises at least 3 species that cause human cyclosporiasis. Parasitology. 2023 Mar;150(3):269-285. [doi: 10.1017/S003118202200172X.](DOI link)

* Liu S, Wang L, Zheng H, Xu Z, Roellig DM, Li N, Frace MA, Tang K, Arrowood MJ, Moss DM, Zhang L, Feng Y, Xiao L. Comparative genomics reveals Cyclospora cayetanensis possesses coccidia-like metabolism and invasion components but unique surface antigens. BMC Genomics. 2016 Apr 30;17:316.[doi: 10.1186/s12864-016-2632-3.](DOI link)

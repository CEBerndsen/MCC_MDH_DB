# L-lactate Dehydrogenase (_Cyclospora species_)
# A0A6P5WFA9


## Description of the protein 

L-lactate Dehydrogenase (Uniprot ID: A0A6P5WFA9) belongs to the organism Cyclospora cayetanensis, which is a microscopic parasite that infects the small intestine and causes an intestinal illness called cyclosporiasis. According to UniProt, its annotated NAD+ cofactor-binding residues are at positions 10-15, 34, and 96. Substrate-binding residues are at positions 83, 89, 121, and 152, with the catalytic active site (proton acceptor) located at position 176.  Cyclospora cayetanensis utilizes LDH to regenerate NAD+ for anaerobic glycolysis while it invades the environment of human intestinal epithelial cells, which is limited in oxygen. The rapid replication they undergo requires substantial amounts of energy in the form of ATP, LDH catalyzes the reduction of pyruvate to L-lactate while oxidizing NADH back into NAD+ in a redox reaction. LDH also helps to maintain cellular redox balance by preventing pyruvate accumulation during asexual multiplication inside host cells, in which the parasite rapidly consumes glucose.


1. image of the protein with annotations


## Comparison of the protein with the human isoforms
2. alignment figure


3. image(s) different sites
![Aligned binding pockets of LDHA and L-lactate Dehydrogenase](images/AlignedBindingPockets_labeled.png)
## Predicted druggable site
4. Annotated image(s) of druggable site comparison
![Labeled binding pocket/drug site for LDHA](images/LDHA_drugsite.png)
![Labeled binding pocket/drug site for L-lactate Dehydrogenase](images/Llactate_drugsite.png)


## GNINA data

5. Table of relevant interaction data
Name	Best Affinity (kcal/mol)	CNN Pose Score	CNN Affinity (pKa)	CNN VS Score
L-lactate Dehydrogenase (parasite)	-4.3	0.7919	3.05	2.4128
LDHA (human) 	-5.0	0.6809	3.5	2.834



6. Images showing the new molecules from DeepFrag and GNINA workflow
![Modified Indole](images/LDHA_residue_charges.png)


7. Images showing human and non-human protein bound to ultimate molecule
![Modified indole bonded to parasite L-lactate Dehydrogenase](images/Llactate_hydrophobicity.png)
![Modified indole bonded to human LDHA](images/LDHA_hydrophobicity.png)

8. Table of final affinities
Job Name 	Complex pLDDT	pTM	ipTM/Ligand iPTM	Affinity 	Affinity prob. 
L-lactate and indole (modified)	0.952	0.967	0.817	1.709	0.346
LDHA and indole (modified) 	0.956	0.971	0.596	1.602	0.248


## Conclusions and key takeaways
-- The modified indole shows preferential structure confidence and higher predicted predicted binder probability for C. cayentanensis L-lactate Dehydrogenase over human LDHA. 
-- L-lactate indole test 1 achieved a substantially higher ligand confidence, higher overall model confidence, and higher binder probability. Across both targets, adding the modified indole improved docking affinity and CNN affinity over the unsubstituted indole.
-- The modified indole improves steric and hydrophobic complementarity within the more neutral, hydrophobic pocket of L-lactate Dehydrogenase, whereas the more basic/charged and loop differences in human LDHA reduce interface confidence. Inhibiting L-lactate Dehydrogenase blocks cytosolic NAD+ regeneration during anaerobic glycolysis in human intestinal enterocytes, which stops the generation of ATP and parasite replication. Because the modified indole exhibits modest fragment-level potency, it serves as a promising start for optimization. 

## Colab notebook links
https://jmuedu-my.sharepoint.com/:u:/r/personal/berndsce_jmu_edu/Documents/Work/Teaching/CHEM361/F2026/class_data/PROJECT_4/Hazelwood_E/Data/Boltz/Boltz2colab.ipynb?d=waf263712748045b09fc44a6be3d8a8a5&csf=1&web=1&e=LSJjk2
https://jmuedu-my.sharepoint.com/:u:/r/personal/berndsce_jmu_edu/Documents/Work/Teaching/CHEM361/F2026/class_data/PROJECT_4/Hazelwood_E/Data/GNINA%20%26%20DeepFrag/GNINAcolab.ipynb?d=wf6d85ef9e3cb497d9994cf401b59da0a&csf=1&web=1&e=MZUJN1

## Emileigh Hazelwood



## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References


)

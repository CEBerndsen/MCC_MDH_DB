# L-Lactate Dehydrogenase (_Clyclospora cayetanensis_)
# A0A6P5WFA9


## Description of the protein 

My protein for this project is L-lactate dehydrogenase and the organism name is Cyclospora cayetanensis (Uniprot ID: A0A6P5WFA9). Lactate dehydrogenase is an oxidoreductase isoenzyme that catalyzes the reversible reaction between pyruvate and lactate. Even though they’re different isoenzymes, they all perform the same reversible reaction of pyruvate to lactate with the regeneration of NAD+ (Khan, Amjad A., et al. 2020). Lactate dehydrogenase is an enzyme of an anaerobic metabolic pathway. (Farhana and Lappin. 2023) The anaerobic metabolic pathway that lactate dehydrogenase participates in is Lactic Acid Fermentation. The whole metabolic pathway is Glucose → Glycolysis → ATP and Pyruvate → Lactate and then a revolving circle of NADH converting NAD+ to regenerate for Glycolysis. Lactate dehydrogenase only participates in the reversible single step reaction, Pyruvate + NADH <-> Lactic Acid + NAD+, in the metabolic pathway that regenerates NAD+ so glycolysis can continue generating ATP. (Clark, M. A., Choi, J., & Douglas, M. 2018). 





![alt text](images/annotateddimerfig5.png)

## Comparison of the protein with the human isoforms
![alt text](images/greenalignment.png)

![alt text](images/superimposedalign3.png)

Figure 1 shows the alignment of the sequence of my given protein, L-lactate dehydrogenase, compared to the four different isoforms for human lactate dehydrogenase. Comparing my protein to the LDH isoforms, it is most similar to LDH1 and LDH4. While there is a lot of mismatch in my protein’s sequence to the LDH isoforms sequences, almost always when my protein’s sequence is green, LDH1 and LDH4 are also highlighted green. LDH2 has a lot of areas in its sequence where it does not match up with the other isoforms and my protein. LDH3’s sequences start way before my protein and the other isoforms sequences start. LDH3 starts with ‘MGEP…’ but eventually gets to ‘MATL…’ where the rest of the other isoforms and my protein start their sequences. In Figure 2, shows the superimposed structures in Mol*. One of the main structural differences that can be seen is the N termini in the green protein being significantly longer than the N termini of the orange protein. This represents where in the human lactate dehydrogenase where it starts with ‘MATL…’ and my protein starts differently with ‘MPRP…’. Based on the figure 1, my protein has significant gaps starting at the N termini compared to the straight sequence that is in all the isoforms. This comparison was used to help confirm which pocket to choose to determine selectivity between my protein and the human LDH protein. The pocket that was chosen was pocket six, and pocket six’s residues start around 147 in my protein’s sequence. Looking at figure 1, there are a lot of gaps and unmatched residues in my sequence compared to the other LDH isoforms sequences around that area. This data alignment helped confirm the results of the Pocketeer that pocket six was an efficient choice to make a selective druggable pocket. 


## Predicted druggable site
![alt text](images/pocketeerinfo.png)
![alt text](images/toppocketvis.png)
![alt text](images/ultliginteractions.png)

To identify the pocket that would be used as the binding pocket, Pocketeer was used. Pocketeer allowed the protein file to be put through and identify what the top pockets are for the protein and what the score for each of those pockets are. In Figure 6, the output pockets for my protein, L-lactate dehydrogenase, are shown. Pocketeer was also run for the Human LDH and to identify the druggable pocket that I used, I compared both of their Pocketeer information and identified that pocket six would be the best pocket. I chose this pocket due to the difference of scores between Human LDH and my protein, that it processed as one of the top pockets, seen in figure 7, and the difference of the pocket’s properties. Once the pocket was identified, I recorded each of the centroid numbers for pocket six and used that data to input into GNINA. Figure 13 shows the predicted interactions with the ligand. GNINA predicted that the ultimate ligand created will bind to Asp 34, Gly 12, and Ile 14 forming non-covalent interactions. This is not pocket six's residues, rather it is NAD+ cofactor's pocket residues which happens to be adjacent to pocket six. This could've happened due to the fact that the docking parameters in GNINA were too big and selected that NAD+ cofactor pocket would form a better interaction with the ligand as opposed to pocket six. 


## GNINA data



![alt text](images/gninaworkflowmyprot.png)
![alt text](images/ultimatestructure.png)
![alt text](images/humanldhgninainfo.png)



![alt text](images/gninaboltzcomparison.png)
![alt text](images/firstliginteractions.png)



To determine which compound to start derivatizing in DeepFrag, GNINA was used with a fragment library with multiple compounds in a fragment library. Figure 8 shows the original fragment library with the best affinity and CNN pose scores. Benzenesulfonamide had the best affinity score, so I decided to derivatize benzenesulfonamide. Before I derivatized benzenesulfonamide, I wanted to see the interactions that the ligand had with the surrounding structures (figure 14). The benzenesulfonamide ligand had interactions with Asn 96 and Asn 120, which are both binding sites according to the Uniprot database. When benzenesulfonamide was derivatized, I picked a point on the ligand that faced towards the outside of the molecule, and I picked the best add on based on the highest score outputted in DeepFrag. GNINA was re-ran again to make sure that the add-on would increase the binding affinity. In figure 9, the binding affinity did rise to -8.21 kcal/mol. Benzenesulfonamide_1/Benzenesul1 was inputted into DeepFrag once more to pick another add-on to hopefully raise the binding affinity. Figure 10 shows the ultimate smile structure generated by DeepFrag with all the add-ons. GNINA was run one more time to show the ultimate structure, named Ult_smiles, had a binding affinity of -9.24 kcal/mol (figure 9). While I was satisfied with that binding affinity to stop derivatizing, to make sure the drug was selective to my protein, GNINA was run with the ultimate SMILES and human LDH. In figure 11, human LDH is shown to have a smaller binding affinity for the ultimate structure, having a binding affinity of -8.299 kcal/mol.  Finally, to compare how the ligand binded to the pocket to how the ligand might be predicted to bind, I superimposed the predicted Boltz structure and GNINA structure (figure 12). The ligands do not match up to where they were bound on each of the proteins, but that is expected. For the GNINA structure, I told it exactly where to bind the ligand to, but for the Boltz, the ligand binds to where it thought it was best. 
 



## Conclusions and key takeaways
I would say that my molecule is specific to my protein compared to the human LDH. Based on the GNINA data, the ultimate molecule's binding affinity is greater with -9.24 kcal/mol compared to human LDH's binding affinity to the ultimate molecule which was -8.28 kcal/mol. Choosing pocket six did increase the binding affinity for my protein compared to the human protein, so it suggested potential selectivity. It was surprising to see my predicted GNINA ligand bind to the NAD+ cofactor residues instead of the pocket 6 residues. It was determined that GNINA did that because pocket 6 and NAD+ cofactor pocket are adjacent and the docking parameters were too big to differentiate so GNINA bounded the ligand to the pocket which would form the best reactions, which would be the NAD+ cofactor residues. It is known that lactate dehydrogenase participates in Lactic Acid Fermentation, specifically the reversible reaction between pyruvate and lactate. If this ultimate molecule were to work, it could disrupt the process between pyruvate and lactate which would then impair the process of NAD+ being regenerated. The whole metabolic pathway would be disrupted and would not be able to work. While it is unconfirmed that this ultimate molecule created does disrupt the metabolic pathway, it is not impossible. Further testing would be needed to confirm if this ultimate molecule created does work and would disrupt the metabolic pathway. 

## Author

Emersyn Duff


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Clark, M. A., Choi, J., & Douglas, M. (2018). 7.5 Metabolism without oxygen. In Biology 2e. OpenStax. [DOI](https://openstax.org/books/biology-2e/pages/7-5-metabolism-without-oxygen)

* Khan, Amjad A., et al. “The Biochemical and Clinical Perspectives of Lactate Dehydrogenase: An Enzyme of Active Metabolism.” Endocrine, Metabolic & Immune Disorders - Drug Targets, vol. 20, no. 6, July 2020, pp. 855–68. DOI.org (Crossref) [DOI](https://doi.org/10.2174/1871530320666191230141110)

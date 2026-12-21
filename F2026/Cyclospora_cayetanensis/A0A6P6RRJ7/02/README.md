# _Cyclospora cayetanensis_ L-lactate dehydrogenase
# A0A6P6RRJ7


## Description of the protein 

Lactate dehydrogenase (LDH) catalyses the reversible reduction of pyruvate to L-lactate which is dependent on NADH. The reaction involves a hydride transfer from C4 of the NADH nicotinamide ring to the carbonyl carbon of pyruvate. The active site, histidine, held in place and protonated by a neighboring aspartate, donates a proton to the carbonyl oxygen. Specifically, in the C. cayetanensis enzyme, the catalytic residues are His187 and Asp160, Arg163 anchors the substrate carboxylate, and Arg100 and Asn132 polarize the carbonyl. The enzyme is a dimer, with each subunit carrying their own independent active site. Under oxygen-limited conditions, when glycolysis must be performed, LDH regenerates NAD+ from NADH, allowing ATP production to continue (Jakubowski and Flatt, 2018).


1. Image of the protein with annotations
![LLDH AlphaFold3/Boltz dimer image with Molecule A, Molecule B, the dimer interface, the N-terminus of each molecule, and the C-terminus of each molecule labeled. Dark blue color indicating high confidence. Light blue color indicating medium confidence. Yellow color indicating low confidence.](images/LLDH_Annotated.png)

## Comparison of the protein with the human isoforms
2. Alignment figure
![Sequence alignment of the Uniprot Parasitic LLDH, Human LDHA, Human LDHB, Human LDHC, and Human LDHD. The highlighted green portions indicate where the sequences align.](images/LLDH_HumanLDH_Alignment.png)

3. Image(s) different sites
![Mol* image of superposed alignment of Uniprot Parasitic LLDH (Pink), Human LDHA (Orange), Human LDHB (Green), Human LDHC (Blue), and Human LDHD (Purple).](images/Uniprot_Alignment_HumanLDHA_HumanLDHB_HumanLDHC_HumanLDHD_ParasiteLLDH.png)

## Predicted druggable site
4. Annotated image(s) of druggable site comparison
![Parasitic LLDH binding pocket residues (pink) with active site residues Arg100, Arg163, and His187 labeled (green), as well as N and C termini labeled (red).](images/Labled_ParasiticLLDH_Binding_Pocket.png)


## GNINA data

5. Table of relevant interaction data
![Image of ligand affinities bound to parasitic LLDH.](images/Table_Affinities.png)

6. Image of initial molecule bound to non-human protein
![Image of quinoline ligand bound to parasitic LLDH.](images/QUINOLINE_ParasiticLLDH.png)

7. Images showing the new molecules from DeepFrag and GNINA workflow
![Image of first modified quinoline ligand bound to parasitic LLDH.](images/Fused_ParasiteLLDH.png)
![Image of second modified quinoline ligand bound to parasitic LLDH.](images/Fused(1)_ParasiteLLDH.png)
![Image of third modified quinoline ligand bound to parasitic LLDH.](images/Fused(2)_ParasiteLLDH.png)
![Image of fourth modified quinoline ligand bound to parasitic LLDH.](images/Fused(3)_ParasiteLLDH.png)
![Image of fifth modified quinoline ligand bound to parasitic LLDH.](images/Fused(4)_ParasiteLLDH.png)
![Image of sixth modified quinoline ligand bound to parasitic LLDH.](images/Fused(5)_ParasiteLLDH.png)


8. Images showing human and non-human protein bound to ultimate molecule
![Image of final modified quinoline ligand bound to parasitic LLDH.](images/Gnina_ParasiticLLDH_Pocket.png)
![Image of final modified quinoline ligand bound to human LDHB.](images/Gnina_HumanLDHB_Pocket.png)

9. Table of final affinities
![Image of final ligand affinities bound to parasitic LLDH and human LDHB.](images/ParasiticLLDH_HumanLDHB_Affinities.png)

## Conclusions and key takeaways
The protein sequence of parasitic LLDH and the coordinates of binding pocket 1 were then embedded into Gnina along with a .csv library file containing 19 fragments of potential inhibitors. The potential inhibitor with the highest binding affinity was then imported into DeepFrag and derivatized. Modifications were repeated until an affinity of -10.72 was reached. The final derivatized molecule was then docked into the human LDHB protein to confirm it had a lower affinity (-9.07). A .csv file with the parasitic LLDH protein sequence, the human LDHB protein sequence, and the final derivatized smiles string was then imported into Boltz2 to further confirm the differences in binding affinity. The Gnina and Boltz2 outputs were then compared in Mol* to determine the weak interactions of the ligand. On the parasitic LLDH, there were more ionic interactions indicated (4 from Gnina and 1 from Boltz2) than on the human LDHB (1 from Gnina and 0 from Boltz). These salt-bridges support the stronger binding affinity for the parasitic LLDH. 


## Author

Ashleigh Bethea


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* CDC. (2026, September 21). Clinical care of cyclosporiasis. Cyclosporiasis.(https://www.cdc.gov/cyclosporiasis/hcp/clinical-care/index.html)

* Claude AI. (2026, December 10). How would a structure-guided inhibitor design compare to the typical pharmacological approach of screening a million compounds to find a hit and determining selectivity later? [Generative AI chat](Claude AI)

* Fundamentals of biochemistry(Jakubowski and flatt). (2018, December 2). Biology LibreTexts. (https://bio.libretexts.org/Bookshelves/Biochemistry/Fundamentals_of_Biochemistry_(Jakubowski_and_Flatt)

* Liu, S., Wang, L., Zheng, H., Xu, Z., Roellig, D. M., Li, N., Frace, M. A., Tang, K., Arrowood, M. J., Moss, D. M., Zhang, L., Feng, Y., & Xiao, L. (2016). Comparative genomics reveals Cyclospora cayetanensis possesses coccidia-like metabolism and invasion components but unique surface antigens. BMC genomics, 17, 316. [10.1186] (https://doi.org/10.1186/s12864-016-2632-3)

* The UniProt Consortium , UniProt: the Universal Protein Knowledgebase in 2027, Nucleic Acids Research, 2026;, gkag1225 [10.1093] (https://doi.org/10.1093/nar/gkag1225)

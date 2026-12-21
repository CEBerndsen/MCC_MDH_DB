# _Cyclospora cayetanensis_ LDH
# Uniprot ID: A0A6P6RRJ7 


## Description of the protein 

This organism is a single-celled coccidian parasite that is the causative agent of the intestinal illness cyclosporiasis (Ortega et al., 1998). The resulting symptoms include nausea, stomach cramps, and diarrhea (Ortega et al., 1998). LDH catalyzes the reversible conversion of pyruvate and lactate and the reduction/oxidation of NAD+ and NADH (Farhana & Lappin, 2023). One direction involves converting pyruvate to lactate and oxidizing NADH to NAD+; this pathway is known as lactate fermentation, which occurs in response to glycolysis (Jakubowski & Flatt, 2018). Glycolysis is the main source of ATP in anaerobic conditions, and one of its products, pyruvate, is used in lactate fermentation to regenerate NAD+ (Farhana & Lappin, 2023). Therefore, the use of LDH is dependent on the physiology of anaerobic conditions. This pathway is expected to be active in the parasite due to homology, since there is little to no experimental evidence on the LDH in Cyclospora cayetanensis (UniProt, 2026).



1. image of the protein with annotations
![AlphaFold3/Boltz dimer image from project 2 with Molecule A, Molecule B, the dimer interface, the N-terminus of each molecule, and the C-terminus of each molecule labeled. Dark blue color indicating high confidence. Light blue color indicating medium confidence. Yellow color indicating low confidence. The active sites for each molecule are circled and labeled in orange. ](images/annotated_dimer.png)

## Comparison of the protein with the human isoforms
2. alignment figure
![Sequence alignment of the LDH parasite structure for Team 18 and the four LDH human isoforms (A, B, C, D). The sections of alignment are highlighted in green. ](images/alignment_color.png)

3. image(s) different sites
![Mol* image of four LDH human isoforms (A, B, C, D) and the LDH parasite structure for Team 18. The LDH parasite dimer is shown in blue (dark blue: high confidence, light blue: medium confidence, yellow: low confidence). LDH human isoform A is shown in dark purple. LDH human isoform B is shown in pink. LDH human isoform C is shown in red. LDH human isoform D is shown in green. 
](images/ldh_isoform_alignment.png)
## Predicted druggable site
4. Annotated image(s) of druggable site comparison
![Annotated Mol* image of binding pocket 1 in the parasite LDH. The 68 residues of the pocket are highlighted in green, the active site residues are circled in red, and the termini are circled in orange. 
](images/annotated_pocket.png)



## GNINA data

5. Table of relevant interaction data
![Table of the inital and final GNINA docking scores](images/GNINA_relevant_table.png)

6. Image of initial molecule bound to non-human protein
![Mol* image of the parasite GNINA output with the quinoline ligand.](images/GNINA_parasite_quinoline.png)

7. Images showing the new molecules from DeepFrag and GNINA workflow
![Mol* image of the parasite GNINA output with the modified quinoline lignad.](images/GNINA_parasite_modification.png)


8. Images showing human and non-human protein bound to ultimate molecule
![Mol* image of the parasite LDH GNINA structure and the human B LDH GNINA structure superposed when bound to the inhibitor. The parasite LDH is shown in pink and the human B LDH is shown in blue.](images/GNINA_alignment.png)
![Annotated Mol* image of the parasite LDH GNINA structure and the human B LDH GNINA structure superposed when bound to the inhibitor.](images/annotated_GNINA_ligand.png)
9. Table of final affinities
![Table of final GNINA affinities in the parasite and human B LDH when bound to the inhibitor](images/GNINA_final_table.png)

## Conclusions and key takeaways
Overall, derivatization improved the affinity of the inhibitor to the parasite LDH, while also keeping it selective for the parasite over the human complex. The inhibitor is selective for the parasite LDH since the affinity and confidence scores are higher than those for the human B LDH, as listed in the GNINA Tables, but the weak interaction data are neither supportive nor opposing. 



## Author

Julia Hutter


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* CDC. (2026, September 21). Clinical care of cyclosporiasis. Cyclosporiasis. https://www.cdc.gov/cyclosporiasis/hcp/clinical-care/index.html
* Farhana, A., & Lappin, S. L. (2023). Biochemistry, lactate dehydrogenase. In StatPearls [Internet]. StatPearls Publishing. https://www.ncbi.nlm.nih.gov/sites/books/NBK557536/

* Fundamentals of biochemistry(Jakubowski and flatt). (2018, December 2). Biology LibreTexts. https://bio.libretexts.org/Bookshelves/Biochemistry/Fundamentals_of_Biochemistry_(Jakubowski_and_Flatt)

* Liu, S., Wang, L., Zheng, H., Xu, Z., Roellig, D. M., Li, N., Frace, M. A., Tang, K., Arrowood, M. J., Moss, D. M., Zhang, L., Feng, Y., & Xiao, L. (2016). Comparative Genomics reveals cyclospora cayetanensis possesses coccidia-like metabolism and invasion components but unique surface antigens. BMC Genomics, 17(1), Article 316.[10.1186]( https://doi.org/10.1186/s12864-016-2632-3
)
* Ortega, Y., Sterling, C., & Gilman, R. (1998). Cyclospora cayetanensis. Advances in Parasitology, 40, 399–418.  [10.1016]( https://doi.org/10.1016/s0065-308x(08)60128-1
)
* Uniprot. (n.d.). UniProt. Retrieved December 7, 2026, from https://www.uniprot.org/uniprotkb/A0A6P6RRJ7/entry

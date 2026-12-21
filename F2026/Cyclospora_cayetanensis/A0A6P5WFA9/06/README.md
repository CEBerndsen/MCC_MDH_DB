# Cyclospora cayetanensis; L-lactate dehydrogenase
# A0A6P5WFA9_9EIME


## Description of the protein 

# The enzyme lactate dehydrogenase (LDH) is part of an anaerobic metabolic pathway that catalyzes lactate to pyruvate with nicotinamide-adenine-dinucleotide [H+] (NAD+) (Figure 1). This enzyme operates in an anaerobic pathway therefore, when oxygen is not present or in limited supply, it breaks down glucose through metabolic processes. Lactate dehydrogenase undergoes a reversible catalytic process that creates the end product pyruvate, which is the end product of glycolysis. This generated pyruvate can be reversibly converted back into lactate therefore taking NADH and creating NAD+, further continuing the citric acid cycle (Jakubowski & Flatt, 2025) (Figure 1). Consequently, since the mechanism is reversible LDH is managing the concentration of pyruvate and lactate, which drives either the forward or reverse of the process causing the Gibbs free energy to be low (close to 0). Since LDH is important for the citric acid cycle, if the human body needs more energy to function the citric acid cycle will compensate and speed up production of energy carrying molecules. LDH is dependent and receptive to surrounding neighbors in which if pyruvate is removed faster (for example in the citric acid cycle) then LDH immediately tries to counteract this and converts lactate to pyruvate faster. Since Gibbs Free Energy is pretty consistently near zero, that upstream (keeping substrate concentrations high) and downstream steps (keeping product concentrations low) allows for a higher ΔG°. ΔG° is the standard free energy change under certain conditions (Claude, 2026 & Jakubowski & Flatt, 2025). 
LDH expression is regulated by allosteric modulation, substrate-level regulation, and transcriptional regulation. The enzyme has been discovered to be fairly conserved across a variety of species and tissues (Farhana & Lappin 2023). Due to the amino acid sequence of LDH being conserved, it allows further introspection into the catalytic mechanism and potential alterations for differing enzyme expression and the protein functionality. Overall Human LDH undergoes a reversible catalytic reaction using reactants Nicotinamide-Adenine-Dinucleotide [H+] (NAD+) and 1,4-Dihydronicotinamide adenine dinucleotide (NADH), and substrates (S)-lactate (LAC) and pyruvate (PYR). There are 5 binding sites at residues 30, 31, 52, 99, and 138 that bind NADH and 2 binding sites at residues 99 and 138 that bind NAD+. Additionally, there are four binding sites at residues 106, 138, 169, 248 that bind (S)-lactate (Table 1). 
The goal of this study was to develop a selective inhibitor for LDH and provide evidence that it is selective for the parasite LDH over the human LDH counterpart. The study specifically looked into the sequence differences and how those differences might affect binding of a ligand, in this case, a druggable molecule that alters functionality. This study focused on the protein L-lactate dehydrogenase, gene LOC34621309, from organism Cyclospora cayetanensis (parasite LDH).  The parasite LDH also undergoes the same reversible catalytic mechanism as the human LDH that catalyzes lactate to pyruvate with nicotinamide-adenine-dinucleotide [H+] (NAD+) (Figure 2). In the parasite LDH there are eight observed sites that bind reactants/substrates in the protein L-lactate dehydrogenase dimer. There are three binding sites at residues 10-15, 34, and 96 that bind NAD+ or NADH. There are four binding sites that bind the substrate LAC or PYR at residues 83, 89, 121, and 152 (Table 2). The binding sites and residues were obtained from UniProt from the Project 3 team (UniProt, Accessed 2026). 
Cyclospora cayetanensis is a coccidian parasite that causes diarrhea in humans. The pathogen has been reported to be found and transmitted through food and water and infect a host, humans, through oral ingestion (Ortega & Sanchez, 2010). LDH is expressed in almost all tissue but primarily expressed in the muscle, liver, and kidneys in humans. Increased LDH levels in humans has been known to be associated with different types of cancer, can be used to monitor muscular dystrophy and HIV infections, and detect acute myocardial infarctions. Myocardial infarctions have been identified through LDH levels over the course of 10 days, with peaking levels around 24-48 hours. Additionally, increased LDH levels can indicate toxic hepatitis associated with jaundice. There are mostly conditions associated with high LDH levels, but there are none reporting with low LDH levels as this is very rare (Farhana & Lappin, 2023).


1. image of the protein with annotations
![parasite_protein_annotated](images/our_protein_annotated.png)

## Comparison of the protein with the human isoforms
2. alignment figure
![alignment_parasite_human_isoforms](images/alignment_parasite_human_isoforms.png)

3. image(s) different sites
![rmsf_plot_pocket_parasite](images/rmsf_plot_pocket_parasite.png)
![alignment_colab_parasite_and_isoforms_human](images/alignment_colab_parasite_and_isoforms_human.png)
![alignment_colab_parasite_and_isoforms_human_gray](images/alignment_colab_parasite_and_isoforms_human_gray.png)
![defined_pockets_human_ldh_mono_pocketeer](images/defined_pockets_human_ldh_mono_pocketeer.png)
![defined_pockets_parasite_ldh_mono_pocketeer](images/defined_pockets_parasite_ldh_mono_pocketeer.png)

## Predicted druggable site
4. Annotated image(s) of druggable site comparison
![druggable_site_parasite_and_human](images/druggable_site_parasite_and_human.png)
![pocket_binding_parasite_and_human](images/pocket_binding_parasite_and_human.png)



## GNINA data

5. Table of relevant interaction data
![binding_metrics_ligand_lib](images/binding_metrics_ligand_lib.png)
6. Image of initial molecule bound to non-human protein
![initial_molec_to_parasite](images/initial_molec_to_parasite.png)

7. Images showing the new molecules from DeepFrag and GNINA workflow
![binding_metrics_phenylurea_human](images/binding_metrics_phenylurea_human.png)
![phenylurea_before_derivatization](images/phenylurea_before_derivatization.png)
![phenylurea_after_derivatization](images/phenylurea_after_derivatization.png)


8. Images showing human and non-human protein bound to ultimate molecule
![boltz_gnina_ligand_bind_parasite](images/boltz_gnina_ligand_bind_parasite.png)
![boltz_gnina_ligand_human](images/boltz_gnina_ligand_human.png)
9. Table of final affinities
![binding_metrics_phenylurea_human](images/binding_metrics_phenylurea_human.png)
## Conclusions and key takeaways
# The ligand is binding with more hydrogen bonding and in different spots of the pocket in the parasite to the human LDH. 
Specifically in the parasite the ligand is binding to Asp34 which is a NAD+ binding site, therefore if the ligand binds to that spot then it acts as a competitive inhibitor and therefore can alter the parasite function (could indicate that this is a druggable molecule). The difference in binding (with less hydrogen bonding and in different spots) can indicate that it might work better in the parasite, which makes sense because the binding affinity was higher with phenylurea and the parasite pocket.

##Deposition Date
# December 11, 2026

## Author

Morgan Jones, Jordyn Fontano, Emilee Smith, Zoe Verbanas, Mikalya Leary


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Farhana, A., & Lappin, S. L. (2023). Biochemistry, lactate dehydrogenase. In StatPearls. StatPearls Publishing. https://www.ncbi.nlm.nih.gov/sites/books/NBK557536/

* Ortega, Y. R., & Sanchez, R. (2010). Update on Cyclospora cayetanensis, a food-borne and waterborne parasite. Clinical Microbiology Reviews, 23(1), 218–234. https://doi.org/10.1128/cmr.00026-09

* UniProt Consortium. (2026). [L-lactate dehydrogenase] (Accession No. A0A6P5WFA9) [Data set]. UniProt. https://www.uniprot.org/uniprotkb/A0A6P5WFA9/entry

* Jakubowski, H., & Flatt, P. (n.d.). 13: Glycolysis, gluconeogenesis, and the pentose phosphate pathway. In Fundamentals of biochemistry. LibreTexts. https://bio.libretexts.org/@go/page/15004

* Jakubowski, H., & Flatt, P. (n.d.). 16: The citric acid cycle. In Fundamentals of biochemistry. LibreTexts. https://bio.libretexts.org/Bookshelves/Biochemistry/Fundamentals_of_Biochemistry_(Jakubowski_and_Flatt)/02%3A_Unit_II-_Bioenergetics_and_Metabolism/16%3A_The_Citric_Acid_Cycle

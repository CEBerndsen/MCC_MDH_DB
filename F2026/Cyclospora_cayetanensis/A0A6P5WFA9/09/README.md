# Cyclospora cayetanensis L-lactate dehydrogenase

# Uniprot ID: A0A6P5WFA9

# Variation: selective inhibitor design  -hydroxyoxindole-substituted benzenesulfonamide



## Description

L-lactate dehydrogenase from the parasite Cyclospora cayetanensis was examined as a selective drug target. The parasite enzyme and the four human LDH isoforms were compared by sequence and structure, a druggable pocket was identified, and a fragment was grown into a potential inhibitor that is predicted to bind the parasite enzyme more tightly than human LDHA. 

## Project 4

&#x09;L-lactate dehydrogenase (LDH) from Cyclospora cayetanensis is a possible drug target because the parasite depends on glycolysis for energy, and its LDH enzyme has distinct structural differences compared to human LDH that allow for selective drug targeting without harming human cells. Cyclospora cayetanensis is a coccidian parasite that causes cyclosporiasis, which is a lengthy and potentially relapsing intestinal infection that can be caused by the ingestion of oocysts in food or water contaminated with fecal matter (Ortega & Sanchez, 2010). There have been infections in at least 54 countries (Li et al., 2020), and it has been traced to contaminated produce in the United States (Almeria et al., 2019) . There are limited treatment options for this parasite, which show the importance of studying drug targets within the parasite. 

&#x09;LDH catalyzes the reversible reaction of pyruvate into L-lactate using NADH as the hydride donor. This reaction supports glycolysis by maintaining the amount of NAD+ needed for continuous energy production. The target protein has 317 amino acids. His176 is the catalytic acid/base, Arg152 contacts the substrate carboxylate, Asn121 and Asn96 contribute hydrogen bonds, Asp34 and Gln13 sit in the cofactor binding region, and Arg83 and Arg89 contribute to the binding pocket. The residue after Arg83, Lys84, is a difference between the parasite enzyme and human LDH that could matter for selective inhibition.



1. Multiple sequence alignment of the parasite enzyme with the four human LDH isoforms

![Image of Multiple sequence alignment of Cyclospora cayetanensis LDH with human LDHA, LDHB, LDHC and LDHD, showing conserved residues shaded green across the full length for the first three isoforms and poor alignment for LDHD](images/fig01_sequence_alignment.png)



2. Mol* superposition of the parasite LDH with the human isoforms

![Mol* superposition of the parasite LDH with the human isoforms](images/fig02_structure_overlay.png)



RMSD values were 2.94 Angstroms for LDHA, 2.82 for LDHB and 2.81 for LDHC. LDHD could not be superposed by sequence, so TM-align was used and gave an RMSD of 15.25 Angstroms with a TM-score of 0.25 (Zhang & Skolnick, 2005). LDHD does not share the fold and was excluded from the rest of the project.



3. Close-up of the binding site loop from the alignment

![Close-up of the binding site loop from the alignment](images/fig04_binding_loop_closeup.png)

In the parasite, Arg83 is followed by Lys84, so this part of the pocket carries two positive charges. In the human isoforms the matching region is Arg99 followed by Gln100, Gln101 and Glu102, where the charges cancel out. The parasite has an overall positive charge while the human isoforms are neutral.



4. Pocketeer output showing the three highest-ranked pockets in the parasite enzyme

![Pocketeer output showing the three highest-ranked pockets in the parasite enzyme](images/fig05_pocketeer_pockets.png)

Pocketeer found the parasite catalytic pocket carries a net charge of +5, from 7 basic and 2 acidic residues, while all three human pockets are neutral.



1. GNINA results for the first derivatization round

![1. GNINA results for the first derivatization round](images/fig07_gnina_ortho_round.png)



Benzenesulfonamide was the best fragment hit at -6.25. Growing it at the carbon next to the sulfonamide made it worse, which showed that position was likely too crowded.



2. GNINA results for the derivatization round against the parasite enzyme

![ GNINA results for the derivatization round against the parasite enzyme](images/fig09_gnina_parasite_para.png)

Every compound this round beat the first round. The hydroxyoxindole derivative led at -10.4 kcal/mol and was chosen as the final compound.



3. The same compound set docked against human LDHA

![The same compound set docked against human LDHA](images/fig10_gnina_human_LDHA.png)





4. Superposition of the two Boltz2 complexes

![Superposition of the two Boltz2 complexes](images/fig11_boltz_superposition.png)

Boltz2 was much more confident about the ligand position in the parasite complex, with a ligand_iptm of 0.908 compared to 0.661 for the human complex. Their distance was 2.56 angstroms, which shows the proteins hold the same fold.





5. Hydrogen bonding between the final compound and the parasite enzyme

![5. Hydrogen bonding between the final compound and the parasite enzyme](images/fig12_contacts_parasite.png)



6. Hydrogen bonding between the same compound and human LDHA

![ Hydrogen bonding between the same compound and human LDHA](images/fig13_contacts_human_LDHA.png)

In the parasite, Arg152 makes 3 of the 4 contacts, while in human LDHA the arginine that aligns with Arg152 makes no contact at all and the compound reaches Glu192 instead, which is negatively charged. This matches the pocket charge difference found earlier.



Final compound SMILES: NS(=O)(=O)c1ccc(cc1)[C@@]1(O)C(=O)NC2=C1C=CC=C2





## Colab notebooks

* Sequence alignment: DATA/colab_1align/align_361.ipynb

* Pocketeer: DATA/pocketeer/Copy_of_pocketeerv2.ipynb

* GNINA virtual screening: DATA/gnina/gnina_fragment_screening.ipynb, DATA/gnina_parasite_docking.ipynb, DATA/gnina_human_LDHA_docking.ipynb

* Boltz2: DATA/boltz2/Copy_of_Boltz2_Batch_CSVv3.ipynb

## Authors

Mikayla J Leary

## Deposition Date

12/11/2026

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg

## References

Almeria, S., Cinar, H. N., and Dubey, J. P. (2019). Cyclospora cayetanensis and cyclosporiasis: an update. Microorganisms 7(9), 317. https://pmc.ncbi.nlm.nih.gov/articles/PMC6780905 Used for the outbreak information in the introduction, traces to contaminated fresh produce, limited treatment options for my parasite.

Anthropic. (2026). Claude (Opus 5) [large language model]. https://claude.ai 

&#x09;Used for guidance in navigating Mol*. Helped measure protein ligand contact distances and labeling figures 12 and 13. It also helped with interpreting the GNINA, DeepFrag, Pocketeer and Boltz2 outputs. All structure predictions, sequence alignments, docking runs, pocket detection and distance measurements were performed by me.Prompt: "how do i just check the distances" (in Mol*). Response: step-by-step instructions for turning on selection mode, setting granularity to Atom, clicking the two atoms at each end and clicking distance. prompt: "can u edit the pic and put the atom type labeled on it." Response: Claude cropped my mol* screenshot. It provided a screenshot with added residue labels and a legend using the atom identities I had read off the Mol* tooltips. I used the result as Figures 12 and 13.

Bon, M., Bilsland, A., Bower, J., and McAulay, K. (2022). Fragment-based drug discovery — the importance of high-quality molecule libraries. Molecular Oncology 16(21). https://doi.org/10.1002/1878-0261.13277 Used to support the discovery process section that fragment based drug discovery is a method used in the industry.

&#x09;Cameron, A., et al. (2004). Identification and activity of a series of azole-based compounds with lactate dehydrogenase-directed anti-malarial activity. Journal of Biological Chemistry.https://www.jbc.org/article/S0021-9258(18)36201-X/fulltext Used for the information research on LDH in this organism shows the differences between the parasite enzyme and human LDH to reference for selective inhibition

&#x09;Dunn, C. R., et al. (1996). The structure of lactate dehydrogenase from Plasmodium falciparum reveals a new target for anti-malarial design. Nature Structural Biology 3(11), 912–915. https://doi.org/10.1038/nsb1196-912Used for the statement that LDH has previously been investigated as an antiparasitic drug target, specifically in Plasmodium falciparum.

&#x09;Li, J., et al. (2020). Cyclospora cayetanensis infection in humans: biological characteristics, clinical features, epidemiology, detection method and treatment. Parasitology 147(2). https://pmc.ncbi.nlm.nih.gov/articles/PMC10317703 Source for the figure that C. cayetanensis infections have been documented in at least 54 countries.

&#x09;Ortega, Y. R., and Sanchez, R. (2010). Update on Cyclospora cayetanensis, a food-borne and waterborne parasite. Clinical Microbiology Reviews 23(1), 218–234. https://pmc.ncbi.nlm.nih.gov/articles/PMC2806662 Used for information about my parasite being in the intestines, transmitted by contaminated food and water.

&#x09;Zhang, Y., and Skolnick, J. (2005). TM-align: a protein structure alignment algorithm based on the TM-score. Nucleic Acids Research 33(7), 2302–2309. https://doi.org/10.1093/nar/gki524  Used for the TM-align method and information that 0.5 indicates a shared fold and below 0.3 means the structures are unrelated.

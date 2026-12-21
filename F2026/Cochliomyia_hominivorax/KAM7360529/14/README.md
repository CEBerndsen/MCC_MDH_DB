# *Cochliomyia hominivorax* MDH
# Genbank ID: KAM7355523.1


## Description of the protein 

Malate dehydrogenase is an enzyme vital to many metabolic processes in various organisms. MDH acts as a catalyst in the reversible conversion of malate to oxaloacetate and the reduction of NAD+ to NADH (Figure 1). This reaction is important in the final step of the citric acid cycle because the conversion of malate to oxaloacetate initiates the cycle to repeat, and the NADH produced by the conversion supplies electrons for the electron transport chain, which generates ATP (de Lorenzo et al., 2024). ATP is required for organisms to maintain their cellular metabolism. Therefore, MDH is a key contributor to the essential cellular processes of countless organisms.

One of the organisms that relies on the role of MDH in the citric acid cycle is the primary screwworm, Cochliomyia hominivorax. C. hominivorax is a species of fly that feeds on the tissue of warm-blooded animals, including humans. These flies lay their eggs in open wounds and the larvae dig into the tissue. This causes the tissue to tear and leads to infection, known as myiasis (CDC, 2026). The development of the larvae and the energy needed to infect human tissue is reliant on the cellular processes which generate ATP, which makes processes like the TCA vital to the physiology of the organism.


![reaction map](images/reaction_map.png)
**Figure 1.** Reaction map from UniProt of the oxidation of malate to oxaloacetate using MDH as an enzyme catalyst.

Previous structural analysis of the predicted C. hominivorax MDH demonstrated a substitution of His200 for Asn201 in the active site, which may impair catalytic activity. In human MDH2, His200 aids in the conversion of malate to oxaloacetate necessary for metabolic activities. Due to the chemical property differences of Asn201 present in the screwworm, it is a possibility that catalytic activity may be impaired, but it has not been experimentally determined, which is why further analysis regarding inhibition is necessary.

![catalytic mechanism](images/catalytic_mechanism.png)
**Figure 2.** Proposed catalytic mechanism of our protein. 

## Comparison of the protein with the human isoforms

![sequence alignment](images/MDH_Sequence_Alignment_Green.png)
**Figure 3.** Multiple sequence alignment of the parasitic MDH sequence with the Human MDH1 (cytosolic) and Human MDH2 (mitochondrial) sequences. Amino acids colored dark green indicate full conservation amongst the multiple sequences, light green coloring demonstrates partial conservation, and no coloring or dashes represent no conservation or missing amino acids.

![structure alignment](images/structural_alignment.png)
**Figure 4.** Multiple structural alignment of parasitic MDH (green), human MDH1 (blue), and human MDH2 (red) dimers.

## Predicted druggable site

![pocket 11](images/pocket_11_both.png)
**Figure 5.** Pocket 11 of the parasite MDH structure with the 13 pocket-forming residues highlighted in yellow and labeled (L) and location of the pocket relative to the entire dimer structure (R).

The local structure surrounding the pocket is relatively consistent. Pocket 11 sits in the dimer interface, but is at the surface of the monomer. The pocket is mostly surrounded by alpha helices, but occasionally loops and beta sheets.

The residues that make up pocket 11 have different chemical properties which create an environment with mixed polarity and hydrophobicity which may be beneficial for ligand binding. Leu44, Ile45, Ala47, Pro49, and Ala251 are mostly nonpolar while Thr252, Asn255, Ser256, and Thr268 are polar and uncharged. Three of the residues are charged and include Asp48, Lys172, and Asp269. Tyr248 is different in that it is aromatic but has a polar OH group (Chat GPT, 2026). The different groups of residues may facilitate different types of interactions with a ligand that may not otherwise occur with a human MDH. 


## GNINA data

![initial molecule bound to parasite protein](images/benzimidazole_initial_parasite.png)
**Figure 6.** Initial benzimidazole molecule bound to parasite MDH protein in DeepFrag.

**Table 1.** Benzimidazole structure with various additions and the corresponding affinity and CNN affinity scores with updated SMILES strings and photos as the structure changed.
![benzimidazole docking](images/benzimidazole_DeepFrag_table.png)

**Table 2.** Docking of derivatized benzimidazole with the three proteins and corresponding affinity scores.
![derivatized benzimidazole docking](images/benzimidazole_docking_table.png)


![proteins bound to ultimate molecule](images/ultimate_docking.png)
**Figure 7.** *C. hominivorax* protein (green), human MDH1 protein (blue), and human MDH2 protein (red) bound to the derivatized benzimidazole structure (yellow).

## Conclusions and key takeaways

If the benzimidazole inhibitor selectively binds to the C. hominivorax MDH pocket, it could affect the screwworm in a few different ways. If the inhibitor blocks or diminishes the ability of the MDH to act as a catalyst to convert malate to oxaloacetate, the citric acid cycle may not continue. Additionally, NADH would not be generated, or an insufficient amount would be generated, which would impact the production of ATP. Without ATP, the screwworm is unable to maintain sufficient energy levels to carry out many processes. These processes could include the inability of the larvae to dig into human flesh or for adult screwworms to reproduce at all. This could lead to a decrease in the number of humans that contract myiasis. 

If this inhibitor works, it could potentially be a good therapeutic because it would prevent humans from contracting screwworm-related infections without impacting the metabolic process necessary for human survival.



## Author

Posey Troy


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

Centers for Disease Control and Prevention. (2026, February 24). Clinical overview of New World screwworm. https://www.cdc.gov/new-world-screwworm/hcp/clinical-overview/index.html
	
De Lorenzo, L., Stack, T. M. M., Fox, K. M., & Walstrom, K. M. (2024). Catalytic mechanism and kinetics of malate dehydrogenase. Essays in Biochemistry, 68(2), 73–82. https://doi.org/10.1042/EBC20230086 
	
Liu, Y., Tang, H., Niu, T., & Wang, J. (2026). A comparative study of deep learning and classical modeling approaches for protein-ligand binding pose and affinity prediction in coronavirus main proteases. Journal of Chemical Information and Modeling, 66(1), 731–743. https://doi.org/10.1021/acs.jcim.5c02481 
	
National Center for Biotechnology Information. (n.d.). PubChem compound summary for CID 5798, benzimidazole. PubChem. https://pubchem.ncbi.nlm.nih.gov/compound/Benzimidazole#section=2D-Structure

Open AI. (2026). Chat GPT [Large language model]. https://chatgpt.com/

UniProt Consortium. (n.d.). MDH2—Malate dehydrogenase, mitochondrial—Homo sapiens (human) (UniProtKB accession P40926). UniProt. https://www.uniprot.org/uniprotkb/P40926/entry

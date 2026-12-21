# Cochliomyia hominivorax (New World screwworm) dehydrogenase ACRADG_001551
# GenBank KAM7355523.1


## Description of the protein 

ACRADG_001551 is a 337 amino acid protein found in the New World Screwworm fly. Its similar to malate dehydrogenase which is found in eukaryotes, and as a catalyst for the conversion of malate into oxaloacetate, completing the citric acid cycle.


1. Labled parasite pocket
![Parasite monomer pocket with important residues labeled](images/Parasite_pocket.png)

## Comparison of the protein with the human isoforms
2. alignment figure
![Alignment of parasite, Human MDH1, and Human MDH2 sequences](images/alignment_Parasite_HumanMDH2.png)

3. Superpositioning of parasite and Human MDH2 structures
![Human MDH2(Orange) and parasite(Green) monomers sourced from AlphaFold 3 superimposed](images/Parasite_HumanMDH2_aligned_AF3.png)

## Predicted druggable site

4. Annotated image(s) of druggable site comparison
![Aligned Parasite(Red structure with yellow residues (Arg105, Asn143, Asn174, Arg177, and Asn201 highlighted)) and Human MDH2(Blue structure with pink sites(Arg104, Asn142, Asp173, Arg176, His200 highlighted)) to show correlating sites](images/Parasite_HumanMDH2_alignSites.png)

| Parasite residue | Human MDH2 residue |
|---|---|
| Arg105 | Arg104 |
| Asn143 | Asn142 |
| Asn174 | Asp173 |
| Arg177 | Arg176 |
| Asn201 | His200 |


## GNINA data

Pocket three was chosen for the target protein with a twenty-two angstrom raidus at coordinates center_x -0.293 --center_y -8.262 --center_z 8.679. Nineteen base fragments were docked and ranked based on various scores, with Best Affinity (kcal/mol) and CNN affinity (pK) being the key scores used to rank the fragments.

5. Table of relevant interaction data

Table 1. Test_7 molecule contact with five pocket residues from both the target and human MDH2.

Target residue   Distance    Human equivalent   Distance
-----------------------------------------------------------
Arg105           3.21        Arg104             2.91 
Asn143           2.70        Asn142             3.43 
Asn174           2.84        Asp173             7.56
Arg177           4.21        Arg176             4.74
Asn201           2.91        His200             5.29

6. Image of initial molecule bound to non-human protein
![Base benzimidazole bound to target protein](images/Benzimidazole_bound.png)

7. Images showing the new molecules from DeepFrag and GNINA workflow
![Evolution of base benzimidazole through multiple rounds of DeepFrag](images/Evo_benzimidazole.png)


8. Images showing human and non-human protein bound to ultimate molecule
![Left image shows final benzimidazole derrivitive bound to human MDH2, right image shows final benzimidazole derrivitive bound to parasite.](images/GNINA_benzimidazole_Human.png)(images/GNINA_benzimidazole_Parasite.png)

9. Table of final affinities


Table 2. Final compound (Test_7) docking scores against both receptors.
			Target (KAM7355523.1)    Human MDH2
Best affinity (kcal/mol)      -9.60              -8.93
CNN affinity (pK)              5.12               5.26

## Conclusions and key takeaways
-- The Test_7 molecule appears selective for the target over the human MDH2 in binding, however numerically, the data does not support the same molecule being exclusive to either the target or the human MDH2.
-- All compounds were docked under identical conditions and 22 Å boxes centred on the equivalent residues in each protein Asn143/Asn174/Arg177/Asn201 in the target, and Asn142/Asp173/Arg176/His200 in human MDH2. As shown in table 1, the numbers do not support the exclusivity of the test_7 molecule, however image 8 shows binding of the test_7 molecule to the catalytic centre(Asn201) in the target, but no binding to the catalytic centre(His200) in the human MDH2. 
-- The Best affinity favors the target while the CNN affinity favors the human MDH2. Additionally, the target posseses a aspargine at positions 174 and 201 while the human MDH2 has a asparatate at 173 and histidine at 201. This difference in amino acids is the reason for the chemical difference between the two structures, and why the parasite is disfunctional as a malate dehydrogenase enzyme. Additionally, this differnece in chemistry is also why the test_7 molecule can bind to the target as it posseses the ability to hydrogen bond at those two positions, where the human MDH2 cannot.


## Author

Ahmad Mirza


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

*Abramson, J et al. Accurate structure prediction of biomolecular interactions with AlphaFold 3. Nature (2024), Accessed 1 Dec. 2026, https://alphafoldserver.com/welcome


*"Analysis of docking results, structural calculations, and editing of project report." Prompts. Claude, Opus 5 version, Anthropic, 9–11 Dec. 2026, claude.ai. 


*Berndsen, Chris. “Aligning protein sequences.” Google Colaboratory, Accessed 1 Dec. 2026, https://colab.research.google.com/drive/194WsxhqCqRvCLLxfboI4SYxL3MOZPoX0?usp=sharing#scrollTo=yn1689jgs2eA


*Berndsen, Chris. “Pocketeer.” Google Colaboratory, Accessed 1 Dec. 2026, https://colab.research.google.com/drive/1icUX7TrzOza-ga1gdqwh3FDgfSwqc2St?usp=sharing


*Berndsen, Chris. “GNINA.” Google Colaboratory, Accessed 3 Dec. 2026, https://colab.research.google.com/drive/1b0gi5yxLMY0XXYPWJ43FNBaqXdFLtjIQ?usp=sharing

*Berndsen, Chris. “Boltz2.” Google Colaboratory, Accessed 7 Dec. 2026,https://colab.research.google.com/drive/1J_p7_51E2mVUqWb4spO07dfylIb9AjnZ?usp=sharing


*David Sehnal, Sebastian Bittrich, Mandar Deshpande, Radka Svobodová, Karel Berka, Václav Bazgier, Sameer Velankar, Stephen K Burley, Jaroslav Koča, Alexander S Rose: Mol* Viewer: modern web app for 3D visualization and analysis of large biomolecular structures, Nucleic Acids Research, 2021; 10.1093/nar/gkab31. 

*DeepFrag. https://durrantlab.pitt.edu/deepfrag/. Accessed 11 Dec. 2026.

*de Lorenzo, L., Stack, T. M. M., Fox, K. M., & Walstrom, K. M. (2021). Catalytic mechanism and kinetics of malate dehydrogenase. Biochemistry and Molecular Biology Education, 49(2), 251-260. https://doi.org/10.1002/bmb.21460


*“New World Screwworm Outbreak.” Centers for Disease Control and Prevention, Centers for Disease Control and Prevention, 29 Sept. 2025, www.cdc.gov/new-world-screwworm/situation-summary/index.html.

*Uncharacterized Protein ACRADG_001551 [Cochliomyia Hominivorax]. https://www.ncbi.nlm.nih.gov/protein/KAM7355523.1. Accessed 11 Dec. 2026.

*“UniProt.” UniProt, https://www.uniprot.org/uniprotkb/P40926/entry. Accessed 11 Dec. 2026.

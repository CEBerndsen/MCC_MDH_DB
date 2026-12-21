# _Cochliomyia hominivorax_, ACRADG_001551
Genbank: KAM7355523.1


## Description of the protein 
The uncharacterized protein ACRADG_001551 is from Cochliomyia hominivorax, the primary screwworm fly. The protein contains a Rossmann-fold NAD(P) binding domain as well as predicted NAD-binding. It also has substrate-binding and LDH/MDH dimer interface residues. This leads us to believe that it is in the family of malate/lactate dehydrogenase enzymes (National Center for Biotechnology Information, n.d.).
Extensive structure and sequence analysis of the uncharacterized protein ACRADG_001551 has led us to believe it is more closely related to malate dehydrogenase than to lactate dehydrogenase. The overall structure is similar to human MDH and contains NAD binding features. However, several amino acid substitutions were found in regions involved in binding and catalysis (Uniprot, n.d.). These substitutions could potentially alter the binding pocket and give opportunities for ACRADG_001551 to be targeted with selective inhibitors.

Malate Dehydrogenase (MDH) is an enzyme found in cells that is responsible for energy production. As part of the citric acid cycle, MDH converts malate into oxaloacetate, which is a main pathway cells use to make ATP (UniProt, n.d.). ATP is the biggest energy source used by many organisms, so MDH plays a vital role in making sure cells and signaling function properly. MDH also plays roles in maintaining the balance of molecules like NADH and NAD+, which are important in metabolic reactions (Fermaintt & Wacker, 2024).


 Dimer of ACRADG_001551 highlighting pocket 4 and major protein features.
![Dimer of ACRADG_001551 highlighting pocket 4 and major protein features.](images/Labeled_ACRADG_001551_Dimer.png)


## Comparison of the protein with the human isoforms
 Sequence alignment of both Human MDH isoforms and the uncharacterized protein ACRADG_001551 generated using Colab. Green coloring represents conserved areas across the sequences
![Sequence alignment of both Human MDH isoforms and the uncharacterized protein ACRADG_001551 generated using Colab.](images/alignment.png)

 Tetramer of human MDH from RCSB (orange, green, pink, and purple) superimposed with the dimer copy of the uncharacterized protein ACRADG_001551 (blue and yellow) generated using boltz. 
![Tetramer of human MDH from RCSB superimposed with the dimer copy of the uncharacterized protein ACRADG_001551  generated using boltz. ](images/HumanMDH_ACRADG_001551_Superimposed.png)
## Predicted druggable site
 Pocket 4 with all its residues, identified from Pocketeer, labeled on the boltz-generated dimer of the uncharacterized protein ACRADG_001551.
![ Pocket 4 with all its residues, identified from Pocketeer, labeled on the boltz-generated dimer of the uncharacterized protein ACRADG_001551.](images/Pocket4_ACRADG_001551.png)



## GNINA data
 The top five hits on the leaderboard when running pocket 4 of ACRADG_001551 in GNINA. The compound highlighted in yellow is what was used for further derivatization
![ The top five hits on the leaderboard when running pocket 4 of ACRADG_001551 in GNINA. ](images/1st_GNINA_Leaderboard_ACRADG_001551.png)
 Initial selected molecule from GNINA, Phenylurea, docked in ACRADG_001551 by DeepFrag, showing interactions with surrounding residues of pocket 4. Hydrogen bonds shown in blue, hydrophobic contact shown in gray.
![Initial Phenylurea molecule docked in ACRADG_001551 by DeepFrag showing interactions with surrounding residues of pocket 4. ](images/ACRADG_001551_DeepFrag_PHENYLUREA.png)


 The top five hits from the last round of derivitization when running pocket 4 of ACRADG_001551 with ligand (NC(=O)Nc1ccc(cc1)OC(=O)C) bound in GNINA. The compound highlighted in yellow is the final selected inhibitory ligand.
![The top five hits on the leaderboard when running pocket 4 of ACRADG_001551with ligand (NC(=O)Nc1ccc(cc1)OC(=O)C) bound in GNINA. ](images/ACRADG_001551_GNINA_Final_Leaderboard.png)
 Leaderboard from pocket 11 of Human MDH2, which is analogous to ACRADG_001551 pocket 4, docked with the final target ligand in GNINA.
![Leaderboard from pocket 11 of Human MDH2, which is analogous to ACRADG_001551 pocket 4, docked with the ligand in GNINA.](images/HumanMDH_GNINA_Leaderboard.png)

Ligand docked to uncharacterized protein ACRADG_001551 using Boltz. The ligand is highlighted yellow. Residues of pocket 4 are highlighted green.

![Ligand docked to uncharacterized protein ACRADG_001551 using Boltz.
](images/ACRADG_001551_Docked_Ligand_PocketHighlighted.png)

 Human MDH2 with ligand docked using Boltz. Highlighted in green are the residues of pocket 11, the analogous pocket to ACRADG 001551 pocket 4

![ Human MDH2 with ligand docked using Boltz](images/HumanMDH_Docked_Ligand_PocketHighlighted.png)

 Ligand docked by GNINA and Boltz in ACRADG_001551. Boltz output shown on the left with the ligand highlighted yellow. GNINA output is shown on the right with the ligand highlighted orange.
![Ligand docked by GNINA and Boltz in ACRADG_001551.
](images/ACRADG_001551_GNINA_Boltz_Comparison.png)

 Ligand docked by GNINA and Boltz in Human MDH. GNINA output is shown on the left with the ligand colored pink. Boltz output is shown on the right with the ligand colored orange. with the ligand colored orange.
![. Ligand docked by GNINA and Boltz in Human MDH.
](images/HumanMDH_GNINA_Boltz_Comparison.png)


## Conclusions and key takeaways
All of the results from GNINA and Boltz heavily support that the chosen ligand has a much stronger affinity for ACRADG_001551 and has a reduced effect on Human MDH. GNINA predicted a significantly stronger affinity for ACRADG_001551 (-6.20) than for the Human MDH (-4.91), suggesting possible selectivity. Boltz data further supports selective binding. In ACRADG_001551, Boltz docked the ligand in very close proximity to the target pocket 4. This implies the target pocket residues and the ligand have favorable interactions compared to the rest of the protein residues. In contrast, when running human MDH, Boltz docked the same ligand on the opposite side of the protein in relation to the target pocket. This indicates that the ligand has favorable reactions in different protein regions and would not favorably bind in the target pocket. 
The specific interactions between the ligand and surrounding residues of ACRADG_001551 are shown. Boltz predicted a lot of hydrophobic contacts as well as some hydrogen and ionic binding. We see similar interactions on the GNINA portion with slightly less hydrophobic contact. While there is some deviation in the number of reactions, the major ones are consistent, and both software programs placed the ligand in or near pocket 4. The agreement seen here indicates that ACRADG_001551 pocket 4 has a high affinity and multiple stabilizing reactions for this inhibitor ligand.
The specific interactions between the ligand and surrounding residues of Human MDH are shown. In both GNINA and Boltz images, ionic and hydrogen bonds are present as well as hydrophobic contact. Since the ligand can form the same types of bonds in Human MDH as in ACRADG_001551 it is not a matter of not being able to bind in the analogous pocket that is decreasing affinity. Boltz predicting the ligand in another binding pocket, seen in figure 6, suggests that it just preferentially binds in other locations besides the target pocket.
Overall, this difference in the binding location implies that the inhibitor recognizes residues and features unique to ACRADG_001551 and could selectively inhibit the screwworm fly protein while not having as strong an effect on humans.



## Author

Grace Montana


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

*Charles S. Fermaintt, Sarah A. Wacker; Malate dehydrogenase as a multi-purpose target for drug discovery. Essays Biochem 3 October 2024; 68 (2): 147–160. [DOI]( https://doi.org/10.1042/EBC20230081 )

*Library of Medicine. https://www.ncbi.nlm.nih.gov/protein/KAM7355523.1 National Center for Biotechnology Information. (n.d.). Protein: KAM7355523.1. National 

*UniProt. (n.d.). UniProt, https://www.uniprot.org/uniprotkb/P40926/entry.

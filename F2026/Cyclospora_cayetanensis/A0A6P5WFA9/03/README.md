# Cyclospora cayetanensis MDH
# A0A6P5WFA9


## Like in humans, Cyclospora cayetanensis utilizes malate dehydrogenase (MDH) to convert malate into oxaloacetate (OAA), or the reverse, coupled with the oxidation/reduction of  NAD(H) (Berndsen & Bell, 2024). C. cayetanensis is a protozoan and only has one variant of MDH in the cytosol, in contrast to humans and other eukaryotes who have MDH1 (cytoplasmic) and MDH2 (mitochondrial) (Berndsen & Bell, 2024). In both humans and C. cayetanensis, MDH is vital in metabolic regulation as it plays an important role in the tricarboxylic acid (TCA) cycle, which is a step in cellular respiration. 
In all three of the MDH proteins mentioned above, the active site is histidine (Uniprot, n.d.). Histidine, specifically its neutral imidazole ring, acts as a proton acceptor in the conversion of malate to OAA by abstracting a proton from the hydroxyl group at the C2 carbon. This then drives the formation of a carbonyl and the simultaneous transfer of a hydride to NAD+ (Get to Know Histidine, n.d.).
Each subunit of MDH has its own active/binding sites even though it is found as a tetramer or dimer. This quaternary structure of MDH varies between humans and human parasites such as C. cayetanensis, giving drug developers the ability to target the parasite protein without harming the human protein (Berndsen & Bell, 2024). 


1. image of the protein with annotations
![C. cayetanensis dimeric protein aligned to the monomer with the inhibitor bound to the binding pocket (RMSD=0.39Å)](images/Annotated_parasiteMDH.png)
C. cayetanensis dimeric protein aligned to the monomer with the inhibitor bound to the binding pocket (RMSD=0.39Å)

## Comparison of the protein with the human isoforms
2. alignment figure
![Structural alignments in Mol* of human MDH1, human MDH2, and C.cayetanensis MDH (RMSD=7.27Å)](images/Parasitehumanalignment.png)
Structural alignments in Mol* of human MDH1, human MDH2, and C.cayetanensis MDH (RMSD=7.27Å)

3. image(s) different sites
![Top binding pockets predicted by Pocketeer for C.cayetanensis MDH](images/Myprotein_pocketeer.png)
Top binding pockets predicted by Pocketeer for C.cayetanensis MDH
![Top binding pockets predicted by Pocketeer for human MDH1](images/MDH1Pocketeer_Visualization.png)
Top binding pockets predicted by Pocketeer for human MDH1
![Top binding pockets predicted by Pocketeer for human MDH2](images/Visualization_MDH2.png)
Top binding pockets predicted by Pocketeer for human MDH2
## Predicted druggable site
4. Annotated image(s) of druggable site comparison
![Boltz predicted binding sites of C. cayetanensis residues bound to the inhibitor. The dashed lines represent hydrogen bonds (8 total).](images/Annotated_binding.png)
Boltz predicted binding sites of C. cayetanensis residues bound to the inhibitor. The dashed lines represent hydrogen bonds (8 total).
![Boltz predicted binding sites of human MDH1 residues bound to the inhibitor. The dashed lines represent hydrogen bonds (5 total).](images/Annotated_bindingMDH1.png)
Boltz predicted binding sites of human MDH1 residues bound to the inhibitor. The dashed lines represent hydrogen bonds (5 total).
![ Boltz predicted binding sites of human MDH2 residues bound to the inhibitor. The dashed lines represent hydrogen bonds (3 total).](images/Annotated_bindingMDH2.png)
Boltz predicted binding sites of human MDH2 residues bound to the inhibitor. The dashed lines represent hydrogen bonds (3 total).

## GNINA data

5. Table of relevant interaction data
![GNINA predicted affinities and other binding metrics of different ligands bound to C. cayetanensis protein](images/Best_Affinity(kcalmol).png)
GNINA predicted affinities and other binding metrics of different ligands bound to C. cayetanensis protein

6. Image of initial molecule bound to non-human protein
![Benzenesulfonamide bound to C. cayetanensis MDH](images/Original_ligand.png)
Benzenesulfonamide bound to C. cayetanensis MDH

7. Images showing the new molecules from DeepFrag and GNINA workflow
![C. cayetanensis MDH inhibitor designed using DeepFrag and GNINA](images/New4(2)structure.png)
C. cayetanensis MDH inhibitor designed using DeepFrag and GNINA

8. Images showing human and non-human protein bound to ultimate molecule
![Aligned Boltz predicted structures bound to the inhibitor New4(2). Human MDH1 is shown in light blue, human MDH2 is shown in green, and C. cayetanensis MDH is shown in dark blue.](images/Alignments_newligand.png)
Aligned Boltz predicted structures bound to the inhibitor New4(2). Human MDH1 is shown in light blue, human MDH2 is shown in green, and C. cayetanensis MDH is shown in dark blue.

9. Table of final affinities
![Binding metrics including predicted affinities of the final test ligands compared to some of the original ligands bound to the C. cayetanensis protein](images/New4(2)_ranking.png)
Binding metrics including predicted affinities of the final test ligands compared to some of the original ligands bound to the C. cayetanensis protein

## Conclusions and key takeaways
The three structures were aligned to compare the predicted fit and binding locations of the Boltz predicted models. It was shown that the inhibitor did not competitively bind to the pocket containing the active site on the human MDH2 protein. This was ideal since the ligand binding with the human MDH2 and inhibiting its function would be life threatening to the person taking the drug, although further testing would need to be done to determine if this is an allosteric binding site where noncompetitive inhibition takes place. Additionally, the inhibitor only forms three hydrogen bonds with MDH2, not including to the histidine active site. Although the inhibitor does bind to the pocket with the active site on human MDH1, only five hydrogen bonds are formed between the protein and the inhibitor. The number of hydrogen bonds described that are formed between the inhibitor and human MDH1 and MDH2 are fewer than the eight hydrogen bonds formed between the inhibitor and the parasite protein. 
While other factors contribute to the binding affinity, it is likely that the comparably higher number of hydrogen bonds between the parasite protein and the inhibitor increased the binding affinity of the inhibitor and therefore the selectivity of the inhibitor to bind to the parasite protein rather than the human proteins. However, further testing and experimentation would be required to confirm this. 



## Author

Elise Geller


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

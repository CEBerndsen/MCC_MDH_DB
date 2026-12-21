#_Cyclospora cayentanesis_ L-lactate dehydrogenase

# A0A6P6RRJ7



## Description of the protein

L-lactate dehydrogenase is an enzyme found in living cells that is reliant on NAD+ and NADH. The L-lactate dehydrogenase enzyme converts pyruvate into lactate when there is a lack of oxygen during anaerobic glycolysis. It is a reversible reaction that also oxidizes NADH to NAD+ (Farhana \& Lappin, 2023). Within the active site, the NADH exchanges a hydride ion to pyruvate within the conserved histidine side chain and then transfers a proton. From this, the positively charged arginine resides like Arg100 and Arg109 as well as polar residues are able to grasp the negatively charge substrate in alignment. Cyclospora cayetanensis LDH (entry number A0A6P6RRJ7), the NADH cosubstrate attaches to an N-terminal region also known as the Rossmann fold (Farhana \& Lappin, 2023); during the reaction, it involves the conserved His187-Gly188-Asp189 sequence. At position 240, the outer loop has the ability to open and close its pocket during the catalytic reaction to release finalized products.

From a metabolic standpoint, this catalytic reaction allows glycolysis to remain running even in conditions with a lack of oxygen.  In the process of glycolysis, cells catabolize glucose to create energy (ATP), which requires a continuous supply of NAD+. When oxygen is running low, an influx of accumulated NADH delays ATP generation unless LDH is present to transform it back into NAD+ by synthesizing pyruvate to lactate. Cyclospora cayetanesis is a single-celled parasite that attacks the human small intestine from contaminated food and water, resulting in nausea, diarrhea, vomiting, and abdominal cramping. To treat this illness, trimethoprim-sulfamethoxazole is used. The redox from this parasite, when entered the human small intestine continues to recycle the NAD+ from the NADH to continue energy output allowing the parasites from Cyclospora to continue to cause gastrointestinal pain and illness (Barratt et al., 2023). In order to examine if Cyclospora cayetanesis LLDH can be specifically targeted, the C. cayetanesis 330-residue sequence was observed and predicted through Boltz and AlphaFold models to four human LLDH isoforms. The four human isoforms were LDHA, LDHB, LDHC, and LDHD. From these four isoforms, the Cyclospora cayetanensis enzyme had nearly ⅓ of its amino acid sequence with human LLDH; LDHC had 33.6% (highest score), LDHA shared 32.1%, and LDHB shared 30.6%. Regardless of the sequence matching, the core 3D shapes were strongly aligned, with a 1.27 Ȧ deviation on the MSD that consisted of 239 backbone atoms. The fold is conserved; however, the surface is not. Following 34% of a match between the binding-pocket residues and structural confidence of 0.931 for Cyclospora cayetanesis and 0.921 for human LDH. When it comes to all of the 300 residues being aligned the central core had better overlapping compared to the flexible outer loops and isoforms that were more sprawled out. Both the parasite and human enzymes use a Rossmann fold to uphold the conserved central core and the NAD and NAD+ that allow the substrate to undergo hydride and proton transfer.

Looking away from the conserved center and pocket, the other loop is still able to act as a revolving door to facilitate pocket shape. With 34% of the pocket spots aligning, the core still operates in a similar fashion, whereas the outer pocket entrance and flexible loops have differing characteristics between the parasite and human enzyme.








![Figure 1. Mol* superimposed structure of Cyclospora cayetanensis L-lactate dehydrogenase with human lactate dehydrogenase isoforms (LDHA, LDHB, LDHC, LDHD). The central folded core is well aligned, compared to the flexible outer loops that are extended outward.](images/Molstarimposed.png)

![Figure 2. Sequence alignment comparing Group 18 human LLDH to Cyclospora cayetensis with human lactate dehydrogenase isoforms and their aligned residue positions. The green highlighted regions indicate sequence conservation, while the dashes represent gaps within the alignment.
4. ](images/alignment.png)



## Comparison of the protein with the human isoforms


![Figure 3. Localized structure and predicted binding cavities displayed on the active site of the Cyclospora cayetanesis polypeptide chain (Pocket 1 with a 0.98 score and 68 residues). The three spheres indicate pockets and neighboring cavities around the pocket region.](images/Pocketeer.png)

![alt text](images/annotatedmol.png)








## GNINA data


![Figure 5. Superimposed alignment of Boltz output containing the modified quinoline molecule from fused\_3. Image A. is the alignment of parasitic LLDH (pink) and the human LDHC (green). Image B. is the parasitic LLDH with its pocket molecule fused\_3. Image C is human LDHC with pocket molecule fused\_3.
7. ](images/quinolineboltz.png)

![Figure 6. Superimposed alignment of GNINA output containing the modified quinoline molecule from fused\_3. Image A is the alignment of parasitic LLDH (red) and the human LDHC (green). Image B is the parasitic LLDH with its pocket molecule fused\_3. Image C is human LDHC with pocket molecule fused\_3.](images/quinolineGNINA.png)




![Table 1. Data obtained from GNINA comparing the affinity of parasitic LLDH to human LDHC when bound to fragment molecule fused\_3.](images/table1affinity.png)


![Table 2. Data obtained from Boltz comparing the affinity of parasitic LLDH to Human LDHC when bound to fragment molecule fused\_3.](images/table2affinity.png)



## Conclusions and key takeaways

The site that was docked from Pocketeer was pocket 1, which had the greatest score of 0.98, as well as 68 residues. The core pocket is built from a condensed configuration of alpha helices and beta strands within the center, and its key active site residues (Arg100, Arg163, and His187) and its outer flexible loops that open and close like a door to function in ligand binding, so the derivatives bind closer to the loop instead of the active site center. From the 68 residues that I obtained through my pocket summary, a majority of the polar and positively charged side chains come from the hydrophobic residues to support orientation for the substrate and allow catalysis to proceed, making loop residues. Using the Cyclospora cayetanensis LLDH model and the human LDH isoforms, Clustal Omega was used in Colab. 3D structures for the parasitic LLDH and human LLDH were retrieved through UniProt and RCSB, where 327 residues were produced using Boltz and then were aligned and superimposed through Mol\*. After this, the binding pockets were generated and predicted for every monomer using Pocketeer. The pockets were ranked from highest scoring to lowest scoring. My highest-scoring pocket was pocket 1, with 68 residues, and also because of its active-site catalytic residues Arg100, Arg163, and His187 (Figure 4). Conserved residues were determined by comparing pocket residues in the sequence alignment. The 19-compound fragment library was docked into the parasitic LLDH pocket using GNINA and ranked based on binding/CNN affinity and CNN pose score. Quinoline was selected and modified using DeepFrag, and the modifications were transformed into SMILES strings and re-docked to fused\_3. Quinoline’s binding affinity was -4.93 kcal/mol when docked to the Cyclospora catyenaseis LLDH. Quinoline also had the greatest CNN pose score at 0.93 and a CNN VS score of 3.24. The three derived quinoline resulted in also progressed affinity, with one of the derivatives having a CNN VS score or 3.48, a CNN pose score of 0.87, and a CNN pK resulting in 3.99. Since the catalytic core has a 34% pocket conservation, selectivity is based on how fused\_3 is packed into non-conserved regions and nearby loop regions where van der Waals forces occur. The LLDH enzyme reduces and converts pyruvate to lactate in a reversible reaction that oxidizes NADH to NAD+ to keep the glycolysis cycle running. When the inhibitor is blocked during this cycle, a surplus of NADH is formed, which leads to a gradual buildup, resulting in a decrease in NAD+, causing glycolysis to decelerate and slowing down the production of ATP. To prevent or reduce this issue from occurring, Cyclospora cataygensis may have other energy pathways to follow. Cyclospora contains instructions to provide a TCA cycle and NADH dehydrogenase pathway (Lui et al., 2016); therefore, small amounts of pyruvate can be directed towards the mitochondria to be metabolized. However, the inhibition of LDH in Cyclospora isn’t as strong as LDH inhibition in humans. The glycolytic flux, which is the (rate at which materials travel through the pathway through glycolysis), were to fall then cause the energy source of ATP to drop causing the parasite to not grow and have it’s internal cells multiply. Findings on the apicomplexan parasite indicate how important an enzyme, LDH, is in the life cycle and that metabolic versatility determines how these pathogens interact within their hosts (Seeber \& Steinfelder, 2016). On the other hand, pocket data itself cannot specifically indicate minimizing parasite production. A smaller parasitic input could potentially lead to less extreme and shorter symptoms.

&#x09;Some advantages could include the infection being localized within the small intestine; a drug that is not absorbed efficiently into the bloodstream could still target the parasite, leaving the body’s tissue out of the target. There are also differences within the structure of human LDH, with its five residue loop insertions and its sequencing from residue 207 to 228, make the parasite enzyme different from human LDH, meaning that there are some localized positions to create selective inhibitors. However, as for disadvantages, the pocket is only 34% conserved. Off-target inhibition of human LDH from LDHA or LDHB can disrupt tissues that use lactate metabolism for cardiac muscle (Kantor et., al., 2001). Another disadvantage would also be that because the parasite is what lives within the host cells, the drug has to have the ability to target and cross the host membrane.

&#x09;Looking at the parasite enzyme relative to the human LDH and observing its pocket conservation (34%), core alignment, and loop insertion pays closer attention to differences between the two structures instead of taking too much time on understanding materials that inhibit human proteins. There is also not as much time or money required for the structural alignment and observation that was conducted by determining cavities and pocket conservation. With disadvantages comes problems with being too reliant on predicted structures, sequences, and scores, which can over- or underestimate loops and pockets. There is also no promises for knowing where a drug or ligand can bind to doesn’t mean a promising affinity. Also, only paying attention to one pocket neglects off-target issues for other proteins. Other potential pathways may lead to the parasite being able to stay alive and only causing further difficulty with drug selectivity and targeting.





&#x09;



## Author

Sofia Hussein



## License

Shield: [!\[CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License](https://creativecommons.org/licenses/by-nc/4.0/).

[!\[CC BY-NC 4.0](https://licensebuttons.net/l/by-nc/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc/4.0/)



## References

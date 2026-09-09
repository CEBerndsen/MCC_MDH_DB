# hMDH2
# P40926
# phosphorylation of T146


## Tyrosine 146 unidentified as post-translationally modified site in any literature. This paper addresses possible effects of phosphorylating T146 in simulations and the effectiveness of these models, no functional study exist of this modification site either.

# Human mitochondrial malate dehydrogenase (hMDH2) is an essential enzyme that catalyzes the reversible conversion of L-malate to oxaloacetate while also reducing  NAD⁺ to NADH, which is a key step in cellular energy metabolism (Eo et al., 2022). This reaction plays a central role in the tricarboxylic acid (TCA) cycle, where hMDH2 regenerates oxoacetate, allowing continuous cycling of metabolic intermediates and contributing to oxidative phosphorylation and ATP production. In addition to its role in the TCA cycle, hMDH2 participates in the malate-aspartate shuttle, which transports reducing equivalents from cytosolic NADH into the mitochondria to sustain aerobic respiration (Eo et al., 2022). The enzyme also contributes to other metabolic pathways, including the glycolytic cycle, highlighting its versatility and importance in maintaining cellular metabolic balance. 
hMDH2 interacts with several key molecules that are central to its catalytic activity and regulation. Its primary substrates are L-malate and Oxaoacetate, and it utilizes NAD⁺/NADH as essential redox cofactors during catalysis (Eo et al., 2022). Structural analyses reveal that the enzyme’s active site contains multiple positively charged residues, including Arg104, Arg110, and Arg176, which coordinate the dicarboxylate groups of its substrates. His200 and Asp173 form a catalytic pair responsible for proton transfer during the reaction. The enzyme’s activity and substrate specificity are influenced by its interaction with other small molecules. For example, citrate can bind in the substrate pocket, where its additional carboxylate group sterically clashes with the nicotinamide portion of NAD⁺, preventing cofactor binding and inhibiting enzymatic activity. hMDH2 activity is also dependent on the presence of phosphate ions, which can occupy the active site and induce a closed-loop conformation that stabilizes substrate and cofactor binding. In phosphate-free conditions, hMDH2 remains in an open, inactive conformation, resulting in significantly reduced catalytic activity (Eo et al., 2022). This phosphate-dependent conformational shift emphasizes the importance of anionic interactions in enzyme activation and regulation. 
Within human cells, hMDH2 is encoded by a nuclear gene, but includes an N-terminal mitochondrial targeting sequence that directs the protein to the mitochondrial matrix, where it functions as a dimer or tetramer (Eo et al., 2022), its mitochondrial localization allows its to work in close coordination with other TCA cycle enzymes and electron transport chain components, efficiently linking substrate oxidation to ATP generation. Through its central metabolic roles, molecular interactions, and regulated enzymatic activity, hMDH2 is critical for maintaining cellular energy homeostasis and metabolic flexibility (Eo et al., 2022). 


1. image of the unmodified site
![unmodified wildtype MDH2 modification site location](images/MDH2 wildtype.png)

2. image of modification site
![Modified site location compared to Wildtype](images/MDH2 Wildtype +Variant.png)


## Posttranscriptional modifications of MDH2 involving wildtype comparisons to a Mimic, which had T170 changed to D170 and Variant, which had T170 posttranscriptional modification of phosphorylation (TPO) added. Structural differences of variants was analyzed with Mol* Mimic and Wildtype were functionally identical with small conformational changes of Ser265 hydrogen bonding with side chains(Fig 1,2). Wildtype and Variant had several residue interaction differences also viewed in Mol* Variant has several novel residue interactions with Val172, Cys275, and additional hydrogen bonding to Ser265. Variant also lacks an interaction with Gly168 (Fig 3). No major structural changes were observed due to either differential bonding or steric hindrance all 3 models retained pocket structure with no evidence observed in Mol* to support the latter. However Modifications to MDH2 of amino acid T170 show a major change in Asp173 hydrogen binding of the critical oxygen to His200 disrupting the proton donation system pocket potentially (Fig 7.) with a disruption to this system major functional changes are more than likely, while pocket structure is largely unaffected, chemically lack of secondary hydrogen bonding would render His200 unable to accept the proton from s-malate and could cause the protein to function as intended, if L-malate/NAD is unable to be reduced into NADH+/Oxaloacetate it would cause the TCA to be majorly disrupted in the mitochondria, disruption functionally meaning no regeneration of key intermediates to the oxidative phosphorylation and ATP production process, while the cycle may still be functional significant reduction in overall levels of both biomolecules is not unlikely. Along with this lack of NADH+ Oxaloacetate production, aerobic respiration would also struggle to sustain its process without NADH+ reduction, further simulation data is needed on ligand binding affinity to make conclusive statements, this data is unable to be obtained at this time due to alphafil input limitations for posttranscriptional modified enzymes. 

Part 3 from the Project 4 report

1. Image of aligned PDB files (no solvent)
![Alignment of all PDB files in mol*](images/Multi Align MDH2.png)
2. Image of the site with the aligned PDB files (no solvent)
![Alignment of all PDB files in mol*](images/MDH2modsiteall.png)
3. Annotated RMSF plot showing differences between the simulations
![RMSF plots between Mimic and Wildtype](images/RMSF.png)

4. Annotated plots of pKa for the key amino acids
![charts of pKa data of key active sites nearest to modification site](images/pKa graph his200 asp 179.png)
5. If needed, show ligand bound images and how modification affects substrate binding

Description of the data and changes


## Mimic and Variant are different methods of posttranscriptional modification study with Mimic resulting from inputting a D instead of T at position 170 and Variant the result of adding a modification (TPO) using Intelifold, Model comparison is used here to see if mimic produces the same results as the Variant due to technical restraints if both models behaved identically this would allow for more cohesive data. This is not such the case however the mimic model does not align with the variant model at all, several differences in residue interactions, conformational difference and alteration to Asp179 and subsequently His200 failing to appear in Mimic. As seen in Figure 2 and Figure 3 Mol* reports vastly different interactions that said structurally they report the same as wildtype mostly, however in Figure 7, Mimic predicts the same critical residue interactions as Wildtype whilst Variant reports a change. This discrepancy also means that when looking at the RMSF and pKa data (Fig 8,9) it questions the validity of whether Mimic can represent Variant when attempting to study posttranscriptional modification. Due to several inaccuracies between both models, Mimi cis not a good approximation of Variant and technical limitations of current software should be addressed in order to test PTM models over Mimics for further conformations of PTMs.

Part 4 from the Project 4 report outline
![modified Mimic MDH2 modification site location](images/MDH2 Mimic.png)
![modified Variant MDH2 modification site location](images/MDH2 Variant.png)

### [Colab links]
(https://colab.research.google.com/drive/1Suri-HA7MCkNJzI-rIaCLGQiyHUeSUbe?usp=sharing#scrollTo=ovDrmhgdprKD) 

## File Names for COlab Notebooks
Outputs Mimic.zip
OUtput Variant.zip


## Authors

Ryan Starling

## Deposition Date

DEC/05/2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Citation1 ![Eo, Y., Duong, M. T., and Ahn, H.-C. (2022) Structural comparison of HMDH2 complexes with natural substrates and cofactors: The importance of phosphate binding for active conformation and catalysis. Biomolecules 12, 1175.](https://doi.org/10.3390/biom12091175)

* Citation2 ![Moremen KW, Touster O, Robbins PW. Novel purification of the catalytic domain of Golgi alpha-mannosidase II. Characterization and comparison with the intact enzyme. J Biol Chem. 1991 Sep 5;266(25):16876-85. PMID: 1885615.](https://pubmed.ncbi.nlm.nih.gov/1885615/)

# Malate Dehydrogenase (_Cochliomyia hominivorax_)

# Genbank Number: KAM7350979.1 


## PART I: Introduction

Malate dehydrogenase is a metabolic enzyme that is able to reversibly convert malate (MLT) and oxaloacetate (OAA) using NAD⁺/NADH. In the folowing reaction, malate is oxidized to oxaloacetate while NAD⁺ is reduced to NADH:

Malate + NAD+ ⇌ Oxaloacetate + NADH

Under standard lab conditions, the malate → oxaloacetate step has a positive Gibbs free energy change (ΔG°′ = +29.7 kJ/mol). This means that the conversion of malate into oxaloacetate is nonspontaneous (thermodynamically unfavorable)  (TCA Activity, 2026). Inside the cells, however, the free energy change depends on the concentrations of malate, oxaloacetate, NAD⁺, and NADH (Guynn et al., 1973).
In humans, there are 2 main isoforms: MDH1, which is found in the cytoplasm, and MDH2, found in the mitochondria. MDH1 is important part of the malate-aspartate shuttle, which moves electrons from cytosolic NADH (made during glycolysis) across the inner mitochondrial membrane so they can generate ATP in the mitochondrial electron transport chain (Lou et al., 2025). MDH2 is important because it catalyzes the final reaction of the citric acid cycle (TCA cycle), producing oxaloacetate, which combines with acetyl-CoA to restart the cycle (Figure 1). 
Cochliomyia hominivorax (also known as New World screwworm) is a parasitic fly whose larvae feed on living tissue of warm-blooded animals and can cause an infestation called myiasis. Tissue damage due to myiasis can cause serious complications, and in some cases, death (CDC, 2025). 
Since malate dehydrogenase is involved in important metabolic pathways, it is a strong target for disrupting the metabolism of the parasite, as a treatment for infestation. Under normal conditions, metabolic pathways maintain a steady state, however by inhibiting MDH1 of the parasite, it can be pulled out of the steady state and its energy production/normal physiological functions can be negatively impacted, thus potentially eradicating the parasite. Because humans also rely on malate dehydrogenase, for normal cell metabolism, it is important to create a drug that selectively inhibits the malate dehydrogenase of the parasite, and not the human version.


![Figure 1](images/Figure1_Project4.png)

Figure 1. Tricarbolylic Acid (TCA) Cycle. MDH2 catalyzes the final step of the cycle, oxidizing L-malate into oxaloacetate, and reducing NAD+ to NADH in the process. Image from: TCA_activity, Berndsen.



## PART II: Comparison of the Human and Parasite Structures

To compare the parasite and human malate dehydrogenase proteins, the amino acid sequences of Cochliomyia hominivorax MDH1, Human MDH1, and Human MDH2 were input into the Alignment Colab to generate a sequence alignment. This alignment table shows the conserved and variable residues between the 3 proteins. Many amino acid residues seemed to be conserved with high confidence, as indicated by the green highlights (Figure 2).
Structurally, the AlphaFold predictions for all 3 sequences were also very similar, as shown in Mol* (Figure 3). In both the dimer and monomer structures, there was significant overlap, and similar folding patterns. The α-helices and β-sheets in the structures appeared to be well conserved, while the loop and coil regions had a bit more variation, as those regions tend to be more flexible. 
To create an effective parasitic inhibitor, a pocket had to be selected that was unique to the parasite, to reduce the possibility of the inhibitor inhibiting one of the human isoforms.


![Figure 2](images/Figure2_Project4.png)

Figure 2. Multiple sequence alignment of Cochliomyia hominivorax MDH1, human MDH1, and human MDH2. Dark green shading indicates high-confidence residue alignment, while light green shading indicates lower-confidence alignment. Red boxes highlight the amino acid residues corresponding to Pocket 10, identified in the Cochliomyia hominivorax MDH1 Pocketeer analysis, and the analogous regions in human MDH1 and MDH2. These regions are highlighted to compare residue conservation and variation among the three proteins.

![Figure 3](images/Figure3_Project4.png)

Figure 3. Superposed AlphaFold-predicted structures of Cochliomyia hominivorax MDH1, human MDH1, and human MDH2, visualized in Mol*. (A) Dimer structures of the three proteins. (B) Monomer structures of the three proteins. The structural overlap demonstrates significant conservation in the overall three-dimensional fold among the parasite and human MDH isoforms.


## PART III: Location and Conservation of the Binding Pocket

Pocket 10 in the parasite showed significant differences compared to the human isoforms, which made it a desirable pocket to target . The amino acids in this pocket are boxed in red in the alignment table (Figure 2).
The local structure of the Pocket 10 includes residues in ɑ-helices, β-sheets, and loop and coil regions. Notably, the residues from PHE-192 to HIS-197 form a β-sheet. Residues VAL-210, ALA-216, LEU-219, LYS-220, PHE-223, PHE-307, and ALA-308 form ɑ-helices. Finally, residues PRO-303, LEU-304, and ASP-305 make up the loop and coil region of the pocket. These secondary structures contribute to the overall shape of the pocket (Figure 4). 
Pocket 10 of the dimer form of Cochliomyia hominivorax is located at the edge of the protein, rather than the interior of the protein. This more exposed location may make the pocket more accessible to a potential inhibitor. Additionally, this pocket does not include the active site of the protein, HIS-187 (Figure 5). This separation from the active site suggests that Pocket 10 might serve as an allosteric binding site.

![Figure 4](images/Figure4_Project4.png)

Figure 4. The 16 amino acid residues that comprise Pocket 10 of Cochliomyia hominivorax MDH1. Residues make up ɑ-helices, β-sheets, and loop and coil regions.

![Figure 5](images/Figure5_Project4.png)

Figure 5. Mol* visualization of Pocket 10 of the dimer form of Cochliomyia hominivorax. The pocket is located at the outer edge of the protein, and does not include the active site, His-187.



## PART IV: Methods for Pocket Identification & Analysis

To identify a potential parasite-selective binding pocket, the amino acid sequence alignment, AlphaFold-predicted structures visualized in Mol*, and pocket results generated by Pocketeer were analyzed (Figure 2 and Figure 3). The sequences and structures of Cochliomyia hominivorax MDH1, human MDH1, and human MDH2 were compared to identify differences in amino acid composition and 3D structure. The Pocketeer results were then used to evaluate the detected pockets based on their scores, residue composition, and structural overlap with pockets identified in the human isoforms. 
Pocket 10 was selected for investigation because it had a relatively high Pocketeer score of 0.5936, one of the highest ranking pockets. It also contained several amino acid differences compared with the analogous regions of both human isoforms, and showed relatively little overlap with the detected human pockets (Table 1). Because of this, Pocket 10 was the pocket chosen that could potentially allow selective inhibitor binding to just the parasitic malate dehydrogenase and not the human isoforms.

![Table 1](images/Table1_Project4.png)

Table 1. Residues from Parasite pocket 10, and the analogous residues of the human isoforms



## PART V: Summary of Binding Experiments

To create a molecule that would bind to Pocket 10 of the parasite the best, an inhibitor was created using a combination of GNINA and the DeepFrag software. 
In GNINA, a negative score in the Best Affinity category is most desirable, since it estimates a more thermodynamically favorable binding free energy (ΔG) between the ligand and the protein. In addition, the more positive the CNN affinities are, the better.

The first few derivatizations proved successful (Tests 1 and 3), as the Best Affinity score decreased from the -5 range to the lower -6 range (Figure 6, A).
Further derivatization significantly improved binding, with the top hit (test molecule 11), having a Best Affinity score of -6.36 (Figure 6, B). Test Molecule 11 (Figure 7) was then ready to be docked to the human isoforms, to test if the affinity was lower.

The analogous pockets of the human isoforms were found using the structural alignments and the Pocketeer data from the human isoforms (Figure 2 and Table 2). The final ligand was then docked to the analogous pockets in the human structures to evaluate the binding affinities. The ligand had predicted binding affinities of −4.00 kcal/mol for human MDH1 and −5.25 kcal/mol for human MDH2 (Figure 8). These values indicate weaker predicted binding to both human isoforms compared with Cochliomyia hominivorax MDH1. This suggests that the ligand may prefer to bind to the parasitic enzyme, rather than the human enzymes.


![Figure 6](images/Figure6_Project4.png)

Figure 6. Derivatization using GNINA and DeepFrag. (A) Shows the first derivatizations done, Test 3, having a Best Affinity score of -6.03. (B) Further derivatization was done until reaching Test 11, which had a Best Affinity score of -6.36.

![Figure 7](images/Figure7_Project4.png)

Figure 7. Test inhibitor molecule 11 from DeepFrag. This ligand was chosen for docking.
SMILES String: c1(c(c(c(cc1OCF)OCCN(C)CCO)OCF)O)C(F)(F)F


![Table 2](images/Table2_Project4.png)

Table 2. The analogous amino acid residues from Pocket 10 of the parasite were compared to the Pocketeer data of the human isoforms to find the analogous pockets. 

![Figure 8](images/Figure8_Project4.png)

Figure 8. GNINA docking results for Test 11 against human MDH1 and human MDH2. The predicted binding affinities were −4.00 kcal/mol for human MDH1 and −5.25 kcal/mol for human MDH2. Both values indicate weaker predicted binding compared with the docking results for Cochliomyia hominivorax MDH1.


**GNINA & Boltz Comparison:**

Boltz did not dock the ligand in the intended target pocket, Pocket 10. By comparing the Boltz output with the Pocketeer monomer data for Cochliomyia hominivorax MDH1, the ligand appeared to be positioned in Pocket 5 instead. Pocket 5 had the highest Pocketeer score among the detected parasite pockets, which may help explain why Boltz favored this region over Pocket 10. A similar binding location was observed in the Boltz results for human MDH1. According to the human MDH1 Pocketeer data, the binding region was identified as Pocket 4 (instead of analogous Pocket 6), which had the second-highest pocket score. When docked to human MDH2, the ligand was placed in Pocket 6, instead of analogous Pocket 1 (Table 2, Figure 9). 
These results suggest that Boltz predicted binding in a favorable pocket in both the parasite and human structures rather than the intended parasite-specific target, Pocket 10.
GNINA and Boltz produced different docking results, potentially because they use different computational methods, and the AI is trained differently. Additionally, more structural and pocket-specific information was provided to GNINA than to Boltz, which may have influenced their predictions. Therefore, the GNINA results may be more relevant to evaluating binding at the intended Pocket 10.

![Figure 9](images/Figure9_Project4.png)

Figure 9. Boltz output of inferred ligand binding in Cochliomyia hominivorax, Human MDH1 and Human MDH2 structures. None of the inferred structures placed the ligand into desired Pocket 10. (A) Parasite: Boltz placed ligand in Parasite Pocket 5, which had the highest Pocketeer score. (B) Human MDH1: Boltz placed ligand in human MDH1 Pocket 4, which had the second highest Pocketeer score. (C) Human MDH2: Boltz placed ligand in human MDH2 pocket 6, which had the second highest Pocketeer score.




## PART VI: Inhibitor Impact on Broader Metabolic Pathway and Physiology

The pocket that I decided was best for inhibiting the parasite and not the human isoforms did not include the active site of the protein (Figure 5). Instead, I selected an allosteric pocket to target the activity of the enzyme. An allosteric inhibitor binds to a site on the enzyme that is separate from the active site, and binding causes a conformational change that can change the shape of the active site and reduce its catalytic activity (Einav et al., 2016). By inhibiting parasite MDH1, the inhibitor could disrupt the conversion of malate and oxaloacetate, affecting metabolic pathways, and cellular energy production. These disruptions could negatively affect the parasite's normal physiological functions, growth, and survival. This inhibitor could be a good therapeutic candidate because Pocket 10 showed many differences compared to the analogous pockets in human MDH1 and MDH2, which could potentially allow it to target the parasite while reducing the effects on human metabolism. However, further testing would be needed to determine whether the inhibitor actually reduces enzyme activity, affects parasite survival, and avoids harmful effects on human cells.


## PART VII: Advantages of Class Approach

Compared with a company screening millions of compounds to find a potential inhibitor and determining selectivity afterward, our class approach has lots of advantages. First, it is less expensive because it relies on analyzing existing protein structures, identifying potential binding pockets, and testing molecules using computer programs rather than using expensive equipment. Another advantage is that we consider selectivity early by comparing the parasite and human MDH structures before selecting a pocket. This allows us to focus on finding an inhibitor that targets the parasite and not the human isoforms.
That said, there are also disadvantages to the class approach. Since we have limited resources and mainly use computer-based predictions, our results may be less accurate than those obtained through advanced equipment. Additionally, we look at a much smaller number of pockets and inhibitors than companies screening millions of compounds, meaning we may overlook potential inhibitors. Overall, our approach is more cost-effective and considers selectivity early, but it is limited by the amount of testing and experimental evidence we can obtain.






## Authors

Christine M. McAfee,
Christopher E. Berndsen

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

* Berndsen, C. TCA Activity (2026)

* CDC - DPDx—New World Screwworm. (2025, September 16). https://www.cdc.gov/dpdx/newworldscrewwormmyiasis/index.html


* Einav, T., Mazutis, L., & Phillips, R. (2016). Statistical Mechanics of Allosteric Enzymes. The Journal of Physical Chemistry B, 120(26), 6021–6037. https://doi.org/10.1021/acs.jpcb.6b01911

* Guynn, R., Gelberg, H., & Veech, R. (1973). Equilibrium Constants of the Malate Dehydrogenase, Citrate Synthase, Citrate Lyase, and Acetyl Coenzyme A Hydrolysis Reactions under Physiological Conditions. The Journal of Biological Chemistry, 248(20), 6957–6965.

* Lou, Y., Lou, Y., Cheng, Y., Xu, B., Chen, H., & Dai, Y. (2025-8-28). Panoramic view of MDH1: Driving cancer progression and shaping the tumor immune microenvironment. Frontiers in Immunology, 16, 1631449. https://doi.org/10.3389/fimmu.2025.1631449

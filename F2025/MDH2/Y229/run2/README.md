# Homo sapien MDH2
# Uniprot number: P40926
# Variation: phosporylation of Y229


## Description

# Introduction
Malate dehydrogenase 2 (MDH2) plays a crucial role in several cellular processes related to regulating mitochondrial function, including the metabolic pathway for human energy metabolism.  Within this pathway, MDH2 acts as a catalyst for the reversible oxidation of malate to oxaloacetate, with NAD+ acting as a reducing cofactor in the reactions (Priestley et al., 2022).  This mechanism, present at the active site of the enzyme, aids in connecting the Tricarboxylic Acid (TCA) cycle to the Malate-Aspartate Shuttle (MAS) and electron transport chain (Broeks et al., 2023).  In the mitochondrial matrix, MDH2 is critical to the last step of the TCA cycle, converting malate to oxaloacetate, and thereby condensing with Acetyl-CoA to aid in citrate synthesis (Arnold and Finley, 2022).  This regeneration of oxaloacetate allows for the continuation of the cycle.  Within the MAS, the reduced equivalents from malate are transferred to NAD+ to form the product NADH, which is possible through the MDH2 catalyzing the reverse reaction, by malate producing the products oxaloacetate and NADH (Mathis et al., 2024).  NADH plays a critical role in the pathway, as it is necessary to produce ATP in the electron transport chain by donating high energy electrons, whose energy is used to pump protons across the membrane, creating the proton gradient essential for ATP production (Priestley et al., 2022). The hand that MDH2 plays in both the TCA cycle and MAS allows for the reversible interconversion of L-malate and oxaloacetate with the coupling of the NAD+/NADH cofactor (Mathis et. al, 2024).  The entire process itself ensures the ability of the cell to generate energy within the mitochondria, from NADH (Broeks et al., 2023).
To better understand the effects of modifications to the structure of MDH2, several sites of interest, with associated amino acid modifications, were studied within the Biochemistry I course at James Madison University.  For this research, modifications at site TYR 229 were modeled and analyzed.  In previous literature, this location has been found to be likely phosphorylated based on in-vitro mass spectrometry methods used to characterize the site (Tsai et al., 2015).  However, though likely to have this post-translational modification (PTM), research into the specific effects of this have not yet been studied.  When observing its location in comparison to other key structures, one can see its relative positioning adjacent to features such as the active site (HIS 176), substrate binding site (ARG 152), and the dimer interface.  While not directly adjacent to most of the features, the closest being to the dimer interface, this positioning may have subsequent effects to the folding of the enzyme, and therefore a potential loss of function.  Depending on the change in weak interactions at the dimer interface, which is crucial to the stability of the dimer, there is a possibility of the protein unraveling.  Additionally, its relative positioning in relation to the active and substrate binding sites may produce inhibition to the binding of ligands.  This study specifically focuses on the effects of a substitution and phosphorylation to the 229 site, visualizing the effects of both the mimic sequence and modified model.  The mimic sequence involves a direct substitution of the original amino acid from tyrosine (Y) to that of aspartic acid (D), while the modified model constitutes the post-translational modification of phosphorylating the site.

# Methods
In order to identify the specific changes in weak interactions and resulting change in function to the enzyme, modeling of the unmodified, mimic, and PTM sequences of MDH2 was accomplished via AlphaFold 3 in the place of Intellifold due to difficulties connecting to the server.  Using the original unprocessed sequence from Uniprot, a mimic sequence was created by substituting the TYR (Y) present at position 229, for ASP (D) in the amino acid chain.  On the other hand, to achieve the PTM model, the same sequence from Uniprot was utilized, however instead of an amino acid substitution, a post-translational phosphorylation was produced.  By running these outputs and aligning it against the original MDH2 structure in Molstar, changes in weak interactions between neighboring amino acids were compared.  Using these same output structures, modeling comparisons were made between the docked ligands from PrankWeb in the unmodified structure.  Modeling comparisons were made in Molstar between the reactants of the mechanism and the structure of the mimic and PTM models to predict function and binding behavior. Additionally, a Colab on the mimic model’s cif file was run in order to compare RMSF plots between the structural sites of the original and mimic structures.  Due to difficulties in processing the Python code for the cif files given by AlphaFold3, the mimic structure was rerun using Intellifold with the above process, which successfully produced RMSF plot outputs for comparison from the subsequent cif files.  This output gave further information about variance at each amino acid site, analyzing specific sites such as the active site, substrate binding site, and modification site for comparison between these residues in the unmodified sequence.  In addition to the RMSF plot, a pKa over time plot was produced from the Colab, providing further evidence for variance present at the active site and allowing for comparison between the unmodified and mimic models in pKa data related to the binding taking place at the site.

# Structural Comparison
In the unmodified sequence, the amino acid of interest is located within an alpha helix, which forms stabilizing bonds with adjacent amino acids to form the helix structure.  The carbonyl oxygen of TYR 229 hydrogen bonds to the amino nitrogen of ARG 233, as well as its own amino nitrogen forming a hydrogen bond with LEU 225.  The alcohol group of the amino acid’ side chain forms hydrogen bonding with GLU 48, within the neighboring loop structure.   Within the mimic’s structure the same stabilizing weak interactions are present between ARG 233 and LEU 225 with the substituted ASP 229.  However, due a change in side chain functional groups, instead of binding with GLU 48, there is a hydrogen bond present between the carboxylic acid of ASP 229 and the amino group of ASN 46, belonging to a neighboring alpha helix (Figure 1).  Alternatively, when observing the binding present in the post-translational modification (PTM) of phosphorylation at the site, hydrogen bonding is still observed between the side chain and GLU 48 (Figure 2).  However, despite this, there is a difference in the specific oxygen molecule bound to in GLU 48.  In the original structure, the hydroxyl oxygen is hydrogen bonded with TYR 229, but in the PTM it is the carbonyl oxygen which binds (Figure 3).  While not interacting directly with the active site at HIS 176, spatially this site described is relatively near the loop the reaction takes place, which may be of interest chemically with the proposed modifications.

1. image of the unmodified site
![Figure 1.  Comparison of weak interactions present between original structure of MDH2 and mimic structure.  Panel A indicates the hydrogen bond present in the original structure between TYR 229 and GLU 48, circled in red.  Panel B indicates the hydrogen binding present in the mimic between ASP 229 and ASN 46.](images/Figure1.png)

2. image of modification site
![Figure 2.  Comparison of weak interactions present between original structure of MDH2 and PTM.  Panel A indicating the hydrogen bond present in the original structure between TYR 229 and GLU 48, circled in red.  Panel B indicates the hydrogen binding present in the mimic between PTR (post-translational regulation) 229 and GLU 48.](images/Figure2.png)

3. image of modification site and unmodified site comparison
![Figure 3.  Figure 3. Comparison of hydrogen bonding within PTM model and unmodified model at GLU 48. Bond circled in pink correlates to weak interactions present between the PTR and carbonyl oxygen of GLU 48.  Bond circled in yellow correlates to weak interaction present between TYR 229 and hydroxyl carbon of GLU 48.](images/Figure3.png)


## Function Predictions

Based solely  upon the above structural changes, it is unlikely that significant alteration or inhibition of the metabolic pathway that MDH2 acts to catalyze would occur, as a direct interaction with the active site or critical substrate binding site is not observed.  However, the change in bonds present between the mimic and PTM sequences, as compared to the unmodified sequence, are likely to produce a slight change in connections and folding within the protein, which may lead to chemical changes at sites important to the success of the mechanism.  When comparing the weak interactions present at the active site for each of the three structures, a hydrogen bond between the pro-nitrogen of HIS 176 and the hydroxyl oxygen of ASP 149 is observed among all sequences (Figure 4).  However, there is a change at the active site observed within the mimic’s folding, with an additional hydrogen bond from the pro-nitrogen being formed with the carbonyl oxygen of ASP 149.  This change in bonding at the active site may raise some concern in how the mechanism may proceed.  
When compared to the general mechanism occurring within MDH2 this appears to have some potential to inhibit the mechanism from proceeding (Figure 5).  This additional bond from histidine is formed with the nitrogen group closer to the main carbon chain, which would cause a positive change within the amino acid side chain due to this additional bonding, whereas in the unmodified structure it is neutral.  This would lead to a dipole and stronger pull on the electrons of the tele nitrogen, which acts as an electron donor, to allow for the subsequent hydride shift between malate and NAD+ to occur.  As a result it is most likely that there would be hindrance of the mechanistic pathway due to this alteration observed in the mimic.  On the other hand, when analyzing the output modeling at other amino acids important to the stability of malate at the active site, such as ARG 152, no change is observed between the mimic or PTM sequences.  It is predicted from these findings that some hindrance within the mimic model is likely to occur, however these same results are not seen within the PTM, which acts structurally similar to the unmodified sequence at these crucial sites.

1. Comparison of weak interactions
![Figure 4.  Comparison of weak interactions present at active site and substrate binding site. Row 1 indicates the weak interactions present at the active site (HIS 176).  Row 2 indicates the weak interactions present at the substrate binding site (ARG 152).  Panels A and D indicate the unmodified structure of MDH2 for comparison.  Panels B and E represent the mimic sequence, while panels C and F indicate the PTM sequence.](images/Figure4.png)

2. Proposed mechanism
![Figure 5.  Proposed mechanism at active site.  Important interactions are shown between the a) active site HIS 200, b) (S)-malate, and c) NAD+ in red. Weak interactions of hydrogen bonding from other amino acids of interest are indicated by blue lines. ](images/Figure5.png)

## Molecular dynamics

By modeling the structural changes in the PTM and mimic, this can be compared to the output of the original sequence, as well as the original sequence docked with the ligands in the reactants of the mechanism, malate and NAD+.  By comparing these structural differences, conclusions can be drawn as to how phosphorylation and substitution affect intermolecular forces with the ligands and other supporting residues which push forth the reaction.  In comparisons for NAD+ modeling, the site at GLY 7/31 was observed, as this hydrogen bond aids to stabilize the ligand as seen in the proposed mechanism (Figure 5).  It was found that the same hydrogen bonding was present between GLY 7 and GLY 10 among all three structures, both pre- and post-modification (Figure 6).  This indicates that if the PTM and mimic sequences were to be docked with the NAD+ ligand, this same bonding as seen in panel A of figure 6 will occur, allowing the free pair of electrons to form the bonding between NAD+ and GLY 7, stabilizing the ligand for the mechanism to occur.  
However, when observing the interactions at the site of malate, the unmodified sequence is shown to have the same weak interactions present as the PTM, while differing from the mimic (Figure 7).  All sequences are observed to have hydrogen binding present between the carbonyl oxygen of ASP 149 and HIS 176, while the mimic is shown to have an additional binding between the hydroxyl oxygen of ASP 149 and the same pro-nitrogen of the histidine side chain.  Interestingly, despite this difference, the same two hydrogen bonds are observed between ASP 149 and HIS 176 in the docked model with malate, in addition to the ionic interaction with the ligand.  This may indicate some variability at the site, given the difference between the docked ligand and the unmodified sequence without malate present.  So, even though there are differences present between the three models, this may be due to variance and flexibility in the protein because of the nature of the comparison.

1. Docked NAD+ comparison
![Figure 6. NAD+ docking (panel A) compared with unmodified (panel B), PTM (panel C), and mimic (panel D) with corresponding hydrogen bonding.](images/Figure6.png)

2. Docked malate comparison
![Figure 7. Malate docking (panel A) compared with unmodified (panel B), PTM (panel C), and mimic (panel D) with corresponding hydrogen bonding (blue) and ionic interactions (yellow).](images/Figure7.png)

Given that the modeling data has pointed to the mimic having more inconsistencies compared to the PTM model, further data analysis was collected between the unmodified sequence and mimic for an RMSF plot and pKa versus time plots to collect more data on the potential interactions taking place with this amino acid substitution.  The RMSF plot produces an output based on the stability of residues in the structure (Figure 8).  Comparisons of variance at the active site, one critical substrate binding site (ARG 152), and site of modification were made for MDH2, showing similar RMSF scores at both the substrate binding site and active site.  However, there is a dip in RMSF at the modification site between the unmodified and mimic models, indicating less movement and higher stability within the mimic sequence at this site.  Even with this slight change, the general pattern in peaks and valleys between the two outputs is nearly identical, indicating similar movement within the enzyme, both with and without the modification.  
Additionally, the pKa values over time were compared between the two models (Table 1).  In the original MDH2 sequence, at the active site, the pKa is observed to fluctuate between 7.6 and 7.1, gradually decreasing in waves.  These peaks and troughs point to instability at the site, most likely due to the binding associated with malate, leading to fluctuations in pH from movement of electrons within the structure.  Alternately, the pKa data for the mimic sequence, while over a similar range of data values, is shown to have much less drastic fluctuations in pKa values.  These results point to less instability in the residue, and likely a less fluctuation in the binding taking place at the site.  In conclusion, between the RMSF plot and pKa versus time plot, a clear increase in stability at the HIS 176 site is seen to result from the substitution of aspartic acid for tyrosine at the 229 position.


3. Annotated RMSF plot showing differences between the simulations
![Figure 8.  Output of RMSF plot for unmodified and mimic models.  Panel A being the unmodified model and panel B the mimic.  Blue rectangles at x-axis indicate the cut off between the two sequences for the dimer.  Pink boxes (ARG 152/176) indicate the substrate binding site. Orange (HIS 176/200) boxes indicate the active site.  Purple (229/253) boxes indicate the site of modification  (TYR vs ASP).](images/Figure8.png)

4. Annotated plots of pKa for the key amino acids
![Table 1. pKa versus time plots for mimic and unmodified sequences.](images/Table1.png)





## Comparison of the mimic and the authentic PTM

Based on the modeling previously provided, it is clear that the structure and interactions of the PTM and mimic models are not comparable matches to one another.  Both spatially, and chemically, obvious differences are present both at the modification site and other sites of interest (Figures 1, 2, and 4).  The PTM has been shown to be more consistently similar in its interactions to the unmodified than those of the mimic in most cases. One specific example being the difference between the weak interactions present at the 229 site, the PTM sequence following the same pattern as the unmodified model and hydrogen binding with GLU 48, while the mimic diverges and binds with ASN 46.  Additionally, the mimic was seen to diverge from the binding pattern shown with the unmodified and PTM model in the weak interactions present at the active site in relation to the docking of malate (Figure 7).  This difference in bonding, as before described, leads to a change in charge, and possible change in affinity for the subsequent hydride shift of the mechanism to occur.  Through these modeled trials, the mimic model substituting aspartic acid for tyrosine has proved to be a poor approximation of the post-translational modification occurring at this site.






## Authors

Maria Kruml

## Deposition Date
12/05/2025
## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Arnold, Paige K., and Lydia W. S. Finley. “Regulation and Function of the Mammalian Tricarboxylic Acid Cycle.” Journal of Biological Chemistry, vol. 299, no. 2, Dec. 2022, https://doi.org/10.1016/j.jbc.2022.102838.

* Broeks, Melissa H., et al. “The Malate-Aspartate Shuttle Is Important for de Novo Serine Biosynthesis.” Cell Reports, vol. 42, no. 9, Cell Press, Sept. 2023, pp. 113043–43, https://doi.org/10.1016/j.celrep.2023.113043.

* Mathis, Déborah, et al. “Induced Pluripotent Stem Cell-Derived Hepatocytes Reveal TCA Cycle Disruption and the Potential Basis for Triheptanoin Treatment for Malate Dehydrogenase 2 Deficiency.” Molecular Genetics and Metabolism Reports, vol. 39, Feb. 2024, p. 101066. PubMed Central, https://doi.org/10.1016/j.ymgmr.2024.101066.

* Priestley, Jessica R. C., et al. “Malate Dehydrogenase 2 Deficiency Is an Emerging Cause of Pediatric Epileptic Encephalopathy with a Recognizable Biochemical Signature.” Molecular Genetics and Metabolism Reports, vol. 33, Dec. 2022, p. 100931, https://doi.org/10.1016/j.ymgmr.2022.100931. 

* Tsai, Chia-Feng, et al. “Large-Scale Determination of Absolute Phosphorylation Stoichiometries in Human Cells by Motif-Targeting Quantitative Proteomics.” Nature Communications, vol. 6, Mar. 2015, p. 6622. PubMed, https://doi.org/10.1038/ncomms7622.
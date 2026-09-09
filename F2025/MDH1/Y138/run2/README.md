# Human malate dehydrogenase (hMDH1)  Tyrosine
# Uniprot ID: P40925
# Variation: phosphorylation of Y138, Mimic (118Y>118D,residue 118 in structure)


## Description
**Introduction**

	 Malate dehydrogenase (MDH) is an enzyme found in most living organisms, primarily studied in eukaryotes and, to a lesser extent, in prokaryotes.[^1] A major function of MDH is its role in the reversible catalysis of L-malate ((S)-malate) to oxaloacetate, coupled with the reduction of NAD+ to NADH.[^1,^2] Malate dehydrogenase is a highly conserved enzyme across all kingdoms of life and is found in eukaryotes with a cytosolic MDH, as well as isozymes that are specifically transported to organelles such as the mitochondria, chloroplasts, peroxisomes, and glycosomes.[^2] Although the size of MDH varies among organisms and organelles, the enzyme is around 36 kDa and most commonly functions as a dimer.[^2] In humans, MDH exists primarily as two distinct isoenzymes: cytosolic MDH1 and mitochondrial MDH2. The NADH produced by cytosolic MDH contributes to reduced equivalents in the form of L-malate, which enables the net import of NADH into the mitochondria through the malate-aspartate shuttle to drive the production of ATP.[^2] Mitochondrial MDH2 catalyzes the production of oxaloacetate in the citric acid cycle, in addition to NADH for making ATP.[^2] Malate dehydrogenase also participates in additional metabolic pathways, such as maintaining redox balance, lipid synthesis, and glutamine metabolism, and supports the energetic and biosynthetic needs of rapidly proliferating cells.[^3] Post-translational modifications are important for metabolism regulating MDH activity, linking it as a target for metabolic dysregulation and MDH's various pathologies study of involvement in the progression of diseases, for example, overexpression of MDH isoforms MDH1 and MDH2 in cancers like breast, prostate, and pancreatic ductal adenocarcinoma, with structural modification showing a role in metabolic adaptation of tumor cells.[^3] Tyrosine phosphorylation of protein was discovered in 1979, created by a single-celled eukaryotic organism that was the ancestor of the first multicellular animal.[^4] The phosphorylation of tyrosine controls electrostatic repulsion and induces allosteric transitions, but mainly helps serve as a docking site that promotes a specific interaction between a tyrosine phosphorylated protein and another protein that contains P.Tyr binding domain.[^4]

**Description of Modification Site and Structural Location**

	There was no additional information in the literature or Uniprot (hMDH1, P40926) regarding post-translational modification at our site of interest, Y118 (full sequence position 119; we used the chain sequence 118), nor were any specific variants mapped to this residue. The Uniprot Feature Viewer (Figure 1) displays all annotated active sites, binding sites, PTMs, and sequence variants. The structural view of the whole model and the modification sites in Mol* is shown (Figure 1a, 1b). Although several functional residues lie near Y118, none are directly mapped to this position. The closest annotated binding site residue is G112. Structural analysis in Mol* (Figure 2) using our Intellifold PTM model shows that both Y118 and G112 are located within the same alpha-helix (helix spanning residues R97-A119, Figure 2). However, no direct interaction is observed between G112 and Y118/pY118. This may mean that Y118 may contribute structurally rather than catalytically, potentially stabilizing the helix.

1. Uniprot feature viewer of all published binding/active site, PTM, and variants for Y118 (highlighted in yellow). 
![alt text](images/Y119_Variant_Viewer.png)
2. The superimposed alignment models of the unmodified, mimic, and modified structures, also shown, are chains A and B, 118 residues. 
![alt text](images/aligned.nosolvent.png)
3. The unmodified (TYR118), mimic (ASP118), and modified (PTR118) residues are superimposed/aligned.
![alt text](images/aligned.residues118.png)
4. The Mol* analysis shows that while pY118 is near the binding site, G112 shows no direct binding between them. Both pY118 and G112 are located on the secondary alpha helix (helix starts at R97-A119). 
![alt text](images/pY118_NearBindingG112.png)

**Residue Interaction in Unmodified, Modified, and Mimic**

	In the unmodified state, TYR118 forms hydrogen bonds with amino acids LYS117 (3.13 Å), ASP79 (2.98 Å), and ALA114 (2.92 Å), directly binding (Figure 3). These interactions define the baseline at this position and help stabilize the helix site. The phosphorylated (PTR118) introduces a negatively charged phosphate and increases the side chain. The PTR118 maintains interactions with LYS117 (2.53 Å), ASP79 (2.97 Å), and ALA114 (2.89 Å), and forms a new hydrogen bond with LEU115 (3.47 Å), as shown in Figure 5. The LYS117 interaction becomes significantly tighter (from 3.13Å to 2.53Å), suggesting increased local stabilization and potential helix stiffening. The TYR118 to ASP118 substitution may reduce side chain size and introduce a constant negative charge. ASP118 interacts with ASP79 (2.90) and ALA114 (2.93) but loses the LYS117 hydrogen bond present in the unmodified and phosphorylated states. A new hydrogen bond appears with ASP74, which does not normally contact Y118 (Figure 4). We predict the altered geometry may mean that helix packing becomes looser in the mimic variant. The loss of the LYS117 interaction in the mimic may have destabilized this region of the helix, because LYS117 normally helps neutralize the negative dipole at the helix C-terminus. The PTM strengthens that same interaction may show opposite effects between mimic and PTM.[^4,^5,^6] 

The unmodified Mol* model shows TYR118 hydrogen bonding and respective atom-to-atom bond distances are LYS117(3.13Å), ASP79(2.98Å), and ALA114(2.92Å). 
![alt text](images/unmodified_staticdistaancemeasurement_ofHbonds.png)

Mol* structural model of our mimic/variant from TYR118 into ASP118. Hydrogen bonding occurs with ASP79 and ALA114, and there is also a loss of hydrogen bonding with LYS117 compared with the unmodified protein. ASP 118 is smaller in size compared to TYR118 and PTR118.  The hydrogen bond distance to ASP79 is 2.90 Å, and with ALA114 at 2.93 Å, around the normal range for non-hydrogen specific atom bonding. ASP 74-LYS117 hydrogen bond change from mimic and unmodified(pink circle).
![alt text](images/mimic_pY118D.(update).png)

The post-translational modified Tyrosine gains a hydrogen bond with LEU115(3.47Å) compared to our unmodified state. The PTR118 amino acid, similar to the unmodified state, hydrogen binds to LYS117(2.53Å), ASP79(2.97Å), and ALA114(2.89Å). The LYS117 hydrogen bond is much closer compared to the unmodified(3.13Å), showing a structural affinity for this site. 
![alt text](images/phopsho-tyr_staticbondmeasurements_pY118.png)



**Modeling Workflow and Methods**

	We first used Uniprot to get our chain post-translational modification (PTM) sequence utilizing the cytosolic hMDH1 (P40925). Uniprot allowed further understanding of the known and predicted features of our hHMDH1. All structural models were generated using Intellifold to produce the unmodified, phosphorylated(PTR118), and variant/mimic (D118) forms of MDH1. The predicted models were imported into Mol* for analysis of secondary structure, residue proximity, size/shape differences, and hydrogen bonding. The hydrogen bond distances were obtained using the Mol* measurement tool, and secondary structure classification was verified through visual shape and the secondary-structure color scheme. Uniprot (P40926) also provided sequence features, PTMs, and variant annotations. Together, these methods allowed comparison of residue interactions across modification states and identification of changes specific to phosphorylation or the substitution of tyrosine for aspartate. The NMA collabs we input our unmodified and mimic to see the effects of the modification on the pKA of active site and substrate binding residues, and also our RMSF data to get a better understanding of protein motion and flexibility for the possible binding area. We created a key site pKa bar graph for the mimic and unmodified pKa table from Colab using our means for HIS186, ASP158, and residue 118(TYR & PTR) and a comparison RMSF plot.


**Prediction of Modifications**

	Observations of the modification models on Mol* help determine key differences between the unmodified enzyme, the mimic (TYR-ASP), and the phosphorylated TYR118. In the unmodified model, the amino acid TYR118 was shown to form a stabilizing hydrogen bond to LYS117, ALA114, and ASP79(Figure 3). In contrast, the mimic completely loses the TYR118-LYS117 hydrogen bond (Figure 4). The hydrogen bond of this type may contribute substantially to the loss of local stability and side chain positioning, and even the loss of a single side-chain hydrogen can alter loop rigidity and weaken specific protein or ligand interaction.[^5]  This is consistent with experimental studies that hydrogen bonds are not just structural necessities, with strong protein stability averaging about 1kcal mol-1 per hydrogen bond.[^6] In the mimic, additional structural rearrangements occur around residue 118. The reorientation of LYS117 away from residue 118 allows it to form a new electrostatic interaction with ASP74 (Figure 4,6). The loss of the hydrogen bond is expected to locally destabilize the loop and alter binding energetics, consistent with studies that individual side-chain hydrogen bonds can affect protein stability and ligand affinity.[^6] While this new LYS117-ASP74 contact may partially compensate for the lost TRY118 hydrogen bond, it also likely modifies the geometry of the helix loop. This may introduce slight steric hindrance or alter substrate accessibility.
The phosphorylation of TYR118 introduces a bulkier and more negatively charged phosphate group capable of forming multiple hydrogen bonds and ionic contacts (Figure 5,6). Phosphorylated TYR118 retains the original interaction triad as the unmodified but forms a new stabilizing contact with LEU115 in the model. Tyrosine phosphorylation is known to induce conformational switching and reshape local interaction networks, which can either activate or inhibit catalytic activity depending on structure.[^4,^7] If the D118 substitution. 


The loss of the LYS117 hydrogen bond to the mimic (ASP118) created a new bond with ASP74. The spatial orientation of ASP 74 may cause further steric hindrance but help neutralize the loss of the bond. 
![alt text](images/orientationchange_mimic_pY118(update).png)

**Structure of D118 Mimic after MD Simulation**

	The molecular dynamics simulations were used to determine how the D118 substitution alters the structure, dynamics, and electrostatic properties of MHD1 relative to our unmodified enzyme and the phosphorylated PTM model of tyrosine. The mimic reproduced a negative charge at position 118, but did so without many geometry or hydrogen-bonding network changes.
In Figure 7, we separated the superimposed unmodified enzyme, static mimic model(non-ensemble), and the MD-produced mimic ensemble, demonstrating that the D118 substitution primarily moves local structure around residue 118 while leaving the global fold unchanged. In the unmodified (WT) model, TYR118 forms a stabilizing hydrogen bond with LYS117, ASP79, and ALA114(Figures 3,7). In the static mimic, the shorter ASP side chain eliminates the TYR118 with the LYS117 bond interaction. After the MD simulation, the mimic adopts a slight change, forming new interactions with residues such as ASP74-LYS117, which are not shown in either the WT or the PTM model (Figure 4,7). The helix looks to remain in the same orientation and stability we believe means the local area fold may be affected, not globally. The MD ensemble also shows a small rearrangement involving PHE77 and ALA119(Figure 8, right) 

**Comparison of Mimic to PTM**

	We compared the mimic ensemble, static mimic, and authentic PTM model (Figure 8) reveals important differences in hydrogen bonding and stereochemistry. The phosphorylated TYR118 retains and strengthens the LYS117 interaction from 3.13A into 2.53A (Figure 5,8) and gains a new contact with LEU115, which may be possible due to the large, tetrahedral phosphate groups that could stabilize the helix and strengthen the hydrogen bonding network a little more. However, the static D118 mimic loses the LYS117 interaction completely, forming a bond with ASP79, not shown in the PTM or the ensemble mimic(Figure 7, yellow & Figure 8). The mimic also lacks the steric bulk of the phosphate group and possibly weakens helix stabilization due to the size change from TYR(PTR) to ASP. While the mimic makes a more negative environment, it does not create the geometry, steric, or hydrogen bonds like the phosphorylated TYR. The function could mean the mimic reduced stability could not be fully right, since phosphorylation could increase electrostatic anchoring.[^4,^7] The analyses so far may show the mimic is not a good structural substitute for phosphorylated TYR118 because how similar RMSF is showing dynamic is preserved, pKa difference shows mimic alters local electrostatics more than the PTM, and the structural comparisons show the mimic loses an essential LYS117 interaction that the PTM strengthens(Figures 5,8). Our MD-based pKa calculation predicts a large decrease in pKa at residue 118 when Tyr is replaced by Asp from 9.6 to 4.3 (Figure 11), in a roughly near side-chain pKa value for tyrosine around 10.1 and aspartate around 3.9 measured in a usual solution.[^8] This pKa of 5 unit shift indicated a dramatic alteration in local protonation behavior and hydrogen bonding potential in theory. In contrast, active site residues ASP158 and HIS186 show minimal pKa shift and differences (<0.1units), which possibly suggests that the D118 substitution mainly modifies local electrostatics rather than altering the protonation process required for catalysis. The enzyme’s ability to carry out acid-base chemistry at the active site possibility not altered by the D118 substitution. At a physiological pH of 7.4, the tyrosine would be neutral, whereas the aspartate mimic would be fully negative (deprotonated); this change may explain the loss of the H-bond to LYS117.

The comparison of MD simulated ensemble mimic ASP118 (yellow), Intellifold non-ensemble mimic ASP118 (orange), and Intellifold unmodified TYR118(middle purple). Unmodified TYR118 hydrogen bonds with LYS117, where in the non-ensemble mimic ASP118(orange), LYS117 bonds with ASP74 instead. However, in the ensemble ASP118 (yellow), both these bonds are missing. Despite these local rearrangements, the helix backbone remains stable, which may indicate that D118 substitution changes local electrostatics without major structural changes. 
[alt text](images/unmodvsmimic+ENmimic.png)
The PTR118 (PTM, middle) structural bond differs from mimic by bonding with LYS117 and LEU11, with an external bond at PHE77 with GLU73. The Intellifold non-ensemble ASP118 mimic (left) bonds LYS117 with ASP74, while the ensemble mimic(right) ALA 119 bonds with PHE77; all bonds formed are hydrogen bonds. Similar bonds on all are residues 118 with ALA 114, and both mimic versions are similar to ASP118 with ASP79 and ALA114 with an external bond ALA119 with LEU115.
[alt text](images/PTMvsmimic+ENmimic.png)

 Molecular dynamics simulation outputs of the unmodified and the mimic. The green line separates the first dimer chain from the other at position 333.
[alt text](images/RMSFcolab_combine.png)

The RMSF comparison values for the unmodified (black) and D118 mimic (grey) variants of human MDH1.
[alt text](images/RMSF.comparison.png)
The key sites are essentially similar to RMSF distributions (points stacked) with minimal difference, which we predict that no difference in flexibility or structural dynamics between the WT and mimic. The stacked comparison RMSF for the unmodified and mimic residue was used from our MD simulation data table output. The RMSF for residue of chain A 118, the unmodified(1.91Å) and mimic(1.92Å) had a difference of 0.01Å, residue 158 unmodified(0.53Å) and mimic (0.52Å) had a difference of 0.01Å, and residue 186 unmodified (0.87Å and mimic (0.84Å) had a difference of 0.03Å. The green line represents the dimers' first chain end and the beginning of the second chain. The RMSF residue for chain B 118, the unmodified (1.900Å) and mimic(1.904Å), had a difference of 0.0004Å, residue 158 unmodified (0.54Å) and mimic (0.52Å) had a difference of 0.02Å, and residue 186 unmodified (0.87Å) and mimic (0.84Å) had a difference of 0.03Å.

Predicted pKa values of key ionizable residue sites in hMDH1 for the wild-type enzyme (blue) and the D118 mimic variant(orange). 
[alt text](images/pKa_keysitecomparison.png)

**Conclusion**

	Our mimic alters charge and hydrogen bonding at position 118, but these changes do not lead to large-scale motions of the backbone. The RMSF remains nearly unchanged even though the local chemistry is changed. Molecular dynamics indicate that global dynamics and active site protonation are unaffected, but the mimic introduces non-native interactions and removes stabilizing contacts present in the PTM model. The phosphorylation at TYR118 would seem to stabilize the helix, while the mimic may slightly destabilize it.

## Authors


Alend Rostem

## Deposition Date

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## **References**

(1) Berndsen, C. E.; Bell, J. K. The Structural Biology and Dynamics of Malate Dehydrogenases. Essays in Biochemistry 2024, 68 (2), 57–72. https://doi.org/10.1042/EBC20230082.
(2) De Lorenzo, L.; Stack, T. M. M.; Fox, K. M.; Walstrom, K. M. Catalytic Mechanism and Kinetics of Malate Dehydrogenase. Essays in Biochemistry 2024, 68 (2), 73–82. https://doi.org/10.1042/EBC20230086.

(3) Parente, A. D.; Bolland, D. E.; Huisinga, K. L.; Provost, J. J. Physiology of Malate Dehydrogenase and How Dysregulation Leads to Disease. Essays Biochem 2024, 68 (2), 121–134. https://doi.org/10.1042/EBC20230085.

(4) Hunter, T. The Genesis of Tyrosine Phosphorylation. Cold Spring Harb Perspect Biol 2014, 6 (5), a020644. https://doi.org/10.1101/cshperspect.a020644.
(5) Hubbard, R. E.; Kamran Haider, M. Hydrogen Bonds in Proteins: Role and Strength. In Encyclopedia of Life Sciences; Wiley, 2010. https://doi.org/10.1002/9780470015902.a0003011.pub2.

(6) Pace, C. N.; Fu, H.; Fryar, K. L.; Landua, J.; Trevino, S. R.; Schell, D.; Thurlkill, R. L.; Imura, S.; Scholtz, J. M.; Gajiwala, K.; Sevcik, J.; Urbanikova, L.; Myers, J. K.; Takano, K.; Hebert, E. J.; Shirley, B. A.; Grimsley, G. R. Contribution of Hydrogen Bonds to Protein Stability. Protein Sci 2014, 23 (5), 652–661. https://doi.org/10.1002/pro.2449.

(7) Kliche, J.; Garvanska, D. H.; Simonetti, L.; Badgujar, D.; Dobritzsch, D.; Nilsson, J.; Davey, N. E.; Ivarsson, Y. Large‐scale Phosphomimetic Screening Identifies Phospho‐modulated Motif‐based Protein Interactions. Mol Syst Biol 2023, 19 (7), MSB202211164. https://doi.org/10.15252/msb.202211164.

(8)  1.4.1 Acid-base Chemistry of Amino Acids. Chemistry LibreTexts. https://chem.libretexts.org/Courses/University_of_Arkansas_Little_Rock/CHEM_4320_5320%3A_Biochemistry_1/01%3A_Amino_Acids/1.4%3A_Reactions_of_Amino_Acids/1.4.1_Acid-base_Chemistry_of_Amino_Acids (accessed 2025-12-08).

(9) UniProt. UniProt. https://www.uniprot.org/uniprotkb/P40925/entry#expression (accessed 2025-12-04).

(10)  Intellifold. https://server.intfold.com/ (accessed 2025-12-04).

(11) Mol Citation:* Sehnal D, Bittrich S, Deshpande M, Svobodová R, Berka K, Bazgier V, Velankar S, Burley SK, Koča J, Rose AS. Mol* Viewer: modern web app for 3D macromolecular structure visualization. Nucleic Acids Research. 2021; 49(W1):W431-W437.


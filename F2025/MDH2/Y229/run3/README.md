# MSH2
# Uniprot number: P40926
# Variation: phosphorylation of y (229)


## Description

# Tyrosine-229 of human MDH2 was examined in this study as a potential regulatory post-translational modification site affecting mitochondrial metabolism. Although several studies highlight the importance of MDH2 dimerization and catalytic integrity, no published work has evaluated phosphorylation at this position or its consequences for human MDH2 structure or function. Tyrosine-229 sits in the dimer-interface region and helps the two subunits stay together through weak interactions. Based on my structural models, changing this residue could shift how the dimer fits together. To explore how phosphorylation might affect it, I created a phosphorylated version (Y229D) and analyzed it using structure prediction tools, molecular dynamics, and ligand docking. While global folding appeared unchanged, the mimic variant displayed altered ligand binding, loss of HIS-176 catalytic interaction, and disruption of the normal malate-to-oxaloacetate mechanism. Because the mimic cannot fully reproduce phosphorylated tyrosine’s size or chemistry, results provide preliminary but inconclusive insight into Tyr-229 as a possible regulatory site in human MDH2.

1. image of the unmodified site
![Alignment of the original tyrosine present in MDH2. Hydrogen bonds formed from the tyrosine are outlined in red](images/AnnotatedOriginalTyrosine.jpeg)

2. Image of modification of tyrosine.
![A image of the modified  variation of tyrosine with a phosphate group added. This is the study desired post translation modification.](images/AnnotatedPhosphorlatedTyrosine.jpeg)

## Effect of the sequence variant and PTM on MDH dynamics

After introducing the single-nucleotide change to create the mimic and running both versions through Intellifold to generate predicted structures and alignment graphics, the mimic and original appear nearly identical at first glance. From the Intelli fold data, there is no visual changes to the formation of the protein between the two. There are also no extreme differences within the alignment charts of the mimic compared the original That would lead to a suggestion of an uncertain structure. In fact the graphs, and visual structure 
produced, are identical between the mimic and the original. Even the uncertainty, depicted in white on the charts, are the same between the two structures. The only minute 
Difference in the IPTM and PTM scores. The mimic scored only about 0.02 lower in both measures, a difference so small that it has virtually no impact on the overall interpretation of the data. The Intelllifold not only served as a first base for comparing the structures. 


1. Image of aligned PDB files (no solvent)
![Mol* image of the original MDH2 structure aligned with the mimic version](images/StructureOriginalAndMimic.png)

2. Image of the site with the aligned PDB files (no solvent)
![Side by side Intellifold comparison between the mimic and original MDH2 ](images/IntellifoldSideBySide.jpeg)

Once the Intellifold files were gathered, molecular dynamics simulations were run for the mimic, modified, and original versions before generating the 3D renderings. The result of the simulation was a graph displaying RMSF values in angstroms for each residue. There were a total of two RMSF graphs, one for the original and one for the mimic variant. Both graphs are almost identical, with the original (left) graph displaying generally the same peaks, at residues 89 and 400, as the mimic variant, also around 89 and 400. The similarities in the RMSF graphs examines the overall movement of the structure, displaying that in both the mimic and original, there is increased motion on residues with peaks, in this case 89 and 400. Using this RMSF data and Intellifold graph data, it is safe to assume that, to an extent, both the mimic and the original will have the same general structure, loops, and coils with high motion at 89 and 400, with a more defined structure with less movement at residues 150 and 400.

3. Annotated RMSF plot showing differences between the simulations
![This image compares the difference in RMF values between the mimic version on the right and the original on the left. The peaks of the RMF graph are highlighted with red arrows. The lowest points are marked with blue arrows of the graph. As seen, the RMF graphs for both the mimic and the original are extremely similar.](images/AnnotatedRMFGraph.jpeg)

4. Ligand docking and mechanism.

The unchanged, original MDH2, still binds with the MLT ligand in the expected enzymatic hole, as intended . The ligand was then tested against two different instances of the protein produced by Intellifold to confirm the binding site wasn't a result of chance. The two tested instances resulted in the same binding activity, confirming the binding site within MDH2. The mimic's files were then retrieved from Intellifold and the same ligand was docked into the mimic’s file using Pubchem. From there, the docked Pupchem file where transferred into mol* for further analysis. 

![A Mol* image of the original MDH2 with a the ligand MLT binding and displaying weak interactions. The ligand interacts with ARG-86, HIS-176 (outlined in pink), ASP-149, ARG 152, and ASN-118, with various weak interactions.](images/AnnotatedOriginalMDH2LigandBind3.jpeg)

While the ligand did bind somewhat near the established binding site, it is not interacting with the same amino acids as the original MDH2 ligand was. While some amino acid R group bindings were completely different from the original, like ASN-118, some amino acid bindings were the same, like ARG-152. Additional testing on variant models of the mimic further confirmed the misbinding of the MLT with different amino acids. 

The ligand in the mimic variant of the MDH2 form weak interactions with different R-groups from different amino acids, shifted over within the protein. The shift is subtle, but does the shift change the function of the protein? It is possible to have a subtle enough shift to where the protein's structure/function goes unchanged. After analyzing the normal mechanism of MDH2 and how it interacts with its ligand, it becomes clear that even a subtle structural shift can have a major impact on the protein’s overall function.

![A Mol* image of the mimic MDH2 with a the ligand MLT binding and displaying weak interactions. The ligand interacts with ASN-118, ARG-152, GLY-210, with various weak interactions. HIS-176 is not interacting with the ligand.](images/AnnotatedMimicMDH2LigandBind2.jpeg)

While weak interactions do form between the ligand and other R-groups, as well as R-group to R-group, perhaps the critical step of the entire mechanism is the nucleophilic attack from HIS-176 to the ligand proton on the oxygen, allowing the oxygen to take on a negative charge and kickstart the entire reaction (Figure 7). In the mimic, HIS-176 never interacts with the ligand, preventing the reaction from ever happening. This lack of protonation within the ligand prevents the reaction from moving forward thus proving a faulty function within MDH2’s function.

Without the interaction with HIS-176, there is no nucleophile within the mimic structure to protonate the oxygen within MLT, the ligand. Without this protonation, there is no motivated electron movement to endorse the chemical reaction that would create oxaloacetate. The production of oxaloacetate is critical to feed the CS cycle, meaning that without the production of oxaloacetate, there is no force to punch the already thermodynamically unfavorable reaction to start. In grander terms, this prevents the progression of the Krebs cycle, preventing it from progressing and destroying its function entirely. Without the Krebs cycle, there would be a massive drop in ATP production, impaired function of the ETC, and even more chaos within the body.

![MDH2 mechanism showing His 176 acting as a general base to activate malate for hydride transfer to NAD+.](images/MechanismMDH2Only.jpeg)

Description of the data and changes
5. Annotated plots of pKa for the key amino acids

Substituting tyrosine with aspartic acid likely had a greater impact on MDH2 than initially expected. Beyond the change in side-chain length—which can alter local geometry and substrate interactions—the difference in acidity also plays a significant role in binding. A lower pKa means the side chain is more acidic and more likely to be deprotonated at physiological pH, resulting in a stronger negative charge that can disrupt native interactions. Previous work by Wojciechowski et al. reported that phosphorylation typically decreases the pKa of tyrosine, with phosphorylated tyrosine exhibiting a pKa of ~5.8 under physiological conditions. pKa values were gathered from both the original and the mimic. The data from the pKa graphs looks close to expected values, the original TYR having a relatively high pKa, and the mimic, representing our phosphorylated TYR, has a pKa of around 6 (Figure 8). When taking into consideration the size difference, with the information of pKa’s and binding, it makes the discrepancy of a carbon chain have a larger impact in the molecule. Not only is the ASP short, but it's also acidic. Being acidic in the wrong place likely altered dimerization, which means that it is more likely, as observed, to shift MDH2 as a whole. 

The unchanged pKa value of HIS-176 reinforces this interpretation. HIS-176 is a key catalytic residue, and the fact that its pKa stayed the same indicates that the immediate chemical environment of the active site did not undergo major changes. This suggests that the mimic did not significantly alter the catalytic chemistry itself. Instead, the main effects appear to involve the larger structural framework of the protein. The stable behavior of HIS-176 supports the idea that dimerization was affected rather than the catalytic mechanism. Altogether, these observations highlight that aspartic acid may not be an ideal stand-in for a modified tyrosine, since it captures the lower pKa but fails to match the size and overall chemical behavior of the phosphorylated residue.
5. Annotated plots of pKa for the key amino acids
![Graph displays the difference in pKa value from unmodified tyrosine Vs the mimic aspartic acid. Tyrosine maintains an average higher pKa at around 13, while aspartic acid's pKa is much lower at around 6.](images/PKaGraphTYRVASP.jpeg)

![Graph displays the difference in pKa value from unmodified histidine Vs the mimic histidine. Important to note, both the mimic and the unmodified have the same pKa value.](images/PKaGraphHISVHIS.jpeg)


## Comparison of the mimic and the authentic PTM

While aspartic acid does have similar charges to a phosphate group that is added to the tyrosine (also known as the post-translational model of PTM), it may not be the best representation for the tyrosine and could skew results. The main issue with using aspartic acid is its short carbon chain. Aspartic acid’s R group is only one carbon long. Tyrosine, on the other hand, has a 7 carbon chain for its R-group, and is only increased by the addition of the phosphate group in the modification. This means that aspartic acids have a negative attraction to form weak interactions if almost at a completely different plane than tyrosine. This discrepancy in distance is further showcased through the variation of weak interaction bonding. Aspartic acid forms different weak interaction bonds compared to the uncharged tyrosine while being in the same exact position.

![Depicting a measurement between the phosphate group attached to the modified TYR-229 and the negative charged portion of the ASP-229. The distance between the two negative regions is 6.52 angstroms.](images/AnnotatedAsparticAcidvPTMTyrosine.png)

Since a phosphate group is an addition of carbons to the side change, figure one also highlights in what general region we would expect the bonds to form. Unfortunately, Mol* is unable to produce weak Bonds; However, it does offer a general guide for where we expect weak bonding to occur, extremely far away from where bonding would occur for the aspartic acid. Since an aspartic acid is a decrease in R-group length by almost 9 carbons, while its intended to represent an extension of the phosphate group should occur approximately 6.52 angstroms away, it is safe to assert that aspartic acid, while having the same charge is not the best use of a mimic for this scenario (Figure 2). It is already confirmed that TYR forms different bonds from ASP, and should only be exacerbated  by the extension of the phosphate group, therefore this computational experiment may not produce the best data to describe the phosphorylation of tyrosine-229.




## Authors

Nathan McCrosson

## December 5th 2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Citation1 ![10.1101/2025.07.15.665002](https://doi.org/10.1101/2025.07.15.665002)

* Citation2 ![10.1042/EBC20230086](https://doi.org/10.1042/EBC20230086)

* Citation3 ![10.1016/B978-0-08-088504-9.00456-6](https://doi.org/10.1016/B978-0-08-088504-9.00456-6)

* Citation4 ![10.1101/2021.04.17.440272](https://doi.org/10.1101/2021.04.17.440272)

* Citation5 ![10.3389/fchem.2022.829312](https://doi.org/10.3389/fchem.2022.829312)

* Citation6 ![10.3390/ijms25168802](https://doi.org/10.3390/ijms25168802)

* Citation7 ![10.1074/jbc.M410213200](https://doi.org/10.1074/jbc.M410213200)







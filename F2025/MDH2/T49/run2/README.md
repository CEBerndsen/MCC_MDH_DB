Homo sapiens MDH2
P40926
phosphorylation of T49


Mitochondrial malate dehydrogenase (MDH2) is an important isoform of the enzyme malate dehydrogenase (MDH) to the human metabolic system, specifically playing major roles within the tricarboxylic acid (TCA) cycle and the malate-aspartate shuttle. Within the TCA cycle MDH2 is responsible for catalyzing the final step and regenerating the oxaloacetate through the oxidation of malate3. In addition to the critical role it plays in the TCA cycle, MDH2 is also the essential enzyme in the malate-aspartate shuttle (MAS). Molecules, such as NADH, use this shuttle as a means of indirectly transporting their electrons across the mitochondrial matrix1. This works by using reducing equivalents that are transferred to the mitochondria from the cytosol through a biochemical pathway.
In summary, MDH2’s ability to function efficiently as a catalyst is crucial to maintaining proper human metabolism. A key factor to this behavior can be credited to the overall structure of MDH2, which is dictated by the amino acid sequence. The structure of proteins is a direct influence on the functionality and role that it is designated to complete within specific biological processes. Post-translational modifications (PTMs) are chemical changes that occur to proteins after they have been made (source). These changes can include the addition of functional groups, such as lipids, phosphates, and sugars, that can ultimately alter protein function, interactions, and location (source). This is due to a potential conformational change in the protein that can either inactive or activate the enzyme. 


1. image of the unmodified and modification site
![Interactions of amino acids with the site in the PTM (A0,mimic (B) and unmodified state (C).](images/modificationsites.png)


In order to visualize the molecular dynamics of the PTM, the mimic model was stimulated in its place to simulate how it would behave in comparison to the unmodified model (Figure 5). 
The Root Mean Square Fluctuation (RMSF) plots are used to measure the displacement of residues from its original position. This shows the flexibility of the protein, specifically around important areas, such as the binding pocket in MDH2 (located in yellow box). Overall, the flexibility of the protein did change, with some of the flexible regions in the unmodified model becoming more rigid. However, this was leveled out by an increase in flexibility in previously rigid regions and helped to restabilize the overall structure of the protein. Within the binding pocket there were no major fluctuations in the flexibility profile. 
The PKA of the unmodified and mimic models were compared at the ARG-176 residue to determine if there was an electrostatic effect taking place within the binding pocket (Figure 7). 

The mimic having a lower pKa is indicative of a slight destabilization in the ARG-176 residue. This is due to the addition of a negatively charged side chain to the mimic strand, which replicates the electrostatic effect that phosphorylation would cause. The positively charged ARG-176 is repelling against the newly introduced negative charge, ultimately lowering the pH slightly. 

1. Image of aligned PDB files (no solvent)
![Superimposed model of MDH2 (magenta), phosphor T49 (orange), and T49D (purple).](images/aligned_modelFR.png)

2. Image of the site with the aligned PDB files (no solvent)
![Superimposed model of modification site T49.](images/modified_site_aligned.png)

3. Annotated RMSF plot showing differences between the simulations
![RMSF vs Residue unmodified (A) and mimic (B) models](images/RMSF.png)

4. Annotated plots of pKa for the key amino acids
![pKa changes in ARG-176 in unmodified (blue) and mimic (orange)](images/PKA.png)

5. If needed, show ligand bound images and how modification affects substrate binding
![Docked ligands, malate (A) and sodium oxaloacetate (B) interacting within the binding pocket (black box)](images/ligands.png)

Prankweb was used to determine potential ligand-binding sites and how potential ligands would interact within these sites. In project three, it was determined the best binding pocket for MDH2 was determined and contained the residues that were essential for the mechanism of conversion of S-malate to oxaloacetate (source). From Prankweb it was determined that the best binding pocket was the same as the one determined in the unmodified model of MDH2 and contained the same key residues;  HIS-200, ARG-176, and SER-246. Prankweb was also used to dock malate and sodium oxaloacetate (the most important ligands determined in project three) to determine if the interactions within the binding site remained the same (figure 4). 

The importance in the function and efficiency of MDH2 is indisputable. It is key to the regulation of human metabolism and without its proper function humans would be unable to continue their biological processes. The function of this protein, like any protein, can be affected by numerous factors including pH, post-translational modifications, and chemical agents. However, the severity of these effects can be muted spending on where the change is located. In this PTM specifically on T49 there was little overall change to the structure and function of MDH2. This was indicated by the lack of fluctuation on the RMSF plot within the binding site, miniscule PKA difference, and similar weak interactions formed in the modification site that overall stabilized the protein. 


https://colab.research.google.com/drive/1vKxP4MJhdIODzScluSeU73 

MIMIC
Modified outputs
OG


## Authors

Mackenzie Woodward

## Deposition Date

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Citation1 ![10.1002](10.1002/jimd.12402)

* Citation2 ![10.1016](10.1016/j.ymgmr.2022.100931)

* Citation3 ![10.1263](10.1263/jbb.99.541)

* Citation4 ![10.1002](10.1002/mco2.261)


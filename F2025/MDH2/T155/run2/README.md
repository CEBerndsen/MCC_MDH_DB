# Human Malate Dehydrogenase 2
# P49026
# Phosphorylation of T155


## Description

MDH2, located in the mitochondrial matrix, catalyzes the conversion of malate to oxaloacetate while producing NADH, the essential electron donor for Complex I of the electron transport chain. By providing both oxaloacetate to the citric acid cycle and NADH to fuel oxidative phosphorylation, MDH2 directly controls mitochondrial ATP production and overall metabolic flux. Protein modifications can substantially alter enzyme structure, function, and metabolic roles. This project examined how a sequence variant designed to mimic the T155 post-translational modification in MDH2 compares to the phosphorylated form of the protein, using multiple structural and functional databases, including IntelliFold, PubChem, a Google NMA Colab, Mol*, and UniProt to evaluate similarities and differences in predicted structure, dynamics, and metabolic impact.


1. image of the unmodified site
![Unmodified T155 site](Images/unmodified_site.png)

2. image of modification site
![Modified T155 site](Images/modification_site.png)


## Effect of the sequence variant and PTM on MDH dynamics

Part 3 from the Project 4 report

1. Image of aligned PDB files (no solvent)
![Alignment of MDH2, MDH2 with Asp179 (orange), and PTO179 (magenta)](Images/aligned_PDB.png)

2. Image of the site with the aligned PDB files (no solvent)
![Modification site alignment within MDH2](Images/site_PDB.png)

3. Annotated RMSF plot showing differences between the simulations
![RMSF plot for mimic variant](Images/RMSF_mimic.png)
![RMSF plot for unmodified](Images/RMSF_unmodified.png)

4. Annotated plots of pKa for the key amino acids
![pKa plot](Images/pKa_plot.png)

5. How modification affects substrate binding

Although the T155 modification causes small shifts in the pKa values of nearby residues, these changes occur without altering the overall architecture or geometry of the active site. The binding residues maintain their spatial arrangement, and the global fold of MDH2 remains intact, indicating that the substrate-binding pocket is structurally preserved. Because the affected residues only experience modest changes in protonation states near physiological pH, their ability to position and stabilize the substrate is not expected to be compromised. Together, these observations suggest that the modification fine-tunes local chemistry rather than disrupting substrate binding. 


## Description of the data and changes
The data demonstrate how substituting Thr169 with Asp169, as well as introducing the phosphorylated TPO169 modification, alters the structural and functional landscape of MDH2. These changes disrupt several weak intramolecular interactions, including those within the active site and key substrate-binding regions, ultimately influencing residue flexibility and overall molecular dynamics. Although the T155 modifications produce small, localized changes in MDH2, the overall structure remains essentially intact, as supported by low RMSD and RMSF values and only minor shifts in predicted pKa profiles. 


## Comparison of the mimic and the authentic PTM
Comparing the Asp169 mimic to the unmodified Thr169 variant revealed how the substitution impacts MDH2 structure and function. Both models retained nearly identical quaternary structures, a finding supported by their low RMSD value. However, the mimic lost a key His70 weak interaction on the active-site loop, resulting in increased flexibility across residues ~150–180 and slightly elevated, more variable pKa values in that region. Together, these differences indicate that the mimic may destabilize loop motion and disrupt precise substrate and cofactor alignment, potentially lowering catalytic efficiency even though the overall fold remains unchanged.


Part 4 from the Project 4 report outline


### Colab notebook links

[Docking Converter]: <https://colab.research.google.com/drive/1xqIwN2SHzSyrNmJQuGu7kJqv0VSHR_4J?usp=sharing>

[NMA Dynamics Simulation]: <https://colab.research.google.com/drive/14e1Do7jaArO9_hCzMu5tSMgNbauB_i8D?usp=sharing>

Provide file names of completed colab notebooks

\*File1: Copy_of_Docking_converter.ipynb

\*File2: Copy_of_NMA_MDanalysis.ipynb


## Authors

Hanna Q. van Genderen

## Deposition Date
December 5, 2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Citation1 [10.1038](https://doi.org/10.1038/onc.2017.36)

* Citation2 [10.1073](https://doi.org/10.1073/pnas.1718910115)

* Citation3 [10.1093](https://doi.org/10.1093/molbev/msac186)

* Citation4 [10.1093](https://doi.org/10.1093/nar/gkab1061 )

* Citation5 [10.1038](https://doi.org/10.1038/s41586-021-03828-1)

* Citation6 [IntelliFold](https://server.intfold.com/)

* Citation7 [PubChem](https://pubchem.ncbi.nlm.nih.gov/)

* Citation8 [Google Colab](https://colab.research.google.com/drive/1vKxP4MJhdIODzScluSeU73)

* Citation9 [Mol*](https://molstar.org/viewer/)

* Citation10 [UniProt](https://www.uniprot.org/)
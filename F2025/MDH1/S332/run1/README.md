# human MDH1
# P40925
# S351


## Description
 Malate dehydrogenase 1 (MDH1) is a cytosolic enzyme that catalyzes the reversible conversion of malate to oxaloacetate using NAD⁺/NADH, forming part of the malate–aspartate shuttle essential for maintaining glycolytic flux and cellular redox balance. Structurally, MDH1 is a homodimer with a Rossmann-fold and conserved catalytic residues, adapted for cytosolic conditions. Its activity is regulated by substrate levels, redox state, and post-translational modifications such as phosphorylation and acetylation, which can alter catalytic efficiency and structural flexibility. Disruption of MDH1 function impacts energy metabolism and has been linked to cancer, oxidative stress, and metabolic disease.

1. image of the unmodified site
![Alignment of MDH1, MDH1 with phosphorylation of S332, and S332D.](images/MDH1 Mimic PTM.png)

2. image of modification site
![Alignment of MDH1, MDH1 with phosphorylation of S332, and S332D at the modification site (S332).](images/Modification_site.png)


## Effect of the sequence variant and PTM on MDH dynamics
The PTM at Ser332 introduces a phosphate group (SEP332) that forms two hydrogen bonds—one with Glu329 and one with Phe328—creating a strong interaction network that stabilizes the local loop and influences adjacent residues. This added negative charge and bonding pattern enhance structural flexibility and regulatory control near the active site. In contrast, the mimic variant (Asp332) approximates the charge but cannot replicate the phosphate’s geometry or multiple bonds, resulting in fewer stabilizing interactions and altered packing. Functionally, this makes the mimic more rigid overall (as seen in lower RMSF) and less protonation-active (lower pKa at His187), reducing catalytic adaptability compared to the PTM-modified protein.



1. Image of aligned PDB files 
![Alignment of PTM (Ser332 to Sep322) and a mimic variant (S332D). A RMSD score of 0.25. Mimic is purple and pink and PTM is orange and green](images/PTM and Mimic.png)

2. Image of the site with the aligned PDB files
![Alignment of PTM (Sep332) and Mimic (Asp332), PTM has more bonds(red dotted line) one with both Glu 329 and Phe 328. While mimic has only one bond (blue line) with just Phe 328.](images/PTM and Mimic Mod site.png)

3. Annotated RMSF plot showing differences between the simulations
![RMSF of Ca atoms for Mimic (A) and MDH1 (B). The mimic shows overall lower RMSF values than Unmodified, indicating great rigidity. Unmodified has higher and frequent peaks, showing increased flexibilty.](images/RMSF graph.png)

4. Annotated plots of pKa for the key amino acids
![pKa values of Mimic and unmodified MDH1 at the active site, His 187.](images/Pka_graph.png)

5. If needed, show ligand bound images and how modification affects substrate binding

## Description of the data and changes
The graph shows the mean pKa values of Mimic and Unmodified at His187 over time, revealing a clear oscillatory pattern for both conditions. Throughout most of the timeline, Unmodified consistently exhibits slightly higher pKa values than Mimic, suggesting a systematic difference between the two. Mimic demonstrates a gradual downward trend, while Unmodified remains relatively stable until a sharp decline occurs near the end of the observation period. Early in the timeline, Mimic starts with unusually low pKa values, and later, Unmodified experiences a significant drop, reversing the typical relationship. These patterns indicate periodic fluctuations likely driven by experimental or structural factors, with notable anomalies at the beginning and end of the dataset.

Panel A (Mimic) and Panel B (Unmodified) display RMSF values across residue positions, highlighting regions of structural flexibility. Both profiles show similar oscillatory patterns with multiple peaks, indicating common areas of higher mobility. Unmodified generally exhibits slightly higher RMSF peaks than Mimic, particularly around residue 200, suggesting greater flexibility in certain regions. Mimic maintains a more stable baseline with fewer extreme fluctuations, while Unmodified shows more pronounced spikes. Overall, both conditions share comparable fluctuation trends, but Unmodified appears marginally more dynamic in key segments.

## Comparison of the mimic and the authentic PTM
The authentic PTM at Ser332 (phosphorylation) introduces a strong negative charge and forms two hydrogen bonds with Glu329 and Phe328, creating a more complex interaction network than the mimic (Asp332), which forms only one bond. This additional bonding stabilizes the loop region and influences the positioning of nearby residues, increasing local rigidity while preserving electrostatic flexibility essential for catalytic function. Phosphorylation acts as a regulatory switch, enabling controlled flexibility for active-site rearrangements and substrate access. In contrast, the mimic replicates some electrostatic effects but lacks the phosphate group’s geometry and multi-directional bonding, resulting in fewer stabilizing interactions and altered packing. These differences, along with the mimic’s lower RMSF and pKa values, suggest a shift toward a more rigid, less adaptable environment, making the mimic suitable for studying stability but less accurate for simulating regulatory flexibility and catalytic switching.
![Alignment of PTM (Sep332) and Mimic (Asp332), PTM has more bonds(red dotted line) one with both Glu 329 and Phe 328. While mimic has only one bond (blue line) with just Phe 328.](images/PTM and Mimic Mod site.png)







## Authors

Contributors names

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

* Citation1 ![DOI](DOI link)

* Citation2 ![DOI](DOI link)

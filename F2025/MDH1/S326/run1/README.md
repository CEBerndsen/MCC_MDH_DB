# Cytoplasmic MDH1
# Uniprot number:P40925
# Variation: Phosphorylation of S345 (canonical S326)


## Description

# Human malate dehydrogenase 1 (hMDH1) is an enzyme found in the cytosol of our cells. It helps turn malate into oxaloacetate and back again, using the NAD⁺/NADH pair. This reaction is important for moving electrons between the cytosol and mitochondria and for keeping the cell’s energy and redox balance normal. hMDH1 works as a dimer, meaning two identical protein chains come together to form the active enzyme. The amino acid I am studying is Serine 345 (S345) in the C-terminal region of hMDH1, within the sequence ELTEEKESAFEFLSS. This part of the protein is on the surface and is thought to help the enzyme interact with other proteins, rather than taking part directly in catalysis. Large proteomics studies suggest that S345 can be phosphorylated, meaning a phosphate group is attached to this serine. To explore what this might do, I made two models: one where S345 is phosphorylated (pS345) and one mimic where S345 is changed to aspartate (S345D), which adds a negative charge similar to a phosphate. Comparing the unmodified enzyme, the phosphorylated version, and the S345D mimic lets us see how adding negative charge at this site changes local interactions, the shape and motion of the C-terminal tail, and possibly how hMDH1 interacts with other proteins and fits into larger metabolic pathways.

1. image of the unmodified site
![This image shows the local three-dimensional structure surrounding Serine 326 (S326) in the unmodified MDH1 protein. The protein backbone is rendered as a green cartoon, and surrounding side chains are displayed in ball-and-stick form (carbon: green, nitrogen: blue, oxygen: red). S326 sits within an α-helical region and participates in several stabilizing hydrogen-bond interactions with nearby residues, illustrated by dashed blue lines. These interactions help maintain the native geometry and stability of the active-site environment. This unmodified structure serves as the reference for comparing structural, dynamic, and chemical changes introduced by the modified and mimic variants.](images/MDH1-unmodified_site.png)

2. image of modification site
![This image shows the structural environment of modified Serine 326 (S326) in MDH1. The introduced modification (yellow/orange atoms) creates a bulkier, more polar side chain compared to the native serine. This alters the local hydrogen-bonding network (dashed blue lines) and introduces new steric interactions with nearby residues. These structural changes help explain differences in dynamics and pKa behavior relative to the unmodified site.](images/MDH1-modified_site.png)


## Effect of the sequence variant and PTM on MDH dynamics

The sequence variant and its post-translational modification (PTM) alter MDH dynamics by changing the local flexibility and electrostatic environment around residue S326, a position located near the active site and key hydrogen-bonding networks. In the unmodified model, S326 forms stable interactions that help maintain the local secondary structure and support a tightly organized active-site environment. After modification, the substituted residue disrupts these stabilizing interactions, introducing increased steric bulk and altered charge distribution. These changes shift local RMSF values and modify the predicted pKa of nearby catalytic and substrate-binding residues, indicating altered conformational sampling across the trajectory. Overall, the variant + PTM combination reduces structural stability around S326 and perturbs the dynamic behavior of neighboring residues, which may influence substrate positioning, catalytic efficiency, or ligand-binding properties in MDH.

Part 3 from the Project 4 report

1. Image of aligned PDB files 
![Image of the modified MDH1 structure superposed with the unmodified model to highlight local structural differences around residue 326. The pink residue represents the phosphorylated Ser326 (SEP326), shown in ball-and-stick to emphasize the added phosphate group and its altered orientation relative to the unmodified serine.](images/modified_site_suuperposed.png)


2. Annotated RMSF plot showing differences between the simulations
![This image shows the RMSF plots for the unmodified MDH model (left) and the S326 mimic variant (right). At residue S326, both models stay around ~1.8–2.0 Å, meaning this site is fairly stable in each version. The biggest movement happens at residues ~100 (~4.5 Å), ~375–400 (~4.5 Å), and ~650–680 (~4.0 Å) in both plots, but the mimic has slightly lower peaks in some areas and slightly higher motion in a few nearby loops. Overall, the mimic changes the flexibility pattern just a little, without affecting the main movement trends of the protein.](image/RMSF_compared.png)

4. Annotated plots of pKa for the key amino acids

![This image shows plots generated from pKa values calculated in Google Colab for both the unmodified enzyme (left) and the mimic variant (right). These graphs illustrate how the substitution influences residue ionization behavior, with noticeable shifts in pKa trends and an overall increase in several residues for the mimic model.]



## Comparison of the mimic and the authentic PTM

The real phosphorylation at S326 adds a bigger, highly charged group, which causes noticeable shifts in how that part of the protein is shaped and how it interacts with nearby residues. The mimic version (D326) has a smaller, single-charged group, so it only captures some of the effects of the real modification. Because of this, the mimic shows the same general direction of change but doesn’t fully match the movement or structural impact seen in the authentic PTM.


## Authors
Addison Leigh

## Deposition Date
12/6/2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Citation1 ![10.1002/pro.5560031027](https://doi.org/10.1002/pro.5560031027)

* Citation2 ![10.1042/EBC20230079](https://doi.org/10.1042/EBC20230079)

* Citation3 ![10.1016/j.bpj.2017.12.021](https://doi.org/10.1016/j.bpj.2017.12.021)

* Citation4 ![10.1038/s41467-024-46794-8](https://doi.org/10.1038/s41467-024-46794-8)

* Citation5 ![10.1007/s11274-018-2530-8](https://doi.org/10.1007/s11274-018-2530-8)



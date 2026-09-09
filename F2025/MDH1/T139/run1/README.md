# Human and MDH1
# Uniprot ID: P40925
# Variation: hosphorylation of T139 (pT138 in structure)


## Description

# Producing authentically modified proteins is extremely difficult. This report aims to use an amino acid substitution to mimic a modified variant and predict the effects of a specific post-translational modification (PTM). This report will discuss two modifications to Threonine at residue site 139 in human MDH1 (hMDH1) and predict the effects of amino acid substitution and post-translational phosphorylation on the structure, function, and broader role in metabolism of hMDH1.  

Malate Dehydrogenase (MDH) is a nucleotide-binding protein, more specifically they are classified as nicotinamide adenine dinucleotide (NAD) dependent dehydrogenases or oxidoreductases(1). Oxidorectuctases preform redox reactions, catalyzing the oxidation of one molecule and the reduction of another(2). Malate dehydrogenase 1 in humans is found in the cytosol of the cell and serves a crucial role in the malate aspartate shuttle, facilitate the transfer of substrates into the mitochondria through catalytic conversion reactions(3). In humans, cytoplasmic malate dehydrogenase (MDH1) functions as a catalyst for the reduction of oxaloacetate, an aromatic alpha-keto acid, to s-malate in the presence of NADH(4) Conservation of the structure and function of key sites in hMDH1 is essential for human cells to perform glycolysis, a metabolic pathway and anaerobic energy source, effectively. Glycolysis is an important pathway in metabolism and without efficient and effective performance, cells and, consequently, larger organisms will lack the energy necessary to function. Modifications to the enzymes involved in the glycolysis pathway can have potentially negative impacts that hinder, or in extreme cases to prevent glycolysis from happening. As a result, it is imperative to understand how amino acid substitutions and PTMs can impact MDH1 and the broader impact that can have on humans. 

Previous research has not investigated the role that threonine phosphorylation at residue site 139 plays in metabolic pathways. Threonine 139 (T139) is located on alpha 5 helix (α5) in hMDH1. The α5 helix and T139 in the modeled structure are positioned very far away from the dimer interface relative to the other residues in the model. Uniprot lists a number of substrate binding sites in hMDH1, the closest of which being the NAD+ binding site at residues 129-131. This NAD+ binding site is also the location of substrate binding site ASN131. The NAD+ binding site at residues 129-131 and ASN131 substrate binding site are on the β5- α5 loop which is directly adjacent to the α5 helix and T139 residue. The active site of hMDH1 is located on residue H187, the modification site is located in the same general area as the active site however they’re relatively far from each other.

1. image of the unmodified site
![Unmodified site of residue Threonine 138 highlighting hydrogen bond interaction between the side chain of T138 with the backbone of T134](images/Unmodified_Site.png)

2. image of modification site
![Post-translational modification site of residue Phosphothreonine 139 (TPO139) highlighting side chain to side chain hydrophobic contact interaction between TPO139 to VAL106 and side chain to side chain hydrogen bond interaction between TPO139 and LYS142](images/Modification_Site.png)

3. image of mimic variant site
![Mimic variant modification site of residue Aspartic acid 139 (ASP139) highlighting the side chain to backbone weak hydrogen bond interaction between residue ASP139 and VAL106 and side chain to side change hydrogen bond interaction between ASP139 and SER143](images/Mimic_Variant.png)


## Effect of the sequence variant and PTM on MDH dynamics

The effects of the modification on amino acids involved in substrate binding or around the active site are not clear. The modification does not have any direct interaction with any of the substrate binding sites or active sites. However, the positional change to substrate binding site ARG92 seen in the mimic and PTM models previously described could be indirectly impacting the rest of the protein. While no new interactions appear at any of the key sites, there could be small changes in how those key sites interact with eachother given the spatial change that was observed after the modification. 

The modification at residue 139 shows very little evidence that the broader metabolic pathway, Glycolysis, would be strongly impacted by the modification. While there may be a change in the substrate binding affinity at ARG92, this value is difficult to quantify, and I do not have reason to believe that this modification would inhibit oxaloacetate’s ability to bind all together. However, based on research conducted on ARG92 as a substrate binding site, and the change in position of ARG92 from the modification this could impact on β4-α4’s ability to act as an effective “cap” over the cofactor. There is evidence that any positional change to ARG92 will impact the rest of the reaction because the essential h-bonds on the universally conserved residues that include ARG92 are no longer in the precise position to hold the side of the nicotinamide base(1). However, more research is needed to make this conclusive claim about the impacts of the modification. 


The pKa values were also provided from the google collab and are shown in Table 2; however, the key sites had very little change in their values. After analyzing the possible effects of the change in pKa for key sites, there were no key sites where the change in pKa would have impacted the residues in a considerable way. 

1. Image of aligned PDB files (no solvent)
![Complete view of the superimposed Unmodified (grey), Mimic Variant (blue), and PTM Modified (red) Alpha chains.](images/Aligned_PDB.png)

2. Image of the site with the aligned PDB files (no solvent)
![Focused view of the superimposed Unmodified (purple), Mimic Variant (red), and PTM Modified variant models on the modification site of residue 139.](images/Aligned_Site.png)

3. Annotated RMSF plot showing differences between the simulations
![Table of Root mean square fluctuation (RMSF) values for key substrate and cofactor binding residues and the active‑site His187 in unmodified hMDH1 and the T139D mimic variant. RMSF values were obtained from molecular dynamics simulations of the mimic variant and compared to the unmodified model, highlighting changes in flexibility at NAD⁺ binding sites and universally conserved substrate binding residues ARG92 and ARG98.](images/RMSF_plot.png)

4. Annotated plots of pKa for the key amino acids
![Predicted pKa values for selected binding‑site residues and the catalytic proton acceptor His187 in unmodified hMDH1 and the T139D mimic variant. The small differences in pKa show that the T139D substitution has minimal predicted impact on the ionization states of these key residues under physiological conditions.](images/pKa_plot.png)

Google collab was run on the mimic variant to collect data on the molecular dynamics (MD) of hMDH1 and the RMSF and pKa data provided from the collab was compared to the data collected from Project 2. The data collected from the MD experiments showed changes in the RMSF values in some key sites between the unmodified and the mimic variant. When comparing the data seen in Table 1, most RMSF values had very little change, however, some previously mentioned claims were supported. The NAD+ binding site on residue 105 had a relatively large change that showed an increase in rgidity compared to many other key sites. The rigidity increase as evidenced by the 0.607 drop in RMSF value from the unmodified (2.787) to the mimic (2.180) could be an effect from the interaction change the occured at residue 106 in the modification. While this isn’t a significant change that would be absolutely devastating, it provides evidence of the change caused by the modification. Another relevant change can be seen at residue ARG92, the residue had an increase in flexibility of 0.278 from the unmodified (2.661) to the mimic (2.939), which was one of the largest relative increases in any key site. Once again this change isn’t very significant as a stand-alone value, however, given prior research on the precise position of h-bond in universally conserved residues, like ARG92, and the impact any change might have on its ability to function, this small change may have a larger impact with more research. Conversely, the substrate binding sight of another universally conserved residue, ARG98, had the largest change in RMSF value out of any key sight. The substrate binding sight ARG98 became more rigid and the RMSF value dropped by 0.782 from the unmodified (3.794) to mimic (3.011). However, just like ARG92 it is difficult to assess exactly what this means for the function of ARG98. That being said, no prior research has been described on post-translational phosphorylation at the modification site.


## Comparison of the mimic and the authentic PTM

When analyzing the mimic variant to the PTM modified models, there are very few visual differences between them as visualized in Figure 3. While the two models are not identical, there are a few slight differences between the two structures, particularly at the β4-α4 loop. While the amino acid substitution of threonine to aspartic acid provides a solid alternative to phosphthreonine and is useful in predicting the impacts of a post-translational phosphorylation at residue 139, the differences in geometry, size, and slight differences in interactions may impact certain results. However, given how difficult creating an authentically modified protein is, using mimic variants like ASP139 gives biochemists a good alternative that is still useful in determining how PTM may affect enzyme structure and interactions. However, without a modified protein to determine PTM impacts on function, and impact on broader metabolic pathways, claims cannot be confidently made and are limited to predictions. Overall, the mimic model is an accurate way to predict the effects of post-transistional phosphorylation on structure as it’s a close match to the modified structure.

1. Image of superimposed mimic and PTM models
![Superimposed structures of the T139D mimic variant (pink) and the phosphothreonine (TPO139) PTM model (blue), highlighting the side chains of ASP139 (red) and TPO139 (green). The close overlap of these side chains and surrounding backbone atoms illustrates how similar the local environment of the mimic is to the PTM, supporting the use of the T139D substitution as a structural proxy for phosphorylation at residue 139.](images/MimicxPTM.png)

### Colab notebook links

Colab_1

Colab_2


## Authors

Antonio Saggese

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

* (1) McCue, W. M.; Finzel, B. C. Structural Characterization of the Human Cytosolic Malate Dehydrogenase I. ACS Omega2021, 7 (1), 207–214. https://doi.org/10.1021/acsomega.1c04385.

* (2) Sellés Vidal, L.; Kelly, C. L.; Mordaka, P. M.; Heap, J. T. Review of NAD(P)H-Dependent Oxidoreductases: Properties, Engineering and Application. Biochimica et Biophysica Acta (BBA) - Proteins and Proteomics 2018, 1866 (2), 327–347. https://doi.org/10.1016/j.bbapap.2017.11. 005.

* (3) Minárik, P.; Tomásková, N.; Kollárová, M.; Antalík, M. Malate Dehydrogenases--Structure and Function. General Physiology and Biophysics 2002, 21 (3), 257–265.

* (4) UniProt. Uniprot.org. https://www.uniprot.org/uniprotkb/P40925/entry.

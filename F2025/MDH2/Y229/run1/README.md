# Human MDH2
# Uniprot ID: P40926
# Variation: Phosphorylation of Y229 (253)


## Description

# Phosphorylation of tyrosine 229 in human mitochondrial MDH2 was identified in proteomic surveys as a potential regulatory post-translational modification. Although the residue lies within an α-helical region central to the dimer interface, no experimental studies have characterized the structural or metabolic consequences of modification at this position. The site is not conserved in the cytosolic isoform MDH1 and has not been functionally linked to any defined regulatory pathway in mitochondrial metabolism.

1. image of the unmodified site
![Mol* visualization of IntelliFold for unmodified MDH2, TYR229](Images/OriginalWeakInteractions.png)

2. image of modification site
![Mol* visualization of IntelliFold for modification, phosphylation of TYR229](Images/ModifiedWeakInteractions.png)


## Effect of the sequence variant and PTM on MDH dynamics

1. Image of PTM and original aligned PDB files (no solvent)
![IntelliFold Alignment of original unmodified and modified MDH2 dimer with PTM phosphorylation of Tyrosine 229 with location residue of focus circled in red.](Images/ModifiedVOriginalAlignment.png)

2. Image of PTM and original site with the aligned PDB files
![Residue alignment close view. Green/orange chain and residue Y229 is that of the original MDH2. Pink/purple chain and residue Y229 with yellow PTM phosphorylation is that of the modified molecule. Dotted blue lines represent hydrogen bonds.](Images/ModifiedVOriginalWeakInteractions.png)
 
	Figure 2 shows the Mol* alignment of the unmodified MDH2 processed in previous projects and the PTM modified enzyme created in IntelliFold. The Mol* alignment shows no deviation in the folding and position of each chain between the two models. Though there are no visual impacts on folding and general domain of each residue in the modified MDH2, the modification introduces a negatively charged phosphate group, which alters the local electrostatic environment and disrupts the hydrogen bond that the unmodified tyrosine forms with GLU48, without causing significant changes to the overall protein structure. This modification increases the hydrophilicity of the residue, making it less likely to participate in hydrophobic interactions and more likely to interact with water, thereby enhancing local solubility and potentially changing how the region interfaces with other protein surfaces or membranes. The exposed phosphate group can also serve as a recognition motif for protein-protein interactions and may disrupt or enable new salt bridges or long-range cation-π interactions, affecting how the modified MDH2 interacts with ligands or other macromolecules. Thus, while the global fold remains stable, phosphorylation at TYR229 alters local electrostatics, hydrogen bonding, hydrophobicity, and intermolecular recognition, potentially influencing MDH2's functional interactions and catalytic capabilities.

3. Image of variant and original aligned PDB files (no solvent)
![IntelliFold alignment of original MDH2 and mimic variant dimers. Location of residues of interest circled in pink.](Images/MimicVOriginalAlignment.png)

4. Image of the variant and original site with the aligned PDB files (no solvent)
![residue alignment close view. Pink/purple chain and residue Y229 represent that of MDH2. Green/orange chain and residue D229 represent that of the mimic variant. Dotted blue lines represent hydrogen bonds.](Images/MimicVOriginalWeakInteractions.png)

5. Annotated RMSF plot showing differences between the simulations
![Figure 4](Images/RMSFGraphComparison.png)

6. Annotated plots of pKa for the key amino acids
![Figure 5](Images/pKaGraphMimicVOriginal.png)

	In order to better understand the impacts of the amino acid variation on MDH2’s structure, the first Google Colab was used to run RMSF and pKa analyses. Figure 4 RMSF analysis indicates that phosphorylation at residue 229 increases overall flexibility in the MDH2 mimic relative to the unmodified enzyme, while largely preserving the location of the most stable regions. In the unmodified MDH2, the highest RMSF values occur near the Cα atoms of residues 195 and 310, consistent with flexible loop or coil regions flanking a rigid, stable active site. In the mimic variant, the largest RMSF peaks shift slightly to residues around 200 and 305, and the amplitudes of these peaks are slightly higher, indicating greater local structural mobility and a generally less stable backbone. Because the most flexible residues in both proteins cluster around similar positions, the active-site architecture appears broadly conserved, but the higher RMSF in the mimic variant implies a less rigid and potentially less catalytically compatible active site compared with the original molecule as a result of modification. Figure 5 shows the pKa of active site residue 176 (identified in project 2) for both mimic variant and unmodified MDH2. The calculated pKa values for the mimic variant are only modestly lower than those of unmodified MDH2, indicating that its intrinsic acid–base character is largely preserved. However, the mimic exhibits steeper, more pronounced decreases in pKa over the simulation, consistent with greater fluctuations in the local microenvironment that modulate the residue’s protonation state and its capacity to accept or donate a proton. In contrast, the unmodified MDH2 displays comparatively flatter pKa traces at residue 176, suggesting a more stable and less dynamically perturbed active-site environment over time. Together, the elevated RMSF values and more fluctuating pKa profile at residue 176 in the mimic variant indicate a more dynamic and less optimally organized active site environment in the mimic, consistent with a less favorable configuration for efficient catalysis compared with the more rigid and electrostatically stable active site of unmodified MDH2. 

7. Image of PLIP docking predictions for mimic variant and unmodified models
![Figure 7](Images/MimicVOriginalPLIPModels.png)

8. Image of PrankWeb docking predictions for mimic variant and unmodified models
![Figure 8](Images/MimicVOriginalMalateBinding.png)

	After comparing the mimic variant to the unmodified enzyme, the final stage of the project focused on assessing how this modification impacts enzymatic function. PrankWeb was employed to identify likely binding pockets for the (S)-malate ligand. Mol* ligand alignment of this data revealed that, although the mimic and original enzymes share overlapping pocket locations, phosphorylation of TYR229 in the mimic produces a marked shift in the positioning and interaction of the ligand. This leads to distinctly different non-covalent interaction profiles between the two enzyme models, as shown in Figures 7 and 8. These figures together demonstrate through two perspectives how phosphorylation alters ligand binding patterns, resulting in entirely different non-covalent interactions between mimic and unmodified. Despite tyrosine’s change to a negatively charged side group, the mimic still allows for (S)-malate substrate docking but it excludes the terminal carboxylate group necessary for NAD+ interaction. This disruption of the catalytic site blocks MDH2’s normal role in producing oxaloacetate and reducing NAD+ to NADH. 

	It is highly probable that the entire MDH2-mediated metabolic pathway will be strongly inhibited, due to the mimic variant restricting key reactant access to the active site. This effect can be definitively attributed to the single amino acid change (modeling the phosphorylation of TYR229) as this was the only variable introduced. Given that the mimic variant accurately models post-translational phosphorylation at TYR229, it follows that such a modification would significantly impair MDH2’s catalytic activity, thereby halting essential energy metabolism pathways, specifically the Krebs cycle and malate-aspartate shuttle. The consequences of MDH2 inhibition are severe as cellular energy production is dramatically reduced, especially in tissues with high energy demands. The effects of an MDH2 deficiency, such as one caused by this nature of post translational modification, can be predicted in human cases of bi-allelic MDH2 deficiency. Cases of individuals lacking functional MDH2 have resulted in catastrophic outcomes such as developmental encephalopathy, hypotonia, psychomotor delay, refractory epilepsy, and markedly elevated lactate in blood and cerebrospinal fluid. Additionally, impaired MDH2 function is associated with increased risk of tumor formation, including paraganglioma, a rare neuroendocrine tumor that arises from paraganglia, small collections of cells originating from embryonic nervous tissue and typically found near major blood vessels and nerves throughout the body. 



## Comparison of the mimic and the authentic PTM

8. Image of variant and PTM aligned PDB files
![Figure 6](Images/ModifiedVMimicAlignment.png)

	Structural comparison of the phosphorylation modification (PTR on Y229) and the mimic variant (Y229D) reveals several key site-specific differences that influence both structure and function. While the overall tertiary structure of the dimer remains nearly unchanged, superposition in Mol* demonstrates imperfect chain alignment of the homodimers, indicating increased conformational asymmetry possibly linked to elevated flexibility in loop regions in the mimic, as corroborated by previously observed RMSF data. At the site of interest, the mimic variant introduces a negatively charged aspartate at position 229, which forms a hydrogen bond with ASN22. In contrast, the phosphorylated tyrosine modification does not establish said bond, likely due to the substantial difference in side chain size and reach. The terminal atoms of each model are estimated to be around 6.5 Å apart, where most non-covalent interactions occur at around 2-5 Å apart. ​This discrepancy in hydrogen bonding and local contacts implies that, while the mimic reasonably approximates the global structural context of phosphorylation, it diverges at the atomic level, particularly in side chain interactions and interface geometry. The altered hydrogen bonding pattern and the noted increase in structural flexibility may result in subtle but functionally consequential changes to active site architecture or dimer stability. In whole, although the Y229D mimic offers a viable practical experimental model for studying the effects of phosphorylation at this site, it does not fully recapitulate the spatial and interaction environment generated by authentic post-translational modification.



### Colab notebook links

[Colab 1 notebook for mimic variant pKa and RMSF](https://colab.research.google.com/drive/1kbwQ-O7lQwVV6g7l0dA_4KITjo2umO6U?usp=sharing)

[Colab 2 notebook for mimic variant docking conversion](https://colab.research.google.com/drive/1pTmJenfEZFkh4SKkuLp6duCO_5Lv8YHR?usp=sharing)



## Authors

Kira Kang

## Deposition Date

12/5/2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* [Berndsen, C., & Bell, J. (2024). The structural biology and dynamics of malate 
dehydrogenases. Essays in Biochemistry, 68(2).](https://doi.org/10.1042/ebc20230082)

* [Turner, S.; Sakamoto, T.; Hálová, M.; Imran, M.; Olsson, T.; Broceta, A. An Update on Paraganglioma: Genetics, Diagnosis, and Management. Metabolites 2017, 7 (2), 17.](https://doi.org/10.3390/metabo7020017)

* [Minárik, P.; Tomásková, N.; Kollárová, M.; Antalík, M. Malate Dehydrogenases—Structure and Function. In Enzyme Catalysis and Regulation; Elsevier, 2011; pp 61–99.](https://doi.org/10.1016/B978-012374947-5.00011-0)

* [Yumi Eo, Hoai, T., & Ahn, H.-C. (2022). Structural Comparison of hMDH2 Complexed with 
Natural Substrates and Cofactors: The Importance of Phosphate Binding for Active Conformation and Catalysis. Biomolecules, 12(9), 1175–1175.](https://doi.org/10.3390/biom12091175)

* [Broeks, M. H.; Karnebeek, C. D. M.; Wanders, R. J. A.; Jans, J. J. M.; Verhoeven‐Duif, N. M. Inborn disorders of the malate aspartate shuttle. J. Inherit. Metab. Dis. 2021, 44 (4), 817–833.](https://doi.org/10.1002/jimd.12402)


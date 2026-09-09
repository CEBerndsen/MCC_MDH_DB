# Homo sapiens — Mitochondrial Malate Dehydrogenase 2 (MDH2) 
# P40926

# Post-translational modification: Thr147 → phosphothreonine (pT147) 
Mimic variant: Thr147 → Aspartate (T147D)


## Description


# Part 1 from Project 4 report outline (with citations as appropriate)

1. image of the unmodified site
![WT Thr147 site](images/WT_Thr147 unmodified.png)

2. image of modification site
![Phosphorylated Thr147](images/Modified_pThr147.png)
![T147D mimic](images/mimic_T147D.png)


## Effect of the sequence variant and PTM on MDH dynamics

Part 3 from the Project 4 report

1. Image of aligned PDB files (no solvent)
![Aligned PDB models](images/Aligned_MDHTypes.png)

2. Image of the site with the aligned PDB files (no solvent)
![MDH2 Thr147 AlignedLoop](images/Thr147_Loop_Alignment_Zoom.png)

3. Annotated RMSF plot showing differences between the simulations
![RMSF comparison of wild-type MDH2 and the T147D mimic](images/MDH2_RMSF_WT_vs_T147D.png)
The RMSF comparison shows that the wild-type MDH2 and the T147D mimic have almost identical flexibility patterns across all residues. Both models share the same major mobility peaks around residues 110–130 and 300–310, which correspond to known catalytic loop regions involved in substrate exchange and NAD⁺/NADH cycling. The close overlap of the two traces indicates that the T147D substitution does not alter global dynamics or loop flexibility. Overall, the RMSF results demonstrate that the mimic behaves dynamically like the wild-type enzyme and does not introduce new regions of instability or rigidity.

4. Annotated plots of pKa for the key amino acids
![Predicted pKa values for wild-type MDH2 and the T147D phosphomimetic variant across all sampled residues](images/MDH2_pKa_all_residues.png)
![Predicted pKa values for catalytic residues](images/MDH2_pKa_catalytic_residues.png)
The pKa plot across all sampled residues shows that wild-type MDH2 and the T147D mimic have nearly identical predicted protonation profiles. Differences between the two variants are minimal and residue-specific, with no widespread upward or downward shifts. These results indicate that the T147D substitution does not meaningfully alter electrostatics or protonation behavior across the protein surface.
The predicted pKa values for the four catalytic residues—Arg104, Arg110, Asp173, and His200—are nearly unchanged between wild-type MDH2 and the T147D mimic. All shifts are smaller than 0.15 pKa units, which is too small to influence protonation at physiological pH. This confirms that the active-site electrostatic environment remains stable and that the mimic maintains proper catalytic residue chemistry.


Description of the data and changes
Across all analyses including RMSF, pKa prediction, structural alignment, and ligand-bound inspection—the T147D phosphomimetic variant behaved almost identically to the wild-type MDH2. RMSF plots revealed matching flexibility profiles with identical major peaks near residues 110–130 and 300–310, indicating unchanged loop dynamics. Predicted pKa values for all sampled residues, including the key catalytic residues (Arg104, Arg110, Asp173, His200), showed minimal shifts (<0.15 pKa units), confirming that protonation states and active-site electrostatics remain stable. Structural superpositions further demonstrated that the T147D substitution does not induce measurable conformational changes. Overall, the data indicate that T147D is a structurally conservative mimic that preserves wild-type folding, flexibility, and catalytic environment.

## Comparison of the mimic and the authentic PTM

Part 4 from the Project 4 report outline
include images as needed
![Structural comparison of the phosphomimetic and authentic phosphorylated MDH2 states](MDH2_PTM_comparison.png)

### Colab notebook links

https://colab.research.google.com/drive/14eD9Y1ZljhrpxGAtJBqHiTdy2cvI56ms?usp=sharing

## Authors

Contributors names
Sahara Sania 

## Deposition Date
12/06/2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Eo, Y., Duong, M. T. H., & Ahn, H.-C. (2022). Structural comparison of hMDH2 complexed with natural substrates and cofactors: The importance of phosphate binding for active conformation and catalysis. Biomolecules, 12(9), 1175. ![10.3390/biom12091175](https://doi.org/10.3390/biom12091175)

* Priestley, J. R. C., Pace, L. M., Sen, K., Aggarwal, A., Alves, C. A. P. F., Campbell, I. M., Cuddapah, S. R., Engelhardt, N. M., Eskandar, M., Jolín García, P. C., Gropman, A., Helbig, I., Hong, X., Gowda, V. K., Lusk, L., Trapane, P., Srinivasan, V. M., Suwannarat, P., & Ganetzky, R. D. (2022). Malate dehydrogenase 2 deficiency is an emerging cause of pediatric epileptic encephalopathy with a recognizable biochemical signature. Molecular Genetics and Metabolism Reports, 33(100931), 100931. ![10.1016/j.ymgmr.2022.100931](https://doi.org/10.1016/j.ymgmr.2022.100931)

* Wolyniak, M. J., Frazier, R. H., Gemborys, P. K., & Loehr, H. E. (2024). Malate dehydrogenase: a story of diverse evolutionary radiation. Essays in Biochemistry, 68(2), 213–220. ![10.1042/EBC20230076] ( https://doi.org/10.1042/EBC20230076) 

* Nakhle, J., Rodriguez, A.-M., & Vignais, M.-L. (2020). Multifaceted roles of mitochondrial components and metabolites in metabolic diseases and cancer. International Journal of Molecular Sciences, 21(12), 4405. ![10.3390/ijms21124405](https://doi.org/10.3390/ijms21124405)

* Lim, S., Smith, K. R., Lim, S.-T. S., Tian, R., Lu, J., & Tan, M. (2016). Regulation of mitochondrial functions by protein phosphorylation and dephosphorylation. Cell & Bioscience, 6(1), 25. ![10.1186/s13578-016-0089-3](https://doi.org/10.1186/s13578-016-0089-3)

* Stram, A. R., & Payne, R. M. (2016). Post-translational modifications in mitochondria: protein signaling in the powerhouse. Cellular and Molecular Life Sciences: CMLS, 73(21), 4063–4073. ![10.1007/s00018-016-2280-4](https://doi.org/10.1007/s00018-016-2280-4
)




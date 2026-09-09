# hMDH2

# Uniprot ID P40926

# Variation phosphorylation of S 222

## Description

# Serine 222 of human MDH2 was modeled as a potential post‑translational modification site in this study. Structural analysis placed the residue within a flexible loop near the dimer interface, distinct from the catalytic core. While lysine acetylation sites around the NAD⁺ binding pocket have been reported previously, S222 itself has not been described in the literature as a major modification hotspot. Modeling and mimic variant data indicated interactions with residues ARG176, GLY234, and THR235, suggesting that changes at this position could influence loop mobility and inter‑subunit communication. Functional studies of this site have not yet been reported, but simulations here predict that modifications at S222 may subtly alter enzyme dynamics without disrupting the global fold. Entry started 12/3/2025 EK

1.  image of the unmodified site ![(S)-malate modeled in Mol star, showing ASN117, ALA141, GLY234, and THR235 listed as [+1 other residue]](images/Unmodified_Variant.png)

2.  image of the modification site ![Mimic Variant modeled in Mol Star, showing ARG176, GLY234, and THR235 in the same binding pocket](images/Modified_Variant.png)

## Effect of the sequence variant and PTM on MDH dynamics

# Structural comparisons between the unmodified enzyme, the PTM-modified model, and the mimic variant show distinct patterns of flexibility and interaction. RMSF analysis showed that the mimic variant had elevated fluctuations in regions 100-150, 300-350, and 500-550, consistent with increased loop mobility. This contrasts with the original (S)-malate-bound state, which exhibited narrower peaks and greater rigidity, suggesting a ligand-induced stabilization. The mimic’s broader RMSD distribution further supports a more open binding pocket, showing a potential ligand recognition, but reduced tight catalytic binding. Residue-level interaction highlights important differences. In the mimic, ARG176 acts as an electrostatic anchor, and GLY234 and THR235 provide flexibility and hydrogen bonding. In the (S)-malate state, ASN117 and ALA141 contribute additional hydrogen bonding and hydrophobic packing, which creates a more stable conformation, as we discussed earlier. The overall recurrence of GLY234 and THR23 across both states suggests a conserved scaffold, but the surrounding residues and areas modulate the chemical environment and stability. HIS176's unusually high pKa, as we saw from our Google Colab, indicates strong stabilization of its protonated form, reinforcing its role as a structural anchor. Functionally, these changes suggest that the mimic variant promotes a more dynamic conformation, which may be beneficial for allosteric regulation or transient ligand binding. The PTM modification, by contrast, produced localized structural shifts, suggesting a targeted tuning of loop flexibility. Together, these models indicate that PTMs at S222 could silently or subtly alter enzyme dynamics, without disrupting the fold, but mimic variants exaggerate flexibility, which potentially reduces catalytic efficiency. At the pathway, altered MDH2 activity could impact oxaloacetate availability, slowing the citric acid cycle and reducing NADH production. This would decrease electron transport chain flux and ATP yield, with broader consequences for cellular energy metabolism. So, even modest structural changes at peripheral sites may propagate into significant metabolic effects. These results show that natural PTMs act as subtle regulators, “fine‑tuning” local flexibility without destabilizing the enzyme, while mimic variants exaggerate mobility and effect the balance between stability and adaptability. This comparison highlights how different types of structural change can converge on the same scaffold but diverge in their functional outcomes. Structure equals function!

1.  !(images/Originial_Mimic_Comparison.png)

2.  !(images/Modifed_With_Unmodified_Figures.png)

3.  Annotated RMSF plot showing differences between the simulations ![Figure 1: RMSF values and Residue in Mimic Variant in MDH2, and (S)-malate in our original data, obtained by Google Colab](images/RMSF_With_Figures.png)

4.  Annotated plots of pKa for the key amino acids (images/PKA_Image.png)

# Our mimic variant in Figure 1 shows several regions exceeding 4 A, which suggests it has greater flexibility in certain segments or areas. The peaks are wider, implying there is extended loop or coil regions rather than isolated flexible residues. The residues around 100-150, 300-350, and 500-550 show an elevated RMSF, which likely corresponds to surface-exposed loops or disordered coils. Our original (S)-malate from project 3 showed that peaks rarely extend past 3.5 A, which can suggest a more rigid or stabilized structure. The narrower fluctuation zones indicate shorter loops or localized flexibility, and the stabilized regions (200-250 and 400-450) show minimal fluctuation, possibly representing core helices or B-sheets. This can lead me to hypothesize that the RMSF values in our mimic show a more open or flexible conformation, which is ideal for ligand binding or conformational switching. Our (S)-malate represents stabilized or folded states, which might be due to a ligand interaction, mutation, or environmental constraint.

## Comparison of the mimic and the authentic PTM

# Direct comparison of mimic and PTM models highlights differences mainly in structural ability. The PTM modification produced localized changes, particularly in loop regions near the right-hand domain, consistent with targeted regulation of flexibility. The mimic variant, however, induced broader domain-level shifts, which increase overall flexibility while maintaining global fold, as I have mentioned previously. RMSF and RMSD data support this; the mimic showed elevated peaks and broader conformational sampling, but PTM remained closer to the original enzyme's stability profile. Functionally, the PTM likely preserves catalytic efficiency while modulating accessibility or regulation, whereas the mimic sacrifices stability for adaptability. HIS176’s stable pKa across both models suggests that key anchors remain intact, but surrounding residues differ in mobility and interaction networks. This indicates that the mimic is a partial approximation of the PTM. It captures increased flexibility but exaggerates it, potentially misrepresenting the natural effects- weird! So, while the mimic provides insight into how modifications might alter MDH2 dynamics, it is not a perfect substitute. PTMs appear to fine-tune the enzyme behavior, whereas mimics introduce broader structural perturbations that may not reflect physiological regulation.

While the PTM modification appears to fine‑tune local flexibility, the mimic variant exaggerates these effects by disrupting stabilizing contacts. For example, the mimic broadens conformational sampling because it lacks the subtle hydrogen bonding and electrostatic balance that PTMs preserve. This exaggerated mobility may weaken substrate specificity, as the binding pocket shifts between multiple states rather than maintaining a catalytically favorable conformation. In contrast, the PTM’s localized adjustment suggests a physiological role in regulation, modulating accessibility without sacrificing efficiency.

### <https://colab.research.google.com/drive/1CPbRg2uHmj0c02W5DV2FbzQyNTb-qwkz>

# EK_Colab_MDH2

## Emily KuKanich

## 12/3/2025

## License

Shield: [![CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

This work is licensed under a [Creative Commons Attribution-NonCommercial 4.0 International License](https://creativecommons.org/licenses/by-nc/4.0/).

[![CC BY-NC 4.0](https://licensebuttons.net/l/by-nc/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc/4.0/)

## References

-   Molinie, T., Cougouilles, E., David, C., Cahoreau, E., Portais, J., Mourier, A. (2021). MHD2 is a metabolic switch rewiring the fuelling of respiratory chain and TCA cycle. ![10.1101/2021.04.17.440272](https://doi.org/10.1101/2021.04.17.440272)

-   Berndsen, C.; Kayll, A. J.; Rahman, R.; Tester, J. R.; Beaver, T.; Tuck, C.; Neve-Hoversten, S.; Gentile, L.; Mandanis, T.; Provost, J. J. Structural and Enzymatic Divergence between Human MDH Isoforms Underlies Their Specialized Regulatory Roles in Metabolism. bioRxiv 2025 ![10.1101/2025.07.15.665002](https://doi.org/10.1101/2025.07.15.665002)

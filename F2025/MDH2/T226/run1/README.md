# Human Malate Dehydrogenase 2
# P40926
# Phosphorylation of S226


## Malate dehydrogenase (MDH) is a central enzyme in human energy metabolism that catalyzes the reversible oxidation of L-malate to oxaloacetate by using the cofactor NAD⁺/NADH. Humans express multiple MDH “isoforms”, of which are the mitochondrial MDH2 and cytosolic MDH1, which together link the tricarboxylic acid (TCA) cycle, gluconeogenesis, and the malate–aspartate shuttle (Minarik et al., 2002). In the mitochondrial matrix, MDH2 regenerates oxaloacetate for citrate synthase, which sustains TCA cycle fluctuation. Within the cytosol of the cell, MDH1 supports the production of glucose and redox balance by interconverting malate and oxaloacetate in coordination with aspartate aminotransferase and transporters that move malate/aspartate across the inner mitochondrial membrane (Martinez-Vaz et al., 2024). 

1. image of the unmodified site
![Local structural environment of the unmodified MDH2 residue Ser226, showing minimal hydrogen-bonding interactions and a neutral, flexible loop conformation.](images/unmodsite.png)

2. image of modification site
![Local interaction network surrounding the Asp226 phosphomimetic site in MDH2. The introduced negative charge engages Arg152 and Met227 through new contacts, illustrating how the mimic variant recruits a catalytic stabilizer and other structural residues into an altered electrostatic environment.](images/modsite.png)


## Effect of the sequence variant and PTM on MDH dynamics

1. Image of aligned PDB files (no solvent)
![](images/pdbaligned.png)

2. Image of the site with the aligned PDB files (no solvent)
![](images/sitealign.png)


3. Annotated RMSF plot showing differences between the simulations
![Backbone RMSF profiles for unmodified MDH2 (A) and the Asp226 mimic (B). Red boxes mark the approximate positions of Arg152 and residue 226. The mimic model shows increased flexibility near Arg152 and modestly elevated motion around residue 226, along with higher-amplitude fluctuations in surrounding loop regions compared to the native enzyme.](images/Normal_and_Mimic_RMSF_Plots.png)

4. Annotated plots of pKa for the key amino acids
![ Predicted pKa values over time for the Asp226 phosphomimetic MDH2 model. The trajectory shows large, periodic fluctuations in protonation behavior, with transitions between high pKa values (~8.5–9.5) and abrupt drops to acidic values (~3–4). These oscillations reflect an unstable electrostatic environment near the substitution site, indicating that the D226 variant perturbs local residue protonation states throughout the simulation.](images/D226_Pka_over_time.png)


# Comparison of the mimic and the authentic PTM

## Overall, I think that the visual comparison of the D226 mimic and SEP226 PTM models suggests that the Asp substitution only kind of reproduces the structural results of phosphorylation at residue 226. Both variants introduce a negative charge at this position, and in each model the side chain begins to engage in additional polar contacts relative to the neutral Ser226 in the normal enzyme. However, the SEP226 PTM carries a bigger, doubly negative phosphate group, which recruits a larger cluster of hydrogen-bond donors and charged residues. As a result, the PTM model shows more rearrangement of nearby side chains and a greater degree of local backbone reorientation, including subtle shifts at the dimer interface that are less pronounced in the mimic model. If we were able to see the molecular dynamics, we would most likely less movement and flexibility within the dimer. 

![Chemical structures of Aspartic Acid (left) and phosphorylated serine (right). Aspartic acid contains a single carboxylate group, whereas phosphorylated serine carries doubly charged phosphate, highlighting the structural and electrostatic differences that influence how well Asp mimics a true phosphorylation event.](images/chemicalstructures.png)

## Functionally, these structural differences likely translate into different magnitudes and ranges of effect on MDH2 behavior. The mimic model clearly disturbs the electrostatic environment, as reflected by the large fluctuations in predicted pKa values over the course of the simulation and the elevated RMSF values across multiple regions of the protein. These data indicate that D226 destabilizes local protonation events and increases backbone mobility, which could disrupt the optimal substrate alignment or catalytic residue positioning relative to the normal enzyme (Provost et al., 2024). In contrast, the SEP226 PTM model, while not simulated here, is predicted from its more extensive interaction network to rigidify the local structure and potentially impose stronger constraints on dimer packing and active-site geometry. Taken together, these observations suggest that D226 is a useful but imperfect approximation of the SEP226 PTM. It mimics the presence of a negative charge and yields measurable changes in dynamics and pKa, but fails to fully reproduce the interaction density, bulk, and possible long range conformational effects associated with the authentic phosphate group (Nishi et al., 2011).


### Colab notebook links

## Normal_Model_NMA_MDanalysis.ipynb

## Mimic_Model_NMA_MDanalysis.ipynb




## Authors

## Jaylan Garcia Martinez

## Deposition Date

## December 5th, 2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Minárik P, Tomásková N, Kollárová M, Antalík M. Malate dehydrogenases--structure and function. Gen Physiol Biophys. 2002;21(3):257-265.

* Martinez-Vaz, B. M.; Howard, A. L.; Jamburuthugoda, V. K.; Callahan, K. P. Insights into the regulation of malate dehydrogenase: inhibitors, activators, and allosteric modulation by small molecules. Essays in Biochemistry 2024, 68 (2), 173–181.  ![0.1042/ebc20230087.](https://doi.org/10.1042/ebc20230087.)

* Provost, J. J.; Cornely, K. A.; Mertz, P. S.; Peterson, C. N.; Riley, S. G.; Tarbox, H. J.; Narasimhan, S. R.; Pulido, A. J.; Springer, A. L. Phosphorylation of mammalian cytosolic and mitochondrial malate dehydrogenase: insights into regulation. Essays in Biochemistry 2024, 68 (2), 183–198. ![10.1042/ebc20230079.](https://doi.org/10.1042/ebc20230079.)

* Nishi, H.; Hashimoto, K.; Panchenko, A. R. Phosphorylation in Protein-Protein binding: Effect on stability and function. Structure 2011, 19 (12), 1807–1815. ![10.1016/j.str.2011.09.021.](https://doi.org/10.1016/j.str.2011.09.021.)


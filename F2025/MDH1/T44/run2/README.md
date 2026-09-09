# Human MDH1
# Uniprot ID: P40925
# Variation: phosphorylation of T63 (pT44 in structure)


## Description

Malate dehydrogenase 1 (MDH1) catalyzes the reversible conversion of malate and oxaloacetate (OAA) in the cytosol, helping maintain the cellular NAD⁺/NADH redox balance. As part of the malate–aspartate shuttle (MAS), MDH1 regenerates NAD⁺ for glycolysis by reducing OAA to malate. Its conserved dimeric structure, catalytic His–Asp pair, and dynamic active-site loop enable precise regulation of substrate binding and redox state. Thr44 in MDH1 is positioned near the end of an α-helix and, although distant from the active site and dimer interface, it participates in a small hydrogen-bonding network with Asp72 and Met47. Both the mimic Asp44 variant and the phosphorylated model preserve interactions with Met47.

1. image of the unmodified site
![Thr44 (pink), Asp72 (purple), and Met47 (blue) form a small hydrogen-bonding network at the C-terminal end of an α-helix, with Thr44–Asp72 bonds shown in orange, Thr44–Met47 in green, and Met47–Asp72 in yellow.](images/Figure_01.jpeg)

2. image of the mimic site
![Asp44 (pink), Asp72 (purple), and Met47 (blue) form a small hydrogen-bonding network at the C-terminal end of an α-helix, with Asp44–Met47 interactions shown in green and Met47–Asp72 in yellow.](images/Figure_02.jpeg)

3. image of modification site
![The phosphorylated threonine (TPO44, pink) lies at the end of an α-helix and maintains proximity to Asp72 (purple) and Met47 (blue). In the modified state, TPO44 forms hydrogen bonds with Met47 (green). Asp72 and Met47 continue to hydrogen bond with each other (yellow).](images/Figure_03.jpeg)


## Effect of the sequence variant and PTM on MDH dynamics

Molecular dynamics simulations showed that the T63D mimic variant of MDH1 closely resembles the unmodified enzyme in global structure and flexibility, with nearly identical RMSF profiles and no increased fluctuation near the active site. pKa analysis of the catalytic His187 revealed more notable differences: the unmodified enzyme showed the expected upward pKa shift during proton transfer, while the mimic began with a higher pKa and exhibited a reversed trend, suggesting altered local electrostatics. Overall, the mimic maintains structural stability but measurably changes the acidity of His187, indicating a potential subtle influence on catalytic efficiency.


1. RMSF plots showing differences between the unmodified enzyme (on left) and mimic variant (on right).
![The graph above calculates the root mean square fluctuation, effectively determining how much motion each amino acid has during the simulation. RMSF plot for unmodified MDH1 on left and mimic MDH1 on right.](images/Figure_08.jpeg)

2. plots of pKa for the key activation site (His187). On the left is Mimics MDH1 and on the right is Unmodified MDH1.
![pKa values of His-187 plotted on a graph of mean pKa values over time. The graph was created by Google Collab and depicts a standard trend of pKa values for the reaction taking place. On the left is Mimics MDH1 and on the right is Unmodified MDH1.](images/Figure_09.jpeg)


## Comparison of the mimic and the authentic PTM

The PTM and mimic models shared the same local hydrogen-bonding pattern around residue 44. However, only the phosphorylated model showed Arg98 forming hydrogen-bonding and cation–pi interactions with His187, a functionally important rearrangement linked to catalytic pKa tuning and active-site loop closure. Because the mimic variant lacks this Arg98–His187 interaction and instead retains Arg98–Glu323 contacts, it does not reproduce the functionally relevant active-site changes observed in the phosphorylated model.

1. Modified MDH1 active-site region. Arg98 outlined in pink, His187 outlined in green. Hydrogen bonds interactions are outlined in blue and outlined in orange are cation-pi interactions. 
![Structural view of modified MDH1 active-site region. Arg98 outlined in pink, His187 outlined in green. Hydrogen bonds interactions are outlined in blue and outlined in orange are cation-pi interactions.](images/Figure_07.jpeg)

2. Mimic MDH1 active site region, Arg98 is highlighted in pink, Glu323 in orange, and His187 in green. Hydrogen-bonding interactions are outlined in blue.
![Structural view of the mimic MDH1 active site region. Arg98 is highlighted in pink, Glu323 in orange, and His187 in green. Hydrogen-bonding interactions are outlined in blue.](images/Figure_10.jpeg)




## Authors

Jordan Kubacki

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

* Citation1 ![Parente, Amy D.; Bolland, Danielle E.; Huisinga, Kathryn L.; Provost, Joseph J. Physiology of Malate Dehydrogenase and How Dysregulation Leads to Disease. Essays in Biochemistry 2024, 68 (2).](https://doi.org/10.1042/ebc20230085.

* Citation2 ![Haberman, A.; Peterson, Celeste N. Genetics of MDH in Humans. Essays in Biochemistry 2024.](https://doi.org/10.1042/ebc20230078.)

* Citation3 ![Laura de Lorenzo; Stack, Tyler M. M.; Fox, K.; Walstrom, K. Catalytic Mechanism and Kinetics of Malate Dehydrogenase. Essays in biochemistry 2024, 68 (2).](https://doi.org/10.1042/ebc20230086.)

* Citation4 ![Berndsen, C.; Bell, J. The Structural Biology and Dynamics of Malate Dehydrogenases. Essays in Biochemistry 2024, 68 (2).](https://doi.org/10.1042/ebc20230082.)

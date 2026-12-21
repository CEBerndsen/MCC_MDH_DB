# *Cochliomyia hominivorax* – Malate Dehydrogenase 2 (MDH2)
# GenBank: KAM7360529.1

## Description of the protein

Malate dehydrogenase (MDH) is an enzyme that catalyzes the reversible conversion of malate to oxaloacetate while reducing NAD+ to NADH. MDH2 participates in the final step of the citric acid cycle, regenerating oxaloacetate so the cycle can continue. The NADH produced during this reaction also contributes to ATP production through oxidative phosphorylation (Minárik et al., 2002; UniProt Consortium, n.d.).

This project analyzed MDH2 from *Cochliomyia hominivorax*, also known as the New World screwworm. The larvae feed on the living tissue of warm-blooded animals, causing myiasis (CDC, 2026). Inhibiting MDH2 could potentially interfere with the parasite's growth and survival. However, because humans also rely on MDH2, it is important to identify structural differences that could allow for selective inhibition.

![Annotated parasite MDH2 structure](images/parasite_mdh2.png)

## Comparison of the protein with the human isoforms

The amino acid sequence of parasite MDH2 was aligned with human MDH1 (P40925) and MDH2 (P40926). The parasite sequence was more similar to human MDH2, which was also supported by structural alignments in Mol*. The parasite dimer closely aligned with chains A and B of human MDH2, with an RMSD of 1.86 Å, compared with 4.75 Å for human MDH1.

![Sequence alignment of parasite MDH2 and human MDH1 and MDH2](images/sequence_alignment.png)

![Structural superposition of parasite and human MDH2](images/structural_alignment.png)

![Structural superposition of parasite MDH2 and human MDH1](images/mdh1_alignment.png)

Although the proteins share a similar overall structure, including many conserved alpha helices and beta sheets, differences in amino acid composition, charge, polarity, and side-chain size may influence how molecules interact with the proteins. Human MDH2 was selected for further comparison because it was the most similar to the parasite protein.

## Predicted druggable site

Pocketeer was used to identify and compare predicted binding pockets. Pocket 16 was initially selected in the parasite dimer based on its predicted druggability score of 0.935. The pocket appears to be located near the central region of the dimer and is surrounded by alpha helices, beta sheets, and connecting loops.

After separating the protein chains for docking, Pocket 6 in parasite MDH2 and Pocket 3 in human MDH2 were selected. Chain A was used for both proteins. The parasite pocket was approximately 64% larger and contained more hydrogen-bond donors, acceptors, and hydrophobic residues.

| Property | Parasite MDH2 (Pocket 6) | Human MDH2 (Pocket 3) |
| --- | ---: | ---: |
| Druggability score | 0.9299 | 0.9083 |
| Volume (Å³) | 4469.13 | 2724.75 |
| Total residues | 44 | 37 |
| H-bond donors | 16 | 12 |
| H-bond acceptors | 16 | 10 |
| Basic residues | 5 | 6 |
| Acidic residues | 4 | 2 |
| Hydrophobic residues | 20 | 16 |
| Aromatic residues | 1 | 0 |

![Annotated parasite binding pocket](images/pocket_comparison.png)

![Human MDH2 Chain A Pocket 3](images/human_pocket.png)

## GNINA data

Phenylurea was selected from the initial fragment library based on its predicted affinity and CNN scores. Although trifluoromethylbenzene had a slightly more favorable predicted affinity, phenylurea had higher CNN scores than trifluoromethylbenzene.

| Initial fragment | GNINA affinity (kcal/mol) |
| --- | ---: |
| Trifluoromethylbenzene | -5.53 |
| Phenylurea | -5.36 |
| Quinoline | -5.30 |

![Original phenylurea bound to parasite MDH2](images/original_phenylurea.png)

Phenylurea was then put into DeepFrag to be derivatized, and carbon 6 was selected as the growing point. The five highest-ranked fragments were added using the Fuser Web App and screened using the same GNINA docking parameters. All five modified molecules had more favorable predicted binding affinities than the original molecule. Rank 3 was selected because it had the most favorable predicted affinity (-8.03 kcal/mol) and the highest CNN pose score (0.6682) among the modified molecules. This represented an improvement of 2.67 kcal/mol compared with the original phenylurea. However, its CNN pose score decreased compared with the original molecule.

| Molecule | GNINA affinity (kcal/mol) | CNN pose score |
| --- | ---: | ---: |
| Original phenylurea | -5.36 | 0.8112 |
| Modified phenylurea (C6 Rank 3) | -8.03 | 0.6682 |

![Original phenylurea and modified phenylurea poses](images/derivatization.png)

![Rank 3 (green) and Rank 5 (red) modified molecules](images/rank3_rank5.png)

Phenylurea contains an aromatic ring that can participate in hydrophobic interactions and a urea group that can form hydrogen bonds with surrounding amino acids. Potential hydrogen-bonding interactions were identified between the modified molecule and Arg110, Ser201, and Asn326. These interactions may contribute to its predicted binding affinity, although hydrogen bonding cannot be confirmed by distance alone.

| Residue | Protein atom | Ligand atom | Distance (Å) |
|---|---|---|---:|
| Arg110 | NH2 | O | 3.18 |
| Ser201 | OG | O | 3.01 |
| Asn326 | ND2 | O | 3.03 |
| Asn326 | OD1 | N | 2.83 |

![Potential interactions with Arg110, Ser201, and Asn326](images/hydrogen_bond_interactions.png)

Four potential hydrogen-bonding interactions were identified between the modified phenylurea molecule and Arg110, Ser201, and Asn326, with distances ranging from 2.83 to 3.18 Å. Asn326 acted as both a potential hydrogen-bond donor and acceptor, forming two possible interactions with the urea group of the ligand. These interactions may have contributed to the improved predicted binding affinity of the modified molecule. However, further testing would be needed to confirm these interactions.

The modified molecule was then docked into human MDH2 to evaluate selectivity. Boltz2 was used as an additional method of predicting binding, and the resulting structures were compared in Mol*.

![Human and parasite MDH2 bound to the final molecule using GNINA and Boltz2](images/final_binding_comparison.png)

| Metric | Parasite MDH2 | Human MDH2 |
| --- | ---: | ---: |
| GNINA affinity (kcal/mol) | -8.03 | -4.61 |
| CNN pose score | 0.6682 | 0.6283 |
| CNN affinity (pK) | 4.0973 | 3.5433 |
| Boltz2 predicted IC50 (µM) | 33.60 | 13.45 |
| GNINA/Boltz2 structural RMSD (Å) | 1.57 | 0.34 |

## Conclusions and key takeaways

- GNINA predicted stronger binding of the modified phenylurea molecule to parasite MDH2 than to human MDH2, with a difference of 3.42 kcal/mol.
- The larger parasite binding pocket and differences in amino acid composition may contribute to this difference.
- Boltz2 predicted a lower IC50 for human MDH2, suggesting that the molecule may actually be more effective against the human protein.
- Although the protein structures from GNINA and Boltz2 aligned relatively well, the predicted positions of the ligands differed. This could partially explain the conflicting results.
- While the GNINA results were promising, I cannot say with certainty that the modified molecule is selective for parasite MDH2.
- If the molecule successfully inhibited MDH2, it could decrease oxaloacetate and NADH production, slowing the citric acid cycle and potentially reducing ATP production. Further modifications and experimental testing would be necessary to determine whether the molecule could selectively inhibit parasite MDH2 without harming the host.

## Author

[Shaylee Emert]

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg

## References

* CDC. (2026, August 27). Clinical overview of New World screwworm. [CDC](https://www.cdc.gov/new-world-screwworm/hcp/clinical-overview/index.html)
* Minárik, P., Tomásková, N., Kollárová, M., & Antalík, M. (2002). Malate dehydrogenases--structure and function. *General Physiology and Biophysics, 21*(3), 257–265.
* National Center for Biotechnology Information. (n.d.). Protein sequence (KAM7360529.1). 
* OpenAI. (2026). ChatGPT (GPT-6.2) [Large language model]. [ChatGPT](https://chatgpt.com/). Used to assist with Chain A extraction and organization of the README.
[GenBank](https://www.ncbi.nlm.nih.gov/protein/KAM7360529.1)
* UniProt Consortium. (n.d.). MDH2 – Malate dehydrogenase, mitochondrial – Homo sapiens. [UniProtKB P40926](https://www.uniprot.org/uniprotkb/P40926/entry)
* UniProt Consortium. (n.d.). MDH1 – Malate dehydrogenase, cytoplasmic – Homo sapiens. [UniProtKB P40925](https://www.uniprot.org/uniprotkb/P40925/entry)

# Cyclospora cayetanensis L-lactate dehydrogenase
# Uniprot A0A6P6RRJ7


## Description of the protein

L-lactate dehydrogenase sits at the end of glycolysis. It reduces pyruvate to lactate and in doing so regenerates NAD+ from NADH, which is what lets glycolysis keep turning when oxygen or a working respiratory chain is not available. *Cyclospora cayetanensis* is an apicomplexan parasite that causes cyclosporiasis, a watery diarrhoeal illness spread through contaminated fresh produce. There is no vaccine, trimethoprim-sulfamethoxazole is the only reliably effective treatment, and the organism still cannot be grown in culture.

Apicomplexan LDHs are unusual. They did not descend from other lactate dehydrogenases but arose from an ancestral malate dehydrogenase by gene duplication before the apicomplexan radiation. In the LDH/MDH superfamily a single residue at position 102 decides which substrate the enzyme accepts, with arginine in every known MDH and glutamine in canonical LDHs. Apicomplexan LDHs carry lysine there instead and the specificity role moved onto a tryptophan brought in on a five-residue insertion in the substrate specificity loop. In *C. cayetanensis* that insertion reads Ser94-Asp95-Gln96-Glu97-Trp98, so the specificity residue is Trp98.

The protein is 330 residues and works as a homotetramer. No experimental structure exists, so all work here uses AlphaFold model AF-A0A6P6RRJ7-F1 version 6, with a tetramer built by superposing four copies of the monomer onto the human LDHA biological assembly 5W8J. Global pLDDT is 94.62 with 85.5% of residues above 90, but residues 94 to 98 average 58.2 and Trp98 itself is 57.6, so the specificity loop is the least reliable part of the model and every claim resting on its position inherits that uncertainty.

Nobody has published work on this protein as a drug target. The project applies the *Plasmodium falciparum* LDH precedent to an organism where that work has not been done.

1. image of the protein with annotations
![Cyclospora cayetanensis LDH dimer with the pocket, specificity loop, catalytic residues and NAD+ site labelled](images/01_protein_annotated.png)

## Comparison of the protein with the human isoforms

The fold is shared but the sequence is not. The parasite enzyme superposes on human LDHA at 1.04 Å over 221 core Cα atoms despite only 32.9% identity, and the catalytic residues map one to one, with parasite Arg100, Arg163, His187 and Asp160 against human Arg106, Arg169, His193 and Asp166. That is the pivot of the whole project. If the fold and the catalytic machinery are shared, selectivity cannot come from the catalytic site, and the insertion is the only structural feature left.

| Comparison | % identity | % similarity |
| --- | --- | --- |
| vs *P. falciparum* LDH (Q27743) | 53.8 | 69.3 |
| vs human LDHC (P07864) | 35.7 | 56.9 |
| vs human LDHA (P00338) | 32.9 | 56.3 |
| vs human LDHB (P07195) | 32.4 | 54.8 |
| vs human MDH2 (P40926) | 30.5 | 53.4 |
| vs human MDH1 (P40925) | 26.0 | 46.1 |

The parasite enzyme is much closer to the malaria LDH than to anything human. Human LDHD (Q86WU2) was excluded, since it is a 507-residue FAD-dependent D-lactate enzyme that does not share the fold and returns a negative alignment score of -112 against the parasite sequence, compared with +378 for LDHC.

2. alignment figure
![Alignment of Cyclospora cayetanensis LDH with human LDHA, LDHB and LDHC showing the five-residue insertion](images/02_alignment.png)

3. image(s) different sites
![The three candidate sites found on the parasite tetramer](images/03_candidate_sites.png)

Pocketeer returned 49 pockets, collapsing to roughly twelve distinct sites once symmetry copies are merged. Three were considered. The central channel on the four-fold axis scores highest at 0.994 but holds no insertion and no catalytic residues, and at 24 basic, 12 acidic and zero aromatic residues it is solvent-filled and present in human LDH. The GxGxxG Rossmann motif of the NAD+ site scores 0.984 and is druggable, but it is almost perfectly conserved across the superfamily and so useless for selectivity. The substrate site was taken forward instead, because it is the only one holding both the insertion and the catalytic machinery.

## Predicted druggable site

The target site is the substrate pocket with the specificity loop folded over it. It sits inside a single subunit rather than at an interface, in the cleft between the Rossmann fold that binds NAD+ and the catalytic domain. Pocketeer found it separately in chains C and D, confirming one copy per subunit.

| Property | *C. cayetanensis* (pocket 7) | Human LDHA (pocket 4) |
| --- | --- | --- |
| Pocketeer score | 0.989 | 0.999 |
| Volume | 11,583 Å³ | 11,486 Å³ |
| Lining residues | 73 | 89 |
| H-bond donors | 26 | 35 |
| H-bond acceptors | 25 | 30 |
| Hydrophobic | 32 | 37 |
| Aromatic | 3 | 9 |

The two pockets are almost the same size and almost entirely different in composition. Only 23 of the 73 lining residues are conserved, and five parasite residues have no aligned human counterpart at all, those being Ser94, Asp95 and Trp98 from the insertion plus Ala242 and Asp327. The human pocket is three times more aromatic, so a fragment binding mainly by stacking will prefer the human enzyme. Selective ligands have to read the polar residues unique to the parasite site, anchored on Trp98.

4. Annotated image(s) of druggable site comparison
![Parasite substrate pocket with Trp98 against the equivalent human LDHA pocket](images/04_pocket_comparison.png)

## GNINA data

Docking used **GNINA v1.1**. Nineteen fragments were docked into the parasite substrate site with a 30 × 30 × 30 Å box centred on the catalytic triad, at (-1.3, 7.4, 22.0) for parasite chain C and (50.9, -14.6, 35.6) for human LDHA chain A. Using the same landmark in both proteins is what makes the affinities comparable. All 19 poses landed inside the box with contacts of 2.8 to 3.3 Å, and affinities ran from -3.29 to -5.29 kcal/mol.

The highest scorer was rejected. Picolinate at -5.29 contacts Gly18, Met19, Ile20, Gly21, Thr84 and Ser241, which is the conserved GxGxxG cofactor motif 16 Å from Trp98. Benzofuran at -4.99 and quinoline at -4.94 also missed the insertion.

5. Table of relevant interaction data

| Fragment | Affinity (kcal/mol) | Contacts | Reaches Trp98 |
| --- | --- | --- | --- |
| phenylurea | -4.87 | 9 | yes |
| trifluoromethylbenzene | -4.77 | 8 | yes |
| indole | -4.67 | 6 | yes |
| nicotinamide | -4.45 | 9 | yes |
| iodobenzene | -3.83 | 7 | yes |
| picolinate (rejected) | -5.29 | — | no, binds the NAD+ site |

Phenylurea was chosen over three higher-scoring fragments. It makes the most contacts of any insertion-binder, reaching Ile87, Thr88, Trp98, Arg100, Leu103, Leu104, Asn107, Asn132 and Pro133, and its urea supplies two donors and an acceptor rather than relying on stacking, which suits a pocket holding three aromatic residues against the human nine. At ten heavy atoms it also leaves room to grow. Selecting on contact with the insertion rather than on affinity rank is the central choice of this project, because affinity at a conserved site cannot turn into selectivity.

6. Image of initial molecule bound to non-human protein
![Phenylurea docked in the parasite substrate pocket against Trp98](images/06_parent_fragment_bound.png)

DeepFrag was run on the docked phenylurea pose with the growing point set at the ring carbon ortho to the urea, which was the vacant position pointing toward Trp98 and Thr88. The two top-ranked additions were converted to SMILES and re-docked against the parasite receptor under identical GNINA settings, with the parent kept in the library as an internal control.

| Molecule | SMILES | Heavy atoms | Parasite affinity | Δ vs parent |
| --- | --- | --- | --- | --- |
| phenylurea (parent) | NC(=O)Nc1ccccc1 | 10 | -4.87 | — |
| 2-methoxyphenylurea | COc1ccccc1NC(N)=O | 12 | -5.24 | -0.37 |
| 2-ethoxyphenylurea (final) | CCOc1ccccc1NC(N)=O | 13 | -5.45 | -0.57 |

7. Images showing the new molecules from DeepFrag and GNINA workflow
![Two-dimensional structures of the parent fragment and the two derivatives](images/07_designed_molecules.png)

Both derivatives kept every contact the parent made and added Thr131, and neither drifted toward the Rossmann site. The ethoxy compound became the highest-scoring molecule in the whole library, displacing picolinate. Ligand efficiency fell from 0.49 to 0.42 kcal/mol per heavy atom, so part of the gain is added mass. The improvement is real but modest.

8. Images showing human and non-human protein bound to ultimate molecule
![2-ethoxyphenylurea in the parasite pocket against Trp98 and in the human LDHA pocket against Tyr172](images/08_final_molecule_both.png)

In the human protein the top-ranked poses of both derivatives fell outside the substrate site, into an adjacent pocket still inside the search box. The values below are therefore the best pose within the substrate site of each protein, so the comparison runs site to site. In the human pocket the final molecule contacts Arg169, Tyr172, Leu173, Gln233, Ser237 and Val241, six residues against ten in the parasite.

9. Table of final affinities

| Molecule | Parasite | Human LDHA | Δ (parasite − human) |
| --- | --- | --- | --- |
| phenylurea (parent) | -4.87 | -6.02 | +1.15, human-selective |
| 2-methoxyphenylurea | -5.24 | -4.46 | -0.78 |
| 2-ethoxyphenylurea (final) | -5.45 | -4.41 | -1.04 |
| picolinate (control) | -5.29 | -4.35 | -0.94 |

Negative values mean the molecule prefers the parasite enzyme.

## Conclusions and key takeaways

**Is the molecule specific?** Modestly, and in the predicted direction, but not by a margin that can be called a selectivity ratio.

**How do you know?** Derivatization reversed the sign. The parent fragment favours human LDHA by 1.15 kcal/mol and the final molecule favours the parasite by 1.04, a swing of 2.2 kcal/mol for three added heavy atoms. The structural reason is visible in the poses. The parent already contacts Trp98 at 3.68 Å, which is why it was selected over higher-scoring fragments. Adding the ethoxy group holds that contact at 3.82 Å and extends further into the pocket, picking up Thr131 while keeping all nine of the parent's contacts. Trp98 has no counterpart anywhere in human LDHA because the insertion that supplies it is absent from all three human isoforms, and the neighbouring position differs too, with Thr88 in the parasite against Arg99 in the human enzyme. The added atoms therefore sit against a short polar side chain in one protein and a long charged one in the other.

**What limits the claim.** Three things, and the last is the worst.

- A gap of roughly 1 kcal/mol sits inside the error of docking scoring functions, so this is a direction rather than a measured selectivity ratio.
- Picolinate, which binds the conserved cofactor site, also comes out parasite-selective by a similar margin of -0.94, so the final molecule is not clearly better than that baseline.
- The position of Trp98 is itself uncertain. It is modelled at pLDDT 57.6 in a loop averaging 58.2, and superposing the model on the *P. falciparum* crystal structure 1T2D matches the core to 0.40 Å over 133 residues while the five insertion residues sit 6 to 10 Å away, with the two tryptophan indole rings 9.07 Å apart. Part of that is conformational, since 1T2D has oxalate and NAD bound and the loop closed, but the contact the selectivity argument rests on was measured against the least certain feature in the structure.

**Independent check.** Boltz-2 co-folding does not confirm the docking. Binder probability and ligand iPTM move the same way GNINA does, but the continuous affinity does not, and superposing the four Boltz-2 complexes onto the docking receptors shows the two methods agree on the pocket in only one of four cases. In both runs with the final molecule Boltz-2 placed the ligand against the GxGxxG cofactor motif, which is the one site the design set out to avoid. No pocket constraint was applied to the co-folding, so the disagreement is most likely procedural rather than chemical. Rerunning with a pocket constraint would make it a real test of the docked pose.

**Where this leaves the target.** A good target site on a protein that nobody has shown to be a good target. The insertion is genuinely absent from every human isoform, which is a cleaner selectivity handle than most targets offer, and anchoring on Trp98 is the one choice resistance cannot easily undo, since it cannot mutate without destroying catalysis. But essentiality in *C. cayetanensis* is assumed rather than shown, the organism has a complete TCA cycle and respiratory complexes II to IV so it is not in the position blood-stage *Plasmodium* occupies, and with no culture system none of that can be tested.

## Files in this deposit

| Path | Contents |
| --- | --- |
| `notebooks/01_align_361.ipynb` | Sequence alignment, Biotite |
| `notebooks/02_gnina_screening.ipynb` | GNINA v1.1 docking, and the receptor and ligand export for DeepFrag |
| `notebooks/03_boltz2_batch.ipynb` | Boltz-2 co-folding, boltz-community fork |
| `data/fragment_lib.csv` | Fragment library, including the two derivatives |
| `data/deepfrag_out_2_methoxy.smi`, `data/deepfrag_out_2_ethoxy.smi` | The two DeepFrag additions as SMILES |
| `data/designed_molecules.sdf` | Parent and both derivatives with 2D coordinates and affinities |
| `data/pocketeer/` | Pocketeer output for the parasite and human tetramers |
| `data/docking/01_fragment_screen_parasite.tar.gz` | Fragment screen, parasite |
| `data/docking/02_derivatives_parasite.tar.gz` | Derivatives, parasite |
| `data/docking/03_human_LDHA.tar.gz` | Both molecules, human LDHA |
| `data/docking/00_invalid_run_wrong_box.tar.gz` | The discarded first run, kept as the record of the box error described in Methods |
| `data/boltz2/` | Four co-folded CIF models and the rolling `batch_summary.csv` |
| `structures/AF-A0A6P6RRJ7-F1_monomer.*` | The AlphaFold model, B-factor column is pLDDT |
| `structures/Cyclospora_LDH_tetramer.pdb` | Tetramer built on the 5W8J assembly |
| `structures/gnina_receptor_*.pdb` | The two single chains used as docking receptors |
| `structures/human_LDH*.pdb`, `PfLDH_1T2D_aligned.pdb` | Reference structures in the 5W8J frame |
| `images/` | The seven figures above |
| `Project_4_Brogden.pdf` | Full project report |

DeepFrag was run on the DeepFrag web server using the receptor and ligand files exported by notebook 02, so it has no notebook of its own. Pocketeer was likewise run through its web interface. Neither records a version string in its output.

## Author

Ayden Brogden

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

* Boucher JI, Jacobowitz JR, Beckett BC, Classen S, Theobald DL (2014). An atomic-resolution view of neofunctionalization in the evolution of apicomplexan lactate dehydrogenases. *eLife* 3:e02304. [DOI](https://doi.org/10.7554/eLife.02304)

* Wirth JD, Boucher JI, Jacobowitz JR, Classen S, Theobald DL (2018). Functional and structural resilience of the active site loop in the evolution of *Plasmodium* lactate dehydrogenase. *Biochemistry* 57:6434-6442. [DOI](https://doi.org/10.1021/acs.biochem.8b00913)

* Madern D, Cai X, Abrahamsen MS, Zhu G (2004). Evolution of *Cryptosporidium parvum* LDH from malate dehydrogenase by a recent gene duplication. *Mol Biol Evol* 21:489-497. [DOI](https://doi.org/10.1093/molbev/msh042)

* Zhu G, Keithly JS (2002). Alpha-proteobacterial relationship of apicomplexan lactate and malate dehydrogenases. *J Eukaryot Microbiol* 49:255-261. [DOI](https://doi.org/10.1111/j.1550-7408.2002.tb00532.x)

* Khrapunov S, Waterman A, Persaud R, Chang EP (2021). Structure, function, and thermodynamics of lactate dehydrogenases from humans and the malaria parasite *P. falciparum*. *Biochemistry* 60:3582-3595. [DOI](https://doi.org/10.1021/acs.biochem.1c00470)

* Li J, Cui Z, Qi M, Zhang L (2020). Advances in cyclosporiasis diagnosis and therapeutic intervention. *Front Cell Infect Microbiol* 10:43. [DOI](https://doi.org/10.3389/fcimb.2020.00043)

* Liu S, et al. (2016). Comparative genomics reveals *Cyclospora cayetanensis* possesses coccidia-like metabolism and invasion components but unique surface antigens. *BMC Genomics* 17:316. [DOI](https://doi.org/10.1186/s12864-016-2632-3)

* Cameron A, et al. (2004). Identification and activity of a series of azole-based compounds with lactate dehydrogenase-directed anti-malarial activity. *J Biol Chem* 279:31429-31439. [DOI](https://doi.org/10.1074/jbc.M402433200)

* Jumper J, et al. (2021). Highly accurate protein structure prediction with AlphaFold. *Nature* 596:583-589. [DOI](https://doi.org/10.1038/s41586-021-03819-2)

* Varadi M, et al. (2022). AlphaFold Protein Structure Database. *Nucleic Acids Res* 50:D439-D444. [DOI](https://doi.org/10.1093/nar/gkab1061)

* McNutt AT, et al. (2021). GNINA 1.0, molecular docking with deep learning. *J Cheminform* 13:43. [DOI](https://doi.org/10.1186/s13321-021-00522-2)

* Saberi Fathi SM, Tuszynski JA (2014). A simple method for finding a protein's ligand-binding pockets. *BMC Struct Biol* 14:18. [DOI](https://doi.org/10.1186/1472-6807-14-18)

* Green H, Koes DR, Durrant JD (2021). DeepFrag, a deep convolutional neural network for fragment-based lead optimization. *Chem Sci* 12:8036-8047. [DOI](https://doi.org/10.1039/d1sc00163a)

* Passaro S, et al. (2025). Boltz-2, towards accurate and efficient binding affinity prediction. Preprint. [DOI](https://doi.org/10.1101/2025.06.14.659707)

* Kunzmann P, et al. (2023). Biotite, new tools for a versatile Python bioinformatics library. *BMC Bioinformatics* 24:236. [DOI](https://doi.org/10.1186/s12859-023-05345-6)

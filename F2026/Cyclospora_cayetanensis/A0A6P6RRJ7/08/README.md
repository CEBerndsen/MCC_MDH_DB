# L-lactate dehydrogenase from *Cyclospora cayetanensis*

**UniProt accession:** A0A6P6RRJ7

## Description of the protein

L-lactate dehydrogenase (LDH) utilizes the NAD⁺/NADH cofactors to catalyze the reversible reaction between pyruvate and lactate. In the reduction of pyruvate to lactate, NADH is oxidized to NAD⁺, enabling glycolysis to continue when other reactions will not generate sufficient NAD⁺. LDH does not contribute directly to ATP production but aids in ATP production via glycolysis (Jakubowski & Flatt, n.d., Section 13.2).

The target protein for this project was predicted L-lactate dehydrogenase from *Cyclospora cayetanensis* (UniProt, n.d., A0A6P6RRJ7). Cyclospora is a parasite that causes cyclosporiasis. In a previous project, potential residues important in substrate binding and catalysis were found: Arg100, Arg163, His187, and Asn132 (Gibson, 2026). Since humans also have LDH, it is important that our inhibitor have little inhibitory effect on human LDH. For this project, we aimed to look at the differences between human and parasite LDH and then create a compound that binds preferentially to Cyclospora LDH.

![Annotated predicted Cyclospora LDH dimer](images/cyclospora_LDH_dimer_annotated.png)

**Figure 1.** Predicted dimer of Cyclospora LDH. Chain A is colored green and Chain B is colored orange. Each chain consists of 330 amino acids. Met1 and Lys330 represent the N- and C-termini, while an alpha helix and beta strand are also labeled.

## Comparison of the protein with the human isoforms

Cyclospora LDH was aligned to the human isoforms LDHA, LDHB, and LDHC using sequences from UniProt (n.d.). Human LDHD was not included because it catalyzes reactions involving D-lactate instead of L-lactate. All four sequences were similar in length. The human isoforms were also more similar to each other than to Cyclospora LDH. Conserved regions were found in all of the proteins. A portion of the glycine-rich N-terminal region involved in binding the cofactor was also found to be conserved. Variations in sequence and amino acids were also found, especially at the termini and in several areas within the protein (Figure 2).

![Multiple sequence alignment](images/alignment.png)

**Figure 2.** Cyclospora LDH aligned to the human isoforms LDHA, LDHB, and LDHC. Green indicates conserved regions in the sequences. Gaps and substitutions in the alignment indicate variations between the proteins.

The predicted dimer of Cyclospora was superimposed onto the human tetramers found in the RCSB Protein Data Bank (n.d.). For each superposition in Mol*, only Chain A was used. Human LDHA had the lowest RMSD at 3.76 Å, then LDHC at 4.21 Å and LDHB at 4.44 Å. Several beta sheets and alpha helices were in similar locations. However, there were variations in the loops and other areas of the proteins. These variations, as well as variations in amino acids, could affect the chemical properties and shape of the binding pockets for these proteins.

| Protein | UniProt ID | Sequence length (amino acids) | Chain A RMSD (Å) |
|---|---|---:|---:|
| Cyclospora LDH | A0A6P6RRJ7 | 330 | - |
| Human LDHA | P00338 | 332 | 3.76 |
| Human LDHB | P07195 | 334 | 4.44 |
| Human LDHC | P07864 | 332 | 4.21 |

![Structural comparisons of Cyclospora LDH with the human isoforms](images/ldh_structural_superpositions.png)

**Figure 3.** Superimposed structures of Cyclospora LDH and the human LDH isoforms. Cyclospora LDH is colored blue. Human LDHA (left), LDHB (middle), and LDHC (right) are colored orange, green, and purple, respectively. For each superposition, only Chain A was used. The other chains were included to show the differences between the larger protein structures.

## Predicted druggable site

Initially, binding pockets were found in the multimeric proteins using Pocketeer. The top-ranked pocket in the Cyclospora dimer was Pocket 6 with a value of 0.981 for the ranking, a predicted volume of 5,421.38 Å^3, and involving residues from both chains in the dimer. Further analyses were done using the monomeric proteins because the provided GNINA workflow used only one chain.

The top-ranked pocket in the Cyclospora monomer was Pocket 2. This pocket contained the same 59 residues as Pocket 2 on Chain A of the original dimer. This pocket was not the top-ranked pocket at the dimer interface. The area around this pocket involved beta strands, alpha helices, and loops.

![Annotated Cyclospora dimer pockets](images/cyclospora_dimer_pockets_annotated.png)

![Predicted monomer pocket comparison](images/pocketeer_monomer_comparison_annotated.png)

**Figure 4. Predicted binding pockets using Pocketeer. (First image)** The three highest-ranked pockets in the Cyclospora dimer. Pocket 6 (red) is at the dimer interface. Pocket 1 (orange) is on Chain B, and Pocket 2 (blue) is on Chain A and matches the selected pocket in the monomer. (Second image) The three highest-ranked pockets in monomeric Cyclospora LDH (top left), LDHA (top right), LDHB (bottom left), and LDHC (bottom right). The first-, second-, and third-ranked pockets are shown as red, orange, and blue spheres, respectively.

| Protein | Pocket | Pocketeer score | Volume (Å^3) | Residues |
|---|---:|---:|---:|---:|
| Cyclospora LDH | 2 | 0.974 | 6,920.50 | 59 |
| Human LDHA | 9 | 0.924 | 5,031.38 | 46 |
| Human LDHB | 4 | 0.890 | 3,526.38 | 38 |
| Human LDHC | 3 | 0.928 | 5,859.75 | 47 |

The chosen Cyclospora pocket had the largest predicted volume and involved the most residues. This pocket also had 28 hydrophobic and 9 acidic residues compared to 19 and 4 hydrophobic and acidic residues for each of the chosen human pockets. However, several residues involved in the function of LDH were also conserved, including the catalytic histidine and arginine involved in substrate binding.

These results show that while the overall proteins are similar, there are differences in the composition and size of the binding pockets. However, the independently ranked pockets do not have to be in the same area of the protein. The docking regions could also involve adjacent pockets. Therefore, these results do not indicate that the chosen binding pocket is specific to Cyclospora LDH.

## GNINA data

### Relevant interaction data

Using Mol*, predicted interactions between the final molecule and each protein were viewed. Four direct interactions between the ligand and protein were found for Cyclospora LDH. Two direct interactions were found for both LDHA and LDHC. No direct interactions were found for LDHB using the current settings.

| Protein | Residue(s) | Distance (Å) | Observation |
|---|---|---|---|
| Cyclospora LDH | Asp40 | 3.01, 3.15, 3.32 | Displayed contacts |
| Cyclospora LDH | Gly86 | 3.18 | Displayed contact |
| Cyclospora LDH | Gly18 | - | Nearby residue |
| Human LDHA | Gly28 | 3.01 | Displayed contact |
| Human LDHA | Thr94 | 3.10 | Displayed contact |
| Human LDHA | Gly96 | - | Nearby residue |
| Human LDHB | Arg107, Pro140, His194 | - | Nearby residues; no direct contacts displayed |
| Human LDHC | Asp167 | 2.92 | Displayed contact |
| Human LDHC | Val235 | 2.94 | Displayed contact |
| Human LDHC | Ile242 | - | Nearby residue |

![Final GNINA interaction comparison](images/gnina_final_interactions_comparison.png)

**Figure 5.** Predicted interactions between the final molecule and the four LDH proteins. Cyclospora LDH (blue) is on the upper left, LDHA (orange) is on the upper right, LDHB (green) is on the lower left, and LDHC (purple) is on the lower right. Orange represents ligand carbon atoms, teal represents protein carbon atoms, blue represents nitrogen atoms, red represents oxygen atoms, and light green represents fluorine. The dashed lines with distances represent predicted noncovalent interactions. Also labeled are nearby residues.

Several of the predicted interactions involved the oxygen and nitrogen atoms of the urea in the ligand. Protein backbone atoms were involved in the interactions with valine and glycine instead of their nonpolar side chains. Variations in residues around the ligand and in the orientation caused different predicted interactions with the various proteins. However, the lack of direct interactions with LDHB does not indicate that the molecule cannot bind to this protein.

### Initial molecule bound to Cyclospora LDH

Using GNINA, 19 molecules were screened. Picolinate had the best docking interaction at -5.587 kcal/mol. Phenylurea had the second-best docking interaction at -5.490 kcal/mol. However, phenylurea had a higher CNN pose score (0.747) compared to picolinate’s (0.707). For this reason, phenylurea was chosen to continue with the process. Phenylurea has a urea group containing oxygen and nitrogen which can participate in hydrogen bonding and an aromatic group which can participate in nonpolar interactions. The initial phenylurea pose showed measured contacts with Gly86 and Asp40. Six contact distances were measured for picolinate, and Gly18, Ile20, Gly21, and Thr84 are labeled in its binding region (Figure 6). Further interactions involving specific residues were also looked at for the final molecule.

![Initial phenylurea interactions](images/phenylurea_initial_interactions.png)

![Initial picolinate interactions](images/picolinate_initial_interactions.png)

**Figure 6.** Predicted interactions of the initial GNINA molecules. Phenylurea (first image) and picolinate (second image) are shown in Cyclospora LDH (blue). Ligand carbon atoms are orange, and protein carbon atoms are teal. Selected residues and measured contact distances (Å) are labeled.

### DeepFrag and GNINA workflow

Three rounds of DeepFrag and GNINA were performed. The first two derivatives created from the first round resulted in an improved docking interaction compared to the original phenylurea. For the second round, neither derivative had an improved docking interaction compared to the original molecule used. However, for the third round, the docking interaction of the molecules was the best out of all the molecules studied.

![DeepFrag chemical structures](images/ldh_deepfrag_structures.png)

**Figure 7.** Molecules created for the three DeepFrag rounds. The top row, left to right, shows Iteration 1 Rank 1, Iteration 1 Rank 2, and Iteration 2 from Rank 1. The bottom row, left to right, shows Iteration 2 from Rank 2 and Iteration 3 Rank 1, the final molecule.

| Molecule | GNINA affinity (kcal/mol) | CNN pose | CNN affinity (pK) | CNN VS |
|---|---:|---:|---:|---:|
| Original phenylurea | -5.490 | 0.747 | 3.415 | 2.552 |
| Iteration 1, Rank 1 | -5.832 | 0.716 | 3.677 | 2.633 |
| Iteration 1, Rank 2 | -5.742 | 0.719 | 3.864 | 2.778 |
| Iteration 2, from Rank 1 | -5.734 | 0.644 | 3.910 | 2.517 |
| Iteration 2, from Rank 2 | -5.534 | 0.418 | 3.741 | 1.562 |
| Iteration 3, Rank 1 | -7.151 | 0.589 | 4.584 | 2.699 |

The predicted docking affinity became more favorable by about 1.661 kcal/mol from the original molecule to the final molecule. However, the CNN pose score decreased from 0.747 to 0.589, indicating less confidence in the predicted binding orientation for the final molecule. The final molecule had the best docking affinity and CNN affinity out of all the molecules in the cumulative screening for Cyclospora. However, this molecule did not have the highest CNN pose or CNN VS scores. Therefore, not all predicted bindings were improved by these changes.

![Iteration 1 GNINA complex](images/iteration1_rank1_closeup.png)

![Iteration 2 GNINA complex](images/iteration2_from_rank1_closeup.png)

![Iteration 3 GNINA complex](images/iteration3_rank1_closeup.png)

**Figure 8.** Representative predicted GNINA complexes from iterations 1, 2, and 3, in order. Cyclospora LDH is blue and the ligand is orange.

### Human and non-human proteins bound to the final molecule

![Cyclospora GNINA final complex](images/iteration3_rank1_closeup.png)

![Human LDHA GNINA final complex](images/human_LDHA_gnina_final_closeup.png)

![Human LDHB GNINA final complex](images/human_LDHB_gnina_final_closeup.png)

![Human LDHC GNINA final complex](images/human_LDHC_gnina_final_closeup.png)

**Figure 9.** Final GNINA complexes of Cyclospora LDH (blue), human LDHA (orange), human LDHB (green), and human LDHC (purple), respectively. The Cyclospora ligand is orange and the human complex ligands are red.

![GNINA and Boltz2 final complex comparison](images/gnina_boltz2_superposition_comparison.png)

**Figure 10.** Superpositions of the final GNINA and Boltz2 complexes. The upper left, upper right, lower left, and lower right represent Cyclospora LDH, LDHA, LDHB, and LDHC, respectively. The GNINA complexes have blue proteins and orange ligands, while the Boltz2 complexes have red ligands and green proteins.

### Final affinities

| Protein | GNINA affinity (kcal/mol) | CNN pose | CNN affinity (pK) | CNN VS |
|---|---:|---:|---:|---:|
| Cyclospora LDH | -7.151 | 0.589 | 4.584 | 2.699 |
| Human LDHA | -6.868 | 0.536 | 4.524 | 2.427 |
| Human LDHB | -7.070 | 0.617 | 4.606 | 2.841 |
| Human LDHC | -6.084 | 0.675 | 4.618 | 3.116 |

| Protein | Boltz2 confidence | Ligand ipTM | Affinity value | Binding probability score | Protein RMSD (Å) |
|---|---:|---:|---:|---:|---:|
| Cyclospora LDH | 0.895 | 0.860 | 1.188 | 0.287 | 1.71 |
| Human LDHA | 0.950 | 0.905 | 1.231 | 0.280 | 1.44 |
| Human LDHB | 0.926 | 0.900 | 1.136 | 0.339 | 1.28 |
| Human LDHC | 0.913 | 0.830 | 1.534 | 0.313 | 1.19 |

Affinity values represent predicted log10(IC50 in µM), with lower values indicating more favorable predicted affinity. Binding probability scores are from the original Boltz2 outputs. RMSD values refer to the superposition of the protein structures, not the ligands.

Cyclospora LDH had the best predicted docking interaction using GNINA. LDHB also had a similar docking interaction at -7.070 kcal/mol. LDHB and LDHC also had higher CNN affinity and CNN VS scores than Cyclospora LDH. Therefore, these results do not indicate a preferential binding to the parasite.

All four LDHs had relatively high structural confidence values from Boltz2. The binding probability values, however, were all less than 0.35. LDHB also had both a higher binding probability and a more favorable predicted affinity than Cyclospora LDH.

## Conclusions and key takeaways

The protein structures did show a good match; however, the predicted locations for the ligands did vary between Boltz2 and GNINA. In LDHA and Cyclospora LDH, the ligands were in similar locations, but in LDHB and LDHC, the locations were more distinctly different. This could be because GNINA used docking windows, whereas Boltz2 predicted the complexes without using the docking windows.

The final compound showed a better predicted binding affinity than phenylurea. Yet, neither the binding affinities nor the comparisons of the structures were adequate to show that this compound is selective for Cyclospora LDH. To find out if this compound in fact binds, inhibits the enzyme, and is selective for the parasite, experimental data would have to be obtained.

## Author

Matthew Gibson - CHEM 361, James Madison University

## License

[![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a [Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg

## References

- **Jakubowski, H., & Flatt, P. (n.d.). Fundamentals of Biochemistry. Biology LibreTexts. Chapter 13: Glycolysis, Gluconeogenesis, and the Pentose Phosphate Pathway.** https://bio.libretexts.org/Bookshelves/Biochemistry/Fundamentals_of_Biochemistry_(Jakubowski_and_Flatt) 

  Sections 13.1 and 13.2 detail the process of glycolysis, the role of lactate dehydrogenase, and the regeneration of NAD⁺. These sections were also utilized to describe the possible impacts of inhibiting LDH on metabolism.

- **UniProt. (n.d.). Lactate dehydrogenase protein entries.** Cyclospora LDH: A0A6P6RRJ7; Human LDHA: P00338; Human LDHB: P07195; Human LDHC: P07864; https://www.uniprot.org/ 

  The protein sequences and accession numbers utilized in the binding and pocket predictions and sequence alignments came from UniProt. Previously acquired data were utilized to find possible LDH active-site residues.

- **RCSB Protein Data Bank. (n.d.). Human lactate dehydrogenase structures.** LDHA: https://www.rcsb.org/structure/4L4R; LDHB: https://www.rcsb.org/structure/7DBK; LDHC: https://www.rcsb.org/structure/8ZKJ 

  The human LDHs were acquired from these entries to be utilized in structural superimpositions, binding pocket predictions and molecular docking.

- **Gibson, M. (2026). L-Lactate Dehydrogenase Individual Project #3. CHEM 361, James Madison University.** 

  From the previous individual assignment, data on the predicted structure, catalytic site, and amino acids important for binding to the cofactor and substrate for Cyclospora LDH were utilized.

- **Berndsen, C. (2026c). Individual Project 4: Sequence alignment and Pocketeer Colabs. CHEM 361 course materials.** 

  The Colabs were utilized to find possible binding sites and to compare the sequences for the proteins. The data from the Pocketeer files included the composition of amino acids, size, scores, and location of the predicted binding sites.

- **Berndsen, C. (2026b). Individual Project 4: GNINA screening Colab, fragment library, and Pocketeer-GNINA-DeepFrag walkthrough. CHEM 361 course materials.** 

  Data were utilized to analyze the phenylurea derivatives, perform the initial fragment search, and analyze the final compound’s predicted interactions with the four LDHs. The affinity and CNN values used in this assignment were acquired from the ranking files from the initial and subsequent screenings.

- **DeepFrag. (n.d.). Molecular modification program and Project 4 outputs.** 

  DeepFrag was used to create derivatives of phenylurea throughout three iterations. The created compounds, their scores, and SMILES are all stored in the project data folder.

- **Berndsen, C. (2026a). Boltz2 Batch CSV Colab. CHEM 361 course materials.** 

  This Colab was used to predict the final ligand-protein complexes and their binding properties. The batch summary and JSON files contained the affinity and confidence values, while the CIF files contained the predicted structures.

- **Mol*. (n.d.). Molecular visualization and analysis program.** https://molstar.org/viewer/ 

  Structures of the proteins and ligands were viewed using Mol*. Protein structures were superimposed. Predicted noncovalent interactions were identified, and distances were measured. Figures were created using Mol*.

- **OpenAI. (2026). ChatGPT.** https://chatgpt.com/

  During the DeepFrag and GNINA processes, ChatGPT was used to create a project list and to keep track of the molecules, files, and results.

  The following prompts are paraphrased summaries of requests made during the project.

  **Prompt 1:** Help me create a checklist for this project using the instructions and rubric provided by my professor.

  **Summary of response:** ChatGPT organized the project into different steps based on the provided instructions.

  **Use of information:** The checklist was used to keep track of completed tasks and determine what steps still needed to be completed.

  **Prompt 2:** What files do I need to save from GNINA and DeepFrag, and where should I put them?

  **Summary of response:** ChatGPT provided suggestions for organizing the output files, Colabs, molecule files, and screening results.

  **Use of information:** This information was used to organize the project data in OneDrive and keep track of the molecules and results throughout the different iterations.

  **Prompt 3:** Do these Mol* pictures look good, and what should I label in them?

  **Summary of response:** ChatGPT provided suggestions for coloring, labeling, and formatting the molecular structures and assisted with checking figure annotations.

  **Use of information:** These suggestions were used when creating and organizing the figures included in the report.

  **Prompt 4:** Use these numbers and create a table with them in this format.

  **Summary of response:** ChatGPT organized the numerical results into tables using the requested format.

  **Use of information:** The tables were used to present the numerical results in the report.

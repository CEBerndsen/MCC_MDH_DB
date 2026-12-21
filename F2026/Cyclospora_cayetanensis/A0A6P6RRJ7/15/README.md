# Project 4: Structure-Based Inhibitor Development

**Author:** Samantha Steele  
**Course:** CHEM 361 Biochemistry I  
**Professor:** Dr. Chris Berndsen  
**Institution:** James Madison University  
**Date:** December 11, 2026  
**Organism:** *Cyclospora cayetanensis*  
**Protein:** L-lactate dehydrogenase (LDH)  
**UniProt Accession:** A0A6P6RRJ7  

---

## Project Description

The apicomplexan parasite *Cyclospora cayetanensis* causes cyclosporiasis, an intestinal infection acquired through the consumption of contaminated food or water. My protein (A0A6P6RRJ7) was initially examined as malate dehydrogenase (MDH), though subsequent analyses supported its identification as L-lactate dehydrogenase (LDH).

LDH catalyzes the reversible interconversion of pyruvate and L-lactate. When pyruvate is reduced, NAD+ is regenerated, which is needed for glycolysis. Therefore, inhibiting LDH could potentially interfere with the parasite's redox balance and energy metabolism.

The aim of Project 4 was to take the results from Projects 2 and 3 and use them to develop a potential inhibitor of the parasite LDH and to see whether the differences between the parasite and human LDHs would allow for selective inhibition.

## Computational Methods

The following resources were utilized throughout the project:

1. **UniProt:** Obtained the amino acid sequences and functional annotations of the parasite and human LDHs.[^1]

2. **AlphaFold3 and RCSB PDB:** Obtained predicted and experimentally determined protein structures for structural comparisons.

3. **Biotite:** Aligned the parasite and human LDH sequences to identify conserved and nonconserved regions.[^2]

4. **Mol\*:** Performed structural superpositions and examined ligand positioning and potential noncovalent interactions.

5. **Pocketeer:** Identified potential binding pockets, associated residues, pocket volumes, and docking coordinates.[^3]

6. **GNINA:** Screened the initial fragment library, evaluated the derivatives, and compared the predicted binding of the final compound across parasite and human proteins.[^4][^5]

7. **DeepFrag:** Identified potential chemical modifications to purine throughout two iterations of derivatization.[^6]

8. **Boltz2:** Predicted protein-ligand complexes and binding affinities to further evaluate the potential selectivity of the final derivative.[^7][^8]

Additionally, the molecular dynamics, PROPKA, and AlphaFill results obtained during Projects 2 and 3 were incorporated to examine the flexibility and chemical characteristics of the binding region.

## Primary Findings

### Sequence and Structural Comparisons

| Protein | Length (AA) | Sequence Identity (%) | Mol* RMSD (Å) |
|---|---:|---:|---:|
| Parasite LDH | 330 | - | - |
| Human LDHA | 332 | 34.08 | 3.79 |
| Human LDHB | 334 | 33.12 | 4.40 |
| Human LDHC | 332 | 35.69 | 3.80 |
| Human LDHD | 484 | 29.27 | 19.36 |

Despite relatively low sequence identities, the parasite and human L-LDH proteins retained similarities throughout their tertiary structures and conserved several residues associated with catalysis. Human LDHD exhibited considerably greater structural differences.

![Sequence alignment of parasite and human LDHs](images/alignment_(1).png)

### Binding-Pocket Identification

Pocketeer identified 20 potential binding pockets within the predicted parasite dimer. Pocket 5 received the highest prediction score and contained several residues previously associated with ligand binding and catalysis.

| Protein | Pocket ID | Prediction Score | Volume (Å³) | Residues |
|---|---:|---:|---:|---:|
| Parasite LDH | 5 | 0.916 | 3541.63 | 36 |
| Human LDHA | 9 | 0.924 | 5031.38 | 46 |
| Human LDHB | 4 | 0.890 | 3526.38 | 38 |
| Human LDHC | 3 | 0.928 | 5859.75 | 47 |

Important residues associated with the parasite binding region included Asn132, Asp160, Arg163, and His187. Differences in the surrounding residues, particularly Met155, Met191, and Lys227, could potentially be exploited during selective inhibitor development.

![Location of Pocket 5 within the parasite LDH dimer](images/Pocket5_Dimer_Overview.png)

### Fragment Screening and Derivatization

An initial library of 19 fragments was screened using GNINA. Purine was selected based on a combination of its predicted docking affinity, CNN pose score, and CNN affinity.

Purine subsequently underwent two iterations of derivatization using DeepFrag.

| Selected Compound | GNINA Affinity (kcal/mol) | CNN Pose Score |
|---|---:|---:|
| Purine | -4.554 | 0.869 |
| purine_DF1_rank3 | -6.790 | 0.444 |
| purine_DF2_rank2 | -7.468 | 0.669 |

Derivatization improved the predicted docking affinity by approximately 2.914 kcal/mol, though the final CNN pose score remained below that of the original purine fragment.

**Final compound:** purine_DF2_rank2

**SMILES:** `[C@]1(O)(C(=O)Nc2c1cccc2)c1c(nc2-c(ncn2)[nH]1)CC`

![Predicted interactions between purine and parasite LDH](images/GNINA_Initial_Purine_Interactions.jpeg)

### Selectivity of the Proposed Inhibitor

| Protein | GNINA Affinity (kcal/mol) | CNN Pose Score | Boltz2 Affinity | Boltz2 Binding Probability (%) |
|---|---:|---:|---:|---:|
| Parasite LDH | -6.850 | 0.589 | 1.095 | 24.70 |
| Human LDHA | -7.495 | 0.691 | 1.651 | 21.50 |
| Human LDHB | -7.853 | 0.325 | 1.739 | 31.82 |
| Human LDHC | -7.114 | 0.416 | 1.477 | 29.73 |
| Human LDHD | N/A | N/A | 1.086 | 34.90 |

The GNINA selectivity results were obtained from separate docking runs rather than the derivatization runs. Boltz2 affinity values are expressed as log10(IC50 in micromolar), with lower values indicating more favorable predicted affinity.

Although derivatization improved the predicted docking affinity, the GNINA and Boltz2 results did not consistently demonstrate preferential binding to the parasite. Furthermore, the predicted binding probabilities were relatively low for all five proteins.

Consequently, the results do not establish that the final compound is a selective inhibitor.

## Conclusion

If the final compound is inhibiting the parasite's LDH it could be interfering with NAD+ regeneration and thus limiting ATP production via glycolysis. I wouldn't really consider purine_DF2_rank2 as a particularly good therapeutic at this stage though as the computational results didn't show any real parasite selectivity. Futhur research should compare the experimentally determined IC50S for the parasite and the human LDHs.

## Data Organization

The data folder contains the computational inputs, outputs, and notebooks used throughout the project.

| Folder | Description |
|---|---|
| `data/AF3/` | AlphaFold3-predicted parasite LDH structure. |
| `data/alphafill/` | AlphaFill structure and ligand metadata obtained during Project 3. |
| `data/uniprot/` | Parasite and human protein sequences and associated structural files. |
| `data/RCSB/` | Experimentally determined human LDHA, LDHB, and LDHC structures. |
| `data/colab_1/` | Biotite sequence alignment notebook. |
| `data/colab_2/` | Molecular dynamics outputs from Project 2, including RMSD and RMSF data. |
| `data/propka/` | Predicted pKa values obtained during Project 3. |
| `data/pocketeer/` | Binding-pocket predictions, associated residues, pocket volumes, docking coordinates, and notebooks. |
| `data/deepfrag/` | Receptor and ligand files, growing-point coordinates, and proposed chemical modifications for both iterations. |
| `data/gnina/` | Fragment libraries, redocking results, final selectivity results, and computational notebooks. |
| `data/boltz2/` | Boltz2 notebook and archived structural and affinity predictions. |
| `data/molstar/` | Saved Mol* structural alignment and ligand visualization sessions. |
| `images/` | Structural alignments, binding-pocket visualizations, ligand interactions, and derivatization images. |

### GNINA Data

The GNINA analyses were separated according to the stage of inhibitor development.

- `initial_screening/`: Original fragment library.
- `02_Iteration_1_Redocking/`: Docking results from the first DeepFrag iteration.
- `03_Iteration_2_Redocking/`: Docking results from the second DeepFrag iteration.
- `final_comparison/`: Final docking comparisons for the parasite and human LDHA, LDHB, and LDHC.

The docking archives contain the predicted ligand poses, receptor structures, and screening leaderboards.

The original initial-screening leaderboard was not located in the archived data at the time of this README's preparation.

### DeepFrag Data

- `iteration_01/`: Original purine receptor and ligand files, selected growing point, proposed modifications, and DeepFrag scores.
- `iteration_02/`: Receptor and ligand files from the selected first-iteration derivative, second growing point, proposed modifications, and DeepFrag scores.

### Previous Projects

Results from Projects 2 and 3 were incorporated into Project 4 to provide additional evidence for the selection and analysis of the parasite's binding region.

- **Project 2:** Protein structure, molecular dynamics, RMSD, RMSF, and noncovalent interactions.
- **Project 3:** AlphaFill predictions, natural ligand-binding models, PROPKA results, and catalytic residues.

## Images and Figures

The following images were used in the preparation of the individual Project 4 report:

| Figure | Description |
|---|---|
| Figure 1 | Multiple sequence alignment of parasite and human LDHs. |
| Figure 2 | Structural superpositions of parasite LDH with human LDHA, LDHB, LDHC, and LDHD. |
| Figure 3 | Location and local structure of parasite Pocket 5. |
| Figure 4 | Annotated RMSF graph adapted from Project 3 using Project 2 molecular dynamics data. |
| Figure 5 | Pocketeer-predicted human LDH binding pockets. |
| Figure 6 | Predicted interactions between purine and parasite LDH. |
| Figure 7 | DeepFrag growing points and proposed chemical modifications from both iterations. |
| Figure 8 | Structural comparisons of GNINA and Boltz2 protein-ligand complexes. |

Original images are stored in the `images/` folder. Figure 4 was adapted from the individual Project 3 report.

## References

### Computational References

[^1]: UniProt Consortium. (2025). UniProt: The Universal Protein Knowledgebase in 2025. Nucleic Acids Research, 53, D609-D617. https://www.uniprot.org/

[^2]: Kunzmann, P., et al. (2023). Biotite: New tools for a versatile Python bioinformatics library. BMC Bioinformatics, 24, 236. https://doi.org/10.1186/s12859-023-05345-6

[^3]: Le Guilloux, V., Schmidtke, P., & Tuffery, P. (2009). Fpocket: An open source platform for ligand pocket detection. BMC Bioinformatics, 10, 168. https://doi.org/10.1186/1471-2105-10-168

[^4]: McNutt, A. T., et al. (2021). GNINA 1.0: Molecular docking with deep learning. Journal of Cheminformatics, 13, 43. https://doi.org/10.1186/s13321-021-00522-2

[^5]: Saberi Fathi, S. M., & Tuszynski, J. A. (2014). A simple method for finding a protein's ligand-binding pockets. BMC Structural Biology, 14, 18. https://doi.org/10.1186/1472-6807-14-18

[^6]: Green, H., et al. (2021). DeepFrag: A deep convolutional neural network for fragment-based lead optimization. Chemical Science, 12, 8036-8047. https://doi.org/10.1039/D1SC00163A

[^7]: Passaro, S., et al. (2025). Boltz-2: Towards accurate and efficient binding affinity prediction. bioRxiv. https://doi.org/10.1101/2025.06.14.659707

[^8]: Wohlwend, J., et al. (2024). Boltz-1: Democratizing biomolecular structure prediction. bioRxiv. https://doi.org/10.1101/2024.11.19.624167

The sequence alignment figure was generated using Matplotlib:

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. Computing in Science & Engineering, 9(3), 90-95. https://doi.org/10.1109/MCSE.2007.55

Python and Pandas were utilized within the computational notebooks for data processing and organization.

- Python: https://docs.python.org/3/
- Pandas: https://pandas.pydata.org/

### Resources

- [UniProt](https://www.uniprot.org/)
- [NCBI Gene](https://www.ncbi.nlm.nih.gov/gene/34620608)
- [RCSB Protein Data Bank](https://www.rcsb.org/)
- [AlphaFold Database](https://alphafold.ebi.ac.uk/)
- [AlphaFold Server](https://alphafoldserver.com/)
- [AlphaFill](https://alphafill.eu/)
- [Mol*](https://molstar.org/)
- [Pocketeer](https://pocketeer.readthedocs.io/)
- [PubChem](https://pubchem.ncbi.nlm.nih.gov/)
- [GNINA](https://github.com/gnina/gnina)
- [DeepFrag](https://durrantlab.pitt.edu/deepfrag/)
- [Boltz](https://github.com/jwohlwend/boltz)

Additional biological literature and annotated references are included in the individual Project 4 report.

## Artificial Intelligence Use

**Resource:** ChatGPT (OpenAI, 2026)
https://chatgpt.com/

### Representative Prompts

- "Instruct me clearly on how to create and organize my README file, including how to format and input text, tables, images, citations, and file paths using Markdown."


### Summary and Application

I used ChatGPT to learn how to create, organize, and format my README file in Markdown. Specifically, it provided instructions on adding text, images, tables, citations, and file paths, and helped me adapt information from my Project 4 report into the README format.

## Acknowledgments

The Pocketeer and GNINA computational notebooks were developed by Dr. Chris Berndsen at James Madison University in 2026 using LLMs.

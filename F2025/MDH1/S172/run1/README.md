## Human MDH1
## Uniprot number: P40925 
## Variation: 153


## Description
Malate dehydrogenase (MDH) is an enzyme that plays a key role in cellular respiration and overall energy production. Each reaction using this enzyme converts malate to oxaloacetate which then converts the outputs from the citric acid cycle, NAD+, into NADH, which will then be used in ATP Synthesis. The human body has two MDH genes, MDH1 and MDH2. Both enzymes are similar in structure and function.¹ MDH1 takes place in the cytosol, while MDH2 takes place in the mitochondria. In the cytosol, MDH1 participates in the malate-aspartate shuttle that transports electrons from NADH, generated during glycolysis, into the mitochondria for ATP synthesis.² MDH2 participates directly in the citric acid cycle in the mitochondria, converting NAD+ into NADH.³ 

MDH is highly effected by its biochemistry. The active site is the most important part because that is where the malate binds. The chemistry of the surrounding amino acids creates ideal binding for the malate. One important enzyme is HIS 187. It’s side chain can act as both a proton donor and acceptor at physiological pH, which allows it to act in the reversible conversion of malate to oxaloacetate.⁴ Since the MDH enzyme works closely with metabolism, it has be linked to many metabolic disorders and others.¹ 

1. image of the unmodified site
![alt text](images/unmodified_site.png)

2. image of modification site
![alt text](images/modified_site.png)

3. image of mimic site
![alt text](images/mimic_site.png)


## Effect of the sequence variant and PTM on MDH dynamics

1. Image of aligned PDB files (no solvent)
![alt text](images/aligned_pdb.png)

2. Image of the site with the aligned PDB files (no solvent)
![alt text](images/aligned_ligand.png)

3. Annotated RMSF plot showing differences between the simulations
![alt text](images/rmsf_plot.png)

RMSF values were given and compared to the unmodified RMSF values. The unmodified plot has high spikes around 100 and 450. The mimic has high spikes around 200 and 550. The spike in the unmodified around 100 could be reflected onto ARG98 while the 450 spike does not relate to any of the amino acids in the modification site or active site. The high spike at 200 in the mimic could be reflected on HIS187 and HIS 253. High spikes in the RMSF plot indicate that there was high mobilility in that region which can lead to changes in the structure. This can be seen in the different locations of ARG97/98 in the two structures, unmodified and mimic, which caused different types of weak interactions. ARG98 is in a region of a long stretch of loops, which are generally more flexible, as well as HIS187. HIS253 is on a helix which is generally more flexible. Looking at a closer look to see the specific RMSF value at each specific amino acid to see the change between the unmodified and the mimic. In the modification site, there was no significant change in the RMSF values.	The RMSF values for the active site were had a bit more variation. The only amino acid with a notable change was ARG98. The larger change in amino acid 98 is justified because it is on a loop, which is more flexible, as well as in the region of high flexibility in the plots. Additionally, there were significant changes in pKa throughout the structures. In the modification site, there were changes at site 153 and 253 (Table 3). While the structure is very similar at 253, the pKa change could be justified by the changing environment, specifically the change from ASP153 to SER153.  

4. Annotated plots of pKa for the key amino acids
![alt text](images/ARG98_pKa.png)
![alt text](images/HIS187_pKa.png)

The other significant change in pKa was at ARG98 (Table 4). This is justified structurally by the change in location of ARG98. This change in pKa also affected the weak interactions in that area which could have caused the loss of the ionic bond in the mimic model. This significant change could lead to the loss of function of the active site in the mimic model. The loss of function in the active site could lead to drops of protons within the mitochondria and affect overall cell function. The other amino acids had no significant change in pKa which justifies why most if the structure is similar between the unmodified and the mimic.  

5. If needed, show ligand bound images and how modification affects substrate binding
![alt text](images/unmodified_active.png)
![alt text](images/mimic_active.png)

The modification site can be seen just behind the active site, which potentially could suggest that the modification is altering the active site. These slight changes to the active site may overall affect the broader metabolic pathway. Since ARG98 is displaced in the mimic there are no ionic interactions between the HIS197 and the ARG98 it may inhibit the binding at the active site. If the binding is negatively affected then the MDH1 will no proceed with the forward reaction, and the protons will not travel into the mitochondria to help participate in ATP synthesis, causing dropped levels of ATP in the cell. 

Description of the data and changes

The authentic PTM and the mimic variant both have hydrogen bonds from ARG98 to HIS 187, however only the unmodified version has ionic bonds between ARG98 and HIS 187. They are structurally slightly significant as ARG is further away from the HIS. There are significant differences in RMSF and pKa values at location 98. Though the change in value is significant, there are only slight structural changes in the models. Although the ionic bond is not in the mimic model, the other amino acids and their weak interactions remain the same. While the slight change may affect the binding ability of the active site, the chance is low and the active site will most likely remain the same and the enzyme will function as normal.


## Comparison of the mimic and the authentic PTM

Structurally, the mimic and authentic PTM are similar. The RMSD values support minimal variation between the two, and the pKa plots show slight variations between the two. Overall, these two enzyme structures are similar and should function the same.

### Colab notebook links
![alt text](data/output_unmodified)
![alt text](data/output_mimic)


## Authors

Koya Chandler

## Deposition Date

12/05/2025

## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

1)	Uniprot. MDHC_HUMAN. UniProt. https://www.uniprot.org/uniprotkb/P40925/entry#function (accessed 2025-11-14).  

(2)	PubChem. MDH1 - malate dehydrogenase 1 (human). Nih.gov. https://pubchem.ncbi.nlm.nih.gov/gene/4190 (accessed 2025-11-20).  

(3)	PubChem. MDH2 - malate dehydrogenase 2 (human). Nih.gov. https://pubchem.ncbi.nlm.nih.gov/gene/4191 (accessed 2025-11-20).  

(4)	Kessler, A. T.; Raja, A. Biochemistry, Histidine. PubMed. https://www.ncbi.nlm.nih.gov/books/NBK538201/ (accessed 2025-11-23). 

(5)	ProtVar. EMBL-EBI ProtVar - Contextualising human missense variation. Ebi.ac.uk. https://www.ebi.ac.uk/ProtVar/query?search=P40925+S153G&annotation=functional-row-1 (accessed 2025-12-01). 
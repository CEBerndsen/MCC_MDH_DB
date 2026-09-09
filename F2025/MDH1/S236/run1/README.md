# Human Malate Dehydrogenase (MDH1)
# P40925
# 3


## Description

# Part 1 from Project 4 report outline (with citations as appropriate)

Malate Dehydrogenase (MDH) in humans exists in two forms. It is an enzyme that is critical for life, even down to the cellular level. MDH1 is the cytoplasmic isozyme, whereas MDH2 is the mitochondrial isozyme. MDH1 is involved in glycolysis and the malate-aspartate shuttle. MDH2 is a key enzyme in the citric acid cycle/Krebs cycle. The MDH enzyme is crucial in the aerobic respiration process, which is central to not just human life, but the majority of all life on earth. (Wolyniak, et al., 2024). MDH catalyzes the interconversion of malate to oxaloacetate (OAA) via reduction of NAD+ to NADH during the tricarboxylic acid (TCA) cycle. MDH plays a critical role in the malate-aspartate shuttle, which transports electrons that are produced in the cytoplasm during glycolysis. The electrons are transported from the cytoplasm into the mitochondrial matrix where they then undergo oxidative phosphorylation. (Berndsen & Bell, 2024)
MDH1 enables the catalysis of the reversible reaction of malate to oxaloacetate (OAA). When the reaction occurs in the forward direction it looks like: Malate + NAD+  oxaloacetate + NADH + H+. When the reaction occurs in the reverse direction it looks like: oxaloacetate + NADH + H+  Malate + NAD+. This reversible reaction is a key step in the malate-aspartate shuttle, which assists in the transport of NAD+/NADH between the cytosol and the mitochondria. Once in the mitochondria, the NAD+/NADH can then be used in the electron transport chain to produce ATP. This process is crucial for cellular energy metabolism, as well as maintaining a redox balance. (Peterson, et al., 2024)
Although the S236D MDH1 mimic has been previously studied, there is a lack of reliable literature/information available. Upon observation of the variants tab in UniProt, there were no findings revealed for S236D. However, there was an abstract that suggested that the phosphomimetic substitution for S236D led to a 2-fold decrease in specific activity. There were no other reliable sources that could be located for use in obtaining high quality information. (Narasimhan, et al., 2024)
The Location of MDH1 S236D modification is in the helix at ⍺7-⍺8. The position of the MDH1 S236D is at the dimer interface. Interactions along the interface are crucial for proper structure and enzyme activity. Disruptions in the dimer interface can perturb the overall enzymatic function. Using the sequence from UniProt, the residue numbers were slightly altered, reflecting S-236 being located at residue S-235. 
Mol*Viewer was used to determine the amino acid interactions at the modification site. This method assisted in determining what interactions occurred among all three states of the MDH1 variant shown in the table above. When observing the modified (PTM) MDH1V3, Sep-235 can be seen forming a hydrogen bond with Asp-233. When observing the variant/mimic MDH1V3 S236D, there were no weak interactions observed with Asp (D) -235. When observing the unmodified MDH1V3, Ser (S) -235 can be seen forming a hydrogen bond with Gly (G)-239. 


1. image of the unmodified site
![alt text](images/MDH1V3_unmodified.png)

2. image of modification site
![alt text](images/PTM_MDH1V3-2.png)![alt text](images/MIMIC_MDH1V3_2.png)


## Effect of the sequence variant and PTM on MDH dynamics

The mimic variant contains a phosphomimetic mutation that induces conformational changes that can lead to interactions with the protein’s stability, function, and molecular interactions. The conformational changes do not fully disrupt the fundamental secondary, tertiary, or quaternary structure. The S236D mutation substitutes a serine (S) residue with aspartic acid (D). This alteration results in the introduction of a negative charge, which mimics phosphorylation, leading to potential alteration of ionic interactions, as well as hydrogen bonds. This then leads to a reorientation of the local protein backbone and side chains to accommodate the new charge that was introduced. The reorientation leads to subtle changes in the protein’s shape in the modified region. The subtle conformational change is significant, as it alters the function and regulation, but does not destroy the fold of the entire protein. The significance of the conformational changes can be best observed in the loop region, or surface exposed area. When the S236D variant undergoes post-transitional modification, in this case phosphorylation, it can alter the structure of the protein by altering the conformation around the site of the mutation. The overall structure remains similar, but the local structural changes could lead to functional alterations. Some modifications may lead to the protein alternating from its inactive state to an active state. This particular mutation has the potential to perturb the interaction at the dimer interface, altering the enzymatic function. 
	MDH1 S236D affects the broader metabolic pathways due to the alteration of enzymatic function. This alteration has the potential to disrupt key cellular processes. The change at S236 has the ability to influence modifications of cellular metabolism, to include the overall cellular redox balance. The phosphomimetic mutation leads to an estimated 2-fold decrease in the specific activity. (Narasimhan, et al., 2024) MDH1 plays a critical role in regenerating cytosolic NAD+ from NADH, which is vital for sustaining glycolysis. A decrease in the activity impacts that NAD+/NADH balance, leading to potential disruptions of other NAD+ pathways. The mutation also disrupts the malate-aspartate shuttle (MAS), which is necessary for the transport of reducing equivalents into the mitochondria for oxidative phosphorylation. 


1. Image of aligned PDB files (no solvent)
![alt text](images/MDH1_MDH1V3_2.png)


2. Image of the site with the aligned PDB files (no solvent)
![alt text](images/MIMIC_MDH1V3_MDH1.png)![alt text](images/PTM_MDH1v#_MDH1.png)

3. Annotated RMSF plot showing differences between the simulations
![alt text](images/rmsf_plot.png)

Key sites in MDH1V3 are Arg (R)-81, Arg (R)-87, Asp (D)-150, Arg (R)-153, and His (H)-177. After running the simulation in Colab, the sequence number was slightly altered, shifting the sites to Arg (R)-110, Arg (R)-111, Asp (D)-135, His (H)-178, and Arg (R)-180. 

4. Annotated plots of pKa for the key amino acids
![alt text](images/pKa_vs_Time.png)

The pKa for residues R110, R180, H178, and D135 all appear to fluctuate over the allotted time span (81.0 seconds). The pKa for residue R111 appears to remain quite consistent over the allotted time span. Residues H178 and D135 both maintain a low pKa, indicating that they are likely to deprotonate. Residues R110, R111, and R180 all maintain a high pKa, indicating that they are more likely to be protonated.  

5. If needed, show ligand bound images and how modification affects substrate binding

Description of the data and changes


## Comparison of the mimic and the authentic PTM

![alt text](images/Mimic_PRM.png) 
When comparing the MDH1V3 S236D mimic and the PTM modified MDH1V3, it could be observed that the data from the two was relatively similar. The RMSD in Mol* reflected 1.12 Å for the mimic, and 1.69 Å for the PTM. The RMSD values being less than 2 Å is generally considered highly significant, which indicates high structural similarities between the mimic variant and the PTM modified MDH1V3. In the MDH1V3 S236D mimic variant the serine (S) is swapped with aspartic acid (D), which alters the configuration of L-amino acids to an S configuration, altering the stereochemistry. In the PTM modified MDH1V3 the serine (S) is phosphorylated, changing the amino acid to phosphoserine. This change adds a phosphate group to the hydroxyl on the side chain of the serine (S), causing it to become a negatively charged residue. The phosphorylation of the serine (S) in the PTM modified MDH1V3 allows for cells to communicate by acting as an on/off shift. The negative charge changes how the protein folds and interacts. The substitution of serine (S) to aspartic acid (D) has the potential to change the protein structure by altering the chemical properties. The substitution also alters the charge, polarity, and size of the amino acid, which can lead to changes in the structure and interaction capabilities. 
	Phosphomimetic mutations (S236D) do not provide a perfect approximation of the PTM modification. There is a negative charge introduced that emulates the phosphate group, despite that, the outcome can vary significantly in function and structural dynamics from the genuinely phosphorylated protein. 
In medical experiments phosphomimetic approximations can lead to dynamic properties, structural difference, and even potentially inaccurate results. The substitution of serine (S) with aspartate (D) introduces a stable negative charge at the modification site mimicking the phosphate group. While the charge is mimicked, the mimics are smaller than an actual phosphate group. With actual phosphorylation, precise conformational changes are able to be made. Some cases have shown that phosphomimetic mutations do not fully mimic the phosphorylated protein’s behavior. 
A phosphomimetic substitution in MDH1 alters its steady-state function by mimicking phosphorylation, which generally leads to a decrease in catalytic activity. In addition to the decrease in activity, it can also lead to disruption of interactions with substrates. The substitution causes conformational change which can impact proper binding. This alteration can impact the enzyme’s role in the metabolic pathway, such as the malate-aspartate shuttle. (Parente, et al., 2024)
MDH1 S236D mutation would affect the cytosol, given that is its primary location. While MDH1 is expressed in all tissues, the S236D mutation would be most pronounced in tissues that require high metabolic activity, especially those that rely on the malate-aspartate shuttle. The main tissues and organs that are affected are the brain, heart, and proliferating cells. (Pente, et al., 2024)
	MDH1 deficiencies are strongly linked to neurodevelopmental disorders, as the brain is high energy and a decrease in metabolic activity makes it more susceptible to disruptions. Cardiac tissue has a significant aerobic metabolic demand that relies on efficient metabolic energy pathways, a decrease in this activity poses many threats. The proliferating cells rely on MDH1 to regenerate NAD+ for increased glycolytic capacity. (Shi, et al., 2023)


### Colab notebook links

https://colab.research.google.com/drive/1MjctFQ-ihCFhRjelyJGwTesFG4_Bu-l4

Provide file names of completed colab notebooks

Colab_Mimic.ipynp, Colab_Mimic_Model.pdb, ensemble.pdb, pkas_describe.csv, pkas_over_traj.csv, rmsf_df.csv



## Authors

Brittany Emory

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

* Citation1 ![10.1042/ebc20230082](https://doi.org/10.1042/ebc20230082)

* Citation2 ![10.1016/j.jbc.2024.107027]( https://doi.org/10.1016/j.jbc.2024.107027)

* Citation3 ![10.1042/ebc20230085](https://doi.org/10.1042/ebc20230085)

* Citation4 ![10.1042/EBC20240044](https://doi.org/10.1042/EBC20240044)

* Citation5 ![10.1016/j.bbrc.2025.151535](https://doi.org/10.1016/j.bbrc.2025.151535)

* Citation6 ![10.1042/EBC20230076 ](https://doi.org/10.1042/EBC20230076)

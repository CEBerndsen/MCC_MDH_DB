# **Human MDH1**
## **P40925**
## **Phosphorylation of S260 (Structure Position 241)**

## **Description**

Malate dehydrogenase (MDH) is an essential metabolic enzyme that interconverts malate and oxaloacetate while cycling NAD⁺/NADH. Humans express two isoforms, cytosolic MDH1 and mitochondrial MDH2. MDH1 supports glycolysis and redox balance by maintaining the NAD⁺/NADH ratio in the cytosol, enabling efficient energy production. Accurate catalysis requires a precisely arranged active site, centered around the His187–Asp159 catalytic pair and bound NAD⁺.

Because MDH1 functions as a dimer, structural changes far from the active site—such as post-translational modifications—can still influence enzyme function. High-throughput proteomics indicates that MDH1 undergoes many PTMs, though most remain uncharacterized experimentally. In this study, I investigated phosphorylation at **S260** (structural residue **241**) by comparing three models: the unmodified enzyme, a phosphorylated SEP241 variant, and an Asp241 mimic. These comparisons reveal how this modification may alter local structure, protein dynamics, and catalytic environment.

### **1. Image of the Unmodified Site**
![Unmodified SER241 site showing no hydrogen bonds and located on a solvent-exposed alpha helix](images/unmodified.png)

### **2. Image of the Modification Site**
![Phosphorylated SEP241 forming three hydrogen bonds with ARG92 and one with ASN131, stabilizing the helix](images/modified_structure.png)

## **Effect of the Sequence Variant and PTM on MDH Dynamics**

### **1. Image of Aligned PDB Files (No Solvent)**
![Superimposed MDH1 structures (Modified vs Unmodified)](images/modified_unmodified_superimposed.png)
![Superimposed MDH1 structures (Modified vs Mimic)](images/modified_mimic_superimposed.png)
![Superimposed MDH1 structures (Unmodified vs Mimic)](images/unmodified_mimic_superimposed.png)

### **2. Image of the Site With the Aligned PDB Files (No Solvent)**
![Zoomed-in alignment at residue 241 comparing SEP241 and Asp241 local side-chain geometry](images/modified_mimic_superimposed.png)

### **3. Annotated RMSF Plot Showing Differences Between Simulations**
![RMSF plot showing increased flexibility near residue 241 and the active site in the Asp241 mimic](images/RMSF_project2_4.png)

### **4. Annotated Plots of pKa for Key Amino Acids**
![Predicted pKa plot for His187 showing a value of ~3.95, indicating stable deprotonation across variants](images/pKa_Data.png)

## **Comparison of the Mimic and the Authentic PTM**
![Local comparison showing SEP241 forming a strong hydrogen-bond network, and Asp241 forming only one weak interaction](images/modified_mimic_superimposed.png)

Phosphorylated SEP241 forms a strong four-bond interaction network with Arg92 and Asn131, stabilizing the surrounding helix. The Asp241 mimic introduces a single negative charge but forms only one hydrogen bond, making it a partial—but incomplete—reproduction of authentic phosphorylation. As a result, the mimic produces mild increases in flexibility rather than the stronger structural reinforcement produced by the phosphate group.

## **Colab Notebook Links**

- **RMSF_analysis.ipynb**
- **pKa_analysis.ipynb**

## **Authors**
**Dominic Harkins**

## **Deposition Date**
**December 5, 2025**

## **License**

Shield:  
[![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]  
This work is licensed under a  
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/  
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png  
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg

## **References**

**Baird, L.M., Berndsen, C.E., Monroe, J.D. (2024).** *Malate dehydrogenase in plants: evolution, structure, and functions.* Essays in Biochemistry. https://doi.org/10.1042/EBC20230089  

**Berndsen, C.E., Bell, J.K. (2024).** *The structural biology and dynamics of malate dehydrogenases.* Essays in Biochemistry. https://doi.org/10.1042/EBC20230082  

**Minárik, P., Tomásková, N., Kollárová, M., Antalík, M. (2002).** *Malate dehydrogenases—structure and function.* Gen Physiol Biophys.  

**Nishi, H., Hashimoto, K., Panchenko, A.R. (2011).** *Phosphorylation in protein–protein binding: effects on stability and function.* Structure. https://doi.org/10.1016/j.str.2011.09.021  

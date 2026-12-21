# Cochliomyia hominivorax MDH1
# Genbank ID: KAM7350979.1

## Description

Malate dehydrogenase (MDH) is an oxidoreductase that catalyzes the reversible conversion of malate to oxaloacetate and contributes to NAD+/NADH balance in multiple cellular compartments [1].

Reaction Scheme:

Malate + NAD+ ⇌ Oxaloacetate + NADH + H+

MDH activity contributes to the production of metabolic intermediates while maintaining redox balance across numerous metabolic pathways, hence supporting the maintenance of metabolic steady state and facilitating transitions between metabolic processes. MDH participates in a reductive tricarboxylic acid (TCA) cycle to help transport substrates through the metabolic pathways. MDH from _Escherichia coli_ grown under anaerobic conditions participates in a reductive TCA cycle (converting oxaloacetate to malate), resulting in the production of succinic acid [2]. It also protects against oxidative stress because oxaloacetate can bind to free radicals, preventing H2O2 or γ-radiation-induced damage in _Escherichia coli_ [3]. Physiologically, the directionality of the reaction is regulated by the presence of metabolites and the energetic needs of the cell [4]. This protein has been widely studied for its roles in metabolic disorders, neurodegenerative diseases, and cancer [5,6]. The unique metabolic and structural features of parasitic MDHs give them potential as drug targets. This work probes the discovery of a selective inhibitor for the Cochliomyia hominivorax MDH1 parasite over the human counterpart for potential applications in therapeutics.

1. Malate dehydrogenase 1 (MDH1) parasite structure
![image of malate dehydrogenase 1 parasite structure](images/MDH1_myprotein_structure_image.png)


## Comparison of Parasite & Human MDH1

2. Aligned sequences for parasite MDH1 (MDH1_myprotein) and each human isoform (MDH1_human and MDH2_human)
![image depicting aligned sequences of parasite and human isoforms](images/MDH1_sequence_alignment_image.png)

3. Prominent amino acid differences between parasite and human MDH1 sequences with potential significance on the binding pocket
![table describing major amino acid differences and signifiance](images/MDH1_sequence_table_image.png)

4. Structure alignment of parasite MDH1 and human MDH1
![image showing aligned structures of parasite and human MDH1](images/MDH1_humanparasite_aligned_image.png)
 
Despite some sequence differences, the alpha helices, beta sheets, and loops are mostly matched between the parasite and human MDH1 structures. There are minor issues with loop alignment, as indicated by the frayed edges in the bottom-right corner and near the top of the structures. However, this mismatch is expected given the dynamic nature of these features.

## Predicted Druggable Site
5. Annotated local structure around inhibitor binding site in parasite structure, noting significant amino acids and weak interactions
![image showing Pocketeer predicted inhibitor binding pocket for parasite MDH1](images/MDH1_binding_pocket_image.jpg)

## GNINA data

6. Initial best hit inhibitor molecule (trifluoromethylbenzene) bound to parasite MDH1
![image of initial best hit inhibitor for the proposed parasite binding pocket in DeepFrag](images/MDH1_GNINA_initial_image.png)

7. Inhibitor derivatives from DeepFrag and GNINA Workflow
![image with potential derivatizations for best hit inhibitor](images/DeepFrag_suggested_molecules_image.png)

8. Inhibitor molecule derivatization leading to increased binding pocket affinity from version 2 to version 3 of trifluoromethylbenzene
![image showing improved binding affinity of derivatized molecule](images/DeepFrag_derivatization_improvement_image.png)

9. Table of final inhibitor molecule binding affinities
![table of affinities for several inhibitor molecule derivatives, with the best hit having the most negative binding affinity](images/GNINA_affinity_data_image.png)
The best hit molecule was molec3_ trifluoromethylbenzene (pictured above) with the most negative affinity score of **-5.68 kcal/mol**. 

10. Version 3 (molec3_trifluoromethylbenzene) inhibitor docking at several binding pockets in human MDH1; magenta inhibitor is in target parasite binding pocket
![image depicting the inhibitor-selective parasite binding pocket and five tested human binding pockets](images/MDH1_all_binding_pockets_image.png)

## Conclusions & Key Takeaways
The results from Pocketeer suggest that parasite MDH1 possesses a structurally distinct inhibitor-binding region that could be exploited for selective inhibition over human MDH1. Specifically, the parasite binding region may have a different pocket geometry or there simply may not be an equivalent cavity/pocket in human MDH1 that is capable of accommodating the inhibitor.

A plausible possibility is that the inhibitor interacts with a combination of residues that collectively create a binding environment specific to the parasite. These synergistic interactions could depend on a particular arrangement of hydrophobic residues, specific hydrogen-bonding networks, or a certain shape and volume of the cavity. Thus, human MDH1 might lack a proper combination, even if individual amino acids are mostly conserved in the pocket. 

If parasite MDH1 has an inhibitor-binding pocket that is absent or substantially different from human MDH1, that could provide a valuable opportunity for parasite-selective inhibition. Differences in pocket accessibility, hydrophobic environments, and even loop conformations could promote inhibitor selectivity towards the identified parasite binding pocket. The reaction scheme above shows how malate dehydrogenase catalyzes the reversible conversion of malate to oxaloacetate and contributes to NAD+/NADH balance. This reaction connects several important metabolic processes, one of which involves energy metabolism. MDH participates in the citric acid cycle, where the conversion between malate and oxaloacetate helps maintain metabolic intermediates. If the inhibitor reduces MDH activity, it could disrupt the balance of malate and oxaloacetate, affect the flow of metabolites, and reduce efficiency of cellular energy production. Additionally, inhibiting MDH could interfere with the parasite’s ability to maintain appropriate balance of these molecules, affecting other metabolic reactions. Depending on the parasite species and MDH location, the inhibitor could also affect amino acid metabolism, anaerobic pathways, and metabolic intermediates involved in biosynthesis.




## Author

Emily Euler


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

1. Springer, A. L.; Agrawal, S.; Chang, E. P. Malate Dehydrogenase in Parasitic Protozoans: Roles in Metabolism and Potential Therapeutic Applications. Essays in Biochemistry 2024, 68 (2), 235–251.  [10.1042/EBC20230075](https://doi.org/10.1042/EBC20230075)

2. Wu, H.; Li, Z.; Zhou, L.; Ye, Q. Improved Succinic Acid Production in the Anaerobic Culture of an Escherichia Coli pflB ldhA Double Mutant as a Result of Enhanced Anaplerotic Activities in the Preceding Aerobic Culture. Appl Environ Microbiol 2007, 73 (24), 7837–7843. [10.1128/AEM.01546-07](https://doi.org/10.1128/AEM.01546-07)

3. Oh, T. J.; Kim, I. G.; Park, S. Y.; Kim, K. C.; Shim, H. W. NAD-Dependent Malate Dehydrogenase Protects against Oxidative Damage in Escherichia Coli K-12 through the Action of Oxaloacetate. Environmental Toxicology and Pharmacology 2002, 11 (1), 9–14.[10.1016/S1382-6689(01)00093-X](https://doi.org/10.1016/S1382-6689(01)00093-X)

4. Minárik, P.; Tomásková, N.; Kollárová, M.; Antalík, M. Malate Dehydrogenases--Structure and Function. Gen Physiol Biophys 2002, 21 (3), 257–265.[12537350](https://pubmed.ncbi.nlm.nih.gov/12537350/)

5. Broeks, M. H.; van Karnebeek, C. D. M.; Wanders, R. J. A.; Jans, J. J. M.; Verhoeven-Duif, N. M. Inborn Disorders of the Malate Aspartate Shuttle. J Inherit Metab Dis 2021, 44 (4), 792–808. [10.1002/jimd.12402](https://doi.org/10.1002/jimd.12402)

6. Jitrapakdee, S.; Wutthisathapornchai, A.; Wallace, J. C.; MacDonald, M. J. Regulation of Insulin Secretion: Role of Mitochondrial Signalling. Diabetologia 2010, 53 (6), 1019–1032.[10.1007/s00125-010-1685-0](https://doi.org/10.1007/s00125-010-1685-0)

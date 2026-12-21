# Cochliomayia Hominivorax, MDH1 
# KAM7350979


## Protein Description

Malate dehydrogenase is an essential metabolic enzyme that primarily facilitates the transition between malate and oxaloacetate in order to support energy synthesis and other metabolic processes such as gluconeogenesis.1 This enzyme creates NADH in its transition from malate to oxaloacetate, fueling mitochondria and supporting ATP synthesis. MDH1 also allows for the transport of electrons out of the mitochondria in the form of malate.2 This enzyme provides these necessary functions for the majority of eukaryotic organisms, including Cochliomayia Hominivorax, the screw worm. This enzyme allows the parasite to produce mitochondrial ATP, as well as perform gluconeogenesis by providing carbon sources for the reaction. 
The binding site targeted in this analysis is along the dimer interface of the screw worm MDH1. This is not the primary active site of the molecule, but is the most ably drugged pocket because this location allows for species selectivity.3 The study of allosteric and cryptic drug pockets has been performed on many small enzymes similar to MDH1, indicating that allosteric drugging may also inhibit screw worm MDH1 while allowing for species selectivity. Drugs such as MDH1-IN-1 have been developed to inhibit the allosteric site MDH1 in protozoan parasites, further indicating the effectiveness of drugging this site on the dimer interface.3 This site also exists very similarly in MDH1 and MDH2 in humans, allowing for comparison between the effectiveness of drugs on this site. 
MDH1 in screw worms would be an effective enzyme to drug because it is involved in several different key physiological functions in a screw worm’s biology, especially regarding energy production and storage. If MDH1 were to be drugged, screw worm cells would lack energy both inside and outside the mitochondrial membrane, due to MDH1’s key role in the malate-aspartate shuttle, which facilitates the transport of electrons created in glycolysis across the mitochondrial membrane to be used for oxidative phosphorylation4. The oxidative phosphorylation process allows cells to release chemical energy from provided nutrients, thus providing energy to the cell5. So, if MDH1 transport is interrupted, the metabolic chain leading to oxidative phosphorylation collapses, and the screw worm dies. 
Similarly, MDH2, while being an isoform of MDH1, supports a different metabolic pathway that would be catastrophic to disrupt. MDH2 facilitates the citric acid cycle through the generation of NADH inside of the mitochondrial matrix , providing reactants for oxidative phosphorylation6. The disruption of this enzyme would have similar effects to the disruption of MDH1, but these effects would stem from a different metabolic cycle. 


1. image of the protein with annotations
![Binding site on screw worm dimer](images/annotatedswmdh1.png)

## Comparison of the protein with the human isoforms
2. alignment figure
![aligned screw worm MDH1, human MDH1, and human MDH2](images/structurealignment3.png)

3. image(s) different sites
![Binding site of human MDH1](images/humamdh1bs.png)

## Predicted druggable site
4. Annotated image(s) of druggable site comparison
![comparison of screw worm MDH1, human MDH1, and human MDH2 binding site](images/bindingsitecomp.png)



## GNINA data

5. Table of relevant interaction data



6. Image of initial molecule bound to non-human protein
![phenylurea bound to screw worm MDH1](images/swphen.png)

7. Images showing the new molecules from DeepFrag and GNINA workflow
![Fuse 1, Fuse 2, Fuse 3, and Fuse 4](images/allfuses.png)

8. Images showing human and non-human protein bound to ultimate molecule
![Fuse 4 on screw worm MDH1](images/f4sw.png)
![Fuse 4 on human MDH1](images/f4h1.png)
![Fuse 4 on human MDH2](images/f4h2.png)

9. Table of final affinities
![Final fuse table](images/ffusetable.png)
![final human fuse table](images/humfusetable.png)


## Conclusions and key takeaways
This molecule was then docked into Human MDH1 and Human MDH2 to determine the selectivity of the inhibitor. Fuse 4 had an affinity of 3.116 and a CNN vs score of 2.758 for human MDH1, which means that this ligand is very unfavorable for this enzyme. Although the CNN vs score was high, the affinity was incredibly unfavorable, so the ligand is overall unfavorable. For human MDH2, the ligand had a much better affinity at -5.951, but a very unfavorable CNN vs score at 1.791, indicating that this ligand is also unfavorable for human MDH2. The unfavorability of this ligand is likely due to the fact that this ligand had far fewer interactions with the human proteins than with the screw worm protein.The unfavorability of Fuse 4 on both human enzymes indicates that this ligand is selective for the screw worm enzyme only, and would be unlikely to harm humans if they required treatment for the parasite.

This inhibitor would mainly work by destroying the mitochondrial metabolic pathways that screw worm MDH1 participates in, effectively cutting off the cell’s energy source. The inhibition of this enzyme would stop the malate-aspartate electron shuttle, which would not allow electrons produced during glycolysis in the cytoplasm7 to be used for oxidative phosphorylation, since they cannot enter through the mitochondrial membrane without assistance. Losing oxidative phosphorylation, in turn, means a cell cannot process nutrients into energy, so the cell dies. This excessive cell death can cause necrosis for the screw worm, causing irreversible tissue damage, and eventually, death. This inhibitor would be a good therapeutic for humans suffering with screw worm parasites because it is selective for screw worm MDH1 and causes irreversible, unsurvivable damage to the parasite. 


## Author

Kayla Cote


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

*(1) Wolyniak, M. J., Frazier, R. H., Gemborys, P. K., & Loehr, H. E. (2024, October 3). Malate dehydrogenase: A story of diverse evolutionary radiation. Essays in biochemistry. https://pmc.ncbi.nlm.nih.gov/articles/PMC11461315/
*(2) YouTube. (n.d.-a). Malate-Aspartate Shuttle. YouTube. https://www.youtube.com/watch?v=461q8hp7fxo&t=601
*(3) Reyes Romero, A., Lunev, S., Popowicz, G. M., Calderone, V., Gentili, M., Sattler, M., Plewka, J., Taube, M., Kozak, M., Holak, T. A., Dömling, A. S. S., & Groves, M. R. (2021, August 10). A fragment-based approach identifies an allosteric pocket that impacts malate dehydrogenase activity. Communications biology. https://pmc.ncbi.nlm.nih.gov/articles/PMC8355244/
*(4) Wikimedia Foundation. (2026, September 7). Malate–aspartate shuttle. Wikipedia. https://en.wikipedia.org/wiki/Malate%E2%80%93aspartate_shuttle
*(5) Wikimedia Foundation. (2026, November 28). Oxidative phosphorylation. Wikipedia. https://en.wikipedia.org/wiki/Oxidative_phosphorylation
*(6) Structural and enzymatic divergence between human MDH isoforms underlies their specialized regulatory roles in Metabolism | Biorxiv. (n.d.-b). https://www.biorxiv.org/content/10.1101/2025.07.15.665002v1.full
*(7) Chandel, N. S. (2021, May 3). Glycolysis. Cold Spring Harbor perspectives in biology. https://pmc.ncbi.nlm.nih.gov/articles/PMC8091952/

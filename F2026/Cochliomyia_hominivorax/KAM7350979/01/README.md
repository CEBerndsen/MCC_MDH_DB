# Cochliomyia hominivorax MDH1
# GenBank ID: KAM7350979  


## Description of the protein 

The protein sequence that was given to my team was indicated to be Cochliomyia hominivorax, also known as a New World Screwworm(NWS). The disease that this parasite can cause is NWS myiasis which is when “NWS fly larvae (Cochliomyia hominivorax) feed on the living flesh of warm-blooded animals”(CDC, 2026). It utilizing the metabolic pathway that is catalyzed by MDH in the eversible NAD+ dependent reduction of L-malate to oxaloacetate, utilizing the Malate-Aspartate Shuttle.


1. **Original Image of C. hominivorax** 
![alt text](images/Project_2_Annotated_Protein.png)

## Comparison of the protein with the human isoforms
2. **Aligned Structures**
![alt text](images/Human_MDH1_x_Fly_MDH1_Alignment_Image.png)

An alignment of the Human MDH1 protein with the Parasite MDH1. The Human version of MDH1 is highlighted in pink/purple while the Parasite MDH1 is highlighted in the light/dark blue. This alignment has an Root-Mean-Square Deviation (RMSD) value of 0.87, which indicates that the two MDH1 structures are structurally similar in their alignment.

![alt text](images/Human_MDH2_x_Fly_MDH1_Alignment_Image.png)

An alignment of the Human MDH2 protein with the Parasite MDH1. The Human MDH2 is highlighted in pink/purple/orange/green, while the Parasite MDH1 is highlighted in light/dark blue. The Root-Mean_Square Deviation (RMSD) value of this alignment is 6.69, which means that these two structures are significantly different from one another.

3. **GNINA Provided Binding Sites**
![alt text](images/GNINA_Parasite_MDH1_Binding_Metrics.png)

Table of the results from the GNINA colab which includes the original molecules of Indole and Benzenesulfonamide along with their derivatives. The molecules are in order of strongest to weakest Affinity (kcal/mol). 

## Predicted druggable site
4. **Druggable Site Comparison**
![alt text](images/Binding_Site.png)

An image of the binding pocket in the parasite MDH1 with the second derivative of an Indole ligand as indicated by the label.

![alt text](images/Labeled_Binding_Site.png)

A birds eye view at the binding pocket within the parasite MDH1. The top portion of the second derivative of an indole ligand can be seen labeled in the figure and surrounding it are 5 hydrogen bonds attaching to the surrounding amino acids. Those amino acids that are attached to the ligand are GLU 150, LYS 125, TRP 257, and two sites on the ligand bind to ASN 151. 


## GNINA data

5. **Binding Metrics**
![alt text](images/GNINA_Parasite_MDH1_Binding_Metrics.png)

6. **Initial Indole Molecule Bound to Non-Human Protein**
![alt text](images/Indole_Original.png)

7. **Images showing the new Indole molecules from DeepFrag and GNINA workflow**
![alt text](images/Indole_Derivative_1.png)
![alt text](images/Indole_Derivative_2.png)

The progression of the Indole ligand as compared to teh original structure. The first derivative is the top image and the second derivative is the bottom image.

8. **Images showing human and non-human protein bound to ultimate molecule**
![alt text](images/Human_MDH1_x_Parasite_MDH1_Alignment.png)

An alignment of the Human MDH1 Protein (purple) and Parasite MDH1(green) to show the differences in binding sites. The human indole ligand is highlighted in orange and the parasite indole ligand is highlighted in pink. There is an RMSD value of 0.99 for this alignment and a 20.04 Å distance between the two ligands which shows that there is a significant difference in the positioning of the two ligands between the two proteins.

![alt text](images/Boltz_x_GNINA_Comparrison.png)

The alignment between the Boltz and Gnina structures within the human (top) and parasitic (bottom) proteins. The Boltz/GNINA human MDH1 alignment has an RMSD value of 1.05 and shows that the ligands have a distance of 32.53 Å between the two methods. The Boltz/GNINA parasitic alignment has an RMSD value of 0.59 and a distance of 36.59 Å between the two ligands from the two methods. Both of these images display a significant difference in the positioning of the Indole Derivative 2 ligand between the two methods.

9. **Final Affinities**
![alt text](images/Final_Affinities.png)

A summarized table of the results from the GNINA colab which includes the original molecules of Indole and Benzenesulfonamide along with their derivatives. The molecules are in order of strongest to weakest Affinity (kcal/mol).


## Conclusions and key takeaways
MDH1 is a cytosolic enzyme of the malate-aspartate shuttle. It helps with reducing oxaloacetate to malate which then regenerates NAD+ from the NADH in the cytosol. That malate is then transported into the mitochondria where MDH2 reoxidizes it to supply NADH to the electron transport chain. If the inhibitor created in this project, Indole Derivative 2, inhibits the parasite MDH1, that malate-aspartate shuttle would be disrupted at its first step. The NADH would start to accumulate in the cytosol and NAD+ would become limited which would eventually slow down the glycolysis process. Less NADH would also affect the mitochondria which would lower the oxidative phosphorylation and ATP production. 
	These effects of the inhibitor would be very harmful to the parasite Cochliomyia hominivorax, especially during its larval stage of the life-cycle. As mentioned in the introduction, the larva of the screwworm feeds aggressively off of the host tissue and stores that energy to fuel its metamorphosis. So, it requires a high amount of ATP in order to do this process. The MDH1 inhibitor would decrease the levels of ATP that is produced in the mitochondria of the parasite which would then reduce the larval growth and eventually lead to death. That would limit any damage that the larvae would cause during the Cochliomyia hominivorax myiasis.
	This inhibitor would be an excellent inhibitor to prevent the effects of myiasis from the parasite. However, the docking results from GNINA for the Indole Derivative 2 do not have the strongest affinity levels (-5.3) when thinking about other possible affinity levels on a broader spectrum. This could indicate that this specific inhibitor would provide a smaller effect on the host as compared to an inhibitor with a stronger affinity. However, if other molecules were tested outside of the fragment library that was provided for this project, or if other derivatives were chosen/derivitized more, then there could be a larger effect on this whole process. 



## Author

Kate Avera


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References

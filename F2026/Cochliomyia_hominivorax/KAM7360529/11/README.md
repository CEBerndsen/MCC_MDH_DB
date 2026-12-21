# *Cochlyiomyia hominivorax* MDH
# KAM7360529.1


## Description of the protein 

Malate dehydrogenase (MDH) is an oxidoreductase enzyme that primarily functions in the cytoplasm (MDH1) within the malate-aspartate shuttle, and the mitochondria (MDH2) to catalyze final step in the citric acid cycle. Specifically, the mitochondrial MDH serves to replenish oxaloacetate (OAA) at the end of the citric acid cycle in the reversible conversion of L-malate into OAA using NAD+ and NADH. The malate is deprotonated by local residues in the active site resulting in OAA. MDH functions to transfer the proton from malate to effectively reduce NAD+ to NADH. The forward reaction of L-malate to OAA is, however, thermodynamically unfavorable, so MDH2 serves to drive equilibrium in the forward direction which facilitates ATP production necessary for cell metabolism. 

The known MDH2 compound of parasitic Cochliomyia hominivorax (pMDH2) shows high structural and sequential conservation with the human MDH2 (hMDH2) enzyme. C. hominivorax, commonly known as the New World Screwworm (NWS) is an obligate parasite, which spends its larval stage feeding on warm blooded flesh, an infection classified as myiasis (CDC, 2026). NWS flies mate once in their 10-30 day adult stage and lay eggs in orifices or open topical wounds of warm blooded animals. Egg clusters can be upwards of 100 eggs, and burrow into tissue when hatched. Most commonly, the NWS parasite infests livestock, however can infest any warm-blooded animal, and primarily is found in tropical regions. The infestation can ultimately cause fatal bacterial infections if not treated (CDC, 2025). 

![Labeled dimer image from project 2](images/labeled_dimer_p2.png)
Figure 1. Labeled structure of dimer from project 2 highlighting relevant residues in the binding pocket. Chain B is on the left (magenta) and chain A is on the right (purple). Active site lining segment residues (156-277) outlined in green. HIS 200 functions to catalyze the proton transfer necessary for the reaction, and the remaining resiudes stabilize ligands in place.
## Comparison of the protein with the human isoforms
The parasitic pMDH2 shows high conservation with human hMDH2 (P40926) both structurally and sequentially. The N-termini of both pMDH2 and hMDH2 appear at the end of a long sequence of loops and turns, and the C-termini appear at the end of alpha helices in loops and turns as well. Their secondary structures produce near identical models, which further contributes to the consistency in their tertiary structures. The major differences in the structural projections are spatial orientation deviations, which can likely be due to lower confidence of terminal regions, or higher flexibility of intermediate loop and turn regions between alpha helices and beta sheets embedded in the protein’s core. Both dimer interfaces of pMDH2 and hMDH2 are regions of beta sheets, and the core of the protein is composed of primarily alpha helices. Despite high structural similarity, the enzymes’ sequences have moderate variation within (figure 2). Many of these differences do not appear to have notable consequences on the 3D projections of either model, but however may have a subsequent effect on binding of potential ligands or inhibitors. 

![Aligned human MDH2 and parasitic MDH2 sequences](images/final_alignment_gray.png)
Figure 2. Sequence alignment of parasitic C. hominivorax MDH2 (Top: pMDH2) and human MDH2 (Bottom: hMDH2). Corresponding residues between sequences are denoted by matching grayscale; darker boxes indicate greater similarity of amino acids.
3. image(s) different sites
![Superimposed dimers](images/dimer_superpose.png)
Figure 3. Superimposed image of AF3 projections of pMDH2 (green) and hMDH2 (red) dimers with labeled termini and dimer interface. Chain A is represented in lighter hues and chain B is represented in darker hues for both pMDH2 and hMDH2.
## Predicted druggable site
Both MDH2 models were visualized using AlphaFold3 from which the outputs could be uploaded to Pocketeer in order to identify potential pockets. Six total pockets were generated for the pMDH2 monomer. To first identify which pocket would be most suitable for deriving a ligand which would demonstrate selective binding with pMDH2 but not hMDH2, the pocket residue outputs were cross checked with the hMDH2 sequence to find discrepancies between pocket residues and amino acids in the same location on hMDH2. Ultimately, pocket 3 of pMDH2 had the most sequence discrepancies with the hMDH2 sequence. The centroid coordinates of this pocket (x, y, z: -4.54391, -9.77316, -2.55965) were used to set the parameters for GNINA to dock ligands. Due to the high conservation of the tertiary structure between pMDH2 and hMDh2, minor discrepancies, such as those of the individual residues identified in table 2, have good potential for specific binding. 

Pocket 3 (orange sphere in figure 4) demonstrated the most discrepancies between the sequences of hMDH2 and pMDH2. Pocketeer generated 24 residues which contribute to pocket 3. Of the 24 residues, 12 were inconsistent with the residues in the same location in the sequence of hMDH2 (table 1). This suggested nuance in the pocket sequence and could potentially provide reason for pocket 3 having specific binding potential for an inhibitor. Pocket 3 is located on the outer central surface of the enzyme facing towards the two N-termini. The pocket is cushioned by primarily alpha helices, and has minor contributions from residues in beta sheets and loops and turns. The pocket is relatively small and occurs at the coalition of chain A and chain B, but is not embedded in the interface.
![Pocket image output](images/pMDH2_Pocket_Image.png)
Figure 4. Visualization of top 3 pockets generated by Pocketeer for pMDH2. Pocket 6 appears as a red sphere (confidence: 1.00). Pocket 3 appears as an orange sphere (confidence: 0.57). Pocket 2 appears as a blue sphere (confidence: 0.29).

While the 3D projections of hMDH2 and pMDH2 are highly similar, the specific amino acid discrepancies may contribute to selective ligand binding due to potential differences in physical or chemical properties. Within the 12 residues in pocket 3 that differ from the corresponding residues in hMDH2, six show chemical variation. Arginine (ARG) is a basic amino acid, whereas its substitutions in hMDH2 at residues ASN-178 and ASP-264 are respectively hydrophilic uncharged and acidic. GLN-190 and ASN-271 are hydrophilic uncharged residues. The hMDH2 substitutes at positions 190 (alanine, ALA) and 271 (glycine, GLY) are hydrophobic. ARG-264 is a basic amino acid, whereas ASP-264 in hMDH2 is acidic. On the contrary, GLU-269 is an acidic residue and its substitute, LYS-269 is basic. Additionally alanine (ALA-48), and  glycine (GLY-260) are smaller amino acids than their hMDH2 substitutes, proline (PRO-48) and phenylalanine (PHE-260). The difference in side chain sizes of these residues can also contribute to selective binding of pocket 3, as they may affect the specific orientation a ligand needs to bind at or be more limited as to the size of ligands that can bind. 
![Pocket 3 highlighted in parasitic MDH2](images/annotated_pocket3.png)
Figure 5. Annotated image of pocket 3 of pMDH2 dimer. Contributing amino acids identified by Pocketeer are highlighted in green. 
![Comparison of pocket 3 parasitic MDH2 sequence to human MDH2 sequence](images/table_1.png)
Table 1. Residue outputs generated by Pocketeer for pocket 3 of pMDH2 crossed with residues in the corresponding sequence location in hMDH2. Consistent residues between hMDH2 are highlighted in gray, and inconsistent residues are highlighted in yellow. Residues with asterisks have different chemical properties as their substitute.
## GNINA data
 An initial 19 ligands were docked to pocket 3 of pMDH2, from which GNINA provided a quantitative analysis of each ligands best affinity, CNN pose score, CNN affinity, and CNN VS score. Benzenesulfonamide returned with the overall highest score in all categories, and was utilized to derive molecules. Best binding affinity was used as the foremost parameter for molecule derivations. Fourteen derivations were ultimately made until binding affinity did not prove to drive more negatively.  

Benzenesulfonamide returned with the highest binding affinity (-4.85 kcal/mol), CNN pose score, and CNN affinity of all fragments in the library, and was thus used to derive further potential inhibitors in Deep Frag. Derivatizations were continued until binding affinity plateaued or began to lessen. Molecules that were derivatized and returned weaker results than the highest achieved molecule (test_mol_2ad1ac2) were withheld from table 2. Binding affinity improved with derivitizations and peaked at -7.03 kcal/mol. 
![Initial docking results from 19 original fragments](images/initial_docking_results.png)
Table 2. Affinity, CNN Pose, and CNN Affinity scores for best returned ligand and derivatizations. SMILES codes provided alongside test molecule identifications.

![Annotated benzenesulfonamide on parasitic MDH2](images/benzenesulfonamide_pMDH2.png)
Figure 6. Annotated binding image of benzenesulfonamide on pMDH2 GNINA output.

![Structure of test molecule](images/test_molecule.png)
Figure 7. Final derivitization of benzenesulfonamide that showed most improved binding affinity. Selected atoms to continue derivitizations were selected based on position to empty space in the pocket.

To test binding specificity to the pMDH2 pocket used to derive molecules, the most geographically similar pocket in hMDH2 was selected for docking in GNINA. Pocket 4 returned as the closest pocket at 10.4 Å away from the pMDH2 pocket 3 (Copilot, 2026). Pocket 4 in hMDH2 was used to dock the final test molecule (test_mol_2ad1ac2) to evaluate binding specificity to pMDH2. Benzenesulfonamide showed relatively similar binding affinities to pocket 3 of pMDH2 and pocket 4 of hMDH2, at -4.85 kcal/mol and -4.29 kcal/mol respectively. When docking the test molecule, results showed significantly stronger binding affinity to pMDH2 than to hMDH2, at affinities of -7.03 kcal/mol versus -4.88 kcal/mol respectively. This data suggests that the test molecule poses as a much more selective inhibitor than the initial benzenesulfonamide fragment. 

The ligands were also inferred using Boltz2 to be compared to GNINA outputs. Superpositions of both hMDH2 models and pMDH2 models are provided in figure 8 and show high variety in binding locations. Boltz2 uses different algorithms to infer binding, which does not provide a good resource for determining selective binding to a chosen pocket. However, since Boltz primarily infers binding of ligands to potential pockets where binding would be most likely, it can possibly offer a better proposition for where this ligand would bind. 

![Superimposed Boltz2 and GNINA human and parasitic MDH2 with test molecule](images/aligned_test_mol.png)
Figure 8. Aligned structures with inferred binding the test molecule across BOLTZ2 models of hMDH2 and pMDH2 and GNINA models of hMDH2 and pMDH2. A. BOLTZ2 inferred binding of ligand (dark purple) on hMDH2 chain (light purple). B. BOLTZ2 inferred binding of ligand (dark blue) on pMDH2 chain (light blue). C. GNINA inferred binding of ligand (dark green) on hMDH2 chain (light green). D. GNINA inferred binding of ligand (dark orange) on pMDH2 chain (light orange). 
![Final docking results from benzenesulfonamide and test molecule on parasitic and human MDH2](images/final_docking.png)
Table 3. Comparisons of GNINA docking outputs for benzenesulfonamide and test_mol_2ad1ac2 on hMDH2 and pMDH2.

## Conclusions and key takeaways
The derived ligand poses a potential selective inhibitor specific to the pocket it was docked in. However, since the test molecule was shown to bind in a different pocket in Boltz2 than predicted using GNINA, there may be logistical issues regarding the universal functionality of this ligand as a potential inhibitor. Despite this, the binding metrics do suggest a preference for pMDH2 binding over hMDH2 binding, which could potentially serve as a therapeutic approach to mediate myiasis. While the binding appears to occur in a pocket not previously identified as a potential pocket for the binding of reactants in the MDH catalyzed mechanism, including NAD+, NADH, OAA, and malate, the high binding affinity could still inhibit MDH2’s functionality by occupying an allosteric site which could potentially alter the geometry of the enzyme. The preference for pMDH2 over hMDH2 suggests good reason that the test ligand can be used to target MDH2 of C. hominivorax while having relatively no effect on the function of human MDH2. This could be used as an approach to inhibit the growth of the parasite if infecting a host. This specific approach could prevent further damage to human tissue. 

This approach of finding a specific inhibitor can increase targeting and specificity to decrease the likelihood of collateral effects on human MDH functioning, however results may not necessarily be universal to the binding pockets. This approach focused on finding discrepancies between the pMDH2 and hMDH2 sequences to target unique areas which could contribute to specific binding, however targeting a specific pocket for binding may not be what plays out physically. As seen in the Boltz2 models, the ligands were bound to different regions than what GNINA docked in both pMDH2 and hMDH2 across benzenesulfonamide and the test molecule.

## Author

Emma Shaffer


## License

Shield: [![CC BY-NC 4.0][cc-by-nc-shield]][cc-by-nc]

This work is licensed under a
[Creative Commons Attribution-NonCommercial 4.0 International License][cc-by-nc].

[![CC BY-NC 4.0][cc-by-nc-image]][cc-by-nc]

[cc-by-nc]: https://creativecommons.org/licenses/by-nc/4.0/
[cc-by-nc-image]: https://licensebuttons.net/l/by-nc/4.0/88x31.png
[cc-by-nc-shield]: https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg


## References
* Centers for Disease Control and Prevention. (2025, September 10). CDC - dpdx - new world screwworm. Centers for Disease Control and Prevention. (https://www.cdc.gov/dpdx/newworldscrewwormmyiasis/index.html)
Overview of C. hominivorax, commonly known as the New World Screwworm. NWS is a calliphorid fly whose maturity is dependent on the presence of a host in the larval stage. Adult flies lay eggs in orifices or open wounds of warm blooded animals. At the larval stage, the maggots bury into the tissue and feed on the living material. Larvae eventually drop from the host, burrow in the ground to pupate, and reemerge 1-8 weeks later as a mature fly. The flies can detect odors produced from open wounds or mucous membranes such as that of the nasal cavity. The infestation is primarily found in livestock, and much less commonly found in humans, domesticated animals, or wild animals. NWS thrives in warm climates, and is native to mainly South and Central America, but has migrated to some Caribbean islands and southern US states. The infestation is highly damaging to tissue, and can leave behind fatal bacterial infections if not treated. 

*Centers for Disease Control and Prevention. (2026, February 24). Clinical overview of New World Screwworm. Centers for Disease Control and Prevention. (https://www.cdc.gov/new-world-screwworm/hcp/clinical-overview/index.html)
Clinical implications of the NWS. NWS causes obligate myiasis, which is a parasitic in which living tissue is consumed as opposed to decaying or dead tissue (facultative myiasis). The common name originates from their behavior of burrowing into tissue. This parasite tends to exacerbate the severity of the wound they initially burrow in, or cause severe wounds if burrowing in a cavity. The adult flies have a lifespan of 10-30 days and mate once. Females can lay up to 3,000 eggs in clusters of 200-300 eggs. Bacterial infections are a common risk. NWS is indigenous to South and Central America, but populations have however spread to non-endemic regions from travellers and animal transportation. The article continues to explore how to detect a possible infestation, prevent one, steps for treating an infested wound, and specimen handling. 

* Copilot (2026). Large language model [copilot.ai] (https://copilot.cloud.microsoft/home) 
Prompt submitted December 4, 2026, uploaded PDF of Pocketeer pocket summary for Human MDH2 and C. hominivorax MDH2. “Which pocket of HUMAN MDH2 is most geographically similar to pocket 3 of pMDH2?” Response summary: Pocket 4 of hMDH2 is the closest at a distance of 10.4 Å from pMDH2 pocket 3. The following pockets are listed in order of closest to furthest: pocket 5, pocket 7, pocket 1, pocket 6, pocket 3.

* Copilot (2026). Large language model [copilot.ai] (https://copilot.cloud.microsoft/home )
Prompt submitted December 4, 2026,   “MLSALARPASAALRRSFSTSAQNNAKVAVLGASGGIGQPLSLLLKNSPLVSRLTLYDIAHTPGVAADLSHIETKAAVKGYLGPEQLPDCLKGCDVVVIPAGVPRKPGMTRDDLFNTNATIVATLTAACAQHCPEAMICVIANPVNSTIPITAEVFKKHGVYNPNKIFGVTTLDIVRANTFVAELKGLDPARVNVPVIGGHAGKTIIPLISQCTPKVDFPQDQLTALTGRIQEAGTEVVKAKAGAGSATLSMAYAGARFVFSLVDAMNGKEGVVECSFVKSQETECTYFSTPLLLGKKGIEKNLGIGKVSSFEEKMISDAIPELKASIKKGEDFVKTLK. Can you rewrite the sequence in the format of M-1, L-2, S-3, and so on” Response summary: Provided output below. Used to cross check pocket residues from CoHoMDH2 outputs easily to all residue locations of hMDH2.
M-1, L-2, S-3, A-4, L-5, A-6, R-7, P-8, A-9, S-10,
A-11, A-12, L-13, R-14, R-15, S-16, F-17, S-18, T-19, S-20,
A-21, Q-22, N-23, N-24, A-25, K-26, V-27, A-28, V-29, L-30,
G-31, A-32, S-33, G-34, G-35, I-36, G-37, Q-38, P-39, L-40,
S-41, L-42, L-43, L-44, K-45, N-46, S-47, P-48, L-49, V-50,
S-51, R-52, L-53, T-54, L-55, Y-56, D-57, I-58, A-59, H-60,
T-61, P-62, G-63, V-64, A-65, A-66, D-67, L-68, S-69, H-70,
I-71, E-72, T-73, K-74, A-75, A-76, V-77, K-78, G-79, Y-80,
L-81, G-82, P-83, E-84, Q-85, L-86, P-87, D-88, C-89, L-90,
K-91, G-92, C-93, D-94, V-95, V-96, V-97, I-98, P-99, A-100,
G-101, V-102, P-103, R-104, K-105, P-106, G-107, M-108, T-109, R-110,
D-111, D-112, L-113, F-114, N-115, T-116, N-117, A-118, T-119, I-120,
V-121, A-122, T-123, L-124, T-125, A-126, A-127, C-128, A-129, Q-130,
H-131, C-132, P-133, E-134, A-135, M-136, I-137, C-138, V-139, I-140,
A-141, N-142, P-143, V-144, N-145, S-146, T-147, I-148, P-149, I-150,
T-151, A-152, E-153, V-154, F-155, K-156, K-157, H-158, G-159, V-160,
Y-161, N-162, P-163, N-164, K-165, I-166, F-167, G-168, V-169, T-170,
T-171, L-172, D-173, I-174, V-175, R-176, A-177, N-178, T-179, F-180,
V-181, A-182, E-183, L-184, K-185, G-186, L-187, D-188, P-189, A-190,
R-191, V-192, N-193, V-194, P-195, V-196, I-197, G-198, G-199, H-200,
A-201, G-202, K-203, T-204, I-205, I-206, P-207, L-208, I-209, S-210,
Q-211, C-212, T-213, P-214, K-215, V-216, D-217, F-218, P-219, Q-220,
D-221, Q-222, L-223, T-224, A-225, L-226, T-227, G-228, R-229, I-230,
Q-231, E-232, A-233, G-234, T-235, E-236, V-237, V-238, K-239, A-240,
K-241, A-242, G-243, A-244, G-245, S-246, A-247, T-248, L-249, S-250,
M-251, A-252, Y-253, A-254, G-255, A-256, R-257, F-258, V-259, F-260,
S-261, L-262, V-263, D-264, A-265, M-266, N-267, G-268, K-269, E-270,
G-271, V-272, V-273, E-274, C-275, S-276, F-277, V-278, K-279, S-280,
Q-281, E-282, T-283, E-284, C-285, T-286, Y-287, F-288, S-289, T-290,
P-291, L-292, L-293, L-294, G-295, K-296, K-297, G-298, I-299, E-300,
K-301, N-302, L-303, G-304, I-305, G-306, K-307, V-308, S-309, S-310,
F-311, E-312, E-313, K-314, M-315, I-316, S-317, D-318, A-319, I-320,
P-321, E-322, L-323, K-324, A-325, S-326, I-327, K-328, K-329, G-330,
E-331, D-332, F-333, V-334, K-335, T-336, L-337, K-338

* Jakubowski, H., & Flatt, P. (2026, November 25). 3.1: Amino acids and peptides. Biology LibreTexts. (https://bio.libretexts.org/Bookshelves/Biochemistry/Fundamentals_of_Biochemistry_(Jakubowski_and_Flatt)/01:_Unit_I-_Structure_and_Catalysis/03:_Amino_Acids_Peptides_and_Proteins/3.01:_Amino_Acids_and_Peptides)
Overview of amino acids and their properties including structure, pKa, pI, quantitative measures of hydrophobicity, stereochemistry, and reactivity.

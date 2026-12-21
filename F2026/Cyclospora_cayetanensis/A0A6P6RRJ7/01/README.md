# Pocketeer pocket analysis

This folder contains all-pocket CSV results from Pocketeer v0.4.0 for the parasite AlphaFold chain and the human LDHA, LDHB, and LDHC chain-A structures. The input chains are stored in `../structures/pocketeer_inputs/`; the saved course Colab notebook is linked in `pocketeer_methods_and_results.md`.

- `pocketeer_methods_and_results.md` — settings, result interpretation, and limitations.
- `top_pocket_comparison.csv` — top-scoring pocket per target, with centroid and residue summary.
- `top_three_docking_boxes.csv` — top-three box centers and dimensions copied from the Colab output.
- `*_Pocketeer_summary.csv` — raw all-pocket summaries downloaded from each run.

Pocketeer scores rank geometric pockets. They are not docking scores, binding energies, or experimental affinities. The parasite run used an AlphaFold predicted monomer, while the human comparisons used isolated chain A. LDHD remains to be analyzed with Pocketeer.

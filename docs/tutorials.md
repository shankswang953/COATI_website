# Tutorials

Each tutorial shows the code and saved output. To run the notebooks locally,
follow the [installation instructions](installation.md).

| Tutorial | What it covers |
| --- | --- |
| [Introduction](tutorials/00_introduction.ipynb) | Prepare AnnData or arrays, align paired inputs, choose model modes and basic parameters |
| [Synthetic data](tutorials/syntheticdata/index.md) | Gaussian-bump comparisons and BranchSync on five paired branching snapshots |
| [Gastrulation](tutorials/gastrulation/index.md) | Train or load paired models and evaluate reconstruction when E8.0 or E8.5 is left out of training |
| [Palate](tutorials/palate/index.md) | Compare predicted and observed RNA and ATAC distributions at held-out stages E13.5 and E14.0 |
| [Gastrulation dynamics and mass](tutorials/gastrulation/gastrulationDynamics.ipynb) | Plot growth and flow at E8.5 and separate the contributions of cell entry, exit and growth to changes in the NMP population |
| [Off-lineage leakage](tutorials/gastrulation/offLineageLeakage.ipynb) | Estimate how much predicted mass falls outside the expected lineages for each starting cell type at E8.0 and E8.5 |
| [NMP trajectories and composition](tutorials/gastrulation/nmpTrajectoryComposition.ipynb) | Plot RNA and ATAC trajectories and track the fates of caudal epiblast cells |
| [scMultisim](tutorials/scMultisim/index.md) | Train the cross-modal map and balanced COATI on simulated cells |
| [Lineage gene and peak dynamics](tutorials/09_lineage_features.ipynb) | Follow NMPs from E8.0, check their predicted fates and estimate gene expression and peak accessibility |

```{toctree}
:hidden:

Introduction <tutorials/00_introduction>
Synthetic data <tutorials/syntheticdata/index>
Gastrulation <tutorials/gastrulation/index>
Palate <tutorials/palate/index>
Lineage gene and peak dynamics <tutorials/09_lineage_features>
scMultisim <tutorials/scMultisim/index>
```

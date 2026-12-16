---
orphan: true
---

# Validation examples

The results below come from the saved tutorial notebooks. To run the
[automated tests](https://github.com/shankswang953/COATI/tree/main/tests)
from a COATI checkout, install the test dependencies and run:

```bash
python -m pip install -e '.[dev,visualization]'
python -m pytest -q
```

## Balanced Gaussian bump

The [Gaussian bump notebook](tutorials/syntheticdata/balancedGaussianbump.ipynb)
compares two balanced models trained for 3,000 iterations each. Both start from
the same initialization. Only the synchronized model uses the pretrained map
during training. To compare the paths, the notebook applies the same map to
both sets of predictions at 51 time points.

| Model | Endpoint Sinkhorn | Primary kinetic energy | Secondary kinetic energy | Median maximum mapped height |
| --- | ---: | ---: | ---: | ---: |
| Without sync | 0.000206 | 0.161313 | 0.999115 | 0.380628 |
| With sync | 0.001425 | 0.213448 | 0.266299 | 0.038393 |

For each trajectory, we took its greatest mapped height and then calculated
the median across 1,000 trajectories. The synchronized model crossed lower
parts of the bump, but its primary endpoint error was higher.

## BranchSync

The [BranchSync notebook](tutorials/syntheticdata/BranchSync.ipynb) generates
400 paired observations at each of five time points. The branches are more
distinct in the secondary space. The notebook fits a time-dependent FiLM map
using 80% of the pairs at each stage and selects the checkpoint with the lowest
sum of validation Sinkhorn divergences across stages (epoch 295).

Both balanced models use 5,000 training iterations, two hidden layers of 256 units,
a batch size of 128, a learning rate of 0.001 and an energy weight of 0.1.
The primary-only model uses a matching weight of 100 and a manifold weight of 1.
BranchSync uses $C_y=0.5$, matching weights of 0.1 and 100 for the primary and
secondary spaces, respectively, and a manifold weight of 10.

| Model | Primary terminal separation | Mapped terminal separation | Secondary endpoint Sinkhorn | Primary endpoint Sinkhorn |
| --- | ---: | ---: | ---: | ---: |
| Primary only | 0.091543 | 0.253369 | 0.000428 | 0.000026 |
| BranchSync | 0.098697 | 0.273056 | 0.000206 | 0.000087 |

At the final time, we split the predicted cells at the median y-coordinate
in each space and measured the difference in mean y-coordinate between the
two groups. BranchSync produced greater separation in both spaces. Its endpoint
error was lower in the secondary space and higher in the primary space.

## Biological examples

In a short pancreas run, E15.5 was excluded from both map and vector-field
training. With one training seed and five subsampling repeats, the model had
a lower mean Sinkhorn error than an equal mixture of E14.5 and E16.5 in RNA
(0.3796 versus 0.3904), but not in ATAC (0.4914 versus 0.4573). The embeddings
and normalization were computed using all stages before the split.

In the [lineage tutorial](tutorials/09_lineage_features.ipynb), none of the
237 trajectories starting from E8.0 NMPs met both the somitic endpoint and
support criteria with the 1,000-iteration checkpoint. The molecular plots
therefore describe the starting NMP population, not a confirmed somitic lineage.
Two of the three peak predictors scored below the constant baseline on held-out
cells.

## Earlier results

The [archived results](https://github.com/shankswang953/COATI_website/blob/3491c2f4bebe9879bbbc9acfc5b0ab0dee059b1a/docs/validation.md)
include earlier model settings, numerical comparisons and CPU checks. The older
BranchSync table used a different training configuration. Unbalanced multimodal
runs saved before 31 October 2026 used the earlier
{ref}`secondary kinetic energy formula <secondary-energy-mass-weighting>`.

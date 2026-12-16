---
orphan: true
---

# Migrating from TraInf

Install [COATI](installation.md) and import it as `coati`. You do not need a
separate TraInf checkout.

| Previous workflow | COATI workflow |
| --- | --- |
| One working directory per experiment | One reusable package; separate output directories |
| `Args.py` parses process arguments | `Config` works in scripts and notebooks |
| NPZ paths embedded in configuration | `TemporalData` adapters and explicit time order |
| `sys.path` manipulation | Installable `coati` import |
| Checkpoint files alone | `Result`, input snapshots, configuration and metadata |
| Plot script tied to a dataset | `result.plot()` for the first two coordinates |

## Reproducing a previous experiment

Match the original observation times, row order, normalization, random seed,
device and model settings. Use `Config(extra={...})` for additional training
parameters. The default settings are intended for small examples.

Synchronized training fits a FiLM map and freezes it before fitting the
vector field. Use `map_type="kernel"` for experiments that used the kernel
map, or pass your trained map as `T_model`. See [cross-modal maps](maps.md).

COATI uses Sinkhorn matching with `p=2`. It ignores disabled legacy MMD options
and rejects configurations that enable them. Custom Riemannian metrics are
no longer supported.

(secondary-energy-mass-weighting)=
## Unbalanced secondary kinetic energy

On 2026-10-31, COATI's unbalanced synchronized objective was corrected to weight
each mapped displacement by the particle mass at the start of that solver interval:

$$
E_Y = \sum_{k,i} \exp(\mathrm{lnw}_{k,i})
      \frac{\|Y_i^{k+1}-Y_i^k\|^2}{2(t_{k+1}-t_k)}.
$$

This uses the actual solver time differences and the same left-endpoint convention
as primary Euler integration. Particle masses already start at `1 / batch_size`:
sum the weighted contributions without another particle mean or per-time mass
normalization. Gradients pass through both the mapped positions and log masses.
The external `secondary_weight` and `energy_weight` multipliers are unchanged.
Balanced synchronized energy retains its original equal-weight formula, and
single-modality training is unaffected.

The correction affects new training runs. Loading an existing checkpoint does
not change its predictions. Outputs saved before the correction still reflect
the earlier objective.

## Synthetic examples

The data generators and reference checkpoints are in
[examples/synthetic](https://github.com/shankswang953/COATI/tree/main/examples/synthetic).
From the COATI repository root, run:

```bash
python -m examples.synthetic.run_toy --dataset gaussian --output outputs/gaussian
```

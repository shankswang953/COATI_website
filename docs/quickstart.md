# Quick start

```python
import coati as ct

data = ct.TemporalData.from_npz("primary.npz", keys=["t0", "t1"], times=[0., 1.])
result = ct.train_vector_field(data, iterations=200)
trajectory = result.predict_trajectory()
result.plot_trajectory()
```

The example above reads your own snapshots. To try COATI without preparing data,
follow the [editable installation instructions](installation.md) and run this
command from the COATI repository root:

```bash
python -m examples.synthetic.run_toy --dataset gaussian --output outputs/gaussian
```

To compare trajectories with and without synchronization, run the
[balanced Gaussian bump notebook](tutorials/syntheticdata/balancedGaussianbump.ipynb).
It takes about four minutes on an Apple M3 Max CPU.

## Choose modalities and population dynamics

| `multimodal` | `balanced` | Model |
| --- | --- | --- |
| `False` | `True` | Single-modality transport; default |
| `True` | `True` | Paired multi-modal transport |
| `False` | `False` | Single-modality transport with growth/mass change |
| `True` | `False` | Paired multi-modal transport with growth/mass change |

```python
config = ct.Config(multimodal=True, balanced=False,
                   iterations=500, learning_rate=1e-3, batch_size=64,
                   secondary_weight=.35)
paired = ct.TemporalData.from_npz("primary.npz", secondary_path="secondary.npz",
                                  keys=["t0", "t1"], times=[0., 1.])
result = ct.train_vector_field(paired, config)
```

An explicit multimodal choice uses secondary_weight=.35 unless overridden.
Explicit unbalanced mode uses growth_weight=1, mass_loss=True and mass_weight=1.
These presets are example starting values; inspect `config.to_dict()` and provide
settings for your data. Paired runs require corresponding primary/secondary rows
within each snapshot. A run with secondary data can still select multimodal=False.
COATI fits the FiLM or MLP map first and holds it fixed during trajectory training.

## Prepare your AnnData first

COATI recommends `obs["celltype"]`, `obs["time"]`, `obs["barcode"]` and matching
`obs_names`, with UMAP in `obsm["X_umap"]`. The preparation helper maps existing
fields on a copy and reports the conversion. See [input conventions](inputs.md).

```python
cells = ct.prepare_anndata(adata, use_rep="X_pca", time_key="time",
                           celltype_key="cell_type")
result = ct.train_vector_field(cells, multimodal=False, balanced=False)
result.plot_dynamics(cells)
```

For arrays, assemble AnnData automatically:

```python
cells = ct.prepare_anndata(embedding, time=cell_times, celltype=cell_types,
                           barcode=cell_ids, compute_umap=True)
result = ct.train_vector_field(cells, balanced=False)
result.plot_dynamics(cells)
```

If UMAP already exists, omit `compute_umap`; use the same original model features
for training and plotting. With a paired secondary representation select
`multimodal=True, secondary_obsm_key="X_atac"`. Categorical stages need an explicit
`time_mapping` into your intended training units.

The unbalanced view shows cell-type-colored streams beside instantaneous growth
with the same streams and labels. A balanced result produces only the motion
panel. For one-stage views, subset `cells`; pass `time=.5` only when you intend
a common-time field evaluation. See [growth and flow](velocity.md).

## Override or reuse settings

```python
config = ct.Config(iterations=500, learning_rate=1e-3)
result = ct.train_vector_field(data, config, iterations=1000, output_dir="outputs/run1")
config.save("config.json")
config = ct.Config.load("config.json")
restored = ct.load_result(result.output_dir)
velocity = restored.compute_velocity()  # evaluates at each observed cell's time
```

Overrides do not mutate the original Config. Output directories must be new.
Old fit/predict/plot names remain available for existing scripts.

## Scripts and notebooks

Run these commands from the COATI repository root. For the two `coati` commands,
supply your own snapshots and the matching AnnData file.

```bash
python -m examples.synthetic.run_velocity --output outputs/velocity-single
python -m examples.synthetic.run_velocity --multimodal --unbalanced --output outputs/velocity-multi
coati train-vector-field primary.npz --keys t0 t1 --times 0 1 --iterations 200 --output outputs/run
coati plot-velocity outputs/run cells.h5ad --use-rep X_pca --time-key time --color cell_type --output velocity.pdf
python -m jupyterlab notebooks/syntheticdata/balancedGaussianbump.ipynb
```

Install the visualization extra for the AnnData/UMAP toy script. It exports an
AnnData with computed vectors and arrow/grid/stream figures. Existing embeddings
can be plotted without fitting UMAP. Short toy runs verify functionality; they do
not establish convergence or biological accuracy.

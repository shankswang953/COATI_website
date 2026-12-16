# Installation

Use Python 3.10 or newer on macOS or Linux. The examples run on a CPU.

## Install directly from GitHub

```bash
python -m pip install "coati-trajectory[visualization] @ git+https://github.com/shankswang953/COATI.git"
```

Import the package as `coati`. The `visualization` extra installs AnnData and
UMAP support. Omit it if you only need the core training routines.

## Editable installation and notebooks

Clone the repository to get the example scripts, notebooks and demo data:

```bash
git clone https://github.com/shankswang953/COATI.git
cd COATI
python -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[notebooks,visualization]'
python -m jupyter lab notebooks/syntheticdata/balancedGaussianbump.ipynb
```

Run all cells in the [Gaussian bump notebook](tutorials/syntheticdata/balancedGaussianbump.ipynb)
to compare trajectories with and without synchronization. For your own data,
see the [quick start](quickstart.md).

## CPU and GPU

COATI uses the CPU by default. To use an NVIDIA GPU, install a CUDA-compatible
build of PyTorch and set `device="cuda:0"`. On supported Macs, use `device="mps"`.
With `device="auto"`, COATI checks for CUDA first, then MPS, and otherwise uses
the CPU. The automated tests run on CPUs.

If you encounter OpenMP conflicts on macOS, try a fresh virtual environment
rather than mixing conda and pip installations of numerical libraries.

## Building the documentation

See [COATI_website](https://github.com/shankswang953/COATI_website) for the
website source and local preview instructions.

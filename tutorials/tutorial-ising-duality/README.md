# Archive: Ising models, duality and kernels

This notebook explores connections between statistical physics and machine learning through small numerical experiments. This notebook is retained for reference and is not part of the current homework.

[Open the Jupyter notebook](ising_duality_codebook.ipynb)

## Topics

- Classical Ising model, Metropolis sampling and Kramers–Wannier duality.
- Hopfield associative memory.
- Transverse-field Ising model and exact diagonalization.
- Contextual feature maps and positive semidefinite kernel matrices.

Advanced sections introduce homology sectors, electric–magnetic duality, localization, synchronization and collective dynamics. These are optional research topics.

## Run locally

From the repository root:

```bash
cd tutorials/tutorial-ising-duality
python -m pip install -r requirements.txt
python -m jupyterlab ising_duality_codebook.ipynb
```

The scientific examples use NumPy and Matplotlib.

## Scientific considerations

Metropolis sampling is not a duality transformation. Hopfield and square-lattice Ising models have different interactions. Changing a homology sector is not necessarily energy-neutral. Electric–magnetic duality is introduced conceptually, not simulated. A positive semidefinite kernel alone does not demonstrate quantum advantage.

For the current course, see the [main Quimb notebook](../TUTORIAL_2026_2027/Quimb_DMRG_MPS_TFIM.ipynb) and [references](../../README.md#references).

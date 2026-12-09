# Running the Ising homework

## 1. Prepare an isolated environment

Use Python 3.11 or 3.12. If you already have a working environment, keep it.

Download the repository using GitHub's Code → Download ZIP, or clone it with Git. Extract the ZIP and open a terminal in the extracted repository root. From that directory, with [uv](https://docs.astral.sh/uv/getting-started/installation/) installed:

```bash
uv venv --python 3.12 .venv
uv pip install --python .venv -r tutorials/TUTORIAL_2026_2027/requirements.txt
uv run --no-project --python .venv jupyter lab tutorials/TUTORIAL_2026_2027
```

Alternatively, create a Python environment using VS Code or conda, activate it, and run `python -m pip install -r tutorials/TUTORIAL_2026_2027/requirements.txt` followed by `python -m jupyter lab tutorials/TUTORIAL_2026_2027`. Select that environment as the notebook kernel.

## 2. Run the starter experiment

Run the import cell and the starter cells in order. Skip the installation cell if the environment already contains the packages. Stop after the starter kernel comparison for the basic homework. The data/ and figures/ folders are created in the kernel working directory printed by the starter. GitHub's notebook preview does not execute Python.

| Profile | Spins | Fields | Maximum bond dimensions |
| --- | ---: | --- | --- |
| Small | 8 | 0.2, 0.5, 0.8 | 2, 4 |
| Standard | 12 | 0.2, 0.5, 0.8 | 4, 8 |
| Extended | 20 | 0.2, 0.5, 0.8 | 8, 16 |

These are suggested configurations, not measured performance guarantees. Change one parameter at a time. Optional Qibo and JAX experiments require their own packages.

## 3. Check your work

Use Tasks 1.1–6.2 in the notebook as your report checklist. Save the parameters, convergence information, features, kernel matrices and interpretation. If an import fails, check the selected kernel and install the missing package in that environment. If a calculation is too expensive, reduce the profile. Record errors and package versions.

[Development guide](../../supplement/DEVELOPMENT_GUIDE.md) · [Course syllabus](../../README.md)

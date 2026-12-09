# Introduction to Quantum Artificial Intelligence

**Jara Juana Bermejo Vega**

[2026] JJBV. Todos los derechos reservados.
Uso para estudiantes y autoaprendizaje: Se autoriza la consulta, descarga y ejecución de estos materiales exclusivamente para el estudio personal y el aprendizaje individual. Uso docente e institucional: Queda prohibida la reproducción, distribución, comunicación pública, proyección sistemática en aula o incorporación sustancial de estos materiales (textos, figuras, presentaciones o notebooks) en asignaturas, cursos o programas impartidos por terceros sin licencia o autorización expresa por escrito del autor, fuera de los límites legales del derecho de cita. Contacto para licencias docentes: [jbermejovega@go.ugr.es].

## Tutorials · 2026–2027

### 1. Find your experiment

Both notebooks study the transverse-field Ising model. Continue with the notebook and GitHub repository you are already working with. This walkthrough explains the existing practical; it introduces no new assignment or requirements.

- **[Quimb: DMRG, matrix product states and transverse-field Ising](tutorials/TUTORIAL_2026_2027/Quimb_DMRG_MPS_TFIM.ipynb)** — study physical properties using tensor networks.
- **[Variational Quantum Eigensolver: transverse-field Ising](tutorials/TUTORIAL_2026_2027/VQE_TFIM.ipynb)** — approximate ground-state energy using parameterized circuits.

### 2. Prepare and open Jupyter

#### 2.1 Download the materials

If you already have the repository, skip this download.

```bash
git clone https://github.com/jbermejovega/Quantum-AI-for-Queens.git
cd Quantum-AI-for-Queens
```

#### 2.2 Prepare your Python environment

Use a dedicated Python environment and install JupyterLab:

```bash
python -m pip install jupyterlab
```

#### 2.3 Open the notebook

```bash
jupyter lab tutorials/TUTORIAL_2026_2027
```

Read the notebook's installation and import cells. Starting JupyterLab does not install all scientific dependencies or certify successful execution. GPU acceleration is optional.

### 3. Run and understand the existing experiment

#### 3.1 Run the relevant cells

Read the explanations and execute the relevant code cells in order, including their dependencies. Start with the original parameters where practical. Larger calculations may take longer.

#### 3.2 Quimb: what are you looking at?

| Experiment | What to observe |
|---|---|
| Magnetization | Spin orientation as the field changes |
| Entanglement entropy | Entanglement across a cut |
| Bond dimension | Capacity of the tensor-network representation |
| Correlations | Relationships between spins |
| Exact diagonalization | Numerical reference for small systems |
| Benchmarks | Time required by different computational workloads |

#### 3.3 VQE: what are you looking at?

| Experiment | What to observe |
|---|---|
| Operators and circuit | Representation of the physical system |
| VQE optimization | Approximation to ground-state energy |
| Exact diagonalization and DMRG | Numerical reference methods |
| Figures | Energy estimates and execution times |

Check compatible Hamiltonian conventions and parameters before comparing energies.

### 4. Explore and interpret

#### 4.1 Change an existing parameter

Examples already present in the notebooks:

| Notebook | Parameter | Meaning |
|---|---|---|
| Quimb | `L`, `L_size` | Number of spins |
| Quimb | `j`, `j_int`, `bx` | Interaction and transverse field |
| Quimb | `chi`, `bond_dims` | Bond dimension |
| VQE | `L`, `h`, `nlayers` | System size, field and circuit layers |

One way to explore is to change one parameter, rerun the relevant calculation and compare the output. These are examples, not separate exercises.

#### 4.2 Explain the result

What did you change? What happened to the numbers or plots? What does that mean physically or computationally? Discuss limitations or unexpected results where relevant.

#### 4.3 Connect to machine learning

States, tensor networks, circuits and observables provide different representations of physical systems. Such representations can support comparison and analysis. A kernel is a comparison function satisfying appropriate mathematical conditions. These notebooks do not explicitly construct a contextual kernel.

### 5. Document your existing work

#### 5.1 Record the experiment

Use your existing GitHub repository to explain the experiment, parameters, results and interpretation. Record relevant Python and package versions, hardware and execution times when reporting results.

#### 5.2 If a cell fails

Record the error and any workaround you found. Explain why an alternative implementation should calculate the same quantity. You do not need to restart work already completed.

## References for the practical

- [Recursive QAOA · arXiv:2211.15832v2](tutorials/TUTORIAL_2026_2027/bibliography/2211.15832v2.pdf)
- [Renormalization group and Monte Carlo · arXiv:2401.04811v1](tutorials/TUTORIAL_2026_2027/bibliography/2401.04811v1.pdf)
- [Modified recursive QAOA · arXiv:2408.13207v2](tutorials/TUTORIAL_2026_2027/bibliography/2408.13207v2.pdf)
- [Ising model notes](tutorials/TUTORIAL_2026_2027/notes_ising.pdf)

## Other course tutorials

[Browse the tutorial index](tutorials/README.md) for the existing Ising, HHL and quantum data-fitting examples. Their authorship and existing licence notices remain applicable.

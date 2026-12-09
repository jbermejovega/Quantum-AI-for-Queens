# Introduction to Quantum Artificial Intelligence

**Jara Juana Bermejo Vega**

[2026] JJBV. Todos los derechos reservados.
Uso para estudiantes y autoaprendizaje: Se autoriza la consulta, descarga y ejecución de estos materiales exclusivamente para el estudio personal y el aprendizaje individual. Uso docente e institucional: Queda prohibida la reproducción, distribución, comunicación pública, proyección sistemática en aula o incorporación sustancial de estos materiales (textos, figuras, presentaciones o notebooks) en asignaturas, cursos o programas impartidos por terceros sin licencia o autorización expresa por escrito del autor, fuera de los límites legales del derecho de cita. Contacto para licencias docentes: [jbermejovega@go.ugr.es].

## Homework · 2026–2027

**Computational study of the transverse-field Ising model**

In this practical, we will study the transverse-field Ising model using Quimb, a Python library for quantum many-body simulations.

We will use the following Jupyter notebook, which contains the Python code, explanations and numerical experiments for our study.

**Jupyter notebook:** [Transverse-field Ising model with Quimb — Matrix Product States (MPS) and DMRG](tutorials/TUTORIAL_2026_2027/Quimb_DMRG_MPS_TFIM.ipynb)

How does changing a physical or numerical parameter affect the simulated system?

1. Run an existing experiment in the notebook.
2. Change an existing parameter, for example the transverse field or bond dimension.
3. Compare the results and explain what they mean.
4. Document your experiment, results and interpretation in your GitHub repository.

Quimb is sufficient. VQE is optional; if you have already started with VQE, continue with your existing work. You do not need to restart or complete every notebook experiment.

### Assessment

| Criterion | What makes it observable |
|---|---|
| Correct formulation and implementation | The model, method and parameters are identifiable and the calculation is appropriate. |
| Understanding of Ising and representations | The explanation connects the physical model to the representation used. Where kernels are studied, explain that connection too. |
| Numerical interpretation | Results or figures are explained, including relevant limitations. |
| Meaningful classical comparison | Where a comparison is made, the reference and conditions are identified. |
| Critical assessment of quantum behaviour or advantage | Claims are supported by the evidence; no particular numerical performance or quantum advantage is required. |

### Submission

For assessed coursework, use the existing course submission arrangements. The deadline and submission channel are not specified by this repository; consult the official course instructions. This guide does not set a new deadline. For independent study, no submission is required.

## Contents · Independent learning

The course is designed for independent work. The tutorial session has already taken place; no further tutorials are scheduled. Use the resources below when you need help. **These are learning materials, not additional homework.**

| I need help with… | Go to |
|---|---|
| Physics background or notebook choice | [Learning resources](#learning-resources) |
| Installing Python libraries or opening Jupyter | [Setup](#setup) |
| Understanding the code and plots | [Understanding the experiments](#understanding-the-experiments) |
| Changing parameters or understanding kernels | [Exploring and interpreting results](#exploring-and-interpreting-results) |
| Preparing my report or fixing errors | [Report and style guide](#report-and-style-guide) |
| Further study with VQE | [Optional extension: VQE](#optional-extension-vqe) |
| Reading and references | [Bibliography](#bibliography-and-learning-resources) |

## Lecture notes and codebook

<details>
<summary><strong>Learning bridge · notebooks, setup and experiments</strong></summary>

### Learning resources

Use these resources whenever you need background or help with the code. They are not a list of assessed tasks.

- **[Quimb: DMRG, matrix product states and transverse-field Ising](tutorials/TUTORIAL_2026_2027/Quimb_DMRG_MPS_TFIM.ipynb)** — study physical properties using tensor networks.
- **[Variational Quantum Eigensolver: transverse-field Ising](tutorials/TUTORIAL_2026_2027/VQE_TFIM.ipynb)** — optional further study: approximate ground-state energy using parameterized circuits.

### Setup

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

### Understanding the experiments

#### 3.1 Run the relevant cells

Read the explanations and execute the relevant code cells in order, including their dependencies. Start with the original parameters where practical. Larger calculations may take longer.

#### 3.2 Quimb: interpret the experiments

| Experiment | What to observe |
|---|---|
| Magnetization | Spin orientation as the field changes |
| Entanglement entropy | Entanglement across a cut |
| Bond dimension | Capacity of the tensor-network representation |
| Correlations | Relationships between spins |
| Exact diagonalization | Numerical reference for small systems |
| Benchmarks | Time required by different computational workloads |

#### 3.3 Optional VQE: interpret the experiments

| Experiment | What to observe |
|---|---|
| Operators and circuit | Representation of the physical system |
| VQE optimization | Approximation to ground-state energy |
| Exact diagonalization and DMRG | Numerical reference methods |
| Figures | Energy estimates and execution times |

Check compatible Hamiltonian conventions and parameters before comparing energies.

### Exploring and interpreting results

#### 4.1 Change an existing parameter

Examples already present in the notebooks:

| Notebook | Parameter | Meaning |
|---|---|---|
| Quimb | `L`, `L_size` | Number of spins |
| Quimb | `j`, `j_int`, `bx` | Interaction and transverse field |
| Quimb | `chi`, `bond_dims` | Bond dimension |
| VQE (optional) | `L`, `h`, `nlayers` | System size, field and circuit layers |

One way to explore is to change one parameter, rerun the relevant calculation and compare the output. These are examples, not separate exercises.

#### 4.2 Explain the result

What did you change? What happened to the numbers or plots? What does that mean physically or computationally? Discuss limitations or unexpected results where relevant.

#### 4.3 Connect to machine learning

States, tensor networks, circuits and observables provide different representations of physical systems. Such representations can support comparison and analysis. A kernel is a comparison function satisfying appropriate mathematical conditions. These notebooks do not explicitly construct a contextual kernel.

The notebooks provide representations and simulations, not an explicit contextual-kernel implementation. This guide does not replace the syllabus or change existing assessment arrangements.

</details>

<details>
<summary><strong>Report and style guide · documentation and troubleshooting</strong></summary>

### Report and style guide

#### Record the experiment

Use your existing GitHub repository to explain the experiment, parameters, results and interpretation. Record relevant Python and package versions, hardware and execution times when reporting results.

An illustrative repository layout is `README.md` plus your existing notebook or Python code and results. Equivalent layouts are fine.

#### Debugging and reporting errors

Record the error and any workaround you found. Explain why an alternative implementation should calculate the same quantity. You do not need to restart work already completed.

**Known Quimb issues:** The legend call in cell 20 (index 19) needed a closing parenthesis before `plt.xticks`; this has been corrected on the draft branch. Older copies may still need the fix. In the local magnetization block (index 6), a reported workaround for the ndarray dimension error is `np.real(psi.local_expectation_canonical(Z_op, where=site_central, normalized=True))`. This workaround has been reported to run, but its numerical equivalence has not yet been independently verified.

</details>

<details>
<summary><strong>Optional extension · VQE</strong></summary>

### Optional extension: VQE

**Question:** How does a parameterized circuit approximate the ground-state energy?

Use the existing VQE experiment if this is your chosen route. Explore its parameters or existing numerical comparisons. When comparing energies, check that the physical parameters and Hamiltonian conventions agree.

**Evidence of understanding:** identifiable circuit or experiment settings, energy results, and an interpretation of the approximation and its limitations.

</details>

## Bibliography and learning resources

The references below are already included in the course repository. The labels for the research papers describe their topics; the arXiv identifiers specify the exact versions. Use them as background reading, not as additional assessed tasks.

### B1. Course materials

| Reference | Resource | Suggested use |
|---|---|---|
| B1.1 | [Ising model notes](tutorials/TUTORIAL_2026_2027/notes_ising.pdf) | Physical background for both notebooks |
| B1.2 | [Quimb: DMRG, MPS and TFIM](tutorials/TUTORIAL_2026_2027/Quimb_DMRG_MPS_TFIM.ipynb) | Tensor-network simulations and observables |
| B1.3 | [VQE: TFIM](tutorials/TUTORIAL_2026_2027/VQE_TFIM.ipynb) | Variational circuits and numerical comparisons |

### B2. Research papers

| Reference | Topic and version | Resource |
|---|---|---|
| B2.1 | Recursive QAOA — arXiv:2211.15832v2 | [Course PDF](tutorials/TUTORIAL_2026_2027/bibliography/2211.15832v2.pdf) |
| B2.2 | Renormalization group and Monte Carlo — arXiv:2401.04811v1 | [Course PDF](tutorials/TUTORIAL_2026_2027/bibliography/2401.04811v1.pdf) |
| B2.3 | Modified recursive QAOA — arXiv:2408.13207v2 | [Course PDF](tutorials/TUTORIAL_2026_2027/bibliography/2408.13207v2.pdf) |

## Other course tutorials

[Browse the tutorial index](tutorials/README.md) for the existing Ising, HHL and quantum data-fitting examples. Their authorship and existing licence notices remain applicable.

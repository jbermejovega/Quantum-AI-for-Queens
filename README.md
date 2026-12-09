# Introduction to Quantum Artificial Intelligence

**Jara Juana Bermejo Vega**

[2026] JJBV. Todos los derechos reservados.
Uso para estudiantes y autoaprendizaje: Se autoriza la consulta, descarga y ejecución de estos materiales exclusivamente para el estudio personal y el aprendizaje individual. Uso docente e institucional: Queda prohibida la reproducción, distribución, comunicación pública, proyección sistemática en aula o incorporación sustancial de estos materiales (textos, figuras, presentaciones o notebooks) en asignaturas, cursos o programas impartidos por terceros sin licencia o autorización expresa por escrito del autor, fuera de los límites legales del derecho de cita. Contacto para licencias docentes: [jbermejovega@go.ugr.es].

## Quantum Machine Learning · QST CSIC Master · 2026–2027

This practical introduces tensor networks as a tool for modelling, optimization and numerical experimentation. We use the transverse-field Ising model (TFIM) and the density matrix renormalization group (DMRG) to explore the relationship between a physical model, its computational representation and the results we obtain.

## Course map

| What we want to do | Where to start |
| --- | --- |
| Complete the homework | [Homework](#homework) |
| Understand the model and algorithm | [Tutorial guide](#tutorial-guide) |
| Install and run the software | [Setup](#setup) |
| Choose a simulation | [Experiment map](#experiment-map) |
| Explain and document results | [Report guide](#report-guide) |
| Explore variational circuits | [Optional VQE tutorial](#optional-vqe-tutorial) |
| Read the theory | [References](#references) |

## Homework

**Computational study of the transverse-field Ising model using MPS and DMRG.**

Open the [Quimb homework notebook](tutorials/TUTORIAL_2026_2027/Quimb_DMRG_MPS_TFIM.ipynb). It contains the scientific explanations, executable simulations and plotting code.

Choose an existing experiment and work through the following tasks:

1. **Model:** identify the Hamiltonian, physical parameters and observable you want to study.
2. **Compute and optimize:** run the relevant notebook cells to approximate the ground state using DMRG.
3. **Explore:** change an existing physical or numerical parameter, rerun the calculation and compare with your initial result.
4. **Plot and interpret:** use the existing plotting code to visualize the results. Explain what changes, what stays fixed and what the results mean physically or computationally.
5. **Document:** record the experiment, parameters, results and interpretation in your GitHub repository.

For example, Section 4 of the Quimb notebook varies the bond dimension at fixed field and chain length. Compare energy per site and entanglement entropy for different bond dimensions to investigate how representation capacity affects the approximation.

Quimb is sufficient for this practical. VQE is an optional alternative or extension; you may continue with the experiment you have already chosen.

### Assessment


| Criterion | What makes it observable |
|---|---|
| Correct formulation and implementation | The model, method and parameters are identifiable and the calculation is appropriate. |
| Understanding of Ising and representations | The explanation connects the physical model to the representation used. Where kernels are studied, explain that connection too. |
| Numerical interpretation | Results or figures are explained, including relevant limitations. |
| Meaningful classical comparison | Where a comparison is made, the reference and conditions are identified. |
| Critical assessment of quantum behaviour or advantage | Claims are supported by the evidence; no particular numerical performance or quantum advantage is required. |

### Submission

Use your existing GitHub repository to document the work. Follow the official course instructions for the submission channel and deadline. Independent learners can use the materials without submitting work.

## Tutorial guide

For the physical background, read the [Ising lecture notes](tutorials/TUTORIAL_2026_2027/notes_ising.pdf). The TFIM and its critical behaviour are discussed in Refs. [1–2]; tensor-network representations and DMRG in Refs. [3–5]. Quimb provides the implementation [8]. Ising models also arise in combinatorial optimization [9].

The tutorial explains how to carry out the homework. Use the sections that support your chosen experiment.

| Concept | Role in the simulation |
| --- | --- |
| Hamiltonian | Defines the physical model and energy objective |
| Matrix product operator (MPO) | Compact representation of the Hamiltonian |
| Matrix product state (MPS) | Parameterized representation of the quantum state |
| Bond dimension | Controls representation capacity |
| DMRG | Optimizes the tensors to approximate the ground state |
| Observables | Extract numerical information from the optimized state |
| Plots | Make trends and comparisons visible |

From a machine-learning perspective, the MPS tensors are adjustable parameters, the energy is the objective function and DMRG is the optimization procedure. This is variational optimization rather than supervised learning on labelled data. The computed observables can also serve as features for further analysis. The notebooks do not explicitly construct a contextual kernel.

### Setup

Download the repository if you do not already have it:

```bash
git clone https://github.com/jbermejovega/Quantum-AI-for-Queens.git
cd Quantum-AI-for-Queens
```

In a dedicated Python environment, install JupyterLab and open the tutorial folder:

```bash
python -m pip install jupyterlab
jupyter lab tutorials/TUTORIAL_2026_2027
```

Run the notebook's installation and import cells in your chosen kernel. Execute the cells of your experiment in order, including their dependencies. Start with smaller systems or bond dimensions if necessary. GPU acceleration is optional.

### Experiment map

The entanglement and critical-scaling experiments draw on Refs. [6–7]. The optional synthetic SVD benchmark uses JAX [10].

All section numbers refer to the [Quimb notebook](tutorials/TUTORIAL_2026_2027/Quimb_DMRG_MPS_TFIM.ipynb).

| Section | Experiment | Parameter to explore | Result to interpret |
| --- | --- | --- | --- |
| 3 | Magnetization and critical behaviour | Field or chain length | Local expectation, reference comparison and fitted exponent |
| 4 | Entanglement and convergence | Field, cut position or bond dimension | Entropy, central charge and energy per site |
| 5 | Computational cost | Bond dimension | Elapsed time |
| 6 | Spin correlations | Field or distance | Connected correlation and decay exponent |
| 7 | Exact diagonalization (optional) | Chain length or field | Energy and timing for small systems |
| 8 | Computational performance (optional) | Bond dimension or workload size | Timing of distinct numerical workloads |

When comparing results, check the Hamiltonian conventions, boundary conditions and observable definitions. The notebook explains the limitations of its analytical reference and distinguishes actual DMRG timings from synthetic SVD benchmarks.

### Report guide

A useful report explains the question, model, method, parameters, results and interpretation. Include the relevant code or notebook and figures in your existing repository. Record package versions and hardware where they matter, especially for timing comparisons. Equivalent repository layouts are fine.

If a calculation fails, record the error and explain any workaround. Older Quimb notebook copies may contain a missing closing parenthesis in the legend call or a global contraction that exceeds NumPy's dimension limit. The current notebook contains the syntax correction and a local expectation implementation; the latter's numerical equivalence has not been independently verified.

### Optional VQE tutorial

[Variational Quantum Eigensolver — TFIM](tutorials/TUTORIAL_2026_2027/VQE_TFIM.ipynb) explores a parameterized quantum circuit as a ground-state representation. Compare energy estimates and optimization behaviour using the existing experiments. Match physical parameters and Hamiltonian conventions before comparing methods.

## References

The following literature supports the physical models, tensor-network methods and numerical implementations used in the tutorials.

1. P. Pfeuty, “The one-dimensional Ising model with a transverse field,” *Annals of Physics* **57**, 79–90 (1970).
2. S. Sachdev, *Quantum Phase Transitions*, 2nd ed. (Cambridge University Press, 2011).
3. R. Orús, “A practical introduction to tensor networks: Matrix product states and projected entangled pair states,” *Annals of Physics* **349**, 117–158 (2014). [arXiv:1306.2164](https://arxiv.org/abs/1306.2164).
4. S. R. White, “Density matrix formulation for quantum renormalization groups,” *Physical Review Letters* **69**, 2863–2866 (1992). [DOI](https://doi.org/10.1103/PhysRevLett.69.2863).
5. U. Schollwöck, “The density-matrix renormalization group,” *Reviews of Modern Physics* **77**, 259–315 (2005). [arXiv:cond-mat/0409292](https://arxiv.org/abs/cond-mat/0409292).
6. J. Eisert, M. Cramer, and M. B. Plenio, “Area laws for the entanglement entropy,” *Reviews of Modern Physics* **82**, 277–306 (2010). [arXiv:0808.3773](https://arxiv.org/abs/0808.3773).
7. P. Calabrese and J. Cardy, “Entanglement entropy and conformal field theory,” *Journal of Physics A: Mathematical and Theoretical* **42**, 504005 (2009). [arXiv:0905.4013](https://arxiv.org/abs/0905.4013).
8. J. Gray, *Quimb: documentation*. [Software documentation](https://quimb.readthedocs.io/en/latest/).
9. A. Lucas, “Ising formulations of many NP problems” (2014). [arXiv:1302.5843](https://arxiv.org/abs/1302.5843).
10. The JAX Authors, *JAX documentation*. [Software documentation](https://docs.jax.dev/en/latest/).

## Other course tutorials

[Browse the existing research-paper collection](tutorials/TUTORIAL_2026_2027/bibliography/) for further reading on related optimization methods.

[Browse the tutorial index](tutorials/README.md) for the existing Ising, HHL and quantum data-fitting examples. Their authorship and existing licence notices remain applicable.

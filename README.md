# Introduction to Quantum Artificial Intelligence

**Jara Juana Bermejo Vega**

## Quantum Machine Learning · QST CSIC Master · 2026–2027

**[Open the homework: DMRG and the transverse-field Ising model](tutorials/TUTORIAL_2026_2027/Quimb_DMRG_MPS_TFIM.ipynb)**

## Homework

Prepare one computational scientific report using a parameterized family of transverse-field Ising models. Reuse the same simulations across the six tasks. The numbered questions guide the report; they are not separate projects.

### Task 1 — Model

- **1.1** Define the Hamiltonian, boundary conditions and meaning of the coupling and transverse field in the chosen convention.
- **1.2** Fix the chain length and coupling. Select at least three field values, or a smaller justified set if resources are limited. What physical changes do you expect?

### Task 2 — Represent

- **2.1** Use DMRG to approximate the ground state for each instance. Record the parameters, convergence information and one or two observables.
- **2.2** At one fixed field, compare two maximum bond dimensions. How does representation capacity affect the energy or observable? Explain the role of MPS and DMRG.

### Task 3 — Construct

- **3.1** Choose the same observables for every instance, or normalized states in a common Hilbert space. Define the feature map.
- **3.2** Construct the kernel matrix using the chosen representation. State the kernel formula and include the code.

### Task 4 — Analyse

- **4.1** Plot the kernel matrix with field values on both axes. Check symmetry and positive semidefiniteness within numerical tolerance.
- **4.2** Compare selected entries. What physical similarities or differences does the representation capture? What information might it discard?

### Task 5 — Validate

- **5.1** Construct a classical reference, for example a Gaussian kernel directly on the field values. Explain its parameters.
- **5.2** Compare the two matrices on the same instances. What does the comparison establish? If useful, separately validate a small-system energy against a matched exact calculation.

### Task 6 — Discuss

- **6.1** Summarize the findings using your figures and numerical evidence.
- **6.2** Discuss approximation, convergence, computational resources and whether the results establish any quantum advantage. Identify limitations and possible improvements.

### Computational resources

Start with 12–20 spins, three field values (e.g. 0.2, 0.5 and 0.8 in the notebook's convention), and maximum bond dimensions 4 and 8. These are suggestions; smaller systems are acceptable. Keep other parameters fixed when comparing results. Record convergence and reduce the calculation if it exceeds your available resources.

A CPU is sufficient for the intended small experiment. Larger systems, finer parameter grids, critical exponent fits, VQE and performance benchmarks are optional extensions. A thorough investigation of scalability, accuracy and efficiency is valued when supported by evidence. Hardware access alone is not an assessment criterion.

Continue any work already started with the original tutorials. Use the six tasks to organize your report; you do not need to restart or reproduce every simulation.

### Kernel construction

For a fixed list of observables, collect one feature vector per instance as a row of a NumPy array `X`. The linear kernel is `K = X @ X.T`. Alternatively, compare normalized states using squared overlaps. For a classical reference on the field array `b`, choose a positive width `sigma` and compute `np.exp(-(b[:, None] - b[None, :])**2 / (2*sigma**2))`. Plot the matrices with Matplotlib and explain the choice of features, scale and reference. The notebook supplies the state and observable calculations.

### Software

| Library | Purpose |
| --- | --- |
| NumPy | Arrays, numerical operations and kernels. |
| Quimb | Quantum states, tensor networks and DMRG. |
| SciPy | Numerical solvers and fitting. |
| Matplotlib | Scientific figures. |
| pandas | Optional benchmark tables and CSV export. |
| Qibo | Optional exact diagonalization. |
| JAX | Optional compiled numerical workloads on supported devices. |

## Supplementary learning materials

[Learning to develop scientific software — setup, Python, VS Code, Git and Jupyter](supplement/DEVELOPMENT_GUIDE.md). Use this guide for independent practice with development tools and scientific computing.

## From artificial intelligence to quantum machine learning

### What does it mean to learn?

A learning system uses experience or data to improve its performance on a task. In supervised learning, examples have targets; in unsupervised learning, we seek structure without prescribed labels. Training adjusts model parameters, generalization concerns performance on unseen examples, and trainability concerns whether the optimization can be carried out effectively. Solving an optimization problem is related to learning, but does not by itself establish generalization.

Across these paradigms, five questions recur: how do we represent information, compose simple operations, extract structure, optimize a model and account for computational resources?

### Local rules and collective behaviour

Automata describe systems through states and transition rules. In cellular automata, local update rules can generate complex global patterns. The Ising model instead assigns an energy to configurations of interacting binary variables. It does not specify a dynamics until we choose an update rule. Both examples illustrate how local interactions can generate collective structure.

For spins $s_i$ taking values +1 or -1, a classical Ising energy is

$
E(s)=-\sum_{i\lt j}J_{ij}s_is_j-\sum_i h_i s_i.
$

Choosing the couplings and fields can encode binary optimization problems [9]. The simple uniform chain used here is a benchmark, not a claim that every Ising problem is computationally hard.

### Re-quantization: what changes?

Replacing binary spin variables with Pauli operators and introducing a transverse field gives, in a conventional ferromagnetic normalization,

$
H=-J\sum_i Z_i Z_{i+1}-b\sum_i X_i.
$

The noncommuting terms produce quantum fluctuations. The one-dimensional model has a well-understood quantum phase transition [1, 2]. The notebook uses the library's own spin normalization; its field parameter must not be identified with the coefficient in this equation without checking conventions.

Quantum representations change the available states, operations and measurement statistics. They need not make a problem harder or easier to solve. Classical simulation is a way to investigate that distinction.

### Representation, information and capacity

A general state of L qubits requires exponentially many amplitudes. Matrix product states (MPS) represent these amplitudes through a chain of local tensors [3]. The bond dimension controls the capacity of this representation: across a single bond of dimension chi, the entropy in bits cannot exceed log2(chi). Entanglement area laws and critical scaling explain why some states are easier to approximate than others [6, 7].

This is a concrete analogue of choosing a feature dimension, matrix rank or neural-network architecture. Tensor networks also support supervised learning when supplied with a data encoding and a suitable loss [11].

### Optimization and quantum-inspired learning

DMRG optimizes MPS tensors to approximate the ground state by minimizing the Rayleigh quotient [4, 5]:

$
\mathcal L(A;x)=\frac{\langle\psi(A)|H(x)|\psi(A)\rangle}{\langle\psi(A)|\psi(A)\rangle}.
$

Here x denotes the physical instance and A the adjustable tensors. DMRG uses local optimization and singular-value truncation; it is not supervised training. We use Quimb [8] to explore how representation capacity, correlations and computational effort interact. Regression in the notebook provides a separate example of fitting a model to numerical data.

### Features, similarity and kernels

At fixed chain length, varying the field generates a family of Ising instances. For each instance, DMRG produces an approximate state. A fixed list of observables gives a feature vector; its inner product with another feature vector defines a classical kernel. Alternatively, the squared overlap of normalized states in a common Hilbert space defines a quantum-state kernel [12].

Both kernels are positive semidefinite Gram constructions. A quantum-state kernel is not automatically a contextuality witness. The point of the exercise is to understand what the representation and its similarities reveal about the Ising problem, rather than duplicate the separate SVM classification exercise.

### What can quantum advantage mean?

A useful comparison specifies the task, accuracy, input access and computational resources. Expressivity does not guarantee trainability, and a quantum representation may admit efficient classical simulation. DMRG is a classical, quantum-inspired method that helps us explore these limits. The optional JAX benchmark [10] measures a synthetic workload and does not demonstrate a DMRG speedup or quantum advantage.

These ideas motivate the subsequent course topics: PCA and clustering explore structure; neural networks learn parameterized functions; SVMs use similarity; quantum kernels and quantum neural networks explore alternative representations and operations.

## Assessment

| Criterion | What makes it observable |
|---|---|
| Correct formulation and implementation | The model, method and parameters are identifiable and the calculation is appropriate. |
| Understanding of Ising and representations | The explanation connects the physical model to the representation used. Explain the connection to the chosen kernel. |
| Numerical interpretation | Results or figures are explained, including relevant limitations. |
| Meaningful classical comparison | The reference and comparison conditions are identified. |
| Critical assessment of quantum behaviour or advantage | Claims are supported by the evidence; no particular numerical performance or quantum advantage is required. |

## Submission

Submit a link to your GitHub repository according to the official course instructions for the deadline and submission channel. Include a readable report, executable code, parameter values, figures or tables, and your own interpretation. Record the dependencies and execution procedure. Use the six tasks above as a self-assessment checklist. Independent learners can use the materials without submitting work.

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
11. E. M. Stoudenmire and D. J. Schwab, “Supervised Learning with Tensor Networks,” *Advances in Neural Information Processing Systems* **29** (2016). [arXiv:1605.05775](https://arxiv.org/abs/1605.05775).
12. M. Schuld and N. Killoran, “Quantum Machine Learning in Feature Hilbert Spaces,” *Physical Review Letters* **122**, 040504 (2019). [DOI](https://doi.org/10.1103/PhysRevLett.122.040504).

[2026] JJBV. Todos los derechos reservados.
Uso para estudiantes y autoaprendizaje: Se autoriza la consulta, descarga y ejecución de estos materiales exclusivamente para el estudio personal y el aprendizaje individual. Uso docente e institucional: Queda prohibida la reproducción, distribución, comunicación pública, proyección sistemática en aula o incorporación sustancial de estos materiales (textos, figuras, presentaciones o notebooks) en asignaturas, cursos o programas impartidos por terceros sin licencia o autorización expresa por escrito del autor, fuera de los límites legales del derecho de cita. Contacto para licencias docentes: [jbermejovega@go.ugr.es].

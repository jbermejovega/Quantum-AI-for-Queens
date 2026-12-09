# Introduction to Quantum Artificial Intelligence

**Jara Juana Bermejo Vega**

## Quantum Machine Learning · QST CSIC Master · 2026–2027

**[Open the homework: DMRG and the transverse-field Ising model](tutorials/TUTORIAL_2026_2027/Quimb_DMRG_MPS_TFIM.ipynb)**

## Why Ising and DMRG in a QML course?

An Ising energy assigns a cost to a configuration of binary variables. Choosing couplings and fields can encode combinatorial optimization problems [9]. The one-dimensional transverse-field Ising model adds noncommuting quantum terms and provides a tractable benchmark for studying correlations and criticality [1, 2].

We represent the quantum state with an MPS and minimize its energy with DMRG [3–5]. The tensors are adjustable parameters, the bond dimension controls representation capacity, and the Hamiltonian defines the objective. This is variational optimization, not supervised learning. Tensor networks can also be used for supervised learning with a different objective and data encoding [11].

For a fixed chain length and a fixed list of observables, each choice of physical parameters x produces an approximate state and a vector of expectation values phi(x). These vectors can be used as features. A possible kernel is their inner product; another is the squared overlap of normalized states in the same Hilbert space [12]. Both constructions give positive semidefinite Gram matrices. Neither is implemented in this notebook, and neither alone establishes quantum contextuality or advantage.

The homework focuses on modelling, optimizing, computing, plotting and interpreting the existing simulations. The bond-dimension experiment illustrates the relationship between representation capacity and numerical accuracy; the entropy and correlation experiments explore the information contained in the representation [6, 7]. Quimb supplies the solver [8]. The optional JAX benchmark [10] measures a synthetic workload, not quantum advantage.

## Homework

1. Open the notebook and run the installation and import cells.
2. Choose one simulation. Identify the Hamiltonian, parameters and observable.
3. Run the simulation to obtain a ground-state approximation.
4. Change one parameter and repeat the calculation.
5. Plot and compare the results.
6. Explain what the results mean and identify relevant limitations.
7. Document your experiment, code and results in your GitHub repository.

For a starting example, use the bond-dimension experiment in Section 4. Quimb is sufficient; VQE is optional. Follow the official course submission instructions.

## Assessment


| Criterion | What makes it observable |
|---|---|
| Correct formulation and implementation | The model, method and parameters are identifiable and the calculation is appropriate. |
| Understanding of Ising and representations | The explanation connects the physical model to the representation used. Where kernels are studied, explain that connection too. |
| Numerical interpretation | Results or figures are explained, including relevant limitations. |
| Meaningful classical comparison | Where a comparison is made, the reference and conditions are identified. |
| Critical assessment of quantum behaviour or advantage | Claims are supported by the evidence; no particular numerical performance or quantum advantage is required. |

## Submission

Use your existing GitHub repository to document the work. Follow the official course instructions for the submission channel and deadline. Independent learners can use the materials without submitting work.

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

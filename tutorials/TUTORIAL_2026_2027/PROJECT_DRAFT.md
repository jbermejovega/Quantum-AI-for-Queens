# From Ising to Learning — PACA PDG
> Instructor review draft. Not an approved assignment or deadline. Existing authorship and licence notices remain applicable.

## Project
Build a reproducible scientific repository connecting Ising instances, physical simulation, representation, contextual or quantum kernels, and critical interpretation. The existing notebooks are resources, not a checklist of mandatory computations.

```mermaid
flowchart TD
 A[Theory and Ising instances] --> B[Simulation: MPS DMRG or VQE]
 B --> C[Representation or feature map]
 C --> D[Contextual or quantum kernel]
 A --> E[Classical reference]
 D --> F[Matrix analysis and critical interpretation]
 E --> F
```

## P01 — Model and simulate
Read the [Ising notes](notes_ising.pdf) and course theory. Define a small family of instances, select relevant notebook cells, run and modify an experiment. Record Hamiltonian conventions, parameters, environment and results. Suggested starting point: small CPU-compatible systems, not the full L=100/200 sweeps.

## P02 — Represent and compare
Define what one data point means, select a representation and explain its connection to the physical model. Construct a contextual or quantum kernel and inspect its matrix. Compare with an appropriate classical reference on the same instances. One possible route (not prescribed): normalized ground-state fidelity versus a classical kernel on input parameters. Another: a kernel on physical descriptors, explicitly distinguishing quantum-derived data from a quantum-computed kernel. No mandatory SVM.

## P03 — Interpret
Explain what the matrix reveals about the physical instances, how approximation and representation affect the result, and what the comparison does or does not establish about quantum advantage.

## Notebook resource map (zero-based cell indices)
| Quimb cells | Learning resource |
|---|---|
| 0–2 | Environment and imports |
| 3–6 | MPO, MPS, DMRG and parameter sweep |
| 7–11 | Magnetization, theory and error |
| 12–13 | Critical exponent fitting |
| 14–17 | Entanglement and CFT fitting |
| 18–19 | Bond dimension and approximation |
| 20–21 | Timing versus bond dimension |
| 22–25 | Correlation descriptors and fitting |
| 26–29 | Exact diagonalization |
| 30–32 | CPU benchmark |
| 33–35 | Synthetic SVD microbenchmark and provenance; not equivalent DMRG GPU benchmark |
| VQE cells | Learning resource |
| 0–5 | Environment and backend |
| 6–7 | Circuit and operators |
| 8–9 | Exact and DMRG references |
| 10 | Ansatz, cost and optimization |
| 11–12 | Experiment orchestration; align Hamiltonian parameters first |
| 13–14 | Energy and timing interpretation |

For each selected cell: read, identify, execute, modify, interpret, reuse.

## Suggested repository structure
README.md (question, method, execution instructions, results and limitations); notebooks/ (student experiments); environment specification; results/ (figures and data). Link to original materials rather than republishing them without authorization. Public visibility, individual/group work and submission channel require instructor confirmation.

## Original assessment criteria (6 October 2026)
- Correctness of formulation and implementation.
- Understanding the connection between Ising model, representation and kernel.
- Correct interpretation of numerical results.
- Meaningful comparison with the classical reference.
- Critical assessment of claims of quantum advantage or genuinely quantum behaviour.

## Instructor-only review notes
Static inspection only; no execution certification. Quimb cells 8–9 use a magnetization formula whose parameter convention must be checked against the actual MPO. Cell 23 labels bx=0.8 but passes 1; check connected vs full correlation semantics. Cell 21 varies chi at fixed L despite heading. Cells 34–35 compare synthetic random-matrix SVD with CPU DMRG and manually transcribed data; do not treat as matched speedup. VQE cells 8–11 compare bx=1, bx=0.5 and h=1 defaults; align Hamiltonian sign, normalization, boundaries and field before comparison. VQE training returns energy before last update and not the state or optimized parameters; a state-kernel route needs a small adapter. Quimb/Qibo conventions also need checking. No claim of runtime compatibility. Degenerate ground states require a documented selection rule if using fidelity.

## Decisions pending
Deadline, submission channel, repository visibility, individual/group work, whether one simulation route suffices, optional extensions, and whether to provide a short kernel scaffold. No new grading weights or requirements adopted.

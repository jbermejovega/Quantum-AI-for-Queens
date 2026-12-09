# Introduction to Quantum Artificial Intelligence

**Jara Juana Bermejo Vega**

Quantum Machine Learning · QST CSIC Master · 2026–2027

**[Open the homework — Ising, MPS and DMRG](tutorials/TUTORIAL_2026_2027/Quimb_DMRG_MPS_TFIM.ipynb)**

## Syllabus

- **AI and machine learning:** learning paradigms, training, generalization, trainability; automata and Ising models as running examples; current questions.
- **Quantum machine learning:** quantum representations, quantum-inspired methods, optimization, expressivity, classical simulability and quantum advantage.

## Homework

One computational scientific report on the transverse-field Ising model.

1. **Model.** Construct a parameterized family of Ising instances.
2. **Represent.** Approximate ground states with MPS/DMRG; study representation capacity.
3. **Construct.** Define a feature map and construct a kernel from quantum-state-derived features (or a quantum-state kernel).
4. **Analyse.** Interpret the kernel matrix in relation to the physical model.
5. **Validate.** Compare with a suitable classical reference.
6. **Discuss.** Assess numerical limitations, computational resources and potential quantum advantage.

### Computational resources

Start with 12–20 spins, three fields and bond dimensions 4 and 8; smaller justified experiments are welcome. Reuse existing work. Larger simulations, critical scaling, VQE and benchmarks are optional.

## Assessment

Correct formulation and implementation; understanding of Ising and representations; numerical interpretation; meaningful classical comparison; critical assessment of quantum behaviour and advantage. Scientific quality and justified efficiency matter, not hardware ownership. See the [100-point rubric and evidence checklist](tutorials/TUTORIAL_2026_2027/Quimb_DMRG_MPS_TFIM.ipynb#assessment-rubric).

## Submission

Submit a link to your GitHub repository containing a scientific report in **codebook style**: a readable narrative integrating executable code, model and parameters, figures, numerical results and interpretation. Organize it by the six homework tasks and include instructions for reproducing the calculations. See the [scientific software development guide](supplement/DEVELOPMENT_GUIDE.md) for help with Python, Git and Jupyter. Deadline: Sunday, 10 January 2027, 23:59 (Spain mainland time, CET). Send the GitHub repository link to the internal UIMP course email address already communicated to students.

## Supplementary learning materials

- Report examples: [N-body simulation](https://github.com/jbermejovega/2526_Computacional/blob/main/voluntario1/Voluntario_1.ipynb) · [Hopfield network](https://github.com/jbermejovega/2526_Computacional/blob/main/voluntario2/Voluntario2.ipynb) (in Spanish).

- [Scientific software development — Python, Git, VS Code and Jupyter](supplement/DEVELOPMENT_GUIDE.md)
- [Scientific foundations and references](supplement/SCIENTIFIC_FOUNDATIONS.md)
- [Ising lecture notes](tutorials/TUTORIAL_2026_2027/notes_ising.pdf)

[2026] JJBV. Todos los derechos reservados.
Uso para estudiantes y autoaprendizaje: Se autoriza la consulta, descarga y ejecución de estos materiales exclusivamente para el estudio personal y el aprendizaje individual. Uso docente e institucional: Queda prohibida la reproducción, distribución, comunicación pública, proyección sistemática en aula o incorporación sustancial de estos materiales (textos, figuras, presentaciones o notebooks) en asignaturas, cursos o programas impartidos por terceros sin licencia o autorización expresa por escrito del autor, fuera de los límites legales del derecho de cita. Contacto para licencias docentes: [jbermejovega@go.ugr.es].

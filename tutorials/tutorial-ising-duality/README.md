# Codebook 2026 — Ising, duality and contextual kernels

**Course:** Quantum Machine Learning · UIMP  
**Audience:** Physics · Mathematics · Computer Science  

## Install

Install the scientific dependencies and open the notebook:

```bash
git clone https://github.com/jbermejovega/Quantum-AI-for-Queens.git
cd Quantum-AI-for-Queens/tutorials/tutorial-ising-duality

python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab ising_duality_codebook.ipynb
```

On Windows PowerShell, activate with:

```powershell
.venv\Scripts\Activate.ps1
```

## Topics

1. Classical Ising model and local Metropolis dynamics.
2. Onsager critical scale and Kramers–Wannier dual coupling.
3. Hopfield associative memory as an Ising-like energy model.
4. Transverse-field quantum Ising model.
5. Genus-2 homology sectors and non-contractible logical loops.
6. Montonen–Olive as an advanced strong/weak electric–magnetic comparison.
7. Contextual feature maps, PSD kernels and a classical reference.
8. Critical resource accounting before any quantum-advantage claim.

## Research appendices — not assessed in the base course

The notebook also keeps optional research bridges for TFG/TFM/PhD work:

- Anderson and Aubry–André localization;
- circle map, Arnold tongues and Kuramoto order;
- 1D/2D swarmalators;
- Bose/Jaynes–Cummings–Hubbard vocabulary.

## Scientific boundary

The codebook distinguishes these statements:

- Kramers–Wannier duality is **not** a Metropolis update rule.
- A non-contractible loop operation is **not generically energy-neutral** for an arbitrary Ising Hamiltonian.
- Hopfield and square-lattice Onsager Ising share an energy-language analogy, but are different models.
- Anderson, Aubry–André, Mott/Higgs and mode-locking are different localization/locking mechanisms.
- Montonen–Olive is used as a conceptual example of strong/weak electric–magnetic duality; the notebook does not simulate N=4 supersymmetric Yang–Mills.

## Upstream teaching lineage

The classical statistical-physics section is aligned with:

```text
jbermejovega/fisicacomputacional
  -> 06_Monte_Carlo_Ising
  -> Modelo Hopfield
```

This repository extends these materials to quantum machine learning, duality and contextual kernels.


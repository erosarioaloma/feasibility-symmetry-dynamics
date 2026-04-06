🧬 Feasibility-Constrained Symmetry Dynamics in Nonlinear Reaction–Transport Systems
📖 Overview

This repository contains the code, data, and figures supporting the theoretical framework presented in:

“Dynamical Symmetry and Feasibility Constraints in Nonlinear Reaction–Transport Systems”

The work introduces a constraint-centered biophysical theory in which regulatory stability is governed by feasibility constraints on transport, stabilization capacity, and bounded regulatory amplitude. These constraints are expressed through dimensionless ratios:

Ξ (Xi): stabilization capacity
Λ (Lambda): transport efficiency
Ψ (Psi): admissible regulatory amplitude

Together, these parameters determine whether symmetry-preserving dynamics are physically realizable.

🎯 Key Contributions
Symmetry-error formalism for quantifying regulatory imbalance
Feasibility-constrained invariance theorem (existence of forward-invariant symmetry neighborhoods)
Feasibility phase diagram partitioning parameter space into:
symmetry-preserving
marginal
oscillatory / symmetry-broken regimes
Scaling law (Proposition 2) describing the feasibility boundary:
trade-off between transport limitation and bounded regulatory capacity
Numerical simulations illustrating constraint-driven regime transitions
📊 Repository Structure
feasibility-symmetry-dynamics/
│
├── data/
│   ├── phase_diagram_data.csv
│   └── simulation_outputs.csv
│
├── code/
│   ├── simulate_dynamics.py
│   ├── generate_phase_diagram.py
│   └── scaling_analysis.py
│
├── figures/
│   ├── feasibility_phase_diagram.png
│   └── feasibility_phase_diagram.pdf
│
├── manuscript/
│   └── dynamical_symmetry_feasibility.pdf
│
└── README.md
⚙️ Model Description

We consider a minimal nonlinear reaction–transport system representing symmetry-error dynamics:

Nonlinear amplification of imbalance
Transport-mediated stabilization
Bounded restoring dynamics (saturation-limited)

The system captures the essential physics of:

imbalance generation
constraint-limited restoration
transport-mediated regulation

Feasibility ratios are constructed via nondimensionalization and determine whether:

invariant symmetry neighborhoods exist
trajectories remain bounded
oscillatory or irregular regimes emerge
📈 Feasibility Phase Diagram

The repository includes numerical construction of a feasibility phase diagram mapping dynamical regimes in the 
(
Λ
,
Ψ
)
(Λ,Ψ) parameter space.

Regions correspond to:

✅ Symmetry-preserving (convergent)
⚠️ Marginal (bounded, non-convergent)
🔁 Oscillatory / symmetry-broken dynamics

This diagram provides a predictive map of system behavior based on physical constraints.

📐 Scaling Law

An asymptotic analysis yields a feasibility boundary scaling law:

captures the trade-off between:
transport efficiency
bounded regulatory amplitude

This scaling reduces the effective dimensionality of the phase boundary and reveals an underlying structural invariance in regime transitions.

▶️ How to Run
Requirements
Python 3.9+
NumPy
SciPy
Matplotlib
Example usage
# simulate trajectories
python code/simulate_dynamics.py

# generate phase diagram
python code/generate_phase_diagram.py

# run scaling analysis
python code/scaling_analysis.py
🔬 Scientific Context

This framework applies broadly to constrained nonlinear systems, including:

tumor–microenvironment dynamics
immune regulation
metabolic systems
reaction–diffusion processes
general nonlinear control systems

The central principle is:

Stability is not solely determined by dynamics, but by the feasibility of physically admissible restoration.

📄 Citation

If you use this repository, please cite:

Rosario Aloma, E. (2026).
Dynamical Symmetry and Feasibility Constraints in Nonlinear Reaction–Transport Systems.

(Replace with journal reference upon publication)

📦 Data & Code Availability

All data and code required to reproduce the results, figures, and numerical simulations in the manuscript are provided in this repository.

📜 License

This project is released under the MIT License.

🤝 Contact

Dr. Enrique Rosario Aloma
Associate Dean of Academic Affairs
Barry University School of Podiatric Medicine

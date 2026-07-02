# Quantum Computing Portfolio

A hands-on portfolio built to extend proven field engineering experience into **quantum customer engagement**. Each notebook is written as a live customer demo — narrative first, runnable code second, always ending with a Business Takeaway — because a field engineer's job is not to publish papers, but to walk a customer's technical team from "we've heard about quantum" to "we know what it can do for us, and what it can't do yet."

## Notebook 01 — Quantum Foundations: A Live Demo

A 30-minute demo for a customer technical team new to quantum computing. It builds the complete vocabulary needed to evaluate quantum technology: qubits on the Bloch sphere, superposition (a 50:50 coin from a single Hadamard gate), and entanglement — shown as measurement data, not equations. Over 1,000 shots, two entangled qubits agree **every single time**:

![Bell state measurement histogram — only 00 and 11, never 01 or 10](images/bell_state_histogram.png)

The demo then turns to the commercially decisive question: what happens on *real* hardware? Running the same GHZ circuit on an ideal simulator and on a depolarizing noise model shows errors appearing after just two 2-qubit gates — and a follow-up depth experiment shows the correct-answer rate collapsing from 99% toward random guessing as gates accumulate. This is why **two-qubit gate fidelity, not qubit count, is the first hardware specification to read.**

![GHZ state: ideal simulator vs. noisy simulator with depolarizing error](images/ghz_ideal_vs_noisy.png)

All 14 code cells are committed with their executed outputs, so the full demo can be reviewed without running anything.

## Roadmap

| # | Notebook | Focus | Status |
|---|----------|-------|--------|
| 01 | Quantum Foundations: A Live Demo | Superposition, entanglement, noise & fidelity | ✅ Complete |
| 02 | Grover's Search | Seeing quantum advantage on search problems | 🚧 In progress |
| 03 | Portfolio Optimization with QAOA | Finance use case: QUBO → Ising → QAOA | 🚧 In progress |

## Getting Started

All demos run locally on a laptop — no quantum hardware or cloud account required. Python 3.11+ recommended.

```bash
git clone https://github.com/onetwotwothreeone/quantum-computing-portfolio.git
cd quantum-computing-portfolio

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt

jupyter notebook 01_quantum_foundations_demo.ipynb
```

Built and verified with Python 3.13, Qiskit 2.4, and Qiskit Aer 0.17, using the modern Qiskit 2.x workflow (`AerSimulator` + `transpile` + `run`) throughout.

---

*Built with AI-assisted development; all concepts studied and verified independently.*

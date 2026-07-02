# Quantum Computing Portfolio

A collection of customer-facing quantum computing demos, written from the perspective of a **quantum field engineer**: someone whose job is to walk a customer's technical team from "we've heard about quantum" to "we understand what it can do for us, and what it can't do yet." Every notebook is structured as a live demo scenario — narrative first, runnable code second, and always ending with a **Business Takeaway** that translates the physics into commercial terms.

## Notebooks

| # | Notebook | Audience | Status |
|---|----------|----------|--------|
| 01 | [Quantum Foundations: A Live Demo](01_quantum_foundations_demo.ipynb) | A customer technical team new to quantum | ✅ Complete |
| 02 | Grover's Search: Seeing Quantum Advantage | Customers with search/optimization problems | Planned |
| 03 | Portfolio Optimization with QAOA | Financial services | Planned |
| 04 | IonQ on AWS Braket: Hands-on | Cloud-first customer onboarding | Planned (bonus) |

**Notebook 01** covers the complete conceptual vocabulary needed to evaluate quantum technology: qubits and the Bloch sphere, superposition (a 50:50 coin from a single Hadamard gate), entanglement (Bell and GHZ states, shown as measurement data rather than equations), and — the commercially decisive part — a side-by-side comparison of ideal vs. noisy simulation that demonstrates why **two-qubit gate fidelity**, not qubit count, is the first hardware specification to read.

## Running the notebooks

All demos run locally on a laptop — no quantum hardware or cloud account required.

```bash
git clone <this-repo>
cd quantum-computing-portfolio
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Built and verified with Python 3.13, Qiskit 2.4, and Qiskit Aer 0.17. All circuits use the modern Qiskit 2.x workflow (`AerSimulator` + `transpile` + `run`); every cell is committed with its executed output so the results can be reviewed without running anything.

## A note on process

These notebooks were built with AI-assisted development (Claude Code); every concept, circuit, and claim was studied, re-derived, and verified by hand — the point of this portfolio is precisely that I can explain and defend each cell in front of a customer.

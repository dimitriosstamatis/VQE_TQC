# Seminar: Topics of Quantum Computing (IN0014)

## A Variational Quantum Eigensolver Prototype

**Student:** Dimitrios Stamatis

---

### Description

This project is a prototype of the Variational Quantum Eigensolver (VQE) algorithm, implemented in Python and using Qiskit as the framework for quantum circuits.

The prototype calculates the ground state energy of the HeH⁺ molecule.

---

### Result

![VQE energy over 200 iterations for HeH+ at R = 90 pm](HeH%2B.png)

The plot shows the energy over the iterations for three optimizers (simple descent, RMSprop and Adam). All three end close to the exact ground state energy of −4.285.

---

### Required Packages

To run the code, the following Python libraries are required:

* `qiskit 1.4.0`
* `qiskit-nature`
* `qiskit-aer`
* `pyscf`
* `numpy`
* `matplotlib`

Setup:
`pip install 'qiskit==1.4.0' qiskit-nature qiskit-aer pyscf numpy matplotlib`

---

### Note on AI Use

Parts of this README were written with the help of the AI assistant Claude (Anthropic).

# Ojanvu Quantum Labs

**Room-Temperature Optical Quantum Computing in India**

Ojanvu Quantum Labs builds room-temperature continuous-variable optical quantum processors in Hyderabad and Visakhapatnam, India, running on standard ~50 W AC power with zero cryogenics.

- **Website:** https://www.ojanvu.com/
- **Live Quantum Cloud:** https://cloud.ojanvu.com/
- **Python SDK :** `pip install ojanvu` ([PyPI](https://pypi.org/project/ojanvu/))
- **JavaScript / TypeScript SDK :** `npm install ojanvu` ([npm](https://www.npmjs.com/package/ojanvu))
- **Open Hardware Validation Suite:** [ojanvuquantumlabs/Validation_Scripts](https://github.com/ojanvuquantumlabs/Validation_Scripts)
- **External Cloud Benchmarking Guide:** [BENCHMARKING_GUIDE.md](BENCHMARKING_GUIDE.md) (Step-by-step API, Qiskit & Third-Party Benchmarking Guide)

## Live Cloud Specifications (Ojanvu Planck 2)

| Capability | Verified Specification | Access |
| :--- | :--- | :--- |
| **Programmable Cloud Qubits** | **336 qubits** (OpenQASM 2.0 / 3.0) | [cloud.ojanvu.com](https://cloud.ojanvu.com/) & SDK |
| **Native All-to-All Dense QUBO** | **512 variables** (`130,816` simultaneous pairwise couplings, 1 optical pass) | [cloud.ojanvu.com](https://cloud.ojanvu.com/) & SDK |
| **Large-Scale Cloud BQM Solver** | **Up to 1,000,000 sparse variables** (exact boundary-field partitioning over 512-var dense core) | [cloud.ojanvu.com](https://cloud.ojanvu.com/) & SDK |
| **Operating Environment** | **Room temperature (~50 W AC)**, zero cryogenics | Hyderabad & Visakhapatnam, India |

## Verified Live Benchmarks

- **Full S&P 500 Portfolio Optimization (500 Assets, 124,750 Correlations, Single Optical Pass):** Exact `K = 50/50` feasible portfolio (`job_id: oj_job_f6ae0fbac21f4522`, `4.24 s` hardware runtime) achieving **Sharpe Ratio 2.141** (+38.70% annualized return, 15.97% volatility) vs Classical Simulated Annealing `1.574` vs Equal-Weight S&P 500 `0.604`.
- **Standard Gset Max-Cut Benchmarks (Live BQM Engine):**
  - **Gset G1** (800 variables, 19,176 edges): **99.23% of Best Known Solution** (`-11,535 / -11,624`)
  - **Gset G14** (800 variables, 4,694 edges): **98.73% of Best Known Solution** (`-3,025 / -3,064`)

## Technical Research & Architecture Guides

- [Quantum Computing in India (2026): Live Hardware & National Quantum Mission](https://www.ojanvu.com/blog/quantum-computing-in-india-2026-hardware-ecosystem/)
- [Highest Qubit and QUBO Capacity in India: 336 Cloud Qubits, 512 Native Dense QUBO & 1M BQM](https://www.ojanvu.com/blog/highest-qubit-and-qubo-capacity-in-india-planck-2/)
- [512 Native All-to-All Dense QUBO vs 128-Variable Optical Cores (130,816 Couplings)](https://www.ojanvu.com/blog/native-512-dense-qubo-all-to-all-connectivity/)
- [Full S&P 500 500-Asset Portfolio Optimization in a Single Optical Pass](https://www.ojanvu.com/blog/sp500-500-asset-portfolio-optimization-single-optical-pass/)
- [Scaling Quantum Optimization to 1,000,000 Variables with Exact Boundary-Field BQM](https://www.ojanvu.com/blog/scaling-bqm-optimization-to-one-million-variables/)
- [Developer Guide: Running OpenQASM and QUBO on Live Indian Quantum Hardware](https://www.ojanvu.com/blog/running-openqasm-and-qubo-on-indian-quantum-cloud/)
- [Hardware Benchmarks & Methodology](https://www.ojanvu.com/benchmarks/)

# Ojanvu Planck 2 : Complete Cloud, SDK, API & Benchmarking Guide

> **The one-stop guide for anyone trying or benchmarking Ojanvu Planck 2.** Whether you prefer a zero-code browser UI, the official Python / JS SDKs, Qiskit, or raw REST API calls for third-party benchmark suites, this document walks you through **what** to test, **why** it matters, **how** to run it, and **how** to verify and submit your report.

---

## 1. What You Have & What You Are Testing

- **Ojanvu Quantum Cloud (Web UI & Verifier):** `https://cloud.ojanvu.com`
- **Ojanvu Cloud REST API:** `https://api.ojanvu.com`
- **Official Python SDK:** `pip install ojanvu` ([PyPI](https://pypi.org/project/ojanvu/))
- **Official JS / TS SDK:** `npm install ojanvu` ([npm](https://www.npmjs.com/package/ojanvu))
- **Qiskit Provider:** `pip install qiskit-ojanvu`
- **QRNG Client:** `pip install qrng-ojanvu`
- **Baseline Whitepapers & Published Results:** `https://www.ojanvu.com/research/whitepapers/`

### Hardware Capabilities on Planck 2 (`alpha`)
| Capability | Specification | Where to Run It |
| :--- | :--- | :--- |
| **Gate-Based Circuits (OpenQASM 2.0/3.0)** | Up to **336 programmable qubits** (`1,008` physical optical qumodes) | Cloud Compiler UI, `ojanvu` SDK, `qiskit-ojanvu`, `POST /v1/jobs` |
| **Native Dense QUBO Solver** | Up to **512 all-to-all variables** (`130,816` simultaneous couplings) | Cloud Solvers UI, `client.solve_qubo`, `POST /v1/solve/qubo` |
| **Large-Scale Sparse BQM Solver** | Up to **1,000,000 variables** | Cloud BQM UI, `client.solve_hybrid_qubo`, `POST /v1/solve/qubo/hybrid` |
| **Native Ising Spin-Glass Solver** | Coupling matrix $J_{ij}$ + local fields $h_i$ | `POST /v1/solve/ising` |
| **Optical VQE & Linear Solver** | Ground-state VQE (`H2`, `HeH+`, `LiH`) & up to `26×26` linear systems | Cloud Solvers UI, `/v1/solve/hamiltonian`, `/v1/solve/linear` |
| **Optical Quantum RNG (QRNG)** | Raw ADC optical entropy + NIST SP 800-90B conditioned seeds | `qrng-ojanvu`, `GET /v1/qrng/raw`, `POST /v1/qrng/seed` |

---

## 2. Step 1 — Access Ojanvu Quantum Cloud & Get Your API Key

1. Log in at **[https://cloud.ojanvu.com](https://cloud.ojanvu.com)**.
2. Confirm Planck 2 (`alpha`) is online in the top status bar / Hardware status.
3. For SDK or API testing, open the **API & SDK** tab and generate an API key (`oj_live_...`).
4. Set your key in your terminal (never hardcode or commit it to GitHub):

**macOS / Linux:**
```bash
export OJANVU_API_KEY="oj_live_your_key_here"
```
**Windows (PowerShell):**
```powershell
$env:OJANVU_API_KEY="oj_live_your_key_here"
```

---

## 3. Option A — Test Directly in the Cloud Web UI (Zero Code)

If you want to run hardware tests in your browser without writing any code:

1. **OpenQASM Compiler (Up to 336 Qubits):**
   - Go to **Compiler / Circuit Composer** on `https://cloud.ojanvu.com`.
   - Paste any OpenQASM 2.0 or 3.0 circuit (for example, a 2-qubit Bell state or a 336-qubit Hadamard circuit), set **Shots** (e.g., `100` or `1024`), and click **Run on Planck 2**.
   - Inspect the measurement histogram, hardware running time (`elapsed_ms`), and total end-to-end time.
2. **QUBO & BQM Solvers:**
   - Open the **Solvers** tab to submit a dense QUBO matrix (up to 512 variables) or upload a sparse `.mtx` / CSV graph (up to 1,000,000 variables) for the BQM solver.
3. **VQE & Linear Solver (`Ax = b`):**
   - Run built-in molecular Hamiltonian VQE curves (`H2`, `HeH+`, `LiH`) or `Ax = b` linear systems directly from the **Solvers** UI.
4. **Job History & Public SHA-256 Certificate:**
   - Every completed job appears in your **Jobs** ledger with a unique `oj_job_...` ID, downloadable JSON/CSV counts, and a shareable **Verified Hardware Result Certificate** link:
     `https://cloud.ojanvu.com/verify?job=<oj_job_id>`

---

## 4. Option B — Test Using the Official Ojanvu SDKs

### 4.1 Python SDK (`pip install ojanvu`)
```bash
pip install ojanvu
```

```python
import os
from ojanvu import OjanvuClient

client = OjanvuClient(api_key=os.environ["OJANVU_API_KEY"])

# 1. Run an OpenQASM 2.0 circuit (up to 336 qubits)
bell_qasm = """OPENQASM 2.0;
include "qelib1.inc";
qreg q[2];
creg c[2];
h q[0];
cx q[0], q[1];
measure q -> c;"""

res = client.run_circuit(qasm=bell_qasm, shots=1024, name="Bell State Benchmark")
print("Job ID:", res["job_id"])
print("Hardware Time (ms):", res["elapsed_ms"])
print("Counts:", res["counts"])
print("Verify:", f"https://cloud.ojanvu.com/verify?job={res['job_id']}")

# 2. Solve a Native Dense QUBO (up to 512 variables)
Q = [
    [-1.0,  2.0,  0.0,  2.0],
    [ 0.0, -1.0,  2.0,  0.0],
    [ 0.0,  0.0, -1.0,  2.0],
    [ 0.0,  0.0,  0.0, -1.0],
]
qubo_res = client.solve_qubo(qubo_matrix=Q, shots=100, annealing_steps=40, name="Dense 4-Var Max-Cut")
print("Best Bitstring:", qubo_res["best_bitstring"], "Energy:", qubo_res["best_energy"])

# 3. Solve a Large-Scale Sparse BQM (up to 1,000,000 variables)
bqm_res = client.solve_hybrid_qubo(
    num_vars=800,
    terms=[(0, 1, 1.0), (1, 2, 1.0), (0, 799, -0.5)],
    mode="balanced",   # "fast", "balanced", or "accurate"
    block_size=512,
    sweeps=3,
    name="Sparse 800-Var BQM",
)
print("BQM Energy:", bqm_res["best_energy"], "Active Vars:", bqm_res["active_count"])
```

*(JavaScript / TypeScript developers can install `npm install ojanvu` for the equivalent Node.js/TS client.)*

### 4.2 Qiskit Provider (`pip install qiskit qiskit-ojanvu`)
```bash
pip install qiskit qiskit-ojanvu
```
```python
from qiskit import QuantumCircuit
from qiskit_ojanvu import OjanvuProvider

provider = OjanvuProvider()  # reads OJANVU_API_KEY from environment
backend = provider.get_backend("alpha")

qc = QuantumCircuit(2, 2)
qc.h(0)
qc.cx(0, 1)
qc.measure([0, 1], [0, 1])

job = backend.run(qc, shots=100)
print("Counts:", job.result().get_counts())
print("Verify:", f"https://cloud.ojanvu.com/verify?job={job.job_id()}")
```

---

## 5. Option C — Direct REST API (Zero Extra Dependencies)

If you want to integrate Planck 2 into custom benchmark harnesses, C/Rust/Go tools, or pure Python scripts using only the standard library:

### 5.1 Check Live QPU Status (`GET /v1/devices`)
```bash
curl -s https://api.ojanvu.com/v1/devices \
  -H "X-API-Key: $OJANVU_API_KEY" | python3 -m json.tool
```
Look for `"status": "ONLINE"` and `"optical_status": "PASS"`.

### 5.2 Reusable Python Helper (`POST` + Poll `GET /v1/jobs/<id>`)
```python
import json, os, time, urllib.request

API_BASE = "https://api.ojanvu.com"
API_KEY = os.environ["OJANVU_API_KEY"]

def ojanvu_request(method: str, path: str, payload: dict | None = None) -> dict:
    data = json.dumps(payload).encode("utf-8") if payload is not None else None
    req = urllib.request.Request(
        f"{API_BASE}{path}",
        data=data,
        method=method,
        headers={"X-API-Key": API_KEY, "Content-Type": "application/json"},
    )
    with urllib.request.urlopen(req, timeout=60) as resp:
        return json.loads(resp.read().decode("utf-8"))

def run_and_wait(path: str, payload: dict, timeout_s: float = 180.0) -> dict:
    sub = ojanvu_request("POST", path, payload)
    job_id = sub["job_id"]
    t0 = time.time()
    while time.time() - t0 < timeout_s:
        res = ojanvu_request("GET", f"/v1/jobs/{job_id}")
        if res.get("status") in ("COMPLETED", "FAILED", "CANCELLED"):
            return res
        time.sleep(1.0)
    raise TimeoutError(f"Job {job_id} timed out after {timeout_s}s")
```

- **OpenQASM Circuit:** `run_and_wait("/v1/jobs", {"name": "...", "circuit": qasm, "shots": 100})`
- **Dense QUBO:** `run_and_wait("/v1/solve/qubo?sync=false", {"name": "...", "matrix": Q, "n_vars": N, "shots": 64})`
- **Ising Spin-Glass:** `run_and_wait("/v1/solve/ising?sync=false", {"name": "...", "J": J, "h": h, "shots": 40})`
- **Raw Optical QRNG:** `ojanvu_request("GET", "/v1/qrng/raw?samples=10000")`
- **Conditioned QRNG Seed:** `ojanvu_request("POST", "/v1/qrng/seed?sync=true", {"bytes": 256})`

---

## 6. What to Benchmark & Why (The 5 Core Pillars)

A thorough independent evaluation tests five pillars rather than a single metric:

1. **Optical Readout & Entanglement (SPAM + Bell + Born Sweep):**
   - Measure $|0\rangle$ and $|1\rangle$ (`x q[0];`) for 200 shots each to compute readout fidelity $F_{\text{RO}}$, run a 2Q Bell state for parity $P(00)+P(11)$, and sweep `ry(theta)` from $0^\circ$ to $180^\circ$ to verify $\sin^2(\theta/2)$ Born-rule statistics.
   - *Why:* Confirms physical state preparation, readout calibration, and absence of classical bias.
2. **Full 336-Qubit / 1,008-Qumode Addressability:**
   - Run 336-qubit bit patterns ($P$ and complement $\overline{P}$) and 336-qubit Hadamard superpositions (`h q; measure q -> c;`), checking $100\%$ bit-flip recovery and $P(1) \approx 0.50$.
   - *Why:* Proves all 336 programmable qubits (across 1,008 physical qumodes) are individually addressable.
3. **Gate-Level Fidelity & Third-Party Circuit Suites:**
   - Run standard external OpenQASM circuits and QCVV protocols (1Q Clifford RB, MQT Mirror circuits, Sandia `pyGSTi`), comparing measured distributions against ideal statevector simulation via Hellinger fidelity.
   - *Why:* Measures real gate/compiler accuracy on community-standard circuits.
4. **Combinatorial Optimization (QUBO / Ising / BQM) vs. Classical Solvers:**
   - Solve dense QUBO ($N=16\dots 512$) and sparse BQM ($N \le 1,000,000$) problems, comparing objective energy $x^T Q x$, feasibility, and runtime against Simulated Annealing, Gurobi, or NetworkX.
   - *Why:* Tests Planck 2's native all-to-all 512-variable optical core where sparse annealers often fail to embed dense graphs.
5. **Quantum Random Number Generation (QRNG) & NIST Compliance:**
   - Pull raw optical samples (`/v1/qrng/raw`) and conditioned seeds (`/v1/qrng/seed`), then run NIST SP 800-90B entropy estimation and NIST SP 800-22 statistical tests.
   - *Why:* Independently verifies physical optical entropy and NIST randomness standards.

---

## 7. How to Run Third-Party Benchmarks Yourself

Pull these unmodified public benchmarks directly from their upstream maintainers and run them via the `ojanvu` SDK, `qiskit-ojanvu`, or `run_and_wait(...)`:

| Third-Party Benchmark | Upstream Source | How to Run It Against Planck 2 |
| :--- | :--- | :--- |
| **PNNL QASMBench** | `https://github.com/pnnl/QASMBench` | Load `.qasm` files from `small/` or `medium/`, submit via `client.run_circuit(qasm=...)` or `POST /v1/jobs`, and compute Hellinger fidelity vs. ideal counts. |
| **MQT Bench** | `https://github.com/munich-quantum-toolkit/bench` (`pip install mqt.bench`) | Generate OpenQASM 2.0 circuits (`qft`, `ghz`, `bv`, `ae`), submit to Planck 2, and score Hellinger fidelity / TVD. |
| **QED-C Benchmarks** | `https://github.com/SRI-International/QC-App-Oriented-Benchmarks` | Export circuits via `qiskit.qasm2.dumps(qc)` and run via `qiskit-ojanvu` or `client.run_circuit`. |
| **Sandia `pyGSTi`** | `pip install pygsti` | Generate 1Q `smq1Q_XY` GST circuits, run on Planck 2, and feed counts into `pygsti.run_long_sequence_gst(...)` for CPTP process infidelity. |
| **TNO-Quantum Q-Score** | `https://github.com/TNO-Quantum/qscore` | Build $G(N, 0.5)$ Max-Cut QUBO matrices ($N=16\dots 512$), submit via `client.solve_qubo`, and compute $\beta(N)$ (passing when $\beta > 0.2$). |
| **ZIB/IBM QOBLIB (MIS)** | `https://github.com/ZIB-AOPT/QOBLIB` | Formulate Maximum Independent Set from `07-independentset` as a QUBO, solve via `client.solve_qubo`, and validate 0 edge conflicts with QOBLIB's checker. |
| **UHH QPLIB / `qubo-benchmark`** | `https://github.com/ml-uhh/qubo-benchmark` | Load dense QPLIB matrices, solve via `client.solve_qubo`, and compare energy & runtime vs. D-Wave / Gurobi / Simulated Annealing. |
| **NIST SP 800-90B & 800-22** | `https://github.com/usnistgov/SP800-90B_EntropyAssessment` | Save raw bits from `GET /v1/qrng/raw` (1 byte per bit) and run `ea_non_iid -i -a -v <file> 1` + NIST SP 800-22 tests. |

---

## 8. How to Verify & Submit Your Institution's Report

1. **Verify Every Receipt:** Confirm each `oj_job_*` ID resolves at `https://cloud.ojanvu.com/verify?job=<oj_job_id>`.
2. **Prepare Your Report (PDF, Markdown, or Public GitHub Repo):**
   - **Institution & Group:** Institution name, department, faculty lead, and team members (for website credit).
   - **Benchmarks & Scope:** Which pillars / third-party suites you ran, problem sizes ($N$), and shot counts.
   - **Measured Results:** Exact numbers compared against classical baselines and `https://www.ojanvu.com/research/whitepapers/`.
   - **Receipts & Notes:** Direct `cloud.ojanvu.com/verify?job=...` links and honest notes on any variance or edge cases observed.
3. **Send It to OJANVU:** Share your report or GitHub link with us. Once verified, we will **credit and showcase your institution's results on `https://www.ojanvu.com`** and grant your group **extra priority access** for future hardware and compute quotas.

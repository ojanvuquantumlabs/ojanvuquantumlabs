# Ojanvu Planck 2 — External Cloud Benchmarking & Testing Guide

> **Who this guide is for:** Researchers, faculty, student groups, and engineers given early access to **Ojanvu Quantum Cloud** (`https://cloud.ojanvu.com`). You do **not** need any pre-written Ojanvu test scripts—this guide explains **what** to benchmark, **why** each benchmark matters, **how** to run both custom and third-party benchmarks directly against our Cloud API or Qiskit provider, and **how** to submit your verified report for institutional credit on `https://www.ojanvu.com`.

---

## 1. Overview: What You Have & What You Are Testing

You have access to:
- **Ojanvu Quantum Cloud:** `https://cloud.ojanvu.com` (Console, Job Ledger, Public SHA-256 Verifier)
- **Ojanvu Cloud REST API:** `https://api.ojanvu.com`
- **Baseline Whitepapers & Published Results:** `https://www.ojanvu.com/research/whitepapers/`

Your goal as an independent tester is to **re-run benchmarks directly on live Planck 2 hardware (`alpha`)**, compare your measurements against our published baselines and classical solvers, and return an independent report backed by public `oj_job_*` verification links.

### Hardware Capabilities You Can Benchmark on Planck 2
| Capability | Specification | Cloud Endpoint / SDK |
| :--- | :--- | :--- |
| **Gate-Based Circuits (OpenQASM 2.0/3.0)** | Up to **336 programmable qubits** (`1,008` physical optical qumodes, 3:1 WDM×TDM) | `POST /v1/jobs` or `qiskit-ojanvu` |
| **Native Dense QUBO Solver** | Up to **512 all-to-all variables** (`130,816` couplings) | `POST /v1/solve/qubo` |
| **Native Dense Ising Spin-Glass Solver** | Coupling matrix $J_{ij}$ + local fields $h_i$ | `POST /v1/solve/ising` |
| **Hybrid Cloud BQM (Large Sparse)** | Up to **1,000,000 variables** | `POST /v1/solve/qubo/hybrid` |
| **Optical VQE & Linear Solver** | Active-space VQE / Hamiltonians & up to `26×26` coherent linear systems | `POST /v1/solve/hamiltonian`, `POST /v1/solve/linear` |
| **Optical Quantum RNG (QRNG)** | Raw ADC optical entropy + NIST SP 800-90B conditioned seeds | `GET /v1/qrng/raw`, `POST /v1/qrng/seed` |

---

## 2. Step 1 — Get Your API Key & Verify Hardware Access

### 2.1 Generate Your API Key
1. Log in to **[https://cloud.ojanvu.com](https://cloud.ojanvu.com)**.
2. Open **API & SDK** and click **Generate API Key** (it starts with `oj_live_...`).
3. Set it in your terminal environment (never hardcode or push it to GitHub):

**macOS / Linux:**
```bash
export OJANVU_API_KEY="oj_live_your_key_here"
```
**Windows (PowerShell):**
```powershell
$env:OJANVU_API_KEY="oj_live_your_key_here"
```

### 2.2 Verify Live QPU Status (`GET /v1/devices`)
Before running any benchmark, confirm that Planck 2 (`alpha`) is online:

```bash
curl -s https://api.ojanvu.com/v1/devices \
  -H "X-API-Key: $OJANVU_API_KEY" | python3 -m json.tool
```
Look for `"status": "ONLINE"` and `"optical_status": "PASS"`.

---

## 3. What to Benchmark & Why (The 5 Core Pillars)

A complete independent evaluation covers five areas. You can run all five or focus on the pillars relevant to your research group:

### Pillar A: Optical Readout & Basic Entanglement (SPAM + Bell State)
- **What to test:**
  1. Prepare $|0\rangle$ and $|1\rangle$ (`x q[0];`) for 200 shots each to measure the **SPAM readout confusion matrix** ($P(0|0), P(1|1)$, readout fidelity $F_{\text{RO}}$).
  2. Run a 2-qubit Bell circuit (`h q[0]; cx q[0],q[1];`) to measure Bell-state parity $P(00) + P(11)$.
  3. Run a **Born-rule sweep** (`ry(theta) q[0];` from $0^\circ$ to $180^\circ$ in $15^\circ$ steps) and check how closely $P(1)$ follows $\sin^2(\theta/2)$ ($R^2$, RMSE).
- **Why it matters:** Confirms physical state preparation, optical measurement calibration, and zero classical simulation/bias.

### Pillar B: Full 336-Qubit / 1,008-Qumode Programmability
- **What to test:**
  1. Submit a 336-qubit bit-pattern circuit (`qreg q[336];`) preparing a known alternating/random bitstring $P$ and its bitwise complement $\overline{P}$, verifying $100\%$ bit-flip recovery across all 336 channels.
  2. Submit a 336-qubit Hadamard superposition (`h q; measure q -> c;`) and verify $P(1) \approx 0.50$, mean Hamming weight $\approx 168/336$, and distinct bitstrings across shots.
- **Why it matters:** Proves every single one of the 336 programmable qubits (1,008 physical qumodes) is individually addressable on live hardware.

### Pillar C: Gate-Level & Third-Party Circuit Suites
- **What to test:** Submit standard third-party OpenQASM circuits and compare Planck 2's output distribution against an ideal classical statevector simulator (using **Hellinger fidelity** or **TVD**), plus QCVV tests (**1Q Clifford Randomized Benchmarking**, **MQT Mirror circuits**, **Sandia `pyGSTi` GST**).
- **Why it matters:** Tests gate accuracy, compiler/transpiler fidelity, and multi-qubit circuit execution using community-standard circuits you download directly from the original authors.

### Pillar D: Combinatorial Optimization (QUBO / Ising) vs. Classical Solvers
- **What to test:** Submit dense QUBO matrices ($N = 16 \dots 512$) and Ising spin-glass instances via `/v1/solve/qubo` and `/v1/solve/ising`, and compare Planck 2's best energy $x^T Q x$, feasibility, and hardware runtime against classical solvers (Simulated Annealing, Gurobi, NetworkX) and third-party benchmarks (**TNO Q-Score**, **QOBLIB**, **QPLIB**).
- **Why it matters:** Evaluates real optimization quality and scaling on Planck 2's native 512-variable all-to-all optical core (where sparse superconducting annealers often fail to embed dense graphs).

### Pillar E: Quantum Random Number Generation (QRNG) & NIST Testing
- **What to test:** Pull raw optical samples from `GET /v1/qrng/raw?samples=10000` and SHA-256-conditioned seeds from `POST /v1/qrng/seed?sync=true`, then run **NIST SP 800-90B** entropy estimation and **NIST SP 800-22** statistical randomness tests.
- **Why it matters:** Independently verifies true optical entropy quality and NIST compliance.

---

## 4. How to Use the Ojanvu Cloud API (Step-by-Step)

All job endpoints follow the same pattern:
1. **Submit** a job (`POST`) with header `X-API-Key: $OJANVU_API_KEY` → receives `{"job_id": "oj_job_..."}`.
2. **Poll** `GET /v1/jobs/<job_id>` until `"status": "COMPLETED"` (or `"FAILED"`).
3. **Verify** publicly at `https://cloud.ojanvu.com/verify?job=<job_id>`.

Below is a reusable Python helper (~35 lines, standard library only—no extra packages needed) that you can paste into any test script or Jupyter notebook:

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
        headers={
            "X-API-Key": API_KEY,
            "Content-Type": "application/json",
        },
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
    raise TimeoutError(f"Job {job_id} did not finish within {timeout_s}s")
```

### Example 1: Run an OpenQASM Circuit (`POST /v1/jobs`)
```python
bell_qasm = """OPENQASM 2.0;
include "qelib1.inc";
qreg q[2];
creg c[2];
h q[0];
cx q[0], q[1];
measure q -> c;"""

job = run_and_wait("/v1/jobs", {
    "name": "external-bell-test",
    "circuit": bell_qasm,
    "shots": 100,
})
print("Status:", job["status"])
print("Counts:", job.get("counts"))
print("Verify:", f"https://cloud.ojanvu.com/verify?job={job['job_id']}")
```

### Example 2: Run a QUBO Optimization Problem (`POST /v1/solve/qubo?sync=false`)
```python
# 4-variable Max-Cut QUBO matrix Q (minimize x^T Q x)
Q = [
    [-2.0,  2.0,  2.0,  0.0],
    [ 2.0, -2.0,  0.0,  2.0],
    [ 2.0,  0.0, -2.0,  2.0],
    [ 0.0,  2.0,  2.0, -2.0],
]

job = run_and_wait("/v1/solve/qubo?sync=false", {
    "name": "external-qubo-maxcut4",
    "matrix": Q,
    "n_vars": 4,
    "shots": 64,
})
print("Result:", job.get("result"))
print("Verify:", f"https://cloud.ojanvu.com/verify?job={job['job_id']}")
```

### Example 3: Run an Ising Spin-Glass Problem (`POST /v1/solve/ising?sync=false`)
```python
J = [[0.0, 1.0], [1.0, 0.0]]
h = [0.0, 0.0]

job = run_and_wait("/v1/solve/ising?sync=false", {
    "name": "external-ising-2spin",
    "J": J,
    "h": h,
    "shots": 40,
})
print("Result:", job.get("result"))
print("Verify:", f"https://cloud.ojanvu.com/verify?job={job['job_id']}")
```

### Example 4: Fetch Quantum Randomness (`GET /v1/qrng/raw` & `POST /v1/qrng/seed?sync=true`)
```python
# 1. Raw optical ADC samples (10,000 4-bit hex nibbles = 40,000 raw bits)
raw = ojanvu_request("GET", "/v1/qrng/raw?samples=10000")
print("Raw job:", raw["job_id"], "RCT:", raw["result"]["rct_pass"], "APT:", raw["result"]["apt_pass"])

# 2. Pure SHA-256-conditioned quantum seed (16..256 bytes)
seed = ojanvu_request("POST", "/v1/qrng/seed?sync=true", {"bytes": 256})
print("Seed job:", seed["job_id"], "Hex len:", len(seed["result"]["seed_hex"]))
```

### Example 5: Use Qiskit Directly (`qiskit-ojanvu`)
If your team already writes Qiskit code:
```bash
pip install qiskit qiskit-ojanvu
```
```python
from qiskit import QuantumCircuit
from qiskit_ojanvu import OjanvuProvider

provider = OjanvuProvider()  # automatically reads OJANVU_API_KEY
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

## 5. How to Run Third-Party Benchmarks Yourself

To keep your evaluation 100% independent, pull these public third-party benchmark suites directly from their upstream maintainers and feed their circuits/matrices into the `run_and_wait(...)` helper above:

| Third-Party Benchmark | Upstream Source | How to Run It Against Planck 2 |
| :--- | :--- | :--- |
| **PNNL QASMBench** | `https://github.com/pnnl/QASMBench` | Pick `.qasm` files from `small/` or `medium/`, send the QASM text to `POST /v1/jobs`, and compute Hellinger fidelity against ideal counts. |
| **MQT Bench** | `https://github.com/munich-quantum-toolkit/bench` (or `pip install mqt.bench`) | Generate OpenQASM 2.0 circuits (`qft`, `ghz`, `bv`, `ae`), submit to `POST /v1/jobs`, and compare Hellinger fidelity / TVD. |
| **QED-C Benchmarks** | `https://github.com/SRI-International/QC-App-Oriented-Benchmarks` | Export benchmark circuits to OpenQASM 2.0 via Qiskit (`qiskit.qasm2.dumps(qc)`), submit via `qiskit-ojanvu` or `POST /v1/jobs`, and score volumetric fidelity. |
| **Sandia `pyGSTi`** | `pip install pygsti` | Generate 1Q `smq1Q_XY` GST circuits, convert to OpenQASM 2.0, run on `POST /v1/jobs`, and feed counts back into `pygsti.run_long_sequence_gst(...)` for CPTP process infidelity. |
| **TNO-Quantum Q-Score** | `https://github.com/TNO-Quantum/qscore` | Build Erdos–Renyi $G(N, 0.5)$ Max-Cut QUBO matrices ($N=16\dots 336$), submit to `POST /v1/solve/qubo`, and compute $\beta(N) = \frac{C_{\text{Planck2}} - C_{\text{random}}}{C_{\text{approx}} - C_{\text{random}}}$ (passing when $\beta > 0.2$). |
| **ZIB/IBM QOBLIB (MIS)** | `https://github.com/ZIB-AOPT/QOBLIB` | Formulate Maximum Independent Set from `07-independentset` as a QUBO ($Q_{ii}=-1$, $Q_{ij}=+P$ for edges), submit to `POST /v1/solve/qubo`, and validate 0 edge conflicts with QOBLIB's checker. |
| **UHH QPLIB / `qubo-benchmark`** | `https://github.com/ml-uhh/qubo-benchmark` | Load QPLIB dense QUBO matrices, submit to `POST /v1/solve/qubo`, and compare objective value & wall time against D-Wave / Gurobi / Simulated Annealing. |
| **NIST SP 800-90B & SP 800-22** | `https://github.com/usnistgov/SP800-90B_EntropyAssessment` | Save raw bits from `GET /v1/qrng/raw` (1 byte per bit) and run `ea_non_iid -i -a -v <file> 1` + NIST SP 800-22 statistical tests. |

---

## 6. How to Verify & Submit Your Institution's Report

### Step 1: Verify Every Job Publicly
For every benchmark you run, record the `job_id` (`oj_job_...`) and confirm it resolves on:
`https://cloud.ojanvu.com/verify?job=<oj_job_id>`

### Step 2: Prepare Your Report
Include the following in your report (PDF, Markdown, or a public GitHub repository):
1. **Institution & Group Details:** Institution name, department, faculty lead, and participating team members (for official website credit).
2. **Benchmarks Tested:** Which pillars / third-party suites you ran, circuit sizes / problem sizes ($N$), and shot counts.
3. **Measured Results vs. Baselines:** Exact measured numbers (fidelities, energies, gaps, runtimes, or pass/fail counts) compared side-by-side against classical baselines or our published whitepapers (`https://www.ojanvu.com/research/whitepapers/`).
4. **Public Verification Receipts:** Direct `https://cloud.ojanvu.com/verify?job=oj_job_...` links for representative runs.
5. **Observations & Anomalies:** Honest notes on any variance, noise, API latency, or edge cases observed.

### Step 3: Share With OJANVU
Send your report (or GitHub repo link) back to the OJANVU team. Once reviewed, we will:
- **Credit and showcase** your institution and group's results on `https://www.ojanvu.com` and our official records.
- **Upgrade your group to priority access** for upcoming hardware generations, higher compute quotas, and joint research collaborations.

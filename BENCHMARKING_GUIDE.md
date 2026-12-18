# Ojanvu Planck 2: Complete Cloud, SDK, API & Benchmarking Guide

> **The one-stop guide for anyone trying or benchmarking Ojanvu Planck 2.** Whether you prefer a zero-code browser UI, the official Python / JS SDKs, Qiskit, or running external third-party benchmarks (QOBLIB, QPLIB, TNO Q-Score, QASMBench, MQT Bench, Sandia `pyGSTi`, NIST SP 800-90B/22) directly on Planck 2, this document gives you **every command and code snippet** to run, verify, and report your results.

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
3. For SDK or API testing, open **API & SDK** and generate an API key (`oj_live_...`).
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

1. **OpenQASM Compiler (Up to 336 Qubits):**
   - Go to **Compiler / Circuit Composer** on `https://cloud.ojanvu.com`.
   - Paste any OpenQASM 2.0 or 3.0 circuit (e.g., a 2-qubit Bell state or 336-qubit Hadamard circuit), set **Shots** (e.g., `100` or `1024`), and click **Run on Planck 2**.
2. **QUBO & BQM Solvers:**
   - Open **Solvers** to submit a dense QUBO matrix (up to 512 variables) or upload a sparse `.mtx` / CSV graph (up to 1,000,000 variables) for the BQM solver.
3. **VQE & Linear Solver (`Ax = b`):**
   - Run molecular Hamiltonian VQE (`H2`, `HeH+`, `LiH`) or `Ax = b` linear systems directly from **Solvers**.
4. **Job History & Public SHA-256 Certificate:**
   - Every completed job appears in **Jobs** with an `oj_job_...` ID, downloadable JSON/CSV counts, and a shareable **Verified Hardware Result Certificate**:
     `https://cloud.ojanvu.com/verify?job=<oj_job_id>`

---

## 4. Option B — Test Using the Official Ojanvu SDKs & Qiskit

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
    mode="balanced",
    block_size=512,
    sweeps=3,
    name="Sparse 800-Var BQM",
)
print("BQM Energy:", bqm_res["best_energy"], "Active Vars:", bqm_res["active_count"])
```

*(JavaScript / TypeScript: `npm install ojanvu`.)*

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

## 5. Option C — Direct REST API (`https://api.ojanvu.com`)

### 5.1 Check Live QPU Status
```bash
curl -s https://api.ojanvu.com/v1/devices \
  -H "X-API-Key: $OJANVU_API_KEY" | python3 -m json.tool
```

### 5.2 Standard-Library Python Helper (No SDK Needed)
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

1. **Optical Readout & Entanglement (SPAM + Bell + Born Sweep):** Verify $|0\rangle$ / $|1\rangle$ readout fidelity ($F_{\text{RO}}$), Bell parity, and $\sin^2(\theta/2)$ Born-rule response.
2. **Full 336-Qubit / 1,008-Qumode Addressability:** Verify $100\%$ bit-flip recovery on 336-qubit bit patterns ($P$ vs. $\overline{P}$) and 336Q Hadamard superpositions.
3. **Gate-Level & Third-Party Circuit Suites:** Run QASMBench, MQT Bench, QED-C, and Sandia `pyGSTi` and score Hellinger fidelity vs. ideal simulation.
4. **Combinatorial Optimization (QUBO / Ising / BQM):** Run QOBLIB, QPLIB, and TNO Q-Score on Planck 2's native 512-variable all-to-all optical core and compare vs. Simulated Annealing / Gurobi / D-Wave.
5. **QRNG & NIST Compliance:** Pull raw optical samples (`/v1/qrng/raw`) and conditioned seeds (`/v1/qrng/seed`) and run NIST SP 800-90B and SP 800-22 tests.

---

## 7. How to Run External & Third-Party Benchmarks on Planck 2 (Step-by-Step)

This section shows **exactly** how to run both Ojanvu's full 10-stage suite and each major external third-party benchmark on live Planck 2 hardware.

### 7.1 Run Ojanvu's Official 10-Stage Validation Suite (`Validation_Scripts`)
If you want to run all 10 stages (SPAM, Born, QEC, pyGSTi, RB, Mirror, QASMBench, QED-C, MQT, Q-Score, QOBLIB, QPLIB, VQE, Drift, 336Q) in one automated command:

```bash
git clone https://github.com/ojanvuquantumlabs/Validation_Scripts.git
cd Validation_Scripts
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -U ojanvu

# Download third-party repos (QASMBench, QED-C, MQT, Q-Score, QOBLIB, QPLIB, NIST 90B)
./setup_benchmarks.sh   # On Windows PowerShell: .\setup_benchmarks.ps1

export OJANVU_API_KEY="oj_live_your_key_here"
python3 run_validation.py --stages all
```
All raw telemetry and `oj_job_*` IDs are saved in `results/stage1_*.json` through `results/stage10_*.json`.

---

### 7.2 Run ZIB/IBM QOBLIB (Maximum Independent Set) on Planck 2
1. **Download the upstream QOBLIB benchmark:**
   ```bash
   git clone --depth 1 --filter=blob:none --sparse https://github.com/ZIB-AOPT/QOBLIB.git
   cd QOBLIB && git sparse-checkout set 07-independentset && cd ..
   ```
2. **Run a QOBLIB `.gph` graph on Planck 2 (`pip install ojanvu networkx`):**
   ```python
   import os, networkx as nx
   from pathlib import Path
   from ojanvu import OjanvuClient

   client = OjanvuClient(api_key=os.environ["OJANVU_API_KEY"])

   # Load upstream QOBLIB instance (e.g., football, chesapeake, C125-9, keller4)
   name = "football"
   gph = Path(f"QOBLIB/07-independentset/instances/{name}.gph").read_text().splitlines()
   G = nx.Graph()
   for line in gph:
       parts = line.split()
       if parts and parts[0] == "p":
           G.add_nodes_from(range(int(parts[2])))
       elif parts and parts[0] == "e":
           G.add_edge(int(parts[1]) - 1, int(parts[2]) - 1)

   # Formulate MIS as QUBO: min -sum(x_i) + 2 * sum_{(u,v) in E} x_u x_v
   n = G.number_of_nodes()
   Q = [[0.0] * n for _ in range(n)]
   for i in range(n):
       Q[i][i] = -1.0
   for u, v in G.edges():
       a, b = (u, v) if u < v else (v, u)
       Q[a][b] += 2.0

   res = client.solve_qubo(qubo_matrix=Q, shots=40, name=f"QOBLIB-MIS-{name}")
   bits = res["best_bitstring"]
   chosen = [i for i, b in enumerate(bits) if b == 1]
   conflicts = sum(1 for u, v in G.edges() if bits[u] == 1 and bits[v] == 1)

   print(f"Instance: {name} (N={n}, edges={G.number_of_edges()})")
   print(f"Planck 2 MIS size: {len(chosen)} | Edge conflicts: {conflicts}")
   print(f"Energy: {res['best_energy']} | Verify: https://cloud.ojanvu.com/verify?job={res['job_id']}")
   ```

---

### 7.3 Run UHH `qubo-benchmark` / QPLIB on Planck 2
1. **Download the upstream repository:**
   ```bash
   git clone --depth 1 https://github.com/ml-uhh/qubo-benchmark.git
   ```
2. **Load any QUBO / QPLIB matrix (`N <= 512`) and submit to Planck 2:**
   ```python
   import json, os
   from ojanvu import OjanvuClient

   client = OjanvuClient(api_key=os.environ["OJANVU_API_KEY"])
   # Load a QUBO matrix Q (list of lists, N x N) from qubo-benchmark/instances/
   # Example: convert dict/edge list or JSON matrix to N x N list `Q`
   res = client.solve_qubo(qubo_matrix=Q, shots=64, name="QPLIB-External-Run")
   print("Energy:", res["best_energy"], "| Time (ms):", res.get("time_ms"))
   print("Verify:", f"https://cloud.ojanvu.com/verify?job={res['job_id']}")
   ```

---

### 7.4 Run TNO-Quantum Q-Score (`Max-Cut`) on Planck 2
Q-Score measures the largest random Erdos–Renyi $G(N, 0.5)$ Max-Cut problem where $\beta(N) = \frac{C_{\text{Planck2}} - C_{\text{random}}}{C_{\text{approx}} - C_{\text{random}}} > 0.2$:

```python
import os, random
from ojanvu import OjanvuClient

client = OjanvuClient(api_key=os.environ["OJANVU_API_KEY"])
N = 64  # Try N = 16, 32, 64, 128, 256, 336, or 512
rng = random.Random(42)

Q = [[0.0] * N for _ in range(N)]
edges = []
for i in range(N):
    for j in range(i + 1, N):
        if rng.random() < 0.5:
            edges.append((i, j))
            Q[i][i] -= 1.0
            Q[j][j] -= 1.0
            Q[i][j] += 2.0

res = client.solve_qubo(qubo_matrix=Q, shots=40, name=f"QScore-MaxCut-N{N}")
bits = res["best_bitstring"]
cut = sum(1 for u, v in edges if bits[u] != bits[v])
c_rand = len(edges) / 2.0
print(f"N={N}, Edges={len(edges)}, Planck 2 Cut={cut} (Random baseline={c_rand:.1f})")
print(f"Verify: https://cloud.ojanvu.com/verify?job={res['job_id']}")
```

---

### 7.5 Run PNNL QASMBench & MQT Bench Circuits on Planck 2
1. **Download QASMBench or install MQT Bench:**
   ```bash
   git clone --depth 1 https://github.com/pnnl/QASMBench.git
   # or: pip install mqt.bench
   ```
2. **Submit any `.qasm` file and compute Hellinger Fidelity:**
   ```python
   import math, os
   from pathlib import Path
   from ojanvu import OjanvuClient

   client = OjanvuClient(api_key=os.environ["OJANVU_API_KEY"])
   qasm = Path("QASMBench/small/bell_n2/bell_n2.qasm").read_text()

   res = client.run_circuit(qasm=qasm, shots=1024, name="QASMBench-bell_n2")
   counts = res["counts"]
   total = sum(counts.values())

   # Example ideal distribution for Bell state: 50% '00', 50% '11'
   ideal = {"00": 0.5, "11": 0.5}
   hellinger = sum(math.sqrt((counts.get(k, 0) / total) * p) for k, p in ideal.items()) ** 2

   print("Counts:", counts, "| Hellinger Fidelity:", round(hellinger, 4))
   print("Verify:", f"https://cloud.ojanvu.com/verify?job={res['job_id']}")
   ```

---

### 7.6 Run Sandia `pyGSTi` (Gate Set Tomography) on Planck 2
```bash
pip install pygsti ojanvu
```
Generate `smq1Q_XY` circuits in `pyGSTi`, export each circuit to OpenQASM 2.0, execute via `client.run_circuit(qasm=..., shots=100)`, populate a `pygsti.data.DataSet` with the returned `counts`, and run `pygsti.run_long_sequence_gst(ds, target_model, prep_fiducials, meas_fiducials, germs, max_lengths)` to inspect CPTP process infidelity, prep fidelity, and POVM fidelity.

---

### 7.7 Run NIST SP 800-90B & SP 800-22 (QRNG) on Planck 2
1. **Build the official NIST SP 800-90B tool (`ea_non_iid`):**
   ```bash
   git clone --depth 1 https://github.com/usnistgov/SP800-90B_EntropyAssessment.git
   make -C SP800-90B_EntropyAssessment/cpp non_iid iid
   ```
2. **Pull 1,000,000 raw optical bits from Planck 2 (`GET /v1/qrng/raw`) and run `ea_non_iid`:**
   ```python
   import json, os, urllib.request
   from pathlib import Path

   API_KEY = os.environ["OJANVU_API_KEY"]
   raw_bits = bytearray()
   for _ in range(25):  # 25 x 10,000 4-bit nibbles = 1,000,000 raw bits
       req = urllib.request.Request(
           "https://api.ojanvu.com/v1/qrng/raw?samples=10000",
           headers={"X-API-Key": API_KEY},
       )
       with urllib.request.urlopen(req, timeout=60) as resp:
           res = json.loads(resp.read().decode())["result"]
       assert res["rct_pass"] and res["apt_pass"]
       for ch in res["hex"]:
           v = int(ch, 16)
           raw_bits.extend([(v >> 3) & 1, (v >> 2) & 1, (v >> 1) & 1, v & 1])

   Path("planck2_raw_1M.bin").write_bytes(bytes(raw_bits))
   print("Saved 1,000,000 raw optical bits to planck2_raw_1M.bin")
   ```
   Then run the official NIST binary:
   ```bash
   ./SP800-90B_EntropyAssessment/cpp/ea_non_iid -i -a -v planck2_raw_1M.bin 1
   ```

---

## 8. How to Verify & Submit Your Institution's Report

1. **Verify Every Receipt:** Confirm each `oj_job_*` ID resolves at `https://cloud.ojanvu.com/verify?job=<oj_job_id>`.
2. **Prepare Your Report (PDF, Markdown, or Public GitHub Repo):**
   - **Institution & Group:** Institution name, department, faculty lead, and team members (for website credit).
   - **Benchmarks & Scope:** Which pillars / third-party suites you ran, problem sizes ($N$), and shot counts.
   - **Measured Results:** Exact numbers compared against classical baselines and `https://www.ojanvu.com/research/whitepapers/`.
   - **Receipts & Notes:** Direct `cloud.ojanvu.com/verify?job=...` links and honest notes on any variance or edge cases observed.
3. **Send It to OJANVU:** Share your report or GitHub link with us. Once verified, we will **credit and showcase your institution's results on `https://www.ojanvu.com`** and grant your group **extra priority access** for future hardware and compute quotas.

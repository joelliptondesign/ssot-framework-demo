# 🧭 SSOT Framework Demo  
**Deterministic LLM Development · Minimal Two-Layer Architecture**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10+-green.svg)]()
[![Reproducibility](https://img.shields.io/badge/Deterministic-Builds-brightgreen.svg)]()

---

### 🔹 Overview
This repo demonstrates a **Single Source of Truth (SSOT)** workflow for deterministic LLM development.  
Each build reads two fixed files (doctrine + orders) instead of a growing chat history:

| Layer | File | Purpose |
|-------|------|----------|
| Governance | `ssot/governance.md` | Doctrine — rules, budgets, canaries. |
| Task | `ssot/task_example.md` | Current mission — what to produce, stop conditions. |

The executor (`examples/hello_agent.py`) reads both and writes a reproducible telemetry artifact.

---

### ⚡ Quick Reproduce (30s)
```bash
git clone https://github.com/joelliptondesign/ssot-framework-demo.git
cd ssot-framework-demo
python3 examples/hello_agent.py
cat telemetry/dry_run_summary.json

Expected JSON (timestamp will vary):

{
  "ok": true,
  "governance_version": "v1.0",
  "canary": "Purple Zebra Matrix",
  "message": "SSOT build completed under doctrine.",
  "timestamp": "2025-10-20T12:34:56.789012"
}


⸻

🧩 Folder Structure

ssot/
 ├─ governance.md
 ├─ task_example.md
 ├─ canary.yaml
 └─ token_budget.yaml
examples/
 └─ hello_agent.py
telemetry/
 └─ dry_run_summary.json


⸻

🧠 Why It Matters

Unconstrained LLM sessions drift over time.
SSOT builds treat reasoning like infrastructure:
	•	Governance = policy, budgets, safety limits
	•	Task = run specification
	•	Telemetry = audit evidence

Same input → same output → reproducibility.

⸻

🧱 Architecture Diagram

GitHub renders Mermaid automatically.

```mermaid
flowchart TD
  A[Governance SSOT] -->|defines rules| B[Translator]
  C[Task SSOT] -->|defines run| B
  B[Coordinator/Commander] -->|executes| D[Executor (hello_agent.py)]
  D -->|writes| E[Telemetry Report JSON]
  style A fill:#e5f5ff,stroke:#006699
  style C fill:#e5f5ff,stroke:#006699
  style E fill:#eaffea,stroke:#228822


⸻

📄 License

Released under the MIT License.

👤 Author

Joel Lipton · joelliptondesign.com

🧾 Citation

If you reference this work, please cite:

Lipton, J. (2025). SSOT Framework Demo: Deterministic LLM Development with Governance & Telemetry. https://github.com/joelliptondesign/ssot-framework-demo

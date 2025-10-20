# SSOT Framework Demo

Minimal, generic example of **deterministic LLM development** using a two-layer **Single Source of Truth (SSOT)** structure.

**Why:** Replace growing chat histories with stable files that act as doctrine (governance) and orders (task).  
**What:** A tiny script that reads "doctrine" and writes a telemetry report - same input -> same output.

## Run (Python 3.10+)
```bash
python3 examples/hello_agent.py
cat telemetry/dry_run_summary.json
```

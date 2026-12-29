# AI LLM Evaluation & Regression Harness (JS)


## Evaluation Status

[![LLM Evaluation CI](https://github.com/kafianam/ai-llm-eval-suite/actions/workflows/llm-eval.yml/badge.svg?branch=main)](https://github.com/kafianam/ai-llm-eval-suite/actions/workflows/llm-eval.yml)

- **Latest CI Run:** [LLM Evaluation CI #11 — Success (4/4 tests passed)](https://github.com/kafianam/ai-llm-eval-suite/actions/runs/52576473442)
- **Branch:** `main`
- **Workflow:** `.github/workflows/llm-eval.yml`
```[cite: 1]

### 2. Commit and push the update
After editing and saving `D:\ai-llm-eval-suite\README.md`, run:

```powershell
cd D:\ai-llm-eval-suite
git add README.md
git commit -m "docs: add LLM Evaluation CI passing badge to README"
git push origin main
Local/CLI and CI-ready LLM evaluation suite built with **Promptfoo** and **JavaScript** to test grounding, prompt-injection resistance, JSON schema compliance, and latency.

## Project Structure
- `promptfooconfig.yaml` — Prompt template, provider config, and test runner setup
- `datasets/golden.json` — Golden evaluation test cases
- `assertions/customChecks.js` — Custom JS assertions (prompt-leak & JSON schema checks)
- `.github/workflows/llm-eval.yml` — GitHub Actions CI workflow

## Setup & Run
1. Copy `.env.example` to `.env` and set your API key (e.g., `GEMINI_API_KEY`).
2. Install dependencies:
   ```bash
   npm ci
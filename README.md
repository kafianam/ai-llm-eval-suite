# AI LLM Evaluation & Regression Harness (JS)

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
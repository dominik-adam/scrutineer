# AGENTS.md — `scrutineer`

Build brief for coding agents. Read fully before starting.

## Goal

A small, **CI-first** LLM evaluation tool. Define test suites in YAML, run them against any
OpenAI-compatible model, track quality, latency and cost over time, and **fail a pull request when quality
drops**. Named after F1 scrutineering, the technical check that a car complies with the rules.

It is proven on real projects: `race-control`, `pit-wall` and `suspect-lm` run (some of) their evals
through it. Those repos must keep working without it.

## Portfolio rules (shared by every repo)

This repo is one piece of Dominik Adam's AI-engineering portfolio (github.com/dominik-adam). The goal of
the whole portfolio is to get hired as an **AI engineer (applications)**: show that the author can build,
**measure** and ship AI systems. Repos are loosely connected: each one must build, run and be useful on
its own; integrations with sibling repos are optional and documented.

**Sibling repos:** `infra` (VPS, Caddy, deploy workflow, status page), `dominikadam.sk` (gallery),
`race-control` (RAG), `pit-wall` (agent, Java), `scrutineer` (eval tool), `model-gateway` (LLM gateway),
`suspect-lm` (fine-tuned model), `interrogation` (game), `llm-poh` (learning site), `dominik-adam` (profile).

### Hard constraints
- **0 EUR running cost.** Use open-source models, Ollama, or free API tiers (Gemini, Groq, Mistral
  "Experiment", GitHub Models, OpenRouter `:free` models). Never require a paid key. A Claude Pro
  subscription is **not** an API key and must never be wired into an app.
- **Runs locally without any API key** (Ollama or a local model), so a reviewer can clone and run it.
- Free-tier limits are real: cache responses, rate-limit public endpoints, degrade gracefully.
- Before relying on any external API, model licence or free tier, **verify its current terms, limits and
  licence at build time** and record what you found (with the date) in `docs/decisions/`.
- Local dev GPU is an RTX 3050 Ti laptop (4 GB VRAM). Heavy training goes to free Kaggle/Colab.
- Production host: a single VPS with **4 GB RAM**, apps on `*.dominikadam.sk`. Every container has a
  memory limit. No LLM inference on the VPS except the small quantized model served by `model-gateway`.
- Public demos call LLMs through `model-gateway` (OpenAI-compatible) when deployed; locally they call
  Ollama directly. The LLM base URL / model / key come from environment variables.

### Engineering standards
- **README sells the project:** problem, live link or GIF, architecture diagram (Mermaid), results with
  real numbers, trade-offs considered, how to run. Many reviewers only read the README. Keep it honest:
  never invent numbers; placeholders stay visibly marked `TBD` until measured.
- **Evals and tests are the differentiator.** Every AI behaviour has a measured metric. Unit tests for
  deterministic code. CI on GitHub Actions runs lint, type checks and tests on every push and PR.
- Python: 3.12+, `uv`, `ruff` (lint + format), `mypy --strict` or `pyright`, `pytest`.
  TypeScript: `strict`, ESLint, Prettier, Vitest. Java: Gradle, JUnit 5, Spotless.
- Config via environment variables; commit `.env.example`, never `.env` or secrets.
- Docker images are built in CI **for `linux/arm64` (the VPS is ARM)** and pushed to GHCR; the VPS never builds. Deployment goes through the
  reusable workflow in the `infra` repo.
- `portfolio.json` at the repo root stays up to date (feeds the gallery card; schema in the
  `dominikadam.sk` repo). Update `headline_metric` when real results exist.
- Architecture decisions go in `docs/decisions/NNNN-title.md` (short ADRs).
- Licence: MIT for code unless the brief says otherwise. Respect data/model licences and say so in the README.
- Commits: small, conventional-commit style messages. Never add `Co-Authored-By` or "Generated with" lines.

### How to work in this repo
1. Read this whole file first. Work milestone by milestone, in order.
2. A milestone is done only when **all** its acceptance criteria pass and CI is green.
3. When a decision is not covered here, pick the simplest option that keeps the constraints above,
   write a short ADR, and continue. Ask the owner only for things that are genuinely theirs to decide
   (accounts, secrets, spending, public posting).
4. Keep the README in sync with what actually exists.

## Positioning (README must be honest)

Existing tools: promptfoo, Inspect (UK AISI), DeepEval, OpenAI Evals. scrutineer is deliberately small:
one Python package, YAML suites, SQLite history, first-class **CI regression gate** and **judge
calibration**. The README has a short, fair comparison table.

## Concepts

```yaml
# suites/example.yaml
name: penalty-prediction
dataset: data/penalties.jsonl        # JSONL or CSV; each row has inputs + expected
prompt: prompts/penalty.j2           # Jinja2 template
targets:
  - id: local-qwen
    base_url: ${OLLAMA_URL}/v1
    model: qwen2.5:3b
  - id: gateway-fast
    base_url: ${GATEWAY_URL}/v1
    model: fast
    api_key: ${GATEWAY_KEY}
scorers:
  - type: json_schema
    schema: schemas/decision.json
  - type: exact
    field: penalty.type
    expected: expected.penalty_type
  - type: python
    function: my_scorers:faithfulness
  - type: llm_judge
    rubric: rubrics/reasoning.md
    judge: local-qwen
    calibration: data/reasoning_labels.jsonl
gate:
  - metric: exact.penalty.type
    max_drop: 0.02                   # fail CI if accuracy drops > 2 points vs baseline
```

- **Scorers:** `exact`, `regex`, `contains`, `json_schema`, `python` (user function), `llm_judge`.
- **Judge calibration:** with a labelled file, scrutineer runs the judge on it first and reports
  agreement (accuracy, Cohen's kappa). Below a threshold → warning (or failure, if configured).
- **Runner:** async, per-target concurrency and rate limits (requests/min, tokens/min), retries with
  backoff, response cache keyed by (target, model, prompt, params), seed/temperature recorded.
  Records tokens, latency and (if configured) cost per case. Runs scoring-only on cached outputs.
- **Store:** SQLite (DuckDB optional for analysis): runs, cases, outputs, scores, git SHA, timestamps.
- **CLI:** `scrutineer run <suite>`, `scrutineer compare <runA> <runB>`, `scrutineer report <run>
  --format md|html`, `scrutineer gate <suite> --baseline main`.

## GitHub Action (headline feature)

`action.yml` (composite or Docker action): runs the given suites, compares against the baseline run
stored from the default branch (artifact or cached SQLite), **posts/updates one PR comment** with a
metric-diff table (▲▼, per scorer, per target), and fails when a gate is breached. Works with Ollama
inside the runner for keyless CI (document a small model that fits the free runner).

## Stack

Python 3.12+, `uv`, Typer, Pydantic, httpx (async), Jinja2, SQLite, Rich for CLI output. No heavy
framework dependency.

## Milestones

1. **Core:** suite schema (Pydantic), dataset loaders, prompt rendering, runner with cache and rate
   limits, `exact`/`regex`/`json_schema`/`python` scorers, SQLite store, `run` + `report`.
   *Acceptance:* example suite runs against Ollama; > 90% test coverage of core.
2. **LLM judge + calibration.** *Acceptance:* calibration report with kappa on a sample label file.
3. **compare + gate + GitHub Action.** *Acceptance:* a demo PR in this repo where a deliberately worse
   prompt makes the gate fail, with the PR comment as a README screenshot.
4. **Dogfooding:** example suites for race-control (penalty accuracy), pit-wall (decision validity) and
   suspect-lm (secret-leak rate), documented in `examples/`.
5. **README:** quickstart in < 5 minutes, comparison table, screenshots of the CLI report and PR comment.

## Out of scope for v1
Public free-model leaderboard, PyPI release, labelling UI (possible later; keep the code ready for them).

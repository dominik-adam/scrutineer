# scrutineer 🔍

**CI-first evaluation for LLM apps.** Define test suites in YAML, run them against any OpenAI-compatible model, and **fail the pull request when quality drops.**

In F1, scrutineers check that every car meets the rules before it's allowed to race. scrutineer does the same for prompts and models before they reach production.

> **Status:** planned. See [AGENTS.md](AGENTS.md) for the build brief.

## Why

Prompt and model changes break LLM features without anyone noticing. Most teams test them by eye. scrutineer makes quality a number, keeps its history, and gates merges on it:

- **YAML suites:** dataset, prompt template, targets, scorers.
- **Scorers:** exact match, regex, JSON schema, your own Python function, and an LLM judge.
- **Judge calibration:** before you trust an LLM judge, scrutineer measures how often it agrees with your hand labels (Cohen's kappa).
- **Cost, latency and tokens** tracked per case, with history in SQLite.
- **GitHub Action:** posts a table of metric changes on every PR and fails on regressions.

## Used by

[race-control](https://github.com/dominik-adam/race-control) · [pit-wall](https://github.com/dominik-adam/pit-wall) · [suspect-lm](https://github.com/dominik-adam/suspect-lm)

## Compared with other tools

`TBD`: an honest comparison with promptfoo, Inspect and DeepEval.

## Quickstart

`TBD`

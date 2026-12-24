# AGENTS.md

TitleShift measures how sensitive job-title classifiers (TF-IDF, MiniLM, JobBERT-v2) are to occupationally irrelevant text (location, salary, hours, etc.). See `README.md` for research questions and methodology.

## Setup and commands
Python 3.11+, managed with [uv](https://docs.astral.sh/uv/).

- Install: `uv sync`
- Lint: `uv run ruff check .`
- Format: `uv run ruff format .`
- Test: `uv run pytest`

Run lint and tests before finishing a change.

## Layout
- `src/titleshift/` – package code (datasets, models, perturbations, metrics)
- `tests/` – pytest tests
- `notebooks/` – exploratory work only; reusable logic belongs in `src/`
- `data/` – downloaded datasets and outputs; git-ignored, never commit

## Conventions
- Type-hint public functions; keep functions small and pure where possible.
- Experiments must be reproducible: fix random seeds, pin model names/revisions, and write configs and results to files.
- Perturbations are deterministic and must not alter the occupation (only add irrelevant metadata or formatting).
- Report per-experiment changes (flip rate, correct↔incorrect transitions), not just aggregate accuracy.
- Keep dependencies minimal; add them via `uv add`.
- Never commit datasets, model weights, API keys, or `.env` files.
- Tests should be small and offline; don't download models or data in unit tests.

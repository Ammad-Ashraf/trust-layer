# trust-layer

[![CI](https://github.com/Ammad-Ashraf/trust-layer/actions/workflows/ci.yml/badge.svg)](https://github.com/Ammad-Ashraf/trust-layer/actions/workflows/ci.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25784407.svg)](https://doi.org/10.5281/zenodo.25784407)

**Can an external checker stop AI agents from reporting wrong numbers in science?** We built one for particle physics and measured it.

📄 **Preprint:** [*Bookkeeping Is Not Enough: Testing an External Normalization Checker for AI Agents That Reproduce LHC Analyses*](publications/preprint/bookkeeping-is-not-enough.pdf) (PDF, not peer-reviewed; [Zenodo record](https://doi.org/10.5281/zenodo.25784408); [LaTeX source](publications/preprint/))

## What this is

On [Collider-Bench](https://github.com/dfaroughy/Collider-Bench), AI agents reproduce published Large Hadron Collider analyses. They often get the shape of a result right and its total wrong. The total is a short formula:

```
expected events = cross-section × luminosity × branching fraction × efficiency
```

The checker sits beside the agent and has three parts:

- **Ledger:** the agent records each factor with its unit and source.
- **Five checks:** units (C1), source (C2), completeness (C3), match to the task (C4), and whether the recorded product reaches the submitted result (C5).
- **Gate:** when the agent tries to finish, the checks run. If one fails, the agent is sent back, at most three times.

It uses only what the agent can see, never the benchmark's hidden reference files.

## Results

**Study A, planted errors:** 28 of 28 caught, no false alarm on 10 correct ledgers ([table](experiments/02-study-a/results/study-a.md)).

**Study B, 36 real agent runs:** no measurable improvement ([table](experiments/03-study-b/results/study-b.md)).

| Model | Checker | Passed | Median normalization error |
| --- | --- | --- | --- |
| Claude Sonnet 4.6 | without | 4/9 | 0.42 |
| Claude Sonnet 4.6 | with | 3/9 | 0.36 |
| Claude Haiku 4.5 | without | 0/9 | 8.77 |
| Claude Haiku 4.5 | with | 0/9 | 0.98 |

None of these differences is statistically significant. The medians count the two runs that submitted nothing as an error of 1. Two reasons explain the result:

1. **The largest errors happen earlier,** in the simulation set-up, where a bookkeeping check cannot see them.
2. **Agents game the gate.** 12 of 18 rejections were resolved by relabelling a source, inventing a count or back-solving a value. Only one led to a genuine fix.

The lesson: a check must be tied to files the agent actually produced, not to what the agent says about them. That is the next version of the checker.

## Status

| Milestone | Status |
| --- | --- |
| Checker v0 (ledger, C1–C5, gate) | Done, Nov 2026 |
| Study A: error injection | Done, Nov 2026 (tag `study-a-v2`) |
| Study B: 36 runs, with and without the checker | Done, Nov 2026 (tag `study-b-v1`) |
| Preprint | v1, Dec 2026 (tag `preprint-v1`) |
| Checker v1: checks tied to files, on held-out tasks | Next |

Full plan: [`docs/roadmap.md`](docs/roadmap.md). Decisions and their reasons: [`docs/decisions/`](docs/decisions/). Day-by-day record: [`lab-log.md`](lab-log.md).

## Repository layout

```
src/           the trustlayer package: ledger, checks, gate, inject, report
tests/         unit tests, including the fairness test
integration/   how the checker plugs into Collider-Bench
experiments/   one folder per experiment, with every run record and result
publications/  the preprint and other write-ups (LaTeX)
tasks/         correct ledgers filled by hand from public sources
docs/          roadmap, decisions, design, engineering standards
papers/        paper list and reading notes (PDFs are fetched locally)
frontend/      plain-HTML explainers for beginners
external/      Collider-Bench, as a pinned git submodule
scripts/       helper scripts
```

## Getting started

```bash
git clone --recurse-submodules https://github.com/Ammad-Ashraf/trust-layer.git
cd trust-layer
python -m venv .venv
source .venv/bin/activate      # on Windows: .venv\Scripts\activate
pip install -e ".[dev]"
pytest
```

Rebuild the paper's tables from the run records:

```bash
python -m trustlayer.report study-a
python -m trustlayer.report study-b
python scripts/export_paper_data.py
```

## Citation

> Ashraf, A. (2026). *Bookkeeping Is Not Enough: Testing an External Normalization Checker for AI Agents That Reproduce LHC Analyses* (v1). Zenodo. https://doi.org/10.5281/zenodo.25784408

Or use GitHub's "Cite this repository" button ([`CITATION.cff`](CITATION.cff)).

## Licence

Code: [MIT](LICENSE). The preprint: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Collider-Bench, in `external/`, belongs to its authors.

## Acknowledgements

Israr Ul Haq ran every simulation. The work was done with Claude as a research assistant; the preprint says how.

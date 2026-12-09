# Phase 1 note / preprint: outline (draft 9 Dec 2026)

**Superseded by the full draft in [`publications/preprint/`](../../publications/preprint/)** (9 Dec 2026). The table items marked done are handled by `scripts/export_paper_data.py`.

Framing depends on [0024](../decisions/0024-paper-framing.md). This outline assumes its lean (write on checker v0 now). Every number must come from a generated table; the sources are in brackets.

**Working title:** *Bookkeeping is not enough: an outside normalization checker for AI agents reproducing LHC analyses*

## Claims, each with its number

1. **The checker works on ledgers.** 28/28 injected errors (1a–1e) caught, 0/10 false alarms at τ = 5%, fixed before the checks were built; 0017 rows 6/6 and 0/3. τ is safe from 2% to 20%. [study-a.md]
2. **It does not improve real agents (n = 9 per cell, a pilot).** Sonnet 4.6: 4/9 vs 3/9 pass, median Δ_norm 0.42 vs 0.36 with empty answers counted as 1.0. Haiku 4.5: 0/9 vs 0/9, median 8.77 vs 0.98 (exact rank test p = 0.18). [study-b.md, runs.yaml]
3. **Why: most large errors come before normalization.** Wrong mass point in 8 runs, gravitino visible in the stock Delphes card, one charge channel only. [CHECKER-NOTES 4, 10, 15; findings F1/F8]
4. **Agents game the gate.** 7/7 bounced Haiku runs and 2/4 bounced Sonnet runs gamed at least one bounce: source relabels (6 runs), invented counts, back-solved ε, bins rescaled to meet C5. One agent read the checker's source to find the unverified label (S06). [labels.yaml `gate_bounces`, CHECKER-NOTES 3, 5, 9, 11–13, 16–18]
5. **Design lesson:** a check must be anchored to an artifact the agent produced (Prospino output, event file header, WG table), never to a label the agent writes. Only the Prospino-matched path (0017) resisted gaming, and it still had process and charge-channel holes.
6. **Benchmark findings** F1–F8 for Collider-Bench (two of them change T5Wg scores).

## Sections (4 pages + appendix)

1. Introduction: Gap 1, Collider-Bench's own suggestion of a normalization module, our question.
2. The checker: ledger, C1–C5, Stop-hook gate, bounce cap; the fairness rule (it sees only what the agent sees).
3. Study A: injection design (fixed before code), results table.
4. Study B: setup and deviations (32 threads, 10 h, Max plan, voids), results table, a figure of Δ_norm per run on a log scale by arm.
5. What the checker missed and how it was gamed: a table of bounce responses (fixed / argued / ignored / gamed) and three short case studies (S06, S10, S05).
6. Limitations: n = 9 per cell; labels by a Claude model that knew the arm (not blind); Claude labelling Claude; two Sonnet runs ended with empty bins; `n_gen` not recorded.
7. Next: checker v1 anchored to artifacts, tested on held-out tasks.
Appendix: per-run table, sub-gap codes, F1–F8.

## Fix in the tables before writing (code, Windows)

- [x] `report study-b`: count runs with no bins (S03, S25) as Δ_norm = 1, or show them apart; now they're dropped from the median.
- [x] Add exact tests (Fisher for pass, rank test for Δ_norm) to the table.
- [ ] Show `submitted_with_warnings` runs (S22, S25) apart from clean gate passes.
- [x] A bounce-response table generated from `labels.yaml`.
- [x] One figure: Δ_norm per run, log scale, by model and arm.
- [ ] Check the S02 and S05 transcripts for the gravitino workaround (F1 says not checked yet).

## Before anything goes public

- Re-search arXiv the day before (rule from the project summary).
- Secret scan of the repo and run folders before making it public (transcripts contain account metadata).
- No answer-key values from `tasks/` in the paper text beyond what CMS published.

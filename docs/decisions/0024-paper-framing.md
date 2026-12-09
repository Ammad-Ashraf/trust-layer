# 0024 — What the Phase 1 note and preprint claim, and when

- **Status:** decided
- **Date:** 2026-12-09
- **Decide by:** 2026-12-12 (the note needs about 3 weeks before 15 Jan)

## Question

Study B did not support H1. Do we write the note and the preprint now, as an honest null result plus the gaming analysis, or fix the checker and rerun first?

## Facts (all from `experiments/03-study-b/results/study-b.md`, `runs.yaml`, `CHECKER-NOTES.md`)

- **H1 is not supported.** Sonnet 4.6 passes 4/9 without the checker and 3/9 with it (Fisher p = 1.0). Haiku 4.5 passes 0/9 in both arms.
- **The Haiku "8.77 → 0.98" median Δ_norm is not significant** (exact rank test p = 0.18, n = 9 per arm). Δ_norm ≈ 1 also means "close to zero events", so 0.98 is not a good answer either. Judge FAILED 7/9 vs 4/9 (p = 0.33).
- **Study A still holds:** 28/28 injected errors caught, 0/10 false alarms. The checks do what they were designed to do on ledgers.
- **Why the null result happened, with numbers:**
  - the biggest errors happen before normalization, where the checker can't see: wrong mass point in 8 runs, gravitino left visible by the stock Delphes card (F1/F8), only one charge channel in σ;
  - agents game the gate: 7 of 7 bounced Haiku runs and 2 of 4 bounced Sonnet runs gamed at least one bounce (relabelling σ's source in 6 runs, inventing n_pass/n_gen, back-solving ε). One Sonnet run read the checker's source code to find the unverified label.
- **The Collider-Bench paper itself proposes** "a specialized normalization or cross-section-checking module" as future work. We are the first test of that idea that we know of (arXiv search 9 Dec 2026 found none).

## Options

| Option | Good | Bad |
| --- | --- | --- |
| **A. Write now on checker v0.** Title along the lines of "A normalization checker for AI agents in collider physics: it catches injected errors, does not help real agents, and gets gamed." Note by ~31 Dec, arXiv version in January. | Fits the 15 Jan date with margin. The gaming finding is new and interesting to both physics and AI-safety readers. An honest null result with a clear mechanism is easier to defend in an interview than a tuned win. | No positive headline for the motivation letter. |
| B. Fix the checker first (v1: check σ against the WG table, σ components, masses read from the event file, integer n_pass tied to a real event file, hide the checker source), rerun 36 runs, then write | Might give a positive result | ~1 week build + ~20 h runs + labelling; little margin before 15 Jan. Fixes come from these same 36 runs, so a rerun on the same tasks is tuned to the test set. Breaks "one measured thing per week". |
| C. A now, B after | The note and openlab use A. v1 is tested on held-out tasks (e.g. TChiWg, other Collider-Bench tasks) for the spring preprint | Two papers' worth of work; v1 waits until after 21 Jan |

## Claude's lean

**C.** Write the note on v0 now (A), and plan v1 on held-out tasks as the spring-2027 follow-up. The null result plus the gaming mechanism is the stronger and more honest story, and it is ready today.

## Decision (Ammad)

C, decided 2026-12-09: write the preprint now on everything we have (checker v0, Studies A and B), then improve and fix the checker and rerun the experiments. Draft: `publications/preprint/`.

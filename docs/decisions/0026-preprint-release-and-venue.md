# 0026 — How to release the preprint, and where to submit it

- **Status:** open
- **Date:** 2026-12-30
- **Decide by:** 2027-01-04

## Question

Where does the preprint go first, and which venue do we submit to?

## Facts (checked 30 Dec 2026)

- **The GitHub repo is already public.** No API keys, tokens or private keys were found in the tracked files, the 41 compressed transcripts or the history (pattern search, plain files and history; compressed files in their current version only).
- **Judge comments quote reference values.** The regex finds such quotes in 17 `judge_scores.json` files under `experiments/03-study-b/runs/`. The paper used to say hidden reference yields are not included; it now says the judge's comments quote some. Taking them out of the public files would be better for the benchmark.
- **F2 (host credentials copied into the agent's home) is unreported** but already readable in `docs/outreach/`. Appendix B says the authors are told before the preprint is public.
- **arXiv needs a personal endorser.** Since 21 Jan 2026 a university e-mail alone is not enough; a first-time author also needs an earlier arXiv paper in that area, or an endorsement ([arXiv blog](https://blog.arxiv.org/2026/01/21/attention-authors-updated-endorsement-policy/)). arXiv requires AI use to be reported, and has announced one-year bans for unchecked AI output such as invented references ([report](https://thenextweb.com/news/arxiv-ai-slop-ban-researchers-preprint)).
- **Our references:** 23 of 26 match their arXiv page (title and authors); the other three are web pages that open. Journal volume and page numbers were not checked.
- **Zenodo** gives a DOI, takes all research fields and needs no endorsement ([policies](https://about.zenodo.org/policies/)).

## Release options

| Option | Good | Bad |
| --- | --- | --- |
| **A. Zenodo now, arXiv once endorsed** | A citable DOI before the openlab deadline; no gatekeeper | Two records to keep in step |
| B. arXiv only | One record, best visibility | Waits for an endorser |
| C. GitHub only | Nothing to do | Not citable |

## Venues

| Venue | Deadline | Fit | Rules that matter |
| --- | --- | --- | --- |
| **[How Agents Investigate](https://how-agents-investigate.github.io/), ICLR 2027 workshop** | 22 Jan 2027 | **Best.** Topics include evidence grounding that agents cannot game; the 4-page Blueprint track asks for negative results | Double-blind, non-archival, ICLR style; remote video or poster possible. **Must be primarily human-authored, AI help disclosed** |
| [FM4Science](https://fm-science.github.io/), ICLR 2027 workshop (proposal) | 25 Jan abstract, 1 Feb paper | Good: scientific agents, failures, auditable tools; 2–4 page short track | Non-archival; not confirmed as accepted yet |
| [PhysAI4Sci](https://physai4sci.github.io/), ICLR 2027 workshop (proposal) | 1 Feb 2027 | Partial: provenance and negative results, but about physical labs | AI-generated papers not allowed |
| [TMLR](https://jmlr.org/tmlr/acceptance-criteria.html) (journal) | Rolling | **Best journal.** Judges whether claims are supported, not novelty or a positive result | Double-blind; stronger after checker v1 and a rerun. From January 2027: [$20 per submission](https://blog.tmlr.org/2026/a-few-more-policy-updates-for-2027/), over half are rejected without review, and authors of rejected papers are named |
| [ICML 2027](https://icml.cc/Conferences/2027/CallForPapers) | 14 Jan abstract, 22 Jan paper | Long shot: nine runs per cell is a pilot | $20 fee, possibly reduced for lower-middle-income countries; AI disclosure |
| [Machine Learning: Science and Technology](https://publishingsupport.iopscience.iop.org/?p=3555) | Rolling | Physics and ML readers | About £1,900 unless waived |
| [JOSS](https://joss.readthedocs.io/en/latest/submitting.html) (software paper) | Not before mid-2027 | The checker as software | Needs six months of public history |

## Claude's lean

**A**, then **How Agents Investigate (Blueprint track, 4 pages)** by 22 January, and **TMLR** after checker v1. A non-archival workshop paper does not block TMLR.

The workshop paper must be Ammad's own writing. The current manuscript says Claude drafted it, so it cannot simply be shortened and submitted. Claude can check numbers, build tables and give feedback.

## Order of steps

1. Ammad reads the whole preprint and confirms Israr is happy with the acknowledgement (or should be a co-author).
2. Decide 0025 and report F2 to the Collider-Bench authors; ask them about an arXiv endorsement in the same thread.
3. Remove the quoted reference values from the public judge files (Claude, on Ammad's yes).
4. Change `\PaperVersion` from "v0.1 (draft)" to "v1" and set the date; update appendix B to say the issues were reported.
5. ~~Upload the PDF to Zenodo.~~ Done 30 Dec: <https://doi.org/10.5281/zenodo.25784408>, CC BY 4.0. Still to do: put the DOI in the application letters.
6. ~~Create an OpenReview profile with the university e-mail.~~ Done 30 Dec: [~Ammad_Ashraf1](https://openreview.net/profile?id=~Ammad_Ashraf1).
7. Submit to arXiv once endorsed: primary cs.AI, cross-list hep-ph.

## Decision (Ammad)

**Release: A**, Zenodo now (30 Dec 2026). Venue: still open.

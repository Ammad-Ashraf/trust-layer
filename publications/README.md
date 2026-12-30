# Publications

The write-ups of this research. Each folder is a self-contained LaTeX project that compiles with **pdfLaTeX** on Overleaf (TeX Live 2023 or newer) and locally with `latexmk -pdf`.

| Folder | What | Main file(s) |
| --- | --- | --- |
| [`preprint/`](preprint/) | *Bookkeeping Is Not Enough*: the Phase 1 paper (Study A + Study B), ~16 pages with appendices | `main.tex` |

## Open in Overleaf

1. Zip **one** folder (e.g. `preprint/`) with its subfolders.
2. Overleaf → *New Project* → *Upload Project* → choose the zip.
3. *Menu* → Compiler: **pdfLaTeX**; Main document: `main.tex`.
4. Recompile. BibTeX runs automatically for the preprint.

## How the files are organised

- `preamble/metadata.tex`: title, author, affiliation, links, keywords. **Edit these here only**; they flow into the title block and the PDF metadata.
- `preamble/personal.tex`: e-mail and phone. **Git-ignored** so they never reach GitHub; `personal.example.tex` is the committed template. Include `personal.tex` when you zip a folder for Overleaf.
- `preamble/packages.tex`, `style.tex`, `macros.tex`: fonts (Libertinus + Inconsolata), spacing, colours, headings, helpers. Change the look here, never in the sections.
- `sections/`: one file per section, so a section can be rewritten or reordered without touching the rest.
- `preprint/generated/`: numbers, tables and plot data written by `python scripts/export_paper_data.py` from the run records. **Never edit by hand**; rerun the script. The text uses macros such as `\SonnetBasePass` from `generated/numbers.tex`, so text and tables can't disagree.
- `preprint/figures/`: TikZ/pgfplots sources (no image files), so figures stay sharp and editable.

## Search and indexing (the "SEO" part)

- Title, author, subject and keywords are written into the PDF info and XMP metadata (`hyperref` + `hyperxmp`). Google Scholar, arXiv listings and search engines read these.
- Page 1 has the elements Scholar's parser looks for: the title as the largest text, the author line below it, a block headed *Abstract*, and a section titled *References*.
- The title and abstract carry the search terms people use: *AI agents, LLM agents, verification, specification gaming, LHC, Collider-Bench, cross-section normalization*.
- Suggested arXiv categories: primary **cs.AI**, cross-list **hep-ph**, **physics.data-an**, **cs.SE**. A first arXiv submission needs an endorser in the primary category (see decision 0025).

## Design choices

- One type family (Libertinus Serif/Sans/Math) with matched Inconsolata for code: consistent x-heights and stroke weights.
- `microtype` (protrusion, expansion) for even text colour; 1.07–1.09 line spacing; 28 mm margins in the paper (~80 characters per line).
- Preprint colours: all text true black, headings and links strong blue `#0B3D91` (10:1). Plot colours are Okabe–Ito (colour-blind safe), and marker shapes repeat the information for greyscale print.

## Release checklist

- [x] Israr's full name in the acknowledgements (30 Dec).
- [x] Repo is public; secret scan found nothing (30 Dec).
- [ ] Remove the benchmark's reference values quoted in the public judge files (decision 0026).
- [ ] Report the host-settings issues to the Collider-Bench authors (appendix B says we will).
- [x] `\PaperVersion` set to v1; PDF committed as `preprint/bookkeeping-is-not-enough.pdf`. After any edit, rebuild `main.tex` and copy the PDF over it (30 Dec). Steps and venues are in [decision 0026](../docs/decisions/0026-preprint-release-and-venue.md).
- [ ] Re-search arXiv for new related work the day before posting.

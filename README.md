# IEEE paper: When Will Small Kinyarwanda Language Models Be Practical on Affordable Phones?

**Author:** MUGISHA Alain Paisible (VAF Ubwenge Tech, Kigali). **Template:** IEEEtran conference.

## RULES FOR ANY AGENT OR HUMAN EDITING THIS FOLDER
1. Read this file and `PROGRESS.md` first.
2. **Every change must update `PROGRESS.md`** (add a dated log line, tick or add checklist items). If goal, layout or status changes, update this README too.
3. Never invent numbers. A value goes in the paper only if it was measured and is recorded in `PROGRESS.md` or `results/`. Unknown stays as `\tbd{...}`.
4. Keep files small and separate: one section per file in `sections/`, one notebook per job in `notebooks/`.
5. Do not edit upload originals; copy, then edit the copy.
6. Colab work: one cell at a time. Save outputs to Hugging Face or Drive, never download large files to the laptop.
7. Only the author's own from-scratch GPT (`map-boy/wandaa-kin-gpt`) is in scope. No fine-tuning of other models.

## Goal
Answer: **when could an offline Kinyarwanda language model meet defined quality and speed thresholds on a low-cost phone?**
Contributions: (1) measurements of several from-scratch models on the same data and device, (2) explicit usability thresholds fixed before testing, (3) a forecast that reports assumptions and uncertainty.

## Layout
| Path | Purpose |
|---|---|
| `main.tex` | IEEEtran root; inputs `sections/*` |
| `sections/` | abstract, introduction, related, method, results, discussion, conclusion |
| `refs.bib` | references |
| `notebooks/` | Colab notebooks (numbered, one job each) |
| `results/` | raw measurement files (CSV/JSON) that back every number in the paper (create when first result exists) |
| `sources/` | notes on external sources (device trends, affordability), each with URL and date read |
| `PROGRESS.md` | status, checklist, dated log |
| `submission.zip` | rebuilt from `main.tex`, `refs.bib`, `sections` after edits |

Rebuild zip (PowerShell): `Compress-Archive -Path main.tex,refs.bib,sections -DestinationPath submission.zip -Force`

## Models and data (source: HF model cards, `map-boy/wandaa-kin-gpt`)
- Small models v2-v4: 9.7M params, 6 layers, width 256, 8 heads, FFN 1024, context 128, 8k BPE vocab.
- v5: 37.6M params, 8 layers, width 512, 8 heads, tied embeddings, context 256, 24k byte-level BPE, 241.5M training tokens (`map-boy/wandaa-kin-traindata`, `corpus_v4/`), fp16 weights 75.2 MB.
- Metric: bits per character (bpc) on a held-out set; the 10 fixed sentences are a sanity check only.

## Plan
1. Controlled sweep: >=4 sizes + v5, same tokenizer (24k), same `corpus_v4`, same validation split, same context (256), same token budget. Use one definition of N (total or non-embedding).
2. Fit `L(N) = a N^-b + c` with uncertainty.
3. Phone measurements: tokens/s, peak memory, file size, repeated runs, quantisation, on one named low-cost Android phone.
4. Fix thresholds before testing; forecast with a cited device-trend source.
5. Fill Results, Discussion, Abstract, Conclusion only from measured data; update the Acknowledgment if more AI-drafted text is added.
Paper: https://doi.org/10.5281/zenodo.25576265

Paper: https://doi.org/10.5281/zenodo.25576265

Code and data: https://doi.org/10.5281/zenodo.25577966

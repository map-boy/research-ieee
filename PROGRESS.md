# PROGRESS

_Last updated: 2026-12-02_. Update this file on **every** change (see README rules).

## Status
Paper skeleton and introduction/related work drafted. Method Data and Models subsections filled from HF model cards. **No controlled sweep, phone measurements, thresholds or forecast yet.** Training of the extra model sizes is not finished.

## Done
- [x] IEEEtran skeleton, 7 sections, `refs.bib` (5 refs)
- [x] Preliminary results table (v2-v5), caveat that v5 differs in size, data, tokenizer and context together
- [x] Method: Data and Models text (2026-12-02)
- [x] Notebook `notebooks/01_hf_repo_inspect.ipynb` (lists HF repo files and model cards)

## Next (in order)
- [ ] Colab recon cell: read `v5/config.json`, `v5/model.py`, dataset repo files, GPU type
- [ ] Write sweep config: 4+ sizes (about 3M, 8M, 17M, plus new), same tokenizer/data/split/context/token budget
- [ ] Train sweep, one model at a time, save to HF, record val bpc + weight size in `results/sweep.csv`
- [ ] Fit L(N), compute uncertainty
- [ ] Choose phone, runtime, quantisation; export model; measure tokens/s and peak memory (>=5 runs)
- [ ] Fix usability thresholds with justification (before phone testing)
- [ ] Find device-trend data source; compute forecast interval
- [x] Related Work v1 (5 verified refs: AfriBERTa, AfroLM, SLM survey, PhoneLM, Densing Law)
- [ ] More literature: fetch/verify SERENGETI, IrokoBench, AfroXLMR, Kinyarwanda QA/ASR work, MobileLLM/SmolLM, TinyStories follow-ups; devices/RAM trend source
- [ ] Fill Results, Discussion, Abstract, Conclusion; update Acknowledgment
- [ ] Final check: every number traced to `results/`; rebuild `submission.zip`

## Open items still marked \tbd in sections/method.tex
test split separate from validation; tokens per source; training settings; hardware; phone model/runtime/quantisation/repeats; thresholds; device-trend source.

## Log
- 2026-12-02: Skeleton reviewed; notebook inspected (HF repo contents, model cards for v2-v5). Filled Method Data and Models. Controlled-size training not finished. Added README.md and PROGRESS.md.
- 2026-12-02: Related Work text added; 5 refs added to refs.bib (each page fetched and checked). Not found in search: any from-scratch Kinyarwanda generator measured on a low-cost phone (search-limited claim). SERENGETI page could not be fetched, not yet cited.

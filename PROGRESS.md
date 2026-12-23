# PROGRESS

_Last updated: 2026-12-16_. Update this file on **every** change (see README rules).

## Status
Sweep, phone measurements, thresholds and headroom forecast done; all sections written. Open, optional: more literature.

## Done
- [x] IEEEtran skeleton, 7 sections, `refs.bib` (5 refs)
- [x] Preliminary results table (v2-v5), caveat that v5 differs in size, data, tokenizer and context together
- [x] Method: Data and Models text (2026-12-02)
- [x] Notebook `notebooks/01_hf_repo_inspect.ipynb` (lists HF repo files and model cards)

## Next (in order)
- [x] Recon cell: read `v5/config.json`, `v5/model.py`, dataset repo files, GPU type (done on Kaggle, `notebooks/02_kaggle_sweep.ipynb` cell 2)
- [x] Write sweep config: 5 sizes s1-s5 (3.9M to 64.7M total params), same tokenizer/data/split/context/token budget (`notebooks/02_kaggle_sweep.ipynb` cell 3)
- [x] Train sweep, one model at a time, save to HF, record val bpc + weight size in `results/sweep.csv` (Kaggle T4, 2026-12-12)
- [x] Fit L(N), compute uncertainty (`results/fit_LN.json`; 5 points, floor c weakly constrained)
- [x] Re-evaluate v5 with the sweep validation set and bpc definition (`results/v5_eval.csv`)
- [x] Choose one definition of N: total parameters (decided 2026-12-14; non-embedding fit only in a footnote)
- [x] Choose phone, runtime, quantisation; export model; measure tokens/s and peak memory (>=5 runs): Airtel Imagine, llama.cpp db5c8a0 (32-bit ARM, static), f16/q8_0/q4_0, 5 reps (`results/phone/`)
- [x] Fix usability thresholds with justification (before phone testing): >=5 tokens/s, first token <=2 s after a 64-token prompt, peak memory <=500 MB, validation <=1.10 bpc (approved by author 2026-12-14)
- [x] Find device-trend data source; compute forecast interval: no RAM-by-year series found; Android CDD 9-16 minimum memory is flat, so forecast = measured headroom on the test phone (`results/phone/phone_headroom.csv`, `results/phone/forecast_bpc.csv`) (partial: GSMA SOMIC 2025 affordability and Android CDD memory floor in `sources/device_sources.md`; no RAM-by-year series yet)
- [x] Related Work v1 (5 verified refs: AfriBERTa, AfroLM, SLM survey, PhoneLM, Densing Law)
- [ ] More literature: fetch/verify SERENGETI, IrokoBench, AfroXLMR, Kinyarwanda QA/ASR work, MobileLLM/SmolLM, TinyStories follow-ups; devices/RAM trend source
- [x] Fill Results, Discussion, Abstract, Conclusion; update Acknowledgment
- [x] Final check: every number traced to `results/`; rebuild `submission.zip`

## Log
- 2026-12-02: Skeleton reviewed; notebook inspected (HF repo contents, model cards for v2-v5). Filled Method Data and Models. Controlled-size training not finished. Added README.md and PROGRESS.md.
- 2026-12-02: Related Work text added; 5 refs added to refs.bib (each page fetched and checked). Not found in search: any from-scratch Kinyarwanda generator measured on a low-cost phone (search-limited claim). SERENGETI page could not be fetched, not yet cited.
- 2026-12-12: Controlled sweep s1-s5 trained on Kaggle T4 (`notebooks/02_kaggle_sweep.ipynb`): same 24k tokenizer, `corpus_v4`, val-* split, context 256, 510.1M-token budget, seed 1234. s4 and s5 used gradient accumulation 4 (same effective batch). Results copied from HF `sweep/results/sweep.csv` to `results/sweep.csv`.
- 2026-12-12: Fitted L(N) = a N^-b + c on 5 points, for non-embedding and total N (`results/fit_LN.json`). The floor c is weakly constrained (leave-one-out c 0.65-0.85 for non-embedding N).
- 2026-12-13: Evaluated `v5/best.pt` with the sweep validation set and bpc definition on Kaggle CPU (`notebooks/03_v5_eval.ipynb`): 1.10391 bpc. s4 re-check 1.09538 matches the sweep (1.09539). `results/v5_eval.csv`.
- 2026-12-13: Device sources read and noted in `sources/device_sources.md`: GSMA SOMIC 2025 affordability report (p.20) and GSMA press release (21 Oct 2025); Android CDD 9-16 handheld memory minimums are identical (flat floor, not a trend). No RAM-by-year source yet.
- 2026-12-14: Added `results/`, `sources/` and notebooks 02-03 to the repo; README layout lists `sources/`.
- 2026-12-14: Decided N = total parameters (embeddings included), because file size and phone memory depend on all weights. Total-N fit (N in millions): a 0.663 +/- 0.010, b 0.388 +/- 0.037, c 0.930 +/- 0.023 bpc, rmse 0.0019; leave-one-out b 0.33-0.44, c 0.89-0.96 (`results/fit_LN.json`).
- 2026-12-14: method.tex: validation set size, sweep training settings and hardware, bpc definition, N = total parameters, fit procedure. results.tex: Table tab:sweep (s1-s5, v5) and total-N fit with leave-one-out ranges; v5 now quoted as 1.104 bpc on the sweep validation set. All numbers from `results/`. Acknowledgment: AI also drafted the sweep and evaluation notebooks. Test-compiled with pdflatex (no errors or overfull boxes); submission.zip rebuilt.
- 2026-12-14: Phones found over adb. Main test phone: Airtel Imagine (MobiWire H5032U), Unisoc SC9863A, 8x Cortex-A55 (4 at 1.2 GHz + 4 at 1.6 GHz), RAM MemTotal 1,939,040 kB (MemAvailable 1,136,976 kB idle), Android 13 Go, ro.config.low_ram=true, 32-bit userspace only (armeabi-v7a), PowerVR GE8322. Reference phone: Google Pixel 5 (SM7250, 2x A76 + 6x A55, MemTotal 7,640,596 kB, Android 14, arm64).
- 2026-12-14: Usability thresholds fixed by the author BEFORE any phone measurement: >=5 tokens/s generation, first token <=2 s after a 64-token prompt, peak memory <=500 MB, validation <=1.10 bpc. 4.6 characters/token = 16,929,023 val chars / 3,683,209 val tokens. Written into method.tex; reading-speed citation still to find.
- 2026-12-15: Phone benchmark on Airtel Imagine (charged to 100%, USB powered, 27-31 C): llama-bench -p 64 -n 32 -pg 64,1 -r 5, 8 threads (pilot on s3-q4_0 over 1/2/4/8), 15 files (s1-s5 x f16/q8_0/q4_0). Raw CSVs, Max RSS and device info in `results/phone/out_Airtel_Imagine/`; summary `results/phone/airtel_imagine_summary.csv` (ttft = 65 / pg65 t/s, model already loaded). GGUF conversion and 32-bit build described in HF `phone/README.md`.
- 2026-12-15: GGUF quality: all 15 files scored with llama.cpp db5c8a0 on the full validation set (Kaggle CPU, notebooks 04 and two parallel copies for f16/q8_0), `results/gguf_bpc.csv`. f16 equals PyTorch within 1e-5 bpc; q8_0 adds <=0.0013; q4_0 adds 0.006-0.059 (s4-q4_0 1.104 fails quality). Threshold check: s4-f16, s4-q8_0, s5-f16 pass all four; s5-q8_0/q4_0 fail first-token (2.04/2.78 s); s1-s3 fail quality.
- 2026-12-15: Forecast reframed as measured headroom (author to confirm): power-law/linear fits of TTFT, tg32 and peak RSS vs N on s3-s5 and s4-s5 (`results/phone/phone_headroom.csv`); TTFT reaches 2 s at 91-100M (f16), 63-64M (q8_0); 5 tok/s at 304-318M; 500 MB at ~228M. Fit gives 1.10 bpc at 33.1M (LOO 32.4-34.4M) and 1.045-1.041 bpc at 91-100M (LOO 1.038-1.052), `results/phone/forecast_bpc.csv`. Text: method (phone setup, forecast method), results (Table tab:phone, headroom), discussion, conclusion, abstract; refs llamacpp, androidcdd, gsma2025. Test-compiled with pdflatex; submission.zip rebuilt.
- 2026-12-16: method.tex: reading-speed citation added (Brysbaert 2019, J. Mem. Lang. 109, 104047: silent reading 238 wpm non-fiction, 190 studies; checked against the abstract). Author confirmed the headroom reframing of the forecast.
- 2026-12-16: Tokens per source counted with the v5 tokenizer, same procedure as the sweep notebook (each doc + newline, no special tokens): totals 241,474,519 train / 3,683,210 val, identical to sweep meta.json. `results/corpus_tokens.csv`. method.tex: tokens per source; no separate test set (settings fixed before training, fixed steps, one final validation score, no checkpoint selection). No \tbd markers left in sections/.
- 2026-12-16: Final check: every number in the phone, forecast and data text generated from `results/` CSVs (gguf_bpc, phone summary, phone_headroom, forecast_bpc, corpus_tokens); no \tbd left; test-compiled (4 pages, no errors or overfull boxes). Introduction contributions stated as done; related work no longer implies the density trend is assumed. Open, optional: more literature (SERENGETI, IrokoBench, AfroXLMR, MobileLLM/SmolLM).
- 2026-12-16: Fixed extrapolation range, hardware claim in conclusion, threshold timing wording, data percentages.

## v2 plan (started 2026-12-23; v1 published: doi 10.5281/zenodo.25576265)
- [ ] Out-of-sample check: train one ~95M model, same recipe, compare with forecast 1.0447-1.0406 bpc at 91-100M
- [ ] Seeds: s1-s4 with 2 more seeds (about 7.4 T4 hours per seed), then s5; report mean +/- SD, refit L(N)
- [ ] Separate test split; check v5 training docs vs val overlap
- [ ] More phones: Pixel 5 (arm64) and 1-2 low-end phones, same llama-bench protocol (no device connected 2026-12-23)
- [ ] Literature: SERENGETI, IrokoBench, AfroXLMR, MobileLLM/SmolLM, Kinyarwanda QA/ASR
- [ ] Public repo (secrets scan of tracked files clean 2026-12-23; history scan pending), Zenodo software DOI
- [ ] Lecturer review, then African/low-resource NLP workshop
- 2026-12-23: v1 published on Zenodo and linked on ORCID. Added LICENSE (MIT), CITATION.cff.
- 2026-12-23: Repo public, release v1.0.1 archived on Zenodo, software doi 10.5281/zenodo.25577966. Linked in README and CITATION.cff.

# results/ (copy into the paper repo's results/ folder)
- `sweep.csv`: downloaded unchanged from HF `map-boy/wandaa-kin-gpt` `sweep/results/sweep.csv` on 2026-12-12. Written by notebook `02_kaggle_sweep.ipynb` on Kaggle (Tesla T4), one row per run.
  Same for all runs: tokenizer v5/tokenizer.json (24k byte-level BPE), corpus_v4/clean train-* files (241,474,519 tokens),
  validation = corpus_v4/clean val-* files (3,683,210 tokens, 16,929,023 chars incl. one newline per doc), ctx 256,
  15,567 steps x 32,768 tokens = 510,099,456 tokens, AdamW (0.9, 0.95), wd 0.1, warmup 2%, cosine to 10%, seed 1234.
  Peak LR per size fixed before training (in the csv). s4/s5 used gradient accumulation 4 (same effective batch); blank accum = 1.
  bpc = total validation NLL (non-overlapping 256-token windows) / ln 2 / validation chars.
- `fit_LN.json`: least-squares fit of L(N) = a (N/1e6)^-b + c to the 5 points, for N = non-embedding and N = total params.
  s.e. from the fit covariance; leave-one-out refits listed. 5 points, 3 parameters: c (the asymptote) is weakly constrained.

## v5_eval.csv (2026-12-13)
Kaggle kernel mugishaalainpaisible/wandaa-kin-sweep version 10, CPU only (GPU queue stalled >4 h), notebook 03_v5_eval.ipynb.
Same val.bin and bpc definition as the sweep. fp32 on CPU.
- v5 (v5/best.pt, 37,602,304 params): 1.10391 bpc, 3.51693 nats/token
- s4 recheck: 1.09538 bpc vs 1.09539 in sweep.csv (T4 fp16) -> evaluation agrees to 1e-5.
Caveat: v5 was trained before the sweep; I have not checked whether v5's own training docs overlap our val split. If they did, v5's number would be optimistic, but it is worse than s4, so overlap does not change the comparison's direction.

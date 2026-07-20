## 1. Overall work plan

### Phase 0 — Pretraining corpus ✅ DONE
- 2B-token corpus: 50% EN (FineWeb-Edu, `sample-10BT`) + 16.7% each LT/LV/ET (FineWeb-2: `lit_Latn`, `lvs_Latn`, `ekk_Latn`). EN kept high to limit catastrophic forgetting.
- Streaming collection script with per-language token targets and resumable checkpoints (`src/build_corpus.py`); offset-index global shuffle; ~1.98M docs / 7.95 GB.
- Published: [`denkry/mmbert-pretraining-corpus`](https://huggingface.co/datasets/denkry/mmbert-pretraining-corpus) (`src/upload_to_hf.py`).
- *Possible later extension:* fresh sample for the mmBERT-base full run if >1 effective epoch of unique data is wanted (FineWeb-2 has 63 GB of Baltic text total — plenty of headroom).

### Phase 1 — Preliminary pretraining (proof of concept) ✅ DONE
- Pipeline: random-init generator (ettin-17m arch + 256K mmBERT vocab ⇒ 69.8M params) + pretrained mmBERT-small discriminator (140.6M) + shared tokenizer; custom HF `Trainer` with `total = mlm + 50·rtd`; streaming data; WandB logging.
- Efficiency work: Flash Attention 2 with explicit bf16 (1.74→1.34 s/it) + partial LM head & fused Flash cross-entropy (1.34→0.67 s/it, 75→25 GB peak). Net: **2.6× faster, −67% memory**.
- Run: 4,000 steps ≈ 1 epoch, global batch 512, seq 768, RTX PRO 6000 Blackwell, 4h28m, no crashes/divergence.
- Outcome: pipeline validated end-to-end; discriminator RTD F1 0.994; **generator undertrained** (analysis and fixes → `EDITS.md`) — expected for this config, produced the calibration insights for the full run.

### Phase 2 — Fixes + full-scale pretraining ⏳ NEXT
1. Apply the training fixes listed in `EDITS.md` (optimizer bug, LR split, embedding sharing, sampling, schedule).
2. Re-run at small scale (~1–2k steps) to *verify the generator now converges* (target: mlm_loss well below ~7.5 unigram-entropy line, mlm_accuracy in the 10–30% range, RTD F1 settling in a non-trivial 0.7–0.9 band instead of 0.99).
3. Full run per plan: `mmBERT-base` discriminator, ~40,000 steps (≈5 epochs), possibly `mlm_probability` 0.3 (ablation candidate), same corpus or refreshed sample.
4. Save/publish the adapted discriminator checkpoint + tokenizer to HF.

### Phase 3 — Benchmark construction ❌ NOT STARTED (biggest missing block)
Per thesis §1.6 (Table 1.2), three Baltic-specific benchmarks, **up to 1,000 annotated examples per language each**:
- **Baltic-CrossNER** — NER, entity-level macro-F1 (CoNLL scheme; PER/LOC/ORG).
- **Baltic-GLUE** — sentiment classification, sentence-level macro-F1.
- **Baltic-MTEB** — retrieval, nDCG@k.
Work items: source selection, annotation protocol (manual/LLM-assisted + verification), inter-annotator or spot-check quality control, splits, HF dataset publication, datasheet/documentation for the thesis.
Existing benchmarks require no construction: UD treebanks (Lithuanian-ALKSNIS, Latvian-LVTB, Estonian-EDT) for POS/UAS/LAS, EMBEDDIA word-analogy datasets for WA.

### Phase 4 — Fine-tuning & evaluation ❌ NOT STARTED (no code in repo yet)
- Fine-tuning scripts for: POS tagging (accuracy), dependency parsing (UAS/LAS), word analogy (accuracy, no fine-tuning needed — embedding probe), NER (entity macro-F1), sentiment (macro-F1), retrieval (nDCG@k).
- Thesis §2.4 ("Fine-tuning setup") and §3.2 ("Fine-tuning results") are placeholders to be filled from this phase.
- Baseline sweep: same fine-tuning protocol on mBERT, XLM-R, vanilla mmBERT-small/base, LitLat BERT, Est-RoBERTa, LV-BERT (numbers partially available from literature — Appendix 1 of the thesis).

### Phase 5 — Ablations & scaling ❌ NOT STARTED
- Masking probability (0.15 vs 0.3 — motivated by Wettig et al. [48]).
- RTD weight λ (currently fixed 50).
- English share of the corpus (forgetting-vs-adaptation trade-off).
- Scale: mmBERT-small → mmBERT-base, longer schedule.

### Phase 6 — Thesis completion ⏳ ONGOING
Done: Introduction, ch. 1 (literature review, 30 pp), ch. 2.1–2.3, ch. 3.1, references (64), Appendices 1–2, figures 1–2 generated from WandB export.
To do: Summary/Santrauka (lorem ipsum now), Conclusions (lorem ipsum), §2.4, §1.6.3 evaluation-benchmarks subsection ("to be done"), §3.2, §3.3 (ablations), abstract page counts, Appendix 3, and the consistency fixes listed in §4 below.

---

## 2. Current progress at a glance

| Area | Status | Notes |
|---|---|---|
| Corpus build + HF publication | ✅ done | resumable, shuffled, streamed |
| ELECTRA pipeline code | ✅ done, works | code issues to fix before full run — see `EDITS.md` |
| Speed/memory optimization | ✅ done | 2.6× / −67%; documented in `EDITS.md` + thesis |
| Preliminary run | ✅ done | 4k steps, metrics logged, checkpoint in `output/preliminary/` |
| Run analysis | ✅ done | audited & consolidated into `EDITS.md` (2026-07-13) |
| Full pretraining run | ❌ pending | blocked on fixes in `EDITS.md` |
| Benchmarks (3×) | ❌ not started | largest remaining work item |
| Fine-tuning/eval code | ❌ not started | nothing in repo |
| Ablations | ❌ not started | |
| Thesis text | 🟡 ~70% | results/fine-tuning chapters + summaries pending |
| Repo hygiene | 🟡 | no `.gitignore`; README stale; `reporting/` not tracked by git (only code + configs are) |

---

## 100. Thesis document — inconsistencies to fix before submission

1. **§1.5.2 (p. 35) vs implementation**: the text says "The proposed training procedure initializes **both generator** (25–33% of discriminator size) **and discriminator from mmBERT weights**" — but the implemented generator is random-init and ~50% of discriminator size (70M/140M; though only ~4.2M non-embedding vs 42M — worth stating which ratio is meant). Either align the text with what was done, or align the full run with the text (embedding-init option in `EDITS.md` does the latter).
2. **Broken auto-numbering in the PDF**: captions render as "Table 4.1 / 5.2 / 6.1" and "Fig. 2.2 / 3.3 / 4.4 / 5.1 / 6.2" while the lists of figures/tables and in-text references say 2.1/2.2/3.1 and 1.1–1.4/3.1–3.2. Word field/numbering issue — regenerate.
3. **PDF metadata title** is "sssssss".
4. Placeholders to fill: Summary/Santrauka (lorem ipsum), Conclusions (lorem ipsum), page counts, §1.6.3, §2.4, §3.2, Appendix 3, Reviewer name (currently duplicates supervisor, highlighted).
5. The thesis Results chapter states "none of these points indicates a defect in the pipeline" — after the code audit this needs a fourth, code-level cause (the optimizer bug, see `EDITS.md`) added to the generator discussion.

---

## 200. Repo housekeeping

- **No `.gitignore`** — `.venv/` (~GBs) and `output/` are untracked only by luck; one `git add .` away from a broken repo. Add: `.venv/`, `output/`, `data/`, `wandb/`, `__pycache__/`, `*.ckpt*`.
- **`reporting/` is not in git at all** (only code/configs/README are tracked). The thesis drafts and analysis docs deserve version control; note that `docs/LAUNCH.md` contains the remote machine's IP/username — keep the repo private or exclude that file if it ever goes public.
- **README.md is stale**: says 8000 steps / global batch 256 / seq 1024; actual run: 4000 / 512 / 768. Same stale comment inside `configs/train.yaml` (line 19: "global_batch = 2*128 = 256", and the 7,770-steps epoch estimate assumes batch 256 — at 512 it is ~3,867).
- `configs/train.yaml` `filter_bias_wd: true` is read by nothing in the code (the custom optimizer always filters) — either wire it up or drop it.
- `requirements.txt` / env: training ran with transformers 5.8.0, torch 2.8.0+cu128, flash-attn 2.8.3 — pin these for reproducibility of the full run.

---

## 300. To-do list (ordered by dependency, no dates)

### A. Code & repo fixes (before any new run — details in `EDITS.md`)
- [ ] Fix optimizer: add the missing `no_decay` param group (`weight_decay=0.0`)
- [ ] Split learning rates: generator 3e-4–5e-4, discriminator 5e-5–1e-4; cosine (or constant-then-decay) schedule
- [ ] Share or initialize generator embeddings from mmBERT (pick one of the 3 options in `EDITS.md`)
- [ ] Replace argmax with multinomial sampling in `build_rtd_inputs`
- [ ] Check fp32 master weights + bf16 autocast compatibility with FA2; keep fp32 if possible
- [ ] Add `.gitignore` (`.venv/`, `output/`, `data/`, `wandb/`, `__pycache__/`)
- [ ] Sync README and `configs/train.yaml` comments with actual config
- [ ] Pin package versions in `requirements.txt`
- [ ] Commit `reporting/` to git (repo stays private because of `docs/LAUNCH.md`)

### B. Verification run
- [ ] Short run (~1–2k steps) on the remote GPU with the fixed config
- [ ] Check generator health targets: mlm_accuracy 10–30%, mlm_loss < 7, RTD F1 in 0.7–0.9 band
- [ ] If targets missed — iterate generator LR / size / embedding option and repeat

### C. Full pretraining
- [ ] Full mmBERT-small run at the corrected config (cheap, ~5–8h — sanity baseline)
- [ ] Full mmBERT-base run: ~40,000 steps (≈5 epochs), decide `mlm_probability` (0.15 vs 0.3)
- [ ] Publish adapted discriminator checkpoint + tokenizer to HF

### D. Benchmark construction (parallelizable with C)
- [ ] **Baltic-CrossNER**: pick source texts per language → define annotation scheme (PER/LOC/ORG, CoNLL spans) → annotate ≤1000 examples/lang → quality control (spot-check or second annotator) → train/dev/test splits → publish on HF + datasheet
- [ ] **Baltic-GLUE (sentiment)**: pick sources (reviews/comments) → label set (pos/neg/neutral) → annotate ≤1000/lang → QC → splits → publish + datasheet
- [ ] **Baltic-MTEB (retrieval)**: collect query–document pairs per language → relevance judgments → publish + datasheet
- [ ] Write the benchmark-construction methodology into thesis §1.6.3

### E. Fine-tuning & evaluation
- [ ] Build fine-tuning/eval harness: POS tagging (UD ALKSNIS/LVTB/EDT), dependency parsing (UAS/LAS), word analogy (EMBEDDIA, embedding probe — no fine-tuning)
- [ ] Extend harness to primary tasks: NER (entity macro-F1), sentiment (macro-F1), retrieval (nDCG@k)
- [ ] Evaluate the adapted model + all baselines (mBERT, XLM-R, vanilla mmBERT, LitLat BERT, Est-RoBERTa, LV-BERT) under one protocol
- [ ] Fill thesis §2.4 (fine-tuning setup) and §3.2 (fine-tuning results)

### F. Ablations (if time permits)
- [ ] Masking probability 0.15 vs 0.3
- [ ] RTD weight λ sweep
- [ ] English corpus share (forgetting vs adaptation)
- [ ] Small vs base scaling comparison

### G. Thesis finalization
- [ ] Write Summary / Santrauka (replace lorem ipsum)
- [ ] Write Conclusions (replace lorem ipsum)
- [ ] Fix §1.5.2 generator-initialization inconsistency (see §4.1)
- [ ] Regenerate table/figure auto-numbering; fix PDF metadata title
- [ ] Fill remaining placeholders: page counts, Appendix 3, Reviewer name
- [ ] Add ablation results section (§3.3) if Phase F happens

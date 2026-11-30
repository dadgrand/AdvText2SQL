# Wave 0 — controls re-scored on the current evaluator

**Scope:** re-score the existing controls (B_real, C) from their saved predictions with the
evaluator that is on disk today; check whether the split, the renderer or the long-schema
mode changed since those predictions were generated; record the base-14B state from the
registry without duplicating trainer-14b's run. No new candidate is measured here: this is
the control half of Wave 0, and it is what makes the wave-1 numbers comparable.

- date: 2026-11-30 (UTC)
- evaluator: `cluster/eval_shards.py`, version 1, sha256
  `44e6ad0b67baeba14b403c217f6875c972c2039240fb19cc13fe1f82771df541`
- evaluator contract: native PG gold, drift policy applied (dev-216 = 216 of 217, question
  309 excluded), gold-executable denominators reported per shard, EX/all reported beside them,
  paired bootstrap (10,000 resamples, seed 0) and exact McNemar, comparison by question id.
- execution: offline replay from `cluster/eval_cache/exec_cache.json` (digest cache v2); zero
  live executions were needed, so the re-score is idempotent and exact.

## 1. Did split, renderer or long-schema mode change?

A control must be rebuilt when the anything that shaped its predictions changes. Every input
is pinned below; all local hashes match the runtime tree the predictions were generated from
(`/home/dadgrand/lora_fullrun/rt/advtext2sql` on the cluster, checked over SSH on 2026-11-30),
and no file's mtime is later than the predictions it produced.

| input | local sha256 (on disk now) | runtime copy on the cluster | changed since predictions? |
|---|---|---|---|
| split manifest `datasets/splits/schema_family_split.json` | `65e6ca1c…` | `~/lora_fullrun/data/schema_family_split.json` = `65e6ca1c…` | no |
| eval registry `datasets/splits/eval_questions.jsonl` | `7116e0f2…` | `rt/datasets/splits/eval_questions.jsonl` = `7116e0f2…` | no |
| renderer `datasets/native_pg/renderer.py` | `39274f84…` | `rt/datasets/native_pg/renderer.py` = `39274f84…` (mtime 2026-11-25 03:25Z) | no |
| BIRD schema registry `repo/datasets/bird_pg_unified/schemas/schema.json` | `38a231b5…` | `rt/repo/…/schema.json` = `38a231b5…` | no |
| Qwen chat template `repo/runs/a100-14b/adapter/chat_template.jinja` | `cd8e9439…` | `rt/repo/…/chat_template.jinja` = `cd8e9439…` | no |
| serving schema file `t4/schema_merged.json` (BIRD + PG-hard) | — (remote-only) | `~/lora_fullrun/t4/schema_merged.json` = `10111c60…`, mtime 2026-11-25 04:52Z, before every prediction | no |
| real-only corpus `datasets/native_pg/train_main.jsonl` | `60f3a104…` | `~/lora_fullrun/data/train_main.jsonl` = `60f3a104…` | no |
| long-schema bucket `datasets/native_pg/train_long_schema.jsonl` | `1a3ddb77…` | `~/lora_fullrun/data/train_long_schema.jsonl` = `1a3ddb77…` | no |
| C corpus (as trained) | remote `~/lora_fullrun/data/arm_c.jsonl` = `2797a2cf…` | matches the C run record `corpus.sha256` | no |
| C corpus (local rebuild `datasets/mixes/arm_c.jsonl`) | `1b6ff9cd…` | not the trained file — a later rebuild, used only for the exclusion scan | n/a |

**Long-schema mode did not change.** The evaluation path has no long-schema shortening: the
serve renderer uses the verbatim schema registry with a 6000-character cap
(`renderer.schema_block`) and `predict_b1.py` points it at `schema_merged.json`. The
long-schema *bucket* (`train_long_schema.jsonl`, 408 over-budget rows) is a training-only
device: it was excluded from the main arms and is not used when generating predictions. Its
hash is unchanged, as is the renderer that consumes it. Nothing in the eval path was
re-rendered.

**Decision: no control is rebuilt.** B_real and C are re-scored from their frozen batch-1
predictions, and no prompt, split or schema input moved between generation and re-score.

Predictions re-scored (batch-1, greedy, `max_new_tokens=256`, stop `<|im_end|>`, no repair):

| arm | shard | predictions file | sha256 |
|---|---|---|---|
| B_real | dev216 | `cluster/runs/preds/runB_dev217_breal_sel_b1.json` | `d9686d6b…` |
| B_real | ood876 | `cluster/runs/preds/runB_ood876_breal_sel_b1.json` | `6e985c39…` |
| C | dev216 | `cluster/runs/preds/runB_dev217_csel_b1.json` | `146ef7e3…` |
| C | ood876 | `cluster/runs/preds/runB_ood876_csel_b1.json` | `4a575e90…` |
| A (reference) | dev216 / ood876 | `runA_dev217_b1.json` / `runA_ood876_b1.json` | `80fdf5d6…` / `8e0d5792…` |

B_real is the `tok352421` checkpoint at step 425 (352,645 supervised tokens, adapter
`d9dca06e…`); its batch-1 file is a byte-identical copy of
`runB_real_cand425_dev217_breal_tok.json` (checked). C is the `tok346944` checkpoint at step
412 of the arm-C mix (352,376 supervised tokens).

## 2. Re-scored controls

Command shape (repeated per shard and per pair):

```bash
.venv-tools/bin/python cluster/eval_shards.py \
  --predictions cluster/runs/preds/<file>.json --baseline <control>.json --shards dev217|ood876 \
  --out-dir cluster/eval_reports/wave0/<name> --offline \
  --contamination '<shard>=clean' --split-manifest datasets/splits/schema_family_split.json
```

| arm | shard | EX / gold-executable | Wilson 95 % | EX/all | macro EX (databases) |
|---|---|---:|---|---:|---:|
| B_real | dev216 | **103/216 = 47.69 %** | 41.1–54.3 | 103/216 | 0.4478 (8) |
| C | dev216 | **102/216 = 47.22 %** | 40.7–53.9 | 102/216 | 0.4478 (8) |
| B_real | ood876 | **649/811 = 80.02 %** | 77.1–82.6 | 649/876 | 0.7832 (10) |
| C | ood876 | **655/811 = 80.76 %** | 77.9–83.3 | 655/876 | 0.7894 (10) |

Denominators: dev216 gold-executable 216/216 (0 unexecutable); ood876 gold-executable 811/876
(65 gold unexecutable, the frozen list). Predictions that executed: B_real 182/216 dev,
762/811 ood; C 182/216 dev, 773/811 ood. No prediction is missing on any shard.

These are the same numbers as the published `cluster/results/main_table.md` (B_real 103 and
649, C 102 and 655) — the re-score reproduces the table exactly at the aggregate level. The
per-id reports are in `cluster/eval_reports/wave0/{breal,c}_{dev216,ood876}/`.

### Paired comparisons (recomputed, same files)

| comparison | shard | Δ EX | 95 % paired CI | b / c | McNemar p | n |
|---|---|---:|---|---:|---:|---:|
| B_real − A | dev216 | **+7.41 pp** | [+0.93, +13.89] | 35 / 19 | 0.0402 | 216 |
| B_real − A | ood876 | **+9.25 pp** | [+6.41, +12.21] | 112 / 37 | 5.79e-10 | 811 |
| C − A | dev216 | **+6.94 pp** | [+0.93, +12.96] | 30 / 15 | 0.0357 | 216 |
| C − A | ood876 | **+9.99 pp** | [+7.15, +12.82] | 114 / 33 | 1.22e-11 | 811 |
| C − B_real | dev216 | **−0.46 pp** | [−6.02, +5.09] | 19 / 20 | 1.000 | 216 |
| C − B_real | ood876 | **+0.74 pp** | [−1.11, +2.59] | 32 / 26 | 0.512 | 811 |

Labels stay as in rule v2: dev-216 is the selection shard ("selected on this shard"),
OOD-876 is confirmation only. The C − B_real difference is inside the interval on both
shards: the synthetic-share result is unchanged by the evaluator, not strengthened.

### Per database (gold-executable denominator)

dev216 (8 families): B_real 4/23 california_schools, 11/28 card_games, 15/26
codebase_community, 5/19 debit_card_specializing, 9/27 financial, 20/30 student_club, 29/36
superhero, 10/27 toxicology. C: 4/23, 10/28, 14/26, 7/19, 8/27, 21/30, 28/36, 10/27.

ood876 (10 families): B_real 47/74 disney, 28/36 european_football_1, 65/89 law_episode,
46/68 menu, 151/189 movie_3, 119/134 movies_4, 24/31 music_tracker, 29/42 sales_in_weather,
35/39 social_media, 105/109 talkingdata. C: 54/74, 28/36, 66/89, 45/68, 152/189, 120/134,
24/31, 28/42, 35/39, 103/109.

The largest paired movements are disaggregated in the per-question ledgers
(`per_question_<shard>.jsonl` in each report directory), so any later claim about C vs B_real
can be checked id by id.

## 3. Base 14B in the serving mode — recorded from the registry, not re-run

Owner: `trainer-14b` (task t1). This Wave-0 item does **not** duplicate that run; it records
its state and pins the registry row so wave-3 has a defined matched control.

- registry row: `EXPERIMENTS.md → W1-14b`: model **Qwen3-14B** (was Qwen2.5-Coder-14B), data
  real-only 4,112 rows, H200 1, status **planned (new base)**; jobs 8961 / 9005 / 9006 on the
  old base are **cancelled**.
- serving mode required for the record (and already used by the old-base artifacts):
  batch 1, no padding, greedy, `max_new_tokens=256`, stop `<|im_end|>`, training renderer in
  serve mode, no repair; QLoRA 4-bit NF4 (double-quant, bf16 compute) because the transfer is
  trained in 4-bit.
- old-base artifacts on disk, kept for provenance **only**: `cluster/runs/predictions/
  run14B_base_dev217.clean.json` and `run14B_base_ood876.clean.json`, scored in
  `cluster/eval_reports/14b_base_dev216/` (97/216 = 44.91 %, macro 0.4242) and
  `cluster/eval_reports/14b_base_ood876/` (605/811 = 74.60 %, macro 0.6905; 65 gold
  unexecutable). These belong to the cancelled Qwen2.5-Coder-14B base and **must not be used
  as the matched control** for the new 14B transfer.
- historical 135/216 = 62.50 % (QLoRA 14B, old ledger) is a reference point only; it is not
  added to or subtracted from anything here.
- status for Wave 0: **no valid 14B base control exists yet**. The transfer arm stays
  ineligible under rule W2 §3.1 (matched real-only control of the same size) until
  trainer-14b's new-base serving-mode record exists. No 14B number is quoted as a control in
  this file.

## 4. Verdict and the rebuild trigger

- B_real and C are **re-scored and valid** on the current evaluator; nothing was rebuilt
  because nothing that shaped their predictions changed.
- The paired numbers reproduce the published table, so the historical comparisons keep their
  labels and no number is retracted.
- **Rebuild trigger (for the record):** if any of the pinned inputs in §1 changes — the split
  manifest, the eval registry, the serve renderer, the schema registry / chat template, the
  long-schema bucket or its policy — the affected control's predictions must be regenerated
  in batch-1 serving mode with the new hashes and re-scored, and this file superseded. A
  change to `schema_merged.json` alone also triggers a rebuild, because it changes the prompt
  text the model saw.

## 5. Artifacts

| artifact | sha256 (first 16) |
|---|---|
| `cluster/eval_reports/wave0/breal_dev216/report.json` | `69314460d8641aeb` |
| `cluster/eval_reports/wave0/c_dev216/report.json` | `fb6396c30494cbf6` |
| `cluster/eval_reports/wave0/breal_ood876/report.json` | `a54ccaaad2c75533` |
| `cluster/eval_reports/wave0/c_ood876/report.json` | `f02931a168e70553` |
| `cluster/eval_reports/wave0/paired_breal_vs_A_dev216/report.json` | `e08a6731892a4a18` |
| `cluster/eval_reports/wave0/paired_breal_vs_A_ood876/report.json` | `0cb3a81b614d5e2f` |
| `cluster/eval_reports/wave0/paired_c_vs_A_dev216/report.json` | `ee67ef23a6762bb1` |
| `cluster/eval_reports/wave0/paired_c_vs_A_ood876/report.json` | `a3c9f33bf34f33d4` |
| `cluster/eval_reports/wave0/paired_c_vs_breal_dev216/report.json` | `7658c2c9f52530f2` |
| `cluster/eval_reports/wave0/paired_c_vs_breal_ood876/report.json` | `835c89e8da100ad1` |

Each directory also holds `report.md` and `per_question_<shard>.jsonl`; every report carries
its prediction file, baseline, contamination status, cache and split-manifest hashes in its
`meta` block, so it can be replayed offline.

## 6. Caveats

- C's *trained* corpus is the remote `arm_c.jsonl` (`2797a2cf…`), which differs byte-wise from
  the local rebuild `datasets/mixes/arm_c.jsonl` (`1b6ff9cd…`). The exclusion scan in
  `datasets/internal_new/manifest.json` covers the local rebuild; the trained remote file was
  additionally grepped for all 168 internal_new db_ids on the cluster: zero exact `db_id`
  matches (the only hit was the English word "architecture" inside question text, 4 lines in
  `arm_c.jsonl` / 8 in `train_main.jsonl`, and the exact pattern `"db_id": "architecture"`
  appears zero times).
- The 14B base artifacts are old-base artifacts (see §3). Quoting them next to the old-base
  transfer is legitimate history; quoting them as the new transfer's control is not.
- Offline replay uses the digest cache; if the underlying PostgreSQL data drifts, the cache
  still reproduces the frozen execution, which is what comparability requires. Live
  re-execution is the job of a new shard freeze, not of a control re-score.

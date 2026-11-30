# Реестр экспериментов

Правило: одна строка на прогон. Статусы: `planned`, `running`, `measured`, `invalid`.
Обязательные поля: experiment_id, commit, data hash, model revision, job ID, GPU, статус, каталог.

| id | commit | data hash | model | job | GPU | статус | каталог |
|---|---|---|---|---|---|---|---|
| B_real | 38aadfa | 60f3a104 (train_main), real-only 4 112 | 7B instruct | 4925 | H200 1 | measured | `cluster/runs/runB_real.json` |
| B_mixed | 38aadfa | 60f3a104 | 7B instruct | 4914/4915 preds | H200 | measured | `cluster/runs/runB_mixed7b.json` |
| C | 38aadfa | 2797a2cf (arm_c) | 7B instruct | 4938 | H200 1 | measured | `cluster/runs/runC_mix_old.json` |
| W1-14b-ref | 38aadfa | real-only 4 112 | Qwen2.5-Coder-14B-Instruct | 9025/9026 | gpu14 | measured (reference) | `cluster/runs/run14B_qwen25coder_*` |
| W1-14b-qwen3 | — | real-only 4 112 | **Qwen/Qwen3-14B** | 9054/9055 | 1 GPU | running | `cluster/runs/run14B_qwen3_*` |
| W2-sweep | — | real-only 4 112 | 7B instruct | — | H200 ≤4 | planned | `cluster/runs/sweep_*` |
| W2-sweep | 38aadfa | real-only 4 112 | 7B instruct | 8953/8955/8956 + 8981/8989/9007 | gpu13/gpu14 | measured | `cluster/runs/sweep_report.md` |
| W2-sweep-d | — | real-only 4 112 | 7B instruct | 9024 (preempted, cancelled) | gpu14 | not_run (probe ready) | `~/runs/arms/cands_sweep_d/tok87373` |
| W2-sweep-e | — | real-only 4 112 | 7B instruct | 9027 (cancelled PENDING) | — | not_run | — |
| W3-slice | — | external diagnostics | — | — | — | running | `datasets/join3_slice/` |
| W4-D-synth | — | training schemas | local qwen3.8 | — | — | running | `datasets/join3_synth/` |
| N1-sources | 38aadfa | 949 rows / 30,698 tok | — | — | — | measured | `datasets/week2/` |
| N1-statbot | 38aadfa | 122 staged (15,160 tok) | — | — | — | blocked (no PG dump) | `datasets/week2/statbot/` |
| N2-internal-dev | 38aadfa | fam 0aa502d4 / q 9d46e147 / manifest 3a598caf (internal_new v1, frozen 2026-11-30) | — (evaluation set) | — | — | measured (frozen) | `datasets/internal_new/` |
| N2-selection-rule | 38aadfa | rule sha256 9ecc784d / families 0aa502d4 / questions 9d46e147 | — (contract) | — | — | frozen before first run (v4 W2) | `cluster/runs/selection_rule_w2.md` |
| W0-controls | 38aadfa | dev 216 / ood 811 (gold-executable) | 7B instruct B_real / C | replay-only | — | measured | `cluster/results/wave0_controls.md` |
| N3-fullft-smoke | — | real-only 4 112 (60f3a104) | 7B instruct | 9044 (fp32 + 8-bit 5e-6) / 9050 (8-bit 1e-5); 9056 (2-GPU) still queued | H200 1 measured (2 GPUs never obtained) | measured (1 GPU) | `cluster/runs/fullft_7b_smoke.json`, `cluster/runs/fullft_7b_smoke.md` |

## Ограничения

- Не прерывать job 8961 (14B).
- PENDING не означает выделенную карту: проверять `squeue` и фактический `nvidia-smi`.
- Все новые данные проходят протокол приёмки §3 плана: split по семейству, дедупликация, провенанс,
  исполнение на целевом PostgreSQL, двойное сравнение для сложных пар.
- Данные считаются дошедшими до градиентов только при ненулевой экспозиции; в отчёте — сколько
  строк реально увидено и сколько supervised-токенов после усечения и масок.

## Week-2 registry additions (2 December 2026 freeze, English)

Every hash below is on disk and re-checkable; the rule and the family set were frozen before
any wave-1 arm produced a number on the new families.

| item | path | sha256 | status |
|---|---|---|---|
| selection rule W2 v4 | `cluster/runs/selection_rule_w2.md` | `9ecc784d2b5d1c0e29a404f1888bf04a72d23856d634efb2dd7ca2fbd76130de` | frozen (prospective from the next arm) |
| rule registry | `cluster/runs/selection_rule_w2.json` | records rule, family list, questions, manifest, slice hashes + thresholds | frozen |
| internal_new families (168) | `datasets/internal_new/families.json` | `0aa502d40b564d8125e4afecf98e51b0e05c4837ea49bcdb0a09a1457922860a` | frozen |
| internal_new questions (350) | `datasets/internal_new/questions.jsonl` | `9d46e147f413e88c17046bdbeae2351f0c71b5d52ad43b120286c8a5d7a323f8` | frozen |
| internal_new manifest | `datasets/internal_new/manifest.json` | `3a598caf2c348ce57ca959ff130c770345dc7902820995e9031db511e2e26eb9` | frozen |
| hard component (join3 slice) | `datasets/join3_slice/slice.jsonl` | `34efdc51c9d260e23318f7e2e0ce66da403ee7b507fd7b84419c9eccd137bd52` | registered inside internal_new: 227 of 229 rows kept |
| exclusion verifier | `datasets/internal_new/verify_no_leak.py` | 14/14 checks pass; 17/17 arm files clean | green |
| Wave-0 controls | `cluster/results/wave0_controls.md` | B_real 103/216 + 649/811; C 102/216 + 655/811, replayed offline | measured |

Constraints that travel with these rows:

- No new training arm (including retrained controls) may include an internal_new family, its
  lineage fingerprints or its questions; `verify_no_leak.py` must stay green for every arm
  corpus before training starts.
- The 1 pp ordinary-validation gate, the flat-curve/largest-exposure clause and the
  comparison contract in the rule may change only before the first wave-1 arm is measured;
  after that they are fixed.
- The base-14B control does not exist yet: registry row W1-14b is `planned (new base)` after
  the old-base jobs 8961/9005/9006 were cancelled. 14B transfer arms stay ineligible until
  that serving-mode control is recorded.

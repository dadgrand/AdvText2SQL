# Реестр экспериментов

Правило: одна строка на прогон. Статусы: `planned`, `running`, `measured`, `invalid`.
Обязательные поля: experiment_id, commit, data hash, model revision, job ID, GPU, статус, каталог.

| id | commit | data hash | model | job | GPU | статус | каталог |
|---|---|---|---|---|---|---|---|
| B_real | 38aadfa | 60f3a104 (train_main), real-only 4 112 | 7B instruct | 4925 | H200 1 | measured | `cluster/runs/runB_real.json` |
| B_mixed | 38aadfa | 60f3a104 | 7B instruct | 4914/4915 preds | H200 | measured | `cluster/runs/runB_mixed7b.json` |
| C | 38aadfa | 2797a2cf (arm_c) | 7B instruct | 4938 | H200 1 | measured | `cluster/runs/runC_mix_old.json` |
| W1-14b | — | real-only 4 112 | **Qwen3-14B** (was Qwen2.5-Coder-14B) | cancelled 8961/9005/9006 (old base) | H200 1 | planned (new base) | `cluster/runs/run14B_*` |
| W2-sweep | — | real-only 4 112 | 7B instruct | — | H200 ≤4 | planned | `cluster/runs/sweep_*` |
| W2-sweep | 38aadfa | real-only 4 112 | 7B instruct | 8953/8955/8956 + 8981/8989/9007 | gpu13/gpu14 | measured | `cluster/runs/sweep_report.md` |
| W2-sweep-d | — | real-only 4 112 | 7B instruct | 9024 (preempted, cancelled) | gpu14 | not_run (probe ready) | `~/runs/arms/cands_sweep_d/tok87373` |
| W2-sweep-e | — | real-only 4 112 | 7B instruct | 9027 (cancelled PENDING) | — | not_run | — |
| W3-slice | — | external diagnostics | — | — | — | running | `datasets/join3_slice/` |
| W4-D-synth | — | training schemas | local qwen3.8 | — | — | running | `datasets/join3_synth/` |
| N1-sources | 38aadfa | 949 rows / 30,698 tok | — | — | — | measured | `datasets/week2/` |
| N1-statbot | 38aadfa | 122 staged (15,160 tok) | — | — | — | blocked (no PG dump) | `datasets/week2/statbot/` |
| N2-internal-dev | — | new families | — | — | — | planned | `datasets/internal_new/` |
| N3-fullft-smoke | — | real-only 4 112 | 7B instruct | 9044 (1 GPU) / 9036 (2 GPU pending) | gpu14 | measured (1 GPU) | `~/lora_fullrun/ws1_fp32_9044.json` |

## Ограничения

- Не прерывать job 8961 (14B).
- PENDING не означает выделенную карту: проверять `squeue` и фактический `nvidia-smi`.
- Все новые данные проходят протокол приёмки §3 плана: split по семейству, дедупликация, провенанс,
  исполнение на целевом PostgreSQL, двойное сравнение для сложных пар.
- Данные считаются дошедшими до градиентов только при ненулевой экспозиции; в отчёте — сколько
  строк реально увидено и сколько supervised-токенов после усечения и масок.

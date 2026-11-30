# 14B transfer arm — adapter minus its own base

Rule: `cluster/runs/selection_rule.md` v2, sha256 `5cb3aa8717ba…`. Serving: batch 1, no padding, greedy, 256 new tokens, stop `<|im_end|>`, training renderer, no repair. Precision: QLoRA 4-bit NF4 for **both** arms.

Extraction (identical for both arms): Markdown code fences are removed from the decoded assistant turn before execution — the BIRD pre-processing of `repo/dev_tools/fixed_eval.py:_strip_fences_and_comments`. The SQL text is untouched (no comment stripping, no repair, no schema linking). The untrained base answers in a fenced block, so **verbatim** scoring gives it 0/216 (`cluster/eval_reports/14b_base_dev216_verbatim`); the raw turns stay on disk as `*.json` next to the scored `*.clean.json`.

| arm | dev-216 (selected on this shard) | OOD-876 (confirmation) |
|---|---:|---:|
| 14B base control | 97/216 = 44.91 % | 605/811 = 74.60 % |
| 14B + QLoRA (`tok174144`) | 123/216 = 56.94 % | 626/811 = 77.19 % |

| shard | Δ (pp) | 95 % paired bootstrap CI | b / c | exact McNemar p | n paired |
|---|---:|---|---:|---:|---:|
| dev-216 | +12.04 | [+6.02, +18.52] | 39 / 13 | 4.10e-04 | 216 |
| OOD-876 | +2.59 | [+0.00, +5.18] | 69 / 48 | 6.40e-02 | 811 |

## Selection curve (dev-216, cumulative supervised tokens)

| token point | checkpoint | step | supervised tokens at save | dev-216 |
|---:|---|---:|---:|---|
| 87373 | tok87373 | 105 | 87561 | 118/216 = 54.63 % |
| 174144 | tok174144 | 210 | 174146 | 123/216 = 56.94 % ← selected |
| 260983 | tok260983 | 315 | 261680 | 113/216 = 52.31 % |
| 346944 | tok346944 | 418 | 346974 | 116/216 = 53.70 % |
| 352421 | tok352421 | 425 | 352645 | 117/216 = 54.17 % |

Budget: 352645 supervised tokens against the 352,421 target (+0.06 %), 425 steps, 1.6537 passes over 4112 real rows.

GPU: 3.544 h in the GPU jobs (training 0.759 h, generation 2.784 h), peak VRAM 10.7 GB (training 27.6 GB) on NVIDIA H200 NVL.

## Acceptance self-checks

| check | status | evidence |
|---|---|---|
| same serving mode for both arms (batch 1, no padding, greedy, same stop) | **passed** | `{"base": {"batch_size": 1, "padding": "none", "truncation": false}, "adapter": {"batch_size": 1, "padding": "none", "truncation": false}}` |
| same precision for both arms (QLoRA 4-bit NF4, double quant, bf16 compute) | **passed** | `{"base": {"serving": "QLoRA 4-bit NF4 (same as training)", "load_in_4bit": true, "bnb_4bit_quant_type": "nf4", "bnb_4bit_use_double_quant": true, "bnb_4bit_compute_dtype": "bfloat1` |
| supervised-token budget within 2 % of 352,421 | **passed** | `{"target": 352421, "actual": 352645, "delta": 0.000636}` |
| dev-216 denominator is 216 and the pair is scored on it | **passed** | `{"n_paired": 216, "gold_executable": 216}` |
| OOD-876 pair is scored on the executable-gold denominator (811 of 876) | **passed** | `{"n_paired": 811, "denominators": {"shard_size": 876, "predictions_present": 876, "predictions_missing": 0, "gold_executed": 811, "gold_unexecutable": 65, "ex_denominator": 811, "p` |
| the selected checkpoint is the argmax of the dev-216 curve (rule v2 §5) | **passed** | `{"selected": "tok174144", "curve": {"tok87373": 54.629629629629626, "tok174144": 56.94444444444444, "tok260983": 52.31481481481482, "tok346944": 53.7037037037037, "tok352421": 54.1` |
| PG-hard stayed closed (not scored, not inspected) | **passed** | `{"reports": "no pghard report was produced for this arm"}` |

## Verdict

14B adapter − own base on OOD-876: +2.59 pp (95 % paired CI +0.00 … +5.18, exact McNemar p = 6.40e-02, n = 811); SMALLER than the 7B real-only LoRA delta of +9.25 pp — transfer is not claimed.

The historical 14B references (135/216 = 62.50 % on dev-216, 88/120 = 73.33 % on a 120-question OOD subset) are **not** comparable to these numbers — different decoding budget (512 tokens), different prompt builder, no drift policy — and are never added to or subtracted from them.

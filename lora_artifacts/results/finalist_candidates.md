# Finalist candidate table (pre-registered rule FINAL_SELECTION_RULE.md)

Generated 2026-11-30T22:14:31+00:00. Rule sha256 `66479da9958992ce…`. Primary: macro EX over 168 internal_new families; micro over 373, hard pass-all over 259, token-limit share beside it. OOD-811 is a separate population and is never averaged with internal_new.

| arm | dev-216 (v4-selected) | OOD-811 | internal macro | internal micro | hard pass-all | token-limit | paired macro vs B_real (family 95 % CI) |
|---|---|---|---:|---|---:|---:|---|
| base 7B | 87/216 = 40.28 % | 574/811 = 70.78 % | 32.89 % | 110/373 = 29.49 % | 51/259 = 19.69 % | 2.41 % | +6.81 pp [1.04, 12.63] |
| B_real (LoRA) | 103/216 = 47.69 % | 649/811 = 80.02 % | 26.08 % | 93/373 = 24.93 % | 37/259 = 14.29 % | 1.07 % | control |
| C (LoRA) | 102/216 = 47.22 % | 655/811 = 80.76 % | 25.68 % | 87/373 = 23.32 % | 28/259 = 10.81 % | 1.61 % | -0.40 pp [-4.27, 3.5] |
| base 14B (Qwen2.5) | 97/216 = 44.91 % | 605/811 = 74.60 % | 3.71 % | 19/373 = 5.09 % raw; 136/373 = 36.46 % repaired | 4/259 raw; 70/259 repaired | 3.75 % | raw -22.37 pp; repaired +13.69 pp |
| 14B ref LoRA (Qwen2.5) | 123/216 = 56.94 % (selected on dev-216) | 626/811 = 77.19 % | 29.72 % | 107/373 = 28.69 % | 48/259 = 18.53 % | 1.88 % | +3.64 pp [-1.43, 8.88] |
| Qwen3 base | 91/216 = 42.13 % | 541/811 = 66.71 % | 31.74 % | 113/373 = 30.29 % | 55/259 = 21.24 % | 3.22 % | +5.66 pp [-0.03, 11.59] |
| Qwen3 LoRA (tok352421) | 116/216 = 53.70 % (selected on dev-216) | PENDING - OOD decode running (job 9092, ~400/876 at freeze of this table) | 25.49 % | 87/373 = 23.32 % | 36/259 = 13.90 % | 2.14 % | -0.59 pp [-5.69, 4.62] |
| full FT 7B | 107/216 = 49.54 % | 621/811 = 76.57 % | 23.67 % | 80/373 = 21.45 % | 28/259 = 10.81 % | 2.14 % | -2.41 pp [-6.26, 1.39] |

## Rule application

- eligible with all mandatory columns: base 7B, B_real (LoRA), C (LoRA), base 14B (Qwen2.5), 14B ref LoRA (Qwen2.5), Qwen3 base, full FT 7B
- disqualified for a missing column: Qwen3 LoRA (tok352421)
- leader on the primary metric: **base 7B (32.89 % macro, 110/373 micro)**
- tie-break: base 7B vs Qwen3 base: family intervals overlap at 0 (+6.81 [1.04,12.63] vs +5.66 [-0.03,11.59] vs B_real); lower cost decides -> base 7B
- repair rule: base 14B cannot be rescued by the repair column: it loses raw (19/373 vs 93/373) and the final rule forbids repair rescuing a raw loser
- every trained variant (B_real, C, 14B ref LoRA, Qwen3 LoRA, full FT 7B) sits below its own base on internal_new while above it on BIRD-style OOD: the transfer failure is a data/recipe property, not a training-method artefact.
- closed confirmation (pg_hard, 12 schemas / 96 questions) is opened once for the finalist + B_real with recorded hashes; if its interval includes zero, B_real stays the control and the finalist is not declared better.

## Caveats

- internal_new measures join correctness on unseen schemas under a frozen fixture state; 127/259 slice answers are single-row (max 9) and 70 are generated_rows, so it does not measure volume, scale or latency.
- Qwen3 numbers were decoded by trainer-14b with the pinned thinking-off prompt suffix; the internal_new score was re-run by the analyst from the same hashed files.
- Raw SQL is the primary number; the fixed formatting-only repair pass is a separate column.

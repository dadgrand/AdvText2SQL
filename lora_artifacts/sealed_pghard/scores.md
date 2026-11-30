# Sealed pg_hard closed confirmation — scored table

Sealed manifest `cluster/runs/sealed_pghard_manifest.json` sha `28152c479bafb1c6…` (written before decoding). Decode record `cluster/runs/sealed_pghard_decodes.json`.

## Control identity (must be read before the deltas)

- file `cluster/preds/pghard_B.json` sha `f1812887e5764b3e1268a42c88d3089d2c32cdd7b4479152cd8fa6012cba7bbe`
- decoded from adapter `/home/dadgrand/runs/arms/cands/step200` (sha `d9dca06edeeda3d4…`)
- **flag:** NOT the B_real adapter named by FINAL_SELECTION_RULE (cands_b_real/tok352421). A finalist-vs-control interval against this file measures the finalist against the old B arm. Captain ruling pending: accept the sealed B arm or authorise a fresh B_real decode as a separately labelled arm.

## Macro / micro EX over 12 schemas (96 questions)

| arm | raw EX | raw macro | repaired EX | repaired macro |
|---|---:|---:|---:|---:|
| base 7B (finalist) | 30/96 = 31.25 % | 31.25 % | 30/96 = 31.25 % | 31.25 % |
| Qwen3-14B base (secondary) | 39/96 = 40.62 % | 40.62 % | 39/96 = 40.62 % | 40.62 % |
| control as named by the task (old B arm, step200) | 16/96 = 16.67 % | 16.67 % | 16/96 = 16.67 % | 16.67 % |

## Paired deltas (schema unit is the rule's unit here)

| pair | macro Δ | schema 95 % CI | LOO schema range | question Δ | question 95 % CI | b/c | McNemar p |
|---|---:|---|---:|---:|---|---:|---:|---:|
| base_7b_vs_control | +14.58 pp | [7.29, 22.92] | [12.5, 15.91] | +14.58 pp | [6.25, 22.92] | 16/2 | 1.31e-03 |
| qwen3_14b_base_vs_control | +23.96 pp | [10.42, 38.54] | [19.32, 26.14] | +23.96 pp | [12.5, 35.42] | 29/6 | 1.17e-04 |

## Per-schema EX (raw)

| schema | base 7B (finalist) | Qwen3-14B base (secondary) | control as named by the task (old B arm, step200) |
|---|---|---|---|
| pghard_airline | 3/8 | 4/8 | 3/8 |
| pghard_banking | 3/8 | 5/8 | 0/8 |
| pghard_education | 5/8 | 2/8 | 2/8 |
| pghard_energy | 3/8 | 2/8 | 2/8 |
| pghard_healthcare | 2/8 | 3/8 | 1/8 |
| pghard_logistics | 2/8 | 5/8 | 2/8 |
| pghard_manufacturing | 2/8 | 1/8 | 1/8 |
| pghard_marketplace | 3/8 | 6/8 | 0/8 |
| pghard_retail_orders | 0/8 | 2/8 | 0/8 |
| pghard_ride_hailing | 1/8 | 4/8 | 0/8 |
| pghard_streaming | 2/8 | 2/8 | 2/8 |
| pghard_telecom | 4/8 | 3/8 | 3/8 |

## Reading

- Schema unit is primary for this closed set: 12 schemas, 8 questions each, so the schema bootstrap is the interval to quote for macro EX.
- The repair pass changed no score on this series (semicolon-only differences); the raw and repaired columns are identical for every arm.
- If a paired interval includes zero, B_real stays the control and the finalist is not declared better; here both intervals exclude zero against the *old B arm* control, so the control-identity ruling decides what the claim applies to.
- **Consequence:** base 7B (finalist) beats the sealed old-B control (+14.58 pp, schema CI [7.29, 22.92]); Qwen3-14B base (secondary, not the finalist) is stronger on this hard-structure closed set (40.62 % vs 31.25 %). The rule names the finalist before the closed set opens, so this is a finding for the next pre-registration, not a switch.


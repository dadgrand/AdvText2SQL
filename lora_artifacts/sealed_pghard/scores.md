# Sealed pg_hard closed confirmation — scored table

Sealed manifest `cluster/runs/sealed_pghard_manifest.json` sha `28152c479bafb1c6…` (written before decoding). Decode record `cluster/runs/sealed_pghard_decodes.json`.

## Control identity (must be read before the deltas)

- file `cluster/runs/sealed_pghard/preds/B_real_control_pghard.json` sha `9ce77aa20ed097e87339a78c2ae6d2cc6e0ed99191b36eb191f1a678735689fd`
- decoded from adapter `/home/dadgrand/runs/arms/cands_b_real/tok352421` (sha `27f2d5a04a6d3e67…`)
- status: control (captain ruling option b, fresh decode; adapter matches runB_real.json)
- reference row: `cluster/preds/pghard_B.json` (sha `f1812887e5764b3e…`) from adapter `/home/dadgrand/runs/arms/cands/step200` — reference only, never the control (old t14 B arm)
- manifest amendment `cluster/runs/sealed_pghard_manifest_amendment.json` sha `72f2db3f7484dd16…` (append-only)

## Macro / micro EX over 12 schemas (96 questions)

| arm | raw EX | raw macro | repaired EX | repaired macro |
|---|---:|---:|---:|---:|
| base 7B (finalist) | 30/96 = 31.25 % | 31.25 % | 30/96 = 31.25 % | 31.25 % |
| Qwen3-14B base (secondary) | 39/96 = 40.62 % | 40.62 % | 39/96 = 40.62 % | 40.62 % |
| B_real_control (control) | 10/96 = 10.42 % | 10.42 % | 10/96 = 10.42 % | 10.42 % |
| B@step200_reference (not the control) | 16/96 = 16.67 % | 16.67 % | 16/96 = 16.67 % | 16.67 % |

## Paired deltas (schema unit is the rule's unit here)

| pair | macro Δ | schema 95 % CI | LOO schema range | question Δ | question 95 % CI | b/c | McNemar p |
|---|---:|---|---:|---:|---|---:|---:|---:|
| base7b_vs_breal | +20.83 pp | [11.46, 31.25] | [17.05, 22.73] | +20.83 pp | [12.5, 29.17] | 21/1 | 1.10e-05 |
| qwen3_vs_breal | +30.21 pp | [19.79, 41.67] | [27.27, 32.95] | +30.21 pp | [19.79, 40.62] | 33/4 | 1.08e-06 |
| base7b_vs_reference | +14.58 pp | [7.29, 22.92] | [12.5, 15.91] | +14.58 pp | [6.25, 22.92] | 16/2 | 1.31e-03 |

## Per-schema EX (raw)

| schema | base 7B (finalist) | Qwen3-14B base (secondary) | B_real_control (control) | B@step200_reference (not the control) |
|---|---|---|---|---|
| pghard_airline | 3/8 | 4/8 | 3/8 | 3/8 |
| pghard_banking | 3/8 | 5/8 | 0/8 | 0/8 |
| pghard_education | 5/8 | 2/8 | 0/8 | 2/8 |
| pghard_energy | 3/8 | 2/8 | 2/8 | 2/8 |
| pghard_healthcare | 2/8 | 3/8 | 1/8 | 1/8 |
| pghard_logistics | 2/8 | 5/8 | 1/8 | 2/8 |
| pghard_manufacturing | 2/8 | 1/8 | 0/8 | 1/8 |
| pghard_marketplace | 3/8 | 6/8 | 1/8 | 0/8 |
| pghard_retail_orders | 0/8 | 2/8 | 0/8 | 0/8 |
| pghard_ride_hailing | 1/8 | 4/8 | 0/8 | 0/8 |
| pghard_streaming | 2/8 | 2/8 | 1/8 | 2/8 |
| pghard_telecom | 4/8 | 3/8 | 1/8 | 3/8 |

## Closed-confirmation sentences (publish in this shape)

1. **Finalist (base 7B) vs B_real_control:** +20.83 pp macro over 12 schemas, schema-level 95 % CI [11.46, 31.25]; interval excludes zero: the arm is declared better than the B_real control under the rule.
2. **Secondary (Qwen3-14B base) vs B_real_control:** +30.21 pp macro, schema-level 95 % CI [19.79, 41.67]; same contract — interval excludes zero: the arm is declared better than the B_real control under the rule.
3. **Reference (not the control):** finalist vs B@step200_reference +14.58 pp macro, schema CI [7.29, 22.92] — context only; this file is the old t14 B arm and can never be the control.

## Closed-set inversion (recorded, not smoothed over)

- on the closed set the secondary (Qwen3-14B base) scores 40.62 % macro over 12 schemas against the finalist's 31.25 %; had the family been ranked on closed data by point estimate, Qwen3 base would have led. The 12-schema interval of that difference includes zero ([-4.17, 21.88]), so this is a directional inversion supported by the per-schema pattern, not an interval-backed superiority. The pre-registration prevents a post-hoc switch, so base 7B stays the finalist for this cycle.
- closed delta secondary − finalist: +9.38 pp macro, schema CI [-4.17, 21.88].
- per-schema evidence: {"marketplace": "6/8 vs 3/8", "logistics": "5/8 vs 2/8", "ride_hailing": "4/8 vs 1/8", "banking": "5/8 vs 3/8", "education": "2/8 vs 5/8 (finalist ahead)"}
- **next cycle:** rank base models on internal_new AND a closed set before naming a finalist; a rule that prevents cherry-picking must not also hide an inversion.

## Reading

- Schema unit is primary for this closed set: 12 schemas, 8 questions each, so the schema bootstrap is the interval to quote for macro EX.
- The repair pass changed no score on this series (semicolon-only differences); the raw and repaired columns are identical for every arm.
- Interval rule, applied: finalist vs B_real_control excludes zero (+20.83 pp, [11.46, 31.25]) → the finalist is declared better than the B_real control; secondary vs B_real_control also excludes zero (+30.21 pp, [19.79, 41.67]). The old-B row is reference only.
- **Closed-set inversion:** Qwen3-14B base (secondary) leads the finalist by +9.38 pp macro (40.62 % vs 31.25 %), but that 12-schema interval includes zero ([-4.17, 21.88]); the per-schema pattern (marketplace 6/8 vs 3/8, logistics 5/8 vs 2/8, ride_hailing 4/8 vs 1/8, banking 5/8 vs 3/8; finalist ahead on education 5/8 vs 2/8) makes it a directional inversion, not interval-backed superiority. Base 7B stays the finalist for this cycle; next cycle must rank base models on internal_new AND a closed set before naming a finalist.


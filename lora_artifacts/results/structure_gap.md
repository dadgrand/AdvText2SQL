# Structure gap on internal_new: does the ZeroLink thesis have a target?

No GPU, no training: this scores the internal_new predictions that already exist for the base 7B and for B_real, subset by the structure of the GOLD SQL.

- Slice: 373 questions in 168 families (`datasets/internal_new/questions.jsonl`), all gold-executable.
- Overall: base **110/373** (29.49 %), B_real **93/373** (24.93 %), Δ -4.56 pp, family-clustered CI [-8.47, -0.79].
- Uncertainty: family-level bootstrap (10,000 draws, seed 0) — the slice has 91 families with a single question, so a per-question binomial interval would flatter the result.

## Per-structure subsets

| subset | questions | families | base correct | B_real correct | Δ micro (pp) | family CI, micro (pp) | Δ macro (pp) | family CI, macro (pp) | b/c | McNemar p | MDE at this n (pp) |
|---|---:|---:|---:|---:|---:|---|---:|---|---:|---:|---:|
| window | 52 | 44 | 8/52 | 5/52 | -5.77 | [-17.31, 4.08] | -4.92 | [-15.15, 4.17] | 5/2 | 0.453 | 14.3 |
| group_by | 226 | 103 | 45/226 | 29/226 | -7.08 | [-11.76, -2.3] | -6.60 | [-12.53, -1.04] | 24/8 | 0.007 | 7.0 |
| joins_3plus | 259 | 116 | 51/259 | 37/259 | -5.41 | [-9.57, -1.18] | -6.78 | [-13.27, -0.45] | 27/13 | 0.038 | 6.8 |
| subquery | 41 | 31 | 12/41 | 8/41 | -9.76 | [-21.95, 0.0] | -10.75 | [-25.81, 2.15] | 5/1 | 0.219 | 16.7 |
| having | 20 | 16 | 6/20 | 3/20 | -15.00 | [-30.43, 0.0] | -14.58 | [-33.33, 0.0] | 3/0 | 0.250 | 24.3 |
| set_ops | 3 | 3 | 0/3 | 0/3 | +0.00 | [0.0, 0.0] | +0.00 | [0.0, 0.0] | 0/0 | 1.000 | 0.0 |
| cte | 114 | 56 | 13/114 | 6/114 | -6.14 | [-11.43, -1.79] | -5.80 | [-11.16, -1.49] | 9/2 | 0.065 | 8.2 |
| distinct_on | 0 | 0 | — | — | — | — | — | — | — |
| filter_clause | 0 | 0 | — | — | — | — | — | — | — |
| lateral | 0 | 0 | — | — | — | — | — | — | — |
| correlated_subquery | 6 | 6 | 0/6 | 0/6 | +0.00 | [0.0, 0.0] | +0.00 | [0.0, 0.0] | 0/0 | 1.000 | 0.0 |
| jsonb | 0 | 0 | — | — | — | — | — | — | — |

## Dominant mismatch classes per subset (wrong answers only)

| subset | base 7B | B_real |
|---|---|---|
| window | schema 22, grain/fan-out 11, dialect 7 | schema 27, grain/fan-out 10, aggregate 4 |
| group_by | schema 70, grain/fan-out 42, dialect 32 | schema 85, grain/fan-out 53, predicate/date 23 |
| joins_3plus | schema 94, grain/fan-out 39, dialect 30 | schema 100, grain/fan-out 48, dialect 22 |
| subquery | schema 12, grain/fan-out 10, dialect 3 | grain/fan-out 11, schema 10, predicate/date 5 |
| having | grain/fan-out 7, schema 4, predicate/date 2 | grain/fan-out 6, schema 6, predicate/date 2 |
| set_ops | aggregate 1, grain/fan-out 1, schema 1 | grain/fan-out 2, dialect 1 |
| cte | schema 43, grain/fan-out 23, dialect 18 | schema 51, grain/fan-out 30, dialect 13 |
| correlated_subquery | dialect 2, grain/fan-out 2, schema 2 | grain/fan-out 3, schema 2, predicate/date 1 |

`b/c` are the discordant pairs: b = base right and B_real wrong, c = base wrong and B_real right. A negative Δ means B_real is worse than the base.

## What the mistakes are made of (window subset)

- base Qwen2.5-Coder-7B-Instruct: schema 22, grain/fan-out 11, dialect 7, aggregate 2, join 2
- B_real (real-only LoRA, seed 42): schema 27, grain/fan-out 10, aggregate 4, dialect 3, join 3

## Coverage of the targeted structures

internal_new has **52 window questions of 373**, **0 JSON** and **0 ROLLUP/CUBE/GROUPING SETS**. Window behaviour is testable on this slice; JSON and ROLLUP are not testable anywhere in the repository.

## How big a test would a decision need?

With the observed family design effect (1.00) and window discordance, a paired test at 5 % two-sided and 80 % power needs:

| effect to detect | questions needed |
|---|---:|
| +5 pp | 423 |
| +10 pp | 106 |
| +15 pp | 47 |

At the current 52 window questions the minimum detectable effect is **14.3 pp** — anything smaller is invisible, which is exactly the size of the differences this project has been arguing about.

## Verdict

**NO-GO for E3.** On the 52 window questions the base scores 8/52 and B_real 5/52: the two are indistinguishable (Δ -5.77 pp, family-clustered CI [-17.31, 4.08], exact McNemar p=0.4531), with the point estimate slightly BELOW the base — so there is no window gap for a PG-operations arm to close, and no ZeroLink training would be attributable on this shard. The interval also excludes a gain of +10 pp at this n, and JSON/ROLLUP have zero questions anywhere. A decision-grade test would need ~106 window questions for a +10 pp effect (or a new slice that actually contains JSON and ROLLUP). Context: over the whole slice B_real is -4.56 pp versus the base (CI [-8.47, -0.79]), i.e. the real-only LoRA does not gain on new-schema structure questions at all.

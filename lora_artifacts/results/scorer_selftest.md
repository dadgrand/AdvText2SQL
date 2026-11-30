# internal_new scorer self-test

Run 2026-11-30T19:14:18+00:00 on 350 frozen questions / 168 families.

Two known inputs: a **perfect** set (prediction = gold SQL, must score 100 %) and a
**deliberately corrupted** set (deterministic corruptions cycling through projection,
aggregation, LIMIT, ORDER BY, literal, syntax and duplication defects). The
classifier is also unit-tested with one synthetic result pair per mismatch class.

| check | result | evidence |
|---|---|---|
| perfect set scores 100 % micro | PASS | 350/350 |
| perfect set scores 100 % macro | PASS | 100.0 % |
| macro and micro emit denominators | PASS | both denominators named |
| corrupted set scores below perfect | PASS | micro 29.1429 % vs 100.0 % |
| corrupted ledger has mismatch classes | PASS | {"schema": 20, "grain/fan-out": 120, "join": 45, "predicate/date": 14, "aggregate": 16, "tie policy": 3, "dialect": 30} |
| ledger records gold and prediction digests | PASS | gold/prediction digests present |
| paired family interval excludes zero on corrupted vs perfect | PASS | macro Δ -0.669329 CI [-0.730201, -0.607696] |
| all eight mismatch classes fire in the classifier unit test | PASS | 8/8 |
| report matches the published JSON schema shape | PASS | no problems |
| primary uncertainty unit is the family | PASS | unit=family |

**10/10 checks passed.**

## Scores

| set | micro EX | macro EX | macro CI (family) | gold excluded | hard pass-all |
|---|---:|---:|---|---:|---|
| perfect | 350/350 = 100.0 % | 100.0 % | [1.0, 1.0] | 0 | 236/236 |
| corrupted | 102/350 = 29.1429 % | 33.0671 % | [0.269799, 0.392304] | 0 | 63/236 |

## Mismatch classes

| class | corrupted-set count |
|---|---:|
| schema | 20 |
| grain/fan-out | 120 |
| join | 45 |
| predicate/date | 14 |
| aggregate | 16 |
| tie policy | 3 |
| json | 0 |
| dialect | 30 |
| other | 0 |

## Classifier unit test

| expected | got | pass | detail |
|---|---|---|---|
| schema | schema | PASS | gold 2 columns vs prediction 3 |
| dialect | dialect | PASS | syntax error at or near SELEC |
| aggregate | aggregate | PASS | numeric distribution differs in columns [0] |
| grain/fan-out | grain/fan-out | PASS | gold 2 rows vs prediction 3 |
| join | join | PASS | same cells in different rows (join/grain pairing) |
| tie policy | tie policy | PASS | same multiset, different row order while the gold pins ORDER BY |
| predicate/date | predicate/date | PASS | text/date distribution differs in columns [1] |
| json | json | PASS | JSON column 0 differs |

## Paired perfect vs corrupted

- micro Δ -0.708571 CI [-0.757143, -0.66]
- macro Δ -0.669329 CI [-0.730201, -0.607696] (168 paired families)
- b/c 0/248, McNemar p 0.0
- primary unit: family (rule v4 §2); question-level interval is secondary

## Artifacts

- `cluster/results/scorer_selftest/report.json`, `report.md`
- `cluster/results/scorer_selftest/ledger_perfect.jsonl`, `ledger_corrupted.jsonl`
- `cluster/results/scorer_selftest/predictions_perfect.json`, `predictions_corrupted.json`

# SynSQL pilot — 100 schemas transferred to PostgreSQL and verified for SFT

Generated 2026-11-30T22:22:57+00:00 from `datasets/synsql_pilot/` (source `seeklhy/SynSQL-2.5M`, revision `cca2c84cc3b41afa6b51534762a6a3a4a420baca`, Apache-2.0).

## 1. Downloads (cluster `~/data/sources`, CPU/network only)

| file | bytes | sha256 | revision |
|---|---:|---|---|
| `data.json` | 9,363,133,877 | `8978fc6117c7cedcd170a3ad…` | `cca2c84cc3b4` |
| `tables.json` | 306,634,395 | `68158df82b0f89f3330e42bd…` | `cca2c84cc3b4` |
| `databases.zip` | 54,476,172 | `a7ef413ae80a830b8b1c5b54…` | `cca2c84cc3b4` |
| `train-00000-of-00001.parquet` | 77,976,337 | `875171b3e0b922bd328fad69…` | `85fe7b73103f` |
| `synthetic_text_to_sql_train.snappy.parquet` | 32,363,736 | `2bee9ac07cf5057d36b5ea30…` | `740ab236e645` |

ScienceBenchmark dumps were not downloaded again (already restored in week 1). Cluster footprint: 9.2 GB sources + 0.4 GB pilot working set; 194 GB free afterwards.

## 2. Schema selection (diversity first)

100 schemas selected from 16583 in `tables.json`, 10–20 questions each (1466 rows; min 11, max 20 per schema). Selection prioritised join topology (multi-hop depth, star fan-in, snowflake, self-reference) over single-hop BIRD-like items, then aggregates/windows/nested queries.

Coverage of the 100 schemas: aggregate 100, multi_hop 100, nested 100, self_reference 53, star 55, window 100.

Registry: `schema_registry.json` — every schema has `split=train`, `reserved_for_train=true`, `exclude_from=[internal_new, pg_hard, external_test]` and an `exclusion_note` that also covers renamed copies and schema versions. Eval-overlap check: 0 hits against the frozen split manifest (internal_valid / ood_reserved / external_test) and the BIRD schema dump.

| db_id | tables | max join depth | topology | questions |
|---|---:|---:|---|---:|
| `academic_curriculum_management_and_assessment` | 8 | 4 | self_reference, snowflake, dense | 15 |
| `agricultural_crop_testing_and_analysis` | 4 | 3 | self_reference, snowflake | 15 |
| `algorithm_performance_benchmarking` | 13 | 6 | star, snowflake | 12 |
| `american_football_special_teams_performance_metrics` | 4 | 4 | snowflake | 17 |
| `basketball_team_statistics` | 4 | 3 | star, snowflake | 14 |
| `behavioral_experiment_and_stimulation_response_tracking` | 12 | 4 | self_reference, snowflake | 14 |
| `board_game_information_and_rating_analysis` | 9 | 3 | self_reference, snowflake | 14 |
| `book_catalog_and_inventory_management` | 7 | 4 | self_reference, snowflake | 15 |
| `book_information_and_rating_platform` | 7 | 4 | self_reference, snowflake, dense | 13 |
| `browser_bookmark_management_system` | 10 | 3 | self_reference, star, snowflake, dense | 14 |
| `business_and_customer_relationship_management` | 4 | 3 | self_reference, star, snowflake | 11 |
| `business_directory_and_contact_management` | 5 | 3 | self_reference, snowflake | 14 |
| … 88 more | | | | |

## 3. Transfer and dual-engine comparison

Rows attempted: **1460**; SQLite→PostgreSQL translation succeeded for 1144 rows (`sqlglot` sqlite→postgres), tables and data loaded into session-local PostgreSQL 15.15 schemas, then both engines executed the same row.

Comparison semantics: ordered comparison when the query has an `ORDER BY`, bag (multiplicity-preserving) otherwise. When both engines return the same rows in a different order, the row is recorded as `ordering_only_tie_or_null_semantics` rather than silently accepted; NULL ordering (SQLite NULLs-first on ASC, PostgreSQL NULLs-last) and LIMIT ties are the two recurring causes.

Divergences by class:

| class | rows |
|---|---:|
| `postgres_not_executable` | 302 |
| `case_sensitivity` | 40 |
| `integer_division_or_int_overflow` | 21 |
| `processing_timeout` | 14 |
| `ordering_only_tie_or_null_semantics` | 13 |
| `value_difference` | 8 |
| `row_multiplicity` | 1 |
| `limit_tie_difference` | 1 |

Empty tables were re-checked with agreed fixture rows inserted in **both** engines (same values, same order) before the comparison; `fixtures_added` on each row records whether that rescue path ran.

## 4. Three properties scored separately

| property | rows passing | share of attempted |
|---|---:|---:|
| SQL executability on PostgreSQL | 1144 | 78.4 % |
| Result preservation (bag/ordered) | 1073 | 73.5 % |
| Question-to-SQL correspondence | 1196 | 81.9 % |
| **All three (accepted)** | **895** | **61.3 %** |
| Rejected | 565 | 38.7 % |

Executable-but-wrong rows (execute on PostgreSQL but do not preserve the SQLite result) are rejects, counted separately in `rejects.jsonl` via `executable_but_wrong=true`.

Stratified manual audit: `manual_audit.jsonl` — 22 rows sampled across SQL complexity plus executable-but-wrong cases, each with question, SQL, both property flags and verdict.

## 5. Hard joins: two-state check

700 rows with 2+ joins received a plausible-error mutation (wrong aggregation COUNT(x)→COUNT(*), SUM→AVG, MAX↔MIN, or a swapped join key); 49 of them discriminate the mutation, i.e. a wrong aggregation or key changes the answer on the loaded data. The remainder do not separate the mutation on this data (the wrong key or aggregation happens to give the same answer), which is recorded per row rather than hidden; they are not the rows that demonstrate the hard-join sensitivity the task asks for.

## 6. Deliverable and token budget

- `accepted.jsonl`: 895 rows, schema + question as input, SQL only as target, provenance (`source_id`, revision, licence, schema_family, split) and the three verification outcomes per row.
- `rejects.jsonl`: 565 rows with `reject_reason` (not_executable_on_postgres: 316, question_sql_mismatch: 178, result_not_preserved:case_sensitivity: 40, result_not_preserved:integer_division_or_int_overflow: 21, result_not_preserved:value_difference: 8, result_not_preserved:row_multiplicity: 1, result_not_preserved:limit_tie_difference: 1).
- Supervised tokens: **132,361** (37.56 % of the 352,421-token budget), counted with the training tokenizer and the completion-only mask at the 2048-token cap.
- Unique databases accepted: **98** of 100.

## 7. Reproduce

```bash
# on the cluster login node (CPU only)
bash ~/data/sources/download_sources.sh              # downloads + sha256 manifest
python3 ~/data/synsql_pilot/code/fast_extract3.py   # slim rows + per-schema counters
python3 ~/data/synsql_pilot/code/run_selection.py   # 100 schemas + questions + sqlite dbs
python3 ~/data/synsql_pilot/code/extract_names.py   # table names for the exclusion check
# in the workspace
.venv-tools/bin/python datasets/synsql_pilot/build_pilot.py --write
.venv-tools/bin/python datasets/synsql_pilot/finalize.py
.venv-tools/bin/python datasets/synsql_pilot/write_report.py
```

## 8. Limitations

- The pilot is 100 of 16,583 SynSQL schemas; the arm that consumes it tests schema diversity, not volume.
- PostgreSQL verification runs on the frozen target server with session-local tables; it is not a permanent database load.
- 99 of the 100 selected schemas were fully processed; one (`behavioral_experiment_and_stimulation_response_tracking`, 14 rows) hit a pathological `sqlglot` parse in the mutation path and its rows are recorded as `processing_timeout` rather than silently dropped. The schema itself stays in the registry (train-only).
- Rows whose SQLite semantics depend on `strftime`/`julianday`/`group_concat` or on case-insensitive `LIKE` are rejected when the PostgreSQL result diverges; they are not rewritten into different questions.

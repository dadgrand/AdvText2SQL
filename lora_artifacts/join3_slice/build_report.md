# Held-out 3+-join evaluation slice (join3_slice)

Task t3 / W3, team lora-w2. Built 2026-11-30T19:12:24+00:00 on PostgreSQL 15.15 (Debian 15.15-1.pgdg13+1), database `financial` through the course PostgreSQL tunnel (temporary tables, `statement_timeout 20000 ms`, timezone UTC).

**259 gold-executable 3+-join questions** across **116 database families**. Frozen: `slice_sha256` `8122a404de8d8e467844631dba86bae1d8ce4792604007b2715a6491207e08cd`.

held-out evaluation slice for the 3+-join query class: the arm D decision rests on this denominator instead of the 30 3+-join questions inside OOD-876.

## 1. Funnel per source

A candidate is a question whose gold parses as a single read-only SELECT in the PostgreSQL dialect and whose parsed AST contains at least 3 JOIN nodes. Every candidate is screened for contamination before it is executed, then its gold runs twice against a frozen fixture.

| source | gold with 3+ joins | after attempt cap | after contamination screen | accepted | databases loaded |
|---|---|---|---|---|---|
| DS-NL2SQL (reserved diagnostics pool + documented extension) | 746 | 339 | 333 | 140 | 59 |
| omeryentur/text-to-postgresql (multi-join items) | 149 | 149 | 147 | 70 | - |
| gretelai/synthetic_text_to_sql (held-out schemas) | 114 | 114 | 114 | 49 | - |

Reject reasons, per source:

- **ds_nl2sql**: `schema_matches_pg_hard` × 6
- **omeryentur**: `gold_execution_failed` × 10, `result_rows_out_of_range` × 8, `schema_matches_bird_or_eval_family` × 2
- **gretelai**: `gold_execution_failed` × 52, `result_rows_out_of_range` × 13

Internal de-duplication over the accepted set (identical gold text, or question 5-gram Jaccard ≥ 0.8): 0 rows dropped out of 259 accepted.

What the reject classes mean:

- `gold_execution_failed` — the source gold does not run on native PostgreSQL (MySQL-isms such as `AS 'quoted alias'`, `TIMESTAMPDIFF`, backticks, or references to tables its own context never defines). These are unusable as gold by definition.
- `result_rows_out_of_range` — the gold runs but returns 0 rows against the frozen fixture (the gate is 1-200 rows).
- `schema_matches_*` — the candidate's table set collides with a banned family: the four shard families, a BIRD family, a PG-hard structure, a reserved-split database, an external training row, a training-file schema, or the PGExercises `clubdata` dump.
- `question_matches_*` — the question overlaps a registered question at 5-gram Jaccard ≥ 0.8.

## 2. What was accepted

| source | rows |
|---|---|
| ds_nl2sql | 140 |
| gretelai | 49 |
| omeryentur | 70 |

| pool | rows |
|---|---|
| ds_nl2sql_extension | 103 |
| ds_nl2sql_frozen151 | 37 |
| gretelai_multijoin_heldout | 49 |
| omeryentur_multijoin_heldout | 70 |

- reserved DS-NL2SQL diagnostics pool rows inside the slice: **37** (`in_frozen_pool: true`); the rest of the DS rows are the documented extension of the same source, revision and screens.
- fixture kinds: `generated_rows` × 70, `shipped_insert_data` × 49, `sqlite_raise` × 140
- distinct `db_id` values: 116; distinct families: 116
- comparison mode: ordered × 115, bag × 144

### Join-depth distribution

`join_depth` is the count of JOIN nodes in the parsed gold statement, joins inside CTEs and subqueries included — the same definition the harness uses for its `joins_3plus` class (`cluster/build_hard_slice.py`), so the slice is directly comparable with the t49 hard-structure report.
`join_depth_outer` is the same count restricted to the outermost SELECT: it shows how much of the 3+-join depth sits inside CTEs and subqueries.

| join_depth | rows | rows with the same outer-SELECT depth |
|---|---|---|
| 3 | 175 | 133 |
| 4 | 57 | 36 |
| 5 | 21 | 6 |
| 6 | 2 | 1 |
| 7 | 4 | 0 |

176 of 259 rows reach 3+ joins in the outermost SELECT; 83 rows reach it through joins inside CTEs or subqueries.

### Structure classes present (same vocabulary as the t49 hard-structure report)

| class | rows |
|---|---|
| joins_any | 259 |
| joins_2plus | 259 |
| joins_3plus | 259 |
| group_by | 190 |
| having | 16 |
| subquery | 32 |
| correlated_subquery | 5 |
| cte | 108 |
| window | 29 |
| filter_clause | 0 |
| lateral | 0 |
| distinct_on | 0 |
| jsonb | 0 |
| set_ops | 3 |

### Fixture provenance

- `sqlite_raise` (DS-NL2SQL): the question's own SQLite database from the frozen `duckdb_sqlite_databases.zip` is raised into PostgreSQL temporary tables, table by table, with SQLite column types mapped to PostgreSQL types; unknown or exotic declarations fall back to `text`. Data values are copied verbatim, so the gold answers are the real answers over real rows.
- `generated_rows` (omeryentur): the source row ships DDL but no data. The fixture is the row's own DDL plus rows whose values are taken from the literals its own gold SQL mentions (8 rows per table by default; see `build_join3_slice.py` `materialize_generated`, which calls `INGEST.fixture_values(tables, gold_sql, rows_per_table=8)`). Those rows are constructed, so the gold answers over them are trivially small and the comparison is only as sharp as the source query's own literals.
- `shipped_insert_data` (gretelai): the source row ships `CREATE TABLE ... ; INSERT ...` in its context and those statements are executed verbatim; roughly ten rows per table, then the gold runs over them.

### Answer size

Result size against the frozen fixtures: min 1, median 2, max 9 rows; 65 rows return 3 or more rows, 0 return 10 or more.

| rows returned | questions |
|---|---|
| 1 | 127 |
| 2 | 67 |
| 3 | 16 |
| 4 | 3 |
| 5 | 8 |
| 7 | 1 |
| 8 | 36 |
| 9 | 1 |

## 3. Family denominators

A family is the set of table names a gold touches, hashed: `family.family_id = sha256(sorted lowercased table names)[:12]`. Two databases with the same table set are one family, so a renamed copy cannot enter as a new family.

- families: **116**, group sizes: 58 family/families × 1 question, 29 family/families × 2 questions, 9 family/families × 3 questions, 10 family/families × 4 questions, 4 family/families × 5 questions, 1 family/families × 6 questions, 3 family/families × 7 questions, 1 family/families × 12 questions, 1 family/families × 17 questions; largest family 17 questions, 58 families with a single question; equal macro weight per family = 0.008621
- primary metric this slice is built for: **macro execution accuracy over families** (score each `family_id` on its own denominator, then average the family shares equally); micro EX and the group sizes above are the published companions. No accuracy number is claimed here: this slice supplies gold answers, denominators and hashes only.

Top families by question count:

| family_id | db_id | source | questions |
|---|---|---|---|
| fam_63502f59b50e | omeryentur_63502f59b50e | omeryentur | 17 |
| fam_f7aba1e50729 | omeryentur_f7aba1e50729 | omeryentur | 12 |
| fam_6be26311c5d2 | code_snippet_management_and_evaluation | ds_nl2sql | 7 |
| fam_98f0a4e89cbe | omeryentur_98f0a4e89cbe | omeryentur | 7 |
| fam_d779926993d1 | workshop_and_course_management | ds_nl2sql | 7 |
| fam_8ca73f39a2c9 | omeryentur_8ca73f39a2c9 | omeryentur | 6 |
| fam_2aca385bb80a | omeryentur_2aca385bb80a | omeryentur | 5 |
| fam_799fa189df3c | healthcare_data_management_and_patient_treatment_tracking | ds_nl2sql | 5 |
| fam_8409cc530e11 | university_course_scheduling_and_management | ds_nl2sql | 5 |
| fam_96fa9f321f95 | omeryentur_96fa9f321f95 | omeryentur | 5 |
| fam_0b59f7bc1d31 | gretelai_0b59f7bc1d31 | gretelai | 4 |
| fam_0c8449db0cbc | biochemical_compound_analysis_and_classification | ds_nl2sql | 4 |

## 4. Freeze

- `slice.jsonl`: 259 rows, sha256 `8122a404de8d8e467844631dba86bae1d8ce4792604007b2715a6491207e08cd`
- `manifest.json`: sha256 `4adf478597199cfea4bc3ee0245f65a774624eadf296155956f7ca54376846cc`
- `funnel.json`: sha256 `eab520a9ba61af8e6fce8a2e490247c04d0a380cf55273f1107cb014ac48fa09`
- per-row hashes: `question_sha256`, `gold_sha256`, `ddl_sha256`, `data_sha256`, `bag_sha256`, `ordered_sha256`, `ordered_sha256_run2`, `result_sha256`
- per-row fixture spec: `ddl` (source schema text), `fixtures` (kind, table/column spec, rows per table, per-table digests, and the generated rows where they are small enough to embed), `data_sha256`
- source cache and pool hashes recorded in `manifest.sources` (5 entries): `cache_json_sha256` `28672c3ce9ee…`, `cache_parquet_sha256` `2bee9ac07cf5…`, `cache_zip_sha256` `206cedbfc5a7…`, `frozen_diagnostics_pool_jsonl_sha256` `e39188abc464…`, `kept_training_file_sha256` `01ebf5155729…`
- rule: the slice file is written once per version; any change bumps `version` and records the previous hash.

## 5. Contamination note

Registries used by the screen: 103 banned db_ids, 86 banned schema signatures (BIRD families + Mini-Dev + PG-hard), 12 PG-hard structures, 531 external-pool training-row schemas, 49415 schema signatures recovered from the schema block of every trainable row, and 65544 registered questions.

| registry | count |
|---|---|
| closed_registry_questions | 1260 |
| closed_registry_shards | {'internal_valid': 217, 'ood_reserved': 876, 'external_test': 167} |
| shard_questions | {'dev217': 217, 'ex241': 241, 'ood876': 876, 'pghard': 96} |
| trainable_questions | 63547 |

Shard gold files are read directly, not only through the closed registry: dev217 (`bird_pg_unified/data/bird_dev_pg.jsonl`), ex241 (`repo/data/bird_large.json`), ood876 (`repo/runs/ood/ood_heldout.json`), pghard (`datasets/pg_hard/questions.jsonl` and `gold.jsonl`). Their questions and db_ids enter the registries and their file hashes are recorded in `manifest.registries.source_hashes`: `bird_pg_unified/data/bird_dev_pg.jsonl`, `datasets/pg_hard/gold.jsonl`, `datasets/pg_hard/manifest.json`, `datasets/pg_hard/questions.jsonl`, `datasets/splits/eval_questions.jsonl`, `repo/data/bird_large.json`, `repo/datasets/bird_pg_unified/data/bird_train_pg.jsonl`, `repo/datasets/bird_pg_unified/data/synthetic_bird_like.jsonl`, `repo/datasets/bird_pg_unified/data/synthetic_cap_unnamed.jsonl`, `repo/datasets/bird_pg_unified/data/synthetic_single_table_extra.jsonl`.

Rules applied to every candidate, and re-checked row by row in `verify_join3_slice.py`:

1. db_id must not appear in any split (external_test, internal_valid, ood_reserved), in any shard, or in any trainable file.
2. Schema overlap: a candidate is rejected if its table set shares at least 3 table names with the PGExercises clubdata dump, or reaches table Jaccard ≥ 0.8 (≥ 2 shared tables) — or table ≥ 0.8 with column ≥ 0.6 — against a BIRD or eval-family schema, an external training row's schema, a training-file schema, or a PG-hard structure (table Jaccard ≥ 0.5). Table names alone decide family identity, so a column-renamed copy of a reserved family is rejected; that is how the `movie_3` derived copies found by t6 are excluded.
3. Question overlap: 5-gram Jaccard < 0.8 against the four shard gold files, the closed eval registry, every trainable mix, the external training rows and the synthetic pipeline rows. The reserved DS-NL2SQL diagnostics pool is itself a slice source, so DS candidates are not screened against it; near-duplicates inside the slice are removed by the same threshold.
4. The slice's gold SQL is never trained on here: every row has `role: heldout_eval`, and the slice's families and questions are published so training builds can exclude them.

Verified result (section 6): none of the 1260 closed-registry questions, 63547 trainable questions, 217 dev217, 241 ex241, 876 ood876 and 96 PG-hard shard questions, and none of the 49415 training-file schemas or 531 external-pool schemas, match any accepted row: 0 db_id bans, 0 schema bans, 0 question bans, 0 clubdata overlaps and 0 self-overlaps inside the slice.


Threshold constants as implemented in `build_join3_slice.py` (the `contract` block of `manifest.json` records the paired BIRD thresholds; the table-only variant is applied by `Registries.signature_violation`): `MIN_JOIN_DEPTH=3`, `BIRD_TABLE_JACCARD=0.8`, `BIRD_COLUMN_JACCARD=0.6`, `MIN_SHARED_TABLES=2`, `PGHARD_TABLE_JACCARD=0.5`, `CLUBDATA_TABLE_OVERLAP_LIMIT=3`, `QUESTION_JACCARD_LIMIT=0.8`, `ROW_MIN/ROW_MAX=1/200`.
## 6. Verification

`verify_join3_slice.py` status **PASS** over 259 rows (PostgreSQL 15.15 (Debian 15.15-1.pgdg13+1)): artifact_integrity=pass, gates=pass, row_hashes=pass, fixture_replay=pass, contamination=pass, shard_registries=pass, manifest_bookkeeping=pass

The verifier re-derives every fixture from the frozen source (SQLite archive member, generated rows, shipped INSERT context), re-hashes the data snapshot, executes each gold twice in a fresh session and compares row counts and digests with the frozen values, then re-runs every contamination screen independently of the build.

## 7. What this slice can and cannot decide

It can decide:

- whether a model runs 3+-join PostgreSQL queries at all, on **real database structures it has never been trained on**, with an exact multiset/order comparison against a frozen gold answer, and with enough denominator to replace the 30 3+-join questions inside OOD-876 (259 questions / 116 families here).
- per-family behaviour: a family with one question and a family with 17 questions are visible separately, so a macro-over-families score cannot be carried by one dense schema.
- whether a claimed 3+-join improvement is real: the same frozen hashes and the same fixture snapshots can be re-scored for any arm, and the two-run stability of the gold itself is proven, so a difference between arms is a model difference, not a fixture difference.
- structure-class breakdowns inside the 3+-join class (CTE, window, HAVING, subquery, set operations) because each row records the parsed features.

It cannot decide:

- anything about the BIRD families themselves, the OOD-876 / dev-216 / EX-241 / PG-hard shards, or the split databases: they are excluded by construction, so a slice score is not comparable with a shard score.
- behaviour on large fact tables or long result sets: the fixtures are the sources' own data (DS-NL2SQL SQLite databases, PG-hard-style generated rows, gretelai's shipped INSERT rows) capped at 2000 rows per table, and 127 of 259 questions answer with a single row. The slice measures join correctness, not query performance or large-volume behaviour.
- whether the failure mode of the *training* data is fixed: the slice only measures held-out behaviour. Pairing it with the synthetic rows built for the same class is a separate decision.
- the difficulty of the omeryentur answers: 70 rows run over generated rows seeded from the gold's own literals, so a model that merely reproduces those literals can pass them. The DS-NL2SQL and gretelai rows (189 of 259) run over the sources' real data and are the hard part of the slice.
- strict PostgreSQL typing behaviour on the DS-NL2SQL half: SQLite column types are mapped heuristically and unknown declarations fall back to `text`, so a gold that depends on numeric or date type coercion can pass on this slice where it would fail on a faithfully typed database.
- anything about lateral / jsonb / distinct_on / filter_clause queries: they do not occur in this slice's gold SQL at all, so they are untestable here, not 'solved'.
- whether a schema is genuinely new forever: the proof is against the registries frozen in `manifest.registries.source_hashes` at build time; a future training file that reuses one of these families invalidates the pairing, which is why `families.groups[]` is published for leak scans.


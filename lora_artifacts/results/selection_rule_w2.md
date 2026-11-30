# Wave-2 selection rule (W2) — frozen before the first new arm is measured

**This file is the contract for every arm that claims a win on unseen database families.**
It is written and hashed *before* any wave-1/wave-2 arm has produced a number on the
internal_new families. If a later report contradicts this rule, the rule wins and the report
is invalid.

- file: `research/advtext2sql/cluster/runs/selection_rule_w2.md`
- version: **4 (W2)**, written 2026-11-30 (UTC); supersedes rule v2
  (`cluster/runs/selection_rule.md`, sha256 `5cb3aa87…`) for all *new* arms. Version 2 keeps
  governing the already-measured, already-published B_mixed / B_real / C rows; nothing in
  those numbers is relabelled or recomputed under v3.
  - changelog 3.0 → 3.1: added the measured noise-band gain threshold in §4 and a first
    flat-curve clause, from `cluster/runs/sweep/step200_peak_seed_check.md`.
  - changelog 3.1 → 4.0 (still before the first run on internal_new, no result opened):
    §5.1 replaces the first flat-curve clause with the sweep's measured amendment
    (`cluster/runs/sweep/rule_v3_proposal.md`): flat = range ≤ 3 answers on the frozen grid,
    select the largest exposure, an earlier point needs ≥ 4 answers (≥ 1.85 pp) of margin,
    "ties go to the cheaper exposure" is withdrawn, and the curve/range/flat flag must be
    published. The clause is prospective from the next arm; already-published numbers keep
    the checkpoint the rule in force selected and are never re-scored on OOD-876 to show the
    amendment "would have helped". The primary metric, the family list, the strata, the 1 pp
    gate and the comparison contract are unchanged.
- rule hash: recorded in `cluster/runs/selection_rule_w2.json`, in
  `datasets/internal_new/manifest.json` (`selection_rule.sha256`) and in `EXPERIMENTS.md`.
- family list hash (internal_new families.json): `0aa502d40b564d8125e4afecf98e51b0e05c4837ea49bcdb0a09a1457922860a`
- questions hash (internal_new questions.jsonl): `9d46e147f413e88c17046bdbeae2351f0c71b5d52ad43b120286c8a5d7a323f8`
- frozen_before evidence: no predictions, no scores and no scoring report exist for the
  internal_new ids (`dataset/internal_new/manifest.json → freeze_evidence`), and the rule
  file's mtime precedes the first manifest build that names it. The Wave-0 control re-scores
  (`cluster/results/wave0_controls.md`) are allowed and required: they are controls on the
  old shards, not candidates on the new families.

## 1. What is compared

| role | artifact | used for |
|---|---|---|
| **primary selection shard** | `datasets/internal_new` (350 questions, 168 families) | the decision |
| **ordinary validation gate** | `dev216` = internal_valid 216 questions (drift-clean; question 309 excluded) | regression gate only, never selects |
| diagnostic | `ood876` = 811 gold-executable of 876 | diagnosis only, never selects |
| hard structure component | `join3_slice` rows inside internal_new (hard stratum, 236 rows) | part of macro / hard pass-all |
| closed confirmation | `pghard` 96 questions / 12 families | sealed; opened once after the winner is frozen |

Candidates are the wave-1/wave-2/wave-3 arms (real + ScienceBenchmark, real + StatBot,
real + ZeroLink, real + prepared external 586, real + D, mixtures at fixed token budget,
size × method matrix) and, where a rule needs them, the matched real-only controls.

## 2. Primary metric: macro execution accuracy over families

- A question scores 1 only when the prediction executes on the frozen fixture and its result
  matches the gold result under the comparison contract of §6 (ordered or bag, per question).
- **Per family:** `family_ex = correct / gold-executable questions` in that family.
- **Macro EX** = unweighted mean of `family_ex` over the families that have at least one
  gold-executable question. Families with zero gold-executable questions are listed
  separately and are *not* counted as 0 in the mean.
- **Micro EX** = pooled `sum(correct) / sum(gold-executable)` over all questions. Published
  beside macro, never instead of it.
- **Group sizes and error counts are mandatory next to the metric:** questions per family,
  gold-executable per family, correct per family, wrong per family, and error class per arm
  (`identifier, aggregate, grain/fan-out, period, tie/ordering, syntax, execution, other`).
  A macro number without its family table and error counts is not publishable.
- **Stratum view:** macro/micro for the `common` stratum (join depth ≤ 2, 114 questions) and
  the `hard` stratum (join depth ≥ 3, 236 questions) are published beside the total.
- **Hard pass-all:** a hard question scores only when the prediction matches the gold digest
  on *every* frozen fixture of that question (currently one fixture per question; the
  criterion is fixed and applies to all models).
- **Family-interval (tie-break input):** paired bootstrap over families, 10,000 resamples,
  seed 0, resampling families (not questions) with replacement and recomputing the macro
  difference; 95 % percentile interval. Because families are the unit, a huge family cannot
  outvote many small ones.
- **Minimum reportable claim:** with 168 families and a family-level interval, a difference
  inside the interval is called a tie. With 102 families carrying a single question, the
  interval is wide; the report says so instead of quoting a fractional percentage as a win.

## 3. Eligibility gates (applied before ranking)

A candidate must pass **all** of the following to be ranked at all. Failing a gate means
*ineligible*, not "ranked lower".

1. **Matched real-only control.** Same base instruct model (size and revision), same training
   method and precision as its control; 7B LoRA arms are compared with B_real, 14B arms with
   their own base 14B control and their own real-only 14B LoRA when it exists, full-FT arms
   with a real-only full-FT control at the same data and token budget. A tuned model is never
   compared against a differently sized or differently trained control.
2. **Ordinary-validation gate — 1 pp.** Micro EX on dev-216 must not drop more than **1.0
   percentage point** below the matched real-only control's dev-216 micro EX. On 216 questions
   1.0 pp is 2.16 questions, so the operational rule is: **at most 2 questions lost** against
   the control on the same ids (paired, same file). A candidate that loses 3+ questions is
   ineligible, whatever its internal_new macro. This threshold is a working decision of the
   team; it may be changed **only before the first run** (§9).
3. **Serving budget.** Batch-1 greedy inference on the same harness: p95 latency no worse than
   1.5× the matched control's p95 and inference cost per 1 000 questions no worse than 1.5×;
   peak inference VRAM no more than control + 10 %. Numbers are measured, not estimated. An
   arm over budget is ineligible.
4. **Exposure.** The same supervised-token budget as its control within ±2 % (target
   352,421 tokens for the 7B LoRA family), the same token grid, seed 42 unless a seed-spread
   experiment is declared in advance. Realised exposure and deviation are reported; a
   documented deviation is allowed, silence is not.
5. **Contamination.** The arm's training corpus passes `datasets/internal_new/verify_no_leak.py`
   (zero hits on banned db_ids, family fingerprints and questions) and the t9 split test.

## 4. Ranking, and only then tie-breaks

Among **eligible** candidates: **highest internal_new macro EX** (all families, §2).

**A claimed gain over the incumbent must exceed the measured noise band.** The band is
measured, not assumed: on dev-216 a full seed repeat of one recipe moved the score by
±1.4 pp = 2–3 answers out of 216, with every paired interval containing zero
(`cluster/runs/sweep/step200_peak_seed_check.md`, seed 42 vs seed 43 on the arm-C mix; raw
data `cluster/runs/sweep/seed_noise_s43.json`). On internal_new the analogous band is the
paired family interval of §2. A difference inside the band is reported as a tie and the
tie-breaks below decide; it may never be reported as a gain.

If two candidates are within noise — i.e. the paired family interval of the difference
contains 0, or the point estimates differ by less than 1 family in the family table — apply,
in this exact order:

1. **Paired family interval.** The candidate whose lower bound of the paired family bootstrap
   is higher wins. If both intervals contain 0, this criterion does not decide.
2. **Seed spread.** Smaller max−min macro across the arm's seeds. An arm with one seed has no
   spread estimate: it is reported as such and loses this tie-break to an arm with a measured
   two-seed spread, but is not penalised elsewhere.
3. **Hard pass-all.** Higher hard-stratum pass-all rate (join depth ≥ 3, all fixtures).
4. **Cost.** Lower GPU-hours for training + inference at equal tokens, then fewer supervised
   tokens, then fewer decoder tokens. The cheaper system wins the remaining tie.

A tie that survives all four criteria is reported as a tie; the recommendation is then the
cheaper system, and that recommendation is labelled a judgement, not a measurement.

## 5. Checkpoint policy

- Every arm is evaluated on the fixed cumulative supervised-token grid
  (87,373 / 174,144 / 260,983 / 346,944 / 352,421) and at its end, in batch-1 mode.
- One checkpoint per arm is selected **by internal_new macro EX** under this rule. The label
  **"selected on this shard"** is attached to every such number; it is optimistic by
  construction and is never presented as a held-out result.
- No other checkpoint of the same arm may be quoted as the arm's result, and no arm may be
  compared at a different exposure.

### 5.1 Selection on a flat or within-noise curve (dev-216 clause, prospective)

The dev-216 score of a checkpoint moves by up to **3 answers out of 216 (1.39 pp)** when
only the seed changes. That is measured, not assumed: a full seed repeat of one arm (same
data `arm_c` 13.77 % mix, same recipe, same 352,376 supervised-token budget, same batch-1
serving, seeds 42 and 43, five checkpoints on the frozen grid each) moved the score by at
most 3 answers; every per-point paired 95 % interval contains zero (McNemar p = 0.69–0.86).
Sources: `cluster/runs/sweep/step200_peak_seed_check.md`,
`cluster/runs/sweep/seed_noise_s43.json`, and the proposed clause text in
`cluster/runs/sweep/rule_v3_proposal.md`. The per-point sampling interval is wider
(±3–6 pp); the seed band is a *floor* on resolution, not a confidence interval.

**(a)** A curve whose range across the frozen token grid is **≤ 3 answers** is **flat**. On a
flat curve the selected checkpoint is the point with the **largest exposure** (the full
budget).

**(b)** An earlier point may be selected only if it beats the largest-exposure point by
**at least 4 answers (≥ 1.85 pp)**, i.e. by more than the measured band. The run record
states that margin in answers and in percentage points next to the selected point.

**(c)** Never select an early checkpoint on a flat curve. The previous tie-break — *"ties go
to the cheaper exposure"* — is **withdrawn**: ties and within-band leads go to the
**largest** exposure. This chapter of the rule supersedes every earlier "ties go to fewer
supervised tokens" sentence in the arms' records: those records stay as history, the next
arm must quote this clause.

**(d)** The record publishes the whole curve, its range in answers and a `flat: true|false`
flag beside the selected point. OOD-876 remains confirmation only; it must never be used to
choose or re-choose a checkpoint.

**Prospective only.** Already-published numbers keep the checkpoint that the rule in force
selected, with the mandatory "selected on this shard" label. Re-scoring an old arm at a
different checkpoint on OOD-876 to show that the amendment "would have helped" is forbidden:
that is selection on the confirmation shard.

**Worked example (same data, not re-scored):** in the W2 7B sweep, `sweep_b` had a flat
2-answer curve and the old tie-break chose the 87,373-token point; its published −2.96 pp
(p = 0.024) on OOD-876 is the measured cost of the withdrawn tie-break, and the amended
choice (352,645 tokens) is not evaluated retroactively. `sweep_c` (4-answer range) selects
the full-budget point under (b) because the full point ties the maximum and nothing beats it
by 4 answers.

### 5.2 The same discipline on the internal_new curve

For arms selected on internal_new, the noise band is the paired family interval of §2, not a
count of 216 questions. The analogous rule applies: if the curve's movement across the
frozen grid sits inside that band, the selected checkpoint is the **largest exposure**; an
earlier checkpoint may be selected only if it is outside the band above the largest-exposure
point, with the margin published. The curve, its family-level range and the
`flat: true|false` flag are reported beside the selected point, and OOD-876 is never used to
choose a checkpoint.

## 6. Comparison contract (identical for every model)

All scoring happens by `question_id` on the frozen rows (`datasets/internal_new/questions.jsonl`),
re-executing gold and prediction on the same frozen fixture in one session.

| dimension | rule |
|---|---|
| **NULL** | SQL `NULL` is a distinct value and is never equal to `''`; it renders as the `\N` sentinel. `NULL` ≠ `NaN`. |
| **ordering** | Frozen per question: `ordered` when the gold pins `ORDER BY` and both freeze runs returned the identical sequence; otherwise `bag`. Ordered = exact sequence; bag = multiset. |
| **duplicates** | Bag mode counts multiplicity: two identical rows are not one. `DISTINCT` matters only when the gold has it (it changes the multiset). |
| **timezone** | Every session runs `SET timezone = 'UTC'`; `date`/`timestamp`/`timestamptz` are compared at microsecond precision after the same session rendering. No implicit local-time conversion is ever applied by the harness. |
| **numeric tolerance** | Integers compared as integers. Decimals normalised: trailing zeros stripped, fixed maximum scale 6, no exponent notation. Floating point is compared through its PostgreSQL text rendering; **no epsilon beyond that rendering** (two values that PG prints differently are different). |
| **columns** | Same number of columns, in the same order; column names are not compared unless the gold names them and the shard says so (internal_new compares values only). |
| **rows** | Same number of rows; extra or missing rows fail. |
| **case/whitespace** | Compared after the canonical cell rendering, not by SQL text: two different SQL strings returning the same result both score 1. |

**Unexecutable gold — one frozen policy for all models.** A question is removed from every
model's denominator (never just one model's) when the gold fails to execute, is unstable
across two runs, or returns outside 1..200 rows — at freeze time or at scoring time. The
removal is reported with the id and the reason in the arm's report. A prediction that fails
to execute scores 0 and stays in the denominator. At freeze time the internal_new build
already applied this policy; the manifest's funnel holds every dropped row.

## 7. Serving and decoding contract

- **Batch 1**, no padding, no truncation; greedy (`do_sample=false`, `num_beams=1`), the
  training renderer in serve mode (`datasets/native_pg/renderer.py`, pinned hash), the same
  prompt composition (schema + question + evidence), the same evidence policy and the same
  schema string for every model compared.
- `max_new_tokens = 256`, stop `<|im_end|>`, assistant turn verbatim (only the stop token and
  surrounding whitespace removed). No SQL repair in the raw pass.
- **Token-limit share is reported**: the fraction of predictions that hit `max_new_tokens`
  without emitting the stop token, per arm and per shard. A model that hides truncation
  inside "syntax errors" is visible here.
- **Raw SQL first**: pass@1 execution accuracy with no repair. **Then end-to-end**: exactly
  one fixed repair pass (`cluster/repair_pass.py` semantics — strip fences/prose, keep the
  first statement, qualify a bare column only when exactly one in-query table can resolve it;
  no model calls, no retries, no per-question tuning), applied identically to every arm.
  Both numbers are published; selection uses the raw number (§2), repair is reported beside
  it and may not be used to rescue an arm.

## 8. What this rule forbids

- Reporting macro on a hand-picked subset of families, or dropping a family after seeing its
  results; every exclusion happens at freeze time and is listed in the manifest.
- Per-model denominators: an unexecutable gold question is removed for all or for none.
- Batch > 1, non-greedy decoding, different `max_new_tokens`, different prompts or different
  evidence treatment inside one comparison.
- Selecting on OOD-876, on PG-hard, or on the repair pass; those are confirmation/diagnosis.
- Presenting a "selected on this shard" number as held-out, or comparing arms with different
  exposure.
- Changing the 1 pp threshold, the family list, the strata or the comparison contract after
  the first run.

## 9. Freeze discipline

- The 1 pp threshold, the §4 noise-band gain threshold, the §5.1/§5.2 flat-curve rule, the
  family list, the strata (common ≤ 2 joins, hard ≥ 3 joins), the question set, the
  comparison contract and the serving contract are frozen at the version above; the family
  and question hashes are pinned in `datasets/internal_new/manifest.json` and repeated in
  `cluster/runs/selection_rule_w2.json`. Any change before the first run is a new version
  with a changelog line; after the first run no change is allowed.
- PG-hard stays sealed until the winner is frozen; only then is it opened once, for the
  finalists, in one series (`cluster/runs/selection_rule.md` §PG-hard rules still apply).
- Re-scored controls (B_real, C) and the base-14B control keep their rule-v2 labels; they
  are inputs to the "matched control" gate, not candidates.

## 10. Reproduce

```bash
cd research/advtext2sql
.venv-tools/bin/python datasets/internal_new/build_internal_new.py    # rebuild the frozen set (deterministic)
.venv-tools/bin/python datasets/internal_new/verify_no_leak.py        # replay the exclusion proof
python - <<'PY'
import hashlib, pathlib
for p in ("cluster/runs/selection_rule_w2.md", "datasets/internal_new/families.json",
          "datasets/internal_new/questions.jsonl", "datasets/internal_new/manifest.json"):
    print(p, hashlib.sha256(pathlib.Path(p).read_bytes()).hexdigest())
PY
```

# Rule v3 amendment proposal — checkpoint selection on a flat curve

**Status:** proposal from the W2 7B LR/rank sweep (task t2). The analyst owns
`cluster/runs/selection_rule.md`; this file is text to fold in, not an edit of that file.
Everything below is derived from measurements in this repository, not from preference.

## 1. What is measured, and how

The band has to be measured, because a selection rule that calls a 1-answer difference a
"peak" and a 3-answer difference "noise" is not a rule, it is taste.

- **Source:** a full seed repeat of one arm — same data (`arm_c` mix, 13.77 % synthetic),
  same recipe (LR 1.5e-4, r16, a32, dropout 0.05, completion-only), same budget
  (352,376 supervised tokens), same batch-1 serving contract, seeds **42** and **43**,
  **five checkpoints on the frozen grid each** (`cluster/runs/sweep/seed_noise_s43.json`).
- **Result:** at a fixed exposure, changing only the seed moves dev-216 EX by **at most
  3 answers out of 216 = 1.39 pp**. Per-point paired 95 % intervals:
  [−4.17, +6.02], [−5.56, +3.70], [−5.56, +3.70], [−3.70, +5.56], [−3.24, +6.02] — every
  one contains zero (exact McNemar p = 0.69–0.86).
- **What it is, and what it is not:** this is the measured seed-to-seed movement of a score
  on this shard, so it is a *floor* on the resolution. The per-point sampling interval is
  wider (±3–6 pp). A difference inside the band must never be treated as evidence; a
  difference just outside it still has to be confirmed on OOD-876.
- **Rules of thumb used below:** *flat* = range across the grid ≤ **3 answers**;
  *beats by more than the band* = ≥ **4 answers** (≥ 1.85 pp).

## 2. Proposed text (to add to `selection_rule.md`)

> **4.5 Selection on a flat or within-noise curve.**
> The dev-216 score of a checkpoint moves by up to **3 answers out of 216 (1.39 pp)** when
> only the seed changes (measured: `arm_c` seed 42 vs seed 43, five grid points each, all
> paired 95 % intervals contain zero; see `cluster/runs/sweep/seed_noise_s43.json`).
> Therefore:
>
> **(a)** A curve whose range across the frozen token grid is ≤ 3 answers is **flat**. On a
> flat curve the selected checkpoint is the point with the **largest exposure** (the full
> budget).
>
> **(b)** An earlier point may be selected only if it beats the largest-exposure point by
> **at least 4 answers (≥ 1.85 pp)**, i.e. by more than the measured band. The run record
> must state that margin in answers and in percentage points, next to the selected point.
>
> **(c)** Never select an early checkpoint on a flat curve. The previous tie-break —
> "ties go to the cheaper exposure" — is **withdrawn**: ties and within-band leads go to the
> **largest** exposure.
>
> **(d)** The record must publish the whole curve, its range in answers and a `flat: true|false`
> flag beside the selected point. OOD-876 remains confirmation only; it must never be used to
> choose or re-choose a checkpoint.

Consequential edit wherever the selection sentence is quoted (trainer records, finalizers,
arm JSON): `"ties go to the cheaper exposure"` → `"ties and within-band leads go to the
largest exposure"`.

## 3. What this would have changed in this sweep (worked example, same data)

| run | dev-216 curve (87k → 352k) | range | old selection | selection under 4.5 | measured consequence |
|---|---|---:|---|---|---|
| sweep_a | 100 / 94 / 100 / 100 / 101 | 7 answers | tok352421 (full) | tok352421 (unchanged — not flat, nothing beats it) | −1.85 pp on OOD-876 at matched exposure; a genuine recipe effect, unaffected by this amendment |
| sweep_b | 104 / 102 / 103 / 102 / 103 | **2 (flat)** | tok87373 (87,561 tokens) | **tok352421 (352,645)** under (a)+(c) | the published −2.96 pp (p = 0.024) belongs to the *old* checkpoint; the amended choice was never evaluated on OOD-876 |
| sweep_c | 104 / 104 / 100 / 103 / 104 | 4 answers | tok87373 (87,561 tokens) | **tok352421** under (b) — the full-budget point ties the maximum at 104, nothing beats it by 4 answers | the published −0.74 pp (ns) belongs to the old checkpoint |

## 4. Retroactivity — read this before quoting the worked example

The amendment is **prospective, from the next arm**. Published numbers keep the checkpoint
that the rule in force selected, with the mandatory "selected on this shard" label. It is
explicitly **not** permitted to re-score sweep_b at the full-budget checkpoint on OOD-876 to
show that the amendment "would have helped": that is selection on the confirmation shard,
the exact failure mode rule v2 §4 forbids.

## 5. What the amendment does not license

- selecting, or re-selecting, on OOD-876, PG-hard or any confirmed/closed shard;
- hiding the curve — the full grid, its range in answers and the flat flag stay in the record;
- using a mid-curve maximum that clears 4 answers on a 216-case shard as a *recipe* result
  without the OOD-876 confirmation, which is the number that decides a recipe change.

## 6. Why this exists (one line)

Under the rule in force, sweep_b's flat curve let a 1-answer difference choose a checkpoint
at 25 % of the budget, and the confirmation shard came back 2.96 pp worse (p = 0.024). The
mechanism was the tie-break, not the learning rate — so the fix belongs in the selection
rule, not in the recipe.

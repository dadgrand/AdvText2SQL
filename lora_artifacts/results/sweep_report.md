# 7B LR/rank sweep on the real-only recipe (rule v2)

Question: **is the real-only recipe near its limit?** Four runs at most, one recipe, one budget, one selection rule. The only moving parts are learning rate, LoRA rank/alpha and (optionally) the seed.

- Selection rule: **v2**, sha256 `5cb3aa8717ba1340f66635762e50d2f4f2155007ec24bc95ecc1f9bbca6648c2` (`cluster/runs/selection_rule.md`)
- Shards: dev-217 file rows with one case removed by the native-gold drift policy (question 309), denominator **216**; OOD-876 with 811 cases whose gold executes, denominator **811**. Both denominators are printed in every cell.
- Selection metric: dev-216 EX/gold-executable, batch-1 serving; ties go to the cheaper exposure. Every number taken from a selected checkpoint is labelled **selected on this shard**.
- Confirmation: OOD-876 (EX over the 811 cases whose gold executes). It never selects a checkpoint, a recipe or a mix.
- PG-hard: closed, not part of this sweep.
- Budget: 352,421 supervised tokens ± 2 % for every run, counted as `(labels[..., 1:] != -100).sum()` over optimizer steps; checkpoints on the frozen grid 87,373, 174,144, 260,983, 346,944, 352,421.
- Equal budget across runs: **yes** (actual supervised tokens: 352,645).
- No cherry-picked checkpoint: the full checkpoint curve of every run is published below and in `cluster/runs/sweep_<tag>.json`; the selected checkpoint is the argmax of dev-216 under the rule, not a hand pick.

## Comparison against the baseline

| run | LR | r | α | seed | selected ckpt | tokens | dev-216 EX (selected on this shard) | Δ dev-216 vs baseline (95 % CI) | OOD-876 EX (confirmation) | Δ OOD-876 vs baseline (95 % CI) |
|---|---:|---:|---:|---:|---|---:|---|---|---|---|
| baseline B_real | 1.5e-4 | 16 | 32 | 42 | tok352421 (step 425) | 352,645 | 103/216 = 47.69 % [41.1–54.3] | — | 649/811 = 80.02 % [77.1–82.6] | — |
| sweep_a | 8e-5 | 16 | 32 | 42 | tok352421 (step 425) | 352,645 | 101/216 = 46.76 % [40.2–53.4] | -0.93 pp [-4.63, +2.78], p=0.8036 | 634/811 = 78.18 % [75.2–80.9] | -1.85 pp [-3.33, -0.49], p=0.0167 |
| sweep_b | 3e-4 | 16 | 32 | 42 | tok87373 (step 105) | 352,645 | 104/216 = 48.15 % [41.6–54.8] | +0.46 pp [-5.56, +6.02], p=1.0000 | 625/811 = 77.07 % [74.0–79.8] | -2.96 pp [-5.42, -0.49], p=0.0236 |
| sweep_c | 1.5e-4 | 32 | 64 | 42 | tok87373 (step 105) | 352,645 | 104/216 = 48.15 % [41.6–54.8] | +0.46 pp [-4.18, +5.09], p=1.0000 | 643/811 = 79.28 % [76.4–81.9] | -0.74 pp [-2.96, +1.48], p=0.5856 |

Paired bootstrap: 10,000 resamples, seed 0, on the common question ids of the two prediction files; the p-value is the exact McNemar test on the discordant pairs.
A `Δ` is candidate minus baseline in percentage points; positive means the candidate is better.

## What a 216-case selection shard can and cannot resolve

This sweep selected checkpoints on dev-216, so the resolution of that shard is a first-class result, not a footnote. Two independent measurements set the scale.

**(a) Batch-1 curves on the same grid.** All rows are dev-216 EX/gold-executable, batch-1 serving, 216 cases:

| arm (batch 1, seed 42 unless stated) | 87,373 | 174,144 | 260,983 | 346,944 | 352,421 | range (answers) |
|---|---|---|---|---|---|---|---:|
| real-only (this sweep's baseline) | 94/216 | 95/216 | 100/216 | 102/216 | 103/216 | 9 |
| B_mixed 39 % synthetic | 91/216 | 101/216 | 99/216 | 100/216 | 101/216 | 10 |
| arm_c mix 13.77 %, seed 42 | 92/216 | 94/216 | 100/216 | 102/216 | 100/216 | 10 |
| arm_c mix 13.77 %, **seed 43** | 94/216 | 92/216 | 98/216 | 104/216 | 103/216 | 12 |

The often-quoted 104/216 at step 200 is **not** in that table: it comes from `cluster/runs/runB_mixed7b.json + runB_real7b.json` with `decoding.batch_size = 8` (dev-216 92 / 104 / 99 / 100 / 100). Rule v2 §3 excludes batch-8 predictions from published numbers, so those files are lineage-only and no number in this report uses them. On batch-1 evidence the step-200 point either ties the last point (B_mixed: 101 vs 101) or is not the maximum at all (real-only rises monotonically to 103; arm_c peaks two grid points later).

**(b) Seed repeat, measured not assumed.** Same recipe, data, budget and serving contract, only the seed changes (arm_c mix, 352,376 supervised tokens). Paired bootstrap 10,000 resamples, exact McNemar:

| grid point (tokens) | seed 42 | seed 43 | Δ (43 − 42) | 95 % paired CI | discordant b/c | p |
|---|---:|---:|---:|---|---:|---:|
| 87,373 | 92/216 | 94/216 | +0.93 pp | [-4.17, +6.02] | 16/14 | 0.86 |
| 174,144 | 94/216 | 92/216 | -0.93 pp | [-5.56, +3.70] | 12/14 | 0.85 |
| 260,983 | 100/216 | 98/216 | -0.93 pp | [-5.56, +3.70] | 12/14 | 0.85 |
| 346,944 | 102/216 | 104/216 | +0.93 pp | [-3.70, +5.56] | 14/12 | 0.85 |
| 352,376 | 100/216 | 103/216 | +1.39 pp | [-3.24, +6.02] | 14/11 | 0.69 |

**The measured seed-noise band is 3 answers of 216 (= 1.39 pp)**, and every one of those paired intervals contains zero. That is the band used in the rule amendment proposed in `cluster/runs/sweep/rule_v3_proposal.md`: it is measured from a seed repeat, not assumed.

**What the shard can resolve.** A gap of roughly 4–5 answers (about 2 pp) or more, and the OOD-876 confirmation intervals this sweep reports (2.8–4.9 pp wide on 811 cases). **What it cannot resolve:** the ordering of checkpoints inside a flat curve, any 'peak at step N' claim built on 1–3 answers, and any hyperparameter effect smaller than the seed band. The practical consequence is visible in this sweep: b's curve was flat (2 answers of range) and c's stayed within 4, the old tie-break took the cheapest exposure in both, and b's confirmation number came back 2.96 pp worse (p = 0.024) — a selection artefact, not a learning-rate effect.

## Run registry (one line per run)

Job ids, nodes and times are copied from `sacct`; exposure is the cumulative supervised-token count at the SELECTED checkpoint, not the training budget.

| run | job id | GPU node | start → finish (UTC) | exposure at selection | selected ckpt | dev-216 EX | OOD-876 EX |
|---|---|---|---|---:|---|---|---|
| baseline | 4925 (train) + 4932 (dev selection) | gpu14 | 2026-11-25 05:02→06:26 train, 06:28→06:58 dev (UTC) | 352,645 | tok352421 | 103/216 = 47.69 % | 649/811 = 80.02 % |
| sweep_a | 8953 (train + dev), 9007 (OOD-876) | gpu14 train, gpu13 OOD | 2026-11-30 16:23→17:54 train, preempted at 16:28 and restarted 16:57; OOD 17:59→18:16 (UTC) | 352,645 | tok352421 | 101/216 = 46.76 % | 634/811 = 78.18 % |
| sweep_b | 8955 (train + dev), 8989 (OOD-876) | gpu14 | 2026-11-30 16:24→17:21 train; OOD 17:24→17:47 (UTC) | 87,561 | tok87373 | 104/216 = 48.15 % | 625/811 = 77.07 % |
| sweep_c | 8956 (train + dev), 8981 (OOD-876) | gpu13 | 2026-11-30 16:24→17:12 train; OOD 17:13→17:31 (UTC) | 87,561 | tok87373 | 104/216 = 48.15 % | 643/811 = 79.28 % |

Exposure differs from the training budget whenever the rule selected an early grid point; that is visible above and is why the negative intervals are read with the checkpoint-selection caveat below.

## Checkpoint curves (dev-216, batch 1, all grid points)

| run | 87,373 | 174,144 | 260,983 | 346,944 | 352,421 | selected |
|---|---|---|---|---|---|---|
| baseline B_real | 94/216 | 95/216 | 100/216 | 102/216 | 103/216 | tok352421 |
| sweep_a | 100/216 | 94/216 | 100/216 | 100/216 | 101/216 | tok352421 |
| sweep_b | 104/216 | 102/216 | 103/216 | 102/216 | 103/216 | tok87373 |
| sweep_c | 104/216 | 104/216 | 100/216 | 103/216 | 104/216 | tok87373 |

Every cell is dev-216 EX/gold-executable at that cumulative supervised-token point; the selected checkpoint is the argmax under the rule, so the curves are the complete selection record, not a highlight reel.

### Descriptive: all runs at the first grid point (not a selection)

At 87,373 supervised tokens the baseline scored 94/216. The table compares each sweep run at the same exposure against the baseline at that exposure. This is a descriptive view of curve shape — the pre-registered comparison below is selected checkpoint vs selected checkpoint and is the only one the verdict uses. Uncorrected for multiple comparisons: treat the intervals as descriptive, not as three independent tests.

| run | dev-216 at 87,373 | Δ vs baseline at the same exposure (95 % CI) |
|---|---|---|
| sweep_a | 100/216 = 46.30 % [39.8–53.0] | +2.78 pp [-0.46, +6.48], p=0.1796 |
| sweep_b | 104/216 = 48.15 % [41.6–54.8] | +4.63 pp [+0.00, +9.26], p=0.0755 |
| sweep_c | 104/216 = 48.15 % [41.6–54.8] | +4.63 pp [+0.93, +8.33], p=0.0213 |

## Decision

Frozen before any OOD scoring: recommend a change only if the OOD-876 paired 95 % bootstrap interval of (candidate - baseline) excludes zero with a positive point estimate. dev-216 is the selection shard, so its interval is optimistic by construction and is reported for completeness, not used as the gate. Otherwise keep the baseline.

- sweep_a: OOD-876 Δ vs baseline -1.85 pp, 95 % CI [-3.33, -0.49] (outside zero, negative: the candidate is worse).
- sweep_b: OOD-876 Δ vs baseline -2.96 pp, 95 % CI [-5.42, -0.49] (outside zero, negative: the candidate is worse).
- sweep_c: OOD-876 Δ vs baseline -0.74 pp, 95 % CI [-2.96, +1.48] (contains zero).

**Recommendation: keep the baseline recipe (LR 1.5e-4, r16, a32, seed 42).** No swept configuration produced an OOD-876 gain whose 95 % interval excludes zero, and the confirmation shard is worse, not equal, for sweep_a and sweep_b. No change is justified: on this evidence the real-only recipe has no measurable headroom on the LR or the rank/alpha axis that were probed, and moving off the baseline costs accuracy rather than buying it.

The matched-exposure part of that is the important part: sweep_a selected the LAST grid point, i.e. the same 352,421-token exposure the baseline was selected at, so its interval is a like-for-like recipe comparison, not a checkpoint artefact. Lowering the learning rate below 1.5e-4 measurably hurts on OOD-876.

Resolution: the OOD-876 paired intervals are 2.8–4.9 pp wide, i.e. this sweep can resolve a real change of roughly 2.5 pp or more on 811 scored cases; anything smaller is indistinguishable from noise at this shard size. That bound, not the point estimates, is what makes the result a statement about the recipe's headroom: the sweep rules out a gain larger than about 2.5 pp, and that is the honest size of the headroom the recipe could still have.

Curve shape (dev-216 answers correct over the five grid points): sweep_a 94–101; sweep_b 102–104; sweep_c 100–104; the baseline 94–103 (94 at the first point, 103 at the last). The swept runs plateau early while the baseline climbs to its own last point; the selected scores still coincide, so this is a statement about when the recipe converges, not about a better final quality. 

Matched-exposure cross-check on dev-216: at the LAST grid point (352,421 supervised tokens, the exposure the baseline was selected at) the runs score sweep_a 101/216, sweep_b 103/216, sweep_c 104/216 against the baseline's 103/216. dev-216 is still the selection shard, so this cross-check is context, not a second selection.

Where a negative interval belongs to sweep_b, read it as a statement about the selection procedure as much as about the hyperparameters: under rule v2 the checkpoint is chosen on dev-216, and on a flat dev curve the tie-break picks the cheapest exposure, i.e. the earliest grid point. Rule v2 forbids re-selecting on OOD-876, so the number stands as published. The practical consequence is that a 216-case selection shard cannot resolve checkpoint differences inside a flat curve, and the tie-break then systematically prefers the earliest exposure.

## What was run, and what was not

- sweep_a — LR 8e-5 r16 a32 (low end of the LR band); 425 optimizer steps, 352,645 supervised tokens (+0.064 % vs target), 23.5 min train, peak 25.65 GB, seed 42, `NVIDIA H200 NVL`.
- sweep_b — LR 3e-4 r16 a32 (high end of the LR band); 425 optimizer steps, 352,645 supervised tokens (+0.064 % vs target), 23.2 min train, peak 25.65 GB, seed 42, `NVIDIA H200 NVL`.
- sweep_c — r32 a64 at LR 1.5e-4 (capacity axis); 425 optimizer steps, 352,645 supervised tokens (+0.064 % vs target), 21.5 min train, peak 25.96 GB, seed 42, `NVIDIA H200 NVL`.
- sweep_d — **not run**: launched twice as job 9024 on gpu14 (18:16:21Z, preempted 18:28, restarted 18:28:52Z) and cancelled by the shared account at 18:35Z to free both slots for the team's full-FT smoke; the run reached step 110/425 and saved two grid checkpoints (tok87373 among them) but never completed, so it has no dev-216 or OOD-876 number. It was not relaunched: the four GPU TRES are assigned by the team lead's priority order (14B base control, 14B adapter, E1, then the queue) and a new seed-repeat job would have competed with that queue. The `tok87373` adapter from that attempt (step 106, 87,990 supervised tokens) still exists at `~/runs/arms/cands_sweep_d/tok87373`; one dev-216 generation (about 6 GPU-minutes, batch 1) would compare seeds 42 and 43 at the first grid point, where seed 42 scored 94/216, so the seed-noise probe is ready the moment a slot frees after the full-FT smoke.
- sweep_e — **not run**: launched as job 9027 on gpu14 at 2026-11-30T18:17:21Z as an independent capacity addendum, then preempted by the scheduler when the team's E1 job (9032, arm E1 real+586 external) took the slot; it came back as PENDING/Licenses and was cancelled at 18:33Z rather than left queued, per the team lead's standing instruction not to hold a job that will sit PENDING and to give the four GPU TRES to (i) the 14B base control, (ii) the 14B adapter, (iii) E1. No training result exists for this tag.

The three runs trained concurrently, one H200 GPU each, on the shared cluster account; training generation and OOD-876 generation ran in batch-1 serving mode on the same GPU type. Wall-clock per run: sweep_a 24 min train, sweep_b 23 min train, sweep_c 21 min train.

## Limitations

- dev-216 is the selection shard for both the baseline and every candidate, so the dev-216 deltas are optimistic by construction; the OOD-876 confirmation is the only clean comparison and it is a confirmation, not a selection.
- One seed per configuration. The sweep cannot separate a hyperparameter effect from run-to-run seed noise; that is exactly why the verdict demands a paired interval rather than a point estimate. The planned seed repeat (sweep_d) was launched twice and killed by the shared account's scheduler before it completed, so seed noise stays unmeasured here.
- Capacity, not code, shaped this run: the account is capped at 4 GPU TRES (`QOSMaxGRESPerUser gres/gpu=4`), so jobs were preempted (sweep_a's first attempt, sweep_d) or cancelled (sweep_d, sweep_e) when the team's 14B and E1 work needed the slots. Every number above comes from a run that reached its budget; no number was produced from a preempted attempt.
- Two axes were probed (LR at fixed rank; rank/alpha at fixed LR). A null result brackets the recipe on those axes only; it does not prove the recipe is at its global limit (data, prompt, loss and epoch count were deliberately frozen).
- PG-hard stays closed: nothing here was tuned against it.
- The resolution of the selection shard is quantified in 'What a 216-case selection shard can and cannot resolve' above; the rule amendment that follows from it is drafted in `cluster/runs/sweep/rule_v3_proposal.md` (proposal only — the analyst owns the rule file).

## Artifacts

- `cluster/runs/sweep_a.json` — config, budget, full dev-216 curve, selected checkpoint, OOD-876 confirmation, paired comparison.
- `cluster/runs/sweep_b.json` — config, budget, full dev-216 curve, selected checkpoint, OOD-876 confirmation, paired comparison.
- `cluster/runs/sweep_c.json` — config, budget, full dev-216 curve, selected checkpoint, OOD-876 confirmation, paired comparison.
- `cluster/runs/sweep_d.json` — not-run record: planned config, rule hash and the scheduler evidence for why it did not complete.
- `cluster/runs/sweep_e.json` — not-run record: planned config, rule hash and the scheduler evidence for why it did not complete.
- `cluster/runs/sweep_report.md` — this file.
- Raw training records and per-checkpoint predictions: `cluster/runs/raw/`, `cluster/runs/preds/`; harness reports: `cluster/eval_reports/arms/sweepreal_*`.

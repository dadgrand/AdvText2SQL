# Seed noise on the real-only baseline (B_real): seed 43 vs 42 — PARTIAL

**Status: partial by decision.** 2 of the 5 frozen grid points and no OOD-876 confirmation. This is **not** a full seed repeat and it does not replace one; it measures the seed band at the exposures that survived.

Why partial: the seed-43 training job (9046) was preempted three times by the shared account's scheduler (5:18, 15:34, 8:01 — `sacct --duplicates`) and each restart began at step 0, so only the checkpoints saved by completed training segments exist. A protected window to finish the remaining three exposures was declined because the 14B and intnew lanes are on the critical path; the two surviving exposures were evaluated with short batch-1 generation jobs instead.

## Curve (dev-216, batch 1) — what exists

| exposure (supervised tokens) | seed 42 (published) | seed 43 | Δ (43 − 42) | 95 % paired CI | discordant b/c | p |
|---|---:|---:|---:|---|---:|---:|
| 87,373 | 94/216 | 89/216 | -2.31 pp | [-6.48, +1.85] | 8/13 | 0.383 |
| 174,144 | 95/216 | 92/216 | -1.39 pp | [-5.56, +2.78] | 9/12 | 0.664 |

Missing exposures (not evaluated): 260,983, 346,944, 352,421. No flat flag is reported: a range over two points would be meaningless, and the full-curve range needs all five.

## Measured band (partial)

Over the 2 exposures available, changing only the seed moves a real-only checkpoint's dev-216 score by **up to 5 answers of 216 (2.31 pp)**. Both paired intervals contain zero, so neither difference is significant — but the *movement itself* is larger than the arm-C band: arm_C gave 3 answers / 1.39 pp, the real-only arm gives 5 answers / 2.31 pp at these two exposures. The arm-C number is therefore a **lower bound** on the seed band, not the band.

## Reproducibility of the baseline number

The baseline's selected exposure (352,421 tokens) was **not** reached by the surviving seed-43 checkpoints, so the headline reproducibility question — does B_real's selected dev-216 number (103/216) reproduce within the band — is **not answered** by this partial run. What is answered: at the two earlier exposures the seed moves the score by 5 and 3 answers (up to 2.31 pp), both directions negative and both intervals containing zero. That is a movement of the same order as the small differences the sweep was trying to resolve, and it is wider than the 3 answers the arm-C repeat suggested.

## Caveats

- Partial curve: 3 of 5 grid points missing, no OOD-876 confirmation, no flat flag. Any continuation must be a separate task that adds the missing exposures; this record is not reopened.
- One extra seed is a two-point estimate of a variance, not a distribution.
- dev-216 is the selection shard; the paired pointwise comparisons above are the clean read, and OOD-876 would be confirmation only in a full run.
- Diagnostic seed repeat, not an arm: it does not enter the sweep's four-run budget and does not change the B_real row of the main table.

# Full FT 7B (real-only) vs LoRA B_real vs 7B base

- run: `FullFT_7b_real` - 7B full fine-tune, real native-PG rows only (matched counterpart of B_real LoRA)
- method: full FT (all parameters), plain module on one GPU (no sharding); bitsandbytes Adam8bit(betas=(0.9,0.95), eps=1e-8, wd=0.0)
- budget: realised 352,645 supervised tokens vs target 352,421 (+0.06 %, inside the 2 % gate), 425 optimizer steps, 1.6537 epochs

## Checkpoint curve (dev-216, selected on this shard)

| token point | checkpoint | supervised tokens | dev-216 EX |
|---|---|---|---|
| 87,373 | tok87373 | 87,561 | 101/216 (46.76 %) |
| 174,144 | tok174144 | 174,146 | 107/216 (49.54 %) |
| 260,983 | tok260983 | 261,680 | 97/216 (44.91 %) |
| 346,944 | tok346944 | 346,974 | 93/216 (43.06 %) |
| 352,421 | tok352421 | 352,645 | 97/216 (44.91 %) |

- curve range 14 answers, flat = False; selected **tok174144** (earlier point leads the largest exposure by 10 answers (>= 4): select it)
- label: developed on dev-216, so these numbers are optimistic by construction; OOD-876 is confirmation only, PG-hard stays closed

## Arm results (own EX, same harness)

| arm | dev-216 | OOD-876 |
|---|---|---|
| full FT 7B (selected checkpoint) | 107/216 = 49.54 % | 621/811 = 76.57 % |
| B_real LoRA (same data, same budget) | 103/216 = 47.69 % | 649/811 = 80.02 % |
| 7B base (no fine-tuning) | 87/216 = 40.28 % | 574/811 = 70.78 % |

- provenance: every arm's EX above is produced by the same harness on the same shard; the base control uses the batch-1 file (`runA_{dev217,ood876}_b1.json`), so its OOD-876 count here (574/811) is 3 questions below the earlier published 577/811 that came from the batch-8 file (the t20 batch-shape sensitivity). The paired comparisons below pair the same batch-1 file on both sides.

## Headline comparisons

| shard | comparison | delta (pp) | 95 % paired bootstrap | discordant b/c | exact McNemar p |
|---|---|---|---|---|---|
| dev216 | B_real | +1.85 | [-3.70, +7.41] | 20/16 | 0.6177 |
| dev216 | A_base | +9.26 | [+3.24, +15.74] | 35/15 | 0.0066 |
| dev216 | B_real_vs_A_base | +7.41 | [+0.93, +13.89] | 35/19 | 0.04022 |
| ood876 | B_real | -3.45 | [-5.92, -1.11] | 35/63 | 0.006093 |
| ood876 | A_base | +5.80 | [+2.84, +8.75] | 97/50 | 0.0001314 |
| ood876 | B_real_vs_A_base | +9.25 | [+6.41, +12.21] | 112/37 | 5.794e-10 |

### Answer to the wave-1F question

- switching the **method** (LoRA -> full FT) at identical data and budget moves dev-216 by +1.85 pp (95 % CI [-3.7, 7.41], McNemar p=0.618): the interval contains zero, so the method is a tie on this shard
- switching the **data** (base -> real-only fine-tune) moves dev-216 by +7.41 pp for LoRA (CI [0.93, 13.89], p=0.0402) and +9.26 pp for full FT (CI [3.24, 15.74], p=0.0066)
- reading: at this budget the real-data effect (+7 to +9 pp) is several times the method effect (+1.9 pp, interval through zero)

### Curve shape

- full FT dev-216 curve: 101 -> 107 -> 97 -> 93 -> 97 over the frozen token grid; peak at 174,144 supervised tokens, i.e. 14 answers of range
- the late checkpoints degrade at constant LR 5e-6 without decay, while the LoRA control's curve is monotone (94 -> 95 -> 100 -> 102 -> 103): full FT at this budget wants the earlier exposure or an LR schedule; the rule's selection therefore lands on the earlier point, and the run's headline number is that selected checkpoint, not the end of training

### Eligibility gates (rule v4 §3)

- ordinary-validation gate (dev-216, at most 2 questions lost vs the matched control): full FT is +4 questions over B_real, so the gate passes
- serving budget gate: p95 latency measured at 1.54 s per case in batch-1 mode; the control's p95 was not measured on the same node under the same load, so this gate is **reported, not verified** - it needs one matched serving measurement before the arm can be called eligible

- full FT on dev-216: 107/216 = 49.54 % EX (Wilson [0.4293598588951473, 0.5615426760035139])

## Cost

- allocation time, one-GPU seconds (**nothing double-counted**): training 1209 s, checkpoint writes 74 s, generation inside the training job 1757 s, load/tokenisation 73 s -> job 9068 = 3114 s (0.86 GPU-h)
- follow-up job 9057 (failed attempt (cancelled: serving ran without a KV cache), CANCELLED by 1600400315): 383 s = 0.11 GPU-h
- follow-up job 9088 (selected-checkpoint OOD-876 serving, COMPLETED): 927 s = 0.26 GPU-h
- **total 1.23 GPU-h** for the whole arm including the failed attempt; the earlier 0.86 GPU-h was the wall clock of the training job (it already contained the interleaved serving) and 1.37 added that serving again; the split above replaces both
- training 1209 s = 0.34 GPU-h (median 2.83 s/step), peak VRAM 91.7 GB allocated / 95.5 GB reserved; wall clock including the interleaved serving pauses 3092 s
- checkpoint writes 74 s for five bf16 checkpoints (15.2 GB each), batch-1 generation 1757 s for 1,961 cases (5 x dev-217 + OOD-876 at the end point)
- full model+optimizer resume NOT measured: the 2-GPU slot never opened (job 9056 stayed pending on GPU availability), and the 8-bit optimizer was run single-GPU by design. The checkpoint cost that was measured is the bf16 checkpoint write (save_seconds per grid point).

## Pending

- **macro EX over the 168 internal_new families**: pending - the scorer (cluster/score_internal.py, t14) exists, but the internal_new set is being re-pinned by the analyst (t16) and the five-arm internal_new inference is theirs; dev-216 is not a substitute and no macro-EX number is claimed here. The run's predictions are stored per checkpoint, so the re-score needs no new GPU work.

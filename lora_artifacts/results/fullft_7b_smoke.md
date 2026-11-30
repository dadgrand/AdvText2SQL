# Full FT 7B smoke - cost report (t7, wave 1F)

Generated from: ws1_8bit_9044.json, ws1_8bit_lr1e-5_9050.json, ws1_fp32_9044.json

## Recipe

- model Qwen2.5-Coder-7B-Instruct (7.616 B params), full FT
- measured configurations: fp32-master AdamW on 1 GPU (measured, no headroom), 8-bit AdamW on 1 GPU (measured, recommended), FSDP2 2 GPUs (not_measured)
- fp32 master weights, bf16 compute, fp32 gradient reduction; AdamW betas=(0.9,0.95) eps=1e-8 wd=0.0
- gradient checkpointing on, use_cache off, completion-only loss, seq 2048, global batch 16 (micro 1 x accum 8 x 2 ranks)
- data: real rows only (native_pg_gold), 4,112 rows; 213,573 supervised tokens per epoch; budget 352,421 tokens = 6,800 samples = 425 optimizer steps = 1.654 epochs

## Measured

- step time: **3.57 s** median (3.74 s mean, first step 3.69 s, steady state from step 5) on 1 GPU(s), global batch 16
- throughput: 230.3 supervised tokens/s, 2,719 input tokens/s (all ranks)
- peak VRAM per rank: **allocated [91.66] GB**, reserved [92.27] GB of a 150.1 GB H200 NVL
- one-card probe (adam8bit): allocated [91.66] GB / reserved [92.27] GB, median step 3.52 s, 246.2 supervised tok/s
- one-card probe (fp32_master_adamw): allocated [130.64] GB / reserved [148.32] GB, median step 5.06 s, 173.2 supervised tok/s
- checkpoint: full model+optimizer save/resume **not measured** (the 2-GPU job never got two cards); model-only save 109.65 s for 30.46 GB (~280 MB/s on cephfs) and load 39.74 - these bound a full save of the 8-bit configuration at ~45 GB
- parameters with gradients (start/middle/end): every parameter of the first, middle and last third of the decoder got a non-zero gradient at step 1 (start_layers 99.9987 %, middle_layers 99.9986 %, end_layers 99.9991 %, lm_head 99.9998 %); the whole-model figure is 92.89 % because `embed_tokens` is sparse by construction (0.60 % of its rows appear in a batch)
- token-weighted loss across ranks / unequal microbatches: **passed at ws=2** (source `logs/all_9049.log (job wrote no JSON: killed after the parity block)`): the same 16 sequences in three rank assignments give one weighted loss (0.339600, spread 0.00e+00) and the global gradient norm agrees to 4.00e-04, while the naive mean-over-ranks loss moves by 0.0124 when the per-rank supervised-token counts change ([[343, 311], [182, 472], [182, 472]])
- world size: measured [1]; 2->4 not run, 4->2 not run

## LR decision

- rule: lowest internal-dev CE (internal_valid, teacher-forced, completion-only, token-weighted) after equal optimizer steps; ties broken by the lower row-unweighted CE
- lr 5e-06 (bitsandbytes Adam8bit, ws1): final train loss 0.1478, dev CE 0.24473093727489606 (curve [(10, 0.2781), (20, 0.2447)])
- lr 1e-05 (bitsandbytes Adam8bit, ws1): final train loss 0.1565, dev CE 0.25461844558742047 (curve [(10, 0.266), (20, 0.2546)])
- winner by the pre-registered rule: **5e-06** (dev-CE margin 0.009888)
- caveat, stated before the decision is used: the two curves cross (1e-5 leads at step 10, 5e-6 at step 20), so a 20-step smoke ranks them but does not separate them robustly; treat 5e-6 as the provisional value for the full run and confirm it on the token grid

## Budget at 352,421 supervised tokens

| basis | GPUs | steps | step s | train GPU-h | +ckpt/eval | total GPU-h |
|---|---|---|---|---|---|---|
| ws1_8bit_9044.json | 1 | 425 | 3.57 | 0.42 | 0.27 | 0.69 |
| ws1_8bit_lr1e-5_9050.json | 1 | 425 | 3.52 | 0.42 | 0.27 | 0.69 |

- 14B on 4 GPUs (comm factor 1.0): 3.57 s/step, 1.69 GPU-h, ~58 GB state per rank -> fits one node: per-rank state ~58 GB + bf16 copy + activations < 140 GB card
- 14B on 4 GPUs (comm factor 1.15): 4.11 s/step, 1.94 GPU-h, ~58 GB state per rank -> fits one node: per-rank state ~58 GB + bf16 copy + activations < 140 GB card


## Capacity at measurement time

- the account could run 2 of 16 H200s; both nodes reported `gres/gpu=8` allocated, the other 14 cards belonged to other accounts whose jobs SLURM hides (`PrivateData=jobs`)
- 4 licences per GPU, pool of 16; a 2-GPU job needed 8 licences *and* two cards on one node at the same time
- sinfo -N -o %G prints the GRES *type* (gpu:h200:8), not the free count; free CPUs/RAM say nothing about free GPUs

## Verdict

**GO** - 0.69 GPU-hours (~0.42 h wall clock on 1 GPU; ~0.21 h if the step time halves on two cards, which was not measured). Rule: a run is affordable if it fits in < 12 GPU-hours (half a day of the 16-licence pool) and inside one node's memory.

14B full FT (not run here, per the task): anchored on the measured 7B numbers, 4 GPUs in one node are enough - 14.5 B params need ~58 GB of fp32-master + gradient + AdamW state per rank, plus ~7 GB of bf16 weights and activations, well inside 143.8 GiB; the projected cost is 1.94 GPU-hours of training at the measured per-GPU throughput. The binding constraint is capacity: this account can currently obtain at most two cards at a time.


## How it was measured

Code: `cluster/fullft_smoke.py` (FSDP2 full-shard trainer with a token-weighted reduction, parity mode, DCP save/load) driven by `cluster/run_fullft_smoke.sbatch`; results pulled by `cluster/fetch_fullft.py`, report built by `cluster/report_fullft_smoke.py`. A 2-rank CPU/Gloo self-test of the same code path (tiny Qwen2, DCP round trip, odd dev row count) was run before every GPU submission.

```
STAGE=ws1      sbatch --gres=gpu:h200:1 --mem=64G --export=ALL run_fullft_smoke.sbatch
STAGE=lr1e-5-8bit sbatch --gres=gpu:h200:1 --mem=64G --export=ALL run_fullft_smoke.sbatch
STAGE=all      sbatch -w gpu14 --gres=gpu:h200:2 --mem=100G --export=ALL run_fullft_smoke.sbatch   # queued, blocked on GPU availability
```

Stage JSONs: `ws1_8bit_9044.json`, `ws1_8bit_lr1e-5_9050.json`, `ws1_fp32_9044.json`
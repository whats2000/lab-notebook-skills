# Experiments — Lab Notebook

Entries are recorded after a cell or experiment finishes and its metrics
are committed. Wrong numbers found later are corrected in place against
the actual run artifacts (strikethrough → corrected, with a date and a
pointer to the artifact); the prior text is otherwise append-only. The
goal is current accuracy of the journal, not strict immutability.

## Pipeline Evolution (running summary)

| Date       | Experiment           | Headline metric  | Δ vs previous |
|------------|----------------------|------------------|---------------|
| 2026-02-04 | exp00_baseline       | val/acc 0.781    | (anchor)      |
| 2026-02-11 | exp01_lr_sweep       | val/acc 0.793    | +0.012        |
| 2026-02-19 | exp02_aug_strength   | val/acc 0.788    | -0.005        | <!-- e02b corrected 0.790→0.791 on 2026-03-04; headline unchanged -->
| 2026-03-02 | exp03_loss_reweight  | val/acc 0.802    | +0.014        |

---

## exp00_baseline — 2026-02-04

**Goal.** Establish a reproducible baseline before any tuning.

**Hypothesis.** A vanilla ResNet-18 with the default optimizer should reach
~0.78 val/acc on this dataset; we want a number to compare against.

**Method.** Single cell `e00a/`. No variants. Default config from `train.py`.

**Results.**

| Cell  | val/acc | val/loss | epochs to best |
|-------|---------|----------|----------------|
| e00a  | 0.781   | 0.612    | 22             |

**Key findings.**
- Baseline reproduces across 3 seeds within ±0.004.
- Run takes ~38 min on one A100 — small enough to iterate on.

**Failed variants.** None.

**Conclusion / shipped?** Anchor recorded. No code changes.

**Files.** `experiments/exp00_baseline/e00a/`.

---

## exp01_lr_sweep — 2026-02-11

**Goal.** Find a learning-rate that cleanly beats the baseline.

**Hypothesis.** The default 1e-3 is too high; warmup + 5e-4 should give
~0.79 val/acc.

**Method.** Five cells varying base LR; fixed seed, fixed epochs, fixed aug.

**Results.** (control = e01a, baseline LR.)

| Cell  | base LR | val/acc | val/loss | notes               |
|-------|---------|---------|----------|---------------------|
| e01a  | 1e-3    | 0.781   | 0.612    | control             |
| e01b  | 5e-4    | 0.793   | 0.594    | best                |
| e01c  | 2e-4    | 0.789   | 0.598    |                     |
| e01d  | 1e-4    | 0.776   | 0.621    | underfits           |
| e01e  | 2e-3    | 0.704   | 0.851    | diverges at epoch 6 |

**Key findings.**
- 5e-4 is a clear win; the curve is flat between 5e-4 and 2e-4.
- 2e-3 diverges — confirms the prior intuition that the default LR is on
  the edge.

**Failed variants.**
- **e01d (1e-4):** underfits visibly. **Why:** epoch budget too small for
  a halved LR; the model is still on the descending side of the loss
  curve at the cutoff. Re-running with longer schedule would be
  informative but is out of scope for this sweep.
- **e01e (2e-3):** diverges. **Why:** loss explodes from epoch 6 — gradient
  norms balloon. Default warmup is 500 steps; doubling LR without
  doubling warmup is the prime suspect. Not pursued — 5e-4 already wins.

**Conclusion / shipped?** Default LR in `train.py` updated to 5e-4
(separate PR). Cell e01b is the new anchor for downstream experiments.

**Files.** `experiments/exp01_lr_sweep/e01[a-e]/`.

---

## exp02_aug_strength — 2026-02-19

**Goal.** Test whether stronger augmentation closes the train/val gap.

**Hypothesis.** RandAugment magnitude 9 (vs current 5) should improve
val/acc by ~0.01 by reducing overfitting.

**Method.** Three cells varying RandAugment magnitude on top of e01b's LR.

**Results.**

| Cell  | RA mag | val/acc | val/loss | train/val gap |
|-------|--------|---------|----------|---------------|
| e02a  | 5      | 0.793   | 0.594    | 0.071         |
| e02b  | 7      | ~~0.790~~ **0.791** | 0.601    | 0.052         |
| e02c  | 9      | 0.788   | 0.604    | 0.041         |

**Key findings.**
- Stronger aug **does** close the gap as predicted, but val/acc gets
  slightly *worse*, not better. The gap was a feature, not a bug, on
  this dataset.

**Failed variants.**
- **e02c (mag 9):** loses 0.005 val/acc vs control. **Why:** stronger aug
  destroys class-discriminative features in this dataset (small inter-class
  variation; the model needs the fine-grained pixel cues that RA at
  magnitude 9 erases). Hypothesis-disconfirming result; do not raise
  RA magnitude further.

**Conclusion / shipped?** Nothing shipped. Hypothesis disconfirmed.

**Files.** `experiments/exp02_aug_strength/e02[a-c]/`.

---

## exp03_loss_reweight — 2026-03-02

**Goal.** Address the class imbalance flagged in exp00 analysis.

**Hypothesis.** Inverse-frequency reweighting on the loss should improve
minority-class recall by ~0.05 with negligible overall val/acc cost.

**Method.** Four cells: control + three reweighting strengths.

**Results.**

| Cell  | reweight α | val/acc | minority recall | majority recall |
|-------|------------|---------|-----------------|-----------------|
| e03a  | 0          | 0.793   | 0.612           | 0.831           |
| e03b  | 0.5        | 0.798   | 0.671           | 0.825           |
| e03c  | 1.0        | 0.802   | 0.704           | 0.819           |
| e03d  | 2.0        | 0.781   | 0.741           | 0.771           |

**Key findings.**
- α=1.0 is the sweet spot: minority recall up 0.092, overall val/acc up
  0.009.
- α=2.0 over-corrects.

**Failed variants.**
- **e03d (α=2.0):** majority recall drops 0.060. **Why:** the loss is
  dominated by minority examples once α exceeds the empirical class-ratio
  imbalance (~1.7 in this dataset), so the model trades majority for
  minority. Predictable in hindsight; the dataset's imbalance ratio
  should be the upper bound on α.

**Conclusion / shipped?** α=1.0 reweighting integrated into `train.py`.
Cell e03c is the new anchor.

**Files.** `experiments/exp03_loss_reweight/e03[a-d]/`.

---

## exp02_aug_strength — correction — 2026-03-04

While writing up exp03, re-checked `experiments/exp02_aug_strength/e02b/results.json`
and found the val/acc value transcribed into the 2026-02-19 entry was
0.790; the artifact reports **0.791**. A transcription typo, not a re-run.

Fixed in place: the e02b row above now shows ~~0.790~~ **0.791** with
the original value struck through so the trail of belief is visible. The
Pipeline Evolution headline (0.788, from e02a — the control) was not
affected. Qualitative conclusion (stronger aug does not help on this
dataset) is unchanged.

Source: `experiments/exp02_aug_strength/e02b/results.json` (sha
`a3f1c8d`).

---

# Protocol Freeze v2c.1: Addendum to v2c (learning rate)
Date: 2026-11-28
Status: Addendum to PROTOCOL_FREEZE_v2c_25112026.md. Amends v2c §4.3 (learning rate) only. Written after
M1/M2 were trained with the original setting and BEFORE any MPI, accuracy, calibration or other
research outcome was computed or examined from any predictions.

## 1. Observation that triggered the review (clean validation only)
With the v2c settings (AdamW, learning rate 1e-3), the epoch with the lowest clean validation loss was
the first epoch (index 0) in most runs: median best epoch 0 for M1 and M2-V (M2-V: 0 in at least 75% of
the 25 fold x seed runs), median 3 for M2-A (training log: results/training_log_v2c_20261128-1738.csv).
A best checkpoint on the boundary of the searched range means the optimum of the validation loss is not
resolved by the per-epoch checkpoints.

This observation justifies reviewing the learning rate. It does not prove that 1e-3 is too large: an
early best epoch can also reflect model capacity, sample size, validation-loss fluctuation, or a
combination of these factors. The only information used for this decision is the clean validation loss
of the intended-emotion task, which is unrelated to the research outcomes.

## 2. Single pre-announced change
- Learning rate 1e-3 -> 1e-4, for ALL three trained models (M1, M2-A, M2-V), so that the models are
  compared under identical training settings.
- Everything else is unchanged: architectures, AdamW, weight decay 1e-2, batch size 64, maximum 100 epochs,
  early stopping on clean validation loss with patience 10, the validation-actor split per fold, the
  outer folds, the seeds, the evaluation conditions and the PoE prior correction.
- No further change will be made. If the best epoch is again often 0 (or reaches the maximum of 100),
  the learning rate is not changed again; this is reported as an optimisation limitation.

## 3. Primary and sensitivity analyses
- Primary (after this amendment): predictions trained with learning rate 1e-4 (version v2c.1_lr1e-4).
  H1 and H2 are the confirmatory tests on M1 from this version.
- Sensitivity: predictions trained with the original learning rate 1e-3 (version v2c_lr1e-3), kept
  unchanged. H1 and H2 trend contrasts are computed for this version separately and reported as a
  sensitivity analysis to the training setting, without confirmatory status.
- Both versions use exactly the same test actors, folds, seeds and evaluation conditions.
- If the two versions agree in direction, this is reported as robustness evidence; if they differ, the
  dependence on the training setting is reported explicitly.

## 4. Files
- Original predictions are kept and renamed, never overwritten:
  predictions_v2c/predictions_v2c_lr1e-3.npz and predictions_v2c/train_log_lr1e-3.csv.
- New predictions: predictions_v2c1/predictions_v2c.1_lr1e-4.npz and train_log_lr1e-4.csv.
- The analysis notebook is not opened, and no outcome is computed, until the new predictions have been
  saved and structurally verified on Drive.

## 5. Unchanged
All other parts of v1-v2c, including the deviation rule.

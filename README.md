# cremad-thesis

Code, frozen protocols and results for the master's thesis **"Reliability-Dependent Modality Preference of Multimodal Models under Cross-Modal Conflict"** (Data Science & AI), based on the CREMA-D audio-visual emotion dataset.

> Status: analysis complete (last results commit: 2026-12-09); thesis writing in progress.
> The repository is a **research log as well as code**: protocols are frozen with dates and hashes *before* the analysis they govern, and every deviation is recorded.

## 1. What the study asks

Do multimodal emotion models shift their preference between the face-perceived and the voice-perceived emotion when one input becomes less reliable?

- **Conflict** is taken from human perception, not constructed: a clip is in *strict conflict* when raters who only heard it and raters who only saw it chose different (non-neutral) emotions; *agree* clips are those where both groups chose the same emotion. Primary sample: 661 strict + 1,593 agree clips (2,254; 91 actors).
- **Degradation** is applied to one modality at a time in four graded steps (s1-s4): pink noise on audio (SNR 20 / 14.5 / 4.5 / -4.5 dB), Gaussian blur on a fixed face crop.
- **Models** use frozen encoders (HuBERT-Base for audio, DINOv2 ViT-B/14 for video) and small fusion heads: **M1** (concatenation + MLP, primary), **M2** (two unimodal experts combined by a prior-corrected product of experts, sensitivity), **M3** (per-modality diagnostic heads, adequacy gate only).
- **Outcome:** MPI = log p(FaceVote) - log p(VoiceVote), computed per seed from the six-class output (floor 1e-6) and averaged over 5 seeds. Positive = more support for the face-perceived emotion.
- **Hypotheses:** H1 audio degradation raises MPI; H2 visual degradation lowers MPI (linear-trend contrast, mixed model, Holm correction across H1/H2).

## 2. Results at a glance

Numbers are copied from `WORKLOG.md` and the files in `results/`; see those for full tables.

| Layer | Finding |
|---|---|
| Adequacy gate (M3, clean) | Passed: audio BAcc 0.544 (CI 0.526-0.561), visual 0.517 (CI 0.491-0.541); threshold 0.30 |
| Clean preference | Mean MPI at s0 = 1.01 (model favours the face-perceived emotion) |
| **H1** (audio, confirmatory) | Not supported: contrast -0.619, SE 0.380, p = 0.103 (direction opposite to prediction) |
| **H2** (visual, confirmatory) | Supported: contrast -0.874, SE 0.139, Holm p < 0.001 |
| Robustness of H2 | Same direction under actor bootstrap, all 5 seeds, lr 1e-3 and the PoE model |
| Secondary (pre-specified) | Align rates, RQ2 interaction, RQ3 performance and RQ4 human comparison: descriptive, see `WORKLOG.md` |
| Post-hoc (E1-E5) | Exploratory only: degraded audio is confidently wrong and collapses towards SAD, so the H1 null is not a clean test of reliability weighting |

Results are labelled **confirmatory**, **pre-specified secondary/sensitivity** or **post-hoc exploratory** in `WORKLOG.md` and in the `stage` column of `results_log.csv`.

## 3. Repository layout

```
protocol/       Dated protocol freezes and addenda (v1 ... v2c.1)
notebooks/      Colab notebooks, in pipeline order (section 5)
data_frozen/    Frozen sample definition: eligibility_v1_1.csv, frozen_cells_v1.csv, d2_all_clips_v1.csv
qc/             Media and face QC tables
results/        Every kept output, named <name>_<protocol>_<timestamp>.csv|json
preds/          Out-of-fold prediction array (oof_all.npz)
lit/            Targeted literature audit
results_log.csv One row per saved result: protocol, stage, file, sha256 prefix, seed, input hashes, note
WORKLOG.md      Dated record of decisions, results and deviations
```

## 4. Protocol history

| Freeze | Date | Content |
|---|---|---|
| v1 | 2026-10-28 | Conflict definition, strict vs agree, weighting, folds |
| v1.1 | 2026-11-06 | Exclusions (E1 documented defects, E2 duration mismatch), primary sample |
| v1.2 | 2026-11-07 | Outcomes and hypotheses |
| v2a, v2a.1 | 2026-11-07 | Degradation design and pilot rules, audio reference power |
| v2b | 2026-11-09 | Final severity levels |
| v2c | 2026-11-18 / 2026-11-25 | Encoders, models, training, diagnostics |
| v2c addendum | 2026-11-25 | Pre-MPI sensitivity analyses and limitations (`PROTOCOL_ADDENDUM_v2c1_25112026.md`) |
| v2c.1 | 2026-11-28 | Learning rate 1e-3 to 1e-4, written before any outcome was computed |

Note: the file `PROTOCOL_ADDENDUM_v2c1_25112026.md` and the protocol `PROTOCOL_FREEZE_v2c.1_28112026.md` are two different documents. `PROTOCOL_FREEZE_v2c_DRAFT_18112026.md` is a draft kept for the record and has no binding status.

The 25 Nov document governs all reported results; the 18 Nov document governed a first training pass whose outputs were inspected before the 25 Nov document was issued (see `WORKLOG.md`, 2026-11-25).

**Deviation rule.** Anything decided after model outputs were seen is reported as a deviation, with the original analysis reported alongside it.

## 5. Pipeline and reproduction

The notebooks run in Google Colab with Google Drive mounted. Paths use `BASE = /content/drive/MyDrive/thesis/cremad`. Each notebook starts with the same helper cell (Drive mount, `save_result`, `sha`) so that outputs get a timestamp and a log row.

| Order | Notebook | Purpose |
|---|---|---|
| 0 | `DatasetTesting` | Dataset checks and QC (decoding, duration, face detection) |
| 1 | `Pilot_v2a_audio`, `Pilot_v2a_visual` | Degradation calibration (probes) before the main models |
| 2 | `Main_v2c_audio_embeddings` | HuBERT-Base layer-wise embeddings, clean and s1-s4 |
| 3 | `Main_v2c_visual_embeddings` | DINOv2 CLS embeddings, clean and s1-s4 |
| 4 | `Main_v2c_M3_gate` | Adequacy gate and model-side manipulation check R_model |
| 5 | `Main_v2c_train_predict` | Train M1/M2 (5 folds x 5 seeds), save predictions |
| 6 | `Main_v2c_analysis` | H1/H2, robustness, secondary and post-hoc analyses |

`Extract_Features_v2c` and `Train_v2c` are earlier versions of steps 2-5 and are kept for the record.

**Requirements.** Python 3 with PyTorch, `transformers`, `scikit-learn`, `statsmodels`, `scipy`, `pandas`, `numpy`, OpenCV and MediaPipe (face boxes). Versions used for each extraction run are saved in `results/*_env_*.json`. A GPU (Tesla T4) was used for extraction; training of the small heads runs on CPU.

**Not in the repository**
- The CREMA-D data. Obtain it from the dataset authors (Cao et al., 2014). The study used a mirror whose files were checked against the metadata and the official README (see `WORKLOG.md`, 2026-11-05). CREMA-D is released under the Open Database License 1.0 (contents under the Database Contents License 1.0). The tables in `data_frozen/` are derived from its human ratings and are shared under the same ODbL 1.0, with attribution to Cao et al. (2014).
- Embedding files (`features_v2c/` from the first pass and `embeddings_v2c/` from the final pipeline); they are large and live on Drive. Their sha256 are recorded in `results/embedding_file_hashes_*`.

**Predictions in the repository.** The final predictions are in `predictions/predictions_v2c.1_lr1e-4.npz`. `preds/oof_all.npz` holds out-of-fold probabilities from the first training pass (`notebooks/archive/Train_v2c.ipynb`, protocol v2c of 18 Nov); it is kept for the record and is not used for any reported result.

## 6. Integrity and reproducibility checks

- Every kept result goes through `save_result()` and gets a row in `results_log.csv` with the protocol version, stage, a sha256 prefix and the hashes of its inputs.
- Protocol files are hashed when frozen (`results/freeze_hashes_*`). The repository snapshots are pushed from Colab, so the Git history gives an independent timestamp.
- The confirmatory analysis was run once, as pre-specified. Code-only fixes made before any number was shown are logged in `WORKLOG.md`.
- A secret scan of the notebooks found no tokens (checked 2026-12-17).

## 7. Known limitations

- The audio degradation (pink noise) reaches the HuBERT representation, but strongly degraded audio is classified confidently and wrongly (mostly SAD). This makes the H1 result hard to interpret as reliability weighting (post-hoc analyses E1-E5).
- Results are limited to this encoder pair and these fusion heads. DINOv2 is not face- or emotion-specific.
- The clipping guard of the audio operator was triggered more often in the analysis population than in all eligible clips; this is reported as a limitation.
- RQ2 used weighted least squares with actor-clustered errors because the mixed-model library does not support observation weights (documented deviation).
- Post-hoc analyses are exploratory and are not tests.

## 8. Citing

Cao, H., Cooper, D. G., Keutmann, M. K., Gur, R. C., Nenkova, A., & Verma, R. (2014). CREMA-D: Crowd-sourced emotional multimodal actors dataset. *IEEE Transactions on Affective Computing, 5*(4), 377-390.

Thesis citation: to be added after submission. **Licences:** the code in this repository is released under the MIT licence (see `LICENSE`); the derived data tables in `data_frozen/` are under ODbL 1.0 (see above).

## 9. Contact

GitHub: `MinaTayebi03`

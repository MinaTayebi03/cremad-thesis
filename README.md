# cremad-thesis

Code, frozen protocols and results for the master's thesis **"Reliability-Dependent Modality Preference of Multimodal Models under Cross-Modal Conflict"** (Data Science & AI), based on the CREMA-D audio-visual emotion dataset.

> Status: analysis complete. The state submitted with the thesis is the release tag `thesis-submission`.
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

Results are labelled **confirmatory**, **pre-specified secondary/sensitivity** or **post-hoc exploratory** in `WORKLOG.md`; `results_log.csv` has the coarser `stage` column (confirmatory / exploratory).

## 3. Repository layout

```
cremad-thesis/
├── README.md            This file
├── LICENSE              MIT licence (code)
├── requirements.txt     Package versions used
├── WORKLOG.md           Dated record of every working step, decision, result and deviation
├── results_log.csv      One row per saved result (see below)
├── protocol/            Frozen protocols and addenda (text, dated)
├── data_frozen/         Frozen sample definition (derived tables, no media)
├── qc/                  Media and face quality-control tables
├── notebooks/           Colab notebooks in pipeline order
│   └── archive/         Earlier versions kept for the record
├── predictions/         Final model probabilities (used for all reported results)
├── preds/               Predictions of the first training pass (not used for results)
├── results/             Every kept output file, with timestamp in its name
└── lit/                 Targeted literature audit (working document)
```

### 3.1 `protocol/`
One text file per freeze, named `PROTOCOL_FREEZE_<version>_<DDMMYYYY>.md`. Each freeze was written before the analysis it governs. Sec. 4 lists what each one fixes. The file `PROTOCOL_ADDENDUM_v2c1_25112026.md` holds the sensitivity analyses and limitations that were fixed before any MPI was computed.

### 3.2 `data_frozen/`
Derived from the CREMA-D human ratings; contains no audio or video.

| File | Rows | Content |
|---|---|---|
| `d2_all_clips_v1.csv` | 7,442 | All clips: human votes (`voice`, `face`, `mm` with agreement levels), `actor`, `intended` emotion, `intensity`, category `cat` (agree / strict / ...), and the cross-validation `fold` (GroupKFold(5) by actor) |
| `eligibility_v1_1.csv` | 7,442 | Eligibility flags per clip: exclusions E1 (documented defects) and E2 (duration mismatch), QC flags, `primary_v1_1`, weights `w_v1`, `w_v1_1` |
| `frozen_cells_v1.csv` | 2,283 | The v1 conflict/agree sample with stratum and weight `w` |

`frozen_cells_v1.csv` is the original v1 sample (2,283 clips). The final analysis population follows the v1.1 eligibility rules and is the set of rows of `eligibility_v1_1.csv` with `primary_v1_1 == True`: 2,254 clips (661 strict-conflict, 1,593 agree; 91 actors), with weights in `w_v1_1`.

### 3.3 `qc/`
`qc_media_v1.csv` (duration, frame rate, RMS, clipping fraction, flags per clip) and `qc_face_v1.csv` (face-detector hits and face area per clip).

### 3.4 `notebooks/`
See Sec. 5. All notebooks are Colab notebooks. Outputs are those of the original runs.

### 3.5 `predictions/` and `preds/`
`predictions/predictions_v2c.1_lr1e-4.npz` contains all final probabilities used in the thesis:

| Key | Shape | Meaning |
|---|---|---|
| `files` | (7364,) | Clip IDs |
| `conditions` | (9,) | `clean`, `A_s1`..`A_s4` (audio degraded), `V_s1`..`V_s4` (visual degraded) |
| `seeds` | (5,) | Seed index |
| `classes` | (6,) | ANG, DIS, FEA, HAP, NEU, SAD |
| `M1`, `M2A`, `M2V`, `M2_PoE` | (5, 9, 7364, 6) | Class probabilities per seed, condition, clip |

Each clip's probabilities come from the model of the fold in which the clip's actor was in the test set (out-of-fold). `preds/oof_all.npz` is the same kind of output from the first training pass (protocol of 18 Nov) and is not used for any reported result.

```python
import numpy as np
z = np.load("predictions/predictions_v2c.1_lr1e-4.npz", allow_pickle=True)
p = z["M1"][:, list(z["conditions"]).index("A_s3")]   # (seeds, clips, classes)
```

### 3.6 `results/`
File names follow `<name>_<protocol version>_<YYYYMMDD-HHMM>.<csv|json|png|pdf>`. Main groups:

| Name starts with | Content |
|---|---|
| `H1_H2_confirmatory`, `H1_H2_robustness`, `H1_H2_sensitivity` | Confirmatory contrasts and their robustness / sensitivity analyses |
| `MPI_level_CI`, `S3_align_rates` | MPI by condition with intervals; align rates |
| `RQ2_*`, `RQ3_*`, `RQ4_*` | Secondary questions (intact support, intended-emotion performance, human comparison) |
| `posthoc_E1`..`posthoc_E5` | Post-hoc exploratory analyses |
| `m3_diagnostic_gate`, `model_gate_and_diagnostics`, `clean_performance_all_clips` | Adequacy gate and clean-condition performance |
| `training_log_lr1e-4_*`, `training_log_v2c_*` | Per fold/seed: set sizes, best epoch, validation loss (final run; lr 1e-3 sensitivity run) |
| `Figure3_*`, `Figure4_*` | Thesis figures (PNG and PDF) |
| `pilot_audio_*`, `pilot_visual_*`, `audio_vad_*`, `visual_*check*`, `visual_face_boxes_*` | Degradation calibration pilots |
| `audio_embedding_*`, `visual_embedding_*`, `feature_extraction_sanity_*` | Extraction sanity checks and package versions (`*_env_*.json`) |
| `freeze_hashes_*`, `late_hash_registration_*`, `embedding_file_hashes_*` | sha256 of protocol files and embedding files |
| `fold_counts_*`, `label_structure_*`, `guard_rate_*` | Sample and operator checks |

Several files with the same name and different timestamps are repeated runs. The log tells which one counts.

### 3.7 `results_log.csv`
One row per saved result: `timestamp, protocol, stage, name, file, sha, seed, inputs, note`. `stage` is `confirmatory` or `exploratory`; the finer labels (secondary, sensitivity, post-hoc) are given in `note` and in `WORKLOG.md`. `sha` is a sha256 prefix of the file; `inputs` lists the hashes of the input files.

### 3.8 `WORKLOG.md`
Chronological log. Read it to see why a step was taken and which results were seen when.

## Quick start

1. Clone: `git clone https://github.com/MinaTayebi03/cremad-thesis.git` and `cd cremad-thesis`.
2. Read first: `protocol/` (frozen protocols) and `WORKLOG.md` (chronological record).
3. To inspect results, no data are needed: open the tables in `results/`, the probabilities in `predictions/` (Sec. 3.5) and the sample in `data_frozen/`.
4. To re-run the pipeline, obtain CREMA-D separately (Sec. 5), copy the repository to Google Drive and run the notebooks in the order of Sec. 5 in Google Colab. Install the packages in `requirements.txt` first (Colab already has most of them); only `Main_v2c_analysis` and the pilot notebooks run `pip install` themselves.
5. Always use a new `BASE` folder for a re-run. Never run the original notebooks against the archived result folder.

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

| Order | Notebook | Purpose | Hardware |
|---|---|---|---|
| 0 | `DatasetTesting` | Dataset checks and QC (decoding, duration, face detection) | CPU |
| 1 | `Pilot_v2a_audio`, `Pilot_v2a_visual` | Degradation calibration (probes) before the main models | CPU |
| 2 | `Main_v2c_audio_embeddings` | HuBERT-Base layer-wise embeddings, clean and s1-s4 (14.4 min) | Tesla T4 |
| 3 | `Main_v2c_visual_embeddings` | DINOv2 CLS embeddings, clean and s1-s4 (98.0 min) | NVIDIA L4 |
| 4 | `Main_v2c_M3_gate` | Adequacy gate and model-side manipulation check R_model | CPU |
| 5 | `Main_v2c_train_predict` | Train M1/M2 (5 folds x 5 seeds, lr 1e-4, 24.8 min), save predictions | CPU |
| 6 | `Main_v2c_analysis` | H1/H2, robustness, secondary and post-hoc analyses | CPU |

`archive/Extract_Features_v2c` and `archive/Train_v2c` are earlier versions of steps 2-5 and are kept for the record.

**Training details (step 5).** AdamW, weight decay 0.01, batch size 64, up to 100 epochs, early stopping with patience 10. The validation set is 15% of the training actors of each fold, drawn with `numpy.random.default_rng(1000 + k)`. Seeds are 1000k + r.

**Do not use "Run all".** Cells write results, predictions and hashes that are part of the record; running them again overwrites or duplicates them. To reproduce a result, run the notebooks in the order above on a copy, with a new `BASE` folder.

**Requirements.** See `requirements.txt`. Versions of each extraction run are saved in `results/*_env_*.json`.

**Not in the repository**
- The CREMA-D data. Obtain it from the dataset authors (Cao et al., 2014). The study used a mirror whose files were checked against the metadata and the official README (see `WORKLOG.md`, 2026-11-05). CREMA-D is released under the Open Database License 1.0 (contents under the Database Contents License 1.0). The tables in `data_frozen/` are derived from its human ratings and are shared under the same ODbL 1.0, with attribution to Cao et al. (2014).
- Embedding files; they are large and live on Drive. Their sha256 are recorded in `results/embedding_file_hashes_*`.

**Media in git history.** Earlier versions of some notebooks (`Pilot_v2a_audio`, `Pilot_v2a_visual`, `DatasetTesting`, `Main_v2c_visual_embeddings`) contained single audio clips or face images in their outputs. These were removed from the current versions on 2026-12-18 but remain in the git history (see `WORKLOG.md`).

## 6. Integrity and reproducibility checks

- Every kept result goes through `save_result()` and gets a row in `results_log.csv` with the protocol version, stage, a sha256 prefix and the hashes of its inputs.
- Protocol files are hashed when frozen (`results/freeze_hashes_*`). The repository snapshots are pushed from Colab, so the Git history gives an independent timestamp. The hash of the 25 Nov protocol was registered late, on 2026-12-17 (`results/late_hash_registration_*`).
- The confirmatory analysis was run once, as pre-specified. Code-only fixes made before any number was shown are logged in `WORKLOG.md`.
- The model-definition cell of the training notebook was restored on 2026-12-18 from commit `11710d6`; the split sizes match `training_log_lr1e-4_*` for all five folds.
- Random seeds were fixed; bit-identical repetition was not tested.
- A secret scan of the notebooks found no tokens.

## 7. Known limitations

- The audio degradation (pink noise) reaches the HuBERT representation, but strongly degraded audio is classified confidently and wrongly (mostly SAD). This makes the H1 result hard to interpret as reliability weighting (post-hoc analyses E1-E5).
- Results are limited to this encoder pair and these fusion heads. DINOv2 is not face- or emotion-specific.
- The clipping guard of the audio operator was triggered more often in the analysis population than in all eligible clips; this is reported as a limitation.
- RQ2 used weighted least squares with actor-clustered errors because the mixed-model library does not support observation weights (documented deviation).
- Post-hoc analyses are exploratory and are not tests.

## 8. Citing

Cao, H., Cooper, D. G., Keutmann, M. K., Gur, R. C., Nenkova, A., & Verma, R. (2014). CREMA-D: Crowd-sourced emotional multimodal actors dataset. *IEEE Transactions on Affective Computing, 5*(4), 377-390.

**Licences:** the code in this repository is released under the MIT licence (see `LICENSE`); the derived data tables in `data_frozen/` are under ODbL 1.0 (see above).

### References for the methods used
- Hsu, W.-N., Bolte, B., Tsai, Y.-H. H., Lakhotia, K., Salakhutdinov, R., & Mohamed, A. (2021). HuBERT: Self-supervised speech representation learning by masked prediction of hidden units. *IEEE/ACM Transactions on Audio, Speech, and Language Processing, 29*, 3451-3460.
- Oquab, M., et al. (2024). DINOv2: Learning robust visual features without supervision. *Transactions on Machine Learning Research*.
- Hinton, G. E. (2002). Training products of experts by minimizing contrastive divergence. *Neural Computation, 14*(8), 1771-1800. (product of experts, M2)
- Loshchilov, I., & Hutter, F. (2019). Decoupled weight decay regularization. *ICLR*. (AdamW)
- Holm, S. (1979). A simple sequentially rejective multiple test procedure. *Scandinavian Journal of Statistics, 6*(2), 65-70.
- Seabold, S., & Perktold, J. (2010). Statsmodels: Econometric and statistical modeling with Python. *Proceedings of the 9th Python in Science Conference*.

## 9. Contact

GitHub: `MinaTayebi03`

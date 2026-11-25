# Protocol Freeze v2c (DRAFT): Encoders, Fusion Models, Training, Diagnostics (CREMA-D)
Date: [fill at freeze]
Status: DRAFT. Addendum to v1, v1.1, v1.2, v2a, v2a.1, v2b (all unchanged). Items marked [CONFIRM]
are proposals that the author must accept or change before freezing. To be frozen BEFORE any
fusion model is trained and BEFORE any fusion-model output is seen. [CONFIRM: no feature extraction
for degraded conditions and no model training has been run.]

## 1. Scope
Fixes: feature extraction, models, training population/targets/regime, validation and
hyperparameter rule, seeds, adequacy gate, report-only model-side manipulation diagnostic (v2b §7),
and pre-specified sensitivity contrasts. Does not change outcomes, hypotheses, populations,
folds, operators or levels.

## 2. Training population, targets, regime
- Population: all clips with E1 = False and E2 = False in eligibility_v1_1.csv
  (N = 7,364 = 7,442 - |E1 U E2| = 7,442 - 78; E1 = 4, E2 = 77, overlap 3; reproduced independently on
  2026-11-18 from qc_media_v1.csv, the README E1 list and d2_all_clips_v1.csv, no mismatch with
  eligibility_v1_1.csv), all conflict categories, all six classes.
  Same pool as the v2a probes. Flag-only clips (face_flag, remux, rms_flag) are kept.
- Target: intended emotion (six-class: ANG, DIS, FEA, HAP, NEU, SAD) from the filename.
  Loss: unweighted cross-entropy. Clean data only (v2a §2). No degradation-aware training.
- Folds: GroupKFold(5) by actor, exactly the v1 fold column. Each clip is predicted only by models
  whose training folds exclude its actor (v1.2 §4). Analysed clips of other actors are in training.
- Interpretation note (thesis): the training target is the intended emotion, so the clean MPI level
  may reflect the training distribution (face = intended in 59.5% of strict clips). H1/H2 test the
  change of MPI with severity within clip, not its clean level.

## 3. Feature extraction (frozen encoders, no fine-tuning)
- Audio: HuBERT-Base (facebook/hubert-base-ls960), full waveform at 16 kHz, no trimming; for each
  of the 13 hidden-state tensors take the mean over time -> 13 x 768 per clip. The model learns a
  static softmax-weighted sum of the 13 layers (parameters of the fusion/expert model).
- Visual: DINOv2 ViT-B/14, CLS token (768). 16 frames, indices evenly spaced between 15% and 85%
  of the FLV frame count, decoded sequentially (no seeking). Frame CLS features are simply
  mean-pooled over the 16 frames (no attention pooling, no std features).
- Visual input = the per-clip fixed face box of v2a §4 (clean-video median box, +25%, clipped).
  Blur is applied to the crop at native resolution BEFORE resizing to the DINOv2 input size
  (standard DINOv2 resize/normalise).
  Face box (clarifies v2a §4, which does not name the detector): per-frame boxes from BlazeFace
  (MediaPipe face detector) on every frame of the clean video, sequential decoding; then the v2a §4
  rule (per-coordinate median, +25%, clip to image). The OpenCV Haar detector of v1.1 §6 was a
  separate QC flag and is NOT used for the crop. In the pilot a usable box existed for all 7,364
  eligible clips, so the v2a §4 no-box contingency was not triggered.
  [VERIFY before freezing: exact detector model/version and confidence threshold, and the logged
  count of clips without a box, from the pilot code/log; the author's statement is not yet
  checked against the code by the reviewer.]
- Audio degradation: v2a §3 as amended by v2a.1, levels of v2b, noise seed tag "s1".."s4"
  (identical noise realization per clip x level across folds and seeds; so seed averaging does
  not average over noise realizations).
- Conditions extracted: s0 for all eligible clips; s1..s4 audio and s1..s4 visual for the analysis
  population only (primary_v1_1 = True: 661 strict + 1,593 agree = 2,254 clips). Extraction of
  degraded features for all 7,364 eligible clips is an optional extension, outside the frozen
  primary protocol; if done, its results are labelled as such.
- Each degraded condition degrades exactly one modality; the other modality uses its clean features.

## 4. Models
M1 (primary): concat [audio 768 | visual 768] -> standardise (training-fold mean/std)
  -> Linear(1536, 256) -> ReLU -> Dropout(0.3) -> Linear(256, 6) -> softmax.
  No reliability estimator, no gating, no explicit modality weighting.
M2 (reference, sensitivity only): late-fusion product of experts ("structured late-fusion
  reference", not an "ideal observer"). Two unimodal experts, each Linear(768,256)-ReLU-Dropout(0.3)
  -Linear(256,6), trained SEPARATELY with unweighted CE on the intended label, same regime as M1.
  p_PoE(c) proportional to p_A(c) * p_V(c) / prior(c), prior = intended-class frequency in the
  training folds. Because a confident wrong expert enters the product at full strength, H1/H2 are
  NOT guaranteed under M2; M2 results are reported as a contrast, not as a confirmation.
M3 (diagnostic heads, report-only, §7): separate unimodal heads, same architecture as the
  experts, trained on human labels (below).
Strict separation of M2 and M3: different parameters, different training labels (intended emotion
  vs VoiceVote/FaceVote), different losses (unweighted vs class-balanced CE), different training
  populations. M3 probabilities are used ONLY to compute balanced accuracy in §7. They never enter
  M1, M2, the PoE product, MPI, or any H/S/C analysis. The prior in M2 is computed from the intended
  labels only. The M2 experts are never trained or early-stopped on a vote label.
All H1/H2, S1-S4, C1-C3 analyses use M1. M2 repeats H1/H2 and S3 only.
HuBERT layer weights (static): each model that receives audio (M1, the M2 audio expert, the M3 audio
  head) owns its own 13 scalar parameters, initialised at 0 (uniform weights after softmax),
  w = softmax(theta), audio vector = sum_l w_l * h_l (h_l = time-mean of layer l). They are trained
  jointly with the rest of that model by that model's own loss (so M1: intended-emotion CE; M3: its
  vote-label loss), with the same optimiser and no weight decay on theta. Nothing is shared between
  models, nothing is tuned on any hypothesis variable, and the learned w are reported descriptively
  (mean over seeds and folds). The visual side has no layer weights (CLS of the last layer).

## 5. Optimisation, validation, hyperparameters
- No hyperparameter search. One configuration, fixed here: AdamW, lr 1e-3, weight decay 1e-2,
  batch 128, max 100 epochs, early-stopping patience 10. This is a pre-specified fixed
  configuration, not claimed to be optimal.
- Early stopping: inside each outer training set (4 folds of actors), one actor-grouped 20% split
  (fixed random state = fold*100 + seed) is held out; stop on validation NLL of the intended label
  (clean), patience 10; keep the best-epoch weights; no refit. No conflict category, vote label,
  MPI or degraded condition is used for any selection.
- Seeds: 5 (0-4) per outer fold. MPI is computed per seed and then averaged per clip (v1.2 §6);
  per-seed contrasts are descriptive only.
- Encoder/model adequacy gate: clean out-of-fold balanced accuracy on the intended label
  (six-class, all eligible clips, seed-averaged probabilities) >= 0.30 (point estimate) for each of
  M1, the M2 audio expert and the M2 visual expert, as in v2a §6. If any is not met, stop and write
  an addendum before any degraded-condition analysis. [Operational threshold, not a performance
  claim. CONFIRM that the earlier Group A gate was meant for each encoder, not only for M1.]

## 6. Outcomes and analyses
Exactly as v1.2 as amended by v2a §9 (MPI, six-class probabilities, floor 1e-6, categorical
severity, linear-trend contrast -2..+2, Holm over H1/H2, actor bootstrap 10,000), plus:
- Pre-specified sensitivity contrasts (not confirmatory, no multiplicity correction), added because
  level spacing in the verified R is not exactly equal. Weights = centred (1 - R):
  audio (verified R 0.723, 0.468, 0.249, 0.085): -0.495, -0.218, 0.037, 0.256, 0.420;
  visual, blendshape R (0.817, 0.495, 0.301, 0.107): -0.456, -0.273, 0.049, 0.243, 0.437;
  visual, HOG R (0.797, 0.624, 0.449, 0.315): -0.363, -0.160, 0.013, 0.188, 0.322.
  Together with the already specified s4 - s0.
- v1.2 S1 (Quality x Conflict) with categorical severity (outcome L_intact, NOT MPI): for each
  modality m, compute the pre-specified linear-trend contrast (weights -2..+2) of the estimated
  level means of L_intact within strict and within agree (agree weighted by w_v1_1):
  L_Strict = sum_s w_s mu_Strict,s ; L_Agree = sum_s w_s mu_Agree,s.
  S1 interaction contrast: L_S1 = L_Strict - L_Agree (expectation: L_S1 > 0, v1.2 §8), with
  actor-bootstrap 95% CI; secondary, no multiplicity correction. In agree, L_intact is support for
  the common label, not modality-following (v1.2 §8).
- Naming: v1.1 §8 "S1" (full v1 sample, 2,283 clips) is renamed SA-v1sample in the thesis, to avoid
  confusion with v1.2 S1.
- RQ4: C1 and C2 of v1.2 §9 are unchanged. Added before any model output (secondary, C2b): in clean
  P_strict, the human AV majority outcome is coded in three categories (follows FaceVote / follows
  VoiceVote / neither-or-tie, as in v1.2 §2), and the clean model preference (MPI_model, and
  face-align / voice-align of S3) is described and compared across these three human response
  patterns (e.g. mean MPI_model per pattern with actor-bootstrap CIs; rank-biserial or AUC for
  face vs voice). The intended-emotion pattern (face = intended / voice = intended / neither) is
  reported only as descriptive context beside it; it is NOT the rationale or the stratifier of RQ4.

## 7. Model-side manipulation diagnostic (report-only; v2b §7)
- Heads M3: audio head on VoiceVote, visual head on FaceVote. Training: single-label clips of the
  training folds (tied votes excluded), class_weight balanced, same architecture/optimisation as
  §5 but early stopping on the class-balanced validation NLL of the vote label (actor-disjoint
  20% split as in §5), clean features only.
- Secondary, no extra training: the M2 experts' argmax (trained on intended emotion) is also scored
  against VoiceVote / FaceVote at s0-s4 and reported beside M3, since v2b §7 speaks of the model's
  "own unimodal branches".
- Evaluation: degraded features at s0-s4 on the out-of-fold analysis population (single-label
  VoiceVote/FaceVote clips in primary_v1_1); [CONFIRM: also all eligible]. Metric: balanced accuracy,
  R_model(s) = (BAcc(s) - 1/6) / (BAcc(0) - 1/6), with actor-bootstrap 95% CI, shown beside the
  v2b probe R (eGeMAPS, blendshape, HOG).
- Role: interpret null results only. No level, hypothesis, model or analysis is changed by it.

## 8. Deviation rule
As v1.2 §11: changes before model outputs require an addendum; afterwards they are reported as
deviations with the original analysis also reported.

## 9. Limitations to add
- Hyperparameters fixed a priori, not tuned; HuBERT/DINOv2 frozen, so conclusions concern these
  lightweight fusion heads, not end-to-end models.
- Intended-emotion training target; visual crop detector/box rule as in §3.
- Noise realization fixed per clip x level.
- Probes and encoders may respond differently to noise and blur (v2b §6); see §7.

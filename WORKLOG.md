# Thesis Work Log: CREMA-D Quality × Conflict

One entry per working step. Newest at the bottom. Facts and decisions only; results files are
listed in results_log.csv, protocol decisions in protocol/.

---

## 2026-10-22 to 2026-10-28: Conflict operationalization, Protocol Freeze v1
- Loaded summaryTable.csv and tabulatedVotes.csv (human voice-only / face-only / AV ratings).
- Defined clip categories from VoiceVote vs FaceVote: agree 3,360; neutral_mismatch 2,201;
  ambiguous 1,059; strict 822.
- Primary analysis: strict vs agree, 4 classes (ANG, DIS, FEA, HAP), agreement >= 0.4 in both
  modalities, stratified weighting (class | intensity | v_agreement bin | f_agreement bin).
- Final v1 sample: strict 667, agree 1,616 (ESS 848.3, max weight 3.0). GroupKFold(5) by actor.
- Frozen in PROTOCOL_FREEZE_v1_28102026.md and frozen_cells_v1.csv, before any model output.

## 2026-11-05 to 2026-11-06: Dataset and media QC, Addendum v1.1
- Kaggle mirror verified: 7,442 WAV / MP3 / FLV, IDs match metadata; summaryTable and
  tabulatedVotes identical cell-by-cell to reference copies; README byte-identical to official
  GitHub README (sha256 bf3d3a07...).
- README: XX = "Unspecified" intensity. README lists 4 defective stimuli and 28 re-muxed FLVs.
- Media QC (qc_media_v1.csv): all files decodable; 77 clips with video/audio duration ratio
  outside [0.95, 1.05]; 24 of them in the frozen sample.
- Face QC (qc_face_v1.csv): Haar detector, 7,404 / 7,442 clips with a face in all 3 sampled frames.
- Decisions (PROTOCOL_FREEZE_v1.1_06112026.md): exclude E1 (README-documented defects) and
  E2 (duration ratio) from the primary analysis; no trimming; face-detection, re-mux and low-RMS
  are flag-only; v1 weighting algorithm re-applied unchanged.
- v1.1 primary sample: strict 661, agree 1,593 (ESS 823.8). Manifest: eligibility_v1_1.csv.
- Clarified that v1 SMDs were computed before dropping 6 unmatched strict clips.

## 2026-11-06: Reproducibility infrastructure
- save_result(): every kept output saved with protocol version + timestamp, logged with input
  hashes in results_log.csv (stage = exploratory | confirmatory).
- snapshot(): copies protocol, manifests, QC, results, notebooks to private GitHub repo
  cremad-thesis; GitHub records push time independently.
- First result logged: fold_counts_primary (v1.1 primary sample, fold x cat).

## 2026-11-06: Thesis concept review
- Reviewed "Updated Proposed Master's Thesis Research Concept" (6 Nov 2026).
- Direction agreed: frozen pretrained unimodal encoders + lightweight fusion heads, as a design
  principle (feasibility, interpretability, many seeds/folds), not a research claim.

## 2026-11-07: Human label structure (exploratory)
- Result: label_structure_primary (results/). In the v1.1 primary sample:
  - strict: face = intended 393 (59.5%), voice = intended 196 (29.7%), neither 72 (10.9%).
    All 122 HAP strict clips are face = intended.
  - agree: common label != intended in 257 / 1,593 (16%; FEA 33%).
  - Human AV majority vote in strict follows face 57.5%, voice 28.6%, other/tie 13.9%.
- Consequence: accuracy against the intended label is not a clean outcome for the mechanistic
  question in strict clips.
- Direction agreed (to be frozen in v1.2):
  - Primary confirmatory outcome, strict only: directional modality-following, measured as
    MPI = log p(FaceVote) / p(VoiceVote); predicted to rise with audio degradation and fall with
    visual degradation.
  - Agree clips: control condition (modality-following not identifiable from predictions).
  - Secondary: accuracy, NLL, Brier vs intended, stratified by label pattern.
  - Six-class model output; clip-level comparison with human AV vote shares.

## 2026-11-07: Targeted literature audit
- File: lit/LIT_AUDIT_modality_following_07112026.md.
- No work found combining human-defined natural conflict, graded single-modality degradation,
  directional modality-following, and clip-level human comparison.
- Human precedent for the hypothesis: Collignon et al. (2008); Massaro & Egan (1996);
  Piwek et al. (2015). Thesis question reframed as: do computational fusion models show the
  reliability-dependent reweighting documented in humans?
- Kim et al. (2026, arXiv 2602.20624) read in full: not a threat (label-prompt perturbation and
  modality removal only); supports visual dominance on CREMA-D.

## 2026-11-07: Addendum v1.2 (outcomes and hypotheses)
- File: protocol/PROTOCOL_FREEZE_v1.2_07112026.md. Written before any model was trained.
- Six-class output; out-of-fold predictions; no renormalisation to four classes.
- Primary (strict only, unweighted): MPI = log p(FaceVote) - log p(VoiceVote).
  H1: MPI rises with audio severity; H2: MPI falls with visual severity.
  Mixed model with actor and clip random intercepts; Holm across H1/H2; actor cluster bootstrap.
- Secondary: L_intact Quality x Conflict (agree as control), conventional accuracy/NLL/Brier vs
  intended by label pattern, align rates, per-class breakdown.
- Human comparison (clean only): MPI_human from AV vote counts; clip-level Spearman with model.

## 2026-11-07: Protocol Freeze v2a (degradation design, pre-pilot)
- File: protocol/PROTOCOL_FREEZE_v2a_07112026.md.
- Audio: pink noise at active-speech SNR (frames >= max - 40 dB); deterministic seeds.
  Pilot grid: clean, 20, 10, 5, 0, -5, -10 dB. Speech-shaped noise = sensitivity only.
- Visual: Gaussian blur on fixed per-clip face crop, sigma = k * W.
  Pilot grid k: 0, .005, .01, .02, .04, .06, .08. Occlusion excluded.
- Manipulation check: layer 1 (realized SNR, STOI; SSIM, landmark success);
  layer 2 hand-crafted probes (eGeMAPS / MediaPipe blendshapes + balanced logistic regression),
  targets VoiceVote / FaceVote, clean-only training, out-of-fold by actor.
- Label check (human labels only): calibration pool without the 2,254 analysis clips had
  VoiceVote = N in 81.9% (H about 1%); all eligible clips: N 57.4%, min 51 clips per class per fold.
  Decision: probes use all eligible clips; R uses balanced accuracy (chance 1/6).
- Level rule: R = .75 / .50 / .25 / .10, interpolation + verification (|R - target| <= .07).
  Grid extension (-15 dB / k = .12) only as outer bracketing bounds. Signal metrics are mandatory
  diagnostics, not thresholds. Probe adequacy: clean BAcc >= .30 (bootstrap CI reported).
- Explicit wall: no fusion-model output, MPI, conflict or intended-based outcome may be used to
  select severity levels.
- Amends v1.2 §7: severity is an ordered categorical factor; confirmatory test is a linear-trend
  contrast (-2..+2) on level means; s4 - s0 as sensitivity.
- Clean-only training for the primary experiment.

## 2026-11-07: Addendum v2a.1 (audio reference power)
- File: protocol/PROTOCOL_FREEZE_v2a.1_07112026.md. Amends v2a §3 only; before any probe output.
- Implementation QC (300 random clips): noise floor median -25.5 dB re peak (range -46.2 to -9.3);
  -40 dB threshold selected all frames in most clips (median active fraction 1.00);
  -20 dB: median 0.58 (0.16 to 1.00).
- Threshold changed to -20 dB re clip peak; terminology "SNR referenced to high-energy speech
  frames" (not ITU-T P.56 active speech level).
- active_fraction_20 and floor_db stored per clip as descriptive QC only.

## 2026-11-07: Audio pilot grid (v2a / v2a.1)
- Results: results/pilot_audio_grid_v2a.1_20261107-1924.csv, pilot_audio_selection_v2a.1_20261107-1928.csv.
- Probe adequacy: clean OOF BAcc 0.504 (actor bootstrap 95% CI 0.483-0.524) >= 0.30 -> rule applies.
- Signal layer: realized SNR within +/-0.5 dB for 100% of clips at every level; STOI 0.88 (20 dB) to
  0.27 (-10 dB); clipping guard 7.2% (20 dB) to 22.7% (-10 dB).
- R on grid: 20 dB 0.724; 10 dB 0.311; 5 dB 0.258; 0 dB 0.184; -5 dB 0.089; -10 dB 0.097
  (isotonic pools -5/-10 at 0.093; probe floor reached).
- R_analysis < R_rest at every level (degradation removes more probe information in the analysis
  population), supporting the use of all eligible clips for calibration.
- CE-based info diagnostic negative even for clean (balanced class weights) -> not interpretable.
- Interpolated candidates: R 0.50 -> 14.5 dB; 0.25 -> 4.5 dB; 0.10 -> -4.5 dB.
- DEVIATION (decided before verification): target 0.75 not bracketed at the mild end
  (R(20 dB) = 0.724 < 0.75; v2a has no mild-end rule). 20 dB taken directly as the s1 candidate,
  because |R - 0.75| = 0.026 is within the v2a acceptance tolerance (0.07) and the bootstrap CI
  (0.676-0.774) contains 0.75. No grid extension. To be recorded in v2b.
- Note for v2c: eGeMAPS is likely more noise-sensitive than the main audio encoder; pre-specify a
  model-side diagnostic (audio-branch performance vs VoiceVote per level), report-only.

## 2026-11-07: Audio verification (v2a §7 step 4) -> audio levels final
- Result: results/pilot_audio_verification_v2a.1_20261107-2044.csv (new, independent noise
  realizations via new level tags).
- s1 20 dB: R 0.7225 (CI 0.668-0.780), |dev| 0.028
  s2 14.5 dB: R 0.468 (CI 0.413-0.523), |dev| 0.032
  s3 4.5 dB: R 0.249 (CI 0.202-0.298), |dev| 0.001
  s4 -4.5 dB: R 0.085 (CI 0.059-0.111), |dev| 0.015
  All accepted (|dev| <= 0.07). STOI 0.88 / 0.81 / 0.61 / 0.39; clipping guard 7.3-13.0%.
- s4 lies at the knee of the probe floor (grid R about 0.09 at -5 and -10 dB).
- Audio levels to be recorded in v2b: 20, 14.5, 4.5, -4.5 dB.

## 2026-11-07: Visual pilot, operational details fixed before running
- Face detector for the clean per-clip box (v2a §4 "face-detector boxes"): MediaPipe Face Detector
  (BlazeFace short range, float16 model), min detection confidence 0.5, highest-score detection per
  frame, ALL frames of the clean video.
- Blendshapes: MediaPipe FaceLandmarker (float16 model, num_faces 1) in image mode on each degraded
  crop (crop fixed from the clean video; no re-detection on blurred frames).
- Failure handling (fixed before any visual probe result):
  - per clip x level: store landmark_success_rate and the blendshape mean/std over SUCCESSFUL frames;
  - no zero-vector and no clean-feature substitution;
  - clips with success rate 0 at a level: clips with complete landmark failure remain in the
    evaluation and receive the prespecified intercept-only (most-frequent-class) prediction, so that
    complete feature-extraction failure is represented as loss of usable visual information rather
    than being removed by complete-case filtering (v2a §6; avoids survivor bias, since failure
    probability depends on blur severity);
  - landmark success count/rate is never a probe input feature;
  - diagnostic only (not used for selection): BAcc/R restricted to clips with success rate > 0,
    and the failure count per level.
- Blur: OpenCV GaussianBlur, sigma = k * W, kernel 2*ceil(3*sigma)+1, BGR crop at native resolution.
- SSIM: scikit-image structural_similarity on grayscale crops, data_range 255.

## 2026-11-07: Visual layer-1 check and pre-registered visual diagnostics (before any visual probe)
- Result: results/visual_landmark_success_check_v2a.1_20261107-2219.csv (200 random eligible clips,
  seed 0, 8 frames each). Face box found for all 200; W median 178 px (101-214).
- Mean landmark success: 1.00 for k <= 0.02; 0.896 at k 0.04; 0.137 at k 0.06; 0.00 at k 0.08.
  Share of clips with zero successful frames: 0 for k <= 0.02; 1.5% at 0.04; 70% at 0.06; 100% at 0.08.
- Informal note (one viewer, one clip; not evidence): expression still recognisable at k 0.04;
  only a blurred outline at k 0.06.
- Decisions recorded BEFORE any visual R was computed (no addendum; selection rule unchanged):
  1. Primary selection = blendshape-probe R, exactly as v2a §6-7.
  2. Mandatory reporting for every selected visual level: mean landmark_success_rate and % clips with
     complete landmark failure. If s4 falls between k 0.04 and 0.06, the thesis states that this level
     enters the region where the geometric facial representation is not recoverable for part of the
     sample (not described merely as "stronger blur").
  3. Independent diagnostic probe, landmark-free: HOG on the degraded grayscale crop (resized to
     64x64 with INTER_AREA after blurring; 9 orientations, 8x8 cells, 2x2 blocks, L2-Hys), mean over
     the same 8 frames; same clean-only, actor-OOF, balanced logistic regression, same target
     (FaceVote) and clips; R_HOG by the same BAcc formula.
     HOG has NO veto power and no role in selection or in changing severities. Only the shape of the
     dose-response and the approximate location of collapse are compared, not numerical agreement.
     Interpretation: both decline gradually -> blur reduces visual emotion information; blendshape
     collapses while HOG retains information -> part of the drop is MediaPipe representation failure;
     both collapse in the same range -> that severity reaches a very low-information region.

## 2026-11-09: Visual pilot grid (v2a) -> candidate levels
- Results: results/pilot_visual_grid_v2a.1_20261109-0147.csv, pilot_visual_selection_v2a.1_20261109-0148.csv.
- Face boxes (V3): all 7,364 eligible clips, face detected in every frame; W median 174 px (97-244).
- Probe adequacy: clean blendshape BAcc 0.571 (CI 0.547-0.595) >= 0.30 -> rule applies.
- Blendshape R: k .005 0.995; .01 0.945; .02 0.586; .04 0.110; .06 -0.017; .08 0.000
  (isotonic pools .06/.08 at -0.009). R_analysis and R_rest similar at every level.
- Landmark success: 1.00 up to k .02; 0.90 at .04 (0.9% clips zero); 0.16 at .06 (67%); 0 at .08.
- Diagnostics (no role in selection): success-only R equals R at k .04 (0.113 vs 0.110), so the drop is
  not caused by landmark failure. HOG R: .02 0.693; .04 0.328; .06 0.158; .08 0.096 -> HOG declines
  more gradually. Pre-registered case 2: the blendshape probe collapses while HOG retains information,
  so part of the blendshape drop reflects MediaPipe representation loss (blendshapes stop encoding
  expression under blur even when landmarks are found). Reported; selection unchanged.
- Candidates (interpolated in log k, rounded): 0.75 -> k 0.015; 0.50 -> 0.023; 0.25 -> 0.033; 0.10 -> 0.041.
  s4 (0.041) lies just above k 0.04, where landmark success is about 0.90, i.e. before the collapse zone.
- Supervisor report drafted (Claude Doc "MSc Thesis: Scope, Dataset and Contributions").

## 2026-11-09: Visual verification -> Protocol Freeze v2b (final severity levels)
- Result: results/pilot_visual_verification_v2a.1_20261109-1417.csv.
- Visual: s1 k .015 R 0.817 (dev 0.067); s2 .023 0.495 (0.006); s3 .033 0.301 (0.051);
  s4 .041 0.107 (0.007). All accepted. HOG diag 0.797 / 0.624 / 0.449 / 0.315 (gradual).
  Landmark success 1.00 / 1.00 / 0.98 / 0.89; zero-success clips 0 / 0 / 0.2% / 1.5%.
- File: protocol/PROTOCOL_FREEZE_v2b_09112026.md. Final levels:
  audio 20 / 14.5 / 4.5 / -4.5 dB; visual k 0.015 / 0.023 / 0.033 / 0.041.
- Deviations D1 (audio s1 taken directly) and D2 (v2a.1 threshold) recorded.

## 2026-11-09: Supervisor report rewrite (sections 1-8) - decisions noted
- Title: "Reliability-Dependent Modality Preference of Multimodal Models under Cross-Modal Conflict".
- Fusion-strategy comparison removed as a research question (sensitivity analysis only, see Next).
- RQ2 presented as exploratory (no confirmatory directional hypothesis), consistent with v1.2 S1.
- RQ4 analysis unchanged from v1.2 §9 (MPI_human, Spearman, actor bootstrap). A directional-agreement
  summary (share of clips where human and model favour the same modality) may be added later as
  descriptive/exploratory only; it is not part of the pre-specified analysis.

## 2026-11-09: Research concept rewritten (Word, 15 sections)
- File: Thesis_Research_Concept_09112026.docx (structure of the original concept document kept;
  content updated with v1-v2b decisions, literature audit and pilot results).
- References marked "[to be verified/completed]": Collignon et al. (2008) volume/pages;
  AV-EMO-Reasoning and bioRxiv McGurk study authors; Portillo Lopez first name.

## 2026-11-15: Concept document updated (reliability definition)
- File: Thesis_Research_Concept_15112026.docx. Added an explicit definition of modality reliability
  before the Section 4 table: property of the input signal (not the model's confidence), independent of
  agreement/conflict, manipulated relative to each clip's clean recording, quantified by R(s) for
  calibration only.

## 2026-11-25: Protocol Freeze v2c (models, training, diagnostics)
- File: protocol/PROTOCOL_FREEZE_v2c_25112026.md. Written before any main multimodal model was trained.
- Encoders (frozen): HuBERT-Base (13 time-averaged layers, static learned layer weights) and DINOv2
  ViT-B/14 (16 frames, 15-85% window, fixed face crop -> degradation -> CLS -> mean).
- M1 primary: concat + MLP (256, ReLU, dropout 0.3), no explicit reliability mechanism; H1/H2
  confirmatory on M1 only.
- M2 sensitivity: two unimodal MLP experts + class-prior-corrected PoE (new decision).
- M3 diagnostic: linear heads on VoiceVote/FaceVote (balanced); adequacy gate clean BAcc >= 0.30.
- Training: intended emotion, all eligible clips, unweighted CE, fixed hyperparameters (no search),
  15% validation actors, early stopping patience 10, batch 64, 5 seeds; MPI per seed then averaged.
- Earlier "shared unimodal heads" suggestion discarded.

## 2026-11-25/26: Audio embeddings extracted (v2c stage 1)
- HuBERT-Base (facebook/hubert-base-ls960), frozen; feature extractor do_normalize = True (per-utterance
  waveform normalisation; SNR within the mixture unaffected). torch 2.14.1, transformers 5.22.1, Tesla T4.
- 7,364 clips x 5 conditions (clean, s1-s4), 13 time-averaged layers x 768; 14.2 min.
- Implementation check (not an outcome): mean cosine clean vs degraded 0.934 / 0.875 / 0.726 / 0.583
  for s1-s4. Results: results/audio_embedding_sanity_v2c_20261125-2232.csv, audio_embedding_env_v2c_20261125-2232.json.

## 2026-11-26: Visual embeddings extracted (v2c stage 2)
- DINOv2 ViT-B/14 (facebook/dinov2-base), frozen; pooler_output (CLS after final norm), mean over 16 frames;
  sequential decoding, 15-85% window, fixed clean face crop -> blur (v2b) -> 224x224 bilinear -> ImageNet norm.
- 7,364 clips x 5 conditions; 97 min on Tesla T4. Decoded frames per clip 38-150 (median 75).
- One-clip test: 5 sample crops showed gradual blur with the whole face visible at every level.
- Implementation check (not an outcome): mean cosine clean vs degraded 0.940 / 0.844 / 0.747 / 0.678
  for s1-s4. Results: results/visual_embedding_sanity_v2c_20261126-2311.csv, visual_embedding_env_v2c_20261126-2311.json.

## 2026-11-27: Embedding files lost (Drive full) -> audio re-extracted and verified
- Both embedding folders were found empty except files.csv: Google Drive storage was full, so large files
  written from Colab never finished uploading although the code printed "saved". Small result files survived.
- Drive space freed. Implementation change (not a protocol change): embeddings stored as float16 (overflow
  checked), chunks deleted immediately after assembly, drive.flush_and_unmount() + remount, and files
  verified by reading them back FROM Drive.
- Audio re-extraction: 14.4 min; 5 files x 147.0 MB on Drive; mean cosine clean vs s1-s4 identical to the
  first run (abs diff 0.00000). Results: results/audio_embedding_sanity_v2c_20261127-0013.csv.

## 2026-11-28: M3 diagnostics and adequacy gate (v2c stage 3)
- Result: results/m3_diagnostic_gate_v2c_20261128-1329.csv (confirmatory gate).
- Gate PASSED for both encoders: M3-A clean OOF BAcc 0.544 (CI 0.526-0.561, n 6,726);
  M3-V 0.517 (CI 0.491-0.541, n 6,900). No addendum needed; M1/M2 training may proceed.
- Model-side diagnostic R_model (report only, no effect on levels):
  audio s1-s4 = 0.526 / 0.336 / 0.078 / 0.046; visual = 0.582 / 0.267 / 0.179 / 0.131.
  Compared with pilot probe R (audio 0.72/0.47/0.25/0.09; visual 0.82/0.50/0.30/0.11), the main encoders lose
  MORE emotion information at most levels -> degradation clearly reaches the representations used by M1/M2.
  Audio declines faster than visual at the model level (s3: 0.08 vs 0.18): approximate cross-modal matching
  from the probe calibration is weaker at encoder level, so H1 and H2 effect sizes are not compared directly.
- Interpretation caveat: R_model mixes information loss with clean-to-degraded distribution shift of a
  clean-trained head (same as the probes); M3-A uses the simple layer mean (v2c §5).
- Visual re-extraction (2026-11-27): 5 files x 11.3 MB on Drive; mean cosine clean vs s1-s4 identical to the
  first run (abs diff 0.00000); decoded frames 38-150 (median 75), identical to the first run.
  Results: results/visual_embedding_sanity_v2c_20261127-0208.csv.

## 2026-11-28: M1/M2 trained (lr 1e-3) and Addendum v2c.1 (before any outcome)
- Training (v2c settings): 5 folds x 5 seeds x 3 models, 12.4 min on CPU; actor overlap train/val/test 0;
  same seed -> identical probabilities. Predictions (5 seeds x 9 conditions x 7,364 clips x 6) verified on
  Drive (32.3 MB). Training log: results/training_log_v2c_20261128-1738.csv.
- Clean validation dynamics: best epoch median 0 for M1 and M2-V, 3 for M2-A (boundary optimum).
- Decision (no outcome seen): Addendum v2c.1 (protocol/PROTOCOL_FREEZE_v2c.1_28112026.md): learning rate
  1e-3 -> 1e-4 for all three models, single pre-announced change, no further tuning. Primary = lr 1e-4;
  sensitivity = original lr 1e-3 predictions (kept, renamed). Same folds, actors, seeds, conditions.

## 2026-11-28: M1/M2 retrained with lr 1e-4 (v2c.1 primary)
- Original lr 1e-3 predictions archived unchanged as predictions_v2c/predictions_v2c_lr1e-3.npz (+ train_log_lr1e-3.csv).
- New predictions: predictions_v2c1/predictions_v2c.1_lr1e-4.npz (32.3 MB, verified on Drive; same folds,
  actors, seeds, conditions). Training log: results/training_log_lr1e-4_v2c.1_20261128-1848.csv.
- Best epoch (median, range): M1 10 (6-19); M2-A 31 (24-37); M2-V 4 (2-6). No run at epoch 0 or at the
  100-epoch maximum -> validation optimum now inside the searched range for all runs.
- No outcome computed yet. Next: analysis notebook, H1/H2 confirmatory tests first.

## 2026-11-28: CONFIRMATORY RESULT - H1/H2 on M1 (v2c.1 primary)
- Result: results/H1_H2_confirmatory_v2c.1_20261128-1957.csv. Run once, exactly as pre-specified
  (MPI per seed then averaged; mixed model MPI ~ C(sev) with actor random intercept and clip variance
  component within actor, REML; trend contrast -2..+2 on level means; Holm across H1/H2). Converged, no warnings.
- Implementation fix before any number was shown: contrast matrix passed as 2-D to t_test (code error only).
- H1 (audio degraded, predicted +): estimate -0.619, SE 0.380, z -1.63, p 0.103 (Holm 0.103) -> NOT SUPPORTED
  (direction opposite to prediction, not significant).
- H2 (visual degraded, predicted -): estimate -0.874, SE 0.139, z -6.29, p < 0.001 (Holm < 0.001) -> SUPPORTED.
- Pattern = asymmetric (concept document Section 12, "only one supported"). M3 showed audio degradation
  reaches the HuBERT representation (R_model 0.05 at s4), so the null H1 is not explained by an ineffective
  manipulation. Any explanation of the asymmetry is exploratory.

## 2026-11-28: Pre-specified robustness and sensitivity for H1/H2 (descriptive, no new tests)
- Results: results/H1_H2_robustness_v2c.1_20261128-2032.csv, H1_H2_sensitivity_v2c.1_20261128-2033.csv.
- Baseline clean MPI (s0) = 1.01 (model favours the face-perceived emotion on clean conflict clips).
- H2 (visual): level means 1.01 / 1.01 / 0.88 / 0.74 / 0.71; actor bootstrap 95% CI of contrast -1.54 to -0.21;
  s4-s0 -0.30; 5/5 seeds in predicted direction; lr 1e-3: -0.89 (z -6.06); M2 PoE: -0.38 (z -4.66).
  -> robust to bootstrap, seed, learning rate and fusion rule; no change at s1.
- H1 (audio): level means 1.01 / 1.35 / 1.28 / 0.99 / 0.88 (non-monotonic: rise at s1, then decline below
  baseline); adjacent diffs +0.34 / -0.06 / -0.29 / -0.11; s4-s0 -0.13; bootstrap CI -2.68 to 1.40 (wide:
  strong actor heterogeneity); 0/5 seeds in predicted direction; lr 1e-3: -0.41 (p 0.37); M2 PoE: -0.66 (p 0.078).
- Observation (exploratory hypothesis, not a finding): PoE, which reweights when an expert becomes flatter,
  also fails H1 -> the severely degraded audio expert may not become flatter but confidently wrong
  (out-of-distribution representation). To be examined as a clearly labelled exploratory analysis.

## 2026-11-28: Pre-specified secondary analyses (S3, RQ2, RQ3, RQ4) on M1 v2c.1 - descriptive/exploratory
- Results: results/S3_align_rates_..._2057.csv, RQ2_intact_support_..._2058.csv, RQ3_intended_performance_..._2059.csv,
  RQ4_human_comparison_..._2059.csv (all v2c.1, 2026-11-28).
- Implementation deviation (RQ2 only, exploratory): v1.2 specified a weighted mixed model; statsmodels mixedlm does
  not support observation weights, so RQ2 used WLS with actor-clustered SEs; the interaction is the difference of
  the -2..+2 trend contrasts (strict minus agree).
- S3 align rates (strict): audio s0->s4 face 0.51->0.23, voice 0.32->0.16, OTHER 0.17->0.61;
  visual s0->s4 face 0.51->0.42, voice 0.32->0.31 (stable), other 0.17->0.27.
  -> under audio degradation predictions move to third classes, not to the face label; H2 reflects loss of face
  support with voice support maintained, rather than an active increase in voice support.
- RQ3 accuracy vs intended: audio s4 collapses accuracy for ALL patterns (strict face=intended 0.80->0.16,
  voice=intended 0.80->0.15, agree common=intended 0.89->0.16); visual s4 only moderate (0.62 / 0.61 / 0.73).
  -> M1's decisions depend predominantly on audio; it does not fall back on the face when audio is degraded.
- RQ2 (exploratory): interaction strict-agree positive for both modalities (audio 5.92, SE 0.67; visual 1.05,
  SE 0.27; p < 0.001): support for the non-degraded modality's emotion declines less in conflict than in agreement;
  under visual degradation, support for the voice emotion in strict clips is stable (trend ~0). Associational.
- RQ4: C1 human face-following 0.575 vs model clean face-align 0.508; C2 Spearman human vs model clean MPI 0.638
  (actor bootstrap CI 0.588-0.682); C3 delta-agreement vs MPI: human 0.589, model 0.469. Interpretation: the
  model's clean preference tracks stimulus properties that also shape human judgements; not evidence of
  human-like integration.
- Working (exploratory) hypothesis for H1: degraded HuBERT representations act as misleading rather than
  low-confidence evidence. To be examined next with labelled post-hoc analyses.

## 2026-11-28: POST-HOC EXPLORATORY E1-E3 (after confirmatory and secondary results)
- Results: results/posthoc_E1_entropy_..._2111.csv, posthoc_E2_confidence_..._2112.csv, posthoc_E3_class_distribution_..._2113.csv.
- M2-A (audio expert) under audio degradation: accuracy vs intended 0.72 -> 0.19 (s4); mean entropy 0.65 -> 0.57
  (LOWER than clean at s3/s4; max 1.79); wrong-with-confidence>0.5 20% -> 80%; predicted SAD share 18% -> 76%
  (FEA 24%). -> degraded audio is confidently wrong, collapsing to SAD.
- M1 under audio degradation shows the same collapse (SAD 74-79% at s3-s4).
- M2-V under visual degradation: entropy 1.21 -> 1.27 (slightly higher), confident-wrong 14% -> 20%, gradual drift
  toward HAP; no collapse.
- Exploratory interpretation: explains why PoE also failed H1 (its reweighting requires flatter posteriors).
  Construct-validity issue: pink noise carries no emotional content at signal level (v2a), but at the HuBERT
  representation level strong noise acts like a competing "sad" cue. Possible (unverified) acoustic account:
  masking of pitch/energy dynamics resembles flat, low-energy (sad-like) speech.
- Next post-hoc check E4: audio-degradation MPI trend split by whether SAD is the voice or face label.

## 2026-11-28: POST-HOC EXPLORATORY E4 - SAD-role groups (predictions for the pattern were written down before running)
- Result: results/posthoc_E4_sad_groups_v2c.1_20261128-2122.csv. Audio degradation, M1, strict clips.
- A (VoiceVote=SAD, n 83): dlogp(face) -1.74, dlogp(voice) +2.54, dMPI(s4-s0) -4.28.
  B (FaceVote=SAD, n 99): dlogp(face) +4.09, dlogp(voice) -2.98, dMPI +7.07.
  D (no SAD, n 479): dlogp(face) -4.01, dlogp(voice) -3.11, dMPI -0.90 (MPI 1.70 -> 1.93 at s1, then decline);
  predicted SAD share at s4: 0.68 / 0.88 / 0.70. All pre-written directional predictions matched; decomposition
  check exact. Weighted mean dMPI of the three groups = -0.13 = overall s4-s0.
- Exploratory conclusion: the H1 null is a mixture of class-biased effects (SAD collapse pushing MPI in opposite
  directions in A and B, plus reduced support for both labels in D, with face support falling more), not a clean
  test of reliability reweighting. Representation-level construct-validity limitation of the audio degradation.
- Not examined (to avoid further forking paths): why face labels lose more support than voice labels in D
  (possibly because ANG/HAP predictions vanish under strong noise, E3).
- Future-work idea (not run): estimate degradation-induced class bias on agreement clips and use it to correct
  MPI in conflict clips.

## 2026-11-28: POST-HOC EXPLORATORY E5 - group D by class (final exploratory analysis)
- Result: results/posthoc_E5_groupD_by_class_v2c.1_20261128-2138.csv (M1, audio s0 -> s4, group D n 479).
- Role-free change in log p by class: ANG -7.84, HAP -3.56, DIS -0.59, FEA +2.68.
- Label counts face/voice: ANG 128/196, DIS 152/119, FEA 67/146, HAP 132/18.
- Per class, decline larger when the class is the FACE label: ANG -10.04 vs -8.16; DIS -1.48 vs -1.14;
  FEA +0.92 vs +2.14; HAP -3.60 vs -3.79.
- Composition standardisation: dlogp(face) observed -4.01; with the voice-label class mix -4.33; dlogp(voice) -3.11.
  -> Pre-written prediction 4 FAILED: label-class composition does not explain the larger face-label decline.
- Plausible but untested account: at s4 M1's output is dominated by degraded audio and no longer reflects facial
  evidence, so the face label's clean advantage (MPI s0 1.70 in group D) is lost (consistent with RQ3).
- Exploratory analyses CLOSED here (E1-E5). Summary statement drafted for the results chapter.

## Next
- Results summary (4 layers: confirmatory, robustness/sensitivity, pre-specified secondary, exploratory) and Discussion outline; update concept document / supervisor report.

## 2026-11-25: first training pass (protocol v2c of 18 Nov) and re-issued protocol (25 Nov) - recorded retrospectively on 2026-12-17
- First pass (commit 6091737, 2026-11-25 11:12 UTC): M1/M2/M3 trained with notebooks/archive/Train_v2c.ipynb under PROTOCOL_FREEZE_v2c_18112026.md (batch 128, 20% validation actors, M3 as MLP heads with class-balanced CE). Inspected: M3 gate (audio 0.650, visual 0.522), R_model, descriptive clean BAcc (M1 0.757, M2-A 0.721, M2-V 0.488, PoE 0.774). No MPI, H1/H2 or other outcome was computed. Files: results/model_gate_and_diagnostics_v2c_20261125-1421.csv, preds/oof_all.npz.
- Addendum v2c.1 (pre-MPI), commit fb728ff, 13:26 UTC: records what had been seen and that no MPI had been computed.
- PROTOCOL_FREEZE_v2c_25112026.md first appears on GitHub in commit 8ee385a (17:36 UTC), about 6.4 h after the first pass. It specifies batch 64, 15% validation actors and M3 as logistic regression on the simple layer mean. Its status line says it was written before any main model was trained or evaluated; this is not accurate, because the first pass above had been run and its gate/R/descriptive results seen. It does not refer to the 18 Nov document or the first pass. Cause not recorded at the time (the working session had been interrupted and resumed, which may explain it).
- All final results (gate 0.544 / 0.517 on 28 Nov, M1/M2, H1/H2) follow the 25 Nov specification plus the v2c.1 learning-rate addendum. The sha256 of the 25 Nov file was not recorded at the time; registered on 2026-12-17 (results/late_hash_registration_v2c_25112026_*).
- Reported as a deviation: design details (batch size, validation share, M3 method) changed after the first-pass gate/R/descriptive accuracy had been seen; MPI had not been seen. First-pass results are kept and reported beside the final ones.

## 2026-12-17: repository restructured
- Found: NB_FILES in the snapshot cell lacked a comma, so Main_v2c_visual_embeddings and Main_v2c_M3_gate were never copied; the GitHub copy of M3_gate was an old failed run. Drive copies verified (gate 0.5437 / 0.5168, no errors; visual embeddings match the first run, abs diff 0).
- Snapshot before changes: 6434ead. Restructure: b4d99ba (NB_FILES fixed, Extract_Features_v2c and Train_v2c moved to notebooks/archive, README added, final predictions added in predictions/).
- sha256 of the 10 embedding files (+ audio/files.csv, visual/n_frames.npy): results/embedding_file_hashes_v2c.1_20261217-2322.csv. Embedding files stay on Drive.
- Secret scan of notebooks: no tokens.

- Note (2026-12-17): the late hash registration for PROTOCOL_FREEZE_v2c_25112026.md was run twice (results/late_hash_registration_v2c_25112026_*_0028.json and *_0029.json); the two files have identical content (sha256 c5455a0f5448b107e61cfafdcd3107ca778dc3c8ef50564327f24a4bde6ce08d). Both are kept; the log is not edited.

## 2026-12-18: notebook cleanup, restored model/split cell, media outputs removed
- Cleanup of all notebooks (English headings and comments, debug and commented-out cells removed): commits 9d46cde, 3542afe, 07393fc, fc97513, 31172e5, 5b8f59d, 416ea52, 0568460. No code that produces results was changed or re-run; outputs of result cells are as originally produced.
- Restored the cell with the model classes, split_val, standardiser and predict in notebooks/Main_v2c_train_predict.ipynb (taken from commit 11710d6, identical in e222fa2). It had been replaced when train() was edited for lr 1e-4 and was missing from snapshots from 3a682ff on. Verified: n_train/n_val/n_test from split_val(k) equal those in training_log_lr1e-4 for all five folds.
- Found: the determinism line in cell T2 of the training notebook compares a model with itself (always True), so it is not evidence of bit-identical re-runs. Not changed.
- Removed embedded media from notebook outputs: one CREMA-D audio clip (Pilot_v2a_audio) and face-crop or video-frame images (Pilot_v2a_visual, Main_v2c_visual_embeddings, DatasetTesting). Earlier versions remain in the git history (repository public since 2026-12-17).
- Hardware (from notebook outputs): audio embeddings on NVIDIA Tesla T4, visual embeddings on NVIDIA L4, model training (M1/M2) and analyses CPU only.

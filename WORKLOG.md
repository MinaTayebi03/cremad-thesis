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

## Next
- v2c: encoders, fusion heads, training settings, seeds, model-side manipulation diagnostic.
- v2c must also fix, before any RQ1/H1/H2 result is seen (decided 2026-11-09):
  - one PRIMARY fusion model, chosen by a criterion defined in advance and independent of H1/H2
    results; H1 and H2 are confirmatory only on this model (Holm across these two tests);
  - any second fusion model repeats the degradation/MPI analysis as a sensitivity analysis, not a
    second set of confirmatory tests; fusion-strategy comparison is not a separate research question.

## 2026-11-22: feature extraction (v2c)
- Protocol v2c frozen 2026-11-18; sha256 of protocol and frozen inputs recorded in results/freeze_hashes_v2c_*.csv.
- Extract_features_v2c.ipynb run: HuBERT-Base 13-layer time-mean features and DINOv2 ViT-B/14 CLS (16 frames, mean) for 7,364 clean eligible clips; degraded s1-s4 for the 2,254 analysis clips (audio and visual). Files in features_v2c/ (sanity record: feature_extraction_sanity_v2c_20261122-1537).
- Sanity: shapes as expected; feature distance to clean non-decreasing with severity (audio 0.088/0.155/0.316/0.460; visual 0.058/0.150/0.252/0.322).
- Clipping guard (audio, s1-s4): analysis population 18.5/18.9/21.8/30.8%, other eligible clips 2.0/2.1/2.5/4.7%, all eligible 7.0/7.2/8.4/12.7% (matches v2b pilot 7.3/7.4/8.5/13.0 on the eligible pool). Cause: the analysis population (ANG/DIS/FEA/HAP) is louder. To report as a limitation; sensitivity (H1 on never-guarded clips) to be pre-specified in an addendum before any MPI is seen.
- Implementation choices not fixed by the protocol: cv2 INTER_CUBIC for the 224x224 resize; DINOv2 run with fp16 autocast.
- Next: supervisor meeting, then training code (M3 gate first, then M1/M2).

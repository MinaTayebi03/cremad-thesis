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

## Next
- Run the degradation pilot (v2a) and record selected levels in v2b.
- Then v2c: encoders, fusion heads, training details, seeds.

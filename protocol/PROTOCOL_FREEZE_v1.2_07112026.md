# Protocol Freeze v1.2: Addendum to v1 and v1.1 (CREMA-D)
Date: 2026-11-07
Status: ADDENDUM to PROTOCOL_FREEZE_v1_28102026.md and PROTOCOL_FREEZE_v1.1_06112026.md.
Both earlier documents and all frozen files are UNCHANGED. Written BEFORE any model was trained
and BEFORE any model output was seen.
Basis: results/label_structure_primary_v1.1_20261107-0011.csv (exploratory, human labels only)
and lit/LIT_AUDIT_modality_following_07112026.md.

## 1. Scope
This addendum fixes the outcomes, hypotheses, analysis populations, model output space and the
human comparison. It does NOT fix degradation operators, severity levels, manipulation checks,
encoders, fusion heads or the training regime; these belong to Protocol Freeze v2.
Hypotheses below refer to "severity level s" as the ordered levels that v2 will define
(s = 0 is clean).

## 2. Why the outcomes changed (pre-model evidence)
Human-label structure in the v1.1 primary sample (exploratory, no model involved):
- strict (n = 661): FaceVote = intended 393 (59.5%), VoiceVote = intended 196 (29.7%),
  neither 72 (10.9%). All 122 HAP strict clips are FaceVote = intended.
- agree (n = 1,593): common label != intended in 257 clips (16.1%; weighted 20.7%; FEA 33.1%).
- Human AV majority vote in strict follows FaceVote 57.5%, VoiceVote 28.6%, other/tie 13.9%.
Consequence: in strict clips at most one modality carries the intended label, so accuracy against
the intended label mixes opposite degradation effects across label patterns. The mechanistic
question is therefore measured against the human-perceived label of each modality, not against
the intended label. This choice was made after inspecting human labels only.

## 3. Research question (as framed after the literature audit)
Human psychophysics shows reliability-dependent reweighting in face-voice emotion integration
(Collignon et al., 2008; Massaro & Egan, 1996; Piwek et al., 2015). The thesis asks whether
lightweight computational fusion models show the same directional reweighting on naturally
occurring, human-defined face-voice conflict, and how their clip-level modality preference
compares with human audio-visual judgements.

## 4. Model output space
- The classifier is six-class (ANG, DIS, FEA, HAP, NEU, SAD) and outputs a full six-class
  probability distribution.
- All outcomes use the six-class distribution. No renormalisation to four classes.
  (Reason: VoiceVote / FaceVote in strict clips can be a class outside the four target classes,
  e.g. S.)
- Code mapping: A = ANG, D = DIS, F = FEA, H = HAP, N = NEU, S = SAD.
- All analysed predictions are out-of-fold: each clip is predicted by the model whose training
  folds exclude that clip's actor (GroupKFold(5) by actor, unchanged from v1).
- Training targets, training population and training regime: deferred to v2.

## 5. Analysis populations (from eligibility_v1_1.csv, primary_v1_1 = True)
- P_strict: 661 strict clips. All weights = 1, so the primary analysis is unweighted.
- P_agree: 1,593 agree clips, with weights w_v1_1. Used only in secondary analyses.
- neutral_mismatch: not covered here (v1 §5, analysis B, still to be specified).

## 6. Primary outcome: Modality Preference Index (MPI), strict clips only
For clip c, degraded modality m in {audio, visual}, severity s, and seed r:
    MPI(c, m, s, r) = log p(FaceVote_c) - log p(VoiceVote_c)
where p is the model's six-class probability, floored at 1e-6 before the log.
FaceVote_c != VoiceVote_c by definition of strict; both are single, non-N labels.
Per clip, MPI is averaged over seeds: MPI(c, m, s) = mean over r.
Positive MPI = the model favours the face-perceived emotion.

## 7. Primary confirmatory hypotheses
- H1 (audio degradation): in P_strict, MPI increases with audio severity.
- H2 (visual degradation): in P_strict, MPI decreases with visual severity.
Model, fitted separately for m = audio and m = visual:
    MPI ~ 1 + s + (1 | actor) + (1 | clip),  clip nested in actor,  s coded 0..K as numeric.
- Test: two-sided Wald test of the s coefficient (beta_s). A hypothesis is supported only if
  beta_s is significant AND has the predicted sign (H1: beta_s > 0; H2: beta_s < 0).
- Multiplicity: Holm correction across H1 and H2, family-wise alpha = 0.05.
- Robustness (pre-specified, not a separate test): actor-level cluster bootstrap of beta_s
  (10,000 resamples, percentile 95% CI).
- Reported alongside: mean MPI per severity level with actor-bootstrap 95% CIs, and the same
  model with s as a categorical factor (checks the numeric-coding assumption).

## 8. Secondary analyses (pre-specified, not confirmatory, no multiplicity correction)
S1. Quality x Conflict on support for the intact modality's label.
    L_intact(c, m, s) = log p(label of the NON-degraded modality's human vote).
    strict: FaceVote when audio is degraded, VoiceVote when visual is degraded.
    agree: the common label (FaceVote = VoiceVote).
    Model per m: L_intact ~ s * conflict + (1 | actor) + (1 | clip), agree weighted by w_v1_1.
    Expectation: the s slope is more positive in strict than in agree. In agree, L_intact is
    interpreted only as support for the common label, NOT as evidence of modality-following.
S2. Conventional performance and calibration vs the intended label: accuracy, NLL, Brier
    (six-class), by severity x conflict, stratified by label pattern:
    strict: face = intended / voice = intended / neither;
    agree: common = intended / common != intended.
    ECE reported descriptively only.
S3. Hard-prediction align rates (descriptive): face-align = P(argmax = FaceVote),
    voice-align = P(argmax = VoiceVote) per severity (cf. Audio-/Visual-Align Rate in
    AV-EMO-Reasoning).
S4. H1/H2 by intended class (descriptive), noting that HAP strict is entirely face = intended.

## 9. Human comparison (clean condition only)
Human AV vote shares from tabulatedVotes.csv block 3 (audio-visual), counts A, D, F, H, N, S:
    MPI_human(c) = log( (n_AV(FaceVote_c) + 0.5) / (n_AV(VoiceVote_c) + 0.5) )
- C1 (secondary): population level: human face-following (57.5%) vs model clean face-align rate.
- C2 (secondary): clip level: Spearman correlation between MPI_human and clean MPI_model in
  P_strict, actor-level cluster bootstrap 95% CI.
- C3 (exploratory): association of delta_agreement = f_agreement - v_agreement with MPI_human
  and with clean MPI_model (perceived relative reliability).
Feasibility check (before freezing, human data only): AV counts present for all 661 strict clips;
counts sum to numResponses for every clip; numResponses 7-11 (mean 9.62); MPI_human range
-3.04 to 3.14 (mean 0.68, median 0.76); MPI_human > 0 in 62.2%, = 0 in 5.7%, < 0 in 32.1%.
Limitations: different raters per block; ~9-12 ratings per clip; humans rated clean stimuli only;
n_voice = 0 in at least 25% of strict clips, so the +0.5 smoothing bounds MPI_human.

## 10. Deferred to Protocol Freeze v2
Degradation operators and severity levels (and whether they are calibrated to equal steps of a
model-independent metric); manipulation checks; encoders and fusion heads; training targets,
training population and training regime; number of seeds.

## 11. Deviation rule
Any change to sections 4-9 before model outputs are seen requires a further addendum. Any change
after outputs are seen is reported in the thesis as a deviation, with the original analysis also
reported.

## 12. Additional limitations (to write in thesis)
- Outcome choice was informed by the structure of human labels (not model outputs).
- FaceVote and VoiceVote are majority votes of ~9-12 raters and contain rater-sampling noise.
- The analysis is associational with respect to conflict (observed) and causal only with respect
  to degradation (manipulated) within each conflict condition.

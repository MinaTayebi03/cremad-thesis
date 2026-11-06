# Protocol Freeze v1: Conflict Operationalization (CREMA-D)
Date: 2026-10-28
Status: frozen BEFORE any model output was seen.
Files: summaryTable.csv, tabulatedVotes.csv, frozen_cells_v1.csv, d2_all_clips_v1.csv

## 1. Data
- CREMA-D, 7,442 clips, 91 actors (Cao et al., 2014).
- Human ratings in three blocks of tabulatedVotes.csv (verified: match rate 1.000 with summaryTable):
  block 1 = audio-only, block 2 = face-only, block 3 = audio-visual.
- Clip name: actor_sentence_emotion_level. "XX" level code: definition NOT yet verified.
  Do not interpret beyond "code XX" until checked against Cao et al. (2014) / README.

## 2. Constructs (kept separate)
- Degradation: reduced signal quality, applied by us. (defined in a later freeze)
- Semantic conflict (A): human-perceived majority label of audio-only differs
  from face-only majority label (observational, model-independent, associational).
- Predictive disagreement: model outputs differ. NOT used to define conflict.

## 3. Clip categories (summaryTable VoiceVote vs FaceVote)
- ambiguous: either modality has a tied majority (label contains ":"). Excluded.
- agree: both single labels, identical.
- neutral_mismatch: both single, different, one of them = N.
- strict: both single, different, neither = N.

## 4. Primary analysis (A): strict vs agree
- Target classes: DIS, ANG, FEA, HAP. (NEU: 2 strict clips; SAD: ~50; excluded from conflict analysis, SAD descriptive only.)
- Eligibility: v_agreement >= 0.4 AND f_agreement >= 0.4 (agreement = majority-vote share, tabulatedVotes), applied to BOTH groups.
- Strata: class | intensity code | v_agreement bin | f_agreement bin, bins = (0.39, 0.55, 0.70, 1.01].
- Weights: agree weight = n_strict / n_agree per stratum; strict weight = 1.
- 6 of 673 strict clips had no agree match in their stratum and are dropped.
- Final sample: strict = 667, agree = 1,616 raw clips (weight sum 667; ESS 848.3; max weight 3.0). Total 2,283 raw clips.
- Balance (SMD strict - agree, before 4-class filter -> after weighting):
  v_agreement -0.90 -> -0.045; f_agreement -0.30 -> -0.055; v_lvl -0.57 -> -0.082; f_lvl -0.27 -> -0.032.
  (Intermediate stage 3, unweighted: -0.69, -0.33, -0.36, -0.16.)
- Class counts (strict / agree raw): ANG 174/649, DIS 224/261, FEA 147/405, HAP 122/301.
- Fold counts (strict / agree raw): 108/295, 131/311, 152/339, 148/376, 128/295. 91 actors in both groups.
- Folds: GroupKFold(5) by actor (sklearn default, deterministic).

## 5. Secondary analysis (B), to be specified after this freeze
- neutral_mismatch restricted to voice=N subtype (1,513 of 1,632 in pool3; face=N n=119 excluded).
- Own weighting vs agree; SMD, ESS, max weight per class (watch ANG, n=112).
- Wording: "consistent with reduced or absent emotion-specific evidence in one modality",
  not "audio lacks information". Not placed on an ordinal severity scale
  (agree -> neutral_mismatch -> strict is NOT assumed ordinal; Level/agreement trends non-monotonic).

## 6. Exploratory (C): strength of conflicting evidence
- Within strict only, by v_agreement / f_agreement.
- Named "strength of conflicting evidence (confounded with perceptual ambiguity)", NOT conflict severity.

## 7. Unresolved
- Graded semantic conflict: not operationalized. Gap wording candidate:
  "graded degradation x binary human-perceived semantic conflict" (needs literature audit).
- XX code definition.
- Training regime (clean-only vs degradation-aware): open.
- Degradation design (audio-only / face-only experiments, levels) and manipulation checks: later freeze.
- Dataset mirror verification (7,442 audio + video, filenames match): pending.

## 8. Known limitations (to write in thesis)
- Conflict is observational; effects of conflict and interaction are associational.
- Matching balances only observed variables (human-perceived agreement, level, class, intensity code),
  not model-side difficulty (recording quality, actor, sentence).
- Majority votes come from ~9-12 raters; low agreement may reflect rater sampling noise.
- Intensity code XX dominates (998 of 1,089 per non-NEU class); intensity gives little matching information.
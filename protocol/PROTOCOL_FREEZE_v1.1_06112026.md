# Protocol Freeze v1.1: Addendum to v1 (CREMA-D)
Date: 2026-11-06
Status: ADDENDUM to PROTOCOL_FREEZE_v1_28102026.md. The original v1 document and
frozen_cells_v1.csv are UNCHANGED. Written BEFORE any model output was seen.
New files referenced: qc_media_v1.csv, qc_face_v1.csv, eligibility_v1_1.csv
(eligibility_v1_1.csv: one row per clip, all 7,442; columns include in_frozen, E1, E2, remux,
face_flag, rms_flag, primary_v1_1, w_v1, w_v1_1)

## 1. Scope
This addendum records dataset-level quality control (QC) carried out after v1 and the
primary-analysis eligibility rules that follow from it. It does NOT change any v1 construct,
clip category, target class, eligibility threshold on agreement, stratum definition, bin edges,
weighting algorithm or fold assignment. It resolves two items listed as open in v1 §7
(mirror verification; meaning of "XX").

## 2. Dataset mirror verification (resolves v1 §7, "pending")
- Mirror: Kaggle `orvile/crema-d-emotional-multimodal-dataset`.
- File counts: 7,442 WAV, 7,442 MP3, 7,442 FLV. Clip IDs identical across the three formats
  and identical to `summaryTable.csv` FileName (0 missing in any direction).
- `summaryTable.csv` and `tabulatedVotes.csv` from the mirror are identical, cell by cell,
  to the reference copies used in v1 (0 differing cells in all compared columns).
- Decodability: all 7,442 WAV readable (all 16 kHz, mono); all 7,442 FLV open and return a
  first frame (all 29.97 fps).
- README provenance: official repository CheyneyComputerScience/CREMA-D, commit
  1658cd342dff90010aa843eaeebd53610a08b1dc, README.md
  sha256 bf3d3a070bf3dfb8eaceb0378fdb007388796bd24924e71fb17d0f65564136da.
  Kaggle-mirror README.md: sha256 identical (bf3d3a07...136da; 263 lines, 13,316 bytes),
  i.e. byte-for-byte the same file as the official GitHub README at that commit.

## 3. Intensity code "XX" (resolves v1 §7)
- README, "Filename labeling conventions", verbatim: "and emotion level (in parentheses is the
  two letter code used in the fourth part of the filename): Low (LO), Medium (MD), High (HI),
  Unspecified (XX)".
- Same wording verified in the Kaggle-mirror README.md (line 185, identical to the GitHub copy).
- Interpretation is limited to "Unspecified". No further meaning is attributed.
- Observed distribution (unchanged from v1): per non-NEU class, LO/MD/HI = 91 clips each and
  XX = 998; NEU = 1,087 clips, all XX.

## 4. Exclusion criterion E1: README-documented stimulus defects
- Definition: clips that the README names as not matching their filename.
- Rationale: the human ratings for these clips may not correspond to the named stimulus, so
  their voice/face majority labels (and therefore their conflict category) are not interpretable.

| file            | README note                                                        | v1 cat           | in frozen |
|-----------------|--------------------------------------------------------------------|------------------|-----------|
| 1064_IEO_DIS_MD | FLV and MP3 ~1 min long, contain all emotional displays for IEO     | strict (DIS)     | yes       |
| 1064_TIE_SAD_XX | FLV/MP3 have no duration                                           | neutral_mismatch | no        |
| 1076_MTI_NEU_XX | FLV/MP3 very short, no audio (WAV fine)                            | agree            | no        |
| 1076_MTI_SAD_XX | MP3/WAV no audio, very short; FLV error picture                    | neutral_mismatch | no        |

- Effect on frozen sample: 1 clip (1064_IEO_DIS_MD), which also meets E2.

## 5. Exclusion criterion E2: audio-video duration correspondence
- Measure: dur_ratio = v_dur / a_dur, where v_dur = FLV frame count / fps (OpenCV container
  header) and a_dur = WAV samples / sample rate.
- Rule: primary-analysis eligible only if 0.95 <= dur_ratio <= 1.05.
- Rationale: outside this range, temporal correspondence between the audio and visual streams
  cannot be assumed reliably. This is NOT a judgement that the video is of poor quality.
- No trimming: video is NOT trimmed to audio length, because there is no evidence about where
  the surplus (or missing) video is located; trimming would impose an unverified alignment.
- Threshold choice: selected after inspecting the dur_ratio distribution (77 / 76 / 65 clips
  outside [0.95,1.05] / [0.9,1.1] / [0.8,1.25]) but before any model output was seen.
- All clips: 77 flagged (6 shorter video, 71 longer video). 56 of them form one cluster
  (ratio ~1.49; v_dur ~3.337 s vs a_dur ~2.24 s).
- Frozen sample: 24 flagged (agree 18, strict 6), from 15 actors (actor 1064: 4 clips).
  - By class (agree/strict): ANG 8/0, DIS 6/5, FEA 3/1, HAP 1/0.
  - By fold (agree/strict): 0: 4/1, 1: 4/4, 2: 3/0, 3: 2/1, 4: 5/0.
- Raw files are not deleted; flags are kept in qc_media_v1.csv and eligibility_v1_1.csv.

## 6. Flag-only QC (NOT exclusion criteria)
- Face detection (OpenCV Haar frontal face, 3 frames at 15-85% of the clip): face_hits < 3 in
  38 clips overall, 9 in the frozen sample (agree 5, strict 4), 0 overlapping with E2.
  Detector failure does not by itself imply an unusable visual modality. Flag only, unless
  manual inspection provides other evidence (any such change requires a further addendum).
- Re-muxed FLV: the README lists 28 FLV files that lacked audio until 2020-12-16 and were
  re-created from the WAV files. Raters may therefore have seen the audio-visual presentation
  of these clips without sound, which could affect MultiModalVote only. The conflict definition
  uses VoiceVote and FaceVote only. 8 in frozen sample, 2 also meet E2. Flag only.
- Low audio energy: rms < 0.005 in 16 clips overall; in frozen sample: 0. Flag only.

## 7. Primary-analysis sample (v1.1)
- Eligibility: in frozen_cells_v1.csv AND NOT E1 AND NOT E2 (24 clips removed).
- Weights: recomputed with the identical v1 algorithm (strata = class | intensity code |
  v_agreement bin | f_agreement bin; bins (0.39, 0.55, 0.70, 1.01]; agree weight =
  n_strict / n_agree per stratum) on the eligible clips only.
- Consequence of the unchanged algorithm: strata that lose all their strict clips also lose
  their agree clips (5 additional agree clips). Strict clips left without an agree match: 0.
- Result: strict 661, agree 1,593 (total 2,254); agree weight sum 661.0; ESS 823.8; max weight 3.0.
- Class counts (strict / agree raw): ANG 174/641, DIS 219/250, FEA 146/402, HAP 122/300.
- Fold counts (strict / agree raw): 0: 107/291, 1: 127/307, 2: 152/334, 3: 147/373, 4: 128/288.
- Weighted SMD (strict - agree): v_agreement -0.040, f_agreement -0.051, v_lvl -0.086, f_lvl -0.037.
- Folds: unchanged from v1 (GroupKFold(5) by actor).

## 8. Pre-specified sensitivity analysis
- S1: the full v1 frozen sample (2,283 clips: strict 667, agree 1,616) with the original v1
  weights, i.e. E1/E2 clips included. Primary (v1.1) and S1 results are both reported.

## 9. Clarification of v1-reported balance values (no change to sample or weights)
- The v1 SMDs (-0.045, -0.055, -0.082, -0.032) were computed on the weighted pool BEFORE the
  6 unmatched strict clips were dropped (673 strict).
- Recomputed on the final v1 sample of 2,283 clips: v_agreement -0.039, f_agreement -0.050,
  v_lvl -0.085, f_lvl -0.034. The v1 sample definition and weights are unaffected.

## 10. Still unresolved (carried forward from v1 §7)
- Graded semantic conflict: not operationalized.
- Training regime (clean-only vs degradation-aware).
- Degradation design (audio-only / face-only, levels) and manipulation checks: next freeze.

## 11. Additional limitations (to write in thesis)
- The E2 threshold was chosen after inspecting the QC distribution (not model outputs).
- Durations come from container headers; frame counts were verified by full decoding only for
  the 3 most extreme clips.
- Actor 1064 accounts for 4 of the 24 excluded frozen clips and 2 of the 4 E1 clips, so
  actor-level recording problems are possible.
- Exclusion removes 6 strict and 23 agree clips (18 flagged + 5 via stratum loss), so the
  primary sample differs slightly from the v1 sample.

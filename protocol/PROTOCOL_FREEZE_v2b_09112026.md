# Protocol Freeze v2b: Final Severity Levels (CREMA-D)
Date: 2026-11-09
Status: Addendum to v1, v1.1, v1.2, v2a and v2a.1 (all unchanged). Records the severity levels
selected mechanically by the v2a §7 rule from the degradation pilot, and the deviations and
diagnostics required by v2a / v2a.1. Written BEFORE any fusion model was trained and BEFORE any
fusion-model output was seen. No fusion-model prediction, MPI, conflict-related or intended-based
outcome was used to select these levels.

## 1. Final severity levels
| Level | Target R | Audio: pink noise, SNR re high-energy speech frames | Visual: Gaussian blur, k = sigma / face-crop width |
|---|---|---|---|
| s0 | 1.00 | clean | clean (k = 0) |
| s1 | 0.75 | 20 dB | 0.015 |
| s2 | 0.50 | 14.5 dB | 0.023 |
| s3 | 0.25 | 4.5 dB | 0.033 |
| s4 | 0.10 | -4.5 dB | 0.041 |
Operators exactly as v2a §3-4 (audio reference amended by v2a.1). In the main experiment the
noise seed tag for each level is the level name ("s1".."s4"), i.e. noise realizations differ from
the pilot; the visual operator is deterministic.

## 2. Probe adequacy (v2a §6)
- Audio (eGeMAPS): clean OOF BAcc 0.504 (actor-bootstrap 95% CI 0.483-0.524).
- Visual (MediaPipe blendshapes): clean OOF BAcc 0.571 (95% CI 0.547-0.595).
Both >= 0.30; the rule was applied to both modalities.

## 3. Audio selection and verification
Pilot grid R: 20 dB 0.724; 10 dB 0.311; 5 dB 0.258; 0 dB 0.184; -5 dB 0.089; -10 dB 0.097
(isotonic: -5/-10 pooled at 0.093).
Verification (new, independent noise realizations):
| Level | SNR | Target | R (95% CI) | abs dev | STOI | clipping guard |
|---|---|---|---|---|---|---|
| s1 | 20 dB | 0.75 | 0.723 (0.668-0.780) | 0.028 | 0.88 | 7.3% |
| s2 | 14.5 dB | 0.50 | 0.468 (0.413-0.523) | 0.032 | 0.81 | 7.4% |
| s3 | 4.5 dB | 0.25 | 0.249 (0.202-0.298) | 0.001 | 0.61 | 8.5% |
| s4 | -4.5 dB | 0.10 | 0.085 (0.059-0.111) | 0.015 | 0.39 | 13.0% |
Realized SNR within +/-0.5 dB of target for 100% of clips at every pilot level.

## 4. Visual selection and verification
Pilot grid R (blendshape probe): k .005 0.995; .01 0.945; .02 0.586; .04 0.110; .06 -0.017; .08 0.000
(isotonic: .06/.08 pooled at -0.009). Interpolation in log k.
Verification (re-extraction at the selected values; the operator is deterministic, so this checks
the interpolation rather than a new random realization):
| Level | k | Target | R (95% CI) | abs dev | landmark success | clips with zero landmark frames | SSIM |
|---|---|---|---|---|---|---|---|
| s1 | 0.015 | 0.75 | 0.817 (0.768-0.866) | 0.067 | 1.000 | 0.0% | 0.836 |
| s2 | 0.023 | 0.50 | 0.495 (0.449-0.543) | 0.006 | 0.999 | 0.0% | 0.754 |
| s3 | 0.033 | 0.25 | 0.301 (0.253-0.349) | 0.051 | 0.977 | 0.2% | 0.683 |
| s4 | 0.041 | 0.10 | 0.107 (0.061-0.154) | 0.007 | 0.885 | 1.5% | 0.643 |
All levels accepted (|dev| <= 0.07). s1 is close to the tolerance; in s1 and s3 the verified R is
above target, consistent with mild curvature of R in log k. No refinement was required.

## 5. Deviations from v2a (recorded before the affected results were seen)
D1 (audio s1). Target 0.75 was not bracketed at the mild end of the audio grid (R(20 dB) = 0.724);
v2a has no mild-end rule. 20 dB was taken directly as the s1 candidate because |R - 0.75| = 0.026
is within the acceptance tolerance and the bootstrap CI (0.676-0.774) contains 0.75. Verified (0.723).
D2 (v2a.1). Audio reference threshold changed from -40 dB to -20 dB re clip peak after an
implementation check, before any probe output (see v2a.1).

## 6. Mandatory diagnostics and their interpretation
- Visual landmark failure (pre-registered reporting): see section 4. s4 (k 0.041) lies before the
  collapse zone (k 0.04-0.06 in the pilot: success 0.90 -> 0.16); only 1.5% of clips have complete
  landmark failure at s4.
- Landmark-free HOG probe (diagnostic only, no veto): R_HOG at s1-s4 = 0.797, 0.624, 0.449, 0.315
  (pilot grid: .02 0.693; .04 0.328; .06 0.158; .08 0.096). Success-only blendshape R equals the
  overall R at k 0.04 (0.113 vs 0.110), so the blendshape drop is not caused by landmark failure.
  Pre-registered case 2 applies: the blendshape probe declines faster than the landmark-free probe,
  so part of its drop reflects loss of expression encoding in MediaPipe blendshapes under blur.
  The selected visual levels may therefore remove less visual information than R indicates.
  Selection unchanged; reported in the thesis.
- Audio diagnostics: floor_db and active_fraction_20 stored per clip (v2a.1 §4); descriptive only.
- R_analysis vs R_rest: audio R_analysis < R_rest at every level; visual similar. Reported.

## 7. Carried forward to v2c
Because both probes are hand-crafted and may differ in noise/blur sensitivity from the main
encoders, v2c must pre-specify a report-only, model-side manipulation diagnostic: performance of the
main model's own audio and visual unimodal branches against VoiceVote / FaceVote at s0-s4. It has
no role in level selection (levels are fixed here) and serves only to interpret null results.

## 8. Unchanged
All outcomes, hypotheses and analyses (v1.2 as amended by v2a §9), populations, folds and the
deviation rule.

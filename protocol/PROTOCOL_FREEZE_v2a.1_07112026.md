# Protocol Freeze v2a.1: Addendum to v2a (audio reference power)
Date: 2026-11-07
Status: Addendum to PROTOCOL_FREEZE_v2a_07112026.md. Amends v2a §3 only; all other frozen
degradation rules remain unchanged. Written after a pre-model implementation check of the audio
operator and BEFORE any probe or fusion-model outcome was computed or examined.

## 1. Reason for the deviation
The -40 dB relative-to-peak threshold specified in Protocol v2a was found during pre-model
implementation QC to classify essentially the entire waveform as active in a large proportion of
CREMA-D clips (median active fraction = 1.00), due to heterogeneous and relatively elevated
recording noise floors. Before any probe or fusion-model outcomes were examined, the threshold was
therefore amended to -20 dB relative to clip peak. This retains the prespecified principle of
estimating reference power from high-energy speech frames while preventing background/silent
regions from systematically dominating the SNR reference. This operational definition is not
claimed to be equivalent to the standardized ITU-T P.56 active speech level.

## 2. Evidence (implementation QC, 300 randomly sampled clips, seed 0; frames 25 ms / hop 10 ms)
- Clip noise floor (5th percentile of frame energy, dB re clip maximum): median -25.5;
  IQR -31.8 to -21.0; range -46.2 to -9.3.
- Fraction of frames selected: at -40 dB median 1.00 (5th pct 0.92); at -30 dB median 1.00;
  at -20 dB median 0.58 (range 0.16 to 1.00).
- Test clip 1001_DFA_ANG_XX: realized SNR equal to target at every grid level; deterministic noise;
  STOI decreasing with SNR; clipping guard active only at -10 dB.

## 3. Amended definition (replaces the "Active-speech level" item of v2a §3)
- Frame energy E_t over frames of 25 ms, hop 10 ms; E_max = maximum frame energy of the clean clip.
- Selected frames: M_t = 1 if E_t >= E_max - 20 dB.
- Reference power P_ref = mean power of the clean-signal samples belonging to selected frames.
- Mixing unchanged: noise scaled so that P_ref / P_noise = 10^(SNR/10).
- Terminology in the thesis: "SNR referenced to high-energy speech frames" (reference power =
  speech-active-frame reference power). Not "active speech level".
- The threshold is fixed (not clip-specific or adaptive). Clips in which nearly all frames are
  selected are neither excluded nor treated differently.

## 4. Audio diagnostics stored for every clip (computed on the clean clip)
- active_fraction_20: fraction of frames with M_t = 1.
- floor_db: 5th percentile of frame energy in dB re E_max.
Both are QC / descriptive recording-quality indicators. They do not enter any confirmatory model.
No exploratory regression on them is pre-committed; at minimum their distributions and their
relation to realized degradation and probe behaviour are described.

## 5. Unchanged
Pink noise operator, seeds, clipping guard, pilot grid, manipulation checks, probe specification,
level-selection rule, v2a amendment of v1.2 §7, and the deviation rule.

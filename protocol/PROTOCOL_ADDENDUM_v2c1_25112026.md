# Protocol Addendum v2c.1

Date: 2026-11-25 (frozen before any MPI value is computed)
Parent protocol: PROTOCOL_FREEZE_v2c_18112026.md (unchanged except where stated below)
Supervisor: approved the model design and structure (meeting of 2026-11-25).

## 1. Information state at the time of this addendum

Seen: feature-extraction sanity checks, guard rates, and the training output in
results/model_gate_and_diagnostics_v2c_20261125-1421.csv (M3 adequacy gate, R_model(s),
descriptive clean BAcc of M1/M2A/M2V/POE).
Not seen: any MPI value, any effect estimate for H1/H2/RQ4, or any model output on the
(Face vote, Voice vote) conflict contrast. Items below were therefore fixed after the
gate and R_model but before MPI.

## 2. Gate outcome (recorded)

Audio (HuBERT, VoiceVote): clean OOF BAcc 0.650 (95% CI 0.634-0.667), n=6,726, PASS.
Visual (DINOv2, FaceVote): clean OOF BAcc 0.522 (95% CI 0.495-0.547), n=6,900, PASS.
Threshold 0.30 as in v2c. Nothing else changes; M1/M2/M3 and all hyperparameters are as frozen.

## 3. Changes and additions

### 3.1 Guard sensitivity for H1 (exploratory-sensitivity, pre-MPI)
Rerun the H1 primary contrast on the subset of analysis clips with guard_s1..guard_s4 all
False (never clipped by the 0.999 guard at any level). Same model, same contrast, same
bootstrap. Report n clips, n actors, and agree-group ESS for the subset, and the estimate
beside the primary one. Reason: guard rate in the analysis population (18.5/18.9/21.8/30.8%
for s1-s4) is above the eligible-population rate (7.0/7.2/8.4/12.7%). Not part of the Holm family.

### 3.2 Model-R sensitivity contrast (exploratory-sensitivity, pre-MPI)
Add one linear contrast per hypothesis with centred (1 - R_model(s)) weights, using the
M3 R values (rows analysis=R_model, model=M3A for H1, M3V for H2) read programmatically from
the CSV above (not typed). Approximate values, for orientation only:
audio  -0.574, -0.139, 0.078, 0.258, 0.379
visual -0.248, -0.101, 0.005, 0.099, 0.244
The probe-based weights frozen in v2c remain the pre-specified sensitivity contrasts;
this one is labelled "post-R, pre-MPI". Not part of the Holm family.

### 3.3 Model-level readouts (descriptive)
Report the same H1/H2 contrasts for the PoE and M1 outputs separately (primary uses the
frozen v2c definition; this only splits reporting by model). No new tests.

## 4. Limitations to be stated in the thesis

1. Manipulation asymmetry: at s4, model-level R is 0.047 (audio) vs 0.508 (visual).
   H2 therefore has a smaller manipulated range than H1; a null H2 result supports only
   "no effect detected over this range with this encoder", not absence of effect.
2. DINOv2 is not face- or emotion-specific; apparent blur robustness is a hypothesis, not tested.
3. Visual heads stop very early (best epoch 0-2 in most runs) with large seed variance;
   hyperparameters were frozen, so they were not tuned. Averaging over 5 seeds is used.
4. Audio expert is much stronger than visual (clean BAcc vs intended emotion 0.721 vs 0.488),
   so the MPI baseline leans toward voice; hypotheses concern change with degradation.
5. Conclusions are limited to this encoder pair (HuBERT-Base, DINOv2 ViT-B/14).
6. CI columns on R_model rows in the results CSV are on the R scale, not BAcc.

## 5. Deviation rule

Any change after this addendum is reported as a deviation, with the original analysis
also reported.

# Protocol Freeze v2c: Models, Training and Diagnostics (CREMA-D)
Date: 2026-11-25
Status: Addendum to v1, v1.1, v1.2, v2a, v2a.1 and v2b (all unchanged). Fixes the encoders, the
multimodal models, the training procedure, the seed handling and the model-side diagnostics.
Written BEFORE any main multimodal model was trained or evaluated. The degradation probes of v2a/v2b
were trained earlier for calibration only.

## 1. Model overview
| Model | Role | Input | Target | Loss |
|---|---|---|---|---|
| M1 | Primary (confirmatory H1/H2) | concatenated audio + visual embeddings -> MLP | intended emotion (6 classes) | unweighted cross-entropy |
| M2 | Sensitivity / reference | two unimodal experts (M2-A, M2-V) combined by class-prior-corrected Product of Experts | intended emotion (6 classes) | unweighted cross-entropy (per expert) |
| M3 | Diagnostic only | unimodal linear heads (M3-A, M3-V) | VoiceVote (M3-A), FaceVote (M3-V) | balanced cross-entropy |

## 2. Encoders (Group A)
Both encoders are pretrained and kept completely frozen. No fine-tuning, adapters or other
task-specific adaptation of either encoder.

### 2.1 Audio
- Encoder: HuBERT-Base (checkpoint `facebook/hubert-base-ls960`).
- Selection criterion (fixed in advance, independent of results): a widely used self-supervised speech
  encoder with strong emotion-recognition performance, chosen so that an explicit noise-robustness
  objective in pretraining (as in WavLM) was not part of the selection rationale. No claim is made that
  HuBERT lacks noise robustness.
- Pipeline: full clip waveform (16 kHz mono) -> degradation (v2b level, v2a.1 operator) -> HuBERT.
  No temporal window is applied to audio: speech usually starts at the beginning of the clip, and the
  SNR reference is defined over the whole clip.
- Representation: hidden states of all 13 layers (input embedding layer + 12 transformer layers), each
  averaged over time; stored per clip and condition (13 x 768).
- Layer combination for M1 and M2-A: z_A = sum_l alpha_l * h_l, with alpha = softmax of 13 learnable
  parameters initialised equally, learned jointly with the head on clean training data only. After
  training, alpha is fixed and identical for every clip and every severity level. This is static
  layer weighting, not input- or severity-dependent modality weighting.

### 2.2 Visual
- Encoder: DINOv2 ViT-B/14 (checkpoint `facebook/dinov2-base`).
- Pipeline (in this order): sequential decoding of all frames -> selection of 16 frames ->
  fixed clean face crop (v2a §4 box) -> degradation (v2b level) -> resize to 224 x 224 (bilinear,
  aspect ratio not preserved) -> ImageNet normalisation -> DINOv2 -> CLS token -> mean over the 16 frames
  (768-dimensional).
- Frame selection: indices = round(linspace(round(0.15*(N-1)), round(0.85*(N-1)), 16)), where N is
  the number of frames actually decoded. 16 frames were chosen to cover the temporal window uniformly
  at a computationally feasible cost. The window is the same as in the visual calibration probe.
- Implementation note: frames are selected after full sequential decoding instead of the frame-seek
  used in the pilot. This does not change the definition of the degradation operator; the exact frames
  may differ slightly from the pilot, and the change is recorded as an implementation improvement.
- Temporal averaging discards frame order; this is accepted for the present question.

### 2.3 Conditions to compute
Audio degradation does not change the video and vice versa. Audio embeddings are computed for clean +
4 audio levels; visual embeddings for clean + 4 visual levels (5 conditions each, all 7,364 eligible
clips). The nine evaluation conditions combine a degraded embedding of one modality with the clean
embedding of the other.

### 2.4 Adequacy gate (pre-specified operational threshold)
Each encoder must reach a clean out-of-fold balanced accuracy of at least 0.30 (chance 1/6) with its M3
diagnostic head, on its own modality's human-perceived emotion (VoiceVote for audio, FaceVote for
visual). 0.30 is a pre-specified operational adequacy threshold, not a literature standard. If either
encoder fails, a documented protocol addendum is required before any fusion result (M1, M2, MPI) is
computed or examined.

## 3. Fusion models (Group B)
### 3.1 M1 (primary)
- [z_A ; z_V] (concatenation) -> MLP (one hidden layer, 256 units, ReLU, dropout 0.3) -> 6-class softmax.
- No reliability estimator, modality-quality score, dynamic modality weights, or reliability-aware
  attention or gating.
- Rationale (fixed before any result): the model uses learned feature-level fusion through
  concatenation and a small MLP, because this architecture combines both modalities without explicitly
  encoding reliability estimation or reliability-dependent modality weighting. This allows
  reliability-dependent preference shifts, if observed, to emerge from the model rather than being
  imposed by the fusion rule. The claim is that M1 has no explicit reliability mechanism, not that it
  cannot adapt.
- Frozen encoders prevent task-specific adaptation of the representation functions during multimodal
  training, allowing the study to examine how a fixed representation pipeline and a learned fusion head
  respond to controlled reliability changes.

### 3.2 M2 (sensitivity / structured late-fusion reference)
- M2-A and M2-V: the same MLP as M1 (256 hidden units, ReLU, dropout 0.3, 6-class softmax), each with
  one modality's embedding as input (M2-A uses the same static learned layer combination as M1).
- Fusion (class-prior-corrected Product of Experts):
  P_PoE(y) = [P_A(y) * P_V(y) / pi(y)] / sum_j [P_A(j) * P_V(j) / pi(j)],
  where pi(y) is the class prior in the training actors of the same fold. Dividing once by the prior
  avoids counting it twice when combining two posteriors trained on the same label distribution.
  (New decision in v2c; not part of any earlier design.)
- Rationale: PoE has an algebraic mechanism through which a less informative, flatter unimodal
  posterior can exert less influence on the fused prediction. It is therefore less neutral for testing
  spontaneous reliability-dependent preference shifts than M1, and serves as a comparison model with an
  explicit probabilistic fusion rule, not as an ideal observer. Its predictions are not assumed to
  satisfy H1/H2: a degraded expert can be confidently wrong.

### 3.3 Confirmatory scope
H1 and H2 are confirmatory tests on M1 only (Holm across these two tests, v1.2 as amended by v2a §9).
The same MPI and degradation analyses are repeated for M2 as a sensitivity analysis without
confirmatory tests. Fusion strategy is not a separate research question.

## 4. Training (Group C)
### 4.1 Data and targets
- Training data: all eligible clips (7,364; E1/E2 excluded) of the training actors in each outer fold,
  clean condition only, including agreement, strict-conflict, neutral-mismatch and ambiguous clips and
  all six emotions.
- M1 and M2 targets: intended emotion (6 classes). Human modality-specific and audio-visual votes are
  not used as training targets for M1 or M2.
- Because the intended emotion matches FaceVote more often than VoiceVote within strict-conflict clips
  (59.5% vs 29.7%), this training distribution may contribute to the model's baseline relative
  preference at s0. This possible baseline effect is distinguished from reliability sensitivity, which
  is evaluated through changes in MPI across severity levels.
- M3 targets: VoiceVote (M3-A) and FaceVote (M3-V); only clips with a single (non-tied) vote for that
  modality.

### 4.2 Loss
- M1, M2-A, M2-V: standard unweighted cross-entropy. Class weighting is not applied because predicted
  probabilities are used in MPI, NLL and Brier score.
- M3-A, M3-V: balanced class weights (logistic regression, class_weight = "balanced"), consistent with
  the calibration probes, because their objective is diagnostic and they are evaluated by balanced
  accuracy.

### 4.3 Folds, validation and fixed hyperparameters (no hyperparameter search)
- Outer folds: the v1 GroupKFold(5) by actor. All reported predictions are out-of-fold.
- Validation: within each outer fold, 15% of the training actors (split by actor, never by clip) are
  held out as a clean validation set. The split uses a fixed seed per fold.
- Feature standardisation: mean and standard deviation per feature from the training actors of the
  fold only.
- M1 / M2 settings (fixed, not tuned): hidden 256, ReLU, dropout 0.3, AdamW, learning rate 1e-3,
  weight decay 1e-2, batch size 64, maximum 100 epochs, early stopping on clean validation loss with
  patience 10; the checkpoint with the lowest clean validation loss is kept. For M1 and M2 the
  validation loss is the intended-emotion cross-entropy.
- M3: logistic regression (StandardScaler + LogisticRegression, class_weight = "balanced", C = 1.0,
  max_iter = 5000), as in the calibration probes; no early stopping.
- No degraded data, conflict information, MPI or human-vote outcome is used in training, validation,
  early stopping or any model choice.

### 4.4 Seeds and aggregation
- M1, M2-A and M2-V: 5 seeds per outer fold (initialisation and batch order). M3 is deterministic.
- MPI per clip (v1.2 §6, interpretation (a)):
  MPI(c, m, s) = (1/5) * sum_r [ log p_r(FaceVote_c) - log p_r(VoiceVote_c) ],
  i.e. MPI is computed for each seed and then averaged; probabilities are not averaged first.
  Probabilities are floored at 1e-6 before the log (v1.2).
- Clips are the units of statistical inference; seeds are training replications, not observational
  units. The primary analysis is therefore conditional on the training procedure and seed set.
- Descriptive robustness: the H1 and H2 trend contrasts are also reported separately for each seed,
  with the number of seeds showing the predicted direction.
- Secondary probabilistic outcomes (NLL, Brier, accuracy) are computed per seed and averaged.

## 5. Diagnostics (M3)
- M3-A: logistic regression on the simple mean of the 13 time-averaged HuBERT layers,
  (1/13) * sum_l h_l. M3-V: logistic regression on the mean CLS over 16 frames.
- Trained on clean data only, out-of-fold by actor; evaluated at s0-s4 of its own modality.
- Reported: clean balanced accuracy (adequacy gate, §2.4) and R_model(s) =
  (BAcc(s) - 1/6) / (BAcc(clean) - 1/6) at each level, with actor-bootstrap 95% CIs.
- Role: the unimodal diagnostic heads assess degradation sensitivity of the shared encoder
  representations rather than the internal decision process of the primary fusion MLP. They are used
  diagnostically only and do not determine degradation levels, model selection, or hypothesis-test
  outcomes.
- Limitation: M3-A uses the simple layer mean, whereas M1 and M2-A use a learned static layer
  combination. M3-A therefore does not evaluate exactly the audio representation used in M1. A weak
  M3-A result does not show that the M1 audio representation is inadequate; a passed gate confirms only
  the adequacy of the simple-mean representation for VoiceVote.

## 6. Analysis (unchanged)
Outcomes, populations and analyses are as in v1.2, amended by v2a §9 (severity as an ordered
categorical factor; linear-trend contrast -2..+2; Holm across H1/H2; actor-level bootstrap; s4 - s0
sensitivity). M2 analyses are sensitivity analyses. The levels are those of v2b.

## 7. Decision history recorded in this protocol
- An earlier suggestion to use the same unimodal heads both as PoE experts and as diagnostics was
  discarded: M2 experts and M3 heads have different targets and losses.
- The class-prior correction of PoE is a new decision in v2c.
- Batch size is 64 (no earlier value was set).

## 8. Deviation rule
As in v1.2 §11: changes before M1/M2 outputs are seen require a further addendum; changes afterwards
are reported as deviations with the original analysis also reported. Code is checked against this
protocol; settings are not changed on the basis of observed results.

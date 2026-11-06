# Targeted Literature Audit: Directional Modality-Following under Conflict × Degradation
Date: 2026-11-07
Status: Working audit (pre-v1.2). Based on web search results and abstracts; full texts NOT yet read
unless stated. arxiv.org full-text pages could not be fetched from the analysis environment, so all
arXiv items below must be read in full before final thesis wording.

## Audit question
Have computational audio-visual emotion-recognition models been tested on congruent vs incongruent
face-voice stimuli under controlled degradation of one modality, measuring directional
modality-following / reliability reweighting, and compared with human perceptual behaviour?

## Verdict (provisional)
No single work found that combines all four elements:
(a) naturally occurring conflict defined from independent human modality-specific judgements,
(b) controlled graded single-modality degradation,
(c) a directional modality-following / reliability-reweighting outcome,
(d) clip-level comparison with human audio-visual integration behaviour.
Each element exists separately. The human side of (b)+(c) is established psychophysics; the
computational side of (c) exists for MLLMs on synthetic conflict without graded degradation.
The defensible contribution is therefore: testing whether lightweight computational fusion models
show the reliability-dependent reweighting documented in human face-voice emotion perception, on
naturally occurring (not synthetic) conflict, with a clip-level human comparison.

## 1. Human psychophysics (theoretical anchor; supports directional hypotheses)
| Work | Relevance |
|---|---|
| Collignon et al. (2008), "Audio-visual integration of emotion expression", Brain Research | Incongruent dynamic face-voice fear/disgust: visual dominance by default; when visual reliability was reduced, categorisation shifted to the auditory channel. Direct human precedent for our primary hypothesis. Verify design details in full text. |
| Massaro & Egan (1996), "Perceiving affect from the voice and the face", Psychon Bull Rev 3(2):215-221, doi:10.3758/BF03212421 | Factorial face x voice affect; FLMP fits better than additive model; influence of one modality depends on ambiguity of the other. Theoretical model for integration. |
| Piwek, Pollick & Petrini (2015), Front. Psychol. 6:611, doi:10.3389/fpsyg.2015.00611 | Point-light bodies + voice; reducing auditory reliability (low-pass, brown noise) increased visual weighting of emotion judgements. Generalisation of reliability weighting in emotion. |
| Ernst & Banks (2002); Alais & Burr (2004) | Classic reliability-weighted cue combination (not emotion). Normative framework. To cite from known sources. |
| Rohe & Noppeney (2018) | Parietal cortex weights AV signals by reliability; attention/report also shifts weights (departure from pure reliability weighting). |

Implication: the direction of our hypothesis (degrade A -> shift toward V, and vice versa) is
predicted by human literature. The thesis must cite this and frame the question as whether models
behave like humans, not as discovering reliability weighting.

## 2. MLLM audio-visual emotion-conflict benchmarks (closest computational threats)
| Work | What it does | Difference from this thesis |
|---|---|---|
| CA-MER / MoSEAR (Han et al., arXiv 2508.01181) | Video-aligned / audio-aligned / consistent subsets; MLLMs over-rely on audio in conflict; method to rebalance. | Conflict subsets curated w.r.t. a "true emotion"; MLLMs; no graded degradation; no human modality-specific votes. |
| AV-EMO-Reasoning (arXiv 2510.07355) | Full-AV, A-only, V-only, Conflict conditions; conflict built by pairing audio of one clip with video of another; Audio-Align Rate vs Visual-Align Rate. | Synthetic swap conflict; MLLMs; no graded degradation. Their align-rate metric is the hard-prediction analogue of our modality-following outcome; cite as precedent for the metric. |
| OMD-Bench (Al Nazi et al., arXiv 2603.27187) | Systematically breaks consensus; graded corruption; abstention/calibration. | Corruption creates the conflict; conflict not independent of degradation. |
| Kim et al. (2026), "Physics-based phenomenological characterization of cross-modal bias in multimodal models", arXiv 2602.20624v1 (position paper; READ IN FULL 2026-11-07) | Zero-shot Qwen2.5-Omni and Gemma 3n on all 7,442 CREMA-D clips under Face+Voice, Face-only (audio silenced) and Voice-only (blank video). "Perturbation" = prompt-based LABEL perturbation (removing 1-4 emotion options) to expose error-attractor hierarchies (Neutral dominant). Finding: Face+Voice error structure closely tracks Face-only; video suppresses rather than integrates audio-induced bias. Rest of paper: multi-oscillator surrogate on Lorenz time series. | NOT a threat. No graded quality degradation (only full modality removal); no clip-level conflict defined from VoiceVote/FaceVote; no modality-following outcome; no human-model clip-level comparison; zero-shot MLLMs. Useful as SUPPORT: independent report of visual dominance on CREMA-D in MLLMs (contrasts with audio over-reliance in CA-MER / AV-EMO-Reasoning). Cites Mullick et al. (2025a) for video dominance (to check). |
| When Eyes and Ears Disagree (Ye et al., AAAI 2026, doi:10.1609/aaai.v40i14.38183) | Visually dominated reasoning in MLLMs (muted / modified audio). | Not emotion; existence of sound, not semantic conflict. Background only. |

Implication: modality dominance in conflict is an established MLLM topic; reported direction is
mostly audio over-reliance (MLLMs), whereas CREMA-D humans are face-dominant (57.5% vs 28.6% in our
strict sample). This contrast is itself useful framing.

## 3. Audio-visual speech: McGurk tests of deep models (closest "model vs human on incongruent stimuli")
| Work | Relevance |
|---|---|
| bioRxiv 2025.08.20.671347, "A Deep Neural Network Model of Audiovisual Speech Recognition Reports the McGurk Effect" | AV-HuBERT gives non-"ba" responses ~59% on McGurk stimuli. |
| Portillo López (2026), arXiv 2601.15869, "Artificial Rigidities vs. Biological Noise" | AV-HuBERT vs 44 humans on identical McGurk stimuli; fusion 68% vs 47.7%; model less variable than humans. Preprint. Methodological precedent for item-level model-human comparison. |
| Lethbridge (2024) (reported in search results; verify) | Training AV-HuBERT on noisy speech raised McGurk responses 6% -> 43%. Relevant to training regime: degradation-aware training changes integration behaviour, supporting clean-only as the primary regime. |

## 4. CREMA-D specific
| Work | Relevance |
|---|---|
| Cao et al. (2014), IEEE TAFFC 5(4):377-390, doi:10.1109/TAFFC.2014.2336244 | Human recognition of intended emotion: voice 40.9%, face 58.2%, AV 63.6%. Consistent with face dominance. |
| Leili-M et al., GitHub "Multimodal-Emotion-Disagreement" (Univ. of Oulu course project, 2026) | Audio vs visual ResNet18 disagreement on CREMA-D compared with human voice/face conflicts. Not peer-reviewed; no degradation; no modality-following outcome. Shows the idea of relating model disagreement to human conflict is in circulation. |
| Shukla et al. (arXiv 2005.01400) | Babble noise on CREMA-D, SNR -5..20 dB; audio-only degrades most. Degradation-design reference. |
| Yang & Yang (2026), arXiv 2606.00670 | CREMA-D sentence recognition (not emotion) under pink noise +10/+5/0 dB, actor-independent splits, actor bootstrap CIs, calibration. Degradation-design and statistics reference. |
| (search) | No CREMA-D study found applying facial blur. |

## Recommended gap wording (draft)
"Human psychophysics shows that face-voice emotion integration is reliability-dependent: degrading
one channel shifts categorisation of incongruent stimuli toward the other. Computational studies have
documented modality dominance in multimodal models under synthetic conflict, and graded corruption
robustness separately, but it remains unclear whether standard multimodal fusion models exhibit
reliability-dependent reweighting on naturally occurring, human-defined face-voice conflict, and how
their clip-level modality preference compares with human audio-visual judgements."

## Open actions before v1.2
1. DONE (2026-11-07): arXiv 2602.20624 read in full; not a threat (see section 2).
2. Read AV-EMO-Reasoning and CA-MER method sections (conflict construction; align-rate definitions).
3. Obtain full text of Collignon et al. (2008) for exact design and degradation used.
4. Verify Lethbridge (2024) bibliographic details.
5. Verify the 2026 references from the concept document (Wu et al.; Han et al. IJCAI; OMD-Bench; CrossCheck-Bench).

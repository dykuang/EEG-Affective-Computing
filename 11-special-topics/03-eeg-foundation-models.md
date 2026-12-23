# EEG Foundation Models

Recent progress in machine learning has made foundation models a central idea across language, vision, speech, and multimodal learning. The core premise is to train a large, general-purpose model on broad and diverse data so that the resulting representations can be adapted efficiently to many downstream tasks. For EEG-based affective computing, this idea is especially attractive because labeled emotional EEG datasets are small, annotation quality is uneven, and the signals themselves are noisy, heterogeneous, and strongly subject-dependent. A sufficiently strong EEG foundation model could provide reusable representations that reduce the cost of task-specific supervision and improve transfer across datasets, subjects, sessions, and devices.

This section discusses what an EEG foundation model would mean in practice, why the concept is promising for affective computing, what design choices are currently most plausible, and what limitations remain.

![EEG foundation model pipeline: large-scale heterogeneous EEG pretraining feeds a shared foundation model, which is then adapted to downstream tasks such as emotion recognition, sleep staging, seizure detection, and workload estimation.](figures/foundation-model-pipeline.png)

*Figure 1. Foundation-model pipeline for EEG. Pretraining on diverse EEG data produces reusable representations that can be fine-tuned or probed for many downstream tasks, including affective computing.*

## What Counts as a Foundation Model for EEG?

The term should not be used loosely. A model is not a foundation model merely because it is large or based on a Transformer. In this context, the term usually implies several properties:

- training on broad and diverse EEG data rather than on a single narrow benchmark,
- learning general representations that transfer across multiple downstream tasks,
- adaptation by fine-tuning, linear probing, prompting, or lightweight adapters,
- and some degree of robustness to differences in subjects, sessions, recording protocols, and label spaces.

For EEG, this definition is harder to satisfy than in text because there is no single universal tokenization, no comparably large standardized corpus, and no stable semantics that are independent of hardware, montage, task, and preprocessing. As a result, EEG foundation models are better viewed as an emerging direction than as a fully mature category.

## Why Foundation Models Matter for Affective EEG

Affective EEG is a natural candidate for foundation-model ideas because many of its core difficulties are data-centric rather than purely architectural.

### 1. Labeled Affective Data Are Scarce

Emotion datasets are typically much smaller than datasets used in computer vision or natural language processing. They also involve expensive data collection, stimulus design, and annotation. Self-reports are noisy, delayed, and sometimes inconsistent across sessions or subjects. Pretraining on broader unlabeled EEG collections can therefore provide useful representations before scarce emotion labels are introduced.

### 2. Transfer Is a First-Class Requirement

Most affective EEG systems must generalize across subjects, sessions, tasks, and recording conditions. A representation learned only for one benchmark often does not transfer well. Foundation-style pretraining offers a path toward more reusable features that capture shared electrophysiological structure while preserving enough flexibility for adaptation.

### 3. Affective Tasks Benefit from Context Beyond Emotion Labels

Emotion is intertwined with attention, memory, cognitive load, fatigue, and other mental processes. A model pretrained on diverse EEG tasks may learn neural dynamics that are not emotion-specific but still improve affective inference. This is a major conceptual advantage over training only on narrow closed-set emotion labels.

## Data Sources for EEG Foundation Models

Unlike language models, EEG foundation models cannot rely on a single web-scale corpus. They must aggregate across heterogeneous data sources. Plausible pretraining data include:

- large public EEG datasets spanning sleep, BCI, cognitive tasks, epilepsy, resting state, and affective paradigms,
- clinical EEG archives with broad physiological variation,
- long-duration wearable EEG recordings from naturalistic environments,
- multimodal datasets pairing EEG with video, audio, eye tracking, peripheral physiology, or text,
- and unlabeled in-house recordings collected under multiple tasks or protocols.

The challenge is that these sources differ in channel layouts, sampling rates, hardware, reference schemes, artifact profiles, and subject populations. Building an EEG foundation model is therefore as much a dataset harmonization problem as a modeling problem.

## Core Modeling Strategies

Several pretraining paradigms are especially relevant.

### Self-Supervised Learning

Self-supervised learning is currently the most defensible route because it does not depend on a unified label space. Typical objectives include:

- masked signal modeling, where parts of the EEG sequence are hidden and reconstructed,
- contrastive learning across augmented views of the same segment,
- predictive coding over future temporal context,
- cross-channel reconstruction or channel-inference tasks,
- and multimodal alignment objectives that tie EEG to audio, video, language, or physiology.

These approaches aim to capture general neural structure before any affective labels are used.

Representation learning for affective EEG provides an important bridge between task-specific emotion models and broader foundation models. For example, [EMOD](https://doi.org/10.1609/aaai.v40i21.38796) uses a unified valence-arousal space and V-A-guided soft-weighted supervised contrastive learning to organize heterogeneous emotion annotations into a transferable embedding. Its pretraining across eight public EEG datasets illustrates a useful intermediate step: representations can become reusable across datasets and label schemes before the field attempts truly broad, multi-task EEG foundation models. The work is discussed in more detail in [Chapter 09&#39;s section on representation learning](../09-training-and-evaluation/02-training-paradigms-for-affective-eeg.md#representation-learning-for-affective-eeg).

The NeurIPS 2026 paper [*Geometry-Aware Similarity Metrics for Neural Representations on Riemannian and Statistical Manifolds*](https://openreview.net/forum?id=evbVz4WWXN) motivates testing geometry-aware similarity in EEG contrastive pretraining and feature alignment, rather than assuming Euclidean cosine similarity is always appropriate. For example, such metrics could be compared when aligning embeddings across augmented views, datasets, or subjects. This is a candidate design direction, not evidence of improved EEG transfer; evaluate it against matched Euclidean baselines and check whether the chosen geometry is supported by training data.

This connection also clarifies the boundary between the two ideas. Affective representation learning may use labels and target emotion structure, whereas a foundation model is expected to support a wider range of downstream tasks and domains. An EMOD-like affective encoder could serve as an initialization, an adapter, or an affect-specific branch of a larger foundation model, but transfer claims still require subject-, dataset-, and task-disjoint evaluation where appropriate. The representation should be tested with frozen probing, low-label adaptation, and robustness analyses rather than inferred from one benchmark score.

### Recent Models and Evidence

Recent work has begun to address scale and heterogeneity directly. Following earlier contrastive and cross-data encoders such as [BENDR](https://doi.org/10.3389/fnhum.2021.653659) and [BIOT](https://doi.org/10.52202/075280-3420), [LaBraM](https://arxiv.org/abs/2405.18765) (ICLR 2024) trains a vector-quantized neural spectrum tokenizer over 1-second channel patches and pretrains neural Transformers (5.8M to 369M parameters) via masked neural-code prediction on more than 2,500 hours across about 20 datasets, including emotion recognition. [CBraMod](https://arxiv.org/abs/2412.07236) (ICLR 2025) replaces joint full-patch attention with a criss-cross Transformer (~4.9M parameters) that models spatial and temporal dependencies in parallel alongside asymmetric conditional positional encoding (ACPE); pretrained via masked EEG reconstruction on more than 9,000 hours of curated 19-channel TUEG recordings, it reports strong fine-tuned transfer across 10 BCI tasks, including nine-class FACED and five-class SEED-V emotion recognition. Scaling data diversity further, [REVE](https://doi.org/10.52202/085713-0760), published at NeurIPS 2025, uses a four-dimensional positional encoding to accommodate different electrode arrangements and signal lengths. Its masked-autoencoding pretraining spans 92 datasets, more than 60,000 hours, and about 25,000 subjects; the authors report results across ten downstream tasks, including emotion recognition. Pretrained weights, code, and tutorials are available from the [REVE project page](https://brain.bzh/reve/). [EEGMamba](https://doi.org/10.1016/j.neunet.2025.107816) explores a different backbone, using Mamba to model spatiotemporal EEG patches and pretraining on 16,724 hours from five datasets.

[NeuroRVQ](https://neurorvq.github.io/) takes a tokenizer-first approach across EEG and other biosignals. Its modality-adaptive tokenizer decomposes signals into frequency-specific representations with multi-scale temporal convolutions, quantizes them using hierarchical residual vector-quantization codebooks, and uses a phase-aware Fourier-domain loss to preserve signal detail. The authors pair each tokenizer with a masked-token foundation model; their EEG model has 5.9 million parameters, and they report competitive or better results than existing EEG models on five subject-independent BCI tasks. The work is also relevant to affective EEG as a reusable representation approach, but the reported task suite is not an emotion-recognition evaluation. NeuroRVQ is published at NeurIPS 2026, with [code and model checkpoints](https://github.com/KonstantinosBarmpas/NeuroRVQ) available.

Together, REVE and NeuroRVQ illustrate complementary directions: accommodating variation across recording setups and scaling pretraining data, versus preserving multi-scale signal detail through modality-adaptive tokenization. As with other reported benchmark results, comparisons should be interpreted in light of each study's tasks, data, and evaluation protocol. In [OmniEEG-Bench](https://arxiv.org/abs/2606.00815), BrainOmni, CBraMod, and REVE rank highest in the primary cross-subject linear-probing evaluation. Rankings change under full fine-tuning: the main text lists CBraMod, LaBraM, and FEMBA as the top three, whereas Appendix E lists LaBraM, NeuroLM, and FEMBA. This discrepancy in the paper's reported ordering reinforces the need to check the evaluation setting and result table when comparing models.

Work closer to affective computing includes [UniNeuro](https://doi.org/10.1145/3767308.3836038), published at ACM Multimedia 2026. It combines heterogeneous-task pretraining with task-conditioned experts and reports results on six tasks after pretraining on more than 10,000 hours of EEG. In parallel, [EMOD](https://doi.org/10.1609/aaai.v40i21.38796) uses emotion labels from eight public datasets to learn a shared valence-arousal representation. EMOD is therefore a useful example of cross-dataset affective representation learning, but its label-guided objective and emotion-specific scope distinguish it from a general-purpose EEG foundation model.

A second design axis is how EEG is discretized. [CodeBrain](https://arxiv.org/abs/2506.09110), published at ICLR 2026, handles it in two stages: a TFDual-Tokenizer quantizes the temporal and frequency views of each patch into two separate discrete codebooks, and a multi-scale EEGSSM encoder, built from structured global convolution and sliding-window attention, is then pretrained by predicting the indices of masked tokens. It is pretrained on about 9,246 hours of retained segments from the TUH EEG Corpus and evaluated on eight tasks across ten datasets under cross-subject or cross-session splits, including nine-class emotion recognition on FACED and five-class emotion recognition on SEED-V. The authors also report ablations, scaling analyses, and interpretations that link particular codes to candidate neural events and spectral rhythms. Two caveats matter for affective use. The downstream evaluation relies on full fine-tuning of a 15.17M-parameter backbone, so frozen probing, few-shot adaptation, and calibration behavior remain unmeasured; and pretraining draws on a single clinical corpus, which offers less data diversity than the multi-dataset corpora used by REVE and UniNeuro. Its [code and pretrained weights](https://github.com/jingyingma01/CodeBrain) are publicly released.

Two newer branches shift *what* is predicted during pretraining and *how* a pretrained encoder delivers multi-task decisions. Instead of reconstructing raw voltage samples—which in low-SNR EEG can spend capacity on predictable background rhythms, acquisition quirks, and artifacts—a **Joint-Embedding Predictive Architecture (JEPA)** ([Assran et al., 2023](https://doi.org/10.1109/cvpr52729.2023.01499)) predicts the contextual *latent representations* of masked target regions generated by an exponential-moving-average target encoder observing the full input. [EEG-JEPA](https://arxiv.org/abs/2608.00114) adapts this latent-predictive paradigm to a CBraMod-style backbone using neurotopology-aware multi-scale electrode–time masking (N-MET), multi-depth hierarchical supervision, and variance–covariance regularization; under matched backbone and corpus controls, it improves 14-task frozen transfer (including affective tasks) over masked waveform reconstruction. On the decision-interface side, **Jev** ([Almeida, 2026](https://typesafe.ai/blog/introducing-system-one-models-and-jev)) casts heterogeneous queries as typed specifications (`CHOICE` over candidates, `NOUL` proposition probability, `SCORE` over ordered levels) that output calibratable probabilities directly in one forward pass without autoregressive text generation or parsing. [EEG-Jev](https://arxiv.org/abs/2611.31875) instantiates this interface by feeding a frozen REVE-L encoder into a LoRA-adapted Qwen3.5-2B model trained jointly across 35 public EEG sources; single-pass typed readouts cut latency and support probability calibration, though its evaluation covers sleep staging, motor imagery, seizure detection, and pain rating rather than standard affective benchmarks.

#### Universal Brain Model: Beyond EEG

Meta's [Universal Brain Model](https://github.com/facebookresearch/universal-brain) extends foundation-model pretraining across EEG, MEG, intracranial EEG, fMRI, and fNIRS. It uses device-specific input layers and a shared encoder, learning from masked brain-signal reconstruction and prediction of stimulus features when available. The authors report pretraining on 113,000 hours of recordings and evaluating on 74 tasks in NeuralBench. Their large model achieves the highest aggregate score for each device in that evaluation; this does not mean it wins every individual task or establishes emotion-recognition performance in a new setting. See the [paper](https://github.com/facebookresearch/universal-brain/blob/main/paper/universal_brain_model.pdf) for the evaluation.

The [released checkpoints](https://huggingface.co/facebook/universal-brain-base) range from extra-tiny to base; the large checkpoint is listed as forthcoming, and the released v0.1 checkpoints were trained on a subset of the pretraining studies. The base encoder has 85M parameters, or 130M including input projections. Code is MIT-licensed, while weights are CC BY-NC 4.0; check the separate terms of each dataset. The [EEG/MEG tutorial](https://github.com/facebookresearch/universal-brain/blob/main/tutorials/eeg_meg_decoding.ipynb) demonstrates stimulus decoding, not emotion recognition. For EEG, the documented pretraining setup uses 200 Hz, eight-second windows, half-second channel patches, and electrode positions; use the provided processor or check the model's preprocessing and channel requirements before adapting it.

For affective EEG, compare frozen representations and fine-tuning against task-specific baselines using the same subject-held-out protocol, target, and preprocessing. The authors state that NeuralBench test data were held out of pretraining, although some benchmark datasets also contributed pretraining data; audit overlap and provenance for any new evaluation. In particular, NeuralBench's emotion task uses stimulus-event categories, not necessarily participants' self-reported feelings. Its protocol and other practical caveats are described in [Benchmark Platforms and Ecosystems](../05-datasets-and-benchmarks/05-benchmark-platforms-and-ecosystems.md#neuroai-data-training-and-benchmarking). NeuralBench is distinct from the neuromorphic benchmark **NeuroBench**.

#### Curated Summary of EEG Foundation Models

The table below curates representative EEG foundation models and related unified decision architectures across tokenization, pretraining objectives, scale, and affective applicability:

| Model                                                                              | Backbone & tokenization                                                                                               | Pretraining objective & scale                                                                              | Affective / downstream scope                                                                      | Important qualification                                                                                                                              |
| ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| [BENDR](https://doi.org/10.3389/fnhum.2021.653659) (2021)                           | 1D CNN + Transformer (~4.0M) over continuous temporal segments                                                        | Contrastive masked predictive coding on the TUEG clinical corpus                                           | Sleep, seizure, and BCI decoding benchmarks                                                       | Early proof of concept; fixed channel assumptions limit cross-montage transfer and affect evaluation is minimal                                      |
| [BIOT](https://doi.org/10.52202/075280-3420) (NeurIPS 2023)                         | Linear Transformer (~3.2M) over per-channel segment "sentences" with channel/relative embeddings                      | Contrastive and masked cross-data learning across heterogeneous EEG and biosignal datasets                 | Clinical abnormality, event, seizure, and BCI tasks                                               | Handles mismatched channels and missing values flexibly, but published suite targets clinical/BCI tasks rather than affect                           |
| [LaBraM](https://arxiv.org/abs/2405.18765) (ICLR 2024)                              | Neural Transformer (5.8M–369M) + VQ neural spectrum tokenizer on 1-s channel patches                                 | Masked neural-code prediction on >2,500 h across ~20 datasets                                              | Abnormal detection, event classification, emotion recognition, and gait                           | Relies on discrete 10–20 channel embeddings, so non-standard montages or references require explicit mapping                                        |
| [EEGPT](https://doi.org/10.52202/079017-1239) (NeurIPS 2024)                        | Spatiotemporal Transformer (~25.3M) over channel-time patches                                                         | Dual masked reconstruction + momentum-target latent alignment on multi-source EEG                          | Motor imagery, sleep, seizure, clinical, and frozen multi-task BCI suites (including affect)      | Strong frozen-probing performance in benchmarks, though larger capacity requires matched-baseline comparisons                                        |
| [CBraMod](https://arxiv.org/abs/2412.07236) (ICLR 2025)                             | Criss-Cross Transformer (~4.9M) with parallel spatial/temporal attention + ACPE on time-frequency patches             | Patch-based masked EEG reconstruction on >9,000 h of curated 19-channel TUEG                               | 10 BCI tasks (12 datasets), including FACED (9-class) and SEED-V (5-class) emotion recognition    | Single clinical pretraining corpus with fixed 19-channel filtering; affective results rely on full fine-tuning                                       |
| [REVE](https://doi.org/10.52202/085713-0760) (NeurIPS 2025)                         | Transformer (~69M Base; larger variants released) with 4D spatio-temporal positional encoding                         | Masked autoencoding on >60,000 h across 92 datasets (~25,000 subjects)                                     | 10 downstream tasks including emotion recognition                                                 | Flexible to arbitrary electrode layouts, but requires electrode coordinate metadata and higher compute                                               |
| [EEGMamba](https://doi.org/10.1016/j.neunet.2025.107816) (2025)                     | State-space Mamba backbone over spatiotemporal EEG patches                                                            | Self-supervised pretraining on 16,724 h across 5 datasets                                                  | General BCI and clinical EEG decoding                                                             | Demonstrates linear-time sequence scaling beyond attention, with limited affect-specific evidence                                                    |
| [CodeBrain](https://arxiv.org/abs/2506.09110) (ICLR 2026)                           | Multi-scale EEGSSM (~15.2M; global conv + sliding-window attention) + TFDual-Tokenizer (time/frequency codebooks)     | Masked token-index prediction on ~9,246 h of retained TUEG segments                                        | 8 tasks across 10 datasets, including FACED and SEED-V emotion recognition                        | Single clinical pretraining corpus; frozen probing, few-shot adaptation, and calibration remain unmeasured                                           |
| [NeuroRVQ](https://arxiv.org/abs/2510.13068) (NeurIPS 2026)                         | Masked-token Transformer (5.9M EEG) + multi-scale hierarchical RVQ tokenizer with phase-aware loss                    | High-fidelity signal tokenization + masked-token prediction on public EEG/biosignals                       | 5 subject-independent BCI tasks                                                                   | Preserves spectral phase and high-frequency detail, but reported evaluation excludes emotion recognition                                             |
| [UniNeuro](https://doi.org/10.1145/3767308.3836038) (ACM MM 2026)                   | Task-conditioned mixture-of-experts Transformer                                                                       | Heterogeneous-task pretraining on >10,000 h of EEG                                                         | 6 downstream tasks including affective and cognitive benchmarks                                   | Task conditioning reduces multi-task interference, though transfer to unseen task families still requires testing                                    |
| [EEG-JEPA](https://arxiv.org/abs/2608.00114) (2026)                                 | CBraMod-style spatiotemporal Transformer (~4.9M) + N-MET neurotopology-aware masking                                  | Multi-depth EMA latent-state prediction (JEPA) + VCReg on TUEG, TDBRAIN, and HBN                           | 14-task frozen transfer (EEG-FM-Bench, including affect) and 9-task fine-tuning (including FACED) | Avoids raw-noise reconstruction and boosts frozen transfer, but pretrains on a canonical 19-channel montage                                          |
| [EEG-Jev](https://arxiv.org/abs/2611.31875) (2026)                                  | Frozen REVE-L encoder + MLP connector + LoRA-adapted Qwen3.5-2B with typed readouts (`CHOICE`, `NOUL`, `SCORE`) | Joint supervised single-pass decision training across 35 public EEG sources                                | Sleep staging, motor imagery, seizure detection, and 0–10 pain rating                            | A unified supervised decision wrapper over a frozen encoder rather than a standalone backbone; not yet validated on standard emotion datasets        |
| [Universal Brain Model](https://github.com/facebookresearch/universal-brain) (2026) | Device-specific input layers + shared Transformer (85M base / 130M w/ projections) on 0.5-s patches                   | Masked signal reconstruction + stimulus-feature prediction on 113,000 h across EEG, MEG, iEEG, fMRI, fNIRS | 74 NeuralBench tasks, including an EEG stimulus-event emotion task                                | Largest cross-modality scale, but NeuralBench emotion targets are stimulus categories rather than self-reported feelings and overlap must be audited |

### Generative Pretraining

Generative models such as VAEs, autoregressive models, diffusion models, or masked autoencoders can learn compressed latent spaces or plausible signal priors. For affective applications, generative pretraining may be useful for denoising, missing-channel imputation, uncertainty estimation, and adaptation to low-resource downstream tasks.

### Supervised Multi-Task Pretraining

When enough labeled datasets are available, another option is to pretrain jointly on many tasks, such as sleep staging, motor imagery, seizure detection, vigilance estimation, workload prediction, and emotion recognition. This can produce shared representations, but it also raises the risk that some high-resource tasks dominate the representation in ways that do not help affective inference.

## Architectural Choices

There is no single agreed-upon architecture for EEG foundation models, but several ingredients are common.

- **Temporal encoders**: Transformers, temporal convolutional networks, state-space models, and hybrid CNN-Transformer designs are all plausible.
- **Spatial structure**: Channel encodings, graph structure, and montage-aware attention help represent electrode relationships.
- **Patch or token design**: Models may tokenize EEG by time windows, channel-time patches, frequency patches, or latent segments.
- **Multi-resolution processing**: EEG contains useful structure at multiple temporal scales, from fast oscillations to slow state evolution.
- **Adapter layers**: Lightweight task-specific modules can make downstream transfer cheaper than full fine-tuning.

Recent examples include the masked neural-code prediction used by LaBraM, the parallel criss-cross spatial-temporal attention and ACPE of CBraMod, the montage-flexible positional encoding in REVE, the multi-scale residual-quantized tokenizer in NeuroRVQ, the Mamba backbone in EEGMamba, the decoupled time-frequency codebooks of CodeBrain, and the structured latent prediction of EEG-JEPA. For affective EEG, architecture choice should be guided less by trend-following and more by whether the model can preserve temporal dynamics, cross-channel structure, and robustness to nuisance variation.

## Pretraining Objectives That Are Especially Relevant to Emotion

Not all pretraining signals are equally useful for affective computing. Several objectives seem particularly aligned with downstream emotion tasks:

- temporal context prediction, because affect evolves over time rather than appearing as isolated frames,
- cross-modal alignment with stimuli or peripheral signals, because emotions are often elicited and expressed multimodally,
- subject-invariant representation learning, because inter-subject variation is a major bottleneck,
- and event- or state-boundary sensitivity, because affective transitions matter as much as stable states.

One promising direction is to combine generic EEG pretraining with affect-aware auxiliary objectives during adaptation, rather than expecting fully task-agnostic pretraining to solve the whole problem.

## Adaptation to Downstream Affective Tasks

Once pretrained, a foundation model can be reused in multiple ways:

- **Linear probing**: freeze the backbone and train a lightweight classifier or regressor on valence, arousal, or discrete emotions.
- **Full fine-tuning**: adapt the entire model when enough downstream data is available.
- **Parameter-efficient tuning**: use adapters, LoRA-style updates, or prompt-like conditioning to reduce computational cost.
- **Few-shot personalization**: combine the shared pretrained backbone with small subject-specific calibration modules.

For EEG affective computing, parameter-efficient and personalized adaptation are especially attractive because many deployment settings have limited labels per person and need low-cost recalibration.

## Potential Benefits

If successful, EEG foundation models could improve affective systems in several ways:

- better sample efficiency on small emotion datasets,
- stronger cross-subject and cross-session transfer,
- more stable representations under noisy supervision,
- richer initialization for open-set, open-world, or general class discovery settings,
- and easier multimodal fusion because pretrained embeddings can already encode broad neural context.

In particular, foundation models may help shift the field away from repeatedly training small benchmark-specific models from scratch.

## Important Limitations and Risks

The concept is promising, but several caveats are essential.

### Data Heterogeneity Is Extreme

Different EEG datasets may disagree not only in labels, but in what was measured, how it was recorded, and what physiological processes dominate the signal. Without careful harmonization, scale alone may produce brittle representations rather than general ones.

### Bigger Is Not Automatically Better

Large models can overfit nuisance structure, become computationally impractical, and be hard to interpret. In EEG, where datasets are modest and signal semantics are fragile, architectural scaling laws are much less established than in language. Consistent with this caution, [EEG-FM-Compass](https://doi.org/10.1093/nsr/nwag466) found that larger EEG foundation models did not reliably yield better downstream generalization under its current data regimes and training practices; strong specialist models trained from scratch also remained competitive on many tasks. [OmniEEG-Bench](https://arxiv.org/abs/2606.00815) reports better average ranks with greater model size and pretraining-data diversity, but this association does not establish a causal scaling law.

### Benchmark Leakage and Inflated Claims

If the same subjects, paradigms, or preprocessing pipelines appear across pretraining and evaluation, downstream gains may reflect leakage rather than true generalization. Claims about foundation models therefore require unusually careful protocol design.

### Ethical and Governance Concerns

Large EEG corpora raise privacy questions, especially when recordings are clinical, longitudinal, or paired with sensitive behavioral metadata. Governance, consent, de-identification, and dataset documentation matter as much as model accuracy.

## Evaluation Principles

Foundation-model claims should be evaluated at the representation level, not only at the final downstream score. Useful evidence includes:

- transfer across multiple affective datasets rather than a single benchmark,
- robustness to subject, session, and device shift,
- performance under low-label and few-shot conditions,
- ablations comparing frozen, fine-tuned, and parameter-efficient adaptation,
- and comparisons against strong task-specific baselines rather than only weak shallow models.

A 2026 critical review of ten early EEG foundation models finds that Transformer-based sequence encoders and masked temporal reconstruction are common, while heterogeneous, limited evaluations make their off-the-shelf utility difficult to assess. More recent benchmarks provide a broader, but not yet consistent, evidence base. [EEG-FM-Compass](https://doi.org/10.1093/nsr/nwag466) reviews 55 models and compares 12 open-source foundation models with specialist baselines across 13 datasets and nine BCI paradigms. Its leave-one-subject-out and within-subject few-shot experiments find that linear probing is often insufficient, specialist models remain competitive, and larger models do not reliably generalize better under current data and training regimes; its [benchmark code](https://github.com/Dingkun0817/EEG-FM-Benchmark) is publicly available.

The 2026 [OmniEEG-Bench preprint](https://arxiv.org/abs/2606.00815) evaluates ten EEG foundation models on 58 tasks from 54 datasets across six task families, including emotion recognition on DEAP, the SEED series, and FACED. Its evaluation suite includes frozen-backbone linear probing and full fine-tuning, with full fine-tuning reported under the cross-subject setting. Other protocols include cross-subject transfer, multi-subject trial-level adaptation with samples pooled across subjects, zero-/few-shot adaptation, and channel-masking robustness. The [public code](https://github.com/ncclab-sustech/omni-eegbench) and [local implementation](omni-eegbench/) provide a shared interface for standardized comparisons; affective applications should prioritize emotion-specific results under subject-held-out splits.

A November 2026 [preprint](https://arxiv.org/abs/2611.37346) tests the contribution of pretraining itself across 23 encoder configurations and 34 datasets. It reports that gains vary by task—larger for sleep staging and clinical EEG, and small or absent for motor imagery and ERPs—and that reconstruction quality alone does not ensure useful downstream representations. As this study is not yet peer reviewed, its results should be treated as provisional, but it reinforces the need for pretraining ablations, task-relevant objectives, and strong non-pretrained baselines.

For affective EEG, these findings imply that evaluations should report the emotion datasets and splits explicitly, retain strong task-specific baselines, and distinguish cross-subject transfer from calibrated within-subject adaptation. They should also test whether pretraining improves calibration, uncertainty estimation, and out-of-distribution behavior, not just closed-set accuracy.

## Relation to Open-World Affective Learning

EEG foundation models and open-world learning are complementary. A better pretrained representation does not by itself solve unknown-label, label-noise, or continual-learning problems, but it makes them more tractable. In particular, a strong general backbone can help:

- separate known from unknown affective states,
- support clustering in general class discovery,
- provide robust priors for semi-supervised learning,
- and reduce the amount of task-specific supervision needed when new states or populations appear.

This makes foundation models relevant not only for improving average benchmark scores, but also for building affective systems that remain usable in changing real-world environments.

## Practical Outlook

In the near term, the most realistic path is probably not a single universal EEG model trained once for all purposes. A more plausible trajectory is a family of moderately large pretrained backbones, trained on diverse but curated EEG corpora, then adapted to clusters of related tasks such as affect, cognitive monitoring, sleep, or clinical analysis. Over time, better dataset curation, channel-standardization strategies, self-supervised objectives, and multimodal pretraining may push the field closer to true EEG foundation models.

For affective computing, the key question is not whether the field can imitate language models superficially, but whether it can build reusable neural representations that materially improve transfer, robustness, personalization, and open-world reasoning.

### References

- Kostas, D., Aroca-Ouellette, S., and Rudzicz, F. (2021). BENDR: Using transformers and a contrastive self-supervised learning task to learn from massive amounts of EEG data. Frontiers in Human Neuroscience, 15, 653659.
- Yang, C., Westover, M. B., and Sun, J. (2023). BIOT: Biosignal Transformer for Cross-data Learning in the Wild. Advances in Neural Information Processing Systems 36. https://doi.org/10.52202/075280-3420
- Assran, M., Duval, Q., Misra, I., Bojanowski, P., Vincent, P., Rabbat, M., LeCun, Y., and Ballas, N. (2023). Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture. Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 15619-15629. https://doi.org/10.1109/cvpr52729.2023.01499
- Cui, W., Jeong, W., Thölke, P., Medani, T., Jerbi, K., Joshi, A. A., and Leahy, R. M. (2024). Neuro-GPT: Towards a foundation model for EEG. IEEE International Symposium on Biomedical Imaging, 1-5. https://doi.org/10.1109/ISBI56570.2024.10635453
- Jiang, W.-B., Zhao, L.-M., and Lu, B.-L. (2024). Large Brain Model for Learning Generic Representations with Tremendous EEG Data in BCI. arXiv:2405.18765.
- Wang, G., Liu, W., He, Y., Xu, C., Ma, L., and Li, H. (2024). EEGPT: Pretrained Transformer for Universal and Reliable Representation of EEG Signals. Advances in Neural Information Processing Systems 37. https://doi.org/10.52202/079017-1239
- Wang, J., Zhao, S., Luo, Z., Zhou, Y., Jiang, H., Li, S., Li, T., and Pan, G. (2025). CBraMod: A Criss-Cross Brain Foundation Model for EEG Decoding. International Conference on Learning Representations (ICLR 2025). arXiv:2412.07236. https://github.com/wjq-learning/CBraMod
- Banville, H., Chehab, O., Hyvarinen, A., Engemann, D.-A., and Gramfort, A. (2021). Uncovering the structure of clinical EEG signals with self-supervised learning. Journal of Neural Engineering, 18(4), 046020.
- Banville, H., et al. (2026). *Universal Brain Model: A unified architecture to scale with human brain activity*. https://github.com/facebookresearch/universal-brain/blob/main/paper/universal_brain_model.pdf
- Chen, Y., Zhao, S., Li, S., and Pan, G. (2026). EMOD: A Unified EEG Emotion Representation Framework Leveraging V-A Guided Contrastive Learning. Proceedings of the AAAI Conference on Artificial Intelligence, 40(21), 17427-17435. https://doi.org/10.1609/aaai.v40i21.38796
- *Geometry-Aware Similarity Metrics for Neural Representations on Riemannian and Statistical Manifolds*. (2026). Advances in Neural Information Processing Systems (NeurIPS). https://openreview.net/forum?id=evbVz4WWXN
- El Ouahidi, Y., Lys, J., Thölke, P., Farrugia, N., Pasdeloup, B., Gripon, V., Jerbi, K., and Lioi, G. (2025). REVE: A Foundation Model for EEG - Adapting to Any Setup with Large-Scale Pretraining on 25,000 Subjects. Advances in Neural Information Processing Systems 38, 25583-25619. https://doi.org/10.52202/085713-0760
- Barmpas, K., Lee, N., Chalatsis, D., Raftery, W., Panagakis, Y., Adamos, D. A., Laskaris, N., Koliousis, A., Farina, D., and Zafeiriou, S. (2026). NeuroRVQ: Multi-Scale Biosignal Tokenization for Generative Foundation Models. NeurIPS 2026. https://arxiv.org/abs/2510.13068
- Wang, J., Zhao, S., Luo, Z., Zhou, Y., Li, S., and Pan, G. (2025). EEGMamba: An EEG foundation model with Mamba. Neural Networks, 192, 107816. https://doi.org/10.1016/j.neunet.2025.107816
- Kuruppu, G., Wagh, N., Kremen, V., and Varatharajah, Y. (2026). EEG foundation models: A critical review of current progress and future directions. Journal of Neural Engineering, 23(2), 021001. https://doi.org/10.1088/1741-2552/ae4455
- Liu, D., Chen, Y., Chen, Z., Cui, Z., Wen, Y., An, J., Luo, J., and Wu, D. (2026). EEG-FM-Compass: Progress, benchmarking and future directions for EEG foundation models. National Science Review, nwag466. https://doi.org/10.1093/nsr/nwag466
- Lu, H., He, L., Chen, H., Chen, X., and Zhang, W. (2026). UniNeuro: A Unified EEG Foundation Model for Heterogeneous EEG Task Learning. Proceedings of the 34th ACM International Conference on Multimedia, 7099-7108. https://doi.org/10.1145/3767308.3836038
- Lu, Z., Li, Z., Shen, X., et al. (2026). OmniEEG-Bench: A Standardized Evaluation Benchmark for EEG Foundation Models. arXiv:2606.00815. https://arxiv.org/abs/2606.00815 https://github.com/ncclab-sustech/omni-eegbench
- Ma, J., Wu, F., Lin, Q., Xing, Y., Liu, C., Jia, Z., and Feng, M. (2026). CodeBrain: Bridging Decoupled Tokenizer and Multi-Scale Architecture for EEG Foundation Model. International Conference on Learning Representations (ICLR 2026). arXiv:2506.09110. https://github.com/jingyingma01/CodeBrain
- Li, J., Ma, Z., Han, X., Xia, Z., Zhang, X., Xie, S., Liu, Y., Li, Y., Gan, R., Huo, T., and Song, S. (2026). EEG-JEPA: Structured Latent Prediction for EEG Foundation Models. arXiv:2608.00114. https://github.com/SWF-hao/EEG-JEPA-official
- Almeida, D. (2026). Introducing System One Models & Jev. TypeSafe AI Blog. https://typesafe.ai/blog/introducing-system-one-models-and-jev
- Zhu, Z., Zhang, H., Ren, Y., Zhou, W., Xie, Z., and He, Y. (2026). EEG-Jev: A Unified Single-Pass Decision Model for EEG. arXiv:2611.31875. https://neuroimglab.github.io/EEG-Jev/
- Maye-Lasserre, T., Nguyen, V.-T., and Simidjievski, N. (2026). Promises & Perils of EEG Foundation Models: On the Role of Pretraining. arXiv:2611.37346.

# PRISM-EEG: Paper and Experimental Plan

## Working Title

**PRISM-EEG: Population-Residual Individualized Structured and Robust Multi-Instance Learning for Affective EEG**

## One-Sentence Idea

Adapt an open-source EEG foundation encoder with a reliability-aware, geometry-structured multi-instance objective that learns shared population emotion structure while retaining shrinkage-controlled subject-specific residuals.

## Executive Summary

Affective EEG datasets combine several supervision problems:

- labels are subjective, delayed, ambiguous, or occasionally wrong;
- trial-level labels are commonly copied to short windows even though emotion changes within a trial;
- population-level neural structure coexists with large subject-specific baselines and response patterns;
- and emotion categories are related by nonuniform psychological distances rather than being independent, equally separated classes.

The proposed method, **PRISM-EEG**, addresses these problems jointly. A pretrained EEG foundation model encodes local windows. A hierarchical head decomposes each representation into a shared population component and a regularized subject residual. Local predictions are treated as latent instances inside a trial bag rather than being forced to equal the global trial label. An exponential-moving-average teacher estimates soft local targets, while a reliability module controls how strongly each observed or pseudo-label influences training. Finally, an emotion graph or continuous valence-arousal geometry makes confusion between nearby states less costly than confusion between distant or opposed states.

The primary validation should use:

1. **SEED-V** for five-class, multi-session emotion recognition with global stimulus-level labels.
2. **REFED** for dynamic valence-arousal tracking and static/dynamic label comparison.

An optional third dataset, **FACED**, would strengthen the paper because it contains 123 subjects and nine fine-grained emotion classes, making it particularly useful for testing population structure, individual variability, and nonuniform label geometry.

![Overview of PRISM-EEG, showing imperfect trial-level supervision entering an EEG foundation encoder, followed by population-residual learning constrained by reliability-aware targets, global-local multi-instance consistency, structured emotion geometry, and temporal coherence.](figures/prism-eeg-overview-generated.png)

*Figure 1. PRISM-EEG overview. Pretrained EEG representations form the transferable foundation; a shared population representation is personalized through a shrinkage-controlled subject residual. Reliability-aware targets, global-to-local multi-instance consistency, structured emotion-label geometry, and change-point-aware temporal coherence jointly guide learning toward calibrated individual affect trajectories.*

## Central Research Question

Can a single hierarchical robust-learning framework improve subject-independent affective EEG decoding by jointly respecting:

1. uncertain and temporally coarse supervision;
2. shared population structure and individual residual variation;
3. temporal coherence of local affect trajectories;
4. and the structured geometry among emotion labels?

## Main Hypotheses

### H1: Foundation initialization improves robustness

An open-source pretrained EEG encoder should outperform an equivalently sized randomly initialized encoder, especially under limited labels, cross-subject evaluation, and injected label noise.

### H2: Global-to-local weak supervision is better than copied window labels

Treating trials as bags of latent local states should improve calibration and temporal plausibility relative to assigning the global trial label to every window.

### H3: Population plus individual residuals improve both generalization and personalization

A shared population representation with shrinkage-controlled subject residuals should outperform:

- a fully population-shared model;
- independent subject-specific models;
- and unconstrained subject embeddings.

The advantage should appear both for unseen subjects and after few-shot personal calibration.

### H4: Geometry-aware targets improve semantically meaningful errors

Graph-distance-aware soft targets and transition penalties should reduce psychologically distant confusions without merely smoothing all predictions or sacrificing fine-grained recall.

### H5: Reliability-aware learning improves real and synthetic noise robustness

Window weights based on teacher agreement, augmentation consistency, signal quality, and trial compatibility should degrade more gracefully than cross-entropy, label smoothing, and small-loss filtering as noise increases.

## Proposed Method

## 1. Input and Foundation Encoder

Split every trial into nonoverlapping or lightly overlapping windows after assigning subjects, sessions, and trials to folds. Let $x_{sjt}$ denote window $t$ from trial $j$ and subject $s$.

Use an open-source pretrained encoder:

- **Primary encoder: LaBraM**, whose channel-patch design and released implementation make it suitable for heterogeneous EEG layouts.
- **Replication encoder: CBraMod**, which separately models spatial and temporal dependencies and provides pretrained weights and adaptation code.
- **Optional third encoder: BIOT**, included only if compute permits.

The encoded representation is

$$
h_{sjt}=E_{\theta}(x_{sjt}).
$$

Compare three adaptation modes:

1. frozen backbone plus trained head;
2. parameter-efficient adaptation, preferably LoRA or small adapters;
3. full fine-tuning.

The main paper should use the best validation-selected mode, while the other two appear in an encoder-adaptation ablation.

## 2. Population-Residual Representation

Decompose the affect representation into shared and subject-specific terms:

$$
z_{sjt}=g_{\mathrm{pop}}(h_{sjt})+g_{\mathrm{ind}}(h_{sjt};a_s),
$$

where $a_s$ is a low-dimensional subject adapter or subject embedding.

Recommended implementation:

- $g_{\mathrm{pop}}$: shared two-layer projection;
- $g_{\mathrm{ind}}$: low-rank residual adapter conditioned on $a_s$;
- zero-mean residual constraint across training subjects;
- $L_2$ shrinkage that keeps the subject residual small unless supported by data.

For an unseen subject, initialize $a_s=0$, which recovers the population model. For few-shot personalization, update only $a_s$, normalization statistics, and optionally the last classifier layer.

This design gives the model an explicit answer to two different questions:

- What affective EEG structure is stable across the population?
- How does this person deviate from that shared structure?

## 3. Structured Emotion Geometry

### Discrete labels

Construct an emotion graph $G=(V,E,W)$, where nodes are emotion categories and edge weights encode declared proximity.

For SEED-V, the nodes are happy, sad, fear, disgust, and neutral. Build the graph using a predeclared combination of:

- valence-arousal coordinates from psychological theory or independent normative ratings;
- broad affect-family relations;
- and, only as a secondary variant, transition or confusion statistics estimated from the training fold.

Do not use the test fold to define edges or tune graph weights.

Convert a hard class label $y$ into a graph-aware soft target:

$$
\tilde{y}_c =
(1-\epsilon)\mathbf{1}[c=y]
+\epsilon\frac{\exp(-d_G(y,c)^2/\tau_G)}
{\sum_{k\ne y}\exp(-d_G(y,k)^2/\tau_G)}.
$$

This differs from uniform label smoothing because nearby emotions receive more probability than distant emotions.

### Continuous labels

For REFED, use normalized valence-arousal coordinates and a learned or fixed anisotropic metric:

$$
d_M(u,v)^2=(u-v)^\top M(u-v),
\qquad M\succeq 0.
$$

Begin with Euclidean distance as the preregistered baseline. Test diagonal or low-rank $M$ only as an ablation to avoid overclaiming a complex manifold without evidence.

### Cross-dataset alignment

The discrete and continuous tasks should share a common affect-coordinate interface:

- class prototypes have valence-arousal anchors;
- REFED predictions are continuous coordinates;
- SEED-V predictions are distributions over anchored prototypes.

The model need not force identical label sets across datasets. The shared coordinate system is used to define distances and enable transfer experiments.

## 4. Trial-Level Multi-Instance Consistency

Treat a trial as a bag $B_{sj}=\{x_{sj1},\dots,x_{sjT}\}$. Produce local predictions $p_{sjt}$ and an attention- or recency-aware trial prediction:

$$
p^{\mathrm{bag}}_{sj}
=
A_{\phi}(p_{sj1},\ldots,p_{sjT},h_{sj1},\ldots,h_{sjT}).
$$

Train the bag prediction against the observed trial label, but do not require every local prediction to equal that label.

For SEED-V:

- the global five-class label supervises $p^{\mathrm{bag}}_{sj}$;
- local predictions remain latent;
- attention pooling, mean pooling, and peak-end pooling are compared.

For REFED:

- continuous dynamic labels supervise time-aligned local predictions;
- post-trial ratings supervise the bag prediction;
- experiments can deliberately hide dynamic labels during training to simulate weak global supervision, then use them only for evaluation.

The global-local consistency loss is

$$
\mathcal{L}_{\mathrm{bag}}
=
\mathrm{CE}\!\left(\tilde y_{sj},p^{\mathrm{bag}}_{sj}\right)
$$

for discrete labels, or MAE/Huber loss for continuous labels.

## 5. Reliability-Aware Soft Target Refinement

Use an exponential-moving-average teacher $E_{\bar\theta}$ to obtain $p^{T}_{sjt}$. Estimate a reliability score $r_{sjt}\in[0,1]$ from:

- agreement between student and teacher;
- consistency under two EEG-safe augmentations;
- artifact or signal-quality indicators;
- compatibility with the trial-level label after aggregation;
- temporal agreement with neighboring windows;
- and uncertainty or predictive entropy.

Form a refined target:

$$
q_{sjt}
=
r_{sjt}\tilde y_{sjt}
+(1-r_{sjt})\operatorname{stopgrad}(p^{T}_{sjt}),
$$

where $\tilde y_{sjt}$ is the available graph-aware label. When only a trial label exists, it is treated as a weak prior rather than exact local truth.

Important safeguards:

- use a warm-up period before trusting model-estimated reliability;
- cap the minimum contribution of difficult samples so hard-but-valid emotions are not discarded;
- monitor reliability separately by class and subject;
- and detach reliability inputs when necessary to avoid trivial self-confirmation.

## 6. Temporal Coherence with Change-Point Gating

Penalize implausible local transitions using expected graph or metric distance:

$$
\mathcal{L}_{\mathrm{temp}}
=
\sum_t (1-g_{sjt})
\mathbb{E}_{c\sim p_{sjt},\,c'\sim p_{sj,t+1}}
[d(c,c')^2],
$$

where $g_{sjt}$ is a change-point gate.

The gate can use:

- known stimulus events;
- rapid changes in teacher predictions;
- REFED dynamic annotation derivatives;
- or a learned gate regularized to remain sparse.

This prevents uniform smoothing from erasing real emotional transitions.

## 7. Overall Objective

$$
\mathcal{L}
=
\mathcal{L}_{\mathrm{bag}}
+\lambda_{\mathrm{local}}\mathcal{L}_{\mathrm{local}}
+\lambda_{\mathrm{aug}}\mathcal{L}_{\mathrm{cons}}
+\lambda_{\mathrm{temp}}\mathcal{L}_{\mathrm{temp}}
+\lambda_{\mathrm{graph}}\mathcal{L}_{\mathrm{graph}}
+\lambda_{\mathrm{ind}}\mathcal{L}_{\mathrm{shrink}}
+\lambda_{\mathrm{cal}}\mathcal{L}_{\mathrm{cal}}.
$$

The first implementation should avoid adding every term at once. Build in this order:

1. foundation encoder and bag head;
2. population-residual adaptation;
3. graph-aware targets;
4. teacher consistency and reliability weighting;
5. temporal coherence and change-point gating.

## Datasets and Tasks

| Dataset                       | Why it is necessary                                                                                                                                               | Primary task                                            | Secondary task                                                                |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------- |
| SEED-V                        | Five discrete emotions, 62-channel EEG, three sessions, and global trial labels expose cross-session and global-to-local inconsistency                            | Subject-independent five-class trial recognition        | Latent local trajectory quality and few-shot personalization                  |
| REFED                         | 64-channel EEG, 32 subjects, continuous real-time valence-arousal annotations, post-trial ratings, and stimulus categories directly test dynamic weak supervision | Time-resolved valence-arousal regression using EEG only | Global-only training versus dynamic-label training; optional EEG-fNIRS fusion |
| FACED (recommended extension) | 123 subjects and nine fine-grained categories provide a stronger population/individual and label-geometry test                                                    | Cross-subject nine-class recognition                    | Few-shot personalization and stimulus-control analysis                        |

### Dataset-specific cautions

- SEED-V has repeated sessions. Subject, session, trial, and derived windows must never be mixed across train and test boundaries.
- REFED provides both continuous and post-trial labels. This should be used as a validation opportunity, not collapsed into a single target.
- REFED EEG-only should be the primary comparison so the method remains comparable with SEED-V. EEG-fNIRS fusion is a separate extension.
- FACED may contain stimulus-specific shortcuts. If used, include stimulus-held-out or context-control analysis instead of relying only on random or subject-only splits.

## Evaluation Protocol

## 1. Primary subject-independent protocol

- Use leave-one-subject-out when computationally feasible.
- Otherwise use fixed grouped subject folds with nested validation.
- Perform preprocessing, normalization, graph fitting, hyperparameter selection, and calibration using training/validation subjects only.
- Report per-subject results and macro-averaged results over independent subjects.

## 2. Cross-session protocol

On SEED-V:

- train on two sessions and test on the held-out session;
- repeat for all session choices;
- also test held-out subjects and sessions jointly if sample size permits.

## 3. Few-shot personalization

For each held-out subject, provide:

- zero-shot population performance;
- 1-trial-per-class adaptation;
- 3-trial-per-class adaptation;
- and a fixed-duration alternative such as 30 or 60 seconds of calibration.

Only update the subject residual adapter and final calibration parameters.

## 4. Cross-dataset transfer

Run both directions:

- adapt a model trained on SEED-V representations to REFED;
- adapt a model trained on REFED to SEED-V.

Because the label spaces differ, transfer the encoder, population projection, and affect-coordinate prototypes—not the final classifier unchanged.

## 5. Label-noise stress tests

Inject noise only into training labels:

- symmetric noise: 10%, 20%, and 40%;
- class-conditional noise along graph-neighbor edges;
- psychologically distant corruption as a harder countercondition;
- instance-dependent noise concentrated on low-confidence or low-quality windows;
- subject-level bias by shifting one subject's label distribution or valence-arousal baseline;
- temporal misalignment by shifting dynamic labels by controlled lags.

Keep the original held-out test annotations unchanged.

## 6. Weak-supervision tests

On REFED, compare:

1. full dynamic-label supervision;
2. post-trial label only;
3. stimulus-intended label only;
4. post-trial plus a small fraction of dynamic labels;
5. PRISM-EEG global-only training evaluated against hidden dynamic labels.

This is a rare opportunity to test whether a global-to-local method recovers plausible dynamics when dense labels are withheld.

## Required Metrics

### Discrete recognition

- macro F1;
- balanced accuracy;
- per-class recall;
- confusion matrix;
- negative log-likelihood;
- expected calibration error;
- Brier score;
- graph-distance-weighted error.

### Continuous affect

- MAE and RMSE;
- Pearson correlation;
- concordance correlation coefficient;
- lag-aware correlation;
- calibration or prediction-interval coverage if uncertainty is modeled.

### Temporal and theory-aligned behavior

- mean graph/metric distance between adjacent predictions;
- rate of unsupported large transitions;
- change-point precision, recall, and delay;
- trial-level aggregation consistency;
- correlation between predicted uncertainty and annotation disagreement or signal degradation.

### Population and individual behavior

- mean and worst-quartile subject performance;
- variance across subjects;
- zero-shot-to-few-shot gain;
- subject residual norm and stability across sessions;
- population-versus-personal contribution to each prediction.

## Baseline and Benchmark Matrix

No single reported “SOTA” number is meaningful unless the split, preprocessing, and target definition match. Reimplement or rerun all baselines under the same subject-level manifest.

### Classical and task-specific EEG baselines

| Family                           | Methods                               | Purpose                                                              |
| -------------------------------- | ------------------------------------- | -------------------------------------------------------------------- |
| Feature baseline                 | Differential entropy + linear/RBF SVM | Reproduce the conventional SEED-V setup                              |
| Compact neural baseline          | EEGNet                                | Strong low-parameter raw-EEG reference                               |
| Temporal-spatial CNN             | TSception                             | Tests multiscale temporal and hemispheric structure                  |
| EEG graph models                 | DGCNN, RGNN, SOGNN                    | Strong topology-aware affective EEG baselines                        |
| Domain adaptation/generalization | BiDANN or DANN; Deep CORAL            | Tests population invariance without explicit personal residuals      |
| Sequence baseline                | BiLSTM/TCN or temporal Transformer    | Separates temporal modeling gains from the proposed robust objective |

### Foundation-model baselines

For both LaBraM and CBraMod:

- frozen linear probe;
- frozen nonlinear head;
- adapter or LoRA tuning;
- full fine-tuning where compute permits;
- standard cross-entropy/Huber objective;
- the same backbone with PRISM-EEG.

BIOT can be added as a third backbone if preprocessing compatibility is acceptable.

### Noisy-label baselines

- cross-entropy;
- uniform label smoothing;
- generalized cross-entropy;
- symmetric cross-entropy or another robust-loss baseline;
- Co-teaching or Co-teaching+;
- DivideMix;
- cleanlab-style confident learning, if out-of-fold probabilities can be computed without leakage.

### Weak-supervision baselines

- copied trial label for every window;
- mean pooling;
- attention-based multi-instance learning;
- peak pooling;
- peak-end pooling;
- teacher-student consistency without reliability weighting.

### Structured-label baselines

- independent one-hot labels;
- uniform label smoothing;
- Euclidean valence-arousal distance;
- graph label smoothing;
- graph-regularized label methods from the closest contemporaneous work;
- the full PRISM-EEG graph plus population/individual plus robust weak-supervision model.

### REFED-native baselines

Reproduce the EEG-only versions of the dataset paper's available baselines:

- SVM;
- MLP;
- and compatible deep models from the REFED benchmark.

M2NN, MDNet, FERPO, and TSMMF should be used in the optional multimodal experiment when their EEG-fNIRS assumptions are satisfied.

## Necessary Ablations

## A. Component ablations

Starting from the full method, remove one component at a time:

1. no foundation pretraining;
2. no reliability weighting;
3. no teacher refinement;
4. no bag-level objective;
5. copied trial labels instead of latent local targets;
6. no temporal coherence;
7. temporal coherence without change-point gating;
8. no graph geometry;
9. uniform rather than graph-aware smoothing;
10. no subject residual;
11. unconstrained subject embedding rather than shrinkage-controlled residual;
12. no calibration or uncertainty loss.

## B. Interaction ablations

The important claim is joint modeling, so test:

- robust weighting only;
- graph structure only;
- population-residual adaptation only;
- weak multi-instance supervision only;
- robust + graph;
- robust + population-residual;
- graph + weak supervision;
- full combination.

This reveals whether the method is genuinely synergistic or simply accumulates unrelated regularizers.

## C. Graph sensitivity

- theory-defined graph;
- valence-arousal-distance graph;
- training-confusion graph;
- random graph with matched density;
- fully connected uniform graph;
- edge deletion and weight perturbation;
- fixed versus learned temperature.

The test graph must never be derived from test confusion.

## D. Reliability analysis

- remove each reliability input separately;
- compare learned reliability with loss-only small-loss selection;
- plot reliability by class, subject, signal quality, and training epoch;
- measure whether low-reliability samples are truly more inconsistent with dynamic labels on REFED;
- test whether difficult but correct minority classes are systematically down-weighted.

## E. Personalization analysis

- population only;
- subject-specific model trained from scratch;
- subject embedding;
- residual adapter without shrinkage;
- residual adapter with shrinkage;
- zero-shot and multiple few-shot budgets.

## F. Encoder analysis

- LaBraM versus CBraMod;
- frozen versus adapter-tuned versus full fine-tuning;
- randomly initialized architecture matched to each foundation model;
- foundation encoder with a standard head versus the proposed objective.

## Qualitative and Theory-Aligned Validation

Predefine a held-out case set containing:

- representative correct predictions;
- confident errors;
- uncertain cases;
- large transition cases;
- artifact-contaminated windows;
- and subjects with the largest positive and negative personalization effects.

For each case, display:

- EEG signal-quality trace and artifact flags;
- trial/stimulus timeline;
- observed global and local labels;
- local predictions and uncertainty;
- reliability weights;
- change-point gates;
- population and individual prediction components;
- and the emotion graph path taken by the model.

Required behavioral checks:

1. Does the prediction remain stable under matched artifact controls?
2. Do large changes align with stimulus or annotation changes?
3. Does masking high-reliability evidence change the output more than masking matched control evidence?
4. Are distant graph errors reduced rather than merely hidden by over-smoothing?
5. Does the subject residual capture repeatable cross-session differences?

Review failures as well as successes. Do not select examples after seeing which ones make the model look plausible.

## Statistical Analysis

- Run at least five random seeds for neural methods when feasible.
- Treat subjects, not windows, as the independent statistical units.
- Report mean, standard deviation, and 95% confidence intervals over subjects/folds.
- Use paired Wilcoxon signed-rank or a justified hierarchical/mixed-effects model for paired subject results.
- Correct families of comparisons with Holm's procedure.
- Report effect sizes, not only $p$-values.
- Predeclare one primary metric per task:
  - SEED-V: subject-wise macro F1;
  - REFED: subject-wise concordance correlation or MAE for dynamic valence-arousal.

## Expected Main Tables and Figures

### Main tables

1. Dataset and protocol summary.
2. Subject-independent main results on SEED-V and REFED.
3. Noise-robustness results across corruption types and rates.
4. Zero-shot and few-shot personalization.
5. Component and interaction ablations.
6. Calibration, graph-distance error, and temporal plausibility.
7. Optional FACED external validation.

### Main figures

1. PRISM-EEG architecture.
2. Population prototypes with subject residual adapters.
3. Global trial label constraining latent local trajectories.
4. Emotion graph and examples of near versus distant errors.
5. Performance degradation as label noise increases.
6. REFED predicted and annotated valence-arousal trajectories.
7. Reliability and uncertainty aligned with artifacts and disagreement.
8. Subject-wise zero-shot and few-shot improvement.

## Closest Work and Novelty Boundary

The paper must distinguish PRISM-EEG from several adjacent lines:

- EEG foundation models provide reusable encoders but do not by themselves solve noisy labels, global-to-local mismatch, or personal adaptation.
- RGNN includes emotion-aware distribution learning and cross-subject regularization, but it is not a foundation-model-based hierarchical weak-supervision method.
- Co-teaching and DivideMix handle label noise but assume ordinary sample-level labels and ignore affective geometry and trial hierarchy.
- Attention-based multi-instance learning handles bag labels but does not automatically model population-person residuals or graph-related labels.
- Recent graph-regularized affective EEG work explicitly studies psychologically grounded label structure on SEED-IV and SEED-V. This is the closest label-geometry baseline. PRISM-EEG must show added value from reliability-aware weak supervision, subject residuals, temporal consistency, and foundation encoders rather than claim graph smoothing itself as novel.

The strongest defensible contribution is therefore:

> A unified hierarchical robust-learning framework that couples foundation EEG representations, trial-to-window weak supervision, structured emotion geometry, and population-residual personalization, validated under real dynamic labels and controlled label corruption.

## Paper Structure

## 1. Introduction

- Motivate the joint problem.
- Explain why global labels, subject variability, and unequal label distances cannot be handled independently without contradictions.
- State contributions and hypotheses.

## 2. Related Work

- EEG emotion recognition and cross-subject adaptation.
- EEG foundation models.
- noisy-label and semi-supervised learning;
- multi-instance and weak sequence supervision;
- psychological priors and structured emotion spaces;
- personalization and hierarchical population models.

## 3. Problem Formulation

- Define subjects, trials, windows, global labels, optional dynamic labels, and emotion geometry.
- Separate observed labels from latent local affect states.
- Define zero-shot and few-shot subject settings.

## 4. Method

- foundation encoder;
- population-residual adapter;
- graph/metric-aware targets;
- trial aggregation;
- teacher and reliability estimation;
- temporal coherence;
- complete objective and training algorithm.

## 5. Experimental Protocol

- datasets;
- preprocessing;
- splits;
- baselines;
- metrics;
- noise generation;
- statistical testing;
- compute and reproducibility.

## 6. Results

- main performance;
- robustness;
- personalization;
- transfer;
- ablations;
- calibration and temporal behavior.

## 7. Qualitative and Theory-Aligned Validation

- aligned trial views;
- case selection protocol;
- matched perturbations;
- failure cases;
- subject residual interpretation;
- graph error analysis.

## 8. Discussion

- which component helps under which supervision regime;
- whether population residuals represent stable personal differences;
- when geometry helps or harms;
- limits of synthetic label noise;
- compatibility with real-time use.

## 9. Limitations, Ethics, and Broader Impact

- self-reports are not direct ground truth;
- emotion graphs are theory- and culture-dependent;
- personalization may encode demographic or recording nuisances;
- EEG privacy and sensitive inference;
- REFED's noncommercial license constraints;
- foundation-model pretraining leakage and unknown corpus overlap;
- compute cost and environmental impact.

## 10. Reproducibility Statement

- fixed split manifests;
- preprocessing configurations;
- exact checkpoint identifiers;
- graph version and edge provenance;
- seed list;
- subject-level output files;
- code and environment lockfile;
- training and inference cost.

## Implementation Roadmap

### Phase 1: Feasibility

1. Implement SEED-V and REFED loaders with subject/trial manifests.
2. Reproduce DE+SVM, EEGNet/TSception, and one foundation-model baseline.
3. Verify LaBraM and CBraMod channel mapping and input scaling.
4. Implement the bag head and graph-aware target.

**Go/no-go criterion:** foundation features plus a simple head must be competitive with a task-specific neural baseline on at least one dataset.

### Phase 2: Core method

1. Add population-residual adapters.
2. Add teacher consistency and reliability scoring.
3. Add temporal graph-distance loss and sparse change-point gating.
4. Tune only on grouped validation subjects.

### Phase 3: Robustness and ablations

1. Run synthetic noise experiments.
2. Run global-only versus dynamic-label REFED experiments.
3. Run all required component and interaction ablations.
4. Compare LaBraM and CBraMod.

### Phase 4: Strong validation

1. Run few-shot personalization.
2. Run cross-session and cross-dataset transfer.
3. Add FACED if resources permit.
4. Complete qualitative review and matched perturbations.

### Phase 5: Paper release

1. Freeze the test protocol before final runs.
2. Generate tables from subject-level result files.
3. Release manifests, configuration files, label graph, and checkpoints.
4. Document negative findings and failed variants.

## Risks and Fallbacks

| Risk                                                               | Mitigation                                                                                           |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Foundation encoders are incompatible with montage or sampling rate | Use explicit channel mapping, resampling ablations, and CBraMod/BIOT as alternatives                 |
| The full objective is unstable                                     | Stage training and freeze the backbone during robust-target warm-up                                  |
| Reliability module suppresses rare valid classes                   | Minimum sample weight, class-balanced monitoring, and oracle/dynamic-label analysis on REFED         |
| Emotion graph gives only marginal gains                            | Retain it as an analysis-aware loss and focus the main claim on hierarchical robust weak supervision |
| Subject adapters overfit                                           | Low-rank residuals, shrinkage, zero initialization, and few-shot validation                          |
| Temporal smoothing erases real changes                             | Sparse change-point gate and event-aligned ablation                                                  |
| Cross-dataset labels cannot be aligned cleanly                     | Transfer only the encoder and population projection; report dataset-specific heads                   |
| Compute is excessive                                               | Make LaBraM adapter tuning the primary configuration and restrict full fine-tuning to one dataset    |

## Minimum Publishable Study

The minimum credible version should include:

- SEED-V and REFED;
- LaBraM plus one task-specific encoder;
- subject-independent evaluation;
- population-residual adaptation;
- trial-level multi-instance supervision;
- graph-aware labels;
- reliability-aware teacher consistency;
- symmetric, class-conditional, and temporal-shift noise;
- full component ablations;
- calibration and theory-aligned temporal analysis.

CBraMod replication, FACED, fNIRS fusion, and cross-dataset transfer strengthen the paper but are not required for the minimum study.

## Source and Implementation Links

### Datasets

- [SEED project page](https://bcmi.sjtu.edu.cn/home/seed/index.html)
- [SEED-V original paper](https://weilongzheng.github.io/publication/li2019classification/li2019classification.pdf)
- [REFED project page](https://refed-dataset.github.io/)
- [REFED NeurIPS 2025 paper](https://papers.neurips.cc/paper_files/paper/2025/file/2bf0ed7c35d9d84128e7f7c72ab76402-Paper-Datasets_and_Benchmarks_Track.pdf)
- [FACED dataset paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC10600242/)

### Open-source EEG foundation models

- [LaBraM official repository](https://github.com/935963004/LaBraM)
- [CBraMod official repository](https://github.com/wjq-learning/CBraMod)
- [BIOT official repository](https://github.com/ycq091044/BIOT)
- [EEG-FM-Bench repository](https://github.com/xw1216/EEG-FM-Bench)

### Key baselines and closest work

- [Co-teaching](https://papers.nips.cc/paper/2018/hash/a19744e268754fb0148b017647355b7b-Abstract.html)
- [DivideMix](https://arxiv.org/abs/2002.07394)
- [Generalized cross-entropy](https://papers.neurips.cc/paper/8094-generalized-cross-entropy-loss-for-training-deep-neural-networks-with-noisy-labels.pdf)
- [RGNN](https://arxiv.org/abs/1907.07835)
- [TSception](https://arxiv.org/abs/2104.02935)
- [SOGNN](https://www.frontiersin.org/journals/neuroscience/articles/10.3389/fnins.2021.611653/full)
- [Graph-regularized learning with psychologically grounded label structure](https://arxiv.org/abs/2607.07773)

## Decision Recommendation

Proceed with PRISM-EEG, but frame the paper around **hierarchical robust weak supervision and personalization**, not graph regularization alone. Use SEED-V to demonstrate discrete, session-varying, global-label learning and REFED to test whether the method recovers dynamic affect under withheld or noisy local supervision. Use LaBraM as the primary backbone and CBraMod as the cross-backbone replication. If the method improves subject-wise macro F1 or concordance while also improving calibration, graph-distance error, and temporal plausibility, it has a credible chance of forming a solid paper rather than a benchmark-only architecture study.

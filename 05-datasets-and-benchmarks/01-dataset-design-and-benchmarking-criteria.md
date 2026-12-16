# Dataset Design and Benchmarking Criteria

EEG-based affective computing is shaped as much by the dataset as by the model. Reported performance depends on how emotions are elicited, how labels are collected, how many subjects and sessions are included, how signals are segmented, and how evaluation splits are constructed. For that reason, understanding datasets is not only a matter of cataloging benchmarks. It is also a matter of understanding what scientific and engineering claims a benchmark can support.

This section summarizes the main dimensions along which affective EEG datasets differ and explains how those differences affect benchmarking.

![Benchmark landscape showing major dataset dimensions: elicitation paradigm, label type, temporal annotation, subject coverage, session coverage, and recording context.](figures/benchmark-landscape.png)

*Figure 1. Benchmark landscape of representative affective EEG datasets, comparing elicitation paradigms, label types, temporal annotation, subject coverage, session coverage, and recording contexts. Subject counts and repeated-session indicators summarize the coverage relevant to cross-subject and cross-session evaluation. Details may vary across dataset releases and benchmark protocols.*

## Core Dimensions of Dataset Design

Several design choices determine what kinds of models can be trained and what kinds of conclusions can be drawn.

| Dimension | Typical options | Why it matters |
| --- | --- | --- |
| Emotion elicitation | Videos, music, images, tasks, recall, interaction | Changes ecological validity and temporal structure |
| Label type | Discrete category, valence-arousal, self-report, observer rating | Determines whether the task is classification, regression, or tracking |
| Temporal annotation | Trial-level, segment-level, continuous | Determines whether online prediction can be evaluated rigorously |
| Subject coverage | Few or many subjects | Affects confidence in subject-independent claims |
| Session coverage | Single-session or multi-session | Controls whether cross-session robustness can be studied |
| Recording context | Laboratory, semi-naturalistic, ambulatory | Changes noise level, realism, and deployment relevance |

Datasets that appear similar at a glance may therefore support very different task formulations. A trial-level movie dataset with one session per subject is well suited to offline batch prediction, but it may be much less informative for online tracking or longitudinal robustness.

## Common Affective EEG Datasets

The datasets below are widely used reference points in EEG-based affective computing. They are not interchangeable: their recording devices, elicitation paradigms, label formats, and release versions differ. Dataset statistics should therefore be verified against the documentation for the exact release being used.

Fine-grained emotion supervision remains uncommon across public affective datasets. FIRMED and REFED are two notable examples, but they represent different forms of granularity: FIRMED is peak-centered with fine-grained annotations, whereas REFED provides continuous real-time valence-arousal labels. These annotation schemes are complementary, not directly interchangeable.

| Dataset | Participants and recording | Elicitation | Labels | Useful benchmark claims |
| --- | --- | --- | --- | --- |
| DEAP | 32 participants; 32-channel EEG plus peripheral physiology | 40 music-video excerpts | Trial-level valence, arousal, dominance, and liking self-ratings | Offline valence-arousal classification or regression; multimodal fusion |
| SEED | 15 participants across three sessions; 62-channel EEG | Film clips | Positive, neutral, and negative trial labels | Cross-session and subject-dependent or subject-independent discrete emotion recognition |
| SEED-IV | 15 participants across three sessions; 62-channel EEG | Film clips | Four discrete emotion categories | Fine-grained discrete emotion recognition and session robustness |
| SEED-V | 16 participants across three sessions; 62-channel EEG | Film clips | Five discrete emotion categories | Expanded discrete emotion benchmarks and cross-session generalization |
| [SEED-VII](https://bcmi.sjtu.edu.cn/home/seed/seed-vii.html) | 20 participants across four sessions each; 62-channel EEG with concurrent eye tracking | Emotion-eliciting stimuli; consult the release protocol | Seven discrete emotion categories; local segment annotations are emotion-confidence scores, not categorical emotion labels | Extends discrete-emotion benchmarks; verify the exact release and protocol before comparing results |
| DREAMER | 23 participants; 14-channel wearable EEG and ECG | 18 film clips | Trial-level valence, arousal, and dominance self-ratings | Low-density wearable EEG and EEG-ECG fusion |
| AMIGOS | 40 participants; 14-channel wearable EEG with ECG and GSR | Short and long videos, including group viewing | Valence, arousal, dominance, liking, personality, and mood measures | Multimodal, social, and individual-versus-group affect studies |
| MAHNOB-HCI | 30 participants recruited (27 analyzed in the original study); 32-channel EEG with multiple physiological and video modalities | Video clips | Self-report affect ratings and related behavioral measures | Multimodal affect recognition and comparison with visual or peripheral signals |
| [FACED](https://doi.org/10.1038/s41597-023-02650-w) | 123 participants; 32-channel EEG | 28 emotion-eliciting video clips | Nine emotion categories and post-clip self-ratings | Fine-grained emotion recognition and cross-subject evaluation |
| [FIRMED](https://doi.org/10.1145/3767308.3838644) | 35 participants; 59-channel EEG with ECG, GSR, PPG, and frontal facial video | Peak-centered emotion data | Fine-grained emotion annotations; consult the paper for the label schema | Emotion recognition around salient emotional peaks; the paper claims public release, but its open download status remains unclear |
| [MGEED](https://github.com/YMPort/MGEED) | 17 subjects; facial image sequences, depth maps, EEG, OMG, and ECG/GSR | Consult the dataset documentation for the experiment protocol | Frame-level 1-9 valence and arousal ratings, plus seven categorical emotion labels | Time-aligned multimodal and expression-aware emotion recognition; access requires an approved signed EULA |
| [REFED](https://refed-dataset.github.io/) | 32 participants; 64-channel EEG with synchronized fNIRS | Emotion-induction experiments with stimulus categories | Continuous real-time valence-arousal annotations and post-trial ratings | Dynamic affect tracking and EEG-fNIRS fusion |
| [EmoEEG-MC](https://doi.org/10.1038/s41597-025-05349-2) | 60 participants; 64-channel EEG, with PPG and GSR available for a subset | Video viewing and guided emotional imagery; 21 trials per context in the complete protocol | Seven emotion categories: joy, inspiration, tenderness, fear, disgust, sadness, and neutral; post-trial emotion-intensity, valence, arousal, familiarity, and liking self-ratings | Within-context and cross-context emotion decoding; separate within-subject from cross-subject evaluation |

Most of these datasets provide labels at the trial level rather than continuously. Segmenting their recordings into short windows can be useful for model training, but it does not make the labels temporally local. This limitation should be stated whenever window-level performance is interpreted as continuous affect tracking.

For SEED-VII specifically, local segment-level emotion-confidence scores should not be interpreted as observed ground-truth emotion labels for each segment. They may support confidence-aware or weakly supervised analyses, but do not by themselves establish fine-grained emotion-label accuracy.

The newer resources above differ in annotation granularity and access conditions. In particular, MGEED's repository describes access by approved EULA, and FIRMED's paper claims public release but its open download status remains unclear. Check the linked publication or dataset documentation before assuming unrestricted access or directly comparable labels.

EmoEEG-MC, published on 4 July 2025, supports testing transfer between video-induced and imagery-induced emotions. Cross-context evaluation should report both transfer directions and specify whether subjects are shared between training and testing. Its post-trial self-ratings do not provide continuous emotion annotations. The dataset is publicly available in EEG-BIDS format through [OpenNeuro](https://openneuro.org/datasets/ds005540/versions/1.0.7) and [ScienceDB](https://doi.org/10.57760/sciencedb.14025), with preprocessing and analysis code on [GitHub](https://github.com/ncclab-sustech/EmoEEG-MC).

## Elicitation Paradigms and Their Consequences

Emotion elicitation is never neutral. Passive viewing paradigms often produce cleaner timing and more standardized comparisons across subjects, but they may also narrow the range of emotions observed. Interactive, social, or naturalistic paradigms may better reflect real-world affect, yet they introduce more uncontrolled variation.

This matters for benchmarking because the elicitation method shapes the signal-to-noise ratio, the temporal smoothness of affect, and the degree to which subject-independent learning is realistic. A highly structured laboratory paradigm may allow easier benchmarking, while a naturalistic paradigm may better reveal the limits of current methods.

## Label Quality and Supervision Granularity

Labels are central to dataset quality. In affective EEG, labels may come from self-assessment, external annotators, stimulus assumptions, or hybrid procedures. Each choice introduces different uncertainty.

Important questions include:

- whether labels are collected once per trial or continuously over time,
- whether they refer to felt emotion, expressed emotion, or intended stimulus affect,
- whether inter-rater agreement or self-report reliability is reported,
- and whether the label resolution matches the temporal granularity of the prediction task.

Continuous labels are often required for rigorous online affect tracking, whereas trial-level labels may be enough for clip-level batch prediction. Benchmarking becomes misleading when the label format is finer or coarser than the claim being made by the model.

## Coverage, Imbalance, and Missing Data

Dataset size alone does not describe the examples available to a model. Report the distribution of emotion labels, stimulus conditions, subjects, sessions, and retained recording duration. A balanced class count can still conceal an imbalance in subjects, trials, or usable EEG quality. In regression tasks, report the distribution and range of ratings rather than only the mean and standard deviation.

Missing channels, failed trials, excluded participants, incomplete modalities, and artifacts can change the effective dataset after preprocessing. These losses should be reported by subject, session, condition, and reason. Otherwise, a model may appear robust while being evaluated on a selectively easier subset of the original recording population.

When rebalancing, augmentation, or sample weighting is used, apply it within the training data only. Validation and test partitions should retain their natural distribution so that reported metrics reflect the intended use case.

## Subject and Session Diversity

The number of subjects matters, but so does the structure of their recordings. A dataset with many subjects but only one short session each is useful for some cross-subject benchmarks, yet it says little about cross-session drift, adaptation, or long-term stability. Conversely, a smaller dataset with repeated sessions can be valuable for studying personalization and robustness over time.

For benchmarking, the key question is not only dataset size, but whether the dataset spans the variability that the intended application will face.

![Scatter matrix comparing common affective EEG datasets by number of subjects and sessions per subject. Marker area is proportional to total protocol trials; color indicates single- vs. multi-session design.](figures/dataset_subject_session_matrix.png)

*Figure 2. Common datasets plotted by subject count and sessions per subject. Coral denotes single-session designs; teal denotes repeated-session designs that also support cross-session evaluation. Bubble area represents total protocol trials; see the figure notes for dataset-specific coverage details.*

## Benchmarking Criteria

A useful affective EEG benchmark should ideally satisfy several criteria.

| Criterion | What to look for |
| --- | --- |
| Task clarity | The dataset should support clearly defined classification, regression, or tracking tasks |
| Split validity | The dataset structure should permit leakage-free subject, trial, session, or temporal splits |
| Annotation quality | Labels should be documented, reliable, and aligned with the modeling objective |
| Subject diversity | Enough variation should exist to assess generalization claims |
| Temporal richness | The data should support the temporal assumptions made by the task |
| Reproducibility | Metadata, preprocessing conventions, and protocols should be documented |

Benchmarks are most valuable when they do not merely make training possible, but also make evaluation interpretable.

## Dataset Governance and Reuse

Public availability does not by itself settle whether a dataset can be reused for every purpose. Dataset documentation should identify the consent and ethics conditions, allowed uses, access restrictions, license, de-identification procedure, and any restrictions on redistribution. These details matter especially when recordings include video, voice, demographic attributes, clinical information, or other potentially identifying metadata.

Record the dataset name, release version, download date, official preprocessing resources used, and any local corrections or exclusions. If a benchmark split is adopted from prior work, publish the subject, session, trial, or segment identifiers in each partition. This lets later work distinguish a genuine modeling improvement from a difference in dataset version or split construction.

## Common Benchmarking Pitfalls

Several dataset-related issues repeatedly weaken empirical claims in the literature.

- Benchmarks are compared even though they define different emotion targets.
- Window-level results are reported on trial-level labels without explaining the supervision mismatch.
- Single-session datasets are used to support claims about stable real-world deployment.
- Subject-independent claims are made on datasets too small to support reliable fold estimates.
- Dataset preprocessing choices are inherited from earlier work without checking whether they match the current task.
- Dataset release versions, exclusions, or benchmark split identifiers are omitted.
- Performance is reported after filtering out poor-quality recordings without reporting how the retained subset differs from the original cohort.

These problems do not necessarily make a result invalid, but they do limit what can honestly be concluded from it.

## Practical Guidance for Using Public Datasets

When selecting a benchmark, the first question should not be which dataset is most popular, but which dataset actually matches the target use case. For example, if the goal is causal affect tracking, then continuous or densely aligned labels, sufficiently long recordings, and defensible chronological splits matter more than simple benchmark popularity. If the goal is plug-and-play subject-independent recognition, then the subject pool and inter-subject diversity are more important than trial count alone.

The practical lesson is straightforward: dataset choice is already part of problem formulation. It should be justified in terms of the task, the desired generalization claim, and the evaluation protocol.

## EEG Dataset Indexes and Aggregated Resources

Beyond affective computing, community repositories can help discover EEG datasets across motor imagery, BCI, sleep, clinical EEG, and other neuroscience tasks. Examples include:

- [meagmohit/EEG-Datasets](https://github.com/meagmohit/EEG-Datasets) maintains a broad, explicitly non-exhaustive list of public EEG datasets organized by task area.
- [sarshardorosti/EEG_DataSet](https://github.com/sarshardorosti/EEG_DataSet) curates dataset descriptions and links across BCI, emotion recognition, clinical EEG, and other research topics.
- [franziskavonalbedyll/eeg-datasets](https://github.com/franziskavonalbedyll/eeg-datasets) focuses on download instructions, including datasets whose access involves portals, license agreements, or approval.
- [eegdash/eegdash-corpus](https://github.com/eegdash/eegdash-corpus) provides code and records for a consolidated corpus of datasets from OpenNeuro and NEMAR, converted to Zarr for EEG foundation-model research. The corpus data is hosted separately and gated, so it is not an unrestricted download.

These are discovery and access aids, not substitutes for the dataset owners' documentation. Catalogs may be incomplete or become outdated, and a listing does not guarantee that data are openly downloadable or reusable under a particular license. Verify the source, version, access conditions, and permitted use for each dataset before relying on it.

## References

- Calvo, R. A., and D'Mello, S. (2010). Affect detection: An interdisciplinary review of models, methods, and their applications. IEEE Transactions on Affective Computing, 1(1), 18-37.
- Koelstra, S., Muhl, C., Soleymani, M., Lee, J.-S., Yazdani, A., Ebrahimi, T., Pun, T., Nijholt, A., and Patras, I. (2012). DEAP: A database for emotion analysis using physiological signals. IEEE Transactions on Affective Computing, 3(1), 18-31.
- Katsigiannis, S., and Ramzan, N. (2018). DREAMER: A database for emotion recognition through EEG and ECG signals from wireless low-cost off-the-shelf devices. IEEE Journal of Biomedical and Health Informatics, 22(1), 98-107.
- Correa, J. A. M., Abadi, M. K., Sebe, N., and Patras, I. (2018). AMIGOS: A dataset for affect, personality and mood research on individuals and groups. IEEE Transactions on Affective Computing, 9(1), 85-98.
- Soleymani, M., Lichtenauer, J., Pun, T., and Pantic, M. (2012). A multimodal database for affect recognition and implicit tagging. IEEE Transactions on Affective Computing, 3(1), 42-55.
- Chen, J., Wang, X., Huang, C., Hu, X., Shen, X., and Zhang, D. (2023). A Large Finer-grained Affective Computing EEG Dataset. Scientific Data, 10, 740. https://doi.org/10.1038/s41597-023-02650-w
- Zheng, W.-L., and Lu, B.-L. (2015). Investigating critical frequency bands and channels for EEG-based emotion recognition with deep neural networks. IEEE Transactions on Autonomous Mental Development, 7(3), 162-175.
- Zheng, W.-L., Liu, W., Lu, Y., Lu, B.-L., and Cichocki, A. (2019). EmotionMeter: A multimodal framework for recognizing human emotions. IEEE Transactions on Cybernetics, 49(3), 1110-1122.
- Shu, L., Xie, J., Yang, M., Li, Z., Li, Z., Liao, D., Xu, X., and Yang, X. (2018). A review of emotion recognition using physiological signals. Sensors, 18(7), 2074.
- Tang, H., Xie, S., Xie, X., Liao, C., Li, B., Tian, Z., et al. (2026). FIRMED: A Peak-Centered Multimodal Dataset with Fine-Grained Annotation for Emotion Recognition. Proceedings of the 34th ACM International Conference on Multimedia, 16965-16971. https://doi.org/10.1145/3767308.3838644
- YMPort. MGEED: Multimodal Genuine Emotion and Expression Detection database. https://github.com/YMPort/MGEED
- Ning, X., Wang, J., Feng, Z., Xin, T., Zhang, S., Zhang, S., et al. (2025). REFED: A Subject Real-time Dynamic Labeled EEG-fNIRS Synchronized Recorded Emotion Dataset. NeurIPS 2025 Datasets and Benchmarks Track. https://papers.neurips.cc/paper_files/paper/2025/file/2bf0ed7c35d9d84128e7f7c72ab76402-Paper-Datasets_and_Benchmarks_Track.pdf
- Xu, X., Shen, X., Chen, X., Zhang, Q., Wang, S., Li, Y., Li, Z., Zhang, D., Zhang, M., and Liu, Q. (2025). A Multi-Context Emotional EEG Dataset for Cross-Context Emotion Decoding. Scientific Data, 12, 1142. https://doi.org/10.1038/s41597-025-05349-2

# Benchmark Platforms and Ecosystems

A benchmark platform can make datasets, preprocessing, models, and evaluation procedures easier to reuse. Its name alone does not define a comparable result: the task, dataset release, target, split, and model-selection protocol still matter. This section introduces NeuroAI and complementary resources, from affective-EEG benchmarks to broader neural and neuromorphic evaluation. They answer different questions and should not be treated as interchangeable leaderboards.

## NeuroAI: Data, Training, and Benchmarking

[NeuroAI](https://facebookresearch.github.io/neuroai/stable/index.html), developed by Meta, is a Python ecosystem for building and evaluating models on neural data. Its [source repository](https://github.com/facebookresearch/neuroai) organizes the workflow into four related packages:

| Component | Role | Relevance to affective EEG |
| --- | --- | --- |
| [NeuralSet](https://github.com/facebookresearch/neuroai/tree/main/neuralset-repo) | Event-based data processing, multimodal extraction, segmentation, and batched data loading | Can help align EEG segments and stimulus events; the user must still define the affect target and split |
| [NeuralFetch](https://github.com/facebookresearch/neuroai/tree/main/neuralfetch-repo) | Dataset fetching and study-data utilities for multiple repositories | Simplifies data access, subject to each dataset's access conditions and license |
| [NeuralTrain](https://github.com/facebookresearch/neuroai/tree/main/neuraltrain-repo) | PyTorch-based training tools, architectures, losses, and metrics for neural data | Supports model development, but training configuration and validation must match the intended task |
| [NeuralBench](https://github.com/facebookresearch/neuroai/tree/main/neuralbench-repo) | Configurable downstream evaluation of pretrained or randomly initialized models across neural tasks | Provides an EEG emotion task alongside many non-affective tasks; inspect the exact task configuration before comparing scores |

NeuralBench is a downstream evaluation framework, not itself a pretraining dataset or a single emotion-recognition leaderboard. It defines named, versioned suites such as **NeuralBench-EEG-Core v1.0** and **NeuralBench-EEG-Full v1.0**. Report the suite and version, task, dataset, model initialization or checkpoint, and any local changes; a score for one task is not an overall measure of affective understanding.

[Universal Brain Model](../11-special-topics/03-eeg-foundation-models.md#universal-brain-model-beyond-eeg) is an example of a pretrained model evaluated with NeuralBench across five recording modalities. The model's aggregate device-level results should not be read as performance on every task or as validation of continuous emotion inference. NeuralBench is distinct from the neuromorphic **NeuroBench** listed below.

For a concrete example, the repository's [emotion configuration](https://github.com/facebookresearch/neuroai/blob/5d04db5920d770c460b62c04b0009925e8180773/neuralbench-repo/neuralbench/tasks/eeg/emotion/config.yaml) uses the `Chen2023Large` study, divides data by subject for training, validation, and testing, and extracts non-overlapping five-second windows from the last 30 seconds of each stimulus clip. It encodes the stimulus event's `description` as a nine-class target. This is a useful subject-held-out, stimulus-event-label benchmark, but it should not be described automatically as continuous self-reported emotion tracking. Verify the study documentation and configuration for the version actually used; another affect label or split defines another task.

The [NeuralBench README](https://github.com/facebookresearch/neuroai/tree/main/neuralbench-repo) documents a small audiovisual EEG example for checking the workflow. The full benchmark has substantial storage and compute requirements, and some datasets, including the emotion dataset, require manual access steps. A debug run is a sanity check, not a result comparable to a full benchmark run. Do not upload sensitive EEG or credentials to an external experiment tracker without appropriate authorization.

## Complementary Resources

| Resource | Main role and example use | Boundary of interpretation |
| --- | --- | --- |
| [LibEER](https://github.com/XJTU-EEG/LibEER) | Affective-EEG benchmark and algorithm library, with support for datasets including SEED, SEED-IV, DEAP, and MAHNOB-HCI and subject-dependent or cross-subject settings | Check the selected dataset, preprocessing, labels, and split; its scores are not automatically comparable to NeuralBench's emotion task |
| [TorchEEG](https://torcheeg.readthedocs.io/en/latest/) | PyTorch library with EEG datasets, transforms, models, and split utilities, including emotion datasets | A toolkit rather than one fixed benchmark; inspect what each split utility holds out and how transforms are fitted |
| [MOABB](https://moabb.neurotechx.com/docs/) | Standardized BCI dataset, pipeline, and evaluation framework, including within-session, cross-session, and cross-subject comparisons | Primarily a reference for BCI paradigms such as motor imagery and P300, not evidence that an algorithm recognizes emotion |
| [OpenNeuro](https://openneuro.org/) | Platform for sharing neuroimaging datasets organized around BIDS | A data repository, not a fixed affective benchmark; check whether each study has suitable EEG, affect labels, access terms, and independent test units |
| [Brain-Score](https://www.brain-score.org/) | Model-to-brain and behavioral benchmarks, including primate vision, for evaluating how model representations match experimental measurements | A brain-alignment score is not an emotion-recognition score; a vision benchmark does not establish affective or EEG validity |
| [NeuroBench](https://neurobench.ai/) | Neuromorphic algorithm benchmarking with task and workload metrics, including examples such as motor prediction | Distinct from **NeuralBench** in NeuroAI; neuromorphic efficiency and performance on its tasks do not by themselves validate affective EEG |

These resources can be combined: for example, an OpenNeuro study may supply data, an EEG toolkit may prepare it, and a separately specified protocol may evaluate a model. Consult [Useful Platforms and Tools](../09-training-and-evaluation/08-useful-platforms-and-tools.md) for a broader software stack. A framework's license and a hosted dataset's license are separate; respect access, consent, redistribution, and citation requirements for each.

## Adapting a Benchmark to an Affective Question

Before adapting a platform or comparing results, specify:

1. **Target and timing:** distinguish stimulus category, elicited emotion, trial-level self-report, and continuous affect ratings. Record thresholding, annotation delay, and whether predictions use future samples.
2. **Held-out units:** assign subjects, sessions, trials, stimuli, or chronological blocks before deriving windows, according to the intended claim. If testing unseen stimuli as well as unseen subjects, keep stimulus identities independent across partitions too.
3. **Training boundary:** fit normalization, feature selection, imputation, label thresholds learned from data, and hyperparameters using training data or an inner validation procedure only. Keep the final test partition untouched.
4. **Comparable baselines:** use the same release, retained participants, labels, split manifest, preprocessing, and tuning budget for all models. Include a simple baseline as well as a task-specific EEG model.
5. **Evidence and provenance:** report per-subject or other independent-unit results, appropriate task metrics and uncertainty, package and dataset versions, checkpoint and pretraining provenance, seeds, and configuration changes. Check for overlap between pretraining data and held-out participants, recordings, or stimuli; disclose any unresolved overlap.

For example, to evaluate subject-independent valence classification on DEAP, define the trial-level rating and threshold first, hold out whole subjects, and assign every window from a trial to its subject's partition. Tune preprocessing and model choices on training subjects with an inner validation split, then report balanced accuracy or macro F1 and variation across held-out subjects. This is a proposed protocol, not the NeuralBench nine-class emotion task or an assertion that the platforms use identical defaults. Trial-level ratings copied to windows remain trial-level supervision; they do not establish continuous emotion tracking.

## References

- NeuroAI contributors. *NeuroAI documentation*. https://facebookresearch.github.io/neuroai/stable/index.html
- King, J.-R., et al. (2026). *NeuralSet: A High-Performing Python Package for Neuro-AI*. https://arxiv.org/abs/2605.03169
- Banville, H., et al. (2026). *NeuralBench: A Unifying Framework to Benchmark NeuroAI Models*. https://arxiv.org/abs/2605.08495
- LibEER contributors. *LibEER: A Comprehensive Benchmark and Algorithm Library for EEG-based Emotion Recognition*. https://github.com/XJTU-EEG/LibEER
- Jayaram, V., and Barachant, A. (2018). MOABB: Trustworthy algorithm benchmarking for BCIs. *Journal of Neural Engineering*, 15(6), 066011. https://doi.org/10.1088/1741-2552/aadea0
- Schrimpf, M., et al. (2020). Integrative benchmarking to advance neurally mechanistic models of human intelligence. *Neuron*. https://www.cell.com/neuron/fulltext/S0896-6273(20)30605-X
- NeuroBench contributors. *NeuroBench benchmark framework*. https://github.com/NeuroBench/neurobench

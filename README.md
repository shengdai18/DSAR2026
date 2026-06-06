# DSAR: Disentangling Sensory and Affective Responses in EEG

Official implementation and reproducibility materials for:

**Disentangling Sensory and Affective Responses in EEG for Robust Cross-Subject Emotion Recognition**

DSAR is a multi-stream contrastive learning framework for cross-subject EEG emotion recognition. The method separates stimulus-locked sensory responses from slower affective representations by constructing contrastive pairs under different temporal alignment conditions.

## Overview

Many EEG emotion-recognition datasets use the same video stimuli across subjects. This setting can entangle two sources of neural activity:

- sensory responses driven by stimulus timing, luminance changes, sound, and scene transitions;
- affective responses related to the emotional state induced by the stimulus.

DSAR addresses this issue with three complementary views:

- **View A: stimulus-locked alignment** for non-drift pairs with shared sensory and affective responses.
- **View B: drift-tolerant alignment** for short temporal offsets, preserving affective consistency while perturbing sensory synchrony.
- **View C: label-only alignment** for non-overlapping windows with the same emotion label, encouraging stimulus-invariant affective semantics.

The learned representations are fused by a Frequency-Gated Adaptive Fusion module before classification.

## Main Features

- Multi-view contrastive learning for sensory-affective disentanglement.
- Cross-subject evaluation under leave-one-subject-out settings.
- Zero-stimulus and cross-dataset generalization analyses.
- Ablation studies for stream count, drift windows, fusion design, and training strategy.
- Computational-cost reporting for real-world BCI deployment.

## Repository Status

This repository is prepared for public release with the manuscript. The release will include source code, configuration files, preprocessing scripts, and instructions for reproducing the main experiments.

## Expected Structure

```text
DSAR/
  configs/              # Dataset and experiment configuration files
  data/                 # Local dataset folders or symbolic links
  scripts/              # Preprocessing, training, and evaluation entry points
  src/                  # Model, losses, samplers, and utilities
  results/              # Generated logs, checkpoints, and evaluation outputs
  README.md
```

The exact folder names may differ slightly in the final release, but the workflow will follow the steps below.

## Environment

Create a Python environment and install the required dependencies:

```bash
conda create -n dsar python=3.10
conda activate dsar
pip install -r requirements.txt
```

GPU acceleration is recommended for pre-training the three contrastive streams.

## Dataset Preparation

DSAR is evaluated on public EEG emotion-recognition benchmarks, including SEED, SEED-IV, and FACED. Please obtain each dataset from its official provider and follow the dataset license terms.

Place or link the processed data under:

```text
data/
  SEED/
  SEED_IV/
  FACED/
```

The preprocessing scripts will convert raw EEG trials into fixed-length snippets and construct paired samples for the three DSAR views.

## Training

The typical training pipeline contains two stages:

1. **Independent contrastive pre-training** for View A, View B, and View C.
2. **Fusion-stage training** with frozen contrastive encoders and the FGAF classifier.

Example workflow:

```bash
python scripts/preprocess.py --dataset SEED --data-root data/SEED
python scripts/train_pretrain.py --dataset SEED --config configs/seed.yaml
python scripts/train_fusion.py --dataset SEED --config configs/seed.yaml
```

## Evaluation

Run leave-one-subject-out evaluation:

```bash
python scripts/evaluate_loso.py --dataset SEED --checkpoint results/seed
```

Run zero-stimulus or cross-dataset evaluation:

```bash
python scripts/evaluate_unseen.py --dataset SEED --checkpoint results/seed
python scripts/evaluate_cross_dataset.py --source SEED --target SEED_IV --checkpoint results/seed
```

## Reproducibility Notes

- Keep the same subject splits as the manuscript for leave-one-subject-out evaluation.
- Use fixed random seeds for sampling contrastive pairs.
- Pre-train each view independently before fusion-stage training.
- During inference, contrastive projectors are discarded; only the encoders, FGAF module, and classifier are used.
- Report mean and standard deviation across subjects or official folds.

## Code Availability

The full implementation, scripts, and configuration files will be made publicly available upon paper acceptance. This README will be updated with exact commands, environment versions, and the final repository link.

## Citation

Please cite the paper if you use this repository:

```bibtex
@article{dsar_eeg_emotion,
  title   = {Disentangling Sensory and Affective Responses in EEG for Robust Cross-Subject Emotion Recognition},
  author  = {To be updated},
  journal = {To be updated},
  year    = {To be updated}
}
```

## License

The license will be specified in the public release.

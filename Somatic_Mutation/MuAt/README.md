# MuAt — Somatic Mutation Encoder Evaluation

## Overview

This directory contains the evaluation results of an
adapted MuAt-inspired encoder for somatic mutation data
within the Multimodal Deep Learning Framework for
Cancer Prognosis Prediction project.

The encoder is trained from scratch on binary gene-level
mutation data. It is not the official pretrained MuAt model.

## Dataset

- Number of patients: 1,073
- Input genes: 100
- Input modality: Somatic mutation only
- Input representation: Binary mutation matrix
- Embedding dimension: 128
- Mutation sparsity: 96.24%

Dataset source:
https://github.com/iamahnaf/Multimodal-Breast-Cancer-Prognosis

## Encoder Configuration

- Architecture: Adapted MuAt-inspired Transformer
- Transformer layers: 2
- Attention heads: 4
- Embedding dimension: 128
- Feedforward dimension: 256
- Dropout: 0.2
- Trainable parameters: 377,857
- Masking ratio: 15%
- Optimizer: AdamW
- Learning rate: 0.0001
- Batch size: 32
- Random seed: 42

## Evaluation Methodology

- Training patients: 751
- Validation patients: 161
- Testing patients: 161
- Weighted binary cross-entropy loss
- Masked mutation prediction
- Early stopping based on validation loss
- Classification threshold selected on validation data
- PCA, UMAP and t-SNE visualization
- Quantitative classification metrics
- Gene-frequency baseline comparison
- K-Means clustering evaluation
- Projection trustworthiness
- Mutation burden prediction
- Computational efficiency

## Final Quantitative Results

| Metric | Value |
|---|---:|
| Best epoch | 27 |
| Training loss | 1.053093 |
| Validation loss | 1.106366 |
| Test loss | 0.987116 |
| Loss generalization gap | 0.053273 |
| Test Accuracy | 0.954037 |
| Test Balanced Accuracy | 0.610669 |
| Test Precision | 0.267606 |
| Test Recall | 0.243590 |
| Test Positive F1 | 0.255034 |
| Test Macro F1 | 0.615660 |
| Test AUROC | 0.805010 |
| Test AUPRC (Average Precision) | 0.184429 |
| Test MCC | 0.231647 |
| Classification threshold | 0.810000 |
| Silhouette Score | 0.228233 |
| Davies-Bouldin Index | 1.497699 |
| Calinski-Harabasz Index | 36.966656 |
| PCA explained variance (2D) | 49.7106% |
| PCA components for 95% variance | 28 |
| PCA Trustworthiness (K=10) | 0.822605 |
| UMAP Trustworthiness (K=10) | 0.942278 |
| t-SNE Trustworthiness (K=10) | 0.955421 |
| Mutation burden prediction R2 | 0.777019 |
| Training time (seconds) | 16.141590 |
| Inference time per patient (ms) | 0.074571 |
| Parameter size (MiB) | 1.441410 |

## Baseline Comparison

| Model | AUROC | AUPRC |
|---|---:|---:|
| Constant baseline | 0.500000 | 0.032298 |
| Gene-frequency baseline | 0.716764 | 0.107365 |
| Adapted MuAt | 0.805010 | 0.184429 |

## Folder Structure

- PCA/: PCA visualization and explained variance
- UMAP/: UMAP visualization
- t-SNE/: t-SNE visualization
- Overfitting/: Training history and generalization analysis
- Quantitative_Metrics/: Numerical evaluation results
- Combined_Results/: Combined evaluation visualizations

## Evaluation Scope and Limitations

This evaluation uses only somatic mutation data.
No RNA expression, clinical, survival or histopathology
data were used.

The results demonstrate masked mutation prediction and
embedding quality, not clinical cancer prognosis performance.

The encoder outperforms the gene-frequency baseline,
but positive-class recall remains limited.

Clustering results do not establish clinically validated
cancer subtypes. The t-SNE projection is exploratory
and was fitted on all patients.

Results are based on a single patient split and random seed.
Statistical significance has not been established.

Patient-level embeddings, patient identifiers and model
checkpoints are excluded from this repository.

## Reference

MuAt:
https://github.com/primasanjaya/muat

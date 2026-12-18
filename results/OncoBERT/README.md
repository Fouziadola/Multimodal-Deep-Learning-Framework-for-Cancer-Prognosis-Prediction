# OncoBERT Feature Extraction — TCGA-BRCA

## Overview
This experiment applies a pretrained OncoBERT model to extract mutation-based feature representations from the TCGA-BRCA breast cancer cohort.

## Dataset
- Primary tumor samples: 985
- Unique patients: 968
- Input genes: 200 (official OncoBERT shared-gene list)
- Patient embeddings: 968 × 128
- Sample embeddings: 985 × 128

## Mutation State Encoding
Each gene is represented by one of three states:

| State | Description |
|---|---|
| 0 | Wild type |
| 1 | Mutated, classified as non-LOF |
| 2 | Predicted loss-of-function (LOF) |

**LOF limitation:** LOF states were approximated using mutation classes, including nonsense, frameshift, splice-site, nonstop, and translation-start-site mutations. These are not original LoGoFunc annotations.

## Feature Extraction Diagnostics

Patient-level embeddings:
- Finite values: 100%
- NaN values: 0
- Infinite values: 0
- Zero vectors: 0
- Active embedding dimensions: 128
- Mean embedding norm: approximately 10.9794
- PCA components explaining 90% variance: 9
- PCA components explaining 95% variance: 16
- Variance explained by PC1: approximately 37.66%
- Variance explained by PC1 and PC2: approximately 65.63%

## Interpretation
The extracted embeddings contain finite, non-zero values across all 128 dimensions. PCA indicates that much of the embedding variance is represented by a smaller number of components.

The high average cosine similarity between uncentered embeddings may reflect a shared embedding direction. It should not be interpreted as evidence of strong patient discrimination.

## Important Clarification
These results describe feature extraction and representation diagnostics. They are **not classification accuracy, survival prediction performance, or evidence of clinical utility**.

Downstream evaluation is required using patient-level train/test separation and appropriate survival metrics, such as the concordance index and time-dependent AUC.

## Files
- `patient_metrics.csv`
- `sample_metrics.csv`
- `OncoBERT_feature_extraction_summary.csv`

Only aggregate feature-evaluation results are included here. Patient-level embedding matrices and identifiers are excluded.

## Model
Pretrained checkpoint:
`oncobert_set_transformer_shared200_dim128.pth`

The extracted representations have 128 dimensions.

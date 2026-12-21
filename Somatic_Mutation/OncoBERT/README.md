
# OncoBERT — Somatic Mutation Encoder

## Experiment Overview

This experiment evaluates an OncoBERT-inspired Transformer
encoder using exclusively somatic mutation data.

## Dataset and Architecture

| Property | Value |
|---|---:|
| Data modality | Somatic mutation |
| Patients | 1073 |
| Input genes | 100 |
| Training patients | 751 |
| Validation patients | 161 |
| Testing patients | 161 |
| Embedding dimension | 128 |
| Transformer layers | 2 |
| Attention heads | 4 |
| Trainable parameters | 295297 |
| Masking ratio | 15% |
| Dropout | 0.2 |
| Random seed | 42 |

## 1. PCA

![PCA](PCA/oncobert_pca.png)

### PCA Explained Variance

![PCA Variance](PCA/oncobert_pca_variance.png)

## 2. UMAP

![UMAP](UMAP/oncobert_umap.png)

## 3. t-SNE

![t-SNE](t-SNE/oncobert_tsne.png)

## 4. Overfitting Analysis

![Overfitting](Overfitting/overfitting_analysis.png)

[Overfitting Metrics](Overfitting/overfitting_metrics.csv)

[Training History](Overfitting/training_history.csv)

## 5. Quantitative Encoder Performance Metrics

| Metric | Value |
|---|---:|
| Encoder | Adapted OncoBERT |
| Number of patients | 1073 |
| Input genes | 100 |
| Embedding dimension | 128 |
| Unique input profiles | 786 |
| Unique embedding rows | 790 |
| Trainable parameters | 295297 |
| Best epoch | 23 |
| Training loss | 1.08813 |
| Validation loss | 1.10938 |
| Test loss | 1.02019 |
| Loss generalization gap | 0.0212437 |
| Training AUPRC | 0.190855 |
| Validation AUPRC | 0.237746 |
| Test AUPRC | 0.175709 |
| Test AUROC | 0.786862 |
| Test Accuracy | 0.956108 |
| Test Balanced Accuracy | 0.59315 |
| Test Precision | 0.266667 |
| Test Recall | 0.205128 |
| Test Positive F1 | 0.231884 |
| Test Macro F1 | 0.604646 |
| Test MCC | 0.211602 |
| Frequency baseline AUPRC | 0.107365 |
| Frequency baseline AUROC | 0.716764 |
| Silhouette Score | 0.535808 |
| Davies-Bouldin Index | 0.764031 |
| Calinski-Harabasz Index | 113.274 |
| PCA explained variance (2D) | 0.938007 |
| PCA components for 95% variance | 3 |
| PCA Trustworthiness | 0.942585 |
| UMAP Trustworthiness | 0.969522 |
| t-SNE Trustworthiness | 0.976719 |
| Training time (s) | 10.3353 |
| Inference time per patient (ms) | 0.0766694 |


## Combined PCA, UMAP and t-SNE

![Combined](Combined_Results/oncobert_projection_comparison.png)

## Confusion Matrix

![Confusion Matrix](Combined_Results/oncobert_confusion_matrix.png)

## ROC and Precision-Recall Curves

![ROC PR](Combined_Results/oncobert_roc_pr_curves.png)

## Baseline Comparison

![Baseline](Combined_Results/oncobert_baseline_comparison.png)

## Projection Trustworthiness

![Trustworthiness](Combined_Results/projection_trustworthiness.png)

## Clustering Visualization

![Clustering](Combined_Results/oncobert_cluster_visualization.png)

## Experimental Limitations

- Only somatic mutation data was used.
- No clinical, RNA-seq, histopathology or survival data was used.
- This is an OncoBERT-inspired adaptation trained from scratch,
  not the official pretrained OncoBERT.
- Results are based on a single patient-level dataset split.
- Identical mutation profiles may produce identical embeddings.
- Clustering does not establish biological or clinical validity.
- Further evaluation across multiple random seeds is required.

## Dataset Source

[Somatic Mutation Dataset](https://github.com/iamahnaf/Multimodal-Breast-Cancer-Prognosis/blob/main/mutations_data.csv)

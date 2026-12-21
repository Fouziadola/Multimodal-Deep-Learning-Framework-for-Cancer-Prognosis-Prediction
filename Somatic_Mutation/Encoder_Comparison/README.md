# OncoBERT vs MuAt: Somatic Mutation Encoder Comparison

## Dataset

- Patients: 1,073
- Somatic mutation genes: 100
- Embedding dimension: 128
- Mutation sparsity: 96.24%

## Quantitative Comparison

| Metric                               |      OncoBERT |          MuAt | Better Encoder   |
|:-------------------------------------|--------------:|--------------:|:-----------------|
| Test loss                            |      1.02019  |      0.987116 | MuAt             |
| Test AUROC                           |      0.786862 |      0.80501  | MuAt             |
| Test AUPRC                           |      0.175709 |      0.184429 | MuAt             |
| Test Accuracy                        |      0.956108 |      0.954037 | OncoBERT         |
| Test Balanced Accuracy               |      0.59315  |      0.610669 | MuAt             |
| Test Precision                       |      0.266667 |      0.267606 | MuAt             |
| Test Recall                          |      0.205128 |      0.24359  | MuAt             |
| Test Positive F1                     |      0.231884 |      0.255034 | MuAt             |
| Test Macro F1                        |      0.604646 |      0.61566  | MuAt             |
| Test MCC                             |      0.211602 |      0.231647 | MuAt             |
| Loss generalization gap              |      0.021244 |      0.053273 | OncoBERT         |
| Silhouette Score                     |      0.535808 |      0.228233 | OncoBERT         |
| Davies-Bouldin Index                 |      0.764031 |      1.4977   | OncoBERT         |
| Calinski-Harabasz Index              |    113.274    |     36.9667   | OncoBERT         |
| PCA explained variance (2D)          |      0.938007 |      0.497106 | OncoBERT         |
| PCA Trustworthiness                  |      0.942585 |      0.822605 | OncoBERT         |
| UMAP Trustworthiness                 |      0.969522 |      0.942278 | OncoBERT         |
| t-SNE Trustworthiness                |      0.976719 |      0.955421 | OncoBERT         |
| Trainable parameters                 | 295297        | 377857        | OncoBERT         |
| Training time (s)                    |     10.3353   |     16.1416   | OncoBERT         |
| Inference time per patient (ms)      |      0.076669 |      0.074571 | MuAt             |
| Mutation burden Test R2              |      0.673703 |      0.777019 | MuAt             |
| Mutation burden Test MAE             |      0.598152 |      0.455036 | MuAt             |
| Mutation burden Test RMSE            |      0.745229 |      0.616051 | MuAt             |
| Mutation burden Spearman Correlation |      0.755123 |      0.79178  | MuAt             |

## Performance Visualization

![Encoder Comparison](encoder_comparison.png)

## Overall Performance

- MuAt: 14/25 metrics
- OncoBERT: 11/25 metrics

## Conclusion

Adapted MuAt achieved better masked mutation prediction
performance, with an AUROC of 0.8050, AUPRC of 0.1844,
and positive F1-score of 0.2550, compared with OncoBERT's
0.7869, 0.1757, and 0.2319, respectively.

MuAt also demonstrated better mutation burden prediction
(R2 = 0.7770 versus 0.6737).

OncoBERT performed better in clustering, dimensionality
reduction, projection trustworthiness, generalization gap,
model size, and training efficiency.

Overall, MuAt is provisionally preferred for somatic
mutation feature extraction because predictive performance
and mutation information retention are prioritized.

## Selected Encoder

**Adapted MuAt**

## Limitations

Both encoders are adaptations trained from scratch,
not official pretrained models.

The evaluation is based on a single split and random seed.
Exact patient split equivalence remains unverified.
Statistical significance has not been established.
Metric wins are descriptive and not equally important.
Higher PCA explained variance indicates compactness,
not necessarily superior predictive quality.
The inference time difference is negligible.

Clinical prognosis performance has not yet been evaluated.

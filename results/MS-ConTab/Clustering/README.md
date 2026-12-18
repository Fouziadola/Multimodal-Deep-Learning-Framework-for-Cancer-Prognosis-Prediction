
# MS-ConTab Clustering Results

## Dataset
TCGA-BRCA somatic mutation data.

## Encoders
1. Gene-level TabNet
2. Combined MS-ConTab
3. Chromosome-level TabNet

## Best Clustering Results

| Encoder | Clusters | Silhouette | Davies-Bouldin | Calinski-Harabasz |
|---|---:|---:|---:|---:|
| Gene-level TabNet | 2 | 0.3219 | 2.2481 | 155.433197 |
| Combined MS-ConTab | 2 | 0.2328 | 2.7119 | 118.846100 |
| Chromosome-level TabNet | 2 | 0.2045 | 2.5382 | 143.172104 |

## Findings

Gene-level TabNet achieved the highest Silhouette score,
lowest Davies-Bouldin index, and highest Calinski-Harabasz
score among the three representations at k=2.

Combined MS-ConTab did not improve clustering over the
gene-level representation.

## Evaluation Metrics
- Silhouette: Higher is better.
- Davies-Bouldin: Lower is better.
- Calinski-Harabasz: Higher is better.

These are unsupervised clustering metrics, not classification
accuracy or survival prediction.

## Files
- clustering_results.csv
- clustering_comparison.png
- README.md

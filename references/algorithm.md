# Ward algorithm notes

## Train-only embedding

After Train-only orientation, each factor is represented by the concatenation of its time-standardized IC and spread curves:

```text
z(x_t) = (x_t - mean(x)) / std(x, ddof=0)
X_i = [z(IC_i), z(spread_i)]
```

Optional layer columns affect quality only. Zero-variance channels become zero vectors and are disclosed in method metadata.

## Ward objective

For clusters A and B with centroids `mu_A` and `mu_B`, Ward chooses the merge minimizing

```text
Delta(A,B) = |A||B| / (|A|+|B|) * ||mu_A - mu_B||²
```

This definition requires Euclidean coordinates. Passing `1-correlation` or another arbitrary distance directly to Ward would change the mathematics and is intentionally unsupported.

## Representative

Robust quality uses weighted percentiles of median/worst annual ICIR, median/worst annual spread ratio, and layer monotonicity. Euclidean centrality ranks negative distance to the cluster centroid. The retained original factor maximizes `.80 quality + .20 centrality`, with factor ID as tie-break.

## Failure, complexity, and implementation

All fitting is Train-only. Malformed keys, non-finite embeddings, incomplete curves without explicit imputation, and non-empty/unsafe output paths fail. Embedding storage is `O(NT)`; the SciPy hierarchy is quadratic-scale in N. Ward is appropriate for variance-compact Euclidean groups; complete/average linkage is preferable when a declared pairwise correlation distance is the intended geometry.

| File | Responsibility |
|---|---|
| `scripts/run_ward.py` | CLI entrypoint |
| `scripts/curve_runtime.py` | Train audit, orientation, quality, outputs |
| `scripts/hierarchical_methods.py` | z-score embedding, Ward linkage, tree cut |
| `scripts/ranked_factor_output.py` | QuantSkills envelope |

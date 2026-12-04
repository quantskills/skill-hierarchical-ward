# Hierarchical Ward Factor Selection

[Simplified Chinese](README.md) | English

`skill-hierarchical-ward` is an independent QuantSkills Community Project. Select representative factors with train-only Ward hierarchical clustering on a Euclidean-compatible embedding.

## Scope

- Use when an agent needs variance-minimizing hierarchical clustering of factor embeddings.
- Do not apply Ward linkage directly to an arbitrary non-Euclidean precomputed distance matrix.
- Valid and OOS or holdout data must follow the freeze and leakage rules in `SKILL.md`.

## Method

Ward is an agglomerative method that chooses the merge with the smallest increase in within-cluster sum of squares. It requires Euclidean feature geometry and must not be applied directly to an arbitrary precomputed correlation distance. This implementation uses only Train-period, direction-oriented IC and layer-spread curves, z-scores each factor through time, concatenates both channels, and runs Ward linkage.

Optional `layer_N` columns contribute to robust quality and layer-monotonicity scores, but the current Ward geometry uses IC and layer spread. Zero-variance curves map to zero vectors, and their count is recorded as `zero_variance_factors`.

## Train-only processing and representatives

1. Validate dates, factor IDs, duplicate keys, curve completeness, and any frozen manifest.
2. Reorient negative factors using Train mean IC.
3. Standardize IC and layer spread independently through time for each factor.
4. Pass only finite Euclidean features to Ward linkage.
5. Select a real representative with `0.80 × robust quality + 0.20 × Euclidean centrality`.
6. Valid and OOS never affect scaling, hierarchy, tree cutting, or representatives.

## Parameters and outputs

| Parameter | Meaning |
|---|---|
| `--n-clusters` | Predeclared Ward cluster count; may be repeated |
| `--manifest` | Optional frozen factor universe |
| `--impute-missing` | Explicit Train-median imputation |
| `--random-state` | Common audit field; Ward linkage itself is deterministic |

Outputs include `ranked_factor_set.json`, `cluster_assignments.csv`, `train_embedding.npy`, `linkage.npy`, `method_metadata.json`, and `audit_receipt.json`.

## Uses and limitations

- Useful when minimizing within-cluster variance is the desired geometry.
- Euclidean structure depends on preprocessing and the Train interval.
- Constant or duplicate vectors may produce zero-distance merges.
- Requires a predeclared cluster count and is not Ward on arbitrary correlation distance.
- Statistical clusters do not establish economic causality or OOS efficacy.

## Research disclosure

- Data source: use only public data, user-provided local data, or material the user has the right to use, and record provenance.
- Assumptions: state time semantics, universe construction, factor direction, missing-value handling, and label availability.
- Parameters: persist thresholds, seeds, split boundaries, preprocessing, and method settings.
- Limitations: disclose sample dependence, instability, approximations, missingness, and untested regimes.
- Risk boundary: all artifacts are for quantitative research and education only.

## Current status

- Catalog: `02.factor-selection`
- Workflow: `factor-screening`
- Validation: `runnable`
- License: `GPL-3.0-only`

The repository contains an execution-tested Python CLI, independent dependencies, a synthetic fixture generator, and pytest smoke tests.

## Runnable implementation

```bash
python -m pip install -r requirements.txt
python scripts/run_ward.py \
  --curves /path/to/train_curves.csv \
  --n-clusters 20 \
  --output-dir /path/to/output \
  --train-start 2020-01-01 \
  --train-end 2023-12-31
python -m pytest -q
```

The primary structured output is `ranked_factor_set.json` using the `ranked-factor-set` 1.0.0 profile. Additional artifacts provide method-specific audit evidence.

## Entrypoints

- `SKILL.md`: canonical Skill instructions and QuantSkills frontmatter.
- `references/protocol.md`: temporal boundary, input audit, and output acceptance contract.
- `references/source_boundary.md`: data, licensing, privacy, and research-risk boundary.

## Disclaimer

This project is for quantitative research and education only. It is not investment advice, a return guarantee, or production approval.

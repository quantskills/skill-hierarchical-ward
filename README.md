# Hierarchical Ward Factor Selection

简体中文 | [English](README.en.md)

`skill-hierarchical-ward` 是一个独立的 QuantSkills Community Project，用于执行 `Hierarchical Ward Factor Selection` 方法，并按冻结的时间边界输出可审计的研究结果。

## 适用边界

- 适用于：使用本仓库声明的 `Hierarchical Ward Factor Selection` 方法处理本地因子面板。
- 方法专属的排除条件和失败规则见 `SKILL.md`。
- Valid 和 OOS/holdout 不得违反 `SKILL.md` 中的冻结与防泄漏规则。

## 技术流程与输入契约

```mermaid
flowchart LR
 A[Train 曲线] --> B[校验与方向统一]
 B --> C[IC / spread 分别按时间 z-score]
 C --> D[拼接欧氏 embedding]
 D --> E[Ward 层次树]
 E --> F[按冻结 K 切树]
 F --> G[质量 80% + 中心性 20%]
 G --> H[真实代表因子与审计产物]
```

输入支持 CSV/Parquet 长表，必需列为 `date`、`factor`、`ic`、`layer_spread`；可选 `layer_N` 仅参与分层单调性质量评分，不进入当前 Ward 几何。默认拒绝重复键、非法日期、非有限值和不完整 Train 曲线；`--impute-missing` 才启用 Train 中位数填补，manifest 可冻结候选全集。

Ward 的合并代价为：

```text
Delta(A,B) = |A||B| / (|A|+|B|) * ||mu_A - mu_B||²
```

因此它要求欧氏特征，不能把任意预计算相关距离直接交给 Ward。

## 方法原理

Ward 是凝聚层次聚类方法，每次选择使簇内平方误差增量最小的合并。它要求欧氏特征空间，不能直接用于任意预计算相关距离。本实现只使用训练期、方向统一后的 IC 与 layer-spread 曲线：分别沿时间维做逐因子 z-score，再拼接成欧氏向量并运行 Ward linkage。

可选 `layer_N` 列用于稳健质量和分层单调性评分，但当前 Ward 聚类几何由 IC 与 layer spread 决定。零方差曲线会映射为零向量，并在方法元数据中记录 `zero_variance_factors` 数量。

## 训练期处理与代表因子

1. 严格校验日期、因子 ID、重复键、曲线完整性和冻结 manifest。
2. 负向因子依据 Train 平均 IC 统一方向。
3. IC 和 layer spread 各自按因子的时间序列标准化。
4. Ward 仅接收有限的欧氏特征矩阵。
5. 每簇按 `0.80 × 稳健质量 + 0.20 × 欧氏中心性` 选择真实代表因子。
6. Valid/OOS 不参与标准化、树构造、切树或代表选择。

## 标准化、代表因子与复现

对每个因子的 IC 和 spread 时间序列分别计算 `z=(x-mean)/std(ddof=0)`，再拼接为 `[z(IC), z(spread)]`。零方差通道映射为零向量，其数量记录在 `zero_variance_factors`，不会静默产生 NaN。

每簇按 `0.80 × robust_quality + 0.20 × Euclidean centrality` 选择原始真实因子；质量综合年度 ICIR、spread ratio 和可选分层单调性，中心性奖励更接近簇质心的因子。并列按因子 ID 打破。多个 K 分别输出到 `k_<K>/`，Valid/OOS 不参与 K 选择。

## 关键参数与输出

| 参数 | 含义 |
|---|---|
| `--n-clusters` | 预先冻结的 Ward 簇数，可重复传入 |
| `--manifest` | 可选冻结候选因子清单 |
| `--impute-missing` | 是否允许 Train 中位数填补 |
| `--random-state` | 通用审计字段；Ward linkage 本身确定 |

输出包括 `ranked_factor_set.json`、`cluster_assignments.csv`、`train_embedding.npy`、`linkage.npy`、`method_metadata.json` 和 `audit_receipt.json`。

## 适用场景与限制

- 适合希望最小化簇内方差、形成相对均衡因子簇的任务。
- 欧氏几何依赖标准化方法和训练区间。
- 多个常量或重复向量可能产生零距离合并。
- 必须预先给定簇数，且 Ward 结果不能解释为任意相关距离上的聚类。
- 统计聚类不能证明因子的经济因果关系或 OOS 有效性。

## 研究披露

- 数据来源：仅使用公开数据、用户提供的本地数据或用户有权使用的材料，并记录数据血缘。
- 假设：明确时间语义、股票池、因子方向、缺失值和标签可用性。
- 参数：保存阈值、随机种子、时间切分、预处理和方法设置。
- 限制：披露样本依赖、不稳定性、近似计算、数据缺失和未覆盖的市场环境。
- 风险边界：所有产物仅用于量化研究与教育。

## 当前状态

- Catalog: `02.factor-selection`
- Workflow: `factor-screening`
- Validation: `runnable`
- License: `GPL-3.0-only`

当前仓库包含经过 smoke 测试的 Python CLI、独立依赖、合成示例和 pytest 测试。

## 可运行实现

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

核心结构化输出为 `ranked_factor_set.json`，其 Profile 为 `ranked-factor-set` 1.0.0；其余文件用于方法审计与复现。

## 入口

- `SKILL.md`：权威 Skill 指令和 QuantSkills frontmatter。
- `references/algorithm.md`：公式、欧氏假设、复杂度和实现映射。
- `references/protocol.md`：时间边界、输入审计和输出验收。
- `references/source_boundary.md`：数据、许可证、隐私和研究风险边界。

## 声明

本项目仅用于量化研究与教育，不构成投资建议、收益保证或生产上线批准。

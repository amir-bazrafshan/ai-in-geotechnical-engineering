# AI in Geotechnical Engineering · Datasets

Course datasets for regression, classification and data preparation. Click a filename to preview it on GitHub or **CSV** to open the raw data. For large files, use the raw link directly.

| Dataset | Rows | Suggested exercise | Inputs | Target | Raw file |
|---|---:|---|---|---|---|
| [slope_stability.csv](./slope_stability.csv) | See below | Slope stability · Random forest classification or regression | 14 | `StabilityStatus` **or** `FactorOfSafety` | [CSV](https://raw.githubusercontent.com/amir-bazrafshan/ai-in-geotechnical-engineering/main/datasets/slope_stability.csv) |
| [concrete_slump.csv](./concrete_slump.csv) | 103 | Concrete workability · Multi-output regression | 7 | Slump, flow and 28-day compressive strength | [CSV](https://raw.githubusercontent.com/amir-bazrafshan/ai-in-geotechnical-engineering/main/datasets/concrete_slump.csv) |
| [concrete_strength.csv](./concrete_strength.csv) | 1,030 | Concrete strength · Linear regression | 8 | `Concrete compressive strength(MPa)` | [CSV](https://raw.githubusercontent.com/amir-bazrafshan/ai-in-geotechnical-engineering/main/datasets/concrete_strength.csv) |
| [gene_expression.csv](./gene_expression.csv) | 3,000 | Binary classification · Logistic regression or KNN | 2 | `Cancer Present` | [CSV](https://raw.githubusercontent.com/amir-bazrafshan/ai-in-geotechnical-engineering/main/datasets/gene_expression.csv) |
| [dirty_dataset.csv](./dirty_dataset.csv) | 10,000 | Transaction data · Audit missing values, duplicates and inconsistent formats | 6 columns | No fixed target | [CSV](https://raw.githubusercontent.com/amir-bazrafshan/ai-in-geotechnical-engineering/main/datasets/dirty_dataset.csv) |

## Load a dataset in Python or Google Colab

```python
import pandas as pd

base = "https://raw.githubusercontent.com/amir-bazrafshan/ai-in-geotechnical-engineering/main/datasets/"
df = pd.read_csv(base + "slope_stability.csv")
df.columns = df.columns.str.strip()
print(df.shape)  # rows, columns
print(df.head())
```

## Slope stability exercise

Use `df.shape[0]` to check the row count. For classification, predict `StabilityStatus` (Stable, Marginal or Failure). For regression, predict `FactorOfSafety`. Exclude both outcome columns from the inputs to prevent target leakage. Exclude `SlopeID` because it is an identifier.

```python
X = df.drop(columns=["SlopeID", "FactorOfSafety", "StabilityStatus"])
y = df["StabilityStatus"]
print(y.value_counts(dropna=False))
```

Encode categorical inputs before fitting a scikit-learn random forest. Fit preprocessing on the training split only.

## Data use

These exercises are for teaching, not engineering design or clinical decisions. The repository links identify the course copies, not necessarily the original sources. Check provenance and reuse terms before redistribution.

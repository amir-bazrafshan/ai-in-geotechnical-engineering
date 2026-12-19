# Artificial Intelligence in Geotechnical Engineering

**Amir Bazrafshan Moghaddam**  
Assistant Professor, Department of Civil Engineering  
Shahrood University of Technology

[Browse datasets](./datasets/) · [Read the dataset guide](./datasets/README.md)

This repository provides datasets and Python examples for studying machine learning in geotechnical engineering. The slope stability exercise uses the same observations to answer two engineering questions: **What is the factor of safety?** (regression) and **Which stability class describes the slope?** (classification).

## Course datasets

| Dataset | Suggested exercise |
| --- | --- |
| [Slope stability](./datasets/slope_stability.csv) | Compare decision trees and random forests for slope classification or factor-of-safety prediction. |
| [Concrete strength](./datasets/concrete_strength.csv) | Predict compressive strength from mix proportions and concrete age. |
| [Concrete slump](./datasets/concrete_slump.csv) | Predict slump and flow from the concrete mix. |
| [Data cleaning](./datasets/dirty_dataset.csv) | Inspect missing values, duplicates and inconsistent data formats. |
| [Gene expression](./datasets/gene_expression.csv) | Practice binary classification with logistic regression or k-nearest neighbors. |

## Getting started with Python

Run the following example in Google Colab or a Python environment with `pandas` installed. It reads the CSV directly from GitHub without a manual download.

```python
import pandas as pd

base_url = (
    "https://raw.githubusercontent.com/"
    "amir-bazrafshan/ai-in-geotechnical-engineering/main/datasets/"
)
df = pd.read_csv(base_url + "slope_stability.csv")
df.columns = df.columns.str.strip()

print(df.shape)
print(df.head())
print(df["StabilityStatus"].value_counts(dropna=False))
```

To explore another dataset, replace `slope_stability.csv` with its filename and omit the last line, which uses a column specific to slope stability.

## First exercise: slope stability

1. Inspect the distribution of `StabilityStatus`. Which class has the fewest examples?
2. Set `StabilityStatus` as the classification target. Exclude identifiers and both `StabilityStatus` and `FactorOfSafety` from the input features. The factor of safety may reveal the class label.
3. Use the same stratified training and test split for both a decision tree and a random forest. Fit preprocessing steps on the training data only.
4. Compare the confusion matrices and macro-F1 scores. Which model misses fewer slopes labeled `Failure`?

For a regression exercise, keep the same input features and use `FactorOfSafety` as the target instead.

## Data use and reproducibility

These materials are intended for classroom exercises, not engineering design or clinical decisions. Check each dataset's original source and reuse terms before redistributing it. For reproducible coursework, record the Git commit used for the data, the software versions and the random seed.

# Adult income classification

Exam mini project, Machine Learning (PB Software Development, autumn 2026).

Predicts whether a person earns more than 50K a year from the UCI Adult (Census Income) dataset, and compares Random Forest with Histogram-Based Gradient Boosting. Covers data preparation, fine-tuning with grid search and evaluation on the official test set.

The dataset is from https://archive.ics.uci.edu/dataset/2/adult

## Results
Both models were tuned with GridSearchCV (5-fold cross-validation, F1) and used once on the official test set (16,281 rows).

| Model | Test accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Random Forest | 0.830 | 0.603 | 0.813 | 0.693 |
| Histogram-Based Gradient Boosting | 0.835 | 0.607 | 0.857 | 0.710 |

HGB scored higher on all four test metrics. It found 170 more people above 50K and produced 82 more false positives than Random Forest. See section 6 of the notebook for the comparison.

## Run
Requires Python 3.12 and [uv](https://docs.astral.sh/uv/).

```
uv sync
uv run jupyter notebook adult_income.ipynb
```

The notebook downloads the data into `data/` on first run.

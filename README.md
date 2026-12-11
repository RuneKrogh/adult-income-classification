# Adult income classification

Exam mini project, Machine Learning (PB Software Development, autumn 2026).

Predicts whether a person earns more than 50K a year from the UCI Adult (Census Income) dataset, and compares Random Forest with Histogram-Based Gradient Boosting. Covers data preparation, fine-tuning with grid search and evaluation on the official test set.

The dataset is from http://archive.ics.uci.edu/ml/datasets/Adult

## Run
Requires Python 3.12 and [uv](https://docs.astral.sh/uv/).

```
uv sync
uv run jupyter notebook adult_income.ipynb
```

The notebook downloads the data into `data/` on first run.

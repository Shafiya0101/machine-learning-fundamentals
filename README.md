# Machine Learning Tasks

A set of supervised-learning notebooks covering regression and classification,
organized into Basic, Intermediate, and Advanced tiers. Each notebook loads a
dataset, trains a model with scikit-learn, and evaluates it with the appropriate
metrics and plots.

## Repository structure

```
ml-internship-tasks/
├── basic/
│   └── Basic_Tasks_1_and_2.ipynb
├── intermediate/
│   ├── Intermediate_Task_1.ipynb
│   └── Intermediate_Task_2.ipynb
├── advanced/
│   ├── Advanced_Task_1.ipynb
│   └── Advanced_Task_2.ipynb
├── data/                 # place datasets here (not tracked – see below)
├── requirements.txt
└── README.md
```

## Tasks overview

| Notebook | Dataset | Model | What it demonstrates |
|---|---|---|---|
| `basic/Basic_Tasks_1_and_2.ipynb` | Boston Housing | Linear Regression | Missing-value check, feature scaling, train/test split, regression metrics (MSE ≈ 24.29, R² ≈ 0.67) |
| `intermediate/Intermediate_Task_1.ipynb` | Telco Customer Churn | Logistic Regression | Label encoding, ROC/AUC, coefficient & odds-ratio interpretation |
| `intermediate/Intermediate_Task_2.ipynb` | Iris | Decision Tree (pruned, `max_depth=3`) | Multiclass classification, tree visualization |
| `advanced/Advanced_Task_1.ipynb` | Boston Housing | Random Forest Classifier | Binning a continuous target into classes, feature importances |
| `advanced/Advanced_Task_2.ipynb` | Iris (built into scikit-learn) | SVM (linear vs RBF) | Kernel comparison, ROC curves, decision-boundary plots |

## Datasets

The notebooks read the following CSV files. They are **not** included in this
repository — download them and put them in the `data/` folder (or update the
file paths at the top of each notebook):

- **Boston Housing** – `4) house Prediction Data Set.csv` (used by the Basic and Advanced Task 1 notebooks)
- **Telco Customer Churn** – `churn-bigml-80.csv` and `churn-bigml-20.csv` (Intermediate Task 1)
- **Iris** – `1) iris.csv` (Intermediate Task 2)

`Advanced_Task_2.ipynb` uses the Iris dataset bundled with scikit-learn, so it
needs no external file.

> Note: the notebooks currently load the CSVs from the working directory (and in
> some cases were written for Google Colab). If you run them locally, adjust the
> paths to point at `data/`.

## Setup

```bash
# (optional) create a virtual environment
python -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate

pip install -r requirements.txt
jupyter notebook
```

Then open any notebook and run the cells top to bottom.

## Requirements

See `requirements.txt` — pandas, numpy, scikit-learn, matplotlib, and seaborn.

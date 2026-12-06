# Breast Cancer Prediction

Predicts whether a breast cancer patient needs **radiation therapy** (`Irradiat`: yes/no) from clinical attributes, using Logistic Regression. Includes exploratory data analysis, a baseline model, a class-balanced model, and predictions for a held-out test file.

> **Disclaimer:** This is an educational project on a small public dataset (273 training rows). It is not validated for clinical use.

## Repository structure

| Path | Description |
|---|---|
| `Breast_Cancer_Prediction.ipynb` | Full analysis: EDA, encoding, model training, evaluation, predictions |
| `data/Train_Breast_Cancer.csv` | Training data (273 patients, includes target `Irradiat`) |
| `data/Test_Breast_Cancer.csv` | Test data (10 patients, `Irradiat` blank) |
| `predictions.csv` | Model predictions for the test patients (`1`/`yes` = therapy, `0`/`no` = no therapy) |
| `presentation/BREAST_CANCER.pptx` | Project slides |
| `requirements.txt` | Python dependencies |

## Dataset

Attributes: `Class` (recurrence / no-recurrence), `Age`, `Menopause` (`lt40`, `ge40`, `premeno`), `Tumor-size`, `Inv-nodes`, `Node-caps`, `Deg-malig` (1-3), `Breast` (left/right), `Breast-quad`, and the target `Irradiat`.

## Method

1. EDA with count plots, box plot, pair plot and histograms.
2. Missing values: `?` in `Node-caps` / `Breast-quad` and blank `Inv-nodes` in the test file are filled with the training-set most frequent value (no test rows are dropped).
3. Categorical columns are label-encoded with encoders fitted on the training data only, then reused for the test data.
4. 70/30 stratified train/validation split (`random_state=42`).
5. Logistic Regression, plus a `class_weight='balanced'` version because only ~22% of patients received radiation.

## Results (validation set, 82 patients)

| Model | Accuracy | Recall (therapy = yes) |
|---|---|---|
| Logistic Regression (baseline) | 0.77 | 0.17 |
| Logistic Regression (balanced) | 0.71 | 0.56 |

The baseline's accuracy is driven by the majority "no therapy" class; the balanced model catches many more therapy cases at the cost of overall accuracy. `predictions.csv` uses the balanced model.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook Breast_Cancer_Prediction.ipynb
```

Run the notebook from the repository root so the `data/` paths resolve.

## Citation

This breast cancer domain was obtained from the University Medical Centre, Institute of Oncology, Ljubljana, Yugoslavia. Thanks go to M. Zwitter and M. Soklic for providing the data. Please include this citation if you plan to use this database.

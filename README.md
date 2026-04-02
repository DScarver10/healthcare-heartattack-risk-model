# heartattack-risk-model

Predict heart attack risk using a transparent, notebook-first machine learning workflow focused on direct pandas, seaborn, and scikit-learn analysis.

## Problem Statement

This project analyzes patient-level lifestyle and health indicators to estimate whether an individual is labeled as high risk for a heart attack. The goal is to demonstrate a clear analyst-style workflow: inspect the raw data, make explicit cleaning decisions, explore patterns, train a simple baseline model, and explain the final model in plain language.

## Dataset Description

- Source: `data/heart_attack_prediction_dataset.csv`
- Unit of analysis: one patient record
- Rows and columns: 8,763 rows and 26 columns
- Target variable: `Heart Attack Risk`
- Key features: age, cholesterol, blood pressure, diabetes, smoking, obesity, exercise, diet, triglycerides, sleep, and activity indicators
- Important caveat: this appears to be a synthetic-style educational dataset, so findings should be presented as portfolio analysis rather than clinical evidence

## Project Structure

```text
heartattack-risk-model/
|-- README.md
|-- requirements.txt
|-- data/
|   `-- heart_attack_prediction_dataset.csv
|-- notebooks/
|   |-- 01_data_loading_and_inspection.ipynb
|   |-- 02_cleaning_preprocessing_and_eda.ipynb
|   |-- 03_modeling_and_validation.ipynb
|   `-- 04_explainability_and_conclusion.ipynb
|-- src/
|   |-- __init__.py
|   `-- optional_refactor_note.md
|-- models/
|-- reports/
|   |-- figures/
|   |-- tables/
|   `-- summary.md
`-- prompts/
    `-- project_scaffold_prompt.md
```

## Workflow Summary

1. Load the raw data and profile the dataset.
2. Document the target distribution and data quality observations.
3. Parse blood pressure, remove identifiers, and define an analysis-ready table.
4. Explore patterns using direct pandas and seaborn code.
5. Train a baseline model and a small comparison set.
6. Apply light feature engineering and threshold tuning to improve the main model workflow.
7. Evaluate classification performance and explain the final model.
8. Summarize findings, limitations, and next steps.

## Methods Summary

- Problem type: binary classification
- Train/test split: stratified 80/20 split
- Cross-validation strategy: stratified k-fold on the training set
- Baseline model: logistic regression
- Comparison model: random forest, with dummy classifier as a naive reference
- Preprocessing approach: direct notebook cleaning plus sklearn pipeline preprocessing
- Feature engineering: split blood pressure into systolic and diastolic values, then add a few simple derived features such as pulse pressure and a lifestyle risk score
- Model improvement techniques: class weighting and decision-threshold tuning for the main logistic model

## Evaluation Summary

Core metrics used in this project:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrix

## Explainability Summary

The primary interpretation path uses logistic regression coefficients and a permutation-importance check on held-out data. This keeps the explanation simple and portfolio-friendly.

## Limitations

- The dataset appears educational or synthetic rather than clinically validated.
- The project demonstrates workflow and model interpretation, not medical decision support.
- Some variables may be weak predictors or behave differently in real-world populations.
- Threshold tuning is included, but broader hyperparameter tuning and calibration are still limited in this first pass.
- Model performance remains close to random, which suggests limited signal in the available features or possible label-construction issues.
- Some geographic fields may reflect how the dataset was generated rather than medically meaningful differences in patient risk.
- The engineered features are simple and interpretable, but they are still lightweight proxies rather than validated clinical risk factors.

## Next Steps

- Test a small logistic-regression hyperparameter search, especially regularization strength, to see whether performance is stable across folds.
- Compare calibrated probabilities and threshold choices for different use cases such as screening-focused recall versus precision-focused follow-up.
- Reduce or remove potentially noisy geographic variables and re-evaluate whether they help or hurt generalization.
- Replace or extend this dataset with a more credible cardiovascular dataset to improve both signal quality and portfolio strength.
- If stronger data becomes available, add more clinically grounded features such as diagnosis history, medication detail, lab results, or longitudinal patient information.

## How to Run

1. Create and activate a virtual environment.
2. Install dependencies with `pip install -r requirements.txt`.
3. Run the notebooks in order from `01` to `04`.

## Portfolio Relevance

This project demonstrates:
- structured exploratory analysis
- practical tabular modeling workflow
- clear feature engineering decisions
- model evaluation and interpretation
- reproducible project organization

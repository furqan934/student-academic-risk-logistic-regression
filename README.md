# Student Academic Risk Prediction with Logistic Regression

This project explores how student demographic, academic, and extracurricular
information can be used to study academic outcomes with logistic regression.
The current work is an initial problem-definition and exploratory data analysis
(EDA) notebook; a trained risk-prediction model and end-to-end pipeline have
not yet been implemented.

## Current notebook

[`notebooks/01_problem_and_eda.ipynb`](notebooks/01_problem_and_eda.ipynb) loads
the student dataset and begins the EDA by checking its structure, summary
statistics, missing values, and numeric-feature distributions. The notebook
also outlines future topics, including logistic regression fundamentals,
preprocessing, gradient descent, regularization, threshold selection, model
evaluation, coefficient interpretation, and error analysis.

## Dataset

The project uses [`data/students.csv`](data/students.csv), which contains 2,392
student records and these columns:

| Column | Description |
| --- | --- |
| `StudentID` | Student identifier |
| `Age` | Student age |
| `Gender`, `Ethnicity` | Encoded demographic attributes |
| `ParentalEducation`, `ParentalSupport` | Encoded parent education and support |
| `StudyTimeWeekly`, `Absences`, `GPA` | Academic measures |
| `Tutoring`, `Extracurricular`, `Sports`, `Music`, `Volunteering` | Encoded participation indicators |
| `GradeClass` | Encoded grade-class outcome (values 0–4) |

The dataset includes `GradeClass`, but the notebook has not yet defined how
grade classes should map to a binary “at risk” target. That definition must be
made explicit before training or evaluating a binary classifier.

## Setup

Use Python 3.9 or newer. From the repository root, install the packages used
for the notebook:

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn notebook
```

## Run the notebook

From the repository root, start Jupyter in the `notebooks` directory so the
notebook's relative path to the dataset resolves correctly:

```bash
cd notebooks
jupyter notebook 01_problem_and_eda.ipynb
```

Run the notebook cells from top to bottom.

## Repository layout

```text
data/
  students.csv
notebooks/
  01_problem_and_eda.ipynb
models/       # Reserved for model artifacts
results/      # Reserved for evaluation outputs
src/          # Reserved for reusable project code
requirments.txt
```

The `models`, `results`, and `src` directories are currently empty. The
dependency file in the repository is named `requirments.txt`; the setup command
above installs the notebook dependencies directly.

## Planned next steps

- Define and document the academic-risk target from `GradeClass`.
- Build a reproducible preprocessing and train/test evaluation workflow.
- Train and assess a logistic regression classifier, including class-sensitive
  metrics and threshold analysis.
- Interpret model coefficients and review prediction errors.
- Move reusable modeling code into `src/` and save generated artifacts or
  results in their respective directories.

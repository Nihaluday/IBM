# Employee Attrition & Workforce Analytics

An end-to-end HR analytics project using the IBM HR Analytics Employee Attrition dataset. It includes statistical analysis, a class-balanced Logistic Regression model, employee-level risk scores, and an interactive browser dashboard.

## Requirements

- Python 3.10 or later
- The packages listed in `requirements.txt`
- A modern browser

## Run the analysis and model

From this directory, install the Python dependencies and run both pipeline steps:

```powershell
py -m pip install -r requirements.txt
py attrition_analysis.py
py attrition_model.py
```

The analysis script creates `01_dept_attrition.png`. The model script creates `02_model_evaluation.png` and `hr_attrition_enriched.csv`. The model script now carries the original `EmployeeNumber` into the output for watchlist identification; the identifier is not used as a model feature. For older enriched files without this column, the dashboard checks row alignment against the source CSV before using its IDs.

## Run the dashboard locally

Serve this directory over HTTP (the dashboard fetches the scored CSV, so opening the HTML directly as a `file://` URL is not supported):

```powershell
py -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000/dashboard.html](http://127.0.0.1:8000/dashboard.html). Keep the server process running while using the dashboard.

The dashboard loads `hr_attrition_enriched.csv` and uses its employee records and risk scores for the KPI filters, risk distribution, department risk chart, and active-employee watchlist. The watchlist includes only active employees with a predicted risk score greater than 70%. If the scored CSV cannot be loaded or is missing required columns, the dashboard displays an error instead of substituting synthetic employees.

## Project files

- `attrition_analysis.py` — Data cleaning, feature engineering, statistical tests, and department chart.
- `attrition_model.py` — Stratified model training/evaluation and employee risk scoring.
- `dashboard.html` — Interactive workforce analytics dashboard.
- `WA_Fn-UseC_-HR-Employee-Attrition.csv` — Source data.
- `hr_attrition_enriched.csv` — Generated model output consumed by the dashboard.
- `Analysis.md` — Project findings and summary.

## Responsible use

This dataset is historical and does not establish why an individual employee may leave. Risk scores are indicators for aggregate review and supportive, voluntary retention conversations—not a basis for employment decisions. Validate model performance and fairness with current, approved data before any operational use.

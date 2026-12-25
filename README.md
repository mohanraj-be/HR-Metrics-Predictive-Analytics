# HR Metrics & Predictive Analytics — Voluntary Employee Attrition Prediction

An end-to-end, reproducible machine learning project that predicts 12-month voluntary employee attrition risk, identifies key workforce drivers, optimizes decision thresholds for retention ROI, audits subgroup fairness, and generates an executive-grade Word (`.docx`) report.

## Project Structure

```text
Week 4/
├── data/
│   ├── hr_attrition_raw.csv            # Raw simulated HRIS extract (2,418 rows incl. quality issues)
│   └── hr_attrition_cleaned.csv        # Cleaned dataset (2,400 unique employees, leakage removed)
├── scripts/
│   ├── 01_generate_dataset.py          # Reproducible HR dataset generator (seed = 42)
│   ├── hr_features.py                  # Reusable leakage-free HRFeatureEngineer transformer
│   ├── 02_train_and_evaluate.py        # EDA, CV benchmark, GridSearchCV tuning, ROI & fairness audit
│   ├── 03_predict.py                   # Standalone CLI inference & action recommendation tool
│   └── 04_generate_report.py           # Automated Word (.docx) report builder
├── models/
│   ├── best_attrition_model.joblib     # Final tuned scikit-learn Pipeline
│   ├── model_metadata.json             # Model card, hyperparameters, thresholds & metrics
│   └── feature_columns.json            # Expected input feature schema
├── outputs/
│   ├── figures/                        # 13 publication-grade 300-DPI PNG visualizations
│   └── metrics/                        # Audit logs, CV/test tables, ROI sweep & fairness audit CSVs
├── HR_Attrition_Predictive_Analytics_Report.docx   # Final submission report
├── submission_description.txt                      # Portal description (350+ words)
├── requirements.txt
└── README.md
```

## Quick Start

```bash
pip install -r requirements.txt

# 1. Generate the reproducible simulated HRIS dataset
python scripts/01_generate_dataset.py

# 2. Clean data, run EDA, benchmark & tune models, export metrics + 13 figures + model artifact
python scripts/02_train_and_evaluate.py

# 3. Run standalone attrition risk scoring on demo profiles (or pass --input employees.csv)
python scripts/03_predict.py --demo

# 4. Generate the final Word (.docx) report
python scripts/04_generate_report.py
```

## Key Methodology Highlights

- **Data Engineering & Anti-Leakage Controls**: Deduplicates employee records, normalizes string casing/whitespace, remediates impossible data-entry anomalies, removes zero-variance fields (`EmployeeCount`, `StandardHours`, `Over18`), and explicitly drops the post-outcome leakage column (`ExitInterviewScore`).
- **Leakage-Free Feature Engineering**: Implements 9 domain-specific HR risk features (`BurnoutRiskIndex`, `StagnationRatio`, `TenureRatio`, `ManagerStabilityRatio`, `CommuteBurden`, `OverallSatisfaction`, `IsEarlyTenure`, `UnderpaidHighPerformer`, `ExcessWeeklyHours`) inside a custom scikit-learn transformer.
- **Model Selection & Tuning**: Compares 7 model baselines via 5-fold Stratified Cross-Validation and tunes Logistic Regression, Decision Tree, Random Forest, and Gradient Boosting using `GridSearchCV` optimizing ROC-AUC.
- **Business Value & Ethics**: Optimizes decision thresholds for retention program ROI ($42K replacement cost, $2.5K intervention cost, 30% save rate with sensitivity analysis) and performs a subgroup fairness audit across Gender, Age Group, and Department.

> **Note**: This project uses a transparent, domain-calibrated **simulated synthetic dataset** (`seed = 42`) for privacy safety and full reproducibility. Replace `data/hr_attrition_raw.csv` with your organization's HRIS export to retrain on live workforce data.

# Risk Scoring

Take-home assignment on merchant onboarding risk scoring under a 5% manual review capacity limit, built using an 80,000-row sample (2013 to 2017) of the LendingClub Loan Dataset.

## Folder Structure

```text
RiskScoring/
├── data/
│   └── sample_data.csv                 # 80,000-row sample used by the notebook
├── notebooks/
│   └── 01_merchant_risk_scoring.ipynb  # Data audit, modeling, threshold & rule analysis
├── outputs/
│   ├── model_results.csv               # Out-of-time model comparison metrics
│   ├── pr_curve.png                    # Precision-Recall curve (2016-2017 test set)
│   ├── threshold_analysis.png          # Bad rate across Logistic Regression risk deciles
│   └── feature_importance.png          # Top 10 Logistic Regression risk drivers
├── requirements.txt                    # Python packages
├── writeup.md                          # 1-page summary
└── README.md
```

The raw 1.6 GB Kaggle file (`accepted_2007_to_2018Q4.csv`) is not included. `data/sample_data.csv` is already saved in the repo so the notebook runs directly without downloading anything.

## Summary of Results (Test Set: 2016 to 2017)

- **Dataset:** 57,460 resolved loans (20.37% bad rate) after dropping 22,540 unresolved (`Current`/`Late`/`Grace`) rows.
- **Leakage Check:** Removed 4 post-approval columns (`total_pymnt`, `recoveries`, `out_prncp`, `last_pymnt_amnt`).
- **Validation:** Time-based split (Train: 2013–2015, Test: 2016–2017 with 22,306 rows and a 23.09% baseline bad rate).

| Model | PR-AUC | ROC-AUC | Recall @ Top 5% | Precision @ Top 5% | Auto-Approved Bad Rate | Bad Caught (TP) | Good in Review (FP) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** | **0.4006** | **0.7023** | **11.57%** | **53.45%** | **21.49%** | **596** | **519** |
| LightGBM (Default) | 0.3903 | 0.6926 | 11.32% | 52.29% | 21.56% | 583 | 532 |

- **Threshold (Top 5%):** Score cutoff `0.7864` routes 1,115 apps to manual review (`53.45%` hit rate) and lowers the auto-approved bad rate from `23.09%` to `21.49%`. Risk separation runs from `4.84%` (D1) to `48.68%` (D10).
- **Rule Test (`dti > 30` or `int_rate > 20%`):** Flags `18.84%` of apps at `36.55%` precision, dragging `2,186` extra good applicants into review outside Logistic Regression's top 5%.
- **Expected Loss Ranking (`P(bad) * loan_amnt`):** Increases total dollar loss caught in the top 5% queue from `15.63%` to `18.96%`.

## How to Run (VS Code)

This project was built and run in **VS Code** using Python 3 and the VS Code Jupyter extension.

1. Open the project folder in VS Code.
2. Open the integrated terminal and set up the virtual environment:
   ```powershell
   python -m venv venv
   .\venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Open `notebooks/01_merchant_risk_scoring.ipynb` in VS Code.
4. Click **Select Kernel** (top right) and pick the `venv` Python interpreter.
5. Click **Run All**. Cell 1 loads `data/sample_data.csv` directly and regenerates all tables and charts in `outputs/`.
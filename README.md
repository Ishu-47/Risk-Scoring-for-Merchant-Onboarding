# Merchant Onboarding Risk Scoring

Take-home assignment on merchant onboarding risk scoring under a 5% manual review capacity limit, built using an 80,000-row sample (2013 to 2017) of the LendingClub Loan Dataset.

## Folder Structure

```text
cashfree-risk-scoring/
├── data/
│   └── sample_data.csv                 # 80,000-row sample used by the notebook
├── notebooks/
│   └── 01_merchant_risk_scoring.ipynb  # Data audit, modeling, threshold & rule analysis
├── outputs/
│   ├── model_results.csv               # Out-of-time model comparison metrics
│   ├── pr_curve.png                    # Precision-Recall curve (2016-2017 test set)
│   └── threshold_analysis.png          # Bad rate across predicted risk deciles
├── requirements.txt                    # Python packages
├── writeup.md                          # A brief write-up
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

- **Rule Test (`dti > 30` or `int_rate > 20%`):** Flags 18.84% of apps at 36.55% precision, dragging 2,188 extra good applicants into review outside the model's top 5%.
- **Expected Loss Ranking (`P(bad) * loan_amnt`):** Increases total dollar loss caught in the top 5% queue from 14.11% to 18.56%.

## How to Run (VS Code)

This project was built and run in **VS Code** using Python 3 and the VS Code Jupyter extension.

1. Open the `RiskScoring` folder in VS Code.
2. Open the integrated terminal and set up the virtual environment:
   ```powershell
   python -m venv venv
   .\venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Open `notebooks/01_merchant_risk_scoring.ipynb` in VS Code.
4. Click **Select Kernel** (top right) and pick the `venv` Python interpreter.
5. Click **Run All**. Cell 1 will load `data/sample_data.csv` directly and regenerate all tables and plots in `outputs/`.
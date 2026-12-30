# Merchant Onboarding Risk Scoring

## 1. Dataset and Target
I used an 80,000-row sample (2013 to 2017) from the LendingClub Loan Dataset on Kaggle as a stand-in for merchant onboarding, since both require an upfront approve/flag decision with delayed bad outcomes.

I defined the target as binary: `1` for Charged Off or Default, and `0` for Fully Paid, leaving 57,460 resolved loans (11,705 bad and 45,755 good; 20.37% bad rate). I dropped 22,540 unresolved loans (21,491 Current, 656 Late 31–120 days, 273 In Grace Period, 120 Late 16–30 days). The trade-off is maturity bias (newer loans are more likely to still be Current and get dropped) and losing loss severity (a small default counts the same as a large one). With real payment data, I would model expected dollar loss over a fixed window (such as 90-day chargebacks) instead.

## 2. Data Audit: Missing Values and Leakage
Missingness is not random here. For example, `mths_since_last_delinq` is missing for roughly half the rows simply because those applicants have never had a late payment. Median imputation alone would hide that signal, so I added a `has_delinq_history` flag and kept missingness indicators in the pipeline.

Before modeling, I dropped four post-approval leakage columns that would not exist at onboarding: `total_pymnt`, `recoveries`, `out_prncp`, and `last_pymnt_amnt`. These only appear after a loan is funded and enters repayment or default; keeping them inflates offline scores while giving zero value in production.

## 3. Model Results (Out-of-Time Test Set: 2016–2017)
I used a time-based split (Train: 2013–2015; Test: 2016–2017 with 22,306 apps, 5,151 bad, 23.09% baseline bad rate) rather than a random split. I skipped Accuracy (misleading on imbalanced data) and F1 (ignores the 5% manual review cap), focusing instead on PR-AUC, Precision/Recall at the top 5%, and the bad rate inside the auto-approved 95%.

| Model | PR-AUC | ROC-AUC | Recall @ 5% | Precision @ 5% | Auto-Appr Bad Rate | TP | FP |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** | **0.4006** | **0.7023** | **11.57%** | **53.45%** | **21.49%** | **596** | **519** |
| LightGBM (Default) | 0.3903 | 0.6926 | 11.32% | 52.29% | 21.56% | 583 | 532 |

I chose Logistic Regression over default LightGBM because it generalized slightly better out-of-time, runs faster, and is easier to explain to risk reviewers. Risk separation is strictly monotonic across deciles, rising roughly 10x from a 4.84% bad rate in D1 to 48.68% in D10.

## 4. Setting the 5% Threshold
Cutting at the top 5% (score cutoff `0.7864`) sends 1,115 applications to manual review and auto-approves 21,191 (95%).

- **What we get:** Reviewers work a queue with a 53.45% bad rate (more than double the 23.09% baseline), catching 596 bad cases and cutting the auto-approved bad rate from 23.09% to 21.49%.
- **What we give up:** 519 good applicants face review delays, and 4,555 bad cases still enter the auto-approved pool. A 5% onboarding queue is not enough on its own and has to be paired with limits and post-onboarding monitoring.
- **Expected Loss ranking:** Ranking the exact same 5% queue by Expected Loss (`predicted probability × loan_amnt`) instead of raw probability lifts total dollar loss caught from 15.63% to 18.96% (+21.3% relative lift) with no extra reviewer headcount.

## 5. Testing a Hand-Written Rule
I tested a simple rule: flag anything with `dti > 30` or `int_rate > 20%`. It flags 18.84% of all applications (nearly 4x our 5% review capacity) at 36.55% precision (vs. 53.45% for Logistic Regression). While it catches 992 extra bad cases outside the model's top 5%, it drags 2,186 extra good applicants into review. I would tell the risk team to drop it as a standalone queue rule, keep both fields as model features, and reserve hard rules for clear policy bans or sudden fraud spikes.

## 6. What I Don't Trust
- **Selection bias:** The dataset only includes approved loans; we have no outcome data on rejected applicants.
- **Proxy mismatch:** Loan default is usually gradual financial trouble, while merchant fraud is often deliberate (fake stores, mule accounts, quick bust-outs).
- **Drift over time:** The bad rate rose from 20.37% overall to 23.09% in 2016–2017. In production, we need input and score drift alerts rather than waiting weeks for chargebacks to land.
- **Binary labels:** Treating all bads equally ignores exposure size and intermediate levers like daily volume caps or delayed settlements.
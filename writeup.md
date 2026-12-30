# Risk Scoring

## 1. Dataset and Target
I used an 80,000-row sample (2013 to 2017) from the LendingClub Loan Dataset on Kaggle. It is a decent stand-in for merchant onboarding because you have to decide whether to approve or flag an applicant up front, and you only find out later if they go bad.

I defined the target as binary: `1` for Charged Off or Default, and `0` for Fully Paid. This gave me 57,460 resolved loans (11,705 bad and 45,755 good, a 20.37% bad rate).

To get clean labels, I dropped 22,540 unresolved loans (21,491 Current, 656 Late 31–120 days, 273 In Grace Period, and 120 Late 16–30 days). The trade-off here is maturity bias: newer loans are much more likely to still be Current, so they get dropped more often. A binary 0/1 target also treats a small default the same as a huge one. If I had real payment data, I would predict expected dollar loss over a fixed window (like 90-day chargebacks) instead.

## 2. Data Audit: Missing Values and Leakage
Missingness is not random in this dataset. For example, `mths_since_last_delinq` is missing for about half the rows simply because those people have never had a late payment. Filling that with a median would hide useful information, so I added a `has_delinq_history` flag and kept missingness indicators in the pipeline.

Before training anything, I removed four columns that would not exist at onboarding time: `total_pymnt`, `recoveries`, `out_prncp`, and `last_pymnt_amnt`. These only happen after a loan is approved and enters repayment or default. Leaving them in would make the offline score look great while being completely useless in production.

## 3. Model Results (Test Set: 2016 to 2017)
I split the data by time instead of randomly: 2013 to 2015 for training, and 2016 to 2017 for testing (22,306 apps, 5,151 bad, 23.09% baseline bad rate). I skipped Accuracy because it is misleading on imbalanced data, and skipped F1 because it ignores our fixed 5% manual review limit. Instead, I tracked PR-AUC, Precision and Recall at the top 5%, and the bad rate left inside the auto-approved 95%.

| Model | PR-AUC | ROC-AUC | Recall @ 5% | Precision @ 5% | Auto-Appr Bad Rate | TP | FP |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** | **0.4006** | **0.7023** | **11.57%** | **53.45%** | **21.49%** | **596** | **519** |
| LightGBM (Default) | 0.3903 | 0.6926 | 11.32% | 52.29% | 21.56% | 583 | 532 |

I went with Logistic Regression over default LightGBM. It held up slightly better on the 2016–2017 test set, is faster to run, and is easier to explain to a risk team. Looking at the risk deciles, the bad rate climbs steadily from 5.87% in the lowest-risk decile (D1) to 47.33% in the highest-risk decile (D10).

## 4. Setting the 5% Threshold
Cutting at the 95th percentile sends 1,115 applications (5%) to human reviewers and auto-approves 21,191 (95%).

- **What we get:** Reviewers work a queue where 53.45% of cases are actually bad (more than double the 23.09% baseline). We catch 596 bad cases and bring the auto-approved bad rate down from 23.09% to 21.49%.
- **What we give up:** 519 good applicants get delayed by manual review, and 4,555 bad cases still slip into the auto-approved pool. Checking 5% at onboarding is clearly not enough on its own; it has to be paired with limits and post-onboarding monitoring.
- **Ranking by money instead of count:** When I ranked the exact same 5% queue by Expected Loss (`predicted probability × loan_amnt`) instead of raw probability, the share of total dollar loss caught jumped from 14.11% to 18.56% without adding any extra reviewer workload.

## 5. Testing a Hand-Written Rule
I tested a simple rule a risk team might write: flag anything with `dti > 30` or `int_rate > 20%`.

This rule flags 18.84% of all applications, which is nearly four times our 5% review capacity. Its precision is 36.55% (well below the model's 53.45%). Even though it catches 1,032 extra bad cases outside the model's top 5%, it also drags 2,188 extra good applicants into review. I would tell the team to drop this as a standalone queue rule, keep `dti` and `int_rate` inside the model, and only use hard rules for clear policy bans or sudden fraud spikes.

## 6. What I Don't Trust
- **Selection bias:** This dataset only has loans that were already approved. We never see what would have happened to rejected applicants.
- **Proxy mismatch:** Loan default is usually slow financial trouble. Merchant payment fraud is often deliberate (fake stores, mule accounts, quick bust-outs) and happens much faster.
- **Drift over time:** The bad rate climbed from 20.37% overall to 23.09% in the 2016–2017 test set. In production, we would need to watch input and score drift closely instead of waiting weeks for chargebacks to show up.
- **All bads treated equally:** A binary label ignores how much money is at stake and does not account for middle-ground actions like capping daily volume or holding settlements for a few extra days.
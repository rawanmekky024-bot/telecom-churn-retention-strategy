# Telecom Customer Retention Strategy

Final assignment of the University of Tokyo GCI World 2026 course. By Rawan Mekky, November 2026.

Which customer patterns relate to churn, and how could a telecom company act on them? This project goes from data checks to a churn model to a business proposal with a pilot plan.

## What is in the notebook
1. Load and check `Client.csv` and `Record.csv` (100,000 customers, 100 columns), clean them, and handle missing values.
2. Compare customers who stayed with customers who left, and test a few hypotheses.
3. Models: Logistic Regression as a baseline, XGBoost and LightGBM. Selected by cross-validation AUC. The final LightGBM model reaches an AUC of 0.692 on an 18,000-record hold-out set.
4. Decision analysis: a targeting rule chosen on training data and checked on unseen test data.
5. Financial scenarios at 1%, 2% and 3% monthly churn, on the unseen test set: about -$137, +$2,760 and +$5,656 net benefit per month per 100,000 customers.
6. Business proposal: a controlled pilot with a control group and a scale / revise / stop decision.

Main finding: time since the last equipment change is the clearest pattern. Customers in the longest-time group churn more, and this holds across plan-fee groups.

## Limits
- The 49.6% churn share is the sample rate, not the company's true churn rate.
- Financial figures are scenario estimates built on stated assumptions, not observed profit.
- Relationships are correlations, not causes.
- No official data dictionary was provided, so unclear field codes are not interpreted.

## Repo layout
```
notebooks/telecom_churn_analysis.ipynb   full analysis, all cells executed
docs/references.md                       27 references
data/README.md                           where the data comes from
requirements.txt
```

## Run it
Put `Client.csv` and `Record.csv` in `data/` (see `data/README.md`), install `requirements.txt`, and run the notebook top to bottom. It was developed in Google Colab.

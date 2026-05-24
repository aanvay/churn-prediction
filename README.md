## 📊 Project Summary — Customer Churn Prediction

### What We Built
End-to-end ML pipeline to predict which telecom customers are likely to churn,
using the IBM Telco Customer Churn dataset (7,043 customers, 20 features).

### Feature Engineering
| Feature | Description |
|---|---|
| `tenure_group` | Grouped tenure into 4 buckets (0–12, 12–24, 24–48, 48–72 months) |
| `charges_ratio` | Monthly charges ÷ Total charges — spending pattern signal |
| `total_services` | Count of active services per customer |

### Models Trained
- Logistic Regression (baseline)
- Random Forest (100 estimators)
- XGBoost (100 estimators)

### Key Findings
- **Contract type** and **tenure** are the strongest churn predictors
- Month-to-month customers churn at ~3× the rate of annual contract customers
- Early-tenure customers (0–12 months) have the highest churn risk

### Tech Stack
`Python` · `Pandas` · `Scikit-learn` · `XGBoost` · `Imbalanced-learn` · `Matplotlib` · `Seaborn`
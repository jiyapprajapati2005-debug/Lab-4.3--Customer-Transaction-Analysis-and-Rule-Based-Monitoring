# Lab-4.3--Customer-Transaction-Analysis-and-Rule-Based-Monitoring
Tested 3 compliance rules (505 alerts) vs. a Decision Tree on 1,000 synthetic rows, showing the need for hybrid monitoring.

Objective & Dataset Profile

This lab explores Anti-Money Laundering (AML) monitoring by comparing static, rule-based compliance alerts against a Decision Tree machine learning classifier. Because /content/synthetic_customer_transaction_data_1000.csv was not found in the environment, the notebook generated a synthetic dataset of 1,000 transaction records with 12 columns (transaction_id, customer_id, transaction_timestamp, transaction_amount, sender_country, receiver_country, AccountAge, PreviousAlerts, IsHighRiskCountry, TransactionType, Country, and is_suspicious).

Class Distribution & Feature Means

Suspicious vs. Normal: Out of 1,000 transactions, 867 (86.7%) are normal and 133 (13.3%) are flagged as suspicious.
Numerical Averages:
transaction_amount: $152.58 (suspicious) vs. $155.05 (normal)
AccountAge: 60.60 days (suspicious) vs. 59.60 days (normal)
PreviousAlerts: 1.98 (suspicious) vs. 1.96 (normal)
IsHighRiskCountry: 0.13 (suspicious) vs. 0.10 (normal)

Rule-Based Compliance Monitoring
Three static monitoring rules were applied to the dataset:

Rule 1 (High Amount): Transactions above the 95th percentile (> $467.25) generated 50 alerts.
Rule 2 (High-Risk Countries): Transactions involving Country_Y or Country_Z as sender or receiver generated 181 alerts.
Rule 3 (New Account): Transactions occurring within 7 days of a customer's first recorded transaction generated 364 alerts.

Overall, 505 transactions were flagged by at least one rule, resulting in a True Positive Rate of 0.4662 (46.62%) against actual suspicious labels.

Machine Learning Classifier (Decision Tree)
Categorical features (TransactionType, Country) were one-hot encoded, and the dataset was split 70/30 (700 training rows, 300 test rows) using stratified sampling. A DecisionTreeClassifier evaluated on the test set produced:

Confusion Matrix: 223 True Negatives, 37 False Positives, 36 False Negatives, and 4 True Positives
Precision: 0.0976 (9.76%)
Recall: 0.1000 (10.00%)
F1-Score: 0.0988
ROC AUC Score: 0.4788

Note on Results: Because the fallback dataset generated labels randomly without strong underlying correlations to the features, the Decision Tree performed near random guessing (AUC ~0.48). In practice, compliance teams pair explicit rule-based guardrails (for mandatory sanctions and high-risk jurisdictions) with machine learning trained on real, informative behavioral data to balance false alarms and catch complex fraud patterns.

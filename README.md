# Credit Risk Analysis Project

## Project Overview
This project analyzes customer credit card behavior to identify patterns associated with loan default risk.

Using Python, Pandas, and data visualization, the analysis explores customer demographics, repayment behavior, and credit limits to uncover factors linked to default probability.

---

## Objective
The goal of this project is to answer:

- Which customers are more likely to default?
- How does repayment behavior affect future default?
- Are demographics or credit limits related to risk?

---

## Dataset
Dataset used: **Default of Credit Card Clients Dataset**

Source:
https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients

Contains:
- Customer demographics
- Credit limits
- Bill statements
- Repayment history
- Default labels

---

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Key Findings

- Overall default rate is **22.1%**
- Male customers have higher default risk than female customers
- Customers aged **50+** exhibited elevated default rates relative to younger segments
- Lower credit limits are associated with higher default probability
- Repayment delays of **2+ months** strongly predict future default

---

## Business Recommendations

- Flag customers with repayment delays of **2+ months**
- Monitor low-credit-limit customer segments more closely
- Prioritize repayment history in credit risk scoring models

---
## Sample Visualizations

### Default Rate Distribution
![Default Rate](images/age_default_chart.png)

### Repayment Behavior Analysis
![Repayment Behavior](images/repayment_behavior.png)

### Credit Limit Chart
![Credit_Limit](images/credit_limit_chart.png)

### Gender Default Chart
![(Gender Default)](images/gender_default_chart.png)

## Project Structure

```bash
credit-risk-analysis-pandas/
│
├── images/                     # Charts and Visualization
├── README.md                   # Project documentation
├── credit-risk-analysis.ipynb  # Main analysis notebook

```

---

## View Full Notebook
[Open Notebook](./credit-risk-analysis.ipynb)

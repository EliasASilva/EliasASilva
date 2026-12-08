# Elias Silva

Data applied to credit, risk and finance. From pipeline to model to dashboard.

## About

I have worked with data and billing for over 5 years. I am currently a Data and Billing Analyst at SBT, using Oracle ERP Cloud (Receivables/Billing) for billing operations and analysis. I am moving into data for financial services, focusing on credit, risk and investments. I study Data Science at FIAP and I am preparing for the ANBIMA CPA and C-Pro certifications.

## Projects

- **[Credit Scoring](https://github.com/EliasASilva/credit-scoring):** credit risk model (WoE/IV scorecard vs. LightGBM) with an approval policy, API and simulator. Approving 80% of applicants cuts the default rate from 6.7% to 2.6%.
- **Expected Credit Loss** *(planned)*: extends the credit scoring model to estimate expected loss (PD × LGD × EAD) under Brazil's CMN Resolution 4.966.
- **[Fraud Detection](https://github.com/EliasASilva/fraud-detection)**: medallion data pipeline (bronze, silver, gold) with DuckDB and SQL over 6.3M PaySim transactions, XGBoost vs. Isolation Forest with time-based validation and a cost-based alert threshold, MLflow tracking and PSI drift monitoring. Identified and removed data leakage from post-transaction balances; the model prevents 100% of the fraud value vs. 1.1% for the existing rule.
- **[Market Risk (B3)](https://github.com/EliasASilva/market-risk-b3)**: daily automated pipeline (GitHub Actions, DuckDB and SQL in a medallion architecture) that computes VaR and CVaR with three methods, backtested with the Kupiec test and the Basel traffic light. Over 11 years of backtesting, the fat-tailed Monte Carlo model had 27 exceptions against 27.1 expected. Results feed a Power BI dashboard.
- **[Portfolio Allocation](https://github.com/EliasASilva/portfolio-allocation)**: investor suitability with three risk profiles, Markowitz vs. Black-Litterman optimization in R with class and asset limits, a walk-forward backtest and an automated Quarto report for each client. Black-Litterman beat historical-mean Markowitz in all three profiles. Replaced stale Yahoo prices for fixed income with official Brazilian Treasury data.
- **[Invoice Cancellation Analysis (SBT)](https://github.com/EliasASilva/projeto_cancelamentos_anonimo)** *(real-world, anonymized)*: Python pipeline that cleans and consolidates the monthly invoice-cancellation extract and automatically classifies cancellation reasons with business rules plus a scikit-learn text classifier. Feeds a Power BI report with the tax impact and the penalty expected under Brazil's tax reform, replacing a manual monthly process.

## Stack

- **Languages:** Python, SQL, R, VBA
- **Data & ML:** pandas, NumPy, scikit-learn, LightGBM, SHAP
- **Data engineering:** DuckDB, medallion architecture (bronze, silver, gold), GitHub Actions
- **BI & analytics:** Power BI, Excel (advanced)
- **APIs & apps:** FastAPI, Streamlit
- **ERP & business:** Oracle ERP Cloud (Receivables, Billing)
- **Tools:** Git, VS Code, Jupyter

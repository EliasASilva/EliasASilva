# Elias Silva

Data applied to credit, risk and finance. From raw public data to pipeline, model, provisioning and dashboard.

## About

I have worked with data and billing for over 5 years. As a Data and Billing Analyst at SBT, I work with Oracle ERP Cloud (Receivables/Billing) and automate the team's analysis with SQL, Python and Power BI, such as the monthly invoice-cancellation report, which went from a manual process to an automated pipeline with a text classifier.

I am moving into data for financial services: credit risk, market risk and investments. My projects follow how a bank actually works: medallion pipelines with data-quality tests, models validated out of time against a simple baseline, expected credit loss under CMN Resolution 4.966, and the impact of Brazil's tax reform on lending.

I hold a degree in Data Science from FIAP and I am preparing for the ANBIMA CPA and C-Pro certifications.

Portfolio: [eliasasilva.github.io](https://eliasasilva.github.io/?lang=en) · LinkedIn: [in/eliasasilva](https://www.linkedin.com/in/eliasasilva)

## Projects

- **[Credit Portfolio Lakehouse](https://github.com/EliasASilva/credit-portfolio-lakehouse)**: end-to-end credit risk platform on Databricks using Brazil's Central Bank SCR.data. Lakeflow pipeline (bronze, silver, gold) with data-quality expectations, macro data from the BCB API, PD models benchmarked against a persistence baseline with out-of-time validation, and expected credit loss (PD × LGD × EAD) under CMN Resolution 4.966 with three weighted scenarios calibrated on history (R$552.4 billion, 7.1% of the portfolio). Compared with the provisions that 9 major banks report to the Central Bank (IF.data): all institutions together report 6.6%, within the range of the three scenarios (6.5% to 7.7%). Includes 2027–2033 tax-reform scenarios: IBS/CBS pass-through to PF and PJ lending rates, deferred tax assets on provisions under a higher CSLL rate, and a sector stress test on corporate credit. Orchestrated with Databricks Jobs (10 tasks), 29 reconciliation tests, MLflow, Unity Catalog lineage, an AI/BI dashboard and a Genie space.
- **[Credit Scoring](https://github.com/EliasASilva/credit-scoring):** credit risk model (WoE/IV scorecard vs. LightGBM) with an approval policy, API and simulator. Approving 80% of applicants cuts the default rate from 6.7% to 2.6%.
- **[Fraud Detection](https://github.com/EliasASilva/fraud-detection)**: medallion data pipeline (bronze, silver, gold) with DuckDB and SQL over 6.3M simulated transactions (PaySim), XGBoost vs. Isolation Forest with time-based validation and a cost-based alert threshold, MLflow tracking and PSI drift monitoring. Identified and removed data leakage from post-transaction balances; the model prevents 100% of the fraud value vs. 1.1% for the existing rule.
- **[Market Risk (B3)](https://github.com/EliasASilva/market-risk-b3)**: daily automated pipeline (GitHub Actions, DuckDB and SQL in a medallion architecture) that computes VaR and CVaR with three methods, backtested with the Kupiec test and the Basel traffic light. Over 11 years of backtesting, the fat-tailed Monte Carlo model had 27 exceptions against about 27 expected. Results feed a Power BI dashboard.
- **[Portfolio Allocation](https://github.com/EliasASilva/portfolio-allocation)**: investor suitability with three risk profiles, Markowitz vs. Black-Litterman optimization in R with class and asset limits, a walk-forward backtest and an automated Quarto report for each client. Black-Litterman beat historical-mean Markowitz in all three profiles. Replaced stale Yahoo prices for fixed income with official Brazilian Treasury data.
- **[Invoice Cancellation Analysis (SBT)](https://github.com/EliasASilva/sbt-analise-cancelamentos-nf)** *(real-world, anonymized)*: Python pipeline that cleans and consolidates the monthly invoice-cancellation extract and automatically classifies cancellation reasons with business rules plus a scikit-learn text classifier. Feeds a Power BI report with the tax impact and the penalty expected under Brazil's tax reform, replacing a manual monthly process.

## Stack

- **Languages:** Python, SQL (Oracle and SQL Server, window functions), PL/SQL (procedures, triggers, cursors), R, VBA
- **Data engineering:** Databricks (PySpark, Lakeflow declarative pipelines, Delta Lake, Unity Catalog, Jobs, Asset Bundles), DuckDB, medallion architecture (bronze, silver, gold), data-quality tests, GitHub Actions
- **Data & ML:** pandas, NumPy, scikit-learn, LightGBM, XGBoost, SHAP, MLflow
- **Risk & finance:** PD, LGD, EAD and expected credit loss (CMN Resolution 4.966), credit scoring (WoE/IV), VaR and CVaR with Kupiec backtesting, Markowitz and Black-Litterman optimization
- **BI & analytics:** Power BI, Databricks AI/BI dashboards and Genie, Quarto, Excel (advanced)
- **APIs & apps:** FastAPI, Streamlit
- **ERP & business:** Oracle ERP Cloud (Receivables, Billing)
- **Tools:** Git, VS Code, Jupyter

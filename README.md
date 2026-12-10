# Hi, I'm Minal

I build end-to-end data analytics, data engineering and AI/ML projects.

## Looking for
Data Analyst, Data Engineer, Data Scientist and AI/ML roles.

## Projects

| Project | What it does | Stack | Links |
|---|---|---|---|
| **HireScope** | Hiring-intelligence platform for the Indian job market: which skills each data role actually asks for | Databricks (PySpark, Delta), Snowflake, dbt, Airflow, Streamlit, GitHub Actions | [Code](https://github.com/minall03/hirescope) · [Live](https://hirescope-in.streamlit.app) · [Report](https://minall03.github.io/hirescope/) |
| **ClickPath** | E-commerce funnel analysis, an A/B test read correctly (verdict: not significant) and a purchase-propensity model | Python, SciPy, scikit-learn, Streamlit, pytest, GitHub Actions | [Code](https://github.com/minall03/clickpath) · [Live](https://clickpath-ab.streamlit.app) · [Memo](https://minall03.github.io/clickpath/) |
| **QueryPilot** | Safe text-to-SQL chat app: a read-only guard around every query and a 24-question accuracy benchmark | Python, sqlglot, SQLite, Streamlit, pytest, GitHub Actions | [Code](https://github.com/minall03/querypilot) · [Live](https://querypilot-sql.streamlit.app) |
| **PayPulse** | Payments analytics: where UPI, card and netbanking payments fail, a cost-based fraud rule, and settlement reconciliation | Python, scikit-learn, Streamlit, pytest, GitHub Actions | [Code](https://github.com/minall03/paypulse) · [Live](https://paypulse-fintech.streamlit.app/) · [Console](https://minall03.github.io/paypulse/) |
| **AskDocs** | Document Q&A that quotes and highlights its source and refuses when the documents do not cover the question, with a 30-question retrieval benchmark | Python, BM25 (from scratch), Streamlit, pytest, GitHub Actions | [Code](https://github.com/minall03/askdocs) · [Live](https://askdocs-nc.streamlit.app) |


## More projects (data engineering, analytics, data science, quant)
Each has tests, results and a Limits section.

| Area | Project | What it answers | Key result |
|---|---|---|---|
| Data engineering | [shopflow-etl](https://github.com/minall03/shopflow-etl) · [Report](https://minall03.github.io/shopflow-etl/) | Can messy order events be cleaned reliably (PySpark bronze/silver/gold)? | 627k rows in, 18k quarantined, 27k duplicates removed, 7 quality checks |
| Data engineering | [cdc-lakehouse](https://github.com/minall03/cdc-lakehouse) · [Report](https://minall03.github.io/cdc-lakehouse/) | Can a table survive out-of-order and duplicated change events? | 400k changes replayed: 0 wrong rows vs oracle, crash-safe commits, time travel |
| Data engineering | [late-data-streaming](https://github.com/minall03/late-data-streaming) · [Report](https://minall03.github.io/late-data-streaming/) | How long should a streaming job wait for late events? | Loss falls 0.65% to 0.003% as watermark grows 1 min to 2 h |
| Analytics | [ab-testkit](https://github.com/minall03/ab-testkit) · [Report](https://minall03.github.io/ab-testkit/) | Are experiment results trustworthy? | Peeking inflates false positives to 18.6% vs 5.1% sequential; real HIV-incentive RCT analysed |
| Analytics | [churnlens](https://github.com/minall03/churnlens) · [Report](https://minall03.github.io/churnlens/) | Where does a telco lose customers? | Month-to-month, 12 months or less: 54.8% of churn |
| Analytics | [nyc-flight-delays](https://github.com/minall03/nyc-flight-delays) · [Report](https://minall03.github.io/nyc-flight-delays/) | What drives delays, and do raw carrier rankings mislead? | An hour's delay carries ~0.83 into the next; rain +11.8 min |
| Data science | [uplift-lab](https://github.com/minall03/uplift-lab) · [Report](https://minall03.github.io/uplift-lab/) | Who should be treated? | X-learner recovers effects in simulation; on 445-person RCT nothing beats random (reported honestly) |
| Data science | [demand-forecast](https://github.com/minall03/demand-forecast) · [Report](https://minall03.github.io/demand-forecast/) | Day-ahead electricity demand | Boosting MAE 0.146 vs 0.253 best naive; 80% interval only covers 72.9% |
| Quant | [mm-sim](https://github.com/minall03/mm-sim) · [Report](https://minall03.github.io/mm-sim/) | How should a market maker quote under inventory risk? | Avellaneda-Stoikov halves PnL volatility for ~5% less mean PnL |
| Quant | [options-lab](https://github.com/minall03/options-lab) · [Report](https://minall03.github.io/options-lab/) | Pricing from first principles | Black-Scholes, trees, Monte Carlo, Heston, SVI |
| Quant | [vol-regime-backtest](https://github.com/minall03/vol-regime-backtest) · [Report](https://minall03.github.io/vol-regime-backtest/) | Which volatility forecaster wins out of sample? | EWMA, GARCH, GJR, HAR-RV compared |
| Quant | [ofi-microstructure](https://github.com/minall03/ofi-microstructure) · [Report](https://minall03.github.io/ofi-microstructure/) | Does order-flow imbalance predict short-term price moves? | Simulated LOB study |
| Systems | [lob-engine](https://github.com/minall03/lob-engine) · [Report](https://minall03.github.io/lob-engine/) | A matching engine in C++ | Two implementations, tested |

## How I work
- Every project has a live demo, tests and CI.
- READMEs state the limits: what is simulated, what was not run live, what the data cannot show.
- I check my own results. In HireScope, de-duplicating postings cut 1,050 rows to 660 unique ones and changed the skill rankings, so I fixed it and documented why.

## Toolbox
Python · SQL · PySpark · Delta Lake · Snowflake · dbt · Airflow · scikit-learn · SciPy · Streamlit · Git and GitHub Actions

## Background
Marketing and sponsorship experience alongside data work, which helps me turn analysis into something a non-technical team can act on.

# 🚕 Chicago Taxi — Market Concentration & Weather Impact

Exploratory analysis of Chicago taxi trips: how concentrated is demand across companies and neighborhoods, and does bad weather actually make trips longer?

## 📌 Project Overview

Three datasets were analyzed:

- **Companies** — 64 taxi companies and their trip volumes
- **Neighborhoods** — 94 drop-off neighborhoods with average trip counts
- **Rides** — 1,068 trips with start time, weather conditions (Good/Bad) and duration in seconds

## 🔍 Key Findings

- **Demand is highly concentrated:** about **12 neighborhoods account for ~80%** of all trips (Pareto pattern). The top destinations are the Loop (~10,727 average trips), River North (~9,524) and Streeterville (~6,665).
- **The market is concentrated too:** Flash Cab (19,558 trips) and Taxi Affiliation Services (11,422) lead by a wide margin over the other 62 companies.
- **Weather matters:** a two-sample Welch's t-test (`equal_var=False`, α = 0.05) comparing trip duration in good vs. bad weather gives **p ≈ 6.7 × 10⁻¹²** — the null hypothesis of equal mean duration is rejected. Trip duration is significantly affected by weather conditions.

## 🛠️ Methods

- EDA with pandas and Matplotlib (Pareto chart, top-10 bar charts, market-share calculation)
- Hypothesis testing with SciPy (`ttest_ind`, Welch's variant)

## 🧰 Technologies

Python · pandas · NumPy · Matplotlib · SciPy · Jupyter Notebook

## 👩‍💻 Author

**Andreia Medeiros Lima** — [GitHub](https://github.com/Deialima) · [LinkedIn](https://www.linkedin.com/in/andreia-m-lima)

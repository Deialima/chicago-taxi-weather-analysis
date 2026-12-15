# 🚕 Chicago Taxi — Market Concentration & Weather-Associated Trip Duration

Exploratory analysis of Chicago taxi trips: how concentrated is demand across companies and neighborhoods, and are trips taken in bad weather associated with longer durations?

## 📌 Project Overview

Three datasets were analyzed:

- **Companies** — 64 taxi companies and their trip volumes
- **Neighborhoods** — 94 drop-off neighborhoods with average trip counts
- **Rides** — 1,068 trips with start time, weather conditions (Good/Bad) and duration in seconds

## 🔍 Key Findings

- **Demand is highly concentrated:** about **12 neighborhoods account for ~80%** of all trips (Pareto pattern). The top destinations are the Loop (~10,727 average trips), River North (~9,524) and Streeterville (~6,665).
- **The market is concentrated too:** Flash Cab (19,558 trips) and Taxi Affiliation Services (11,422) lead by a wide margin over the other 62 companies.
- **Weather-associated duration difference:** a two-sample Welch's t-test (`equal_var=False`, α = 0.05) comparing trip duration in good vs. bad weather gives **p ≈ 6.7 × 10⁻¹² (p ≈ 6.7e-12)** — the null hypothesis of equal mean duration is rejected, so trips in bad weather are associated with a statistically significant difference in mean duration. This is an **association, not proven causality**: route, time of day, and traffic conditions were not controlled for, and any of them could partly explain the difference.

## 🛠️ Methods

- EDA with pandas and Matplotlib (Pareto chart, top-10 bar charts, market-share calculation)
- Hypothesis testing with SciPy (`ttest_ind`, Welch's variant)

## 🧰 Technologies

Python · pandas · NumPy · Matplotlib · SciPy · Jupyter Notebook

## 👩‍💻 Author

**Andreia Medeiros Lima** — [GitHub](https://github.com/Deialima) · [LinkedIn](https://www.linkedin.com/in/andreia-m-lima)

---

## Reproducibility

- **Environment:** Python 3.11+ with Jupyter Notebook.
- **Install dependencies:** `pip install pandas numpy matplotlib scipy jupyter`.
- **Data access:** the three datasets (companies, neighborhoods, and rides) were provided by TripleTen for coursework and are not redistributed in this repository. The notebook loads them from the `/datasets/` directory; obtain the files through TripleTen and place them there, or update the paths in the notebook's data-loading cells.
- **Execution sequence:** open `notebook_Projeto_7.ipynb` and run the cells top to bottom — load the three datasets, explore trip concentration by company and neighborhood (Pareto analysis), then split rides by weather condition (Good/Bad) and run Welch's t-test on trip duration.
- **Expected headline results:** about 12 neighborhoods account for ~80% of trips, and the weather comparison gives Welch's t-test p ≈ 6.7e-12 — a weather-associated duration difference (association, not proven causality).

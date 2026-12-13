# Airline Passenger Satisfaction Analysis (SQL, Statistics & Power BI)

An end-to-end data analytics project investigating the operational and service-touchpoint drivers behind passenger satisfaction across **129,880 airline survey records**. The workflow progresses from SQL-based exploratory slicing in DuckDB to non-parametric statistical validation in Python (`scipy.stats`), culminating in an interactive two-page Power BI Desktop dashboard.

## Executive Summary & Key Findings

Across all **129,880 passengers**, the overall satisfaction rate is **43.45%**, with an average arrival delay of **15.05 minutes** (median: `0.0` min, 90th percentile: `44.0` min).

1. **Cabin Class & Travel Purpose Interaction:**

   * Cabin class shows the strongest categorical association with satisfaction ($\chi^2 = 32,906.17$, **Cramér's V = 0.5033**), followed by travel purpose ($\chi^2 = 26,282.52$, **Cramér's V = 0.4498**).

   * While **Business** class averages **69.44%** satisfaction overall (vs. **24.64%** in Eco Plus and **18.77%** in Eco), breaking down by travel intent reveals a sharp interaction: **Business class + Business travel** reaches **72.04%** satisfaction, whereas **Business class + Personal Travel** drops to **11.71%**.

2. **Digital Boarding Leads Service Drivers:**

   * Among all 14 ordinal (1–5) service touchpoints, **Online boarding** exhibits the strongest rank correlation with satisfaction (**Spearman** $\rho = 0.550$, $p < 0.001$) and the largest mean rating gap (**+1.37 points**: `4.03` for satisfied flyers vs. `2.66` for dissatisfied/neutral flyers).

   * **Inflight entertainment** ($\rho = 0.400$, `+1.07` gap) and **Seat comfort** ($\rho = 0.362$, `+0.93` gap) rank second and third. By contrast, **Inflight wifi service** scores lowest on average across both groups (`3.16` vs. `2.40`, $\rho = 0.287$), while **Gate location** shows no meaningful association ($\rho = -0.003$, $p = 0.209$).

3. **Non-Linear Arrival Delay Penalty:**

   * Satisfaction drops most steeply within the first 45 minutes of arrival delay—falling from on-time/early arrivals (`0 min`) through `1–15 min` and `16–45 min`—and plateaus beyond `45+ min`.

## Project Architecture & Workflow

```
├── data/
│   ├── train.csv                    # Raw training survey records
│   ├── test.csv                     # Raw test survey records
│   └── surveys_clean.csv            # Cleaned & bucketed dataset exported for Power BI
├── notebooks/
│   ├── 01_sql_exploration.ipynb     # DuckDB SQL slicing (class, travel type, delay buckets, rating gaps)
│   └── 02_statistical_testing.ipynb # Chi-square, Cramér's V, Mann-Whitney U, Spearman correlation
├── powerbi/
│   └── airline_satisfaction.pbix    # Two-page interactive Power BI Desktop report
├── screenshots/
│   ├── page1_overview.png           # Executive Overview & Delay Analysis
│   └── page2_touchpoints.png        # Service Touchpoint Matrix & Rating Comparison
├── .gitignore
└── README.md
```

## Methodology

### Stage 1: SQL Exploration (`01_sql_exploration.ipynb`)

* Combined `train.csv` and `test.csv` in **DuckDB** (`129,880` rows) to evaluate baseline satisfaction rates across `Class`, `Type of Travel`, `Customer Type`, and engineered arrival-delay buckets (`0 min`, `1–15 min`, `16–45 min`, `45+ min`).

### Stage 2: Statistical Validation (`02_statistical_testing.ipynb`)

* Because large sample sizes (~130k rows) produce near-zero $p$-values even for minor differences, hypothesis tests were paired with **effect sizes**:

  * **Categorical Variables:** Pearson's Chi-Square Test of Independence (`chi2_contingency`) paired with **Cramér's V** (`Class`: `0.5033`, `Type of Travel`: `0.4498`, `Customer Type`: `0.1860`).

  * **Ordinal Service Ratings (1–5):** Two-sided **Mann-Whitney U tests** (`mannwhitneyu`) and **Spearman rank correlation** (`spearmanr`) to rank touchpoints without assuming normality.

### Stage 3: Power BI Dashboard (`powerbi/airline_satisfaction.pbix`)

* **Page 1 — Executive Overview:** KPI cards (`Total Passengers`, `Satisfaction Rate`, `Avg Arrival Delay`), interactive `Class` slicer, satisfaction breakdown by `delay_bucket`, and horizontal bar comparison across cabin classes.

* **Page 2 — Service Touchpoints:** Expandable `Class` × `Type of Travel` matrix with conditional formatting on `Satisfaction Rate` alongside `Avg Online Boarding`, `Avg Seat Comfort`, and `Avg Wifi Service`, paired with dual slicers and a 1–5 rating comparison chart.

## Dashboard Previews

### Page 1: Executive Overview & Delay Impact
![Page 1: Executive Overview & Delay Impact](screenshots/page1_overview.png)

### Page 2: Service Touchpoints & Segment Matrix
![Page 2: Service Touchpoints & Segment Matrix](screenshots/page2_touchpoints.png)

## Tools & Technologies

* **SQL & Data Processing:** DuckDB, Python (`pandas`, `numpy`)

* **Statistical Analysis:** `scipy.stats` (`chi2_contingency`, `mannwhitneyu`, `spearmanr`)

* **Business Intelligence:** Power BI Desktop (Power Query, DAX measures, conditional formatting, interactive cross-filtering)

> [!Note]
> The SQL and Python analysis code in this project was written with AI assistance, the Power BI dashboard layout, visual design, and formatting were built and refined manually, and the project documentation (README.md) was drafted with AI assistance and reviewed/updated manually.

# Yulu Shared Electric Cycle Demand: Hypothesis Testing

## Project Overview
This project presents an Exploratory Data Analysis (EDA) and statistical inference study of hourly rental demand for Yulu's shared electric cycles in India. Using a dataset of **10,886 hourly records** across **12 original attributes** (`yulu_data.csv`, 2011–2012), the analysis investigates how **Working Day**, **Weather**, **Season**, **Temperature**, **Humidity**, **Windspeed**, and **Time of Day** influence demand (`count`), applying **Two-Sample t-Tests**, **One-Way ANOVA**, and **Chi-Square Tests of Independence** with assumption validation[cite: 31, 32, 34, 35].

---

## Business Problem & Objectives
Yulu, a leading Indian micro-mobility provider focused on first- and last-mile commuting, has experienced noticeable revenue dips and wants to understand demand drivers in the Indian market[cite: 31]:
1. **Significance of Variables:** Which variables are significant in predicting demand (`count`) for shared electric cycles[cite: 31]?
2. **Descriptive Power:** How well do those variables describe electric cycle demand[cite: 31]?
3. **Working Day Effect:** Does working day (`workingday`) have a statistically significant effect on the number of electric cycles rented[cite: 31, 42]?
4. **Weather & Season Effects:** Is rental demand similar or different across weather conditions (`weather`) and seasons (`season`), and is weather dependent on season[cite: 31, 44, 46, 48]?

---

## Dataset Summary
* **Total Records:** 10,886 hourly records[cite: 31, 35]
* **Original Features:** 12 columns (`datetime`, `season`, `holiday`, `workingday`, `weather`, `temp`, `atemp`, `humidity`, `windspeed`, `casual`, `registered`, `count`), plus engineered calendar and label columns in the notebook[cite: 34, 35]
* **Data Integrity:** 0 missing values and 0 duplicate records[cite: 35]
* **Key Distributions & Ranges:**
  * **Total Rentals (`count`):** Ranges from `1` to `977` per hour (Mean: `191.57`, Median: `145.00`, Std: `181.14`, Skewness: `1.24`)[cite: 35, 37]
  * **Rider Mix:** `registered` users average `155.55` per hour (~81% of total demand) vs. `casual` users averaging `36.02` per hour (Skewness: `1.52` and `2.50`)[cite: 35, 37]
  * **Season (`season`):** Balanced across Spring (`1`), Summer (`2`), Fall (`3`), and Winter (`4`) (~2,686–2,734 records each)[cite: 38, 46]
  * **Working Day (`workingday`):** `7,412` working-day records vs. `3,474` non-working-day records[cite: 42]
  * **Weather (`weather`):** `7,192` Clear / Few Clouds (`1`), `2,834` Mist / Cloudy (`2`), `859` Light Rain / Snow (`3`), and `1` Heavy Rain / Severe (`4`)[cite: 39, 44]

---

## Key Findings & Statistical Insights

### 1. Purchase/Rental Distribution & Outliers
* **Mean Demand:** `191.57` | **Median Demand:** `145.00` (Skewness: `1.24`)[cite: 35, 37]
* Using the $1.5 \times \text{IQR}$ rule (`[-321.00, 647.00]`), `300` records (`2.76%`) exceed the upper bound[cite: 41]. These values are retained because they reflect genuine peak-hour demand rather than data errors[cite: 41].

### 2. Working Day vs. Non-Working Day (Two-Sample t-Test)
* **Working Day Mean:** `193.01` ($n = 7,412$) | **Non-Working Day Mean:** `188.51` ($n = 3,474$)[cite: 42]
* At $\alpha = 0.05$, the two-sample t-test gives $t = 1.2096$ and $p = 0.2264$ (Levene's test $p = 0.9438$; Shapiro-Wilk $p < 0.05$ on 500-row samples with large-sample robustness), leading us to **fail to reject $H_0$** for overall mean hourly volume[cite: 42, 43, 50]. Hourly profiles still differ clearly, with commute spikes at 7 AM–9 AM and 5 PM–7 PM on working days versus midday to late-afternoon peaks on non-working days[cite: 41].

### 3. Weather Conditions vs. Demand (One-Way ANOVA)
* **Group Means:** Clear / Few Clouds (`205.24`), Mist / Cloudy (`178.96`), Light Rain / Snow (`118.85`), and Heavy Rain / Severe (`164.00`, $n = 1$)[cite: 44].
* One-way ANOVA yields $F = 65.5302$ and $p = 5.4821 \times 10^{-42}$ (Levene's test $p = 3.5849 \times 10^{-35}$; right-skewed distributions across weather groups), so we **reject $H_0$** and conclude that weather significantly affects rental demand[cite: 44, 50].

### 4. Season vs. Demand & Weather-Season Association (ANOVA & Chi-Square)
* **Seasonal Demand:** Mean rentals are lowest in Spring (`116.34`) and highest in Fall (`234.42`), with Summer (`215.25`) and Winter (`198.99`) in between; one-way ANOVA gives $F = 236.9467$ and $p = 6.1648 \times 10^{-149}$ (**reject $H_0$**)[cite: 46, 50].
* **Weather vs. Season:** The chi-square test of independence gives $\chi^2 = 49.1587$, $\text{df} = 9$, and $p = 1.5499 \times 10^{-7}$ (**reject $H_0$**), confirming a statistically significant association between weather conditions and season (4 cells have expected counts $< 5$ due to `Weather 4`)[cite: 48, 49, 50].
* **Descriptive Power:** `temp` and `atemp` ($r = 0.98$ with each other; $r = 0.39$ with `count`), `humidity` ($r = -0.32$ with `count`), `windspeed` ($r = 0.10$ with `count`), season, weather, and hour of day show meaningful relationships, though single factors alone explain only part of hourly demand variation because rush hours, rider mix, and interacting variables also drive usage[cite: 31, 40, 41, 50].

---

## Actionable Business Recommendations
* **Peak-Hour & Day-Type Fleet Rebalancing:** Stage electric cycles near metro stations, bus stands, and offices ahead of working-day morning (7 AM–9 AM) and evening (5 PM–7 PM) commute peaks, and shift rebalancing toward residential and leisure zones on non-working days[cite: 41, 50].
* **Seasonal Capacity & Maintenance Planning:** Scale up active cycle availability and battery swap operations from spring into summer and fall peaks, while scheduling preventive maintenance and retention offers during lower-demand periods[cite: 46, 50].
* **Combined Weather & Seasonal Operations:** Incorporate season-weather dependencies along with temperature, humidity, and rain forecasts into fleet deployment and targeted promotional timing[cite: 40, 48, 50].

---

## Repository Structure
```text
├── yulu_bike_demand_hypothesis_testing.ipynb   # Main Jupyter Notebook with EDA, assumption checks & hypothesis tests
├── yulu_bike_demand_hypothesis_testing.pdf     # Exported PDF report of the complete analysis
└── README.md                                   # Project documentation and summary of findings

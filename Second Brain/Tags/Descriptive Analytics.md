# [[Descriptive Analytics]]

[[Descriptive Analytics]] is the foundational branch of [[Data Analytics]] that summarizes, aggregates, and visualizes historical [[Data]] to explain **what happened** over a specific period, establishing a baseline for [[Diagnostic Analytics]], [[Predictive Analytics]], and [[Prescriptive Analytics]].

## Core Operations

* **[[Data Aggregation]]:** Grouping granular records by dimensions (e.g., time, region, category) using operations like `SUM`, `COUNT`, `AVG`, `MIN`, and `MAX` via [[SQL]] or [[Pandas]].
* **[[Descriptive Statistics]]:** Quantifying dataset distributions through summary metrics:
  * **Central Tendency:** [[Arithmetic Mean]] ($\bar{x}$), [[Median]], and [[Mode]].
  * **Dispersion:** [[Range]], [[Interquartile Range]] (IQR), [[Variance]] ($s^2$), and [[Standard Deviation]] ($s$).
  * **Shape:** [[Skewness]] and [[Kurtosis]].
* **[[Data Visualization]]:** Translating numeric summaries into visual encodings—such as [[Histograms]], [[Box Plots]], [[Bar Charts]], [[Line Charts]], and [[Heatmaps]]—to expose trends, seasonality, and anomalies.
* **[[Business Intelligence]] (BI) & Reporting:** Delivering recurring [[KPIs]] (Key Performance Indicators), scorecards, and interactive dashboards.

## Foundational Formulations

* **Sample Mean ($\bar{x}$):**
  $$\bar{x} = \frac{1}{n} \sum_{i=1}^n x_i$$
* **Sample Standard Deviation ($s$):**
  $$s = \sqrt{\frac{1}{n - 1} \sum_{i=1}^n (x_i - \bar{x})^2}$$
* **Percentage Growth / Period-over-Period Change:**
  $$\text{Growth Rate} = \frac{V_t - V_{t-1}}{V_{t-1}} \times 100\%$$
* **Weighted Average:**
  $$\bar{x}_w = \frac{\sum_{i=1}^n w_i x_i}{\sum_{i=1}^n w_i}$$

## Standard Tooling

* **Querying & Transformation:** [[SQL]] (`GROUP BY`, window functions), [[Pandas]], [[Polars]], [[Apache Spark]].
* **Spreadsheets & BI Platforms:** [[Microsoft Excel]], [[LibreOffice Calc]], [[Tableau]], [[Power BI]], [[Apache Superset]].
* **Programmatic Plotting:** [[Matplotlib]], [[Seaborn]], [[Plotly]].

## Boundaries

* **Descriptive vs. [[Diagnostic Analytics]]:** [[Descriptive Analytics]] surfaces *what* occurred (e.g., churn rose by 8%); [[Diagnostic Analytics]] investigates *why* it occurred using drill-downs, [[Correlation Analysis]], and cohort segmentation.
* **Limitations:** Purely retrospective—it does not infer causality, quantify population uncertainty (the domain of [[Inferential Statistics]]), or forecast future states (the domain of [[Predictive Analytics]]).
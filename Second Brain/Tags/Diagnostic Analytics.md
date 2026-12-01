# [[Diagnostic Analytics]]

[[Diagnostic Analytics]] is the second stage of the [[Data Analytics]] maturity model that examines historical [[Data]] to determine **why an event or anomaly occurred**, bridging retrospective [[Descriptive Analytics]] and forward-looking [[Predictive Analytics]].

## Core Techniques

* **[[Drill-Down]] & [[Slice and Dice]]:** Decomposing aggregated [[KPIs]] across granular dimensions (e.g., region, customer segment, product SKU, time window) inside [[OLAP]] cubes or [[Business Intelligence]] dashboards to isolate where a variance originated.
* **[[Root Cause Analysis]] (RCA):** Systematically tracing observed symptoms back to underlying operational or structural drivers using frameworks such as the [[5 Whys]], [[Fishbone Diagram]] (Ishikawa), and [[Pareto Analysis]] (80/20 rule).
* **[[Cohort Analysis]] & [[Segmentation]]:** Tracking distinct user or entity groups sharing a common starting event over time to pinpoint retention drops, behavioral shifts, or localized failures.
* **[[Correlation Analysis]] & [[Hypothesis Testing]]:** Quantifying relationships between candidate drivers and target outcomes using [[Pearson Correlation]], [[Spearman Rank Correlation]], [[ANOVA]], and [[Chi-Square Test]] to separate genuine signals from random noise.
* **[[Anomaly Detection]] & [[Variance Analysis]]:** Comparing actual performance against historical baselines, forecasts, or budgets to flag statistically significant deviations.

## Foundational Formulations

* **Budget / Baseline Variance:**
  $$\text{Variance} = V_{\text{actual}} - V_{\text{expected}}, \quad \text{Variance \%} = \frac{V_{\text{actual}} - V_{\text{expected}}}{V_{\text{expected}}} \times 100\%$$
* **[[Z-Score]] (Anomaly Thresholding):**
  $$z = \frac{x - \mu}{\sigma}$$
* **[[Lift]] (Association Strength):** Measures how much more frequently outcome $Y$ occurs given condition $X$ relative to its baseline rate:
  $$\text{Lift}(X \rightarrow Y) = \frac{P(Y \mid X)}{P(Y)} = \frac{P(X \cap Y)}{P(X)P(Y)}$$
* **[[Simpson's Paradox]] Check:** Verifying whether an aggregate trend reverses when partitioned across confounding subgroups $Z_k$:
  $$P(Y \mid X) \neq \sum_{k} P(Y \mid X, Z_k)P(Z_k)$$

## Standard Tooling

* **Querying & Statistical Testing:** [[SQL]] (window functions, CTEs), [[Python]] ([[Pandas]], [[SciPy]], [[Statsmodels]]), [[R]].
* **Visual Investigation & BI:** [[Tableau]], [[Power BI]], [[Apache Superset]], [[Seaborn]] (pair plots, correlation matrices).
* **Observability & Log Diagnostics:** [[Elasticsearch]], [[Grafana]], [[Datadog]] (for system latency and error-rate root cause tracing).

## Boundaries

* **Diagnostic vs. [[Descriptive Analytics]]:** [[Descriptive Analytics]] reports *what* happened (e.g., Q3 revenue fell 12%); [[Diagnostic Analytics]] explains *why* it happened (e.g., a 30% checkout drop-off in a specific mobile release).
* **Limitations:** Establishes strong statistical associations and localized drivers from historical data, but formal proof of cause-and-effect requires controlled [[A/B Testing]] or [[Causal Inference]] methods (e.g., [[Difference-in-Differences]], [[Propensity Score Matching]]).
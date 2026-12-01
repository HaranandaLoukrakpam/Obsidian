# [[Data Science]]

[[Data Science]] is an interdisciplinary field that combines [[Statistical Analysis]], [[Computer Science]], [[Machine Learning]], and domain expertise to extract actionable knowledge, predictive insights, and automated decisions from structured and unstructured [[Data]].

## Core Pillars

* **[[Mathematics]] & [[Statistics]]:** Provides the theoretical foundation for [[Probability Theory]], [[Hypothesis Testing]], [[Linear Algebra]], and [[Multivariate Calculus]].
* **[[Computer Science]] & [[Software Engineering]]:** Enables scalable data processing, algorithm design, version control ([[Git]]), and production deployment using [[Python]], [[R]], and [[SQL]].
* **[[Machine Learning]] & [[Artificial Intelligence]]:** Automates pattern recognition and inference via [[Supervised Learning]], [[Unsupervised Learning]], and [[Deep Learning]].
* **[[Domain Expertise]]:** Translates business, scientific, or engineering questions into formal analytical problems and validates real-world impact.

## Core Formulations

In predictive modeling, [[Data Science]] estimates an unknown target function $f$ from an observed dataset $\mathcal{D} = \{(x_i, y_i)\}_{i=1}^n$ by minimizing expected [[Loss Function]] risk:

$$\hat{f} = \arg\min_{f \in \mathcal{H}} \frac{1}{n} \sum_{i=1}^n \mathcal{L}\big(y_i, f(x_i)\big) + \lambda \Omega(f)$$

where $\mathcal{L}$ measures prediction error and $\lambda \Omega(f)$ penalizes model complexity to control the [[Bias-Variance Tradeoff]]:

$$\text{Expected Error} = \text{Bias}[\hat{f}(x)]^2 + \text{Var}[\hat{f}(x)] + \sigma^2$$

## Lifecycle ([[CRISP-DM]])

1. **[[Business Understanding]]:** Define objectives, success metrics ([[KPIs]]), and problem constraints.
2. **[[Data Collection]] & [[Data Ingestion]]:** Gather raw records from [[Relational Databases]], APIs, logs, or [[Data Lakes]].
3. **[[Exploratory Data Analysis]] (EDA) & [[Data Cleaning]]:** Inspect distributions, resolve [[Missing Data]], handle outliers, and verify data integrity.
4. **[[Feature Engineering]]:** Transform raw variables into informative representations using domain logic, scaling, and encoding.
5. **[[Modeling]] & [[Model Evaluation]]:** Train candidate algorithms and validate generalization via [[Cross-Validation]] and holdout metrics (e.g., [[ROC-AUC]], [[RMSE]], [[F1 Score]]).
6. **[[Deployment]] & [[MLOps]]:** Serve models via REST APIs or batch pipelines while monitoring for [[Data Drift]] and [[Concept Drift]].

## Standard Technical Stack

* **Data Manipulation & Analysis:** [[NumPy]], [[Pandas]], [[Polars]], [[SQL]].
* **Visualization:** [[Matplotlib]], [[Seaborn]], [[Plotly]].
* **Modeling & Deep Learning:** [[Scikit-learn]], [[XGBoost]], [[LightGBM]], [[PyTorch]], [[TensorFlow]].
* **Big Data & Orchestration:** [[Apache Spark]], [[Apache Airflow]], [[Docker]].

## Boundaries

* **[[Data Science]] vs. [[Data Engineering]]:** [[Data Engineering]] builds and maintains reliable ingestion pipelines, storage architectures, and ETL infrastructure; [[Data Science]] consumes that clean data to build statistical and predictive models.
* **[[Data Science]] vs. [[Data Analytics]]:** [[Data Analytics]] focuses primarily on descriptive and diagnostic reporting of historical trends ([[Business Intelligence]]), whereas [[Data Science]] emphasizes predictive, causal, and algorithmic modeling.
# [[CRISP-DM]]

[[CRISP-DM]] (Cross-Industry Standard Process for Data Mining) is an open, industry-proven, iterative methodology that structures the end-to-end lifecycle of [[Data Mining]], [[Data Science]], and [[Machine Learning]] projects into six interconnected phases.

## The Six Lifecycle Phases

1. **[[Business Understanding]]:** Defines project objectives and success criteria from an organizational perspective, translates them into formal analytical problem statements, assesses resources and risks, and produces a project plan.
2. **[[Data Understanding]]:** Collects initial datasets from source systems, conducts [[Exploratory Data Analysis]] (EDA) to inspect distributions and summary statistics, and identifies [[Data Quality]] issues (e.g., [[Missing Data]], schema mismatches, outliers).
3. **[[Data Preparation]]:** Selects relevant records and attributes, cleans anomalies, constructs derived variables via [[Feature Engineering]], integrates multi-source tables, and formats the final modeling dataset (often consuming 60–80% of total project effort).
4. **[[Modeling]]:** Selects appropriate analytical or [[Machine Learning]] algorithms, tunes hyperparameters, calibrates model assumptions, and trains candidate models on the prepared data.
5. **[[Evaluation]]:** Assesses trained models against both technical metrics (e.g., [[ROC-AUC]], [[RMSE]], [[F1 Score]]) and the original business success criteria from Phase 1; reviews the workflow for overlooked confounders or [[Data Leakage]] before approving deployment.
6. **[[Deployment]]:** Integrates the validated model into production pipelines, APIs, or [[Business Intelligence]] reporting dashboards, alongside ongoing monitoring for [[Data Drift]], [[Concept Drift]], and maintenance schedules.

## Core Formulations & Iteration Dynamics

Unlike a rigid waterfall sequence, [[CRISP-DM]] is explicitly cyclic:

$$\text{Business Understanding} \rightleftharpoons \text{Data Understanding} \rightarrow \text{Data Preparation} \rightleftharpoons \text{Modeling} \rightarrow \text{Evaluation} \xrightarrow{\text{pass}} \text{Deployment}$$

* **Modeling Risk Objective (Evaluated across Phases 4–5):** Balances technical generalization error against domain-specific decision cost $C(\hat{y}, y)$:
  $$\min_{\theta} \mathbb{E}_{(X, Y) \sim \mathcal{D}} \big[ C\big(f(X; \theta), Y\big) \big]$$

## Standard Artifacts & Deliverables

* **Phase 1:** Business Objectives, [[KPIs]], Project Plan, Data Mining Success Criteria.
* **Phase 2:** Initial Data Collection Report, Data Description Report, Data Exploration & Quality Reports.
* **Phase 3:** Dataset Description, Cleaned & Transformed [[Feature Matrix]] ($X \in \mathbb{R}^{n \times d}$).
* **Phase 4:** Parameter Settings, Trained Model Artifacts, Model Assessment Summary.
* **Phase 5:** Evaluation Results against Business Criteria, Approved Models List, Review of Process.
* **Phase 6:** Deployment Plan, Monitoring & Maintenance Plan, Final Project Report.

## Boundaries

* **[[CRISP-DM]] vs. [[KDD]]:** [[CRISP-DM]] is business- and engineering-centric—anchoring the workflow in organizational objectives and operational deployment—whereas [[KDD]] ([[Knowledge Discovery in Databases]]) is an academic framework focused on algorithmic pattern extraction and mathematical evaluation.
* **[[CRISP-DM]] vs. [[MLOps]] / [[TDSP]]:** [[CRISP-DM]] defines *what* analytical phases must occur, whereas modern frameworks like [[MLOps]] and Microsoft's [[Team Data Science Process]] (TDSP) extend it with automated [[CI/CD]], versioned feature stores, and continuous model retraining infrastructure.
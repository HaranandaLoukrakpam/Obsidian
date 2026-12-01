---
title: "Part 1 — Foundations of Predictive Analytics"
tags:
  - predictive-analytics
  - business-analytics
  - data-mining
  - machine-learning
  - exam-notes
status: complete
---

# Part 1 — Foundations of Predictive Analytics

---

## 1. Conceptual Foundation: Introduction to Business Analytics

### 1.1 Introduction to Business Analytics

[[Business Analytics]] (BA) is the systematic, iterative exploration of an organization's data, with an emphasis on [[Statistical Analysis]], quantitative methods, and computational modeling to drive [[Data-Driven Decision Making]]. It transforms raw [[Data]] into actionable [[Insights]] that improve operational efficiency, reduce risk, and create competitive advantage.

**Core Components of Business Analytics:**
- **[[Data Management]]:** Collecting, cleaning, storing, and integrating structured and unstructured data from internal and external sources (e.g., [[ERP]], [[CRM]], transactional databases).
- **[[Analytical Modeling]]:** Applying mathematical, statistical, and algorithmic techniques to extract patterns and relationships.
- **[[Data Visualization]] and Reporting:** Translating analytical outputs into dashboards, charts, and executive summaries for stakeholders.

> [!note] Exam Definition
> Business Analytics is the scientific process of transforming data into insights for making better business decisions by combining [[Data Science]], [[Statistics]], [[Operations Research]], and [[Information Systems]].

---

### 1.2 Types of Business Analytics

Business Analytics is structured as a four-stage maturity model progressing from hindsight to insight to foresight.

| Analytics Type | Core Question | Primary Focus | Common Techniques | Output |
| :--- | :--- | :--- | :--- | :--- |
| **[[Descriptive Analytics]]** | What happened? | Hindsight (Historical summary) | Aggregation, [[Data Visualization]], [[KPI]] tracking, [[OLAP]] | Dashboards, standard reports |
| **[[Diagnostic Analytics]]** | Why did it happen? | Insight (Root-cause analysis) | [[Drill-Down]], [[Correlation Analysis]], [[Hypothesis Testing]], [[Data Discovery]] | Cause-effect findings, anomaly reports |
| **[[Predictive Analytics]]** | What is likely to happen? | Foresight (Future estimation) | [[Regression]], [[Classification]], [[Time-Series Forecasting]], [[Machine Learning]] | Risk scores, demand forecasts, probabilities |
| **[[Prescriptive Analytics]]** | What should we do? | Optimization (Actionable strategy) | [[Linear Programming]], [[Simulation]], [[Decision Trees]], [[Heuristics]] | Optimal schedules, pricing strategies, automated decisions |

#### 1. Descriptive Analytics
Summarizes historical data to understand past business performance. It relies heavily on summary statistics such as the [[Arithmetic Mean]] and [[Variance]]:

$$\mu = \frac{1}{n} \sum_{i=1}^{n} x_i$$

$$\sigma^2 = \frac{1}{n} \sum_{i=1}^{n} (x_i - \mu)^2$$

#### 2. Diagnostic Analytics
Examines historical data in greater depth to isolate the root causes of specific outcomes or anomalies. A foundational metric used to identify linear relationships between variables is the [[Pearson Correlation Coefficient]]:

$$r = \frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^{n} (x_i - \bar{x})^2} \sqrt{\sum_{i=1}^{n} (y_i - \bar{y})^2}}$$

#### 3. Predictive Analytics
Uses historical patterns to estimate unknown future events or unobserved values. Mathematically, it seeks to approximate an unknown mapping function between input features and an outcome:

$$Y = f(X) + \epsilon$$

Where $Y$ is the [[Target Variable]], $X$ represents the [[Input Features]], $f$ is the systematic relationship, and $\epsilon$ is the irreducible [[Random Error]].

#### 4. Prescriptive Analytics
Recommends the best course of action under constraints by combining predictions with [[Mathematical Optimization]] and [[Simulation]]. A standard [[Linear Programming]] formulation is:

$$\text{Maximize or Minimize } Z = \sum_{j=1}^{n} c_j x_j$$

$$\text{Subject to } \sum_{j=1}^{n} a_{ij} x_j \le b_i, \quad x_j \ge 0$$

---

### 1.3 Applications of Business Analytics

- **[[Finance and Banking]]:** [[Credit Scoring]], [[Fraud Detection]], algorithmic trading, portfolio risk management, and customer lifetime value ([[CLV]]) estimation.
- **[[Marketing and Retail]]:** [[Customer Segmentation]], [[Market Basket Analysis]], [[Churn Prediction]], dynamic pricing, and campaign attribution.
- **[[Supply Chain and Operations]]:** [[Demand Forecasting]], inventory optimization, route optimization, and [[Predictive Maintenance]].
- **[[Healthcare]]:** Patient readmission prediction, disease outbreak modeling, resource allocation, and clinical decision support.
- **[[Human Resources]]:** Employee attrition modeling, talent acquisition screening, and workforce capacity planning.

---

### 1.4 Introduction to Predictive Analytics

[[Predictive Analytics]] is the branch of advanced analytics that extracts patterns from historical and current data to forecast future outcomes, behaviors, or trends. Rather than guaranteeing certainty, it assigns [[Probabilities]] or numerical estimates to future events.

**Key Characteristics:**
- Operates on the assumption that historical patterns contain signals that generalize to future unseen data.
- Relies on [[Data Mining]], [[Statistical Modeling]], and [[Machine Learning]].
- Produces actionable scores (e.g., probability of default, expected sales volume) rather than static historical summaries.

> [!tip] Exam Focus
> Be prepared to differentiate **[[Explanatory Modeling]]** (understanding causal relationships in past data) from **[[Predictive Modeling]]** (maximizing out-of-sample prediction accuracy on unseen data).

---

## 2. Introduction to Data Mining

### 2.1 Introduction to Data Mining

[[Data Mining]] is the computational process of discovering non-trivial, previously unknown, valid, and potentially useful patterns, correlations, and anomalies within large datasets. It is a core step within the broader [[Knowledge Discovery in Databases]] ([[KDD]]) pipeline.

Unlike traditional database querying (which retrieves known facts using [[SQL]]), data mining automatically searches for hidden structures without requiring an explicit prior hypothesis.

---

### 2.2 Data Mining Concepts

- **[[Pattern Discovery]]:** Identifying recurring structures, trends, or regularities in data.
- **[[Association Rule Mining]]:** Discovering co-occurrence relationships among items in transactional databases (e.g., [[Market Basket Analysis]]). Evaluated using [[Support]], [[Confidence]], and [[Lift]]:

$$\text{Support}(A \rightarrow B) = P(A \cup B) = \frac{\text{Transactions containing both } A \text{ and } B}{\text{Total Transactions}}$$

$$\text{Confidence}(A \rightarrow B) = P(B \mid A) = \frac{\text{Support}(A \cup B)}{\text{Support}(A)}$$

$$\text{Lift}(A \rightarrow B) = \frac{\text{Confidence}(A \rightarrow B)}{\text{Support}(B)}$$

- **[[Anomaly Detection]] (Outlier Analysis):** Identifying observations that deviate significantly from normal behavior (critical in fraud and intrusion detection).
- **[[Classification]] and [[Regression]]:** Predictive tasks mapping inputs to categorical or continuous outputs.
- **[[Clustering]] and [[Dimensionality Reduction]]:** Descriptive tasks that group similar records or compress feature spaces (e.g., [[PCA]]).
- **[[Generalization]] vs. [[Overfitting]]:** Ensuring discovered patterns apply to unseen data rather than memorizing noise in the training set.

---

### 2.3 Data Mining Process

The industry-standard methodology for data mining is **[[CRISP-DM]]** (Cross-Industry Standard Process for Data Mining), which consists of six iterative phases:

1. **[[Business Understanding]]:** Define project objectives, business requirements, and success criteria; translate them into a data mining problem.
2. **[[Data Understanding]]:** Collect initial data, perform [[Exploratory Data Analysis]] ([[EDA]]), assess data quality, and form preliminary hypotheses.
3. **[[Data Preparation]]:** Clean data (handle [[Missing Values]] and [[Outliers]]), integrate tables, construct derived attributes ([[Feature Engineering]]), and normalize scales. This typically consumes 60%–80% of project effort.
4. **[[Modeling]]:** Select appropriate modeling techniques, tune [[Hyperparameters]], and train candidate models.
5. **[[Evaluation]]:** Assess model performance against both technical metrics and business objectives; verify there is no [[Data Leakage]].
6. **[[Deployment]]:** Integrate the validated model into production systems, establish monitoring for [[Model Drift]], and generate final documentation.

> [!info] KDD Process Alternative
> In academic exams, the [[KDD]] sequence is also frequently tested:
> **Selection $\rightarrow$ Preprocessing $\rightarrow$ Transformation $\rightarrow$ Data Mining $\rightarrow$ Interpretation/Evaluation**.

---

### 2.4 Relationship between Data Mining and Predictive Analytics

Although closely intertwined, [[Data Mining]] and [[Predictive Analytics]] serve distinct scopes:

| Dimension | [[Data Mining]] | [[Predictive Analytics]] |
| :--- | :--- | :--- |
| **Primary Objective** | Discover hidden patterns, structures, and relationships in large datasets. | Forecast future outcomes and support forward-looking business decisions. |
| **Scope** | Includes both descriptive tasks (clustering, association) and predictive tasks. | Focused strictly on predicting unknown or future values/events. |
| **Starting Point** | Often exploratory (data-driven discovery without a rigid target). | Goal-driven (starts with a defined business question and [[Target Variable]]). |
| **Relationship** | Acts as the **engine/toolkit** that extracts patterns from data. | Acts as the **application layer** that operationalizes those patterns to forecast the future. |

---

## 3. Introduction to Machine Learning

### 3.1 Introduction to Machine Learning

[[Machine Learning]] (ML) is a subfield of [[Artificial Intelligence]] (AI) that enables systems to automatically learn and improve from experience (data) without being explicitly programmed with hard-coded rules.

**Formal Definition (Tom Mitchell, 1997):**
A computer program is said to learn from experience $E$ with respect to some class of tasks $T$ and performance measure $P$, if its performance at tasks in $T$, as measured by $P$, improves with experience $E$.

---

### 3.2 Types of Machine Learning

| Paradigm | Training Data | Feedback Mechanism | Core Goal | Example Algorithms |
| :--- | :--- | :--- | :--- | :--- |
| **[[Supervised Learning]]** | [[Labeled Data]] $(X, Y)$ | Direct supervision (ground truth error) | Learn a mapping $f: X \rightarrow Y$ | [[Linear Regression]], [[Logistic Regression]], [[Decision Trees]], [[Random Forest]], [[SVM]] |
| **[[Unsupervised Learning]]** | [[Unlabeled Data]] $(X)$ | No explicit labels | Discover hidden structure or grouping | [[K-Means]], [[Hierarchical Clustering]], [[DBSCAN]], [[PCA]], [[Apriori]] |
| **[[Reinforcement Learning]]** | Environment states and rewards | Delayed scalar [[Reward Signal]] | Learn an optimal [[Policy]] $\pi$ maximizing cumulative reward | [[Q-Learning]], [[Deep Q-Networks]] (DQN), [[PPO]] |

#### 1. Supervised Learning
Learns a function from labeled input-output pairs by minimizing a [[Loss Function]] $L(y_i, \hat{y}_i)$ over $n$ training examples:

$$\min_{\theta} \frac{1}{n} \sum_{i=1}^{n} L\big(y_i, f_\theta(x_i)\big)$$

#### 2. Unsupervised Learning
Operates solely on input vectors $X = \{x_1, x_2, \dots, x_n\}$ with no target variable $Y$. Used for clustering, density estimation, association, and dimensionality reduction.

#### 3. Reinforcement Learning
An [[Agent]] interacts with an [[Environment]] in discrete time steps, taking an [[Action]] $A_t$ from a [[State]] $S_t$ and receiving a [[Reward]] $R_{t+1}$. The goal is to maximize the expected discounted cumulative return $G_t$:

$$G_t = \sum_{k=0}^{\infty} \gamma^k R_{t+k+1}, \quad 0 \le \gamma \le 1$$

Where $\gamma$ is the [[Discount Factor]] balancing immediate versus future rewards.

---

### 3.3 Classification and Regression

Both [[Classification]] and [[Regression]] are core tasks under [[Supervised Learning]], differentiated by the nature of the [[Target Variable]].

#### Classification
Predicts a **discrete or categorical** class label (e.g., Fraud / Not Fraud, Spam / Ham, Disease Type A / B / C).
- **[[Binary Classification]]:** Two mutually exclusive classes ($Y \in \{0, 1\}$).
- **[[Multi-Class Classification]]:** Three or more classes ($Y \in \{1, 2, \dots, K\}$).
- **Example Model — [[Logistic Regression]] (Sigmoid Function):**

$$P(Y = 1 \mid X) = \frac{1}{1 + e^{-(\beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_p x_p)}}$$

- **Evaluation Metrics:** [[Accuracy]], [[Precision]], [[Recall]], [[F1-Score]], [[ROC-AUC]], and [[Confusion Matrix]].

#### Regression
Predicts a **continuous numerical** value (e.g., house price, temperature, monthly revenue).
- **Example Model — [[Multiple Linear Regression]]:**

$$\hat{y} = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_p x_p$$

- **Evaluation Metrics:** [[Mean Squared Error]] (MSE), [[Root Mean Squared Error]] (RMSE), [[Mean Absolute Error]] (MAE), and [[R-Squared]] ($R^2$):

$$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$

$$\text{RMSE} = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2}$$

$$R^2 = 1 - \frac{\sum_{i=1}^{n} (y_i - \hat{y}_i)^2}{\sum_{i=1}^{n} (y_i - \bar{y})^2}$$

---

### 3.4 Clustering

[[Clustering]] is an [[Unsupervised Learning]] technique that partitions a dataset into groups ([[Clusters]]) such that observations within the same cluster have high **intra-cluster similarity**, while observations in different clusters have low **inter-cluster similarity**.

**Distance Measurement ([[Euclidean Distance]]):**

$$d(p, q) = \sqrt{\sum_{j=1}^{m} (p_j - q_j)^2}$$

**[[K-Means Clustering]] Objective (Minimize Within-Cluster Sum of Squares — [[WCSS]]):**

$$J = \sum_{k=1}^{K} \sum_{x_i \in C_k} \|x_i - \mu_k\|^2$$

Where $K$ is the number of clusters, $C_k$ is the $k$-th cluster, and $\mu_k$ is the [[Centroid]] of cluster $C_k$.

**Common Clustering Methods:**
- **[[Partitioning Methods]]:** K-Means, K-Medoids.
- **[[Hierarchical Clustering]]:** Agglomerative (bottom-up) and Divisive (top-down), visualized via a [[Dendrogram]].
- **[[Density-Based Clustering]]:** [[DBSCAN]] (identifies arbitrary-shaped clusters and isolates noise).

---

### 3.5 Machine Learning Applications

- **[[Computer Vision]]:** Facial recognition, medical imaging diagnostics, autonomous vehicle object detection.
- **[[Natural Language Processing]] (NLP):** Machine translation, sentiment analysis, spam filtering, large language models.
- **[[Recommendation Systems]]:** Collaborative filtering and content-based recommendations (e.g., e-commerce, streaming platforms).
- **[[Cybersecurity]]:** Real-time network intrusion detection and malware classification.
- **[[Predictive Maintenance]]:** Forecasting industrial equipment failure using IoT sensor streams.

---

## 4. Introduction to Predictive Modelling

### 4.1 Introduction to Modeling

A [[Model]] is a simplified mathematical or computational representation of a real-world system or process. In predictive analytics, a [[Predictive Model]] encapsulates the statistical relationship between historical inputs and a target outcome to generate predictions for new, unseen observations.

**Key Trade-off — [[Bias-Variance Tradeoff]]:**
Total expected prediction error decomposes into three components:

$$\text{Expected Error} = \text{Bias}^2 + \text{Variance} + \text{Irreducible Error}$$

- **High [[Bias]] ([[Underfitting]]):** Model is too simple to capture underlying patterns.
- **High [[Variance]] ([[Overfitting]]):** Model captures random noise in the training set and fails to generalize.

---

### 4.2 Predictive Modelling Process

1. **[[Problem Formulation]]:** Define the business decision, prediction horizon, and evaluation metric.
2. **[[Data Acquisition and Preparation]]:** Gather data, handle missing values, encode categorical variables, and scale numerical features.
3. **[[Data Splitting]]:** Partition the dataset into [[Training Set]], [[Validation Set]], and [[Test Set]] (or apply [[k-Fold Cross-Validation]]) to prevent evaluation bias.
4. **[[Feature Selection]] and [[Feature Engineering]]:** Choose relevant predictors and construct domain-specific derived variables.
5. **[[Model Training]]:** Fit candidate algorithms to the training data.
6. **[[Model Evaluation and Tuning]]:** Compare models on validation metrics, tune hyperparameters, and assess final generalization on the held-out test set.
7. **[[Deployment and Monitoring]]:** Serve predictions in production and track performance degradation over time.

---

### 4.3 Understanding the Dataset

In tabular predictive modeling, a dataset $D$ is structured as a two-dimensional matrix consisting of $n$ **[[Observations]]** (rows/records/instances) and $p$ **[[Attributes]]** (columns/variables/features):

$$D = \{(x_1, y_1), (x_2, y_2), \dots, (x_n, y_n)\}$$

Where each input observation is a $p$-dimensional vector:

$$x_i = (x_{i1}, x_{i2}, \dots, x_{ip})$$

**Data Types (Measurement Scales):**
- **[[Quantitative Data]] (Numerical):**
  - **[[Continuous]]:** Can take any value within a range (e.g., income, temperature, height).
  - **[[Discrete]]:** Countable integer values (e.g., number of transactions, age in years).
- **[[Qualitative Data]] (Categorical):**
  - **[[Nominal]]:** Unordered categories (e.g., city, gender, payment method).
  - **[[Ordinal]]:** Ordered categories with meaningful rank but unequal intervals (e.g., education level, credit rating: Low/Medium/High).

**Key Dataset Diagnostics:**
- [[Missing Values]] (MCAR, MAR, MNAR)
- [[Class Imbalance]] (skewed target distribution)
- [[Multicollinearity]] (high correlation among input features)
- [[Outliers]] and [[Skewness]]

---

### 4.4 Identifying the Target Variable

The [[Target Variable]] (also called the **[[Dependent Variable]]**, **[[Response Variable]]**, or **[[Outcome Variable]]**, denoted $Y$) is the specific quantity or category the model is trained to predict.

**Rules for Defining the Target Variable:**
1. **Direct Alignment:** Must directly map to the business objective (e.g., "Will this customer cancel within the next 30 days?" $\rightarrow$ Binary target `Churned = {0, 1}`).
2. **Determines Model Family:**
   - Continuous $Y \rightarrow$ [[Regression]]
   - Categorical $Y \rightarrow$ [[Classification]]
3. **Time-Window Clarity:** For event-based predictions, the observation window and prediction horizon must be strictly separated to avoid [[Target Leakage]].

---

### 4.5 Identifying Input Variables (Features)

[[Input Variables]] (also called **[[Independent Variables]]**, **[[Predictors]]**, or **[[Features]]**, denoted $X_1, X_2, \dots, X_p$) are the attributes used by the model to predict the target variable.

**Categories of Input Features:**
- **[[Raw Features]]:** Directly measured attributes from the source dataset (e.g., transaction amount, customer age).
- **[[Derived Features]] (Engineered):** Created by transforming or combining raw variables (e.g., `Debt-to-Income Ratio`, rolling 30-day spend average).

**Critical Considerations:**
- **[[Availability at Prediction Time]]:** Every input feature must be known *before* the prediction is made in production. Including post-outcome information causes [[Data Leakage]], yielding artificially high training accuracy and complete failure in deployment.
- **[[Feature Scaling]]:** Distance-based and gradient-based algorithms require normalization ([[Min-Max Scaling]]) or [[Standardization]] (Z-score):

$$x_{\text{scaled}} = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$$

$$z = \frac{x - \mu}{\sigma}$$

- **[[Encoding]]:** Categorical features must be converted to numerical form via [[One-Hot Encoding]] (for nominal data) or [[Ordinal Encoding]] (for ordinal data).

---

### 4.6 Setting the Unit of Analysis

The [[Unit of Analysis]] defines **what a single row (record) in the modeling dataset represents**—that is, the entity at which predictions are generated and business actions are taken.

**Why It Matters:**
- Directly dictates how raw transactional data must be aggregated before modeling.
- Must match the granularity of the business decision.

**Common Examples:**

| Business Problem | Raw Data Granularity | Proper [[Unit of Analysis]] (1 Row =) | Required Aggregation |
| :--- | :--- | :--- | :--- |
| [[Customer Churn]] Prediction | Transaction logs | Individual **Customer** | Total spend, frequency, days since last purchase per customer |
| Credit Card [[Fraud Detection]] | Transaction logs | Individual **Transaction** | Transaction amount, merchant category, velocity features |
| Retail [[Demand Forecasting]] | Point-of-Sale receipts | **Store–Product–Week** | Total units sold per SKU per store per week |
| Hospital Readmission | Clinical event logs | Individual **Patient Admission** | Comorbidity count, length of stay, prior visits |

> [!warning] Exam Trap: Granularity Mismatch
> Training a churn model at the *transaction* level instead of the *customer* level violates the [[Independence of Observations]] assumption, duplicates customer targets across multiple rows, and causes severe [[Data Leakage]] if the same customer appears in both training and test sets.
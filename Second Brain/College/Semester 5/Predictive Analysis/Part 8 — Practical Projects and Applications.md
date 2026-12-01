---
title: "Part 8 — Practical Projects and Applications"
tags:
  - predictive-analytics
  - practical-projects
  - machine-learning-applications
  - study-roadmap
  - exam-notes
status: complete
---

# Part 8 — Practical Projects and Applications

---

## 1. Overview of Practical Projects

| No. | Practical Project | Learning Paradigm | Algorithm | Primary Evaluation Metrics |
| :---: | :--- | :--- | :--- | :--- |
| **1** | [[House Price Prediction]] | [[Supervised Learning]] ([[Regression]]) | [[Linear Regression]] | [[MSE]], [[RMSE]], [[MAE]], [[R-Squared]] ($R^2$) |
| **2** | [[Student Success Prediction]] | [[Supervised Learning]] ([[Classification]]) | [[Logistic Regression]] | [[Accuracy]], [[Precision]], [[Recall]], [[F1-Score]], [[ROC-AUC]] |
| **3** | [[Diabetes Prediction]] | [[Supervised Learning]] ([[Classification]]) | [[K-Nearest Neighbours]] ([[KNN]]) | [[Confusion Matrix]], [[Recall]], [[F1-Score]] |
| **4** | [[Customer Segmentation]] | [[Unsupervised Learning]] ([[Clustering]]) | [[K-Means Clustering]] | [[WCSS]] ([[Elbow Method]]), [[Silhouette Score]] |
| **5** | [[Customer Segmentation]] | [[Unsupervised Learning]] ([[Clustering]]) | [[Hierarchical Clustering]] | [[Dendrogram]], [[Silhouette Score]] |
| **6** | [[Market Basket Analysis]] | [[Unsupervised Learning]] ([[Pattern Mining]]) | [[Apriori Algorithm]] | [[Support]], [[Confidence]], [[Lift]] |

---

## 2. Detailed Project Blueprints (Exam & Viva Focus)

### Project 1: [[House Price Prediction]] Using [[Linear Regression]]

- **[[Problem Formulation]]:** Predict the continuous market price of a residential property based on its physical and locational attributes.
- **[[Unit of Analysis]]:** One individual house / property listing.
- **[[Target Variable]] ($Y$):** `Price` (continuous numerical).
- **[[Input Variables]] ($X$):** `Area (sq. ft.)`, `Bedrooms`, `Bathrooms`, `Property Age`, `Location` (categorical).
- **Data Preparation Pipeline:**
  1. Impute [[Missing Values]] (median for skewed numerical features, mode for categorical).
  2. Detect and treat extreme price [[Outliers]] using the [[IQR Method]] or [[Log Transformation]].
  3. Apply [[One-Hot Encoding]] (dropping one reference column to avoid the [[Dummy Variable Trap]]) to `Location`.
  4. Check for [[Multicollinearity]] using [[VIF]] ($\text{VIF} > 5$).
  5. Partition data into 80% [[Training Set]] and 20% [[Test Set]].
- **Model Formulation:**
  $$\hat{y} = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_p x_p$$
- **Cost Function Minimized:**
  $$J(\boldsymbol{\beta}) = \frac{1}{2n} \sum_{i=1}^{n} (\hat{y}_i - y_i)^2$$
- **Evaluation:**
  $$\text{RMSE} = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2}, \qquad R^2 = 1 - \frac{\sum_{i=1}^{n} (y_i - \hat{y}_i)^2}{\sum_{i=1}^{n} (y_i - \bar{y})^2}$$
- **Viva / Exam Key Point:** If the model overfits with many features, apply [[Ridge Regression]] ($L_2$) or [[Lasso Regression]] ($L_1$) after [[Standardization]].

---

### Project 2: [[Student Success Prediction]] Using [[Logistic Regression]]

- **[[Problem Formulation]]:** Predict the probability that a student will pass or fail an examination ([[Binary Classification]]).
- **[[Unit of Analysis]]:** One individual student record.
- **[[Target Variable]] ($Y$):** `Result` (`1 = Pass`, `0 = Fail`).
- **[[Input Variables]] ($X$):** `Study Hours`, `Attendance (%)`, `Previous GPA`, `Assignment Score`.
- **Data Preparation Pipeline:**
  1. Clean invalid values (e.g., attendance $> 100\%$).
  2. Apply [[Standardization]] ($z = \frac{x - \mu}{\sigma}$) to numerical predictors.
  3. Apply [[Stratified Sampling]] during train-test split if Pass/Fail classes are imbalanced.
- **Model Formulation ([[Sigmoid Function]]):**
  $$\hat{p} = P(Y = 1 \mid X) = \frac{1}{1 + e^{-(\beta_0 + \beta_1 x_1 + \dots + \beta_p x_p)}}$$
  $$\hat{y} = \begin{cases} 1 & \text{if } \hat{p} \ge 0.5 \\ 0 & \text{if } \hat{p} < 0.5 \end{cases}$$
- **Cost Function ([[Binary Cross-Entropy]] / [[Log Loss]]):**
  $$J(\boldsymbol{\beta}) = -\frac{1}{n} \sum_{i=1}^{n} \Big[ y_i \ln(\hat{p}_i) + (1 - y_i) \ln(1 - \hat{p}_i) \Big]$$
- **Evaluation:** [[Confusion Matrix]], [[Accuracy]], [[Precision]], [[Recall]], and [[F1-Score]].

---

### Project 3: [[Diabetes Prediction]] Using [[K-Nearest Neighbours]] ([[KNN]])

- **[[Problem Formulation]]:** Classify whether a patient is diabetic or non-diabetic based on diagnostic medical measurements.
- **[[Unit of Analysis]]:** One individual patient medical record.
- **[[Target Variable]] ($Y$):** `Outcome` (`1 = Diabetic`, `0 = Non-Diabetic`).
- **[[Input Variables]] ($X$):** `Glucose`, `BMI`, `Blood Pressure`, `Insulin`, `Skin Thickness`, `Age`.
- **Data Preparation Pipeline:**
  1. Replace physiologically impossible `0` values (e.g., `Glucose = 0`, `BMI = 0`) with `NaN` and impute using the **[[Median]]**.
  2. **Mandatory [[Feature Scaling]]:** Apply [[Standardization]] or [[Min-Max Scaling]] so high-magnitude features (`Insulin`, `Glucose`) do not dominate [[Euclidean Distance]].
  3. Handle [[Class Imbalance]] on the training set using [[SMOTE]] if diabetic cases are a minority.
  4. Select optimal odd $K$ using [[Stratified K-Fold Cross Validation]].
- **Core Formula ([[Euclidean Distance]]):**
  $$d(p, q) = \sqrt{\sum_{j=1}^{m} (p_j - q_j)^2}$$
- **Evaluation Priority:** Maximize **[[Recall]]** ($\frac{TP}{TP + FN}$) to minimize [[False Negatives]] (missed diabetes diagnoses carry high clinical risk), balanced with **[[F1-Score]]**.

---

### Project 4: [[Customer Segmentation]] Using [[K-Means Clustering]]

- **[[Problem Formulation]]:** Partition customers into distinct behavioral groups for targeted marketing without prior labels.
- **[[Unit of Analysis]]:** One individual customer.
- **[[Input Variables]] ($X$):** `Annual Income`, `Spending Score`, `Age`, or [[RFM Analysis]] metrics (`Recency`, `Frequency`, `Monetary`).
- **Data Preparation Pipeline:**
  1. Remove or cap extreme [[Outliers]] (centroids are sensitive to outliers).
  2. Apply **[[Standardization]]** so all features contribute equally to distance.
- **Core Objective (Minimize [[WCSS]]):**
  $$J = \sum_{k=1}^{K} \sum_{x_i \in C_k} \|x_i - \mu_k\|^2, \qquad \mu_k = \frac{1}{|C_k|} \sum_{x_i \in C_k} x_i$$
- **Selecting Optimal $K$:** Plot [[WCSS]] vs. $K$ using the **[[Elbow Method]]** and validate with the **[[Silhouette Score]]**:
  $$s(i) = \frac{b(i) - a(i)}{\max\big(a(i), b(i)\big)}$$
- **Output:** Business-interpretable customer personas (e.g., *High-Value Loyalists*, *Budget Shoppers*, *High-Income Low-Spenders*).

---

### Project 5: [[Customer Segmentation]] Using [[Hierarchical Clustering]]

- **[[Problem Formulation]]:** Build a nested hierarchy of customer segments to inspect groupings across multiple levels of granularity without pre-specifying $K$.
- **[[Unit of Analysis]]:** One individual customer.
- **[[Input Variables]] ($X$):** Standardized `Annual Income`, `Spending Score`, `Age` / RFM features.
- **Methodology:**
  1. Apply **[[Agglomerative Clustering]]** (bottom-up) using **[[Ward's Linkage]]** to minimize within-cluster variance at each merge:
     $$\Delta(A, B) = \frac{|A||B|}{|A| + |B|} \|\mu_A - \mu_B\|^2$$
  2. Visualize the merge history using a **[[Dendrogram]]**.
  3. Cut the dendrogram horizontally across the longest unbroken vertical distance to determine the optimal number of clusters $K$.
- **Comparison with Project 4:** Produces deterministic results and reveals sub-segment hierarchies, but does not scale well to very large customer databases ($O(n^2)$ to $O(n^3)$).

---

### Project 6: [[Market Basket Analysis]] Using [[Apriori Algorithm]]

- **[[Problem Formulation]]:** Discover frequent product combinations and actionable `if-then` purchasing rules from retail transaction logs.
- **[[Unit of Analysis]]:** One individual shopping transaction (basket).
- **Data Preparation Pipeline:**
  1. Convert raw receipt rows into a **transaction-by-item binary matrix** (one-hot encoded baskets).
  2. Set business-appropriate thresholds for [[Minimum Support]] ($\text{min\_sup}$) and [[Minimum Confidence]] ($\text{min\_conf}$).
- **Algorithm Steps:**
  1. Iteratively generate [[Candidate k-Itemsets]] ($C_k$) from [[Frequent (k-1)-Itemsets]] ($L_{k-1}$) using the [[Join Step]].
  2. Eliminate invalid candidates using the **[[Apriori Property]]** ([[Prune Step]]).
  3. Extract strong [[Association Rules]] $X \rightarrow Y$.
- **Evaluation Formulas:**
  $$\text{Support}(X \rightarrow Y) = \frac{\sigma(X \cup Y)}{N}$$
  $$\text{Confidence}(X \rightarrow Y) = \frac{\text{Support}(X \cup Y)}{\text{Support}(X)}$$
  $$\text{Lift}(X \rightarrow Y) = \frac{\text{Confidence}(X \rightarrow Y)}{\text{Support}(Y)}$$
- **Actionable Filter:** Prioritize rules with **$\text{Lift} > 1$** (positive association) for cross-selling, bundling, and shelf placement.

---

## 3. Master Learning Roadmap

Use the following sequential progression to build conceptual dependencies cleanly from foundation to deployment:

1. **[[Conceptual Foundation]]:**
   [[Business Analytics]] $\rightarrow$ [[Data Mining]] $\rightarrow$ [[Machine Learning]] $\rightarrow$ [[Predictive Modelling]]
2. **[[Data Preparation]]:**
   [[Variable Relationships]] $\rightarrow$ [[Data Transformation]] $\rightarrow$ [[Data Encoding]] $\rightarrow$ [[Feature Scaling]] $\rightarrow$ [[Outlier Detection]] $\rightarrow$ [[Feature Selection]]
3. **[[Supervised Learning]]:**
   [[Linear Regression]] $\rightarrow$ [[Logistic Regression]] $\rightarrow$ [[KNN]] $\rightarrow$ [[Naive Bayes]] $\rightarrow$ [[Decision Trees]] $\rightarrow$ [[Random Forest]] $\rightarrow$ [[SVM]]
4. **[[Model Optimization and Evaluation]]:**
   [[Regularization]] $\rightarrow$ [[Model Evaluation]] $\rightarrow$ [[Cross Validation]] $\rightarrow$ [[Sampling]] $\rightarrow$ [[Handling Imbalanced Data]]
5. **[[Unsupervised Learning]]:**
   [[K-Means Clustering]] $\rightarrow$ [[Hierarchical Clustering]] $\rightarrow$ [[DBSCAN]]
6. **[[Pattern Mining]]:**
   [[Association Rules]] $\rightarrow$ [[Apriori Algorithm]] $\rightarrow$ [[Market Basket Analysis]]
7. **[[Software and Practical Applications]]:**
   [[IBM SPSS]] $\rightarrow$ [[IBM SPSS Modeler]] $\rightarrow$ [[Data Integration]] $\rightarrow$ Practical Projects (1–6)

---

## 4. High-Yield Exam Observations & Study Strategy

> [!tip] Six Critical Exam Rules
> 1. **Supervised Before Unsupervised:** Master [[Regression]] and [[Classification]] before [[Clustering]] because they establish core concepts like [[Target Variable]], [[Cost Function]], [[Overfitting]], and [[Model Evaluation]].
> 2. **Scaling Dependency:** Always remember which algorithms require [[Feature Scaling]] (**[[KNN]]**, **[[SVM]]**, **[[K-Means]]**, **[[Hierarchical Clustering]]**, **[[Ridge]] / [[Lasso]]**, **[[PCA]]**) versus those that are scale-invariant (**[[Decision Trees]]**, **[[Random Forest]]**, **[[Naive Bayes]]**).
> 3. **Classification Evaluation Mastery:** Expect numerical problems requiring hand calculation of [[Accuracy]], [[Precision]], [[Recall]], and [[F1-Score]] directly from a [[Confusion Matrix]].
> 4. **Reliability Trio:** Study [[Sampling]], [[Cross Validation]], and [[Handling Imbalanced Data]] together—never apply scaling, imputation, or [[SMOTE]] before splitting the dataset (prevents [[Data Leakage]]).
> 5. **Comparative Clustering:** Prepare comparison tables contrasting **[[K-Means]]** (spherical, requires $K$, sensitive to outliers), **[[Hierarchical Clustering]]** (dendrogram, no $K$ needed, slow on large data), and **[[DBSCAN]]** (arbitrary shapes, noise-robust, uses $\epsilon$ and $\text{MinPts}$).
> 6. **Software-Specific Topics:** Study the logic of **[[CLEM Expressions]]** and **[[Cross-Record Functions]]** (`@OFFSET`, `@DIFF1`, `@SINCE`) conceptually first, then reinforce them during [[IBM SPSS Modeler]] lab practicals.
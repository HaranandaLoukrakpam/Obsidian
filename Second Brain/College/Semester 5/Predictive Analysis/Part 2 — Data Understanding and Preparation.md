
title: "Part 2 — Data Understanding and Preparation"
tags:
  - predictive-analytics
  - data-preparation
  - feature-engineering
  - data-encoding
  - feature-scaling
  - outlier-detection
  - feature-selection
  - exam-notes
status: complete
---

# Part 2 — Data Understanding and Preparation

---

## 5. Identifying Relationships in Data

### 5.1 Identifying Relationships

Identifying relationships in data is the core of [[Exploratory Data Analysis]] ([[EDA]]). It reveals how [[Input Variables]] interact with each other and with the [[Target Variable]] before modeling begins.

**Analytical Levels:**
- **[[Univariate Analysis]]:** Examines a single variable's distribution, central tendency, and spread (e.g., histograms, boxplots).
- **[[Bivariate Analysis]]:** Examines the relationship between two variables simultaneously (e.g., [[Scatter Plots]], [[Cross-Tabulation]], grouped boxplots).
- **[[Multivariate Analysis]]:** Examines interactions among three or more variables simultaneously (e.g., [[Correlation Matrix]], pair plots, [[Heatmaps]]).

| Variable Pair | Primary Visualization | Statistical Measure |
| :--- | :--- | :--- |
| **Numerical vs. Numerical** | [[Scatter Plot]], Line Chart | [[Pearson Correlation]], [[Spearman Rank Correlation]] |
| **Categorical vs. Categorical** | Stacked Bar Chart, [[Contingency Table]] | [[Chi-Square Test]], [[Cramer's V]] |
| **Categorical vs. Numerical** | Grouped [[Boxplot]], Violin Plot | [[ANOVA]] (F-test), [[t-Test]] |

---

### 5.2 Understanding Relationships between Variables

Relationships between variables are characterized by three dimensions:
1. **Direction:**
   - **[[Positive Relationship]]:** Both variables increase or decrease together.
   - **[[Negative Relationship]] (Inverse):** As one variable increases, the other decreases.
   - **[[No Relationship]]:** Changes in one variable show no systematic pattern in the other.
2. **Form:**
   - **[[Linear Relationship]]:** Constant rate of change; points cluster around a straight line.
   - **[[Non-Linear Relationship]]:** Rate of change varies (e.g., quadratic, exponential, logarithmic curves).
3. **Strength:** How tightly observations cluster around the underlying pattern.

> [!warning] Exam Distinction: Correlation vs. Causation
> **[[Correlation]]** measures statistical association between two variables, whereas **[[Causation]]** means changes in $X$ directly produce changes in $Y$. Two variables may be strongly correlated due to a hidden **[[Confounding Variable]]** (spurious correlation) without any causal link.

---

### 5.3 Correlation between Variables

[[Correlation]] quantifies the strength and direction of a relationship between two numerical variables. It is derived from [[Covariance]].

#### 1. Sample Covariance
Measures how two variables vary together, but its magnitude depends on the units of measurement:

$$\text{Cov}(X, Y) = \frac{1}{n - 1} \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})$$

#### 2. [[Pearson Correlation Coefficient]] ($r$)
Standardizes covariance to a dimensionless scale in $[-1, +1]$. Measures **linear** relationships only:

$$r = \frac{\text{Cov}(X, Y)}{s_X s_Y} = \frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^{n} (x_i - \bar{x})^2} \sqrt{\sum_{i=1}^{n} (y_i - \bar{y})^2}}$$

- $r = +1$: Perfect positive linear correlation.
- $r = -1$: Perfect negative linear correlation.
- $r = 0$: No linear correlation (a non-linear relationship may still exist).

#### 3. [[Spearman's Rank Correlation Coefficient]] ($\rho$)
A non-parametric measure that assesses **monotonic** (linear or non-linear) relationships using ranked values. Useful for [[Ordinal Data]] or datasets with [[Outliers]]:

$$\rho = 1 - \frac{6 \sum_{i=1}^{n} d_i^2}{n(n^2 - 1)}$$

Where $d_i = \text{rank}(x_i) - \text{rank}(y_i)$ is the difference between the ranks of each observation.

---

### 5.4 Understanding Variable Dependencies

Two variables $X$ and $Y$ are **[[Statistically Independent]]** if knowing the value of $X$ provides no information about $Y$:

$$P(X \cap Y) = P(X) \cdot P(Y)$$

If this equality does not hold, the variables are **[[Statistically Dependent]]**.

**Key Dependency Concepts in Predictive Modeling:**
- **[[Feature-Target Dependency]]:** Desired; indicates that an input feature carries predictive signal for the target.
- **[[Multicollinearity]]:** Undesired high dependency among two or more *input features*. It destabilizes regression coefficients and inflates standard errors. Measured via the **[[Variance Inflation Factor]] ([[VIF]])**:

$$\text{VIF}_j = \frac{1}{1 - R_j^2}$$

Where $R_j^2$ is the coefficient of determination obtained by regressing feature $X_j$ on all other input features. A $\text{VIF} > 5$ (or $> 10$) indicates severe multicollinearity.

- **[[Mutual Information]] (MI):** Measures both linear and non-linear dependency between two variables based on information theory:

$$I(X; Y) = \sum_{x \in X} \sum_{y \in Y} P(x, y) \log \left( \frac{P(x, y)}{P(x)P(y)} \right)$$

---

## 6. Data Transformation and Preparation

### 6.1 Introduction to Data Transformation

[[Data Transformation]] is the process of converting raw data into a clean, consistent, and mathematically suitable format for modeling. Raw data frequently violates algorithmic assumptions (such as normality, homoscedasticity, or comparable scales) and contains noise, missing entries, or skewed distributions.

**Primary Objectives:**
- Reduce [[Skewness]] and stabilize [[Variance]].
- Linearize non-linear relationships.
- Construct higher-signal [[Derived Features]].
- Standardize formats across heterogeneous data sources.

---

### 6.2 Using Additional Field Transformations

Mathematical transformations adjust the distribution of continuous numerical fields:

| Transformation | Formula | Primary Use Case |
| :--- | :--- | :--- |
| **[[Log Transformation]]** | $x' = \ln(x)$ or $\ln(x + 1)$ | Corrects strong **right (positive) skewness** (e.g., income, transaction amounts); compresses large values. |
| **[[Square Root Transformation]]** | $x' = \sqrt{x}$ | Mild right skewness; stabilizes variance in count data (Poisson distributions). |
| **[[Reciprocal Transformation]]** | $x' = \frac{1}{x}$ | Severe right skewness; converts rates (e.g., time per unit $\rightarrow$ units per time). |
| **[[Power Transformation]]** | $x' = x^2$ or $x^3$ | Corrects **left (negative) skewness** by expanding higher values. |
| **[[Box-Cox Transformation]]** | $x'(\lambda) = \begin{cases} \frac{x^\lambda - 1}{\lambda} & \lambda \neq 0 \\ \ln(x) & \lambda = 0 \end{cases}$ | Automatically finds optimal parameter $\lambda$ to approximate a [[Normal Distribution]] (requires $x > 0$). |

---

### 6.3 Using Functions to Cleanse and Enrich Data

Data cleansing resolves structural and quality issues, while enrichment augments records with additional context.

- **[[Missing Value Imputation]]:**
  - Numerical: Replace with [[Mean]] (symmetric data), [[Median]] (skewed data), or model-based imputation ([[KNN Imputation]]).
  - Categorical: Replace with [[Mode]] or an explicit `"Unknown"` category.
- **[[String Cleansing Functions]]:** Trimming whitespace, standardizing case (`uppercase`/`lowercase`), removing special characters, and extracting substrings via [[Regular Expressions]] (Regex).
- **[[Date and Time Functions]]:** Parsing timestamps into structured components (`Year`, `Month`, `DayOfWeek`, `IsWeekend`) and computing durations (`DaysSinceLastPurchase`).
- **[[Type Casting]]:** Converting numeric strings (e.g., `"$1,250.00"`) into floating-point numbers and standardizing boolean flags.

---

### 6.4 Deriving and Reclassifying Fields

#### 1. [[Deriving Fields]] (Feature Construction)
Creates new columns by applying mathematical or logical expressions to existing fields:
- **Ratios:** $\text{Debt-to-Income Ratio} = \frac{\text{Total Debt}}{\text{Annual Income}}$
- **Differences:** $\text{Profit} = \text{Revenue} - \text{Cost}$
- **Flags (Binary Indicators):** $\text{IsHighValue} = \begin{cases} 1 & \text{if } \text{Spend} > 1000 \\ 0 & \text{otherwise} \end{cases}$

#### 2. [[Reclassifying Fields]] (Discretization / Binning)
Maps existing values into a smaller, cleaner set of categories:
- **Categorical Grouping:** Merging rare categories (e.g., grouping low-frequency cities into `"Other"`) or standardizing synonyms (`"NY"`, `"N.Y."`, `"New York"` $\rightarrow$ `"NY"`).
- **[[Binning]] (Discretization):** Converting continuous variables into discrete intervals:
  - **[[Equal-Width Binning]]:** Divides the range into $k$ intervals of equal size:
    $$w = \frac{\max(x) - \min(x)}{k}$$
  - **[[Equal-Frequency Binning]] (Quantile Binning):** Divides data so each bin contains approximately the same number of observations.

---

### 6.5 CLEM Expressions

**[[CLEM]]** (**Control Language for Expression Manipulation**) is the expression language used in [[IBM SPSS Modeler]] to manipulate data, derive new fields, filter records, and cleanse values.

**Core Components of CLEM:**
- **[[Field Names]]:** Referenced directly (or enclosed in single quotes if containing spaces, e.g., `'Annual Income'`).
- **[[Operators]]:**
  - Arithmetic: `+`, `-`, `*`, `/`, `**` (exponentiation).
  - Relational: `=`, `/=` (not equal), `<`, `>`, `<=`, `>=`.
  - Logical: `and`, `or`, `not`.
- **[[Conditional Expressions]]:**

  if Age < 18 then "Minor"
  elseif Age <= 60 then "Adult"
  else "Senior"
  endif

- **[[Built-in Functions]]:**
    
    - Missing value checks: `@NULL(field)`, `@BLANK(field)`, `undef`.
        
    - String functions: `stripchar`, `locchar`, `lowertoupper`, `substring`.
        
    - Date functions: `date_days_difference(date1, date2)`, `datetime_year(date)`.
        
    - Mathematical functions: `log(x)`, `sqrt(x)`, `abs(x)`.
        

### 6.6 Cross-Record Functions

[[Cross-Record Functions]] (also called **[[Sequence Functions]]** in CLEM) compute values for the current row by referencing **previous or subsequent rows** in an ordered dataset.

  

**Essential CLEM `@` Cross-Record Functions:**

  

- **`@OFFSET(Field, N)`:** Returns the value of `Field` from $N$ records earlier (lag) or later (lead).
    
- **`@DIFF1(Field)`:** Computes the first-order difference between the current record and the immediately preceding record:
    
    $$\Delta x_t = x_t - x_{t-1}$$
    
- **`@SINCE(Condition)`:** Counts the number of records since `Condition` was last true.
    
- **`@LAST_NON_BLANK(Field)`:** Carries forward the most recent non-missing value (Forward Fill / [[LOCF]]).
    
- **`@MEAN(Field, N)` / `@SUM(Field, N)`:** Computes rolling averages or running totals over the past $N$ records.
    

> [!warning] Exam Note: Sorting Requirement
> 
> Cross-record functions depend strictly on row order. Always **sort** the dataset by Entity ID and Timestamp before applying cross-record functions, and reset calculations when the Entity ID changes (e.g., `if ID /= @OFFSET(ID, 1) then ...`).
> 
>   

### 6.7 Working with Sequential Data

[[Sequential Data]] consists of observations where the **ordering carries critical information** (e.g., time-series sales, sensor streams, clickstreams, financial transactions).

  

**Key Preparation Techniques:**

  

1. **[[Lag Features]]:** Shifting past values of a variable into the current row ($x_{t-1}, x_{t-2}, \dots, x_{t-k}$) so standard tabular models can learn temporal dependencies.
    
2. **[[Rolling Window Statistics]]:** Computing moving averages, moving standard deviations, or cumulative sums over a fixed lookback window $w$:
    
    $$\text{MA}_t(w) = \frac{1}{w} \sum_{i=0}^{w-1} x_{t-i}$$
    
3. **[[Differencing]]:** Subtracting consecutive observations ($x_t - x_{t-1}$) to remove trends and achieve [[Stationarity]].
    
4. **[[Temporal Splitting]]:** Sequential data must **never** be randomly shuffled before train-test splitting; training data must strictly precede test data in time to prevent [[Future Data Leakage]].
    

## 7. Data Encoding

### 7.1 Introduction to Encoding

[[Data Encoding]] is the process of converting [[Categorical Variables]] (text labels or discrete symbols) into numerical representations so that mathematical and machine learning algorithms can process them.

Choosing the wrong encoding introduces artificial mathematical relationships (such as false ordering or distance) that degrade model performance.

### 7.2 Label Encoding

[[Label Encoding]] assigns a unique integer from $0$ to $K - 1$ to each of the $K$ distinct categories in a feature.

  

**Example:** `{"Red": 0, "Green": 1, "Blue": 2}`

  

- **Advantages:** Memory-efficient; does not increase feature dimensionality.
    
- **Disadvantages (The Ordinal Trap):** Introduces an artificial **ordinal hierarchy** and distance ($0 < 1 < 2$, implying `"Blue" > "Red"` and `"Green"` is the average of `"Red"` and `"Blue"`).
    
- **When to Use:**
    
    - Encoding the **[[Target Variable]]** in classification.
        
    - Encoding **[[Ordinal Data]]** (using explicit rank mapping, known as [[Ordinal Encoding]]).
        
    - Safe for [[Tree-Based Models]] (e.g., [[Decision Trees]], [[Random Forest]]), which split on thresholds rather than computing linear combinations, though still risky for nominal features with many levels.
        

### 7.3 One-Hot Encoding

[[One-Hot Encoding]] creates a new binary indicator column ($0$ or $1$) for each unique category. For a feature with $K$ categories, each observation is represented as a sparse binary vector of length $K$ with a single `1` and $K - 1$ `0`s.

  

**Example:**

  

|**Color**|**Color_Red**|**Color_Green**|**Color_Blue**|
|---|---|---|---|
|Red|1|0|0|
|Green|0|1|0|
|Blue|0|0|1|

- **Advantages:** Eliminates false ordinality; ideal for [[Nominal Data]] in linear models, [[SVM]], [[KNN]], and [[Neural Networks]].
    
- **Disadvantages:**
    
    - **[[Curse of Dimensionality]]:** High-cardinality features (e.g., 500 zip codes) create hundreds of sparse columns.
        
    - **[[Dummy Variable Trap]]:** Including all $K$ binary columns creates **perfect [[Multicollinearity]]** because the sum of all columns equals $1$:
        
        $$D_1 + D_2 + \dots + D_K = 1$$
        
    - **Solution:** Drop one reference category, keeping $K - 1$ dummy columns ([[Dummy Encoding]]) for linear and logistic regression models.
        

### 7.4 Handling Categorical Variables

Selecting the optimal encoding strategy depends on **variable type** and **cardinality** (number of unique categories):

  

|**Technique**|**Best For**|**Mechanism**|**Key Risk**|
|---|---|---|---|
|**[[One-Hot Encoding]]**|Low-cardinality [[Nominal Data]]|Binary column per category|Dimensionality explosion|
|**[[Ordinal Encoding]]**|[[Ordinal Data]] (e.g., Low/Med/High)|Explicit rank integers ($1, 2, 3$)|Assumes equal spacing between ranks|
|**[[Frequency Encoding]]**|High-cardinality nominal data|Replaces category with its count or proportion|Collisions if two categories share the same frequency|
|**[[Target Encoding]]** (Mean Encoding)|High-cardinality nominal data|Replaces category with the mean of the [[Target Variable]] for that category|High risk of [[Overfitting]] and [[Target Leakage]] (requires cross-validation/smoothing)|

## 8. Feature Scaling

### 8.1 Introduction to Feature Scaling

[[Feature Scaling]] transforms numerical input features so that they operate on a comparable scale. Without scaling, features with large numerical ranges (e.g., `Annual Income`: $20{,}000$–$200{,}000$) dominate features with small ranges (e.g., `Age`: $18$–$70$).

**Algorithms That REQUIRE Feature Scaling:**

- **Distance-Based:** [[KNN]], [[K-Means Clustering]], [[Hierarchical Clustering]], [[SVM]] (RBF/linear kernels).
    
- **Gradient-Based:** [[Linear Regression]] (with gradient descent), [[Logistic Regression]], [[Neural Networks]].
    
- **Variance-Based:** [[PCA]] (Principal Component Analysis).
    
- **Regularized Models:** [[Ridge Regression]] ($L_2$) and [[Lasso Regression]] ($L_1$).
    

**Algorithms INVARIANT to Feature Scaling:**

- **Tree-Based Models:** [[Decision Trees]], [[Random Forest]], [[XGBoost]], [[LightGBM]] (splits depend only on monotonic ordering, not magnitude).
    

> [!warning] Exam Rule: Preventing Data Leakage
> 
> Always compute scaling parameters ($\mu$, $\sigma$, $x_{\min}$, $x_{\max}$) **exclusively on the [[Training Set]]**, then apply those exact parameters to transform the [[Validation Set]] and [[Test Set]].
> 
>   

### 8.2 Feature Normalization

[[Feature Normalization]] rescales data into a bounded range (commonly $[0, 1]$) or scales individual feature vectors to have a unit norm.

**Unit Vector Normalization ($L_2$ Normalization):**

Scales each observation vector $x$ so its Euclidean length equals $1$ (widely used in [[Text Mining]] and [[Cosine Similarity]]):

  

$$x_{\text{norm}} = \frac{x}{\|x\|_2} = \frac{x}{\sqrt{\sum_{j=1}^{p} x_j^2}}$$

_(Note: In introductory coursework, "Normalization" is also commonly used synonymously with [[Min-Max Scaling]].)_

  

### 8.3 Standardization

[[Standardization]] (also called **[[Z-Score Normalization]]**) centers a feature around a mean of $0$ with a standard deviation of $1$:


$$z = \frac{x - \mu}{\sigma}$$

Where $\mu$ is the feature mean and $\sigma$ is the feature standard deviation.

**Key Properties:**


- Output is **unbounded** (values are not restricted to $[0, 1]$).
    
- Preserves the shape of the original distribution (does _not_ turn a skewed distribution into a normal one).
    
- **More robust to [[Outliers]]** than Min-Max scaling because outliers do not compress the rest of the data into a tiny interval.
    

### 8.4 Min-Max Scaling

[[Min-Max Scaling]] linearly rescales all values of a feature into a fixed range, typically $[0, 1]$:

  

$$x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$$

To rescale into an arbitrary range $[a, b]$:

  

$$x' = a + \frac{(x - x_{\min})(b - a)}{x_{\max} - x_{\min}}$$

**Key Properties:**

  

- Guarantees all transformed values fall strictly within $[0, 1]$ (or $[a, b]$).
    
- Preserves zero entries in sparse data if $x_{\min} = 0$.
    
- **Highly sensitive to [[Outliers]]:** A single extreme maximum value squashes all normal observations near $0$.
    

### 8.5 Difference between Normalization and Standardization

| **Dimension**               | **[[Normalization]] (Min-Max Scaling)**                                 | **[[Standardization]] (Z-Score)**                                               |
| --------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Formula**                 | $x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$                         | $z = \frac{x - \mu}{\sigma}$                                                    |
| **Output Range**            | Strictly bounded: $[0, 1]$ (or $[a, b]$)                                | Unbounded (typically $[-3, +3]$ for normal data)                                |
| **Mean & Std Dev**          | Mean and standard deviation vary                                        | Always $\mu = 0$ and $\sigma = 1$                                               |
| **Sensitivity to Outliers** | **High** (outliers distort $x_{\min}$ and $x_{\max}$)                   | **Low / Moderate** (outliers remain visible without compressing normal data)    |
| **Distribution Assumption** | None (good when data is not Gaussian)                                   | Preferred when data is roughly Gaussian or algorithms assume zero-centered data |
| **Best Used For**           | [[Neural Networks]] (image pixel intensities), [[KNN]] without outliers | [[PCA]], [[Linear Regression]], [[Logistic Regression]], [[SVM]], [[K-Means]]   |

## 9. Outlier Detection and Treatment

### 9.1 Introduction to Outliers

An [[Outlier]] is an observation that deviates markedly from the majority of the data, raising suspicion that it was generated by a different mechanism.

**Types of Outliers:**

1. **[[Point Outliers]] (Global):** A single data point far outside the overall distribution (e.g., a $50,000 credit card charge on an account with $50 average spend).
    
2. **[[Contextual Outliers]] (Conditional):** Abnormal only within a specific context (e.g., $30^\circ\text{C}$ is normal in summer, but an outlier in winter).
    
3. **[[Collective Outliers]]:** A subset of points that collectively deviate from the dataset even if individual points appear normal (e.g., a sustained flatline in an ECG signal).

**Common Causes:** Data entry errors, sensor malfunctions, measurement noise, or genuine rare events (e.g., fraud).
### 9.2 Outlier Detection Using the IQR Method

The **[[Interquartile Range]] ([[IQR]])** method is a **non-parametric** technique based on quartiles, making it effective for **skewed distributions**.

**Step-by-Step Formula:**

1. Compute the first quartile $Q_1$ (25th percentile) and third quartile $Q_3$ (75th percentile).
    
2. Compute the IQR:
    
    $$\text{IQR} = Q_3 - Q_1$$
    
3. Define the **[[Lower Fence]]** and **[[Upper Fence]]**:
    
    $$\text{Lower Fence} = Q_1 - 1.5 \times \text{IQR}$$
    
    $$\text{Upper Fence} = Q_3 + 1.5 \times \text{IQR}$$
    
1. Any observation $x < \text{Lower Fence}$ or $x > \text{Upper Fence}$ is flagged as an **outlier**. (Using $3.0 \times \text{IQR}$ identifies _extreme_ outliers.)
### 9.3 Outlier Detection Using Z-Score

The **[[Z-Score Method]]** is a **parametric** technique that assumes the feature follows an approximately **[[Normal Distribution]]**.

  

$$Z = \frac{x - \mu}{\sigma}$$

- Based on the **[[Empirical Rule]]** (68–95–99.7 rule), 99.7% of normally distributed data lies within $\pm 3\sigma$ of the mean.
    
- **Detection Rule:** Flag observation $x$ as an outlier if:
    
    $$|Z| > 3 \quad (\text{or } |Z| > 2.5 \text{ for stricter thresholds})$$
    

**Limitation (Masking Effect):** Because $\mu$ and $\sigma$ are themselves pulled toward extreme values, severe outliers can hide themselves. The **[[Modified Z-Score]]** solves this using the [[Median]] and [[Median Absolute Deviation]] ([[MAD]]):

  

$$M_i = \frac{0.6745(x_i - \tilde{x})}{\text{MAD}}, \quad \text{where } \text{MAD} = \text{median}(|x_i - \tilde{x}|)$$

Flagged if $|M_i| > 3.5$.

  

### 9.4 Outlier Removal

Before treating outliers, determine whether they represent **errors** (fix/remove) or **valid extreme events** (retain/cap).

  

**Treatment Strategies:**

  

1. **[[Trimming]] (Deletion):** Remove outlier rows entirely. Appropriate only when outliers are confirmed errors and represent a very small fraction of the dataset.
    
2. **[[Winsorization]] (Capping / Flooring):** Replace extreme values with the nearest boundary value (e.g., capping at the Upper/Lower Fence or the 1st and 99th percentiles). Preserves sample size while limiting distortion.
    
3. **[[Transformation]]:** Apply [[Log Transformation]] or [[Square Root Transformation]] to compress extreme values naturally.
    
4. **[[Imputation]]:** Treat confirmed erroneous outliers as missing values and impute them using the median.
    
5. **[[Separate Modeling]]:** Retain outliers and use robust algorithms (e.g., [[Random Forest]], [[Huber Regression]]).
    

### 9.5 Effects of Outliers on Predictive Models

- **Statistical Distortion:** Severely inflates [[Mean]], [[Variance]], and [[Standard Deviation]]; distorts [[Pearson Correlation]].
    
- **[[Linear Regression]]:** Because [[Ordinary Least Squares]] (OLS) minimizes _squared_ residuals $\sum (y_i - \hat{y}_i)^2$, a single outlier exerts disproportionate leverage, tilting the entire regression line.
    
- **[[K-Means Clustering]]:** Pulls cluster [[Centroids]] away from the true dense core of the data.
    
- **[[KNN]] and [[SVM]]:** Distorts distance calculations and shifts decision boundaries (especially in hard-margin SVM).
    
- **[[Tree-Based Models]]:** Largely **robust** to outliers in _input features_ because splits are based on rank/thresholds, though outliers in the _target variable_ can still affect regression trees using MSE.
    

## 10. Feature Selection

### 10.1 Introduction to Feature Selection

[[Feature Selection]] is the process of selecting a subset of the most relevant [[Input Variables]] for model construction while discarding redundant, noisy, or irrelevant features.

  

**Why Feature Selection Matters:**

  

- Mitigates the **[[Curse of Dimensionality]]**.
    
- Reduces **[[Overfitting]]** and improves generalization.
    
- Decreases training time and storage costs.
    
- Enhances **[[Model Interpretability]]**.
    

**Three Main Categories of Feature Selection:**

  

1. **[[Filter Methods]]:** Rank features independently of any learning algorithm using statistical measures (Variance Threshold, Pearson Correlation, Chi-Square, ANOVA, Mutual Information). Fast and scalable.
    
2. **[[Wrapper Methods]]:** Evaluate feature subsets by repeatedly training and scoring a specific model ([[Forward Selection]], [[Backward Elimination]], [[Recursive Feature Elimination]] — RFE). High accuracy, computationally expensive.
    
3. **[[Embedded Methods]]:** Perform feature selection automatically during model training ([[Lasso Regression]] $L_1$ regularization, [[Decision Tree]] / [[Random Forest]] feature importance).
    

### 10.2 Feature Selection Using Variance Threshold

[[Variance Threshold]] is an **unsupervised filter method** that removes features whose variance falls below a specified threshold $\tau$.

  

$$\text{Var}(X) = \frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})^2 < \tau$$

- **Zero-Variance Features ($\text{Var}(X) = 0$):** Constant columns (every row has the same value) carry zero predictive information and are always removed.
    
- **Near-Zero Variance Features:** Columns where almost all observations share a single value (e.g., 99.8% zeros) rarely contribute useful signal.
    
- **Limitation:** Ignores the [[Target Variable]] completely—a low-variance feature might still be strongly predictive, and variance depends on feature scale (requires normalization before comparing non-zero thresholds).
    

### 10.3 Feature Selection Using Pearson Correlation

A **supervised filter method** for **numerical features** and a **numerical target** (regression).

**Two-Step Application:**

1. **Feature–Target Correlation (Relevance):** Retain features with a high absolute Pearson correlation $|r(X_j, Y)|$ with the target variable.
    
2. **Feature–Feature Correlation (Redundancy):** Compute the [[Correlation Matrix]] among input features. If two features $X_a$ and $X_b$ have $|r(X_a, X_b)| > 0.85$ (indicating [[Multicollinearity]]), drop the one that has the lower correlation with the target $Y$.
    

**Limitation:** Captures **linear** relationships only; misses strong non-linear dependencies (e.g., $Y = X^2$).

  

### 10.4 Feature Selection Using Chi-Square Test

The **[[Chi-Square Test of Independence]]** ($\chi^2$) is a **supervised filter method** used when both the **input feature** and the **target variable** are **[[Categorical Data]]** (classification).

  

**Hypotheses:**

  

- **[[Null Hypothesis]] ($H_0$):** The feature and the target variable are independent (feature is irrelevant).
    
- **[[Alternative Hypothesis]] ($H_1$):** The feature and the target variable are dependent (feature is relevant).
    

**Formula:**

  

$$\chi^2 = \sum \frac{(O_i - E_i)^2}{E_i}$$

Where:

  

- $O_i$ = Observed frequency in cell $i$ of the [[Contingency Table]].
    
- $E_i$ = Expected frequency under independence:
    

$$E_{rc} = \frac{(\text{Row } r \text{ Total}) \times (\text{Column } c \text{ Total})}{\text{Grand Total}}$$

**Degrees of Freedom:**

  

$$df = (R - 1)(C - 1)$$

**Decision Rule:** A **higher $\chi^2$ score** (and a **lower [[p-value]]**, typically $p < 0.05$) rejects $H_0$, indicating strong dependence—meaning the feature should be **selected**.

### 10.5 Comparing Feature Selection Techniques

|**Technique**|**Category**|**Input Feature Type**|**Target Type**|**Detects Non-Linearity?**|**Key Strength**|**Key Limitation**|
|---|---|---|---|---|---|---|
|**[[Variance Threshold]]**|Unsupervised Filter|Numerical / Binary|None required|N/A|Extremely fast; removes constant/quasi-constant features|Ignores relationship with target variable|
|**[[Pearson Correlation]]**|Supervised Filter|Numerical|Numerical|No (Linear only)|Identifies both relevance and [[Multicollinearity]]|Misses non-linear relationships; sensitive to outliers|
|**[[Chi-Square Test]]** ($\chi^2$)|Supervised Filter|Categorical (non-negative)|Categorical|Yes (Categorical association)|Ideal for categorical classification and text features|Requires non-negative categorical/count data; sensitive to small expected counts ($E_i < 5$)|
|**[[ANOVA]] F-Test**|Supervised Filter|Numerical|Categorical|No (Mean differences)|Evaluates numerical predictors for classification|Assumes normality and equal variance across classes|
|**[[RFE]] (Wrapper)**|Wrapper|Any|Any|Yes (Model-dependent)|Captures feature interactions|Computationally expensive; risk of overfitting|
|**[[Lasso]] ($L_1$)**|Embedded|Numerical|Numerical / Binary|No (Linear)|Performs selection and regularization simultaneously|Requires feature scaling; arbitrary selection among correlated features|
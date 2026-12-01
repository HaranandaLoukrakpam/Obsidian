---
title: "Part 3 — Supervised Machine Learning"
tags:
  - predictive-analytics
  - supervised-learning
  - regression
  - classification
  - machine-learning
  - exam-notes
status: complete
---

# Part 3 — Supervised Machine Learning

---

## 11. Linear Regression

### 11.1 Introduction to Linear Regression

[[Linear Regression]] is a parametric [[Supervised Learning]] algorithm used to model the linear relationship between one or more [[Independent Variables]] ($X$) and a continuous [[Dependent Variable]] ($Y$). It assumes that the target variable can be approximated as a weighted linear combination of the input features plus an error term.

**Key Assumptions (LINE):**
- **[[Linearity]]:** The relationship between $X$ and the mean of $Y$ is linear.
- **[[Independence]]:** Observations and residuals are independent of each other.
- **[[Normality]]:** Residuals are normally distributed with mean zero.
- **[[Equal Variance]] ([[Homoscedasticity]]):** The variance of residuals is constant across all levels of $X$.
- **No [[Multicollinearity]]:** Input features are not highly correlated with one another.

---

### 11.2 Simple Linear Regression

[[Simple Linear Regression]] models the relationship between a **single** independent variable $x$ and a continuous target variable $y$ by fitting a straight line (the [[Line of Best Fit]]):

$$\hat{y} = \beta_0 + \beta_1 x$$

Where:
- $\hat{y}$ is the predicted value.
- $\beta_0$ is the [[Y-Intercept]] (value of $\hat{y}$ when $x = 0$).
- $\beta_1$ is the [[Slope]] (change in $\hat{y}$ for a one-unit increase in $x$).

**Closed-Form [[Ordinary Least Squares]] (OLS) Estimates:**

$$\beta_1 = \frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^{n} (x_i - \bar{x})^2}$$

$$\beta_0 = \bar{y} - \beta_1 \bar{x}$$

---

### 11.3 Multiple Linear Regression

[[Multiple Linear Regression]] extends simple linear regression to **$p$ independent variables** ($x_1, x_2, \dots, x_p$):

$$\hat{y} = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_p x_p$$

Each coefficient $\beta_j$ represents the expected change in $y$ for a one-unit increase in $x_j$, holding all other features constant.

---

### 11.4 Regression Equation

In population form, the [[Regression Equation]] includes the irreducible random error term $\epsilon$:

$$Y = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \dots + \beta_p X_p + \epsilon$$

In **Matrix Form** (for $n$ observations and $p$ features):

$$\mathbf{Y} = \mathbf{X}\boldsymbol{\beta} + \boldsymbol{\epsilon}$$

Where $\mathbf{X}$ is the $n \times (p+1)$ [[Design Matrix]] (first column of $1$s for the intercept) and $\boldsymbol{\beta}$ is the $(p+1) \times 1$ parameter vector.

---

### 11.5 Cost Function

The [[Cost Function]] (or [[Loss Function]]) measures how poorly the model's predictions $\hat{y}_i$ match the actual values $y_i$. Linear regression minimizes the **[[Mean Squared Error]] ([[MSE]])**:

$$J(\boldsymbol{\beta}) = \frac{1}{2n} \sum_{i=1}^{n} (\hat{y}_i - y_i)^2 = \frac{1}{2n} \sum_{i=1}^{n} \left( \beta_0 + \sum_{j=1}^{p} \beta_j x_{ij} - y_i \right)^2$$

*(The factor $\frac{1}{2}$ simplifies the derivative during optimization.)*

---

### 11.6 Model Training and Prediction

Training finds the optimal parameter vector $\boldsymbol{\beta}$ that minimizes $J(\boldsymbol{\beta})$ using one of two primary methods:

1. **[[Normal Equation]] (Closed-Form Analytical Solution):**
   $$\boldsymbol{\beta} = (\mathbf{X}^T \mathbf{X})^{-1} \mathbf{X}^T \mathbf{Y}$$
   - Exact solution with no learning rate required.
   - Computationally expensive for large feature counts ($O(p^3)$ matrix inversion); fails if $\mathbf{X}^T\mathbf{X}$ is singular (multicollinearity).

2. **[[Gradient Descent]] (Iterative Optimization):**
   Updates each parameter iteratively in the opposite direction of the gradient until convergence:
   $$\beta_j := \beta_j - \alpha \frac{\partial J(\boldsymbol{\beta})}{\partial \beta_j}$$
   $$\beta_j := \beta_j - \frac{\alpha}{n} \sum_{i=1}^{n} (\hat{y}_i - y_i) x_{ij}$$
   Where $\alpha$ is the [[Learning Rate]]. Scales efficiently to large datasets.

**Prediction:** Once $\boldsymbol{\beta}$ is learned, plug any new feature vector $\mathbf{x}_{\text{new}}$ into $\hat{y} = \mathbf{x}_{\text{new}}^T \boldsymbol{\beta}$.

---

### 11.7 House Price Prediction Using Linear Regression

- **[[Target Variable]] ($Y$):** House Price (continuous, e.g., in USD or INR).
- **[[Input Features]] ($X$):** Area in sq. ft. ($x_1$), Number of Bedrooms ($x_2$), Age of Property ($x_3$), Location Score ($x_4$).
- **Workflow:**
  1. Clean missing values and remove extreme price [[Outliers]].
  2. Apply [[One-Hot Encoding]] to categorical location features.
  3. Split into [[Training Set]] (80%) and [[Test Set]] (20%).
  4. Fit the [[Multiple Linear Regression]] model to learn $\beta_0, \beta_1, \dots, \beta_p$.
  5. Evaluate using [[RMSE]] and [[R-Squared]] ($R^2$).
- **Interpretation:** If $\beta_1 = 250$, each additional square foot increases the predicted house price by $250$, holding bedrooms, age, and location constant.

---

## 12. Logistic Regression

### 12.1 Introduction to Logistic Regression

Despite its name, [[Logistic Regression]] is a **[[Classification]]** algorithm (not regression). It models the **probability** that an observation belongs to a specific discrete class—most commonly [[Binary Classification]] ($Y \in \{0, 1\}$).

---

### 12.2 Linear Regression vs Logistic Regression

| Dimension | [[Linear Regression]] | [[Logistic Regression]] |
| :--- | :--- | :--- |
| **Task Type** | [[Regression]] | [[Classification]] |
| **Target Variable ($Y$)** | Continuous numerical | Discrete / Categorical ($0$ or $1$) |
| **Output Range** | $(-\infty, +\infty)$ | Bounded probability $[0, 1]$ |
| **Activation / Link** | Identity (straight line) | [[Sigmoid Function]] (S-shaped curve) |
| **Cost Function** | [[Mean Squared Error]] (MSE) | [[Binary Cross-Entropy]] ([[Log Loss]]) |
| **Optimization** | OLS / Gradient Descent | [[Maximum Likelihood Estimation]] (MLE) via Gradient Descent |

---

### 12.3 Sigmoid Function

Linear regression outputs $z = \beta_0 + \beta_1 x_1 + \dots + \beta_p x_p$ can fall outside $[0, 1]$, making them invalid probabilities. Logistic regression passes $z$ through the **[[Sigmoid Function]]** ([[Logistic Function]]) $\sigma(z)$:

$$\sigma(z) = \frac{1}{1 + e^{-z}}$$

- As $z \rightarrow +\infty$, $\sigma(z) \rightarrow 1$.
- As $z \rightarrow -\infty$, $\sigma(z) \rightarrow 0$.
- At $z = 0$, $\sigma(0) = 0.5$.

---

### 12.4 Probability Estimation

The estimated probability that $Y = 1$ given input $X$ is:

$$\hat{p} = P(Y = 1 \mid X) = \frac{1}{1 + e^{-(\beta_0 + \beta_1 x_1 + \dots + \beta_p x_p)}}$$

**[[Log-Odds]] ([[Logit]] Transformation):**
Taking the natural logarithm of the [[Odds]] ($\frac{p}{1 - p}$) yields a linear equation in $X$:

$$\text{logit}(p) = \ln\left(\frac{p}{1 - p}\right) = \beta_0 + \beta_1 x_1 + \dots + \beta_p x_p$$

**Cost Function — [[Binary Cross-Entropy]] ([[Log Loss]]):**
MSE is non-convex for logistic regression; therefore, [[Log Loss]] is minimized instead:

$$J(\boldsymbol{\beta}) = -\frac{1}{n} \sum_{i=1}^{n} \Big[ y_i \ln(\hat{p}_i) + (1 - y_i) \ln(1 - \hat{p}_i) \Big]$$

---

### 12.5 Binary Classification

To convert the continuous probability $\hat{p} \in [0, 1]$ into a discrete class label $\hat{y} \in \{0, 1\}$, a **[[Decision Threshold]]** $\tau$ (default $\tau = 0.5$) is applied:

$$\hat{y} = \begin{cases} 1 & \text{if } \hat{p} \ge \tau \\ 0 & \text{if } \hat{p} < \tau \end{cases}$$

Adjusting $\tau$ controls the trade-off between [[Precision]] and [[Recall]] (e.g., lowering $\tau$ in medical screening catches more positive cases at the cost of more false positives).

---

### 12.6 Student Success Prediction Using Logistic Regression

- **[[Target Variable]] ($Y$):** Exam Outcome (`1 = Pass`, `0 = Fail`).
- **[[Input Features]] ($X$):** Study Hours ($x_1$), Attendance Percentage ($x_2$), Previous GPA ($x_3$).
- **Workflow:**
  1. Standardize numerical features.
  2. Fit Logistic Regression to estimate $\beta_0, \beta_1, \beta_2, \beta_3$.
  3. Compute $P(\text{Pass} \mid X)$ using the sigmoid function.
  4. Classify as `Pass` if $\hat{p} \ge 0.5$, else `Fail`.
  5. Evaluate with [[Confusion Matrix]], [[Accuracy]], [[Precision]], [[Recall]], [[F1-Score]], and [[ROC-AUC]].

---

## 13. K-Nearest Neighbours (KNN)

### 13.1 Introduction to KNN

[[K-Nearest Neighbours]] ([[KNN]]) is a **non-parametric**, **instance-based**, **[[Lazy Learning]]** algorithm used for both [[Classification]] and [[Regression]]. It makes no assumptions about the underlying data distribution and builds no explicit mathematical model during training—it simply memorizes the training dataset.

---

### 13.2 Working Principle of KNN

Given a new query point $x_q$:
1. Choose the number of neighbors $K$.
2. Compute the **distance** between $x_q$ and every observation in the training set.
3. Sort all training observations by ascending distance and select the **$K$ closest neighbors**.
4. **Aggregate Predictions:**
   - **[[Classification]]:** Assign the majority class label among the $K$ neighbors ([[Majority Voting]]).
   - **[[Regression]]:** Compute the average (or distance-weighted average) of the target values of the $K$ neighbors:
     $$\hat{y} = \frac{1}{K} \sum_{i \in N_K(x_q)} y_i$$

---

### 13.3 Distance Metrics

Let $p = (p_1, p_2, \dots, p_m)$ and $q = (q_1, q_2, \dots, q_m)$ be two feature vectors:

- **[[Euclidean Distance]]** ($L_2$ norm — default for continuous data):
  $$d_{\text{Euclidean}}(p, q) = \sqrt{\sum_{j=1}^{m} (p_j - q_j)^2}$$

- **[[Manhattan Distance]]** ($L_1$ norm — robust to outliers, grid-like paths):
  $$d_{\text{Manhattan}}(p, q) = \sum_{j=1}^{m} |p_j - q_j|$$

- **[[Minkowski Distance]]** (generalized form; $r=1$ gives Manhattan, $r=2$ gives Euclidean):
  $$d_{\text{Minkowski}}(p, q) = \left( \sum_{j=1}^{m} |p_j - q_j|^r \right)^{\frac{1}{r}}$$

- **[[Hamming Distance]]** (for categorical/binary features): Counts the number of positions where corresponding attributes differ.

---

### 13.4 Choosing the Value of K

The [[Hyperparameter]] $K$ directly controls the [[Bias-Variance Tradeoff]]:

- **Small $K$ (e.g., $K = 1$):** Low bias, **high variance** ([[Overfitting]]). Decision boundary is jagged and highly sensitive to noise and outliers.
- **Large $K$ (e.g., $K = n$):** High bias, **low variance** ([[Underfitting]]). Decision boundary becomes overly smooth and may ignore local structure.

**Best Practices:**
- Use an **odd value of $K$** for binary classification to avoid tie votes.
- Common starting heuristic: $K \approx \sqrt{n}$.
- Select optimal $K$ empirically using **[[k-Fold Cross-Validation]]** (plotting validation error vs. $K$ — the [[Elbow Method]]).

---

### 13.5 Effect of Feature Scaling on KNN

Because KNN relies strictly on **distance calculations**, it is **highly sensitive to feature scales**. If `Annual Income` ranges from $20{,}000$ to $200{,}000$ while `Age` ranges from $18$ to $70$, the distance formula will be completely dominated by `Annual Income`, effectively ignoring `Age`.

Therefore, **[[Standardization]]** (Z-score) or **[[Min-Max Scaling]]** is mandatory before training KNN.

---

### 13.6 Diabetes Prediction Using KNN

- **[[Target Variable]] ($Y$):** Diabetes Diagnosis (`1 = Diabetic`, `0 = Non-Diabetic`).
- **[[Input Features]] ($X$):** Glucose Level, BMI, Blood Pressure, Insulin, Age, Skin Thickness.
- **Workflow:**
  1. Handle zero/missing medical measurements (e.g., impute impossible `0` BMI or Glucose values with median).
  2. Apply [[Standardization]] so Glucose and BMI contribute equally to Euclidean distance.
  3. Tune $K$ via cross-validation.
  4. Classify new patients by majority vote of the $K$ most similar historical patient profiles.

---

## 14. Naive Bayes

### 14.1 Introduction to Naive Bayes

[[Naive Bayes]] is a family of fast, probabilistic [[Classification]] algorithms grounded in **[[Bayes' Theorem]]**. It is particularly effective for high-dimensional datasets such as [[Text Classification]], spam filtering, and sentiment analysis.

---

### 14.2 Bayes' Theorem

[[Bayes' Theorem]] calculates the probability of a hypothesis (class $C$) given observed evidence (features $X$):

$$P(C \mid X) = \frac{P(X \mid C) \cdot P(C)}{P(X)}$$

Where:
- $P(C \mid X)$: **[[Posterior Probability]]** — probability of class $C$ given features $X$.
- $P(X \mid C)$: **[[Likelihood]]** — probability of observing features $X$ given class $C$.
- $P(C)$: **[[Prior Probability]]** — baseline probability of class $C$ before seeing $X$.
- $P(X)$: **[[Evidence]] (Marginal Likelihood)** — normalizing constant across all classes.

---

### 14.3 Conditional Probability

[[Conditional Probability]] is the probability of an event $A$ occurring given that another event $B$ has already occurred:

$$P(A \mid B) = \frac{P(A \cap B)}{P(B)}, \quad P(B) > 0$$

---

### 14.4 Naive Independence Assumption

For a feature vector $X = (x_1, x_2, \dots, x_p)$, Naive Bayes makes the **"naive" assumption** that all input features are **[[Conditionally Independent]]** of each other given the class label $C$:

$$P(x_1, x_2, \dots, x_p \mid C) = \prod_{j=1}^{p} P(x_j \mid C)$$

**Classification Decision Rule ([[Maximum A Posteriori]] — MAP):**
Since $P(X)$ is constant for all classes, the predicted class $\hat{y}$ is:

$$\hat{y} = \arg\max_{C} \left[ P(C) \prod_{j=1}^{p} P(x_j \mid C) \right]$$

> [!warning] Exam Note: Zero-Frequency Problem & Laplace Smoothing
> If a categorical feature value never appears with class $C$ in the training set, $P(x_j \mid C) = 0$, which wipes out the entire product to $0$. **[[Laplace Smoothing]]** (Additive Smoothing) prevents this by adding $\alpha$ (typically $\alpha = 1$) to every count:
> $$P(x_j \mid C) = \frac{\text{count}(x_j, C) + \alpha}{\text{count}(C) + \alpha \cdot V}$$
> Where $V$ is the number of unique values for feature $j$.

---

### 14.5 Types of Naive Bayes

| Variant | Feature Type | Likelihood Distribution Assumption | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **[[Gaussian Naive Bayes]]** | Continuous numerical | Features follow a [[Normal Distribution]] per class: $P(x_j \mid C) = \frac{1}{\sqrt{2\pi\sigma_C^2}} \exp\left(-\frac{(x_j - \mu_C)^2}{2\sigma_C^2}\right)$ | Medical data, sensor measurements, Iris dataset |
| **[[Multinomial Naive Bayes]]** | Discrete counts / frequencies | Multinomial distribution (word counts / TF-IDF) | [[Text Classification]], document categorization, spam detection |
| **[[Bernoulli Naive Bayes]]** | Binary ($0$ or $1$) | Bernoulli distribution (presence or absence of a feature) | Short text classification, binary keyword indicators |

---

### 14.6 Classification Using Naive Bayes

**Step-by-Step Procedure:**
1. Compute the **[[Prior Probability]]** $P(C_k)$ for each class from training frequencies.
2. Compute the **[[Likelihood]]** $P(x_j \mid C_k)$ for each feature (applying Laplace smoothing if discrete, or estimating $\mu, \sigma^2$ if Gaussian).
3. For a new observation, compute the unnormalized posterior $P(C_k) \prod_{j=1}^{p} P(x_j \mid C_k)$ for every class (often using log-probabilities to prevent numerical underflow).
4. Assign the class with the highest posterior probability.

---

## 15. Decision Tree and Random Forest

### 15.1 Introduction to Decision Trees

A [[Decision Tree]] is a non-parametric [[Supervised Learning]] algorithm that partitions the feature space recursively into rectangular regions using a sequence of `if-then-else` rules. It supports both [[Classification]] and [[Regression]] ([[CART]] — Classification and Regression Trees) and is highly interpretable.

---

### 15.2 Structure of a Decision Tree

A decision tree is an inverted tree graph composed of **nodes** (decision tests or outcomes) and **branches** (outcomes of a test). Starting from the top, an observation traverses downward by evaluating feature conditions until it reaches a terminal node that outputs the final prediction.

---

### 15.3 Root Node, Internal Node and Leaf Node

- **[[Root Node]]:** The topmost node representing the entire dataset; it performs the first and most informative split.
- **[[Internal Node]] (Decision Node):** Represents a test/condition on a specific input feature and splits the data into child branches.
- **[[Branch]] (Edge):** Represents the outcome of a decision rule (e.g., `Age <= 30` vs. `Age > 30`).
- **[[Leaf Node]] (Terminal Node):** Has no child nodes; holds the final predicted class label (classification) or mean numerical value (regression).

---

### 15.4 Entropy

[[Entropy]] measures the **impurity, randomness, or uncertainty** in a dataset $S$ containing $K$ classes:

$$H(S) = -\sum_{k=1}^{K} p_k \log_2(p_k)$$

Where $p_k$ is the proportion of observations belonging to class $k$.
- $H(S) = 0$: **Pure node** (all observations belong to a single class).
- $H(S) = 1$ (for binary classification): **Maximum impurity** (50/50 split).

---

### 15.5 Information Gain

[[Information Gain]] ([[IG]]) measures the **reduction in entropy** achieved by splitting dataset $S$ on attribute $A$. Algorithms like [[ID3]] and [[C4.5]] select the feature with the **highest Information Gain** at each node:

$$\text{IG}(S, A) = H(S) - \sum_{v \in \text{Values}(A)} \frac{|S_v|}{|S|} H(S_v)$$

Where $S_v$ is the subset of $S$ for which attribute $A$ has value $v$.

---

### 15.6 Gini Impurity

[[Gini Impurity]] (used by the [[CART]] algorithm) measures the probability of misclassifying a randomly chosen observation if it were labeled according to the class distribution in the node:

$$\text{Gini}(S) = 1 - \sum_{k=1}^{K} p_k^2$$

- $\text{Gini}(S) = 0$: Pure node.
- $\text{Gini}(S) = 0.5$ (for binary classification): Maximum impurity.
- **Advantage over Entropy:** Computationally faster because it avoids logarithm calculations.

---

### 15.7 Decision Tree Classification

**Recursive Splitting Algorithm:**
1. Start at the [[Root Node]] with all training samples.
2. Evaluate all candidate features and split thresholds using [[Information Gain]] or [[Gini Impurity]].
3. Select the split that produces the purest child nodes.
4. Repeat recursively on each child node until a **[[Stopping Criterion]]** is met (pure node, maximum depth reached, or minimum samples per leaf).
5. Apply **[[Pruning]]** (Pre-pruning or Post-pruning) to remove branches that memorize noise and prevent [[Overfitting]].

---

### 15.8 Introduction to Random Forest

[[Random Forest]] is an **[[Ensemble Learning]]** algorithm that combines multiple [[Decision Trees]] to produce a more accurate, stable, and generalized prediction. It relies on **[[Bagging]]** (Bootstrap Aggregating) combined with **[[Feature Randomness]]**.

---

### 15.9 Working Principle of Random Forest

1. **[[Bootstrapping]] (Row Sampling):** Generate $B$ different training subsets by randomly sampling observations **with replacement** from the original dataset.
2. **[[Feature Subspace Sampling]] (Column Sampling):** At each split in each tree, consider only a random subset of $m$ features (typically $m = \sqrt{p}$ for classification and $m = p/3$ for regression). This **decorrelates** the trees so strong features do not dominate every tree.
3. **Independent Tree Growth:** Grow each tree deeply without pruning.
4. **[[Aggregation]]:**
   - **Classification:** [[Majority Voting]] across all $B$ trees.
   - **Regression:** Average of predictions across all $B$ trees:
     $$\hat{y} = \frac{1}{B} \sum_{b=1}^{B} \hat{y}^{(b)}$$

---

### 15.10 Decision Tree vs Random Forest

| Dimension | [[Decision Tree]] | [[Random Forest]] |
| :--- | :--- | :--- |
| **Model Type** | Single tree | Ensemble of $B$ decorrelated trees |
| **Variance / Overfitting** | **High variance** (prone to overfitting) | **Low variance** (averaging reduces overfitting) |
| **Accuracy** | Moderate | High and robust |
| **Interpretability** | High (easy to visualize and explain) | Low ("black box", though provides [[Feature Importance]]) |
| **Training Speed** | Fast | Slower (trains many trees, though parallelizable) |
| **Sensitivity to Data Changes** | High (small data changes alter the tree) | Low (stable across perturbations) |

---

## 16. Support Vector Machine (SVM)

### 16.1 Introduction to SVM

[[Support Vector Machine]] ([[SVM]]) is a powerful [[Supervised Learning]] algorithm primarily used for [[Classification]] (and [[Support Vector Regression]] — SVR). Its core objective is to find the **optimal separating [[Hyperplane]]** that maximizes the geometric margin between classes.

---

### 16.2 Hyperplane

A [[Hyperplane]] is a decision boundary that separates classes in an $n$-dimensional feature space (a line in 2D, a flat plane in 3D, a hyperplane in higher dimensions):

$$\mathbf{w}^T \mathbf{x} + b = 0$$

Where $\mathbf{w}$ is the [[Weight Vector]] (normal to the hyperplane) and $b$ is the [[Bias]] (intercept).
- Points with $\mathbf{w}^T \mathbf{x} + b > 0$ are classified as $+1$.
- Points with $\mathbf{w}^T \mathbf{x} + b < 0$ are classified as $-1$.

---

### 16.3 Support Vectors

[[Support Vectors]] are the **critical training data points lying closest to the hyperplane** (on or inside the margin boundaries). They satisfy:

$$y_i (\mathbf{w}^T \mathbf{x}_i + b) = 1$$

Only the support vectors determine the position and orientation of the hyperplane—removing non-support-vector points does not change the decision boundary.

---

### 16.4 Margin

The [[Margin]] is the perpendicular distance between the two parallel margin boundaries ($\mathbf{w}^T \mathbf{x} + b = +1$ and $\mathbf{w}^T \mathbf{x} + b = -1$):

$$\text{Margin} = \frac{2}{\|\mathbf{w}\|}$$

Maximizing the margin is equivalent to minimizing $\frac{1}{2} \|\mathbf{w}\|^2$:

- **[[Hard-Margin SVM]]** (for perfectly linearly separable data):
  $$\min_{\mathbf{w}, b} \frac{1}{2} \|\mathbf{w}\|^2 \quad \text{subject to } y_i(\mathbf{w}^T \mathbf{x}_i + b) \ge 1$$

- **[[Soft-Margin SVM]]** (allows controlled misclassifications via [[Slack Variables]] $\xi_i \ge 0$):
  $$\min_{\mathbf{w}, b, \boldsymbol{\xi}} \frac{1}{2} \|\mathbf{w}\|^2 + C \sum_{i=1}^{n} \xi_i \quad \text{subject to } y_i(\mathbf{w}^T \mathbf{x}_i + b) \ge 1 - \xi_i$$
  Where $C$ is the regularization parameter: **Large $C$** penalizes misclassifications heavily (narrow margin, risk of overfitting); **Small $C$** allows a wider margin (more tolerance for errors, higher bias).

---

### 16.5 Linear and Non-Linear SVM

- **[[Linear SVM]]:** Used when classes can be separated by a straight line or flat hyperplane in the original input space.
- **[[Non-Linear SVM]]:** Used when classes cannot be separated linearly. It applies the **[[Kernel Trick]]**, implicitly mapping input data into a higher-dimensional feature space where a linear hyperplane *can* separate the classes—without explicitly computing the high-dimensional coordinates.

---

### 16.6 Kernel Functions

A [[Kernel Function]] $K(\mathbf{x}_i, \mathbf{x}_j) = \phi(\mathbf{x}_i)^T \phi(\mathbf{x}_j)$ computes the dot product in the transformed space directly:

| Kernel Name | Formula | Best Use Case |
| :--- | :--- | :--- |
| **[[Linear Kernel]]** | $K(\mathbf{x}_i, \mathbf{x}_j) = \mathbf{x}_i^T \mathbf{x}_j$ | Linearly separable data, high-dimensional text data |
| **[[Polynomial Kernel]]** | $K(\mathbf{x}_i, \mathbf{x}_j) = (\gamma \mathbf{x}_i^T \mathbf{x}_j + r)^d$ | Curved boundaries with polynomial feature interactions |
| **[[RBF Kernel]] (Gaussian)** | $K(\mathbf{x}_i, \mathbf{x}_j) = \exp\left(-\gamma \|\mathbf{x}_i - \mathbf{x}_j\|^2\right)$ | General-purpose non-linear boundaries (most common default) |
| **[[Sigmoid Kernel]]** | $K(\mathbf{x}_i, \mathbf{x}_j) = \tanh(\gamma \mathbf{x}_i^T \mathbf{x}_j + r)$ | Neural-network-like decision boundaries |

---

### 16.7 Applications of SVM

- **[[Text and Document Classification]]:** Spam filtering, news categorization (excels in high-dimensional sparse spaces).
- **[[Image Recognition]]:** Face detection, handwritten digit recognition.
- **[[Bioinformatics]]:** Gene expression classification and protein structure prediction.
- **[[Fraud Detection]]:** Identifying anomalous financial transactions.

---

## 17. Regularization Techniques

### 17.1 Introduction to Regularization

[[Regularization]] is a technique that adds a **penalty term** to the model's [[Cost Function]] to discourage overly large parameter weights ($\beta_j$). By constraining model complexity, regularization prevents [[Overfitting]] and improves generalization on unseen data.

$$\text{Regularized Cost} = \text{Loss Function} + \lambda \cdot \text{Penalty}(\boldsymbol{\beta})$$

Where $\lambda \ge 0$ is the **[[Regularization Parameter]]** controlling penalty strength ($\lambda = 0$ reverts to standard OLS; larger $\lambda$ shrinks coefficients more aggressively).

---

### 17.2 Overfitting and Underfitting

- **[[Underfitting]] (High Bias):** The model is too simple to capture the underlying trend in the data. Results in **high training error** and **high test error**.
- **[[Overfitting]] (High Variance):** The model is overly complex and memorizes random noise in the training set. Results in **very low training error** but **high test error**.
- **[[Good Fit]] (Optimal Generalization):** Low training error and low test error.

---

### 17.3 Bias-Variance Trade-off

Total expected prediction error decomposes into three parts:

$$\text{Total Error} = \text{Bias}^2 + \text{Variance} + \text{Irreducible Error}$$

- **[[Bias]]:** Error from overly simplistic assumptions in the learning algorithm.
- **[[Variance]]:** Error from excessive sensitivity to small fluctuations in the training set.
- **Trade-off:** Increasing model complexity reduces bias but increases variance. Regularization intentionally introduces a small amount of bias to achieve a much larger reduction in variance, lowering total test error.

---

### 17.4 Ridge Regression (L2 Regularization)

[[Ridge Regression]] applies **[[L2 Regularization]]**, adding a penalty proportional to the **sum of squared coefficients** (excluding the intercept $\beta_0$):

$$J_{\text{Ridge}}(\boldsymbol{\beta}) = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2 + \lambda \sum_{j=1}^{p} \beta_j^2$$

**Closed-Form Solution:**

$$\boldsymbol{\beta}_{\text{Ridge}} = (\mathbf{X}^T \mathbf{X} + \lambda \mathbf{I})^{-1} \mathbf{X}^T \mathbf{Y}$$

- Shrinks coefficients smoothly **toward zero**, but **never sets them to exact zero**.
- Highly effective when **[[Multicollinearity]]** is present or when most features contribute modestly to the target.

---

### 17.5 Lasso Regression (L1 Regularization)

[[Lasso Regression]] (*Least Absolute Shrinkage and Selection Operator*) applies **[[L1 Regularization]]**, adding a penalty proportional to the **sum of absolute values of coefficients**:

$$J_{\text{Lasso}}(\boldsymbol{\beta}) = \sum_{i=1}^{n} (y_i - \hat{y}_i)^2 + \lambda \sum_{j=1}^{p} |\beta_j|$$

- Because the $L_1$ constraint region is a diamond with sharp corners on the axes, Lasso forces unimportant feature coefficients to **exact zero** ($\beta_j = 0$).
- Performs **automatic [[Feature Selection]]**, producing **sparse models**.

*(Note: **[[Elastic Net]]** combines both $L_1$ and $L_2$ penalties: $\lambda_1 \sum |\beta_j| + \lambda_2 \sum \beta_j^2$.)*

---

### 17.6 Ridge vs Lasso Regression

| Dimension                      | [[Ridge Regression]]                                                            | [[Lasso Regression]]                                                   |         |     |
| :----------------------------- | :------------------------------------------------------------------------------ | :--------------------------------------------------------------------- | ------- | --- |
| **Regularization Type**        | **[[L2 Regularization]]**                                                       | **[[L1 Regularization]]**                                              |         |     |
| **Penalty Term**               | $\lambda \sum_{j=1}^{p} \beta_j^2$                                              | $\lambda \sum_{j=1}^{p}                                                | \beta_j | $   |
| **Effect on Coefficients**     | Shrinks coefficients toward $0$, **never exact $0$**                            | Shrinks less important coefficients to **exact $0$**                   |         |     |
| **Feature Selection**          | No (retains all features)                                                       | **Yes** (produces sparse models)                                       |         |     |
| **Handling Multicollinearity** | Distributes weights evenly across correlated features                           | Arbitrarily selects one feature and zeros out the others               |         |     |
| **Closed-Form Solution**       | Yes: $(\mathbf{X}^T\mathbf{X} + \lambda \mathbf{I})^{-1}\mathbf{X}^T\mathbf{Y}$ | No (solved via iterative optimization like Coordinate Descent)         |         |     |
| **Best Used When**             | Many features have small/moderate effects; multicollinearity exists             | Only a few features are truly important (high-dimensional sparse data) |         |     |
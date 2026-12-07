---

subject: Machine Learning  
unit: Unit 3  
title: Supervised Learning - Regression and Classification  
tags:

- machine-learning
    
- supervised-learning
    
- regression
    
- classification
    
- model-evaluation
    

---

# Unit 3 — Supervised Learning: Regression and Classification

## 1. Regression

### 1.1 Introduction to Regression

[[Regression]] is a supervised machine learning technique used to predict continuous numerical values based on one or more input features.

It establishes a mathematical relationship between independent variables (features) and a dependent variable (target).

**Examples:**

- Predicting house prices.
    
- Estimating employee salaries.
    
- Forecasting sales revenue.
    
- Predicting temperature.
    
- Estimating product demand.
    

**Characteristics:**

1. Uses labelled training data.
    
2. Predicts continuous numerical outputs.
    
3. Identifies relationships between variables.
    
4. Can be used for forecasting and estimation.
    
5. Evaluated using metrics such as MAE, MSE and RMSE.
    

### 1.2 Types of Regression

The two fundamental regression approaches covered in this unit are:

1. [[Simple Linear Regression]]
    
2. [[Multiple Linear Regression]]
    

---

### 1.3 Simple Linear Regression

#### Definition

[[Simple Linear Regression]] is a supervised learning algorithm that models the relationship between one independent variable (X) and one dependent variable (Y) using a straight line.

It is used to predict the value of Y based on X.

#### A. Linear Regression Equation

The general equation is:

$$  
\hat{y}=b_0+b_1x  
$$

Where:

- ŷ = Predicted output.
    
- x = Independent variable.
    
- b₀ = Y-intercept.
    
- b₁ = Slope or regression coefficient.
    

**Meaning of Coefficients:**

**1. Intercept (b₀)**

The intercept represents the predicted value of Y when X is zero.

**2. Slope (b₁)**

The slope represents the expected change in Y for a one-unit increase in X.

#### B. Mathematical Intuition

Linear Regression attempts to find the best-fitting straight line through the observed data points.

The best-fitting line minimizes the total squared difference between actual and predicted values.

**Example:**

Suppose we want to predict a student's marks based on the number of study hours.

- X = Study Hours.
    
- Y = Examination Marks.
    

As study hours increase, marks may also increase.

The algorithm identifies the relationship between these two variables and generates a regression equation.

<LearningViz type_id="LEAST_SQUARE_REGRESSION"/>

#### C. Ordinary Least Squares (OLS)

[[Ordinary Least Squares (OLS)]] is a mathematical method used to estimate the coefficients of a linear regression model by minimizing the sum of squared residuals.

The objective function is:

$$  
SSE=\sum_{i=1}^{n}(y_i-\hat{y}_i)^2  
$$

Where:

- SSE = Sum of Squared Errors.
    
- yᵢ = Actual value.
    
- ŷᵢ = Predicted value.
    
- n = Number of observations.
    

The algorithm selects coefficients that minimize SSE.

**For simple linear regression:**

The slope is calculated as:

$$  
b_1=\frac{\sum(x_i-\bar{x})(y_i-\bar{y})}  
{\sum(x_i-\bar{x})^2}  
$$

The intercept is:

$$  
b_0=\bar{y}-b_1\bar{x}  
$$

Where:

- x̄ = Mean of X.
    
- ȳ = Mean of Y.
    

#### D. Residuals

[[Residuals]] are the differences between actual observed values and predicted values.

Formula:

$$  
e_i=y_i-\hat{y}_i  
$$

Where:

- eᵢ = Residual.
    
- yᵢ = Actual value.
    
- ŷᵢ = Predicted value.
    

**Example:**

If:

- Actual marks = 80.
    
- Predicted marks = 75.
    

Then:

$$  
Residual=80-75=5  
$$

A positive residual means the model underestimated the actual value.

A negative residual means the model overestimated the actual value.

**Importance of Residuals:**

- Measure prediction errors.
    
- Help evaluate model fit.
    
- Identify unusual observations.
    
- Help detect nonlinearity and unequal error variance.
    

#### E. Worked Example: Simple Linear Regression

**Problem:**

A teacher wants to predict examination marks based on study hours.

|Study Hours (X)|Marks (Y)|
|---|---|
|1|40|
|2|50|
|3|60|
|4|70|
|5|80|

Find the linear regression equation and predict marks for a student who studies for 6 hours.

**Step 1: Calculate the means**

$$  
\bar{x}=\frac{1+2+3+4+5}{5}=3  
$$

$$  
\bar{y}=\frac{40+50+60+70+80}{5}=60  
$$

**Step 2: Calculate the slope**

$$  
b_1=\frac{\sum(x_i-\bar{x})(y_i-\bar{y})}  
{\sum(x_i-\bar{x})^2}  
$$

|X|Y|X - 3|Y - 60|Product|(X - 3)²|
|---|---|---|---|---|---|
|1|40|-2|-20|40|4|
|2|50|-1|-10|10|1|
|3|60|0|0|0|0|
|4|70|1|10|10|1|
|5|80|2|20|40|4|
|**Total**||||**100**|**10**|

Therefore:

$$  
b_1=\frac{100}{10}=10  
$$

**Step 3: Calculate the intercept**

$$  
b_0=\bar{y}-b_1\bar{x}  
$$

$$  
b_0=60-(10\times3)=30  
$$

**Step 4: Write the regression equation**

$$  
\boxed{\hat{y}=30+10x}  
$$

**Step 5: Predict marks for 6 study hours**

$$  
\hat{y}=30+10(6)  
$$

$$  
\boxed{\hat{y}=90}  
$$

**Final Answer:** The predicted examination marks are 90.

---

### 1.4 Multiple Linear Regression

#### Definition

[[Multiple Linear Regression]] is a supervised learning algorithm that predicts a continuous dependent variable using two or more independent variables.

Unlike Simple Linear Regression, which uses one feature, Multiple Linear Regression uses multiple features to make predictions.

**Example: House Price Prediction**

A house price may depend on:

- Area.
    
- Number of bedrooms.
    
- Number of bathrooms.
    
- Location.
    
- Property age.
    

#### A. Multiple Linear Regression Equation

The general equation is:

$$  
\hat{y}=b_0+b_1x_1+b_2x_2+\cdots+b_nx_n  
$$

Where:

- ŷ = Predicted output.
    
- b₀ = Intercept.
    
- b₁, b₂, ..., bₙ = Regression coefficients.
    
- x₁, x₂, ..., xₙ = Independent variables.
    

#### B. Hyperplane Intuition

[[Hyperplane]] is a mathematical surface that separates or represents relationships between data points in a multidimensional feature space.

In Simple Linear Regression, the model produces a straight line.

In Multiple Linear Regression:

- Two independent variables produce a plane in three-dimensional feature space.
    
- Three or more independent variables produce a hyperplane in higher-dimensional feature space.
    

The model attempts to find the best-fitting hyperplane that minimizes the sum of squared residuals.

#### C. Coefficient Interpretation

Each regression coefficient represents the expected change in the target variable when its corresponding feature increases by one unit, assuming all other features remain constant.

**Example:**

Suppose the model is:

$$  
Price=10+5(Area)+3(Bedrooms)  
$$

Interpretation:

- Intercept = 10.
    
- Area coefficient = 5.
    
- Bedroom coefficient = 3.
    

If area increases by one unit, the predicted price increases by 5 units, keeping the number of bedrooms constant.

If bedrooms increase by one, predicted price increases by 3 units, keeping area constant.

#### D. Worked Example: Multiple Linear Regression

**Problem:**

Predict house prices using area and number of bedrooms.

Suppose the trained model is:

$$  
Price=10+5(Area)+3(Bedrooms)  
$$

A house has:

- Area = 1000 units.
    
- Bedrooms = 3.
    

Find the predicted price.

**Step 1: Identify the coefficients**

- b₀ = 10.
    
- b₁ = 5.
    
- b₂ = 3.
    

**Step 2: Substitute the values**

$$  
Price=10+5(1000)+3(3)  
$$

**Step 3: Calculate**

$$  
Price=10+5000+9  
$$

$$  
\boxed{Price=5019}  
$$

**Final Answer:** The predicted price is 5019 units.

Note: This example uses a hypothetical trained equation; the coefficients are not calculated from a training dataset.

#### E. Assumptions of Linear Regression

1. **Linearity:** The relationship between predictors and the expected target is linear.
    
2. **Independence:** Observations and errors should be appropriately independent.
    
3. **Homoscedasticity:** Error variance should be approximately constant.
    
4. **Normality of Errors:** Residuals should be approximately normally distributed for conventional small-sample statistical inference.
    
5. **No Perfect Multicollinearity:** Independent variables should not be perfectly linearly dependent.
    

---

### 1.5 Simple Linear Regression vs Multiple Linear Regression

|Parameter|Simple Linear Regression|Multiple Linear Regression|
|---|---|---|
|Independent Variables|One|Two or more|
|Equation|y = b₀ + b₁x|y = b₀ + b₁x₁ + ... + bₙxₙ|
|Geometry|Straight line|Hyperplane|
|Complexity|Simple|More complex|
|Interpretation|Easier|Requires controlling other variables|
|Example|Marks based on study hours|House price based on multiple features|

---

## 2. Classification

### 2.1 Introduction to Classification

[[Classification]] is a supervised machine learning technique used to predict categorical or discrete output labels based on input features.

The model learns from labelled training data and assigns new observations to predefined classes.

**Examples:**

- Spam or Not Spam.
    
- Fraud or Legitimate.
    
- Pass or Fail.
    
- Disease Positive or Negative.
    
- Customer Churn or No Churn.
    

### 2.2 Types of Classification

**1. [[Binary Classification]]**

Classification involving two possible output classes.

Example: Spam or Not Spam.

**2. [[Multiclass Classification]]**

Classification involving more than two mutually exclusive classes.

Example: Classifying an image as Cat, Dog, or Bird.

**3. [[Multilabel Classification]]**

A single observation can belong to multiple classes simultaneously.

Example: An image may contain a Person, Car, and Tree.

### 2.3 Regression vs Classification

|Parameter|Regression|Classification|
|---|---|---|
|Output|Continuous numerical value|Discrete category|
|Objective|Predict quantity|Predict class|
|Example|House price prediction|Spam detection|
|Algorithms|Linear Regression|Logistic Regression|
|Metrics|MAE, MSE, RMSE|Accuracy, Precision, Recall|

---

## 3. Logistic Regression

### 3.1 Definition

[[Logistic Regression]] is a supervised learning algorithm primarily used for classification problems.

Despite its name, it is a classification algorithm rather than a regression algorithm.

It estimates the probability that an observation belongs to a particular class.

### 3.2 Linear Score

The algorithm first calculates a linear combination of input features.

$$  
z=b_0+b_1x_1+b_2x_2+\cdots+b_nx_n  
$$

Where:

- z = Linear score.
    
- b₀ = Intercept.
    
- bᵢ = Coefficients.
    
- xᵢ = Input features.
    

However, this linear score can take any real value, so it cannot directly represent a probability.

### 3.3 Sigmoid Function

[[Sigmoid Function]] converts the linear score into a probability between 0 and 1.

Formula:

$$  
\sigma(z)=\frac{1}{1+e^{-z}}  
$$

Where:

- z = Linear score.
    
- e = Euler's mathematical constant.
    

**Properties:**

1. Output lies between 0 and 1.
    
2. Produces an S-shaped curve.
    
3. Output can be interpreted as a probability for binary classification.
    
4. A score of zero produces a probability of 0.5.
    

<LearningViz type_id="CLASSIFICATION_THRESHOLD"/>

### 3.4 Probability Thresholds

A [[Classification Threshold]] is the probability cutoff used to convert predicted probabilities into class labels.

The default threshold for binary classification is commonly 0.5.

**Decision Rule:**

- If P ≥ 0.5 → Class 1.
    
- If P < 0.5 → Class 0.
    

Example:

|Predicted Probability|Threshold|Predicted Class|
|---|---|---|
|0.85|0.5|Positive|
|0.70|0.5|Positive|
|0.40|0.5|Negative|
|0.15|0.5|Negative|

**Important:**

Changing the threshold affects classification performance.

- Lower threshold generally increases recall but may increase false positives.
    
- Higher threshold generally increases precision but may increase false negatives.
    

### 3.5 Worked Example: Logistic Regression

**Problem:**

A logistic regression model predicts whether a student will pass based on study hours.

Suppose:

$$  
z=-4+1.2x  
$$

Where:

- x = Study hours.
    
- z = Linear score.
    

Predict whether a student studying for 5 hours will pass.

**Step 1: Calculate the linear score**

$$  
z=-4+1.2(5)  
$$

$$  
z=2  
$$

**Step 2: Apply the sigmoid function**

$$  
P(y=1)=\frac{1}{1+e^{-2}}  
$$

$$  
P(y=1)\approx0.881  
$$

**Step 3: Apply the classification threshold**

Threshold = 0.5.

Since:

$$  
0.881>0.5  
$$

**Final Answer:**

- Probability of passing = 88.1%.
    
- Predicted class = Pass (1).
    

---

## 4. Decision Trees

### 4.1 Definition

[[Decision Tree]] is a supervised learning algorithm used for classification and regression.

It makes predictions by dividing data into smaller subsets using a sequence of decision rules.

The structure resembles a tree with branches and nodes.

### 4.2 Components of a Decision Tree

#### A. [[Root Node]]

The root node is the starting point of the decision tree and represents the entire dataset.

#### B. [[Internal Node]]

An internal node represents a decision or condition based on a particular feature.

#### C. [[Leaf Node]]

A leaf node represents the final prediction or output class.

#### D. [[Branch]]

A branch represents the outcome of a decision and connects one node to another.

**Example: Loan Approval**

- Root Node: Credit Score.
    
- Internal Node: Monthly Income.
    
- Leaf Node: Loan Approved or Rejected.
    

### 4.3 Gini Impurity

[[Gini Impurity]] is a measure used by classification decision trees to determine how mixed the classes are within a dataset.

It measures the probability of incorrectly classifying a randomly selected observation if its label were assigned according to the class distribution of the node.

Formula:

$$  
Gini=1-\sum_{i=1}^{C}p_i^2  
$$

Where:

- C = Number of classes.
    
- pᵢ = Proportion of observations belonging to class i.
    

**Interpretation:**

- Gini = 0: Pure node.
    
- Higher Gini: Greater class mixture.
    
- For two equally represented classes, Gini = 0.5.
    

### 4.4 Worked Example: Gini Impurity

**Problem:**

A dataset contains 10 students:

- 6 Pass.
    
- 4 Fail.
    

Calculate Gini Impurity.

**Step 1: Calculate class probabilities**

$$  
P(Pass)=\frac{6}{10}=0.6  
$$

$$  
P(Fail)=\frac{4}{10}=0.4  
$$

**Step 2: Apply the formula**

$$  
Gini=1-[P(Pass)^2+P(Fail)^2]  
$$

$$  
Gini=1-[0.6^2+0.4^2]  
$$

$$  
Gini=1-[0.36+0.16]  
$$

$$  
\boxed{Gini=0.48}  
$$

**Final Answer:** The Gini Impurity is 0.48.

### 4.5 How a Decision Tree Selects Splits

A decision tree evaluates possible splits and chooses one that reduces impurity.

For Gini-based splitting:

$$  
Gini_{split}=\sum_{j=1}^{m}\frac{N_j}{N}Gini_j  
$$

Where:

- m = Number of child nodes.
    
- N = Total observations in the parent node.
    
- Nⱼ = Observations in child node j.
    
- Giniⱼ = Gini impurity of child node j.
    

The Gini reduction is:

$$  
GiniGain=Gini_{parent}-Gini_{split}  
$$

The tree generally prefers the split with the highest impurity reduction.

### 4.6 Advantages and Limitations

**Advantages:**

- Easy to understand and visualize.
    
- Handles numerical and categorical features with suitable preprocessing.
    
- Requires little feature scaling.
    
- Can model nonlinear relationships.
    

**Limitations:**

- Can overfit training data.
    
- Sensitive to small changes in the dataset.
    
- A single tree may have lower predictive performance than an ensemble.
    
- Greedy splitting does not guarantee a globally optimal tree.
    

---

## 5. K-Nearest Neighbors (kNN)

### 5.1 Definition

[[K-Nearest Neighbors (KNN)]] is a supervised learning algorithm that predicts the class of a new observation based on the classes of its K nearest training observations.

It is an instance-based or lazy learning algorithm because it stores training data and performs calculations when a new prediction is required.

### 5.2 Working Principle

1. Choose the value of K.
    
2. Calculate the distance between the new observation and training observations.
    
3. Identify the K nearest neighbors.
    
4. Count the class labels of the neighbors.
    
5. Assign the majority class to the new observation.
    

### 5.3 Euclidean Distance

[[Euclidean Distance]] measures the straight-line distance between two points in a multidimensional space.

For two-dimensional points:

$$  
d=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}  
$$

For n-dimensional points:

$$  
d(P,Q)=\sqrt{\sum_{i=1}^{n}(p_i-q_i)^2}  
$$

### 5.4 Majority Voting

[[Majority Voting]] is the process of assigning a new observation to the class that appears most frequently among its K nearest neighbors.

Example:

Suppose K = 5.

The nearest neighbors have the following classes:

- Class A = 3.
    
- Class B = 2.
    

The new observation is assigned to Class A.

### 5.5 Worked Example: KNN

**Problem:**

A new student must be classified as Pass or Fail based on study hours and attendance.

The training data is:

|Student|Study Hours (X)|Attendance (Y)|Class|
|---|---|---|---|
|A|2|60|Fail|
|B|3|65|Fail|
|C|6|80|Pass|
|D|7|85|Pass|
|E|5|75|Pass|

New student:

- Study Hours = 4.
    
- Attendance = 70.
    

Use K = 3.

**Step 1: Calculate Euclidean distances**

Formula:

$$  
d=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}  
$$

Distance from A:

$$  
d_A=\sqrt{(4-2)^2+(70-60)^2}  
$$

$$  
d_A=\sqrt{104}\approx10.20  
$$

Distance from B:

$$  
d_B=\sqrt{(4-3)^2+(70-65)^2}  
$$

$$  
d_B=\sqrt{26}\approx5.10  
$$

Distance from C:

$$  
d_C=\sqrt{(4-6)^2+(70-80)^2}  
$$

$$  
d_C=\sqrt{104}\approx10.20  
$$

Distance from D:

$$  
d_D=\sqrt{(4-7)^2+(70-85)^2}  
$$

$$  
d_D=\sqrt{234}\approx15.30  
$$

Distance from E:

$$  
d_E=\sqrt{(4-5)^2+(70-75)^2}  
$$

$$  
d_E=\sqrt{26}\approx5.10  
$$

**Step 2: Identify the three nearest neighbors**

|Student|Distance|Class|
|---|---|---|
|B|5.10|Fail|
|E|5.10|Pass|
|A|10.20|Fail|

**Step 3: Apply Majority Voting**

- Pass = 1.
    
- Fail = 2.
    

**Final Answer:** The new student is classified as Fail.

Note: Feature scaling is important in KNN when input variables have different numerical ranges.

### 5.6 Choosing the Value of K

- Small K: Sensitive to noise and may overfit.
    
- Large K: Produces smoother decision boundaries but may underfit.
    
- Odd K: Often preferred in binary classification to reduce ties.
    

The best K can be selected using validation or cross-validation.

### 5.7 Advantages and Limitations

**Advantages:**

- Simple and easy to understand.
    
- No explicit model training phase.
    
- Supports multiclass classification.
    
- Can model nonlinear decision boundaries.
    

**Limitations:**

- Computationally expensive during prediction.
    
- Sensitive to feature scaling.
    
- Sensitive to irrelevant features.
    
- Requires storing training data.
    
- Performance can decrease in high-dimensional spaces.
    

---

## 6. Support Vector Machines (SVM)

### 6.1 Definition

[[Support Vector Machine (SVM)]] is a supervised learning algorithm used primarily for classification. It identifies an optimal decision boundary that separates different classes.

The algorithm attempts to maximize the margin between the closest observations of different classes.

### 6.2 Hyperplane

[[Hyperplane]] is a decision boundary that separates different classes in a feature space.

In two-dimensional space, the hyperplane is a line.

In three-dimensional space, it is a plane.

In higher-dimensional space, it is called a hyperplane.

General equation:

$$  
w^Tx+b=0  
$$

Where:

- w = Weight vector.
    
- x = Input feature vector.
    
- b = Bias or intercept.
    

### 6.3 Margin Maximization

[[Margin Maximization]] is the process of selecting a decision boundary that maximizes the distance between the boundary and the nearest training observations from different classes.

A larger margin generally improves the model's ability to generalize to unseen data.

For a linearly separable dataset, the margin width is:

$$  
Margin=\frac{2}{||w||}  
$$

SVM aims to maximize this margin, equivalently minimizing:

$$  
\frac{1}{2}||w||^2  
$$

subject to appropriate classification constraints.

### 6.4 Support Vectors

[[Support Vectors]] are the training observations closest to the decision boundary.

They are particularly important because they determine the position and orientation of the optimal separating hyperplane.

**Characteristics:**

- Closest points to the decision boundary.
    
- Determine the margin.
    
- Influence the position of the hyperplane.
    
- Can be critical even if the dataset contains many other observations.
    

### 6.5 Types of SVM

**1. Linear SVM**

Used when classes can be separated using a straight-line hyperplane.

**2. Nonlinear SVM**

Used when classes cannot be separated effectively using a linear boundary.

It uses [[Kernel Trick]] to transform the similarity relationships between observations into a higher-dimensional feature space.

Common kernels:

- Linear Kernel.
    
- Polynomial Kernel.
    
- Radial Basis Function (RBF) Kernel.
    
- Sigmoid Kernel.
    

### 6.6 Advantages and Limitations

**Advantages:**

- Effective in high-dimensional spaces.
    
- Works well when classes have a clear margin.
    
- Supports nonlinear classification using kernels.
    
- Can be effective when the number of features is large relative to the number of observations.
    

**Limitations:**

- Can be computationally expensive on large datasets.
    
- Requires careful parameter and kernel selection.
    
- Sensitive to feature scaling.
    
- Less interpretable than simple linear models.
    

---

## 7. Model Evaluation for Classification

### 7.1 Introduction

[[Classification Model Evaluation]] is the process of measuring how effectively a classification algorithm predicts the correct class labels.

The most common evaluation tool is the [[Confusion Matrix]].

### 7.2 Confusion Matrix

A confusion matrix compares actual class labels with predicted class labels.

|Actual / Predicted|Positive|Negative|
|---|---|---|
|Positive|True Positive (TP)|False Negative (FN)|
|Negative|False Positive (FP)|True Negative (TN)|

### 7.3 Components of Confusion Matrix

#### A. [[True Positive (TP)]]

The actual class is positive, and the model correctly predicts positive.

Example: A patient has a disease, and the model predicts disease.

#### B. [[True Negative (TN)]]

The actual class is negative, and the model correctly predicts negative.

Example: A patient is healthy, and the model predicts healthy.

#### C. [[False Positive (FP)]]

The actual class is negative, but the model predicts positive.

Example: A healthy patient is incorrectly classified as having a disease.

Also known as a Type I Error in the corresponding hypothesis-testing framework.

#### D. [[False Negative (FN)]]

The actual class is positive, but the model predicts negative.

Example: A patient has a disease, but the model predicts healthy.

Also known as a Type II Error in the corresponding hypothesis-testing framework.

### 7.4 Worked Example: Confusion Matrix

**Problem:**

A disease detection model is tested on 100 patients.

The results are:

- True Positive = 40.
    
- True Negative = 50.
    
- False Positive = 5.
    
- False Negative = 5.
    

Construct the confusion matrix.

**Solution:**

|Actual / Predicted|Disease|Healthy|
|---|---|---|
|Disease|40 (TP)|5 (FN)|
|Healthy|5 (FP)|50 (TN)|

Total observations:

$$  
40+50+5+5=100  
$$

### 7.5 Classification Evaluation Metrics

Using the above confusion matrix:

#### A. Accuracy

Accuracy measures the proportion of correct predictions among all predictions.

Formula:

$$  
Accuracy=\frac{TP+TN}{TP+TN+FP+FN}  
$$

Substitution:

$$  
Accuracy=\frac{40+50}{40+50+5+5}  
$$

$$  
Accuracy=\frac{90}{100}=0.90  
$$

**Answer: 90%**

#### B. Precision

Precision measures the proportion of predicted positive cases that are actually positive.

Formula:

$$  
Precision=\frac{TP}{TP+FP}  
$$

Substitution:

$$  
Precision=\frac{40}{40+5}  
$$

$$  
Precision=\frac{40}{45}=0.8889  
$$

**Answer: 88.89%**

#### C. Recall

Recall measures the proportion of actual positive cases correctly identified.

Formula:

$$  
Recall=\frac{TP}{TP+FN}  
$$

Substitution:

$$  
Recall=\frac{40}{40+5}  
$$

$$  
Recall=\frac{40}{45}=0.8889  
$$

**Answer: 88.89%**

#### D. F1-Score

F1-Score is the harmonic mean of Precision and Recall.

Formula:

$$  
F1=2\times\frac{Precision\times Recall}{Precision+Recall}  
$$

Substitution:

$$  
F1=2\times\frac{0.8889\times0.8889}{0.8889+0.8889}  
$$

$$  
\boxed{F1=0.8889}  
$$

**Answer: 88.89%**

### 7.6 Summary of Worked Calculation

|Metric|Formula|Result|
|---|---|---|
|Accuracy|(TP + TN) / Total|90%|
|Precision|TP / (TP + FP)|88.89%|
|Recall|TP / (TP + FN)|88.89%|
|F1-Score|2PR / (P + R)|88.89%|

### 7.7 Metric Selection Guidelines

Different classification problems require different evaluation metrics depending on the cost of prediction errors.

#### A. When to Use Accuracy

Use accuracy when:

- Classes are reasonably balanced.
    
- False positives and false negatives have similar costs.
    
- Overall correctness is the primary objective.
    

Example: A balanced handwritten digit classification dataset.

#### B. When to Use Precision

Use precision when false positive predictions are costly.

Example:

- Incorrectly flagging legitimate banking transactions as fraud.
    
- Incorrectly identifying legitimate emails as spam.
    

#### C. When to Use Recall

Use recall when false negative predictions are costly.

Example:

- Disease screening.
    
- Detecting fraudulent transactions.
    
- Identifying security threats.
    

#### D. When to Use F1-Score

Use F1-Score when:

- Both precision and recall are important.
    
- The dataset is imbalanced.
    
- A balance between false positives and false negatives is required.
    

#### E. Metric Comparison

|Metric|Focus|Best Used When|
|---|---|---|
|Accuracy|Overall correctness|Classes are reasonably balanced|
|Precision|Correct positive predictions|False positives are costly|
|Recall|Detecting actual positives|False negatives are costly|
|F1-Score|Balance between precision and recall|Both types of errors matter|

---

# 8. Quick Revision and Important Concepts

## 8.1 Important Definitions

|Term|Definition|
|---|---|
|Regression|Predicts continuous numerical values.|
|Simple Linear Regression|Uses one independent variable.|
|Multiple Linear Regression|Uses two or more independent variables.|
|OLS|Estimates regression coefficients by minimizing squared residuals.|
|Residual|Difference between actual and predicted values.|
|Classification|Predicts categorical output labels.|
|Logistic Regression|Estimates class probabilities using the sigmoid function.|
|Sigmoid Function|Converts a real-valued score into a value between 0 and 1.|
|Decision Tree|Uses decision rules arranged in a tree structure.|
|Gini Impurity|Measures class impurity in a decision tree node.|
|KNN|Predicts using the classes of nearest observations.|
|Euclidean Distance|Measures straight-line distance between points.|
|SVM|Finds a separating hyperplane with maximum margin.|
|Hyperplane|Decision boundary in feature space.|
|Support Vectors|Observations closest to the SVM decision boundary.|
|Confusion Matrix|Compares actual and predicted classes.|

## 8.2 Important Mathematical Formulas

### Simple Linear Regression

$$  
\hat{y}=b_0+b_1x  
$$

**Slope:**

$$  
b_1=\frac{\sum(x_i-\bar{x})(y_i-\bar{y})}  
{\sum(x_i-\bar{x})^2}  
$$

**Intercept:**

$$  
b_0=\bar{y}-b_1\bar{x}  
$$

**Residual:**

$$  
e_i=y_i-\hat{y}_i  
$$

**Sum of Squared Errors:**

$$  
SSE=\sum_{i=1}^{n}(y_i-\hat{y}_i)^2  
$$

### Multiple Linear Regression

$$  
\hat{y}=b_0+b_1x_1+\cdots+b_nx_n  
$$

### Logistic Regression

**Linear Score:**

$$  
z=b_0+b_1x_1+\cdots+b_nx_n  
$$

**Sigmoid Function:**

$$  
\sigma(z)=\frac{1}{1+e^{-z}}  
$$

### Decision Tree

**Gini Impurity:**

$$  
Gini=1-\sum_{i=1}^{C}p_i^2  
$$

**Weighted Split Impurity:**

$$  
Gini_{split}=\sum_{j=1}^{m}\frac{N_j}{N}Gini_j  
$$

**Gini Gain:**

$$  
GiniGain=Gini_{parent}-Gini_{split}  
$$

### KNN

**Euclidean Distance:**

$$  
d(P,Q)=\sqrt{\sum_{i=1}^{n}(p_i-q_i)^2}  
$$

### SVM

**Hyperplane:**

$$  
w^Tx+b=0  
$$

**Margin Width:**

$$  
Margin=\frac{2}{||w||}  
$$

### Classification Evaluation

**Accuracy:**

$$  
\frac{TP+TN}{TP+TN+FP+FN}  
$$

**Precision:**

$$  
\frac{TP}{TP+FP}  
$$

**Recall:**

$$  
\frac{TP}{TP+FN}  
$$

**F1-Score:**

$$  
2\times\frac{Precision\times Recall}{Precision+Recall}  
$$

---

# 9. Important Differences for Examinations

1. [[Simple Linear Regression vs Multiple Linear Regression]]
    
2. [[Regression vs Classification]]
    
3. [[Linear Regression vs Logistic Regression]]
    
4. [[Actual Values vs Predicted Values vs Residuals]]
    
5. [[Decision Tree vs Logistic Regression]]
    
6. [[KNN vs SVM]]
    
7. [[Gini Impurity vs Entropy]]
    
8. [[Hyperplane vs Support Vectors]]
    
9. [[Precision vs Recall]]
    
10. [[Accuracy vs F1-Score]]
    
11. [[Binary Classification vs Multiclass Classification]]
    

---

# 10. Important Long-Answer Questions

1. Define Regression and explain Simple Linear Regression with its mathematical equation, assumptions, and a numerical example.
    
2. Explain Ordinary Least Squares (OLS) and discuss how regression coefficients are calculated.
    
3. What are residuals in Linear Regression? Explain their importance in model evaluation.
    
4. Explain Multiple Linear Regression with its equation, hyperplane intuition, and coefficient interpretation.
    
5. Differentiate Simple Linear Regression and Multiple Linear Regression.
    
6. Define Classification and explain the different types of classification problems.
    
7. Explain Logistic Regression, including the linear score, sigmoid function, and probability threshold, with a numerical example.
    
8. Explain the structure of a Decision Tree and discuss Gini Impurity with a worked example.
    
9. Explain the K-Nearest Neighbors algorithm and demonstrate Euclidean Distance and Majority Voting with an example.
    
10. Explain Support Vector Machines, including hyperplanes, margin maximization, and support vectors.
    
11. Explain the Confusion Matrix and its four components with suitable examples.
    
12. Calculate Accuracy, Precision, Recall, and F1-Score using a given confusion matrix.
    
13. Discuss different classification evaluation metrics and explain when each metric should be used.
    

---

# 11. Unit 3 Learning Sequence

Follow this order for systematic preparation:

1. [[Introduction to Regression]]
    
2. [[Simple Linear Regression]]
    
3. [[Ordinary Least Squares (OLS)]]
    
4. [[Residuals]]
    
5. [[Multiple Linear Regression]]
    
6. [[Regression Assumptions]]
    
7. [[Introduction to Classification]]
    
8. [[Logistic Regression]]
    
9. [[Sigmoid Function]]
    
10. [[Classification Threshold]]
    
11. [[Decision Trees]]
    
12. [[Gini Impurity]]
    
13. [[K-Nearest Neighbors (KNN)]]
    
14. [[Euclidean Distance]]
    
15. [[Support Vector Machines (SVM)]]
    
16. [[Hyperplane and Support Vectors]]
    
17. [[Confusion Matrix]]
    
18. [[Classification Evaluation Metrics]]
    

**End of Unit 3 — Supervised Learning: Regression and Classification**
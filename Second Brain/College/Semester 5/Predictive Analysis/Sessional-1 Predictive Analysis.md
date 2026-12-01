---
aliases:
---
	---

course: Predictive Analysis  
code: 24BCSM3105R  
exam: 1st Sessional Examination  
month: September 2026  
semester: 5th  
section: A  
tags:

- predictive-analysis
    
- statistics
    
- machine-learning
    
- examination
    
- sessional
    

---

# Predictive Analysis — 1st Sessional Examination

**Examination:** September 2026  
**Course Code:** 24BCSM3105R  
**Semester:** 5th (Section A)

---

# Section A — Short Answer Questions

<text>**2 × 4 = 8 Marks**</text>

## Q1. What are the two main types of Statistics? Give one example of each.

**Answer:**

The two main types of [[Statistics]] are [[Descriptive Statistics]] and [[Inferential Statistics]].

1. **[[Descriptive Statistics]]:** Summarizes, organizes, and describes the main features of a collected dataset without making generalizations beyond the data.
    
    - **Example:** Calculating the average marks ([[Mean]]) and [[Standard Deviation]] of students in a single classroom.
        
2. **[[Inferential Statistics]]:** Uses data from a [[Sample]] to make estimates, predictions, or generalizations about a larger [[Population]].
    
    - **Example:** Conducting an exit poll of 1,000 voters to predict the winner of a national election.
        

---

## Q2. What is Predictive Analytics? Mention one application of Predictive Analytics.

**Answer:**

**[[Predictive Analytics]]** is a branch of advanced analytics that uses historical data, statistical algorithms, and [[Machine Learning]] techniques to identify the likelihood of future outcomes based on past trends.

**Application: Customer Churn Prediction**

In telecommunications, historical usage and billing patterns are analyzed to identify subscribers who are likely to cancel their services.

---

## Q3. How does the Elbow Method help determine the optimal number of clusters?

**Answer:**

The **[[Elbow Method]]** helps determine the optimal number of clusters ($k$) in partitioning algorithms such as [[K-Means Clustering]] by evaluating the [[Within-Cluster Sum of Squares]] (WCSS) across different values of $k$.

**Steps:**

1. Run the clustering algorithm for different values of $k$, such as $k = 1$ to $10$, and calculate WCSS for each value.
    
    **WCSS Formula:**
    
    $$WCSS = \sum_{i=1}^{k}\sum_{x \in C_i}|x-\mu_i|^2$$
    
    Where:
    
    - $k$ = Number of clusters.
        
    - $C_i$ = Set of data points in cluster $i$.
        
    - $\mu_i$ = Centroid of cluster $i$.
        
    - $x$ = Individual data point.
        
2. As the value of $k$ increases, WCSS decreases because data points become closer to their assigned centroids.
    
3. Plot WCSS against the number of clusters ($k$).
    
4. Identify the point where the curve starts flattening. This point resembles an elbow and indicates the optimal number of clusters.
    

**Conclusion:** The elbow point provides a balance between clustering accuracy and model complexity.

---

## Q4. Define Stream Node Palette in IBM SPSS Modeler.

**Answer:**

The **[[Stream Node Palette]]** in [[IBM SPSS Modeler]] is the graphical toolbar located at the bottom of the application interface that contains available processing icons (nodes) used to construct data mining workflows (streams).

It organizes nodes into logical functional tabs, such as:

1. [[Sources]]
    
2. [[Record Ops]]
    
3. [[Field Ops]]
    
4. [[Graphs]]
    
5. [[Modeling]]
    
6. [[Output]]
    
7. [[Export]]
    

These nodes can be dragged, dropped, and connected visually to create data processing and analysis workflows.

---

# Section B — Descriptive Answer Questions

**4 × 3 = 12 Marks**

## Q5. Explain the Predictive Analytics process with a suitable flowchart. Describe each step involved in the process.

**Answer:**

[[Predictive Analytics]] is a systematic process of collecting, preparing, analyzing, and modeling historical data to predict future outcomes.

### Flowchart

```
flowchart TD
    A["1. Define Project / Business Objective"] --> B["2. Data Collection"]
    B --> C["3. Data Preparation & Preprocessing"]
    C --> D["4. Exploratory Data Analysis & Feature Selection"]
    D --> E["5. Predictive Modeling"]
    E --> F["6. Model Evaluation & Validation"]
    F -->|Unsatisfactory Performance| C
    F -->|Satisfactory Performance| G["7. Model Deployment & Monitoring"]
```

### Steps Involved in Predictive Analytics

**1. Define Project Objective**

Establish the specific business problem, project goals, target variables, and measurable success criteria.

**2. [[Data Collection]]**

Gather relevant raw data from internal and external sources, such as:

- Relational databases.
    
- Flat files.
    
- APIs.
    
- Sensors.
    

**3. [[Data Preprocessing]]**

Clean and prepare the raw dataset by:

- Handling missing values.
    
- Removing duplicate records.
    
- Treating [[Outliers]].
    
- Performing [[Normalization]] or standardization.
    

**4. [[Exploratory Data Analysis]] (EDA) and [[Feature Engineering]]**

Analyze statistical distributions, visualize relationships, and select or transform the most relevant input predictors.

**5. [[Predictive Modeling]]**

Select and train appropriate algorithms, such as:

- [[Linear Regression]]
    
- [[Decision Trees]]
    
- [[Random Forest]]
    
- [[Neural Networks]]
    

**6. [[Model Evaluation]] and Validation**

Evaluate model performance and generalization using unseen test data with metrics such as:

- [[RMSE]]
    
- [[Accuracy]]
    
- [[Precision]]
    
- [[Recall]]
    
- [[ROC-AUC]]
    

**7. [[Model Deployment]] and Monitoring**

Integrate the validated model into production systems for real-time or batch predictions. Continuously monitor performance and detect [[Data Drift]], retraining the model when required.

---

## Q6. What is the Apriori algorithm? Explain the concepts of Support, Confidence, and Lift with suitable examples.

**Answer:**

The **[[Apriori Algorithm]]** is an unsupervised [[Association Rule Learning]] algorithm used to identify [[Frequent Itemsets]] from transactional databases and generate association rules.

It operates on the **Apriori Property**, which states that all non-empty subsets of a frequent itemset must also be frequent.

### Example Dataset

Consider a retail dataset containing 100 transactions.

|Description|Transactions|
|---|---|
|Total transactions|100|
|Transactions containing Bread (X)|40|
|Transactions containing Butter (Y)|30|
|Transactions containing both Bread and Butter (X ∪ Y)|20|

Therefore:

- $N = 100$
    
- $Support(X) = 0.40$
    
- $Support(Y) = 0.30$
    
- $Support(X \cup Y) = 0.20$
    

### 1. [[Support]]

Support measures how frequently an itemset appears in the entire dataset.

**Formula:**

$$Support(X \rightarrow Y)=\frac{\text{Transactions containing }(X\cup Y)}{\text{Total Transactions}}$$

**Example:**

$$Support(Bread \rightarrow Butter)=\frac{20}{100}$$

$$=0.20=20%
$$

**Interpretation:** 20% of all transactions contain both Bread and Butter.

### 2. [[Confidence]]

Confidence measures the conditional probability that item $Y$ is purchased given that item $X$ has already been purchased.

**Formula:**

$$Confidence(X \rightarrow Y)=\frac{Support(X\cup Y)}{Support(X)}$$

$$=P(Y\mid X)$$

**Example:**

$$Confidence(Bread \rightarrow Butter)=\frac{0.20}{0.40}$$

$$=0.50=50%
$$

**Interpretation:** 50% of customers who purchase Bread also purchase Butter.

### 3. [[Lift]]

Lift measures the strength of an association rule compared with the expected co-occurrence of two items if they were independent.

**Formula:**

$$Lift(X \rightarrow Y)=\frac{Confidence(X \rightarrow Y)}{Support(Y)}$$

Alternatively:

$$Lift(X \rightarrow Y)=\frac{Support(X\cup Y)}{Support(X)\times Support(Y)}$$

**Example:**

$$Lift(Bread \rightarrow Butter)=\frac{0.50}{0.30}$$

$$=1.67$$

**Interpretation:** Customers who purchase Bread are approximately 1.67 times as likely to purchase Butter compared with the average customer.

### Interpretation of Lift Values

|Lift Value|Meaning|
|---|---|
|Lift > 1|Positive association|
|Lift = 1|No association (independent items)|
|Lift < 1|Negative association|

**Conclusion:** Support measures frequency, Confidence measures the reliability of a rule, and Lift measures the strength of association.

---

## Q7. Draw a suitable flowchart and explain the step-by-step working procedure of the KNN algorithm for classification.

**Answer:**

**[[K-Nearest Neighbors]] (KNN)** is a non-parametric, lazy-learning supervised machine learning algorithm that classifies a new data point based on the majority class of its $k$ nearest neighbors in the feature space.

### Flowchart

```
flowchart TD
    A["Start: Load Training Dataset & New Query Point"] --> B["Choose Optimal Value of K"]
    B --> C["Calculate Distance from Query Point to All Training Points"]
    C --> D["Sort Distances in Ascending Order"]
    D --> E["Select Top K Nearest Neighbors"]
    E --> F["Count Class Labels Among the K Neighbors"]
    F --> G["Assign Majority Class Label to Query Point"]
    G --> H["End"]
```

### Step-by-Step Working Procedure

**1. Select the Number of Neighbors (K)**

Choose an appropriate value of $k$, such as $k=3$ or $k=5$.

An odd value is commonly selected in binary classification to reduce the possibility of ties.

**2. Calculate Distance**

Calculate the distance between the new unclassified data point ($x_{new}$) and every point ($x_i$) in the training dataset.

The commonly used distance measure is [[Euclidean Distance]].

**Euclidean Distance Formula:**

$$d(x_{new},x_i)=\sqrt{\sum_{j=1}^{n}(x_{new,j}-x_{i,j})^2}$$

Where:

- $x_{new}$ = New data point.
    
- $x_i$ = Existing training data point.
    
- $n$ = Number of features.
    
- $j$ = Feature index.
    

**3. Sort the Distances**

Arrange all training points in ascending order according to their calculated distances from the new data point.

**4. Select the K Nearest Neighbors**

Select the first $k$ data points having the smallest distances.

**5. Majority Voting**

Count the occurrences of each class label among the selected $k$ nearest neighbors.

**6. Assign the Class**

Assign the new data point to the class that has the highest frequency among its nearest neighbors.

**Conclusion:** KNN classifies new observations based on the majority class of their nearest neighboring data points.

---

# Section C — Numerical Problem

**10 × 1 = 10 Marks**

## Q8. Consider the following dataset representing the salaries (in ₹ thousands) of 12 employees.

**Dataset:**

```
25, 28, 30, 32, 35, 36, 38, 40, 42, 45, 48, 100
```

### (a) Using the IQR (Interquartile Range) method, calculate:

- $Q_1$ and $Q_3$
    
- [[IQR]]
    
- Lower and upper bounds
    
- Identify the outlier(s)
    

**Answer:**

The given dataset is already sorted in ascending order.

$$n=12$$

$$D={25,28,30,32,35,36,38,40,42,45,48,100}$$

### Step 1: Calculate Quartiles (Q1 and Q3)

Divide the 12 observations into two equal halves, each containing 6 observations.

**Lower Half:**

$${25,28,30,32,35,36}$$

The median of the lower half gives $Q_1$.

$$Q_1=\frac{30+32}{2}$$

$$\boxed{Q_1=31}$$

**Upper Half:**

$${38,40,42,45,48,100}$$

The median of the upper half gives $Q_3$.

$$Q_3=\frac{42+45}{2}$$

$$\boxed{Q_3=43.5}$$

### Step 2: Calculate Interquartile Range (IQR)

**Formula:**

$$IQR=Q_3-Q_1$$

Substituting the values:

$$IQR=43.5-31$$

$$\boxed{IQR=12.5}$$

### Step 3: Calculate Lower and Upper Bounds

**Lower Bound Formula:**

$$LB=Q_1-1.5\times IQR$$

$$LB=31-(1.5\times12.5)$$

$$LB=31-18.75$$

$$\boxed{LB=12.25}$$

**Upper Bound Formula:**

$$UB=Q_3+1.5\times IQR$$

$$UB=43.5+(1.5\times12.5)$$

$$UB=43.5+18.75$$

$$\boxed{UB=62.25}$$

### Step 4: Identify Outliers

Any observation below the lower bound or above the upper bound is considered an outlier.

$$X<12.25 \quad \text{or} \quad X>62.25$$

Comparing the dataset with the calculated bounds:

- Lower bound = 12.25
    
- Upper bound = 62.25
    
- The value 100 exceeds the upper bound.
    

**Final Answer:**

$$\boxed{\text{Outlier}=100}$$

Therefore, ₹100 thousand is identified as an outlier.

---

### (b) Using the Z-score method, calculate the mean and standard deviation of the dataset and determine whether 100 is an outlier. Assume that a value is an outlier if $|Z|>3$.

**Answer:**

The [[Z-Score]] method determines how far a data point is from the mean in terms of standard deviations.

### Step 1: Calculate Mean (μ)

**Formula:**

$$\mu=\frac{\sum_{i=1}^{n}x_i}{n}$$

Substituting the given values:

$$\mu=\frac{25+28+30+32+35+36+38+40+42+45+48+100}{12}$$

$$\mu=\frac{499}{12}$$

$$\boxed{\mu=41.5833}$$

### Step 2: Calculate Standard Deviation

First, calculate the squared deviations from the mean.

**Formula:**

$$\sum_{i=1}^{n}(x_i-\mu)^2$$

|$x_i$|$(x_i-\mu)^2$|
|---|---|
|25|275.0069|
|28|184.5069|
|30|134.1736|
|32|91.8403|
|35|43.3403|
|36|31.1736|
|38|12.8403|
|40|2.5069|
|42|0.1736|
|45|11.6736|
|48|41.1736|
|100|3412.5069|
|**Total**|**4240.9167**|

**Sample Standard Deviation:**

Using denominator $(n-1)$:

$$s=\sqrt{\frac{\sum(x_i-\mu)^2}{n-1}}$$

$$s=\sqrt{\frac{4240.9167}{11}}$$

$$s=\sqrt{385.5379}$$

$$\boxed{s=19.6351}$$

**Note: Population Standard Deviation**

If the dataset represents the entire population, use denominator $n$ instead.

$$\sigma=\sqrt{\frac{4240.9167}{12}}$$

$$\boxed{\sigma=18.7992}$$

### Step 3: Calculate Z-Score for X = 100

**Formula:**

$$Z=\frac{x-\mu}{s}$$

Using sample standard deviation:

$$Z=\frac{100-41.5833}{19.6351}$$

$$Z=\frac{58.4167}{19.6351}$$

$$\boxed{Z=2.9751}$$

Using population standard deviation:

$$Z=\frac{100-41.5833}{18.7992}$$

$$\boxed{Z=3.1074}$$

### Step 4: Conclusion

The given condition states that a value is an outlier if:

$$|Z|>3$$

**Using Sample Standard Deviation:**

$$|Z|=2.9751<3$$

Therefore, 100 is **not classified as an outlier** using the strict $|Z|>3$ threshold.

**Using Population Standard Deviation:**

$$|Z|=3.1074>3$$

Therefore, 100 **is classified as an outlier** using population standard deviation.

**Reason for the difference:**

The extreme value 100 increases both the mean and standard deviation. This can reduce its own Z-score, a phenomenon associated with the [[Masking Effect]].

**Final Conclusion:**

Using the sample standard deviation convention, 100 is not an outlier under the given threshold. However, using population standard deviation, it is an outlier.

---

# Quick Revision — Important Formulas

|Topic|Formula|
|---|---|
|Mean|$\mu=\frac{\sum x_i}{n}$|
|Interquartile Range|$IQR=Q_3-Q_1$|
|Lower Bound|$Q_1-1.5(IQR)$|
|Upper Bound|$Q_3+1.5(IQR)$|
|Z-Score|$Z=\frac{x-\mu}{\sigma}$|
|Sample Standard Deviation|$s=\sqrt{\frac{\sum(x_i-\bar{x})^2}{n-1}}$|
|Population Standard Deviation|$\sigma=\sqrt{\frac{\sum(x_i-\mu)^2}{n}}$|
|Support|$\frac{Support(X\cup Y)\text{ count}}{N}$|
|Confidence|$\frac{Support(X\cup Y)}{Support(X)}$|
|Lift|$\frac{Confidence(X\rightarrow Y)}{Support(Y)}$|
|Euclidean Distance|$\sqrt{\sum_{j=1}^{n}(x_j-y_j)^2}$|
|WCSS|$\sum_{i=1}^{k}\sum_{x\in C_i}\|x-\mu_i\|^2$|

---

# Important Topics for Revision

- [[Descriptive Statistics]]
    
- [[Inferential Statistics]]
    
- [[Predictive Analytics]]
    
- [[Elbow Method]]
    
- [[K-Means Clustering]]
    
- [[Stream Node Palette]]
    
- [[Data Preprocessing]]
    
- [[Exploratory Data Analysis]]
    
- [[Apriori Algorithm]]
    
- [[Support]], [[Confidence]], and [[Lift]]
    
- [[K-Nearest Neighbors]]
    
- [[Euclidean Distance]]
    
- [[Interquartile Range]]
    
- [[Quartiles]]
    
- [[Z-Score]]
    
- [[Standard Deviation]]
    
- [[Outliers]]
    
- [[Masking Effect]]
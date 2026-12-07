---

unit: 4  
title: Unsupervised Learning and Anomaly Detection  
course: Predictive Analysis  
tags:

- predictive-analysis
    
- unsupervised-learning
    
- clustering
    
- dimensionality-reduction
    
- pca
    
- association-rule-mining
    
- outlier-detection
    

---

# Unit 4 — Unsupervised Learning and Anomaly Detection

## 1. Clustering

### 1.1 Introduction to Clustering

**Clustering** is an unsupervised machine learning technique used to group similar data points into clusters based on their features or characteristics.

The objective is to:

- Maximize similarity between data points within the same cluster.
    
- Minimize similarity between data points belonging to different clusters.
    

**Example:** A retail company groups customers based on purchasing behaviour, income, and spending habits.

**Applications:**

- Customer segmentation
    
- Image segmentation
    
- Document grouping
    
- Market research
    
- Pattern recognition
    

**Types of clustering:**

1. [[K-Means Clustering]]
    
2. [[Hierarchical Clustering]]
    
3. Density-based clustering (DBSCAN)
    

### 1.2 K-Means Clustering

**K-Means** is a partition-based unsupervised learning algorithm that divides a dataset into a predefined number of clusters, represented by the value of K.

Each cluster is represented by its centroid, which is the mean position of all data points assigned to that cluster.

#### Important Concepts

**1. Centroid**

A centroid is the mean position of all data points belonging to a cluster.

For a dataset containing n points:

$$  
C = \left(\frac{\sum x_i}{n},\frac{\sum y_i}{n}\right)  
$$

**2. Euclidean Distance**

Euclidean distance measures the straight-line distance between two points.

$$  
d(P,Q)=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}  
$$

For multiple dimensions:

$$  
d(x,y)=\sqrt{\sum_{i=1}^{n}(x_i-y_i)^2}  
$$

**3. Objective Function**

K-Means minimizes the Within-Cluster Sum of Squares (WCSS), also called the Sum of Squared Errors (SSE).

$$  
J=\sum_{j=1}^{K}\sum_{x_i\in C_j}  
|x_i-\mu_j|^2  
$$

Where:

- K = Number of clusters
    
- Cj = Cluster j
    
- xi = Data point
    
- μj = Centroid of cluster j
    

#### K-Means Algorithm

1. Select the number of clusters K.
    
2. Initialize K centroids, usually randomly or using K-Means++.
    
3. Calculate the distance between each data point and every centroid.
    
4. Assign each point to its nearest centroid.
    
5. Recalculate the centroid of each cluster.
    
6. Repeat the assignment and centroid-update steps.
    
7. Stop when centroids or cluster assignments no longer change significantly, or a maximum iteration limit is reached.
    

#### Worked Example

Consider four data points:

A(1,1), B(2,1), C(8,8), D(9,8)

Let K = 2.

**Step 1: Initialize centroids**

Assume:

- C1 = (1,1)
    
- C2 = (8,8)
    

**Step 2: Calculate distances**

For point B(2,1):

Distance from C1:

$$  
d=\sqrt{(2-1)^2+(1-1)^2}=1  
$$

Distance from C2:

$$  
d=\sqrt{(2-8)^2+(1-8)^2}  
=\sqrt{85}\approx9.22  
$$

Therefore, B belongs to Cluster 1.

Similarly, A belongs to Cluster 1, while C and D belong to Cluster 2.

**Step 3: Recalculate centroids**

Cluster 1 contains A(1,1) and B(2,1).

$$  
C_1=\left(\frac{1+2}{2},\frac{1+1}{2}\right)  
=(1.5,1)  
$$

Cluster 2 contains C(8,8) and D(9,8).

$$  
C_2=\left(\frac{8+9}{2},\frac{8+8}{2}\right)  
=(8.5,8)  
$$

**Final clusters:**

- Cluster 1: A, B
    
- Cluster 2: C, D
    

The algorithm repeats until the cluster assignments stabilize.

**Advantages:**

- Simple and easy to implement.
    
- Computationally efficient for large datasets.
    
- Easy to interpret.
    
- Works well when clusters are compact and well-separated.
    

**Limitations:**

- Requires K to be specified in advance.
    
- Sensitive to initial centroid selection.
    
- Sensitive to outliers.
    
- Performs poorly with irregularly shaped clusters.
    
- Feature scaling is important when variables have different ranges.
    

### 1.3 Hierarchical Clustering

**Hierarchical Clustering** is an unsupervised learning technique that creates a hierarchy of clusters by repeatedly merging or splitting groups of data points.

Unlike K-Means, it does not require the number of clusters to be specified at the beginning.

#### Types of Hierarchical Clustering

**1. Agglomerative Clustering (Bottom-Up)**

- Initially, every data point forms its own cluster.
    
- The two closest clusters are merged.
    
- The process continues until all points form one cluster or a stopping condition is reached.
    

**2. Divisive Clustering (Top-Down)**

- Initially, all data points belong to one cluster.
    
- The cluster is repeatedly divided into smaller clusters.
    
- The process continues until each point forms its own cluster or a stopping condition is reached.
    

#### Dendrogram

A **dendrogram** is a tree-like diagram that represents the sequence in which clusters are merged or divided.

It shows:

- Individual data points.
    
- Cluster formation.
    
- Distance or dissimilarity at which clusters are joined.
    
- Possible number of clusters.
    

A horizontal cut across a dendrogram determines the final number of clusters.

#### Linkage Methods

Linkage determines the distance between two clusters.

**1. Single Linkage**

Measures the minimum distance between any two points belonging to different clusters.

$$  
D(A,B)=\min_{a\in A,b\in B}d(a,b)  
$$

- Can identify irregularly shaped clusters.
    
- May suffer from the chaining effect.
    

**2. Complete Linkage**

Measures the maximum distance between any two points belonging to different clusters.

$$  
D(A,B)=\max_{a\in A,b\in B}d(a,b)  
$$

- Produces compact clusters.
    
- Sensitive to outliers.
    

**3. Average Linkage**

Measures the average distance between all pairs of points from two clusters.

$$  
D(A,B)=\frac{1}{|A||B|}  
\sum_{a\in A}\sum_{b\in B}d(a,b)  
$$

- Provides a balance between single and complete linkage.
    
- Often produces reasonably balanced clusters.
    

#### Worked Example

Consider three points on a straight line:

A = 1, B = 2, C = 8

**Step 1: Calculate pairwise distances**

|Pair|Distance|
|---|---|
|A and B|1|
|A and C|7|
|B and C|6|

**Step 2: Merge the closest points**

A and B are merged because their distance is 1.

New cluster:

$$  
C_1={A,B}  
$$

**Step 3: Calculate distance between clusters**

Using single linkage:

$$  
D(C_1,C)=\min(7,6)=6  
$$

Using complete linkage:

$$  
D(C_1,C)=\max(7,6)=7  
$$

Using average linkage:

$$  
D(C_1,C)=\frac{7+6}{2}=6.5  
$$

**Step 4: Final merge**

The cluster {A,B} is merged with C.

The resulting hierarchy is:

$$  
{{A,B},C}  
$$

The linkage method determines the distance at which the final merge occurs.

### 1.4 K-Means vs. Hierarchical Clustering

|Feature|K-Means|Hierarchical Clustering|
|---|---|---|
|Approach|Partition-based|Hierarchy-based|
|Number of clusters|Must be specified|Can be selected later using dendrogram|
|Output|K clusters|Dendrogram|
|Speed|Generally faster|Generally slower|
|Dataset size|Suitable for large datasets|More suitable for small or medium datasets|
|Cluster assignment|Repeated centroid assignment|Repeated merging or splitting|
|Initialization|Initial centroids required|No centroid initialization required|
|Outlier sensitivity|Sensitive|Depends on linkage method|

**Conclusion:** K-Means is suitable for large datasets with relatively compact clusters, whereas hierarchical clustering is useful when the relationships and nested structure between clusters need to be examined.

---

## 2. Dimensionality Reduction and Market Segmentation

### 2.1 Dimensionality Reduction Overview

**Dimensionality Reduction** is the process of reducing the number of input features in a dataset while preserving as much useful information as possible.

For example, a dataset containing 20 features may be transformed into 2 or 3 new features for analysis and visualization.

**Why is dimensionality reduction required?**

- Reduces computational complexity.
    
- Removes redundant or correlated features.
    
- Helps reduce noise.
    
- Improves visualization of high-dimensional data.
    
- Can reduce overfitting in downstream models.
    

**Main approaches:**

1. Feature Selection — selects a subset of existing features.
    
2. Feature Extraction — transforms existing features into a smaller set of new features.
    

**PCA** is a feature extraction technique.

### 2.2 Principal Component Analysis (PCA)

**Principal Component Analysis (PCA)** is a dimensionality reduction technique that transforms correlated variables into a smaller set of uncorrelated variables called principal components.

The first principal component captures the maximum possible variance in the data. Each subsequent component captures the maximum remaining variance while being orthogonal to the previous components.

#### Important Concepts

**1. Principal Components**

Principal components are new variables created as linear combinations of the original features.

- PC1 captures the maximum variance.
    
- PC2 captures the maximum remaining variance and is orthogonal to PC1.
    
- PC3 captures the next maximum remaining variance.
    

**2. Standardization**

Standardization converts features to a common scale so that variables with large numerical ranges do not dominate PCA.

$$  
Z=\frac{X-\mu}{\sigma}  
$$

Where:

- X = Original value
    
- μ = Mean
    
- σ = Standard deviation
    
- Z = Standardized value
    

Standardization is particularly important when features use different units.

**3. Covariance Matrix**

The covariance matrix describes how variables change together.

For standardized data with p features:

$$  
\Sigma=\frac{1}{n-1}Z^TZ  
$$

Where:

- Z = Standardized data matrix
    
- n = Number of observations
    
- p = Number of features
    

Interpretation:

- Positive covariance: Variables tend to increase together.
    
- Negative covariance: One variable tends to increase when the other decreases.
    
- Zero covariance: No linear covariance.
    

**4. Eigenvalues and Eigenvectors**

PCA uses eigenvalues and eigenvectors of the covariance matrix.

$$  
\Sigma v=\lambda v  
$$

Where:

- Σ = Covariance matrix
    
- v = Eigenvector
    
- λ = Eigenvalue
    

**Eigenvector:** Represents the direction of a principal component.

**Eigenvalue:** Represents the amount of variance captured by that principal component.

A larger eigenvalue indicates that the corresponding principal component explains more variance.

**5. Explained Variance Ratio**

The explained variance ratio measures the proportion of total variance captured by a principal component.

$$  
EVR_i=\frac{\lambda_i}{\sum_{j=1}^{p}\lambda_j}  
$$

The cumulative explained variance is the sum of the explained variance ratios of the selected components.

**6. Data Transformation**

Once the principal components are selected, the original standardized data is projected onto the selected eigenvectors.

$$  
Z_{\text{new}}=ZV_k  
$$

Where:

- Z = Standardized dataset
    
- Vk = Matrix containing the selected k eigenvectors
    
- Znew = Reduced-dimensional dataset
    

#### PCA Algorithm

1. Collect the dataset.
    
2. Standardize the features.
    
3. Calculate the covariance matrix.
    
4. Calculate eigenvalues and eigenvectors.
    
5. Sort eigenvalues in descending order.
    
6. Select the required principal components.
    
7. Project the original standardized data onto the selected components.
    
8. Obtain the reduced-dimensional dataset.
    

#### Worked Example

Consider a dataset with two standardized features:

$$  
X_1=[1,2,3]  
$$

$$  
X_2=[1,2,3]  
$$

The two features are perfectly correlated.

**Step 1: Standardize the features**

Both features have identical standardized values because their original values are identical.

**Step 2: Calculate the covariance matrix**

The standardized variables have perfect positive correlation.

$$  
\Sigma=  
\begin{bmatrix}  
1 & 1\  
1 & 1  
\end{bmatrix}  
$$

**Step 3: Calculate eigenvalues**

The eigenvalues are:

$$  
\lambda_1=2,\quad \lambda_2=0  
$$

**Step 4: Calculate explained variance ratio**

For PC1:

$$  
EVR_1=\frac{2}{2+0}=1=100%  
$$

For PC2:

$$  
EVR_2=\frac{0}{2+0}=0=0%  
$$

**Step 5: Select principal components**

PC1 captures 100% of the variance, so PC2 can be discarded without losing variance in this example.

**Result:** The original two-dimensional dataset can be represented using one principal component.

### 2.3 Application: Market Segmentation Using PCA and K-Means

**Market Segmentation** is the process of dividing customers into groups based on common characteristics, purchasing behaviour, or preferences.

PCA and K-Means can be combined to perform customer segmentation efficiently.

#### PCA + K-Means Workflow

1. **Data Collection:** Collect customer information such as age, income, spending score, and purchase frequency.
    
2. **Data Preprocessing:** Handle missing values, encode categorical variables, and standardize numerical features.
    
3. **Dimensionality Reduction:** Apply PCA to reduce the number of features while preserving important information.
    
4. **Determine K:** Use methods such as the Elbow Method or Silhouette Score to select a suitable number of clusters.
    
5. **Apply K-Means:** Group customers based on their reduced-dimensional representations.
    
6. **Interpret Clusters:** Identify customer groups based on their original characteristics.
    
7. **Business Strategy:** Develop targeted marketing strategies for each customer segment.
    

**Example of customer segments:**

|Cluster|Customer Type|Characteristics|
|---|---|---|
|1|High-value customers|High income and high spending|
|2|Budget customers|Low income and low spending|
|3|Potential customers|High income but moderate spending|
|4|Occasional customers|Low purchase frequency|

#### Advantages of PCA

- Reduces the number of features.
    
- Removes linear correlations between principal components.
    
- Improves visualization.
    
- Reduces computational requirements.
    
- Can reduce noise by discarding low-variance components.
    

#### Limitations of PCA

- Principal components may be difficult to interpret.
    
- Some information may be lost.
    
- Sensitive to feature scaling.
    
- Captures linear relationships.
    
- High variance does not always mean high predictive importance.
    

---

## 3. Association Rule Mining

### 3.1 Introduction to Association Rule Mining

**Association Rule Mining** is an unsupervised learning technique used to discover relationships and patterns among items in large datasets.

It identifies which items frequently occur together.

**Example:** In a supermarket, customers who purchase bread may also purchase butter.

An association rule is represented as:

$$  
X\rightarrow Y  
$$

Where:

- X = Antecedent (if condition)
    
- Y = Consequent (then result)
    

Example:

$$  
{Bread}\rightarrow{Butter}  
$$

This means customers who purchase bread may also purchase butter. It does not necessarily imply causation.

#### Important Terminology

**1. Item**

A single product or object.

Example: Bread, Milk, Butter.

**2. Itemset**

A collection of one or more items.

Example: {Bread, Milk}.

**3. Transaction**

A single purchase or record containing a collection of items.

Example: T1 = {Bread, Milk, Butter}.

**4. Association Rule**

A relationship between two itemsets, represented as X → Y, where X and Y are disjoint itemsets.

### 3.2 Evaluation Measures

Association rules are evaluated using three important measures:

#### 1. Support

Support measures how frequently an itemset appears in the entire transaction database.

$$  
Support(X)=\frac{\text{Transactions containing X}}  
{\text{Total Transactions}}  
$$

For a rule X → Y:

$$  
Support(X\rightarrow Y)=Support(X\cup Y)  
$$

**Example:**

Suppose 100 transactions exist, and 40 contain both bread and butter.

$$  
Support(Bread\rightarrow Butter)=\frac{40}{100}=0.40  
$$

Support = 40%.

#### 2. Confidence

Confidence measures how often Y appears in transactions that already contain X.

$$  
Confidence(X\rightarrow Y)=  
\frac{Support(X\cup Y)}{Support(X)}  
$$

**Example:**

- 50 transactions contain bread.
    
- 40 transactions contain both bread and butter.
    

$$  
Confidence=\frac{40}{50}=0.80  
$$

Confidence = 80%.

#### 3. Lift

Lift measures how strongly X and Y are associated compared with what would be expected if they were independent.

$$  
Lift(X\rightarrow Y)=  
\frac{Confidence(X\rightarrow Y)}{Support(Y)}  
$$

Interpretation:

|Lift Value|Meaning|
|---|---|
|Lift > 1|Positive association|
|Lift = 1|No association (independence)|
|Lift < 1|Negative association|

**Example:**

- Confidence = 0.80
    
- Support of butter = 0.50
    

$$  
Lift=\frac{0.80}{0.50}=1.6  
$$

A lift of 1.6 indicates that butter is 1.6 times as likely to occur among bread-purchasing transactions as it is in the overall transaction database.

### 3.3 Apriori Algorithm

**Apriori** is an association rule mining algorithm used to identify frequent itemsets and generate association rules.

It works by repeatedly generating candidate itemsets and eliminating those that do not satisfy the minimum support threshold.

#### Apriori Principle

The Apriori Principle states:

**If an itemset is frequent, all its non-empty subsets must also be frequent. Conversely, if an itemset is infrequent, all its supersets must also be infrequent.**

This principle reduces the search space.

#### Steps of Apriori Algorithm

1. Set minimum support and confidence thresholds.
    
2. Identify frequent one-itemsets (L1).
    
3. Generate candidate two-itemsets (C2).
    
4. Calculate their support.
    
5. Remove candidates below minimum support.
    
6. Generate larger candidate itemsets.
    
7. Apply the Apriori pruning principle.
    
8. Repeat until no more frequent itemsets can be generated.
    
9. Generate association rules from frequent itemsets.
    
10. Keep rules satisfying minimum confidence.
    

#### Worked Example

Consider the following transactions:

|Transaction|Items|
|---|---|
|T1|A, B, C|
|T2|A, B|
|T3|A, C|
|T4|B, C|
|T5|A, B, C|

Minimum support count = 2.

**Step 1: Find frequent one-itemsets (L1)**

|Item|Support Count|
|---|---|
|A|4|
|B|4|
|C|4|

All three items are frequent.

**Step 2: Generate candidate two-itemsets (C2)**

|Itemset|Support Count|
|---|---|
|AB|3|
|AC|3|
|BC|3|

All itemsets satisfy the minimum support count.

**Step 3: Generate candidate three-itemset (C3)**

$$  
ABC  
$$

Its support count is 2 because it occurs in T1 and T5.

Therefore, ABC is frequent.

**Step 4: Generate association rules**

Consider:

$$  
A\rightarrow B  
$$

Support:

$$  
Support(A\rightarrow B)=\frac{3}{5}=60%  
$$

Confidence:

$$  
Confidence(A\rightarrow B)=\frac{3}{4}=75%  
$$

If minimum confidence is 70%, the rule is accepted.

Lift:

$$  
Lift(A\rightarrow B)=  
\frac{0.75}{4/5}=0.9375  
$$

The lift is below 1, indicating a negative association relative to independence, despite the rule meeting the confidence threshold.

### 3.4 FP-Growth Algorithm

**FP-Growth (Frequent Pattern Growth)** is an association rule mining algorithm that identifies frequent itemsets without generating large candidate itemsets.

It uses a compact data structure called an FP-Tree (Frequent Pattern Tree).

#### Important Concepts

**1. FP-Tree Construction**

An FP-Tree is a compressed representation of transaction data.

It stores frequent items in a tree structure, allowing common transaction prefixes to be shared.

**2. Prefix Compression**

When multiple transactions contain the same sequence of frequent items, their common prefix is stored only once.

This reduces storage requirements.

**3. Header Table**

A header table stores frequent items and links to their occurrences in the FP-Tree.

**4. Conditional Pattern Base**

A conditional pattern base contains the prefix paths associated with a particular item.

**5. Recursive Mining**

FP-Growth recursively constructs conditional FP-Trees to discover frequent patterns.

#### FP-Growth Algorithm Steps

1. Scan the database and calculate the support of each item.
    
2. Remove items below the minimum support threshold.
    
3. Sort frequent items in descending order of support.
    
4. Reorder each transaction according to the sorted item order.
    
5. Construct the FP-Tree by sharing common prefixes.
    
6. Create a header table to connect occurrences of each item.
    
7. Generate conditional pattern bases.
    
8. Construct conditional FP-Trees.
    
9. Recursively mine frequent patterns.
    
10. Generate association rules from the discovered frequent itemsets.
    

#### Worked Example

Consider these transactions:

|Transaction|Items|
|---|---|
|T1|A, B, D|
|T2|B, C, E|
|T3|A, B, C, E|
|T4|B, E|

Minimum support count = 2.

**Step 1: Calculate item frequencies**

|Item|Frequency|
|---|---|
|B|4|
|E|3|
|A|2|
|C|2|
|D|1|

D is removed because its support count is below 2.

**Step 2: Sort frequent items**

The descending order is:

$$  
B>E>A>C  
$$

**Step 3: Reorder transactions**

|Transaction|Ordered Frequent Items|
|---|---|
|T1|B, A|
|T2|B, E, C|
|T3|B, E, A, C|
|T4|B, E|

**Step 4: Construct FP-Tree**

All transactions share the first item B, so they share a common root path.

Simplified structure:

```
Root
 |
 B:4
 |
 +---- A:1
 |
 +---- E:3
        |
        +---- C:1
        |
        +---- A:1
                |
                +---- C:1
```

The tree stores shared prefixes instead of storing every transaction separately.

**Step 5: Mine frequent patterns**

Examples of frequent patterns:

- {B}: 4
    
- {E}: 3
    
- {A}: 2
    
- {C}: 2
    
- {B,E}: 3
    
- {B,A}: 2
    
- {B,C}: 2
    
- {B,E,A}: 1 — not frequent
    

**Result:** FP-Growth discovers frequent itemsets using the FP-Tree and conditional pattern bases without explicitly generating all candidate itemsets.

### 3.5 Apriori vs. FP-Growth

|Feature|Apriori|FP-Growth|
|---|---|---|
|Approach|Candidate generation|Pattern growth|
|Data structure|Frequent itemsets|FP-Tree|
|Database scanning|Multiple scans|Generally two initial scans, plus tree mining|
|Candidate generation|Required|Not required|
|Memory usage|Can be high due to candidates|Can be efficient with shared prefixes|
|Performance|Slower on dense datasets|Often faster on dense datasets|
|Implementation|Relatively simple|More complex|
|Best suited for|Smaller or moderately sized datasets|Large datasets with many frequent patterns|

**Conclusion:** Apriori is easy to understand and implement, while FP-Growth is generally more efficient when candidate generation becomes expensive.

### 3.6 Real-World Applications of Association Rule Mining

1. **Market Basket Analysis:** Identifies products frequently purchased together.
    
2. **Recommendation Systems:** Suggests products based on purchasing patterns.
    
3. **Retail Management:** Helps design product placement and promotional offers.
    
4. **Healthcare:** Identifies relationships among symptoms, treatments, and medical conditions.
    
5. **Banking:** Discovers patterns in customer transactions.
    
6. **E-commerce:** Identifies combinations of products frequently viewed or purchased together.
    

---

## 4. Outlier Detection

### 4.1 Introduction to Outlier and Anomaly Detection

**Outlier Detection** is the process of identifying data points that differ significantly from the majority of observations in a dataset.

An **outlier** is an observation that lies far away from the general distribution of data.

An **anomaly** is an observation or event that deviates from expected behaviour or normal patterns.

Outlier detection is important because unusual observations may indicate errors, rare events, or suspicious activities.

#### Types of Outliers

**1. Global Outlier**

A data point that differs significantly from the entire dataset.

**2. Contextual Outlier**

A data point that is unusual in a specific context.

Example: A high electricity consumption value during the night may be unusual but normal during the daytime.

**3. Collective Outlier**

A group of observations that is unusual when considered together, even if individual observations appear normal.

#### Applications

- Credit card fraud detection
    
- Network intrusion detection
    
- Industrial fault detection
    
- Medical diagnosis
    
- Financial transaction monitoring
    

### 4.2 Isolation Forest

**Isolation Forest** is an unsupervised anomaly detection algorithm that identifies anomalies by isolating observations using randomly constructed decision trees.

The main idea is that anomalies are easier to isolate than normal observations because they are fewer and often have unusual feature values.

#### Important Concepts

**1. Isolation Trees**

Isolation Trees (iTrees) are randomly constructed binary trees.

Each tree is created by:

- Randomly selecting a feature.
    
- Randomly selecting a split value within that feature's range.
    
- Dividing the dataset into two subsets.
    
- Repeating the process until observations are isolated or a stopping condition is met.
    

**2. Path Length**

Path length is the number of edges or splits required to isolate a particular observation from the root of the tree.

- Short path length: More likely to be an anomaly.
    
- Long path length: More likely to be a normal observation.
    

**3. Anomaly Score**

The anomaly score is calculated using the average path length across multiple isolation trees.

$$  
s(x,n)=2^{-\frac{E(h(x))}{c(n)}}  
$$

Where:

- s(x,n) = Anomaly score
    
- E(h(x)) = Average path length of observation x
    
- c(n) = Expected path length of an unsuccessful search in a binary search tree of n observations
    

The normalization factor is:

$$  
c(n)=2H(n-1)-\frac{2(n-1)}{n}  
$$

Where H(i) is the harmonic number:

$$  
H(i)\approx\ln(i)+0.57721566  
$$

**Interpretation:**

|Anomaly Score|Interpretation|
|---|---|
|Close to 1|Likely anomaly|
|Close to 0.5|Not clearly distinguishable|
|Below 0.5|More likely normal|

These are general interpretations; practical thresholds depend on the implementation and dataset.

#### Isolation Forest Algorithm

1. Select a random sample of data.
    
2. Build multiple isolation trees.
    
3. Randomly select a feature in each tree.
    
4. Randomly select a split value.
    
5. Continue splitting until observations are isolated or a stopping condition is reached.
    
6. Calculate the path length of each observation in every tree.
    
7. Calculate the average path length.
    
8. Calculate the anomaly score.
    
9. Classify observations based on the selected threshold.
    

#### Worked Example

Consider the following values:

$$  
[10,11,12,13,14,100]  
$$

The value 100 is significantly higher than the remaining observations.

Suppose the isolation forest produces these illustrative average path lengths:

|Observation|Average Path Length|
|---|---|
|10|3.8|
|11|3.9|
|12|4.0|
|13|3.8|
|14|3.7|
|100|1.2|

The observation 100 has a much shorter average path length.

According to the anomaly score formula, a shorter path length produces a higher anomaly score.

**Result:** 100 is identified as a potential anomaly.

The path lengths above are illustrative, not the output of a fitted model.

#### Advantages of Isolation Forest

- Efficient for large datasets.
    
- Does not require labelled training data.
    
- Works well with high-dimensional data.
    
- Handles anomalies in different feature ranges.
    
- Does not require calculating distances between every pair of observations.
    

#### Limitations

- Random splits may produce unstable results.
    
- Performance depends on the number of trees and sample size.
    
- Anomalies that are not easily isolated may be missed.
    
- Feature preprocessing and parameter selection can affect results.
    

### 4.3 One-Class SVM

**One-Class Support Vector Machine (One-Class SVM)** is an unsupervised or semi-supervised anomaly detection algorithm that learns the boundary of normal data and identifies observations outside that boundary as anomalies.

It is trained primarily using normal observations.

#### Important Concepts

**1. Decision Boundary**

One-Class SVM learns a decision boundary that separates normal observations from the origin in a transformed feature space.

- Points inside the learned normal region are classified as normal.
    
- Points outside the learned region are classified as anomalies.
    

**2. Objective Function**

A common One-Class SVM formulation is:

$$  
\min_{w,\rho,\xi}  
\frac{1}{2}|w|^2+  
\frac{1}{\nu n}\sum_{i=1}^{n}\xi_i-\rho  
$$

Subject to:

$$  
w^T\phi(x_i)\geq\rho-\xi_i  
$$

$$  
\xi_i\geq0  
$$

Where:

- w = Weight vector
    
- ρ = Offset of the decision boundary
    
- ξi = Slack variable
    
- ν = Parameter controlling the upper bound on the fraction of training errors and the lower bound on the fraction of support vectors
    
- φ(x) = Feature transformation
    
- n = Number of training observations
    

**3. Kernel Trick**

The kernel trick allows One-Class SVM to learn nonlinear decision boundaries without explicitly transforming the data into a higher-dimensional feature space.

A commonly used kernel is the **Radial Basis Function (RBF) Kernel**.

$$  
K(x,y)=e^{-\gamma|x-y|^2}  
$$

Where:

- x and y = Data points
    
- γ = Kernel coefficient
    

A larger γ produces a more localized influence of individual training observations, which can create a more complex decision boundary.

#### One-Class SVM Algorithm

1. Collect mostly normal training observations.
    
2. Standardize the features.
    
3. Select a kernel, commonly RBF.
    
4. Set parameters such as ν and γ.
    
5. Train the One-Class SVM model.
    
6. Learn the decision boundary around normal observations.
    
7. Predict the class of new observations.
    
8. Mark observations outside the learned normal region as anomalies.
    

#### Worked Example

Consider a dataset containing normal network traffic measurements:

|Observation|Data Value|
|---|---|
|A|10|
|B|11|
|C|12|
|D|13|
|E|100|

Assume the model is trained using A, B, C, and D as normal observations.

After training, the model learns a boundary around the normal data.

When observation E = 100 is tested, it lies outside the learned normal region.

**Result:** E is classified as an anomaly.

The exact decision boundary depends on the selected kernel, ν, γ, and training data. This example illustrates the concept rather than a numerical SVM calculation.

### 4.4 Isolation Forest vs. One-Class SVM

|Feature|Isolation Forest|One-Class SVM|
|---|---|---|
|Basic approach|Isolates observations using random trees|Learns a boundary around normal data|
|Main principle|Anomalies are easier to isolate|Anomalies lie outside the learned normal region|
|Training data|Unlabelled data|Primarily normal data|
|Complexity|Generally efficient|Can be computationally expensive on large datasets|
|High-dimensional data|Often performs well|Performance depends on kernel and feature selection|
|Parameter sensitivity|Depends on tree and sampling settings|Sensitive to ν, γ, and kernel choice|
|Scalability|Generally good|Less suitable for very large datasets|
|Decision mechanism|Average path length and anomaly score|Decision function and boundary|

**Conclusion:** Isolation Forest is often a practical choice for large datasets, while One-Class SVM is useful when a more flexible decision boundary around normal data is required.

### 4.5 Fraud Detection Use Case

Fraud detection is a major application of anomaly detection in banking and financial services.

**Problem:** A bank wants to identify suspicious credit card transactions without having labelled examples of every possible fraud pattern.

#### Detection Workflow

1. **Data Collection:** Collect transaction amount, time, location, merchant category, and transaction frequency.
    
2. **Data Preprocessing:** Handle missing values, encode categorical features, and scale numerical variables where necessary.
    
3. **Model Training:** Train an Isolation Forest or One-Class SVM using historical transaction data.
    
4. **Anomaly Detection:** Evaluate new transactions and calculate anomaly scores or decision labels.
    
5. **Risk Classification:** Flag unusual transactions for further investigation.
    
6. **Action:** Request additional verification, temporarily hold a transaction, or send it for manual review.
    

**Example:**

A customer normally makes transactions worth ₹500–₹2,000. Suddenly, a transaction worth ₹80,000 occurs in an unusual location.

The transaction may be flagged as suspicious because it differs from the customer's normal spending behaviour.

However, an unusual transaction is not automatically fraudulent. Additional checks are required before taking action.

**Benefits:**

- Detects unusual transaction patterns.
    
- Helps identify previously unseen fraud behaviour.
    
- Supports real-time transaction monitoring.
    
- Reduces the need for manually defined rules.
    

**Limitations:**

- Legitimate transactions may be flagged as anomalies.
    
- Fraud patterns may change over time.
    
- Models require regular monitoring and retraining.
    
- Anomaly detection alone cannot confirm fraud.
    

---

## 5. Quick Revision

### Important Formulas

|Concept|Formula|
|---|---|
|Euclidean Distance|(d=\sqrt{\sum(x_i-y_i)^2})|
|K-Means Objective|(J=\sum_{j=1}^{K}\sum_{x_i\in C_j}\|x_i-\mu_j\|^2)|
|Standardization|(Z=\frac{X-\mu}{\sigma})|
|Covariance Matrix|(\Sigma=\frac{1}{n-1}Z^TZ)|
|Eigenvalue Equation|(\Sigma v=\lambda v)|
|Explained Variance Ratio|(EVR_i=\frac{\lambda_i}{\sum_j\lambda_j})|
|PCA Transformation|(Z_{\text{new}}=ZV_k)|
|Support|(\frac{Count(X\cup Y)}{N})|
|Confidence|(\frac{Support(X\cup Y)}{Support(X)})|
|Lift|(\frac{Confidence(X\rightarrow Y)}{Support(Y)})|
|Isolation Forest Score|(s(x,n)=2^{-E(h(x))/c(n)})|
|RBF Kernel|(K(x,y)=e^{-\gamma\|x-y\|^2})|

### Important Differences to Remember

|Comparison|Key Difference|
|---|---|
|K-Means vs. Hierarchical|Centroid-based partitioning vs. hierarchical merging or splitting|
|Agglomerative vs. Divisive|Bottom-up vs. top-down|
|Single vs. Complete Linkage|Minimum distance vs. maximum distance|
|Feature Selection vs. Extraction|Selects existing features vs. creates new features|
|Apriori vs. FP-Growth|Candidate generation vs. FP-Tree pattern growth|
|Isolation Forest vs. One-Class SVM|Isolation-based detection vs. boundary-based detection|
|Support vs. Confidence vs. Lift|Frequency vs. conditional probability vs. association strength|

### Important Exam Questions

**5-Mark Questions**

1. Define clustering and explain the K-Means algorithm.
    
2. Explain Euclidean distance and the K-Means objective function.
    
3. Differentiate between agglomerative and divisive hierarchical clustering.
    
4. Explain single, complete, and average linkage methods.
    
5. What is dimensionality reduction? Explain its advantages.
    
6. Define PCA and explain principal components.
    
7. Explain support, confidence, and lift with examples.
    
8. Describe the Apriori Principle.
    
9. Explain the FP-Growth algorithm and FP-Tree.
    
10. Define outlier detection and explain its applications.
    
11. Explain the working of Isolation Forest.
    
12. What is One-Class SVM? Explain the RBF kernel.
    

**10-Mark Questions**

1. Explain the K-Means clustering algorithm with a numerical example.
    
2. Explain hierarchical clustering, dendrograms, and linkage methods with a worked example.
    
3. Compare K-Means and hierarchical clustering.
    
4. Explain PCA in detail, including standardization, covariance matrix, eigenvalues, eigenvectors, and explained variance ratio.
    
5. Explain how PCA and K-Means are combined for market segmentation.
    
6. Explain the Apriori algorithm with a complete numerical example.
    
7. Explain FP-Growth, FP-Tree construction, and recursive mining with an example.
    
8. Compare Apriori and FP-Growth and discuss their applications.
    
9. Explain Isolation Forest with its anomaly score formula and a worked example.
    
10. Explain One-Class SVM, its objective function, and the RBF kernel.
    
11. Compare Isolation Forest and One-Class SVM.
    
12. Explain how anomaly detection is used in credit card fraud detection.
    

---

## 6. Recommended Learning Sequence

Follow this order to understand the unit progressively:

1. [[Unsupervised Learning]]
    
2. [[Clustering]]
    
3. [[Euclidean Distance]]
    
4. [[K-Means Clustering]]
    
5. [[Hierarchical Clustering]]
    
6. [[Dendrogram]]
    
7. [[Linkage Methods]]
    
8. [[Dimensionality Reduction]]
    
9. [[Principal Component Analysis]]
    
10. [[Covariance Matrix]]
    
11. [[Eigenvalues and Eigenvectors]]
    
12. [[Explained Variance Ratio]]
    
13. [[Market Segmentation]]
    
14. [[Association Rule Mining]]
    
15. [[Support]]
    
16. [[Confidence]]
    
17. [[Lift]]
    
18. [[Apriori Algorithm]]
    
19. [[FP-Growth Algorithm]]
    
20. [[FP-Tree]]
    
21. [[Outlier Detection]]
    
22. [[Isolation Forest]]
    
23. [[One-Class SVM]]
    
24. [[Fraud Detection]]
    

## 7. Key Takeaways

- **Clustering** groups similar observations without predefined labels.
    
- **K-Means** uses centroids and minimizes within-cluster variation.
    
- **Hierarchical Clustering** creates a tree-like structure of clusters.
    
- **PCA** reduces dimensionality by transforming original features into principal components.
    
- **Market Segmentation** groups customers based on shared characteristics.
    
- **Association Rule Mining** discovers relationships between items.
    
- **Apriori** uses candidate generation and pruning.
    
- **FP-Growth** uses an FP-Tree to mine frequent patterns efficiently.
    
- **Outlier Detection** identifies unusual observations.
    
- **Isolation Forest** detects anomalies using path lengths in random trees.
    
- **One-Class SVM** learns a boundary around normal observations.
    
- **Fraud Detection** uses anomaly detection to identify suspicious transactions for further investigation.
    

---

## 8. Important Prerequisite Topics

- [[Descriptive Statistics]]
    
- [[Mean and Standard Deviation]]
    
- [[Euclidean Distance]]
    
- [[Probability]]
    
- [[Linear Algebra]]
    
- [[Vectors and Matrices]]
    
- [[Covariance and Correlation]]
    
- [[Decision Trees]]
    
- [[Support Vector Machines]]
    
- [[Machine Learning Fundamentals]]
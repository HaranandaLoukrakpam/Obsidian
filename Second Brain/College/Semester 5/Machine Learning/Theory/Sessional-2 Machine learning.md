---

course: Machine Learning  
code: 24BCSM3102R  
exam: 2nd Sessional Examination  
semester: 5th  
section: A  
total_marks: 30  
tags:

- machine-learning
    
- artificial-intelligence
    
- regression
    
- classification
    
- clustering
    
- anomaly-detection
    

---

# Machine Learning — 2nd Sessional Examination

**Course:** Machine Learning (`24BCSM3102R`)  
**Semester:** 5th Semester (Section A)  
**Total Marks:** 30

---

## Section A: Short Answer Questions (2 × 4 = 8 Marks)

### Q1. Identify the limitation of Linear Regression in predicting categorical class labels. (2 Marks)

[[Linear Regression]] is unsuitable for [[Classification]] because its predicted output $\hat{y} = w^T x + b$ is unbounded and continuous ($(-\infty, +\infty)$), rather than constrained to valid class probabilities in $[0, 1]$.

**Key Limitations:**

- **Unbounded Predictions & Outlier Sensitivity:** Extreme feature values shift the regression hyperplane, dragging decision thresholds and causing severe misclassification of valid points.
    
- **Invalid Ordinal Assumption:** Encoding multi-class categories as integers (e.g., $0, 1, 2$) forces an artificial ordering and equal spacing between distinct classes where none exists.
    

---

### Q2. Differentiate Multiple Regression from Linear Regression with a single predictor. (2 Marks)

|Feature|[[Simple Linear Regression]] (Single Predictor)|[[Multiple Linear Regression]]|
|---|---|---|
|**Input Variables**|One independent feature $x$|Two or more independent features $x_1, x_2, \dots, x_p$|
|**Model Equation**|$\hat{y} = \beta_0 + \beta_1 x$|$\hat{y} = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_p x_p$|
|**Geometric Representation**|A 2D straight line|A $(p+1)$-dimensional [[Hyperplane]]|
|**Key Challenge**|Underfitting complex relationships|[[Multicollinearity]] among correlated predictors|

---

### Q3. State the reason a Decision Tree may overfit despite high training accuracy. (2 Marks)

An unpruned [[Decision Tree]] continues splitting nodes recursively until every leaf node is completely pure (containing samples of a single class), achieving near-100% training accuracy via [[Overfitting]].

**Reason:**

- By growing excessively deep, the tree creates overly specific, fragmented decision rules that memorize random [[Noise]] and isolated outliers in the training set rather than generalizable patterns.
    
- This results in extremely low [[Bias]] on training data but high [[Variance]] on unseen test samples, which can be mitigated via [[Pruning]], `max_depth`, or `min_samples_leaf` constraints.
    

---

### Q4. The choice of $k$ affects the performance of k-Nearest Neighbors (kNN), why? (2 Marks)

In [[k-Nearest Neighbors]] (kNN), the hyperparameter $k$ controls the size of the local neighborhood used for voting or averaging, directly governing the [[Bias-Variance Trade-off]].

- **Small $k$ (e.g., $k = 1$):** Creates highly irregular, jagged decision boundaries sensitive to individual noisy points, resulting in low [[Bias]] and high [[Variance]] ([[Overfitting]]).
    
- **Large $k$:** Smooths out decision boundaries by averaging over a wide region, reducing noise sensitivity (low [[Variance]]) but blurring local class boundaries and ignoring minority patterns (high [[Bias]] / [[Underfitting]]).
    

---

## Section B: Medium Answer Questions (4 × 3 = 12 Marks)

### Q5. Can a machine learning classification model with high accuracy still perform poorly on an imbalanced dataset? Explain with a suitable example. (4 Marks)

**Yes.** On an [[Imbalanced Dataset]], overall [[Accuracy]] is dominated by the majority class, giving rise to the **[[Accuracy Paradox]]**.

**Explanation & Mathematical Illustration:**

Accuracy evaluates total correct predictions across all classes equally:

$$  
\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}  
$$

When one class constitutes the vast majority of samples, a trivial classifier can ignore the minority class entirely and still achieve seemingly exceptional accuracy.

**Suitable Example: Credit Card Fraud Detection**

- Suppose a dataset contains $10,000$ transactions: $9,950$ legitimate ($99.5%$) and $50$ fraudulent ($0.5%$).
    
- A naive model that predicts **Legitimate** for every transaction yields:
    
    - $TP = 0$
        
    - $FN = 50$
        
    - $TN = 9,950$
        
    - $FP = 0$
        

$$  
\text{Accuracy} = \frac{0 + 9950}{10000} = 99.5%  
$$

- Despite 99.5% accuracy, the model detects zero fraud cases ($[[Recall]] = 0$), making it completely ineffective.
Metrics such as [[Precision]], [[Recall]], [[F1-Score]], and [[PR-AUC]] are required instead.

---

### Q6. How do K-means and Hierarchical Clustering differ in their approach to forming clusters, and how does the choice of method affect the results? (4 Marks)

#### Approach to Forming Clusters

**1. [[K-Means Clustering]] (Partitional & Centroid-Based)**

- Requires pre-specifying the number of clusters $K$.
    
- It iteratively assigns data points to their nearest cluster centroid (minimizing within-cluster sum of squares) and updates centroids until convergence.
    

**Objective Function:**

$$  
J = \sum_{i=1}^{K} \sum_{x \in C_i} \Vert x - \mu_i \Vert^2  
$$

**2. [[Hierarchical Clustering]] (Connectivity-Based)**

- Builds a nested tree of clusters ([[Dendrogram]]) without requiring $K$ upfront.
    
- In the agglomerative (bottom-up) approach, each point starts as its own cluster and pairs are iteratively merged based on a [[Linkage Criterion]] (Single, Complete, Average, or Ward's linkage) until one cluster remains.
    

#### How Method Choice Affects Results

1. **Cluster Geometry:**
    
    - K-Means assumes spherical, isotropic, similarly sized clusters and fails on non-convex shapes (e.g., concentric rings).
        
    - Hierarchical Clustering with single linkage can capture elongated or irregular shapes.
        
2. **Determinism & Stability:**
    
    - K-Means is stochastic (sensitive to initial centroid placement and outliers), producing different partitions across runs unless initialized carefully (e.g., [[K-Means++]]).
        
    - Hierarchical Clustering is deterministic for a fixed distance metric and linkage rule.
        
3. **Scalability vs. Granularity:**
    
    - K-Means scales linearly ($O(nKt)$) to massive datasets.
        
    - Hierarchical Clustering ($O(n^2)$ to $O(n^3)$) is computationally expensive on large datasets but allows cutting the dendrogram at any level to inspect multi-scale cluster granularity.
        

---

### Q7. Why might Isolation Forest and One-Class SVM identify different outliers in the same dataset? Explain conceptually. (4 Marks)

[[Isolation Forest]] and [[One-Class SVM]] rely on fundamentally different mathematical assumptions to define normality and detect [[Outlier]]s ([[Anomaly Detection]]).

**1. Isolation vs. Boundary Enclosing**

- **[[Isolation Forest]]:** A tree-ensemble method based on the principle that anomalies are "few and different." It recursively partitions feature space using random axis-aligned splits. Outliers require significantly shorter average path lengths $h(x)$ from the root to isolate than dense normal points.
    
- **[[One-Class SVM]]:** A kernel-based discriminative method that maps data into a high-dimensional feature space (via a [[Kernel Function]] like RBF) and learns a tight decision boundary (hyperplane or hypersphere) enclosing the majority of normal points. Points falling outside this boundary are flagged as outliers.
    

**2. Sensitivity to Geometry & Density**

- Because Isolation Forest uses axis-aligned splits, it isolates global outliers and points lying in sparse regions efficiently, but can struggle with anomalies hidden inside complex non-linear manifolds or rotated feature correlations.
    
- Because One-Class SVM relies on smooth kernel boundaries, it captures complex non-linear manifolds well. A point inside a curved normal cluster may be marked normal by One-Class SVM while being flagged by Isolation Forest's orthogonal cuts—or conversely, a point slightly outside a tight RBF boundary may be flagged by One-Class SVM despite having a moderate tree path length.
    

**3. Parameterization & Contamination Sensitivity**

- One-Class SVM is sensitive to the hyperparameter $\nu$ (upper bound on outlier fraction) and kernel bandwidth $\gamma$.
    
- Isolation Forest depends on sub-sampling size $\psi$ and tree depth, leading to differing sensitivity to local density variations.
    

---

## Section C: Long Answer Question (10 × 1 = 10 Marks)

### Q8. Given six data points: C1(2,3), C2(3,4), C3(4,3), C4(8,7), C5(9,8), C6(10,7). Apply K-Means with K = 2 and initial centroids C1(2,3) and C4(8,7). (10 Marks)

**Given Data:**

|Point|X|Y|
|---|---|---|
|C1|2|3|
|C2|3|4|
|C3|4|3|
|C4|8|7|
|C5|9|8|
|C6|10|7|

- Number of clusters: $K = 2$
    
- Initial centroid 1: $\mu_1^{(0)} = C1(2,3)$
    
- Initial centroid 2: $\mu_2^{(0)} = C4(8,7)$
    

#### (a) Calculate Euclidean distances and assign clusters (3 Marks)

The [[Euclidean Distance]] between a point $P(x_1, y_1)$ and a centroid $\mu(x_2, y_2)$ is:

$$  
d(P,\mu) = \sqrt{(x_1-x_2)^2 + (y_1-y_2)^2}  
$$

**Initial Centroids:**

- $\mu_1^{(0)} = C1(2,3)$
    
- $\mu_2^{(0)} = C4(8,7)$
    

|Point|Coordinates|Distance to $\mu_1^{(0)}(2,3)$|Distance to $\mu_2^{(0)}(8,7)$|Assigned Cluster|
|---|---|---|---|---|
|**C1**|(2,3)|$\sqrt{(2-2)^2+(3-3)^2} = \mathbf{0.00}$|$\sqrt{(2-8)^2+(3-7)^2} = \sqrt{52} \approx 7.21$|**Cluster 1**|
|**C2**|(3,4)|$\sqrt{1+1} = \sqrt{2} \approx \mathbf{1.41}$|$\sqrt{25+9} = \sqrt{34} \approx 5.83$|**Cluster 1**|
|**C3**|(4,3)|$\sqrt{4+0} = \mathbf{2.00}$|$\sqrt{16+16} = \sqrt{32} \approx 5.66$|**Cluster 1**|
|**C4**|(8,7)|$\sqrt{52} \approx 7.21$|$\mathbf{0.00}$|**Cluster 2**|
|**C5**|(9,8)|$\sqrt{49+25} = \sqrt{74} \approx 8.60$|$\sqrt{1+1} = \sqrt{2} \approx \mathbf{1.41}$|**Cluster 2**|
|**C6**|(10,7)|$\sqrt{64+16} = \sqrt{80} \approx 8.94$|$\sqrt{4+0} = \mathbf{2.00}$|**Cluster 2**|

**Cluster Assignments (Iteration 1):**

- **Cluster 1:** ${C1(2,3), C2(3,4), C3(4,3)}$
    
- **Cluster 2:** ${C4(8,7), C5(9,8), C6(10,7)}$
    

---

#### (b) Calculate the new centroids (3 Marks)

Each updated [[Centroid]] is the arithmetic mean of all points assigned to its cluster.

**Formula:**

$$  
\mu_k^{(1)} =  
\left(  
\frac{1}{|S_k|}\sum_{x_i \in S_k}x_i,  
\frac{1}{|S_k|}\sum_{y_i \in S_k}y_i  
\right)  
$$

**New Centroid for Cluster 1 ($\mu_1^{(1)}$):**

$$  
\mu_1^{(1)} =  
\left(  
\frac{2+3+4}{3},  
\frac{3+4+3}{3}  
\right)  
$$

$$  
= \left(\frac{9}{3},\frac{10}{3}\right)  
= \mathbf{(3,;3.33)}  
$$

**New Centroid for Cluster 2 ($\mu_2^{(1)}$):**

$$  
\mu_2^{(1)} =  
\left(  
\frac{8+9+10}{3},  
\frac{7+8+7}{3}  
\right)  
$$

$$  
= \left(\frac{27}{3},\frac{22}{3}\right)  
= \mathbf{(9,;7.33)}  
$$

---

#### (c) Perform one more iteration and check convergence (2 Marks)

Recompute Euclidean distances using the updated centroids:

- $\mu_1^{(1)} = (3,3.33)$
    
- $\mu_2^{(1)} = (9,7.33)$
    

|Point|Coordinates|Distance to $\mu_1^{(1)}(3,3.33)$|Distance to $\mu_2^{(1)}(9,7.33)$|Assigned Cluster|
|---|---|---|---|---|
|**C1**|(2,3)|$\sqrt{1+0.11} \approx \mathbf{1.05}$|$\sqrt{49+18.78} \approx 8.23$|**Cluster 1**|
|**C2**|(3,4)|$\sqrt{0+0.44} \approx \mathbf{0.67}$|$\sqrt{36+11.11} \approx 6.86$|**Cluster 1**|
|**C3**|(4,3)|$\sqrt{1+0.11} \approx \mathbf{1.05}$|$\sqrt{25+18.78} \approx 6.62$|**Cluster 1**|
|**C4**|(8,7)|$\sqrt{25+13.44} \approx 6.20$|$\sqrt{1+0.11} \approx \mathbf{1.05}$|**Cluster 2**|
|**C5**|(9,8)|$\sqrt{36+21.78} \approx 7.60$|$\sqrt{0+0.44} \approx \mathbf{0.67}$|**Cluster 2**|
|**C6**|(10,7)|$\sqrt{49+13.44} \approx 7.90$|$\sqrt{1+0.11} \approx \mathbf{1.05}$|**Cluster 2**|

**Convergence Check:**

- Cluster memberships remain identical:
    
    - **Cluster 1:** ${C1,C2,C3}$
        
    - **Cluster 2:** ${C4,C5,C6}$
        
- Recalculating centroids produces the exact same coordinates:
    
    - $\mu_1^{(2)} = (3,3.33)$
        
    - $\mu_2^{(2)} = (9,7.33)$
        
- Since neither cluster assignments nor centroid coordinates changed ($\mu_k^{(2)} = \mu_k^{(1)}$), **the algorithm has converged**.
    

---

#### (d) Explain one practical application of the resulting clusters (2 Marks)

**Application: Retail [[Customer Segmentation]]**

Suppose:

- The X-axis represents **Purchase Frequency** (visits per month).
    
- The Y-axis represents **Average Spending Score** (in thousands).
    

**Cluster 1: Low-Frequency, Budget Shoppers**

- Centroid: $\mu_1 = (3,3.33)$
    
- Identifies customers who shop less frequently and spend less.
    
- Can be targeted with discount coupons, entry-level bundles, and re-engagement campaigns to boost visit frequency.
    

**Cluster 2: High-Frequency, High-Value VIP Customers**

- Centroid: $\mu_2 = (9,7.33)$
    
- Identifies customers who shop frequently and spend more.
    
- Can be enrolled in loyalty tiers, early-access product launches, and personalized retention rewards to maximize lifetime value.
    

---

## Important Topics for Revision

- [[Linear Regression]]
    
- [[Simple Linear Regression]] and [[Multiple Linear Regression]]
    
- [[Classification]]
    
- [[Decision Tree]] and [[Pruning]]
    
- [[k-Nearest Neighbors]]
    
- [[Bias-Variance Trade-off]]
    
- [[Imbalanced Dataset]] and [[Accuracy Paradox]]
    
- [[Precision]], [[Recall]], [[F1-Score]] and [[PR-AUC]]
    
- [[K-Means Clustering]]
    
- [[Hierarchical Clustering]] and [[Dendrogram]]
    
- [[Linkage Criterion]]
    
- [[Isolation Forest]]
    
- [[One-Class SVM]]
    
- [[Anomaly Detection]] and [[Outlier]]
    
- [[Euclidean Distance]]
    
- [[Centroid]]
    
- [[Customer Segmentation]]
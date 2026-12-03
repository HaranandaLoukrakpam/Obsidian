---
title: "Part 5 — Unsupervised Machine Learning"
tags:
  - predictive-analytics
  - unsupervised-learning
  - clustering
  - k-means
  - hierarchical-clustering
  - dbscan
  - exam-notes
status: complete
---

# Part 5 — Unsupervised Machine Learning

---

## 22. Introduction to Clustering

### 22.1 Introduction to Unsupervised Learning

[[Unsupervised Learning]] is a branch of [[Machine Learning]] that trains algorithms on **[[Unlabeled Data]]**—datasets containing only input features $X = \{x_1, x_2, \dots, x_n\}$ with no predefined [[Target Variable]] $Y$. The objective is to discover hidden patterns, natural groupings, latent structures, or anomalies directly from the data.

**Primary Unsupervised Tasks:**
- **[[Clustering]]:** Grouping similar observations together (e.g., [[K-Means]], [[Hierarchical Clustering]], [[DBSCAN]]).
- **[[Dimensionality Reduction]]:** Compressing high-dimensional feature spaces while preserving variance (e.g., [[PCA]]).
- **[[Association Rule Mining]]:** Discovering co-occurrence rules in transactional data (e.g., [[Apriori]]).
- **[[Anomaly Detection]]:** Isolating rare, atypical observations.

---

### 22.2 Introduction to Clustering

[[Clustering]] is the task of partitioning a set of observations into distinct groups called **[[Clusters]]** based on mathematical similarity.

**Two Fundamental Objectives:**
1. **High [[Intra-Cluster Similarity]]:** Observations within the *same* cluster must be as close/similar to each other as possible (compactness).
2. **Low [[Inter-Cluster Similarity]]:** Observations in *different* clusters must be as far apart/dissimilar from each other as possible (separation).

**Types of Clustering Algorithms:**
- **[[Partitioning-Based]]:** Divides data into $K$ non-overlapping clusters (e.g., [[K-Means]], K-Medoids).
- **[[Hierarchical-Based]]:** Builds a nested tree of clusters (e.g., [[Agglomerative Clustering]], [[Divisive Clustering]]).
- **[[Density-Based]]:** Forms clusters as dense regions separated by sparse regions (e.g., [[DBSCAN]]).

---

### 22.3 Applications of Clustering

- **[[Customer Segmentation]]:** Grouping customers by purchasing behavior, demographics, or [[RFM Analysis]] for targeted marketing.
- **[[Document and Text Clustering]]:** Organizing news articles, research papers, or support tickets into topic groups.
- **[[Image Segmentation]]:** Partitioning digital images into regions based on pixel color or intensity.
- **[[Anomaly and Fraud Detection]]:** Identifying transactions or network traffic that do not belong to any normal cluster.
- **[[Bioinformatics]]:** Grouping genes with similar expression patterns or classifying biological species.

---

### 22.4 Distance and Similarity Measures

Clustering relies entirely on quantifying how close or similar two observations $p = (p_1, p_2, \dots, p_m)$ and $q = (q_1, q_2, \dots, q_m)$ are.

| Measure                            | Formula                                                                                                                                   | Best Used For                                                                           |                           |                                                                                 |     |                                                            |
| :--------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------- | ------------------------- | ------------------------------------------------------------------------------- | --- | ---------------------------------------------------------- |
| **[[Euclidean Distance]]** ($L_2$) | $d(p, q) = \sqrt{\sum_{j=1}^{m} (p_j - q_j)^2}$                                                                                           | Continuous numerical features (straight-line distance; default for K-Means)             |                           |                                                                                 |     |                                                            |
| **[[Manhattan Distance]]** ($L_1$) | $$d(p, q) = \sum_{j=1}^{m}$$                                                                                                              | p_j - q_j                                                                               | $                         | High-dimensional data, grid-like paths, or datasets with outliers               |     |                                                            |
| **[[Minkowski Distance]]**         | d(p, q) = \left( \sum_{j=1}^{m}<br>                                                                                                       | p_j - q_j                                                                               | ^r \right)^{\frac{1}{r}}$ | Generalized distance ($r=1 \rightarrow$ Manhattan, $r=2 \rightarrow$ Euclidean) |     |                                                            |
| **[[Cosine Similarity]]**          | $\text{sim}(p, q) = \frac{p \cdot q}{\|p\|\|q\|} = \frac{\sum_{j=1}^{m} p_j q_j}{\sqrt{\sum_{j=1}^{m} p_j^2}\sqrt{\sum_{j=1}^{m} q_j^2}}$ | [[Text Mining]] and high-dimensional sparse vectors (measures angle, ignores magnitude) |                           |                                                                                 |     |                                                            |
| **[[Jaccard Similarity]]**         | $J(A, B) = \frac{                                                                                                                         | A \cap B                                                                                | }{                        | A \cup B                                                                        | }$  | Binary attributes or set-based data (e.g., market baskets) |

> [!warning] Exam Rule: Feature Scaling
> Because distance measures are scale-dependent, always apply **[[Standardization]]** or **[[Min-Max Scaling]]** before clustering so large-scale features do not dominate the distance calculation.

---

## 23. K-Means Clustering

### 23.1 Introduction to K-Means

[[K-Means Clustering]] is a **partitioning-based** unsupervised algorithm that divides $n$ observations into **$K$ mutually exclusive, spherical clusters**, where $K$ is specified in advance.

**Objective Function — Minimize [[Within-Cluster Sum of Squares]] ([[WCSS]] / [[Inertia]]):**

$$J = \sum_{k=1}^{K} \sum_{x_i \in C_k} \|x_i - \mu_k\|^2$$

Where $C_k$ is the $k$-th cluster and $\mu_k$ is its [[Centroid]].

---

### 23.2 Working Principle of K-Means

K-Means uses an iterative two-step optimization process (a special case of [[Expectation-Maximization]]):
1. **Initialization:** Choose the number of clusters $K$ and initialize $K$ centroids (randomly or via **[[K-Means++]]**, which spreads initial centroids apart to avoid poor local minima).
2. **[[Cluster Assignment]] Step:** Assign every observation to the cluster of its nearest centroid.
3. **[[Centroid Update]] Step:** Recalculate each centroid as the mean of all observations assigned to that cluster.
4. **Convergence:** Repeat Steps 2 and 3 until cluster assignments stop changing, centroids move less than a tolerance threshold, or a maximum number of iterations is reached.

---

### 23.3 Centroid

A [[Centroid]] ($\mu_k$) is the **geometric center (arithmetic mean vector)** of all data points belonging to cluster $C_k$. It does not need to be an actual data point from the dataset.

$$\mu_k = \frac{1}{|C_k|} \sum_{x_i \in C_k} x_i$$

Where $|C_k|$ is the number of observations in cluster $C_k$.

---

### 23.4 Cluster Assignment

In each iteration, every observation $x_i$ is assigned to the cluster $C_k$ whose centroid $\mu_k$ minimizes the squared [[Euclidean Distance]]:

$$c^{(i)} = \arg\min_{k \in \{1, \dots, K\}} \|x_i - \mu_k\|^2$$

This partitions the feature space into convex polygonal regions (a [[Voronoi Diagram]]).

---

### 23.5 Updating Centroids

After all observations are assigned, each centroid $\mu_k$ is moved to the new mean position of the points currently in cluster $C_k$:

$$\mu_k^{\text{new}} = \frac{1}{|C_k|} \sum_{x_i \in C_k} x_i$$

Because both the assignment step and the update step monotonically decrease the [[WCSS]] objective $J$, K-Means is guaranteed to converge in a finite number of iterations (though potentially to a **[[Local Optimum]]**, which is why running multiple random initializations is standard practice).

---

### 23.6 Elbow Method

The [[Elbow Method]] is a heuristic for determining the optimal number of clusters $K$:
1. Run K-Means for a range of values (e.g., $K = 1, 2, \dots, 10$).
2. Compute the **[[WCSS]] (Inertia)** for each $K$.
3. Plot $K$ on the x-axis against $\text{WCSS}$ on the y-axis.
4. As $K$ increases, $\text{WCSS}$ always decreases (reaching $0$ when $K = n$). The optimal $K$ is located at the **"elbow" point**—where the rate of decrease sharply slows down, indicating diminishing returns from adding more clusters.

---

### 23.7 Choosing the Optimal Number of Clusters

When the Elbow plot is smooth and ambiguous, use quantitative validation metrics:

**[[Silhouette Score]] ($s$):**
Measures how well an observation $i$ fits within its own cluster compared to the nearest neighboring cluster:

$$s(i) = \frac{b(i) - a(i)}{\max\big(a(i), b(i)\big)}$$

Where:
- $a(i)$ = Mean intra-cluster distance (average distance from $i$ to all other points in the *same* cluster).
- $b(i)$ = Mean nearest-cluster distance (average distance from $i$ to all points in the *closest neighboring* cluster).

**Interpretation ($s(i) \in [-1, +1]$):**
- $s(i) \approx +1$: Well-clustered and clearly separated from neighboring clusters.
- $s(i) \approx 0$: Observation lies on or near the decision boundary between two clusters.
- $s(i) < 0$: Observation is likely assigned to the wrong cluster.

Select the $K$ that **maximizes the average Silhouette Score** across the dataset, balanced with **[[Domain Knowledge]]** (e.g., actionable business segments).

---

### 23.8 Customer Segmentation Using K-Means

- **Input Features ([[RFM Analysis]] / Demographics):** Annual Income, Spending Score (1–100), Recency (days since last purchase), Frequency (purchase count), Monetary Value (total spend).
- **Workflow:**
  1. Remove extreme [[Outliers]] (K-Means centroids are highly sensitive to outliers).
  2. Apply **[[Standardization]]** so Annual Income and Spending Score share the same scale.
  3. Use the [[Elbow Method]] and [[Silhouette Score]] to select optimal $K$ (e.g., $K = 5$).
  4. Fit K-Means and profile each cluster's centroid to assign business labels (e.g., *High-Income High-Spenders / VIPs*, *Budget-Conscious*, *At-Risk Customers*).

---

## 24. Hierarchical Clustering

### 24.1 Introduction to Hierarchical Clustering

[[Hierarchical Clustering]] builds a **nested, multi-level hierarchy of clusters** represented as a tree structure. Unlike K-Means, it does **not** require specifying the number of clusters $K$ in advance and produces deterministic results (no random centroid initialization).

---

### 24.2 Agglomerative Clustering

[[Agglomerative Clustering]] is a **bottom-up** approach (the most common form of hierarchical clustering):
1. Start by treating every individual observation as its own singleton cluster ($n$ clusters).
2. Compute the pairwise **[[Proximity Matrix]]** (distance matrix) between all clusters.
3. Merge the two **closest** clusters into a single cluster.
4. Recompute the distances between the newly merged cluster and all remaining clusters using a [[Linkage Method]].
5. Repeat Steps 3 and 4 until all observations are merged into **one single cluster** containing all $n$ points.

---

### 24.3 Divisive Clustering

[[Divisive Clustering]] (e.g., [[DIANA]]) is a **top-down** approach:
1. Start with all $n$ observations in a **single all-inclusive cluster**.
2. Recursively split the most heterogeneous cluster into two smaller sub-clusters.
3. Repeat until every observation forms its own singleton cluster (or a stopping criterion is reached).

*(Divisive clustering is computationally more expensive than agglomerative clustering because evaluating all possible splits of a cluster is exponential.)*

---

### 24.4 Linkage Methods

[[Linkage Methods]] define how the distance $D(A, B)$ between two clusters $A$ and $B$ is calculated during merging:

| Linkage Method | Formula | Behavior & Trade-off |
| :--- | :--- | :--- |
| **[[Single Linkage]]** (Minimum) | $D(A, B) = \min_{x \in A, y \in B} d(x, y)$ | Distance between the two *closest* points. Can capture non-elliptical shapes, but suffers from the **[[Chaining Effect]]** (merges distinct clusters connected by a thin bridge of noise). |
| **[[Complete Linkage]]** (Maximum) | $D(A, B) = \max_{x \in A, y \in B} d(x, y)$ | Distance between the two *farthest* points. Produces compact, tightly bound clusters, but is sensitive to [[Outliers]]. |
| **[[Average Linkage]]** (UPGMA) | $D(A, B) = \frac{1}{|A||B|} \sum_{x \in A} \sum_{y \in B} d(x, y)$ | Average pairwise distance between all points in $A$ and $B$. Balances single and complete linkage; less sensitive to noise. |
| **[[Ward's Linkage]]** | $\Delta(A, B) = \frac{|A||B|}{|A| + |B|} \|\mu_A - \mu_B\|^2$ | Merges the pair of clusters that causes the **minimum increase in total [[WCSS]]**. Produces evenly sized, compact spherical clusters (most popular default). |

---

### 24.5 Dendrogram

A [[Dendrogram]] is a tree-like diagram that visually records the entire sequence of cluster merges (or splits) in hierarchical clustering.

- **Horizontal Axis (X-axis):** Individual data points (leaves).
- **Vertical Axis (Y-axis):** Distance or dissimilarity level at which two clusters are merged.
- **Determining Optimal $K$:** Draw a **horizontal cut line** across the longest vertical branches that are not crossed by any extended horizontal line. The number of vertical lines intersected by this cut equals the optimal number of clusters $K$.

---

### 24.6 Customer Segmentation Using Hierarchical Clustering

- **Workflow:**
  1. Standardize customer features (e.g., Age, Annual Income, Spending Score).
  2. Compute the [[Euclidean Distance]] matrix and apply [[Agglomerative Clustering]] with **[[Ward's Linkage]]**.
  3. Plot the **[[Dendrogram]]** to inspect natural groupings at different granularities.
  4. Cut the dendrogram at the largest vertical distance gap to extract $K$ customer segments.
  5. Profile each segment to design tailored retention or upselling campaigns.
- **Limitation:** High time and memory complexity ($O(n^2)$ to $O(n^3)$), making it suitable for small-to-medium customer datasets rather than millions of records.

---

## 25. DBSCAN Clustering

### 25.1 Introduction to DBSCAN

**[[DBSCAN]]** (*Density-Based Spatial Clustering of Applications with Noise*) is a **density-based** clustering algorithm that groups together observations packed closely in high-density regions while marking points in low-density regions as **[[Noise]] (Outliers)**.

**Key Advantages:**
- Does **not** require specifying the number of clusters $K$ in advance.
- Discovers clusters of **arbitrary, non-spherical shapes** (e.g., crescents, rings, spirals).
- Built-in robustness to **[[Outliers]]**.

---

### 25.2 Epsilon ($\epsilon$)

**[[Epsilon]] ($\epsilon$)** is the **neighborhood radius** parameter. The **$\epsilon$-neighborhood** of a point $p$ is the set of all observations within distance $\epsilon$ of $p$:

$$N_\epsilon(p) = \{ q \in D \mid d(p, q) \le \epsilon \}$$

- **$\epsilon$ too small:** Most points remain isolated and are labeled as noise.
- **$\epsilon$ too large:** Distinct clusters merge together into one giant cluster.
- **Selection Heuristic:** Plot the **[[k-Distance Graph]]** (distance to the $k$-th nearest neighbor sorted in ascending order, where $k = \text{MinPts}$) and pick $\epsilon$ at the sharp "knee/elbow" point.

---

### 25.3 Minimum Points (MinPts)

**[[MinPts]]** is the minimum number of observations required within an $\epsilon$-neighborhood (including the point itself) to form a dense region.

**Selection Heuristics:**
- General rule of thumb: $\text{MinPts} \ge D + 1$ (where $D$ is the number of dimensions/features).
- For noisy or larger datasets: $\text{MinPts} \approx 2 \times D$ (minimum practical value is typically $3$ or $4$).

---

### 25.4 Core Points

A point $p$ is a **[[Core Point]]** if its $\epsilon$-neighborhood contains **at least $\text{MinPts}$ observations** (including $p$ itself):

$$|N_\epsilon(p)| \ge \text{MinPts}$$

Core points form the dense interior backbone of a cluster.

---

### 25.5 Border Points

A point $q$ is a **[[Border Point]]** if:
1. It has **fewer than $\text{MinPts}$** neighbors within radius $\epsilon$: $|N_\epsilon(q)| < \text{MinPts}$ (so it is *not* a core point), **AND**
2. It falls within the $\epsilon$-neighborhood of at least one **[[Core Point]]**.

Border points lie on the edges of a cluster and are assigned to that cluster, but they cannot expand the cluster further.

---

### 25.6 Noise Points

A point $r$ is a **[[Noise Point]] ([[Outlier]])** if it is **neither a [[Core Point]] nor a [[Border Point]]**—it has fewer than $\text{MinPts}$ neighbors within $\epsilon$ and is not reachable from any core point. DBSCAN explicitly labels noise points as `-1` instead of forcing them into a cluster.

> [!info] Density Reachability (Exam Concept)
> - **[[Directly Density-Reachable]]:** $q$ is within $N_\epsilon(p)$ and $p$ is a core point.
> - **[[Density-Reachable]]:** A chain of core points connects $p$ to $q$.
> - **[[Density-Connected]]:** Two points $p$ and $q$ are both density-reachable from a common core point $o$. A DBSCAN cluster is a maximal set of density-connected points.

---

### 25.7 DBSCAN vs K-Means

| Dimension | [[K-Means Clustering]] | [[DBSCAN]] |
| :--- | :--- | :--- |
| **Algorithm Family** | [[Partitioning-Based]] (Centroid-based) | [[Density-Based]] |
| **Pre-specify $K$?** | **Yes** (must choose $K$ beforehand) | **No** (determines number of clusters automatically) |
| **Key Hyperparameters** | Number of clusters ($K$) | Radius ($\epsilon$) and Minimum Points ($\text{MinPts}$) |
| **Cluster Shapes** | Assumes **spherical / convex**, similarly sized clusters | Discovers **arbitrary, non-linear shapes** |
| **Handling of Outliers** | **Sensitive** (forces every point into a cluster, pulling centroids) | **Robust** (explicitly isolates outliers as [[Noise Points]]) |
| **Varying Density Clusters** | Handles reasonably if well-separated | **Struggles** when clusters have vastly different densities (single fixed $\epsilon$) |
| **Computational Complexity** | Fast: $O(n \cdot K \cdot I \cdot d)$ | Moderate: $O(n \log n)$ with spatial index, $O(n^2)$ worst case |
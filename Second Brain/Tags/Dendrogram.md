# [[Dendrogram]]

A [[Dendrogram]] is a tree-structured diagram used in [[Hierarchical Clustering]] and [[Phylogenetics]] to illustrate the nested arrangement of clusters and the exact dissimilarity (distance) levels at which data points or sub-clusters merge or split.

## Structural Anatomy

* **Leaves (Terminal Nodes):** Located at the bottom (or left) of the tree, representing individual data observations $x_i \in \mathcal{D}$ ($n$ total leaves).
* **Internal Nodes (Clades / Merges):** Represent composite clusters formed by joining two or more child branches.
* **Branch Height (Vertical / Distance Axis):** Quantifies the [[Cophenetic Distance]] or inter-cluster dissimilarity $d(C_A, C_B)$ at the exact moment two clusters merge. Taller vertical stems indicate greater structural separation between merged groups.
* **Horizontal Cut Line (Threshold $h$):** Drawing a horizontal line across the [[Dendrogram]] at height $h$ partitions the dataset into $K$ flat, disjoint clusters corresponding to the number of vertical branches intersected.

## Mathematical Foundation ([[Agglomerative Clustering]])

Starting with $n$ singleton clusters $C_i = \{x_i\}$ and a pairwise distance matrix $D \in \mathbb{R}^{n \times n}$ (e.g., [[Euclidean Distance]] or [[Manhattan Distance]]), the tree is constructed iteratively over $n - 1$ merge steps by joining the pair minimizing a **[[Linkage Criterion]]**:

* **[[Single Linkage]] (Minimum / Nearest Neighbor):** Sensitive to chaining effects; detects non-elliptical elongated clusters:
  $$d_{\text{single}}(A, B) = \min_{x \in A, \, y \in B} d(x, y)$$
* **[[Complete Linkage]] (Maximum / Farthest Neighbor):** Produces compact, roughly equal-diameter clusters; sensitive to outliers:
  $$d_{\text{complete}}(A, B) = \max_{x \in A, \, y \in B} d(x, y)$$
* **[[Average Linkage]] (UPGMA):** Compromises between single and complete linkage using mean pairwise distance:
  $$d_{\text{avg}}(A, B) = \frac{1}{|A||B|} \sum_{x \in A} \sum_{y \in B} d(x, y)$$
* **[[Ward's Method]] (Minimum Variance):** Minimizes the increase in total within-cluster sum of squares ([[Inertia]]) upon merging:
  $$\Delta(A, B) = \frac{|A||B|}{|A| + |B|} \|\mu_A - \mu_B\|_2^2$$
* **[[Lance-Williams Formula]] (Unified Recurrence):** Updates distances from newly merged cluster $A \cup B$ to any remaining cluster $C$ in $\mathcal{O}(1)$ algebraic operations:
  $$d(A \cup B, C) = \alpha_A d(A, C) + \alpha_B d(B, C) + \beta d(A, B) + \gamma |d(A, C) - d(B, C)|$$

## Evaluation & Validation Metrics

* **[[Cophenetic Correlation Coefficient]] ($c$):** Measures how faithfully the [[Dendrogram]] preserves original pairwise Euclidean distances $d(i, j)$ via tree merge heights $t(i, j)$:
  $$c = \frac{\sum_{i < j} \big(d(i, j) - \bar{d}\big)\big(t(i, j) - \bar{t}\big)}{\sqrt{\left[\sum_{i < j} \big(d(i, j) - \bar{d}\big)^2\right] \left[\sum_{i < j} \big(t(i, j) - \bar{t}\big)^2\right]}}$$
  Values $c > 0.75$ indicate strong structural preservation.
* **[[Inconsistency Coefficient]]:** Compares the height of a merge link against the average height of neighboring links below it to identify natural cut thresholds.

## Standard Tooling

* **Python Ecosystem:** [[SciPy]] (`scipy.cluster.hierarchy.linkage`, `dendrogram`, `fcluster`, `cophenet`), [[Scikit-learn]] (`AgglomerativeClustering`), [[Seaborn]] (`clustermap` combining heatmaps with marginal dendrograms).
* **R Ecosystem:** Base `stats` (`hclust`, `as.dendrogram`, `cutree`), [[dendextend]].

## Boundaries

* **[[Dendrogram]] vs. [[Decision Tree]]:** Although both are tree diagrams, a [[Decision Tree]] is a supervised predictive model that splits data sequentially from root to leaves using feature thresholds to predict a target label $y$, whereas a [[Dendrogram]] is an unsupervised visual hierarchy recording geometric merge distances without target variables.
* **Limitations:** Standard agglomerative [[Dendrogram]] construction requires $\mathcal{O}(n^2)$ memory and $\mathcal{O}(n^2 \log n)$ to $\mathcal{O}(n^3)$ time complexity, making it computationally prohibitive for massive datasets without subsampling or pre-clustering (e.g., [[BIRCH]]), and merge decisions are greedy and irreversible.
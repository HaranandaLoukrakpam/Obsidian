# [[Data Mining]]

[[Data Mining]] is the computational process of discovering non-trivial, previously unknown, and actionable patterns, correlations, anomalies, and structures within large [[Data]] repositories by combining techniques from [[Machine Learning]], [[Statistical Analysis]], and [[Database Systems]].

## Core Tasks & Techniques

* **[[Association Rule Learning]]:** Discovers co-occurrence relationships among items in transactional datasets (e.g., [[Market Basket Analysis]]) using algorithms such as [[Apriori Algorithm]], [[FP-Growth]], and [[Eclat]].
* **[[Clustering]]:** Partitions unlabeled records into cohesive groups based on similarity metrics without predefined class labels via [[K-Means Clustering]], [[Hierarchical Clustering]], [[DBSCAN]], and [[Gaussian Mixture Models]] (GMM).
* **[[Classification]] & [[Regression Analysis]]:** Learns predictive mappings from labeled historical records using [[Decision Trees]] ([[CART]], [[C4.5]]), [[Naive Bayes]], [[Support Vector Machines]], and [[Neural Networks]].
* **[[Anomaly Detection]] (Outlier Mining):** Isolates rare observations that deviate significantly from normal behavioral baselines using [[Isolation Forest]], [[Local Outlier Factor]] (LOF), and [[One-Class SVM]].
* **[[Sequential Pattern Mining]] & [[Text Mining]]:** Extracts ordered event subsequences (e.g., [[PrefixSpan]], [[GSP]]) and structured insights from unstructured documents using [[Natural Language Processing]] (NLP) and [[TF-IDF]].

## Foundational Association Formulations

For an implication rule $X \Rightarrow Y$ over a transaction database $D$ of size $|D|$:

* **[[Support]]:** Proportion of total transactions containing both itemsets $X$ and $Y$:
  $$\text{Support}(X \Rightarrow Y) = P(X \cup Y) = \frac{\text{count}(X \cup Y)}{|D|}$$
* **[[Confidence]]:** Conditional probability that a transaction containing $X$ also contains $Y$:
  $$\text{Confidence}(X \Rightarrow Y) = P(Y \mid X) = \frac{\text{Support}(X \cup Y)}{\text{Support}(X)}$$
* **[[Lift]]:** Ratio of observed joint support to expected support under statistical independence ($\text{Lift} > 1$ indicates positive association):
  $$\text{Lift}(X \Rightarrow Y) = \frac{P(Y \mid X)}{P(Y)} = \frac{\text{Support}(X \cup Y)}{\text{Support}(X) \cdot \text{Support}(Y)}$$
* **[[Conviction]]:** Measures directional implication strength by comparing expected frequency without $Y$ against observed errors:
  $$\text{Conviction}(X \Rightarrow Y) = \frac{1 - \text{Support}(Y)}{1 - \text{Confidence}(X \Rightarrow Y)}$$

## Knowledge Discovery Process ([[KDD]])

[[Data Mining]] serves as the core analytical step within the broader [[Knowledge Discovery in Databases]] (KDD) pipeline:

1. **[[Data Selection]]:** Retrieving task-relevant subsets from [[Data Warehouses]] or operational databases.
2. **[[Data Preprocessing]] & [[Data Cleaning]]:** Resolving [[Missing Data]], removing noise, and reconciling schema inconsistencies.
3. **[[Data Transformation]]:** Applying [[Dimensionality Reduction]] ([[PCA]]), discretization, and feature normalization.
4. **[[Data Mining]]:** Executing pattern extraction algorithms over the prepared data.
5. **[[Pattern Evaluation]] & [[Knowledge Presentation]]:** Filtering spurious rules via interestingness thresholds and visualizing validated patterns.

## Standard Tooling

* **Python Ecosystem:** [[Scikit-learn]], [[MLxtend]] (Apriori, FP-Growth), [[SciPy]], [[NLTK]], [[spaCy]].
* **Distributed & GUI Platforms:** [[Apache Spark]] (`MLlib`), [[Weka]], [[RapidMiner]], [[KNIME]], [[Orange]].

## Boundaries

* **[[Data Mining]] vs. [[Machine Learning]]:** [[Data Mining]] focuses on exploratory pattern extraction and structural discovery from large static or transactional databases, whereas [[Machine Learning]] emphasizes building adaptive algorithms that generalize and improve predictive performance on unseen data.
* **[[Data Mining]] vs. [[Data Warehousing]]:** [[Data Warehousing]] handles the architectural storage, integration, and historical consolidation of enterprise data, while [[Data Mining]] is the analytical process executed on top of that repository.
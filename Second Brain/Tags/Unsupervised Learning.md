# [[Unsupervised Learning]]

[[Unsupervised Learning]] is a [[Machine Learning]] paradigm in which an algorithm discovers hidden structural patterns, groupings, probability densities, or lower-dimensional manifolds directly from unlabeled input data $\mathcal{D} = \{x_i\}_{i=1}^n$ without predefined target outputs or human-annotated labels.

## Core Formulations

* **Density Estimation Objective:** Models the underlying data-generating probability distribution $p(x; \theta)$ via [[Maximum Likelihood Estimation]]:
  $$\hat{\theta} = \arg\max_{\theta \in \Theta} \sum_{i=1}^{n} \log p(x_i; \theta)$$
* **[[K-Means Clustering]] Objective (Within-Cluster Sum of Squares / Inertia):** Partitions $n$ points into $K$ disjoint clusters $\mathcal{S} = \{S_1, \dots, S_K\}$ with centroids $\mu_k$:
  $$\arg\min_{\mathcal{S}} \sum_{k=1}^{K} \sum_{x \in S_k} \|x - \mu_k\|_2^2$$
* **[[Principal Component Analysis]] (PCA — Variance Maximization):** Finds an orthogonal projection matrix $W \in \mathbb{R}^{d \times k}$ ($k < d$) maximizing retained variance of centered data $X$:
  $$\max_{W^\top W = I_k} \operatorname{Tr}\big(W^\top X^\top X W\big)$$
* **[[Autoencoder]] Reconstruction Objective:** Learns an encoder $f_\phi$ and decoder $g_\psi$ minimizing information loss across a compressed bottleneck:
  $$\min_{\phi, \psi} \frac{1}{n} \sum_{i=1}^{n} \big\|x_i - g_\psi(f_\phi(x_i))\big\|_2^2$$

## Primary Task Paradigms

* **[[Clustering]]:** Partitions observations into cohesive subgroups such that intra-cluster similarity is maximized and inter-cluster similarity is minimized:
  * **Centroid & Partition-Based:** [[K-Means Clustering]], [[K-Medoids]] (PAM).
  * **Density-Based:** [[DBSCAN]], [[HDBSCAN]], [[OPTICS]] (discovers arbitrarily shaped clusters and isolates noise).
  * **Hierarchical:** [[Agglomerative Clustering]] and [[Divisive Clustering]] (produces multi-scale [[Dendrograms]]).
  * **Probabilistic / Model-Based:** [[Gaussian Mixture Models]] (GMM) trained via [[Expectation-Maximization]] (EM).
* **[[Dimensionality Reduction]] & [[Manifold Learning]]:** Projects high-dimensional features into compact representations for visualization, compression, and mitigating the [[Curse of Dimensionality]]:
  * **Linear Methods:** [[Principal Component Analysis]] (PCA), [[Singular Value Decomposition]] (SVD), [[Independent Component Analysis]] (ICA), [[Non-Negative Matrix Factorization]] (NMF).
  * **Non-Linear Manifold Methods:** [[t-SNE]], [[UMAP]], [[Isomap]], [[Autoencoders]].
* **[[Anomaly Detection]] (Outlier Detection):** Identifies rare, non-conforming patterns deviating from normal data distributions via [[Isolation Forest]], [[Local Outlier Factor]] (LOF), and [[One-Class SVM]].
* **[[Association Rule Learning]]:** Extracts frequent item co-occurrences in transactional data via [[Apriori Algorithm]] and [[FP-Growth]].
* **[[Generative Modeling]]:** Learns latent data distributions to synthesize new realistic samples via [[Variational Autoencoders]] (VAEs), [[Generative Adversarial Networks]] (GANs), and [[Diffusion Models]].

## Evaluation Metrics (Label-Free Internal Validation)

Because ground-truth target labels are absent, evaluation relies on internal geometric structure or downstream utility:

* **[[Silhouette Score]]:** Measures cluster cohesion $a(i)$ versus separation $b(i)$ bounded within $[-1, +1]$:
  $$s(i) = \frac{b(i) - a(i)}{\max\{a(i), b(i)\}}$$
* **[[Davies-Bouldin Index]] & [[Calinski-Harabasz Index]]:** Quantify ratios of within-cluster dispersion to between-cluster separation.
* **[[Explained Variance Ratio]] & [[Reconstruction Error]]:** Evaluate information retention in [[Dimensionality Reduction]] and [[Autoencoders]].
* **[[Perplexity]] & [[Log-Likelihood]]:** Assess probabilistic density models and [[Topic Modeling]] (e.g., [[Latent Dirichlet Allocation]]).

## Standard Tooling

* **Python Ecosystem:** [[Scikit-learn]] (`cluster`, `decomposition`, `manifold`, `mixture`), [[UMAP-learn]], [[HDBSCAN]], [[Gensim]] (topic modeling).
* **Deep Generative & Representation Frameworks:** [[PyTorch]], [[TensorFlow]], [[FAISS]] (vector similarity search).

## Boundaries

* **[[Unsupervised Learning]] vs. [[Supervised Learning]]:** [[Unsupervised Learning]] operates exclusively on feature inputs $X$ without ground-truth targets $Y$, making validation inherently subjective and dependent on domain interpretation rather than exact error metrics.
* **[[Unsupervised Learning]] vs. [[Self-Supervised Learning]]:** [[Self-Supervised Learning]] (e.g., [[BERT]], [[GPT]], [[SimCLR]]) uses unlabeled raw data, but automatically constructs synthetic pseudo-labels (such as masked tokens or augmented views) to train via supervised loss functions.
---
title: "Part 6 — Association Rule Mining"
tags:
  - predictive-analytics
  - association-rule-mining
  - market-basket-analysis
  - apriori-algorithm
  - unsupervised-learning
  - exam-notes
status: complete
---

# Part 6 — Association Rule Mining

---

## 26. Association Rules

### 26.1 Introduction to Association Rule Mining

[[Association Rule Mining]] is an [[Unsupervised Learning]] and [[Data Mining]] technique used to discover interesting, hidden co-occurrence relationships, frequent patterns, and dependencies among items in large **[[Transactional Databases]]**.

Unlike [[Supervised Learning]], there is no predefined [[Target Variable]]. Instead, the algorithm searches for `if-then` patterns showing which items tend to appear together.

---

### 26.2 Market Basket Analysis

[[Market Basket Analysis]] ([[MBA]]) is the most prominent real-world application of [[Association Rule Mining]]. It analyzes customer purchasing transactions ("baskets") to identify combinations of products that are frequently bought together.

**Business Objectives:**
- **[[Cross-Selling]] and [[Up-Selling]]:** Recommending complementary products (e.g., *"Customers who bought Milk and Bread also bought Butter"*).
- **[[Store Layout Optimization]]:** Placing strongly associated items near each other (or strategically far apart to increase store traversal).
- **[[Promotional Bundling]]:** Discounting one item while raising margins on its frequently co-purchased partner.

---

### 26.3 Itemsets

Let $I = \{i_1, i_2, \dots, i_m\}$ be the complete set of all distinct items in a database, and let $D = \{T_1, T_2, \dots, T_N\}$ be the **[[Transaction Database]]**, where each transaction $T_i$ is a subset of $I$ ($T_i \subseteq I$).

- **[[Itemset]]:** A collection of one or more items (e.g., $\{\text{Bread}, \text{Milk}\}$).
- **[[k-Itemset]]:** An itemset containing exactly $k$ items (e.g., $\{\text{Bread}, \text{Milk}, \text{Eggs}\}$ is a $3$-itemset).
- **[[Support Count]] ($\sigma(X)$):** The absolute number of transactions in $D$ that contain itemset $X$:

$$\sigma(X) = |\{ T_i \in D \mid X \subseteq T_i \}|$$

- **[[Frequent Itemset]]:** An itemset whose support is greater than or equal to a user-defined threshold called **[[Minimum Support]]** ($\text{min\_sup}$).

---

### 26.4 Support

[[Support]] measures the **popularity or frequency** of an itemset (or rule) across the entire transaction database. For an association rule $X \rightarrow Y$:

$$\text{Support}(X \rightarrow Y) = P(X \cup Y) = \frac{\sigma(X \cup Y)}{N} = \frac{\text{Transactions containing both } X \text{ and } Y}{\text{Total number of transactions}}$$

- **Range:** $[0, 1]$ (or $0\%$ to $100\%$).
- **Purpose:** Filters out rare, statistically insignificant combinations that occur too infrequently to be commercially useful.
- **Note:** Support is **symmetric** — $\text{Support}(X \rightarrow Y) = \text{Support}(Y \rightarrow X)$.

---

### 26.5 Confidence

[[Confidence]] measures the **reliability or conditional probability** that a transaction containing itemset $X$ also contains itemset $Y$:

$$\text{Confidence}(X \rightarrow Y) = P(Y \mid X) = \frac{\text{Support}(X \cup Y)}{\text{Support}(X)} = \frac{\sigma(X \cup Y)}{\sigma(X)}$$

- **Range:** $[0, 1]$ (or $0\%$ to $100\%$).
- **Purpose:** Evaluates the predictive strength of the implication $X \rightarrow Y$.
- **Note:** Confidence is **asymmetric** — $\text{Confidence}(X \rightarrow Y) \neq \text{Confidence}(Y \rightarrow X)$.
- **Limitation:** Confidence ignores the baseline popularity of $Y$. If $Y$ (e.g., Milk) is bought in 90% of all transactions, any rule $X \rightarrow \text{Milk}$ will have high confidence even if $X$ and Milk are completely unrelated.

---

### 26.6 Lift

[[Lift]] measures the **true strength of association** between $X$ and $Y$ by comparing the observed co-occurrence against what would be expected if $X$ and $Y$ were **[[Statistically Independent]]**:

$$\text{Lift}(X \rightarrow Y) = \frac{\text{Confidence}(X \rightarrow Y)}{\text{Support}(Y)} = \frac{\text{Support}(X \cup Y)}{\text{Support}(X) \times \text{Support}(Y)} = \frac{P(X \cup Y)}{P(X)P(Y)}$$

**Interpretation of Lift Values:**

| Lift Value | Relationship | Meaning |
| :--- | :--- | :--- |
| **$\text{Lift} > 1$** | **[[Positive Association]]** | $X$ and $Y$ occur together **more often** than expected by chance (complementary items). |
| **$\text{Lift} = 1$** | **[[Independence]]** | $X$ and $Y$ are statistically independent; knowing $X$ provides no information about $Y$. |
| **$\text{Lift} < 1$** | **[[Negative Association]]** | $X$ and $Y$ occur together **less often** than expected by chance (substitute items). |

> [!tip] Exam Distinction
> Always use **[[Lift]]** alongside [[Confidence]] to avoid misleading rules caused by high-frequency consequent items.

---

### 26.7 Association Rules

An [[Association Rule]] is an implication expression of the form:

$$X \rightarrow Y, \quad \text{where } X \subset I, \; Y \subset I, \; X \neq \emptyset, \; Y \neq \emptyset, \text{ and } X \cap Y = \emptyset$$

- **$X$ (Left-Hand Side / LHS):** Called the **[[Antecedent]]** (the `if` condition).
- **$Y$ (Right-Hand Side / RHS):** Called the **[[Consequent]]** (the `then` outcome).
- **[[Strong Association Rule]]:** A rule that satisfies **both** the user-defined **[[Minimum Support]]** ($\text{min\_sup}$) and **[[Minimum Confidence]]** ($\text{min\_conf}$) thresholds.

**Two-Step Association Rule Generation Framework:**
1. **[[Frequent Itemset Generation]]:** Find all itemsets with $\text{Support} \ge \text{min\_sup}$ (computationally expensive step).
2. **[[Rule Generation]]:** From each frequent itemset $F$, generate all non-empty proper subsets $X \subset F$ to form rules $X \rightarrow (F - X)$, retaining those with $\text{Confidence} \ge \text{min\_conf}$.

---

## 27. Apriori Algorithm

### 27.1 Introduction to Apriori Algorithm

The [[Apriori Algorithm]] (Agrawal & Srikant, 1994) is the foundational algorithm for mining **[[Frequent Itemsets]]** and generating **[[Association Rules]]** from transactional databases.

A naive brute-force search over $m$ distinct items would require evaluating $2^m - 1$ possible itemsets, which is computationally infeasible. Apriori dramatically reduces this search space using a level-wise, iterative, breadth-first search strategy guided by prior ("*a priori*") knowledge of frequent itemsets.

---

### 27.2 Working Principle of Apriori

Apriori relies on the **[[Apriori Property]]** (also called the **[[Downward Closure Property]]** or **[[Anti-Monotone Property]]** of Support):

> [!note] The Apriori Property (Exam Must-Know)
> **All non-empty subsets of a frequent itemset must also be frequent.**
>
> Conversely (the pruning corollary): **If an itemset is infrequent, then all of its supersets must also be infrequent** and can be discarded immediately without scanning the database.

Mathematically, for any two itemsets $X$ and $Y$:

$$\text{If } X \subseteq Y, \quad \text{then } \text{Support}(X) \ge \text{Support}(Y)$$

---

### 27.3 Frequent Itemset Generation

Apriori discovers frequent itemsets iteratively, one size ($k$) at a time, using two sets at each level $k$:
- **$C_k$:** Set of **[[Candidate k-Itemsets]]** (potentially frequent itemsets of size $k$).
- **$L_k$:** Set of **[[Frequent k-Itemsets]]** (itemsets in $C_k$ that satisfy $\text{Support} \ge \text{min\_sup}$).

**Iterative Process:**
1. Scan the database to count every single item ($C_1$) and filter out those below $\text{min\_sup}$ to obtain $L_1$.
2. For $k = 2, 3, \dots$:
   - Generate $C_k$ from $L_{k-1}$ using the **[[Join Step]]** and **[[Prune Step]]**.
   - Scan the database to count the support of each candidate in $C_k$.
   - Retain candidates meeting $\text{min\_sup}$ to form $L_k$.
3. **Termination:** Stop when $L_k = \emptyset$ (no new frequent itemsets can be formed).

---

### 27.4 Candidate Itemset Generation

In the **[[Join Step]]**, $C_k$ is generated by joining $L_{k-1}$ with itself ($L_{k-1} \bowtie L_{k-1}$).

Two frequent $(k-1)$-itemsets $l_1$ and $l_2$ (with items sorted lexicographically) are joined if and only if their **first $(k - 2)$ items are identical** and their last items differ:

$$l_1[1] = l_2[1] \;\land\; l_1[2] = l_2[2] \;\land\; \dots \;\land\; l_1[k-2] = l_2[k-2] \;\land\; l_1[k-1] < l_2[k-1]$$

The resulting candidate $k$-itemset is $l_1 \cup l_2$.

- *Example:* Joining $\{A, B\}$ and $\{A, C\}$ produces $\{A, B, C\}$ because their first $3 - 2 = 1$ item ($A$) matches.

---

### 27.5 Pruning

The **[[Prune Step]]** eliminates invalid candidates from $C_k$ **before** scanning the database:

1. **Apriori Subset Pruning:** For every candidate $c \in C_k$, inspect all of its $(k-1)$-subsets. If **any** $(k-1)$-subset of $c$ is **not** present in $L_{k-1}$, immediately delete $c$ from $C_k$ (by the [[Apriori Property]], $c$ cannot be frequent).
2. **Support Threshold Pruning:** After scanning the database for the surviving candidates in $C_k$, discard any candidate whose support count is less than $\text{min\_sup}$ to produce $L_k$.

---

### 27.6 Market Basket Analysis Using Apriori

**Worked Exam Problem:**
Given $N = 4$ transactions, find all frequent itemsets and strong association rules with **$\text{min\_sup} = 50\%$ (Support Count $\ge 2$)** and **$\text{min\_conf} = 70\%$**.

| Transaction ID | Items Purchased |
| :--- | :--- |
| **T1** | Bread, Milk |
| **T2** | Bread, Diapers, Beer, Eggs |
| **T3** | Milk, Diapers, Beer, Coke |
| **T4** | Bread, Milk, Diapers, Beer |

#### Step 1: Generate $C_1$ and $L_1$ ($k = 1$)
Count all single items:
- $\{\text{Bread}\}: 3$, $\{\text{Milk}\}: 3$, $\{\text{Diapers}\}: 3$, $\{\text{Beer}\}: 3$, $\{\text{Eggs}\}: 1$, $\{\text{Coke}\}: 1$

Prune items with count $< 2$ ($\text{Eggs}, \text{Coke}$):
- **$L_1$:** $\{\text{Bread}\}(3),\; \{\text{Milk}\}(3),\; \{\text{Diapers}\}(3),\; \{\text{Beer}\}(3)$

#### Step 2: Generate $C_2$ and $L_2$ ($k = 2$)
Join $L_1 \bowtie L_1$ to form all $\binom{4}{2} = 6$ pairs and count support:
- $\{\text{Bread, Milk}\}: 2$
- $\{\text{Bread, Diapers}\}: 2$
- $\{\text{Bread, Beer}\}: 2$
- $\{\text{Milk, Diapers}\}: 2$
- $\{\text{Milk, Beer}\}: 2$
- $\{\text{Diapers, Beer}\}: 3$

All 6 pairs have count $\ge 2$, so **$L_2 = C_2$**.

#### Step 3: Generate $C_3$ and $L_3$ ($k = 3$)
Join $L_2 \bowtie L_2$ and count support:
- $\{\text{Bread, Milk, Diapers}\}: 1$ (Pruned: $< 2$)
- $\{\text{Bread, Milk, Beer}\}: 1$ (Pruned: $< 2$)
- $\{\text{Bread, Diapers, Beer}\}: 2$ (Frequent)
- $\{\text{Milk, Diapers, Beer}\}: 2$ (Frequent)

- **$L_3$:** $\{\text{Bread, Diapers, Beer}\}(2),\; \{\text{Milk, Diapers, Beer}\}(2)$

#### Step 4: Generate $C_4$ ($k = 4$)
Joining $L_3$ yields $\{\text{Bread, Milk, Diapers, Beer}\}$, but its subset $\{\text{Bread, Milk, Diapers}\} \notin L_3$. Pruned immediately by the [[Apriori Property]]. Algorithm terminates ($L_4 = \emptyset$).

#### Step 5: Generate Strong Association Rules (Sample from $L_2$ and $L_3$)
1. From $\{\text{Diapers, Beer}\}$ (count $= 3$):
   - **Rule:** $\text{Diapers} \rightarrow \text{Beer}$
   - $\text{Support} = \frac{3}{4} = 0.75 \;(75\%)$
   - $\text{Confidence} = \frac{3}{3} = 1.00 \;(100\% \ge 70\%)$ $\rightarrow$ **Strong Rule**
   - $\text{Lift} = \frac{0.75}{0.75 \times 0.75} = 1.33 > 1$ (Positive Association)

2. From $\{\text{Bread, Diapers, Beer}\}$ (count $= 2$):
   - **Rule:** $\{\text{Bread, Diapers}\} \rightarrow \text{Beer}$
   - $\text{Support} = \frac{2}{4} = 0.50 \;(50\%)$
   - $\text{Confidence} = \frac{2}{2} = 1.00 \;(100\% \ge 70\%)$ $\rightarrow$ **Strong Rule**
   - $\text{Lift} = \frac{0.50}{0.50 \times 0.75} = 1.33 > 1$

---

### 27.7 Practical Applications of Apriori

- **[[Retail and E-Commerce]]:** [[Market Basket Analysis]], product placement, automated recommendation engines, and combo-offer design.
- **[[Healthcare and Pharmacology]]:** Identifying frequent symptom-disease combinations and detecting **[[Adverse Drug Interactions]]** (co-prescribed medications causing side effects).
- **[[Web Usage Mining]]:** Analyzing clickstream logs to discover pages frequently visited together for website navigation restructuring.
- **[[Telecommunications]]:** Alarm correlation in network fault management (identifying root-cause failures that trigger cascades of alerts).
- **[[Bioinformatics]]:** Discovering co-expressed gene sets associated with specific biological conditions.

> [!warning] Exam Note: Limitations of Apriori
> 1. **Multiple Database Scans:** Requires scanning the entire transaction database at every level $k$, causing high I/O overhead on massive datasets.
> 2. **Candidate Explosion:** When $\text{min\_sup}$ is low or transactions are long, $C_k$ can grow exponentially.
> 3. **Alternative:** **[[FP-Growth]]** (*Frequent Pattern Growth*) overcomes these limits by compressing the database into an [[FP-Tree]] and mining frequent itemsets in just **two database scans** without candidate generation.
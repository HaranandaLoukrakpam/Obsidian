## Q1. Illustrate the user interface of IBM SPSS Modeler with a neat diagram and identify its major components. (10 Marks)

[[IBM SPSS Modeler]] uses a visual, node-based programming interface to build data mining and predictive analytics workflows without writing code.

  

### Interface Architecture Diagram

Plaintext

```
+---------------------------------------------------------------------------------------------------+
|  [Menu Bar] File | Edit | Insert | View | Tools | SuperNode | Window | Help                       |
|  [Toolbar]  [New] [Open] [Save] | [Run] [Stop] | [Undo] [Redo] | [Cut] [Copy] [Paste]             |
+-------------------------------------------------------------------+-------------------------------+
|                                                                   |  [[Managers Pane]]            |
|                                                                   |  - [Streams]                  |
|                                                                   |  - [Outputs]                  |
|                     [[Stream Canvas]]                             |  - [Models]                   |
|                                                                   |                               |
|    (Source Node) ---> [Record Ops] ---> [Field Ops] ---> <Model>  |-------------------------------|
|         |                                                         |  [[Project Pane]]             |
|         +----------> [Graph Node] ---> [Output Node]              |  - CRISP-DM / Classes View    |
|                                                                   |  - Data & Model Files         |
|                                                                   |                               |
+-------------------------------------------------------------------+-------------------------------+
|  [[Nodes Palette]]                                                                                |
|  Tabs: [Favorites] [Sources] [Record Ops] [Field Ops] [Graphs] [Modeling] [Output] [Export]       |
|  Icons: [Var. File] [Database] [Select] [Merge] [Type] [Derive] [C5.0] [Neural Net] [Table]       |
+---------------------------------------------------------------------------------------------------+
|  [Status Bar]  Stream Status: Ready | Execution Time: 0.42s | Memory Usage                        |
+---------------------------------------------------------------------------------------------------+
```

### Major Components

1. **[[Stream Canvas]]**: The central workspace where users place, connect, and configure icons (nodes) to create a [[Data Stream]] representing the data flow from ingestion to modeling and output.
    
2. **[[Nodes Palette]]**: Located at the bottom of the window, this area organizes available processing nodes into functional tabs:
    
    - **Sources**: Bring data into the stream (e.g., CSV, Excel, Databases).
        
    - **Record Ops**: Perform row-level operations (e.g., Select, Sample, Merge, Append).
        
    - **Field Ops**: Perform column-level operations (e.g., Type, Filter, Derive, Binning).
        
    - **Graphs**: Generate visual exploratory charts (e.g., Histogram, Scatterplot).
        
    - **Modeling**: Apply machine learning and statistical algorithms (e.g., Regression, Decision Trees, Clustering).
        
    - **Output & Export**: View results on screen (e.g., Table, Analysis) or write data to external files.
        
3. **[[Managers Pane]]**: Positioned at the top right, containing three tabs to organize session artifacts:
    
    - **Streams**: Lists all open data streams.
        
    - **Outputs**: Stores generated tables, charts, and evaluation reports.
        
    - **Models**: Holds generated [[Model Nuggets]] for inspection, evaluation, or scoring new data.
        
4. **[[Project Pane]]**: Positioned at the bottom right, used to group streams, data files, outputs, and annotations into a structured project using either the [[CRISP-DM]] methodology view or a file-type Classes view.
    
5. **Menu Bar & Toolbar**: Provides quick access to stream execution controls (Run, Stop), clipboard actions, script editing, and system preferences.
    

## Q2. Discuss various data encoding techniques (Label Encoding, One-Hot Encoding, Ordinal Encoding) with examples. (10 Marks)

Machine learning algorithms require numerical inputs. [[Data Encoding]] transforms categorical variables into numerical representations while preserving relevant mathematical relationships.

  

### 1. [[Label Encoding]]

- **Concept**: Assigns a unique integer from $0$ to $K-1$ to each of the $K$ distinct categories in a feature.
    
- **Mathematical Representation**: For a categorical feature $X$ with unique sorted categories $\{c_0, c_1, \dots, c_{K-1}\}$, the mapping function is:
    
    $$f(c_i) = i, \quad i \in \{0, 1, \dots, K-1\}$$
    
- **Use Case**: Best suited for target variables ($y$) in classification tasks or tree-based models (e.g., [[Decision Trees]], [[Random Forest]]). It introduces an artificial numerical order, which can mislead distance-based or linear models.
    
- **Example**: Encoding a `City` column with categories `{Delhi, Kolkata, Mumbai}`:
    

|**Original City**|**Encoded City**|
|---|---|
|Delhi|0|
|Kolkata|1|
|Mumbai|2|

### 2. [[One-Hot Encoding]]

- **Concept**: Creates $K$ new binary columns (dummy variables), one for each unique category. Each observation gets a $1$ in the column corresponding to its category and $0$ in all others.
    
- **Mathematical Representation**: Maps a category $c_i$ to a binary vector $\mathbf{v} \in \{0, 1\}^K$:
    
    $$\mathbf{v}_j = \begin{cases} 1 & \text{if } j = i \\ 0 & \text{if } j \neq i \end{cases}$$
    
    _(To avoid the [[Dummy Variable Trap]]—perfect multicollinearity in linear models—one column is often dropped, resulting in $K-1$ binary columns)._
    
- **Use Case**: Ideal for [[Nominal Data]] (categories without intrinsic order) when using linear models, [[Support Vector Machines]], or [[Neural Networks]].
    
- **Example**: Encoding a `Color` column with categories `{Red, Green, Blue}`:
    

|**Original Color**|**Color_Red**|**Color_Green**|**Color_Blue**|
|---|---|---|---|
|Red|1|0|0|
|Green|0|1|0|
|Blue|0|0|1|

### 3. [[Ordinal Encoding]]

- **Concept**: Maps categories to integers based on an explicit, domain-defined rank or hierarchy, preserving the natural order between values.
    
- **Mathematical Representation**: Given an ordered set of categories $c_1 \prec c_2 \prec \dots \prec c_K$, the mapping enforces monotonicity:
    
    $$f(c_1) < f(c_2) < \dots < f(c_K)$$
    
- **Use Case**: Used exclusively for [[Ordinal Data]] where relative ranking carries predictive meaning (e.g., education levels, satisfaction ratings).
    
- **Example**: Encoding an `Education_Level` column with an explicit hierarchy (`High School` < `Bachelor` < `Master` < `PhD`):
    

|**Original Education_Level**|**Encoded Education_Level**|
|---|---|
|High School|1|
|Bachelor|2|
|Master|3|
|PhD|4|

## Q3. Explain the concept of Machine Learning, its major types, and their real-world applications with suitable examples. (10 Marks)

### Concept of [[Machine Learning]]

[[Machine Learning]] (ML) is a subfield of [[Artificial Intelligence]] that enables computer systems to learn patterns from historical data and improve performance on a specific task without being explicitly programmed with hard-coded rules.

  

Formally, a machine learning model learns a mapping function $f$ that approximates the relationship between input features $\mathbf{X}$ and an output $Y$ by minimizing a [[Loss Function]] $L(Y, \hat{Y})$ over a training dataset:

  

$$\hat{Y} = f(\mathbf{X}; \theta)$$

where $\theta$ represents the learned internal parameters of the model.

### Major Types of Machine Learning

#### 1. [[Supervised Learning]]

- **Mechanism**: The algorithm trains on a **labeled dataset**, where every input vector $\mathbf{x}_i$ is paired with a known ground-truth target $y_i$. The model learns to predict $y$ for unseen inputs.
    
- **Sub-types**:
    
    - **[[Classification]]**: Predicts discrete class labels (e.g., $y \in \{0, 1\}$).
        
    - **[[Regression]]**: Predicts continuous numerical values (e.g., $y \in \mathbb{R}$).
        
- **Real-World Applications**:
    
    - **Spam Detection (Classification)**: Email providers classify incoming messages as `Spam` or `Not Spam` using text features and sender metadata.
        
    - **House Price Prediction (Regression)**: Real estate platforms estimate property market value based on square footage, location, and number of rooms.
        

#### 2. [[Unsupervised Learning]]

- **Mechanism**: The algorithm trains on an **unlabeled dataset** containing only input features $\mathbf{X}$ without predefined target outputs. It discovers hidden structures, groupings, or compressed representations within the data.
    
- **Sub-types**:
    
    - **[[Clustering]]**: Groups similar data points together based on distance metrics (e.g., [[K-Means Clustering]]).
        
    - **[[Dimensionality Reduction]]**: Compresses high-dimensional data while retaining variance (e.g., [[Principal Component Analysis]]).
        
    - **[[Association Rule Mining]]**: Discovers co-occurrence relationships between variables.
        
- **Real-World Applications**:
    
    - **Customer Segmentation (Clustering)**: E-commerce companies group shoppers by purchasing behavior and demographics to tailor marketing campaigns.
        
    - **Market Basket Analysis (Association)**: Retail supermarkets identify items frequently bought together (e.g., bread and butter) to optimize store layouts and cross-selling.
        

#### 3. [[Reinforcement Learning]]

- **Mechanism**: An autonomous [[Agent]] interacts with a dynamic [[Environment]] by taking actions $a_t$ in state $s_t$. After each action, the agent receives a numerical [[Reward]] $r_t$ (positive or negative) and transitions to a new state $s_{t+1}$. The goal is to learn an optimal [[Policy]] $\pi(s)$ that maximizes cumulative discounted reward over time:
    
    $$G_t = \sum_{k=0}^{\infty} \gamma^k r_{t+k+1}, \quad 0 \le \gamma < 1$$
    
- **Real-World Applications**:
    
    - **Autonomous Vehicles**: Self-driving systems learn optimal steering, braking, and lane-changing policies through simulated environments that reward safe navigation and penalize collisions.
        
    - **Robotics & Industrial Automation**: Robotic arms learn dexterous grasping and assembly tasks through trial-and-error feedback loops.
## Q4. Compute the Z-score method and IQR method for detecting outliers with examples. (10 Marks)

[[Outlier Detection]] identifies data points that deviate significantly from the majority of observations in a dataset, which can otherwise skew statistical measures and degrade model accuracy.

  

### 1. [[Z-Score Method]]

- **Concept**: Measures how many standard deviations a data point $x$ is away from the sample mean $\mu$. It assumes the underlying data follows an approximate [[Normal Distribution]].
    
- **Mathematical Formula**:
    
    $$Z = \frac{x - \mu}{\sigma}$$
    
    where $\mu = \frac{1}{n}\sum_{i=1}^{n} x_i$ is the mean and $\sigma = \sqrt{\frac{1}{n}\sum_{i=1}^{n} (x_i - \mu)^2}$ is the standard deviation.
    
- **Decision Rule**: A data point is flagged as an outlier if $\vert{}Z\vert{} > 3$ (representing values outside $99.7\%$ of a normal distribution under the [[Empirical Rule]]). For smaller datasets, a threshold of $\vert{}Z\vert{} > 2.5$ is sometimes applied.
    
- **Worked Example**: Consider the dataset $X = \{10, 12, 12, 13, 12, 11, 14, 13, 15, 102\}$ ($n = 10$).
    
    1. **Compute Mean ($\mu$)**:
        
        $$\mu = \frac{10 + 12 + 12 + 13 + 12 + 11 + 14 + 13 + 15 + 102}{10} = \frac{214}{10} = 21.4$$
        
    2. **Compute Standard Deviation ($\sigma$)**:
        
        $$\sigma = \sqrt{\frac{(10-21.4)^2 + \dots + (102-21.4)^2}{10}} = \sqrt{\frac{7232.4}{10}} \approx 26.89$$
        
    3. **Compute Z-score for $x = 102$**:
        
        $$Z = \frac{102 - 21.4}{26.89} = \frac{80.6}{26.89} \approx 2.997 \approx 3.0$$
        
    
    - **Conclusion**: With $\vert{}Z\vert{} \approx 3.0$ (or using a $2.5$ threshold), $102$ is identified as an extreme high-end outlier. _(Note: Because extreme values inflate both $\mu$ and $\sigma$, Z-score suffers from masking on small samples)._
        

### 2. [[Interquartile Range]] (IQR) Method

- **Concept**: A non-parametric method based on quartiles that measures statistical dispersion in the middle $50\%$ of the data. It is robust against skewed distributions and extreme values.
    
- **Mathematical Formula**:
    
    $$\text{IQR} = Q_3 - Q_1$$
    
    where $Q_1$ is the $25\text{th}$ percentile (lower quartile) and $Q_3$ is the $75\text{th}$ percentile (upper quartile).
    
- **Decision Rule ([[Tukey's Fences]])**: Any observation falling outside the lower and upper bounds is flagged as an outlier:
    
    $$\text{Lower Bound} = Q_1 - 1.5 \times \text{IQR}$$
    
    $$\text{Upper Bound} = Q_3 + 1.5 \times \text{IQR}$$
    
- **Worked Example**: Using the sorted dataset $X = \{10, 11, 12, 12, 12, 13, 13, 14, 15, 102\}$ ($n = 10$):
    
    1. **Find Quartiles**:
        
        - Lower half: $\{10, 11, 12, 12, 12\} \implies Q_1 = 12$
            
        - Upper half: $\{13, 13, 14, 15, 102\} \implies Q_3 = 14$
            
    2. **Compute IQR**:
        
        $$\text{IQR} = 14 - 12 = 2$$
        
    3. **Compute Outlier Fences**:
        
        $$\text{Lower Bound} = 12 - (1.5 \times 2) = 9$$
        
        $$\text{Upper Bound} = 14 + (1.5 \times 2) = 17$$
        
    
    - **Conclusion**: Valid observations must lie within $[9, 17]$. Since $102 > 17$, $102$ is decisively detected as an outlier without distorting the quartile boundaries.
        

## Q5. Develop a flowchart or Python program to implement the K-Nearest Neighbors (KNN) algorithm, demonstrating its working procedure with a suitable example. (10 Marks)

### Concept & Mathematical Formulation

[[K-Nearest Neighbors]] (KNN) is a non-parametric, instance-based ([[Lazy Learning]]) algorithm used for classification and regression. Given a query point $\mathbf{q}$, it computes the [[Euclidean Distance]] to all training points $\mathbf{x}_i$:

  

$$d(\mathbf{q}, \mathbf{x}_i) = \sqrt{\sum_{j=1}^{m} (q_j - x_{ij})^2}$$

It selects the $K$ training instances with the smallest distances and assigns the majority class label among those $K$ neighbors.

  

### Python Implementation (Without External Libraries)

Python

```
import math
from collections import Counter

def euclidean_distance(p1, p2):
    total = 0.0
    for a, b in zip(p1, p2):
        total += (a - b) ** 2
    return math.sqrt(total)

def knn_predict(train_data, query_point, k):
    distances = []
    for features, label in train_data:
        dist = euclidean_distance(features, query_point)
        distances.append((dist, label))
    
    distances.sort(key=lambda item: item[0])
    k_nearest = distances[:k]
    
    labels = [label for _, label in k_nearest]
    most_common = Counter(labels).most_common(1)
    return most_common[0][0], k_nearest

dataset = [
    ([2.0, 4.0], "Fail"),
    ([3.0, 5.0], "Fail"),
    ([4.0, 4.5], "Fail"),
    ([6.0, 7.0], "Pass"),
    ([7.0, 8.0], "Pass"),
    ([8.0, 6.5], "Pass")
]

student_query = [5.5, 6.0]
k_value = 3

prediction, neighbors = knn_predict(dataset, student_query, k_value)

print("Query Point:", student_query)
print("K Nearest Neighbors (Distance, Label):", neighbors)
print("Predicted Class:", prediction)
```

### Step-by-Step Working Procedure (Example)

Suppose we predict whether a student **Pass** or **Fail** based on `[Study_Hours, Attendance_Score]` using $K = 3$ for a new student $\mathbf{q} = [5.5, 6.0]$:

  

1. **Distance Calculation**:
    
    - $d(\mathbf{q}, [2.0, 4.0]) = \sqrt{(5.5-2.0)^2 + (6.0-4.0)^2} = \sqrt{12.25 + 4} \approx 4.03$ (`Fail`)
        
    - $d(\mathbf{q}, [3.0, 5.0]) = \sqrt{(5.5-3.0)^2 + (6.0-5.0)^2} = \sqrt{6.25 + 1} \approx 2.69$ (`Fail`)
        
    - $d(\mathbf{q}, [4.0, 4.5]) = \sqrt{(5.5-4.0)^2 + (6.0-4.5)^2} = \sqrt{2.25 + 2.25} \approx 2.12$ (`Fail`)
        
    - $d(\mathbf{q}, [6.0, 7.0]) = \sqrt{(5.5-6.0)^2 + (6.0-7.0)^2} = \sqrt{0.25 + 1} \approx 1.12$ (`Pass`)
        
    - $d(\mathbf{q}, [7.0, 8.0]) = \sqrt{(5.5-7.0)^2 + (6.0-8.0)^2} = \sqrt{2.25 + 4} = 2.50$ (`Pass`)
        
    - $d(\mathbf{q}, [8.0, 6.5]) = \sqrt{(5.5-8.0)^2 + (6.0-6.5)^2} = \sqrt{6.25 + 0.25} \approx 2.55$ (`Pass`)
        
2. **Sorting & Neighbor Selection ($K=3$)**: The $3$ closest neighbors are:
    
    - $[6.0, 7.0]$ (`Pass`, distance $= 1.12$)
        
    - $[4.0, 4.5]$ (`Fail`, distance $= 2.12$)
        
    - $[7.0, 8.0]$ (`Pass`, distance $= 2.50$)
        
3. **Majority Voting**: Out of the $3$ neighbors, $2$ belong to `Pass` and $1$ belongs to `Fail`. Therefore, the model classifies $\mathbf{q} = [5.5, 6.0]$ as **Pass**.
    

## Q6. Discuss different clustering techniques, including K-Means and DBSCAN. Compare their advantages and disadvantages. (10 Marks)

[[Clustering]] is an unsupervised machine learning task that partitions unlabeled observations into groups (clusters) such that intra-cluster similarity is maximized and inter-cluster similarity is minimized.

  

### Major Clustering Techniques

1. **[[Partitioning Clustering]] — [[K-Means Clustering]]**:
    
    - **Mechanism**: Divides $n$ observations into $K$ disjoint spherical clusters by iteratively assigning points to the nearest cluster centroid and recalculating centroid coordinates until convergence.
        
    - **Objective Function**: Minimizes the [[Within-Cluster Sum of Squares]] (WCSS):
        
        $$J = \sum_{j=1}^{K} \sum_{\mathbf{x}_i \in C_j} \Vert{}\mathbf{x}_i - \boldsymbol{\mu}_j\Vert{}^2$$
        
2. **[[Density-Based Clustering]] — [[DBSCAN]]** _(Density-Based Spatial Clustering of Applications with Noise)_:
    
    - **Mechanism**: Groups together closely packed points based on two hyperparameters: neighborhood radius $\epsilon$ (`eps`) and minimum points `MinPts`. Points are categorized into **Core Points** (at least `MinPts` within $\epsilon$), **Border Points** (within $\epsilon$ of a core point), and **Noise Points** (outliers not reachable from any core point).
        
3. **[[Hierarchical Clustering]]**:
    
    - **Mechanism**: Builds a tree-like hierarchy of clusters ([[Dendrogram]]) either bottom-up ([[Agglomerative Clustering]], merging closest pairs) or top-down (Divisive), requiring no pre-specified $K$.
        

### Comparison: K-Means vs. DBSCAN

|**Parameter**|**[[K-Means Clustering]]**|**[[DBSCAN]]**|
|---|---|---|
|**Cluster Shape**|Assumes convex, spherical clusters of similar size.|Discovers arbitrary, non-linear shapes (e.g., rings, crescents).|
|**Input Parameters**|Requires pre-specifying the number of clusters $K$.|Automatically determines cluster count; requires $\epsilon$ and `MinPts`.|
|**Outlier Handling**|Sensitive to outliers; forces every point into a cluster, distorting centroids.|Naturally isolates outliers as explicit **Noise** points.|
|**Time Complexity**|Fast and scalable: $O(n \cdot K \cdot t \cdot d)$ where $t$ is iterations.|Moderate: $O(n \log n)$ with spatial indexing, up to $O(n^2)$ otherwise.|
|**Varying Densities**|Handles varying cluster densities reasonably well if well-separated.|Struggles when clusters have vastly different densities due to fixed $\epsilon$.|

### Advantages and Disadvantages

- **K-Means**:
    
    - **Advantages**: Computationally efficient on large datasets; simple mathematical formulation; guaranteed convergence.
        
    - **Disadvantages**: Fails on non-spherical geometries; sensitive to random centroid initialization; requires manual tuning of $K$ (e.g., via the [[Elbow Method]]).
        
- **DBSCAN**:
    
    - **Advantages**: Robust against noise and outliers; captures complex spatial topologies; does not require knowing the number of clusters beforehand.
        
    - **Disadvantages**: Performance degrades in high-dimensional spaces ([[Curse of Dimensionality]]); sensitive to selecting appropriate $\epsilon$ and `MinPts`.
        

## Q7. Display the three concepts of the unit of analysis: Distinct, Aggregate, and SetToFlag and Provide examples of scenarios where each would be applicable in a data analysis or modeling context. (10 Marks)

In data preparation and visual data mining tools such as [[IBM SPSS Modeler]], defining the [[Unit of Analysis]] ensures that transactional or event-level rows are transformed to match the entity grain required by a predictive model (e.g., one row per customer rather than one row per purchase).

### 1. [[Distinct]]

- **Concept**: Deduplicates records based on one or more key fields so that only a single representative record (typically the first or last occurrence) is retained per unique entity.
    
- **Data Transformation**: Collapses multiple rows sharing the same identifier into one unique row without performing mathematical summarization across rows.
    
- **Applicable Scenario**:
    
    - **Customer Master Table Creation**: A telecom log records thousands of daily call events per subscriber (`Subscriber_ID`). Before joining demographic attributes (`Age`, `Plan_Type`), applying a **Distinct** operation on `Subscriber_ID` ensures each customer appears exactly once, preventing duplicate records and Cartesian explosion during table merges.
        

### 2. [[Aggregate]]

- **Concept**: Groups records by a specified key field (e.g., `Customer_ID`) and computes summary statistics—such as `SUM`, `MEAN`, `MIN`, `MAX`, `COUNT`, or `STANDARD DEVIATION`—across the grouped rows.
    
- **Data Transformation**: Compresses many transactional rows per entity into a single summary row containing newly engineered behavioral features.
    
- **Applicable Scenario**:
    
    - **Credit Card Churn & Fraud Modeling**: A bank stores raw transaction logs where each row represents a single card swipe. To train a [[Churn Prediction]] model at the account level, data analysts **Aggregate** transactions by `Account_ID` to generate features like `Total_Monthly_Spend` (`SUM`), `Average_Transaction_Value` (`MEAN`), and `Transaction_Frequency` (`COUNT`).
        

### 3. [[SetToFlag]]

- **Concept**: Pivots categorical values within a field into multiple binary flag columns (`1`/`0` or `True`/`False`), one for each distinct category, and optionally aggregates them at the entity level.
    
- **Data Transformation**: Converts long-format categorical event records into wide-format binary indicator features (analogous to [[One-Hot Encoding]] combined with entity-level grouping).
    
- **Applicable Scenario**:
    
    - **Retail Cross-Selling & Recommender Systems**: A point-of-sale dataset logs individual product categories purchased by shoppers (`Category` = `Electronics`, `Groceries`, `Apparel`). Applying **SetToFlag** on `Category` grouped by `Customer_ID` produces binary flags (`Purchased_Electronics = 1`, `Purchased_Apparel = 0`), enabling classification models to predict which product category a customer is likely to buy next.
        

### Summary Comparison

| **Operation**     | **Grain Change** | **Primary Function**           | **Key Output**                              |
| ----------------- | ---------------- | ------------------------------ | ------------------------------------------- |
| **[[Distinct]]**  | Many-to-One      | Deduplication by key           | Unique entity records                       |
| **[[Aggregate]]** | Many-to-One      | Statistical summarization      | Continuous metrics (`SUM`, `MEAN`, `COUNT`) |
| **[[SetToFlag]]** | Long-to-Wide     | Categorical indicator pivoting | Binary flags (`1` or `0`) per category      |
## Q1. Explain the different types of Business Analytics with suitable examples. (5 Marks)

[[Business Analytics]] refers to the iterative, methodical exploration of an organization's data using statistical analysis and predictive modeling to drive data-informed decision-making. It is categorized into four progressive stages:

  

1. **[[Descriptive Analytics]] (What happened?)**:
    
    - **Concept**: Summarizes historical data to identify patterns, trends, and anomalies using data aggregation and visualization.
        
    - **Example**: Monthly sales dashboards, website traffic reports, and year-over-year revenue summaries.
        
2. **[[Diagnostic Analytics]] (Why did it happen?)**:
    
    - **Concept**: Examines historical data deeper through drill-down, data discovery, and correlation analysis to uncover root causes of past outcomes.
        
    - **Example**: Investigating why Q3 customer churn spiked in a specific region by correlating cancellation logs with recent service outages or pricing changes.
        
3. **[[Predictive Analytics]] (What is likely to happen?)**:
    
    - **Concept**: Uses statistical models and [[Machine Learning]] algorithms on historical data to forecast future probabilities and trends.
        
    - **Example**: Credit scoring models predicting loan default risk, or retail demand forecasting ahead of festive seasons.
        
4. **[[Prescriptive Analytics]] (What should be done?)**:
    
    - **Concept**: Combines predictive insights with optimization and simulation algorithms to recommend the best course of action under given constraints.
        
    - **Example**: Dynamic airline ticket pricing engines adjusting seat fares in real time, or supply chain route optimization to minimize fuel costs.
        

## Q2. Discuss the CRISP-DM methodology for data mining. Outline its phases and briefly explain the significance of each phase in the context of a data mining project. (5 Marks)

[[CRISP-DM]] (_Cross-Industry Standard Process for Data Mining_) is a widely adopted, vendor-neutral, iterative framework that structures the lifecycle of a data mining project into six interdependent phases:

  

Plaintext

```
+-----------------------+       +-----------------------+
| 1. Business           | <---> | 2. Data               |
|    Understanding      |       |    Understanding      |
+-----------------------+       +-----------------------+
            ^                               |
            |                               v
+-----------------------+       +-----------------------+
| 6. Deployment         |       | 3. Data               |
|                       |       |    Preparation        |
+-----------------------+       +-----------------------+
            ^                               |
            |                               v
+-----------------------+       +-----------------------+
| 5. Evaluation         | <---> | 4. Modeling           |
|                       |       |                       |
+-----------------------+       +-----------------------+
```

1. **[[Business Understanding]]**:
    
    - **Significance**: Defines project objectives, success criteria, and business constraints from an organizational perspective, translating them into a formal data mining problem statement.
        
2. **[[Data Understanding]]**:
    
    - **Significance**: Involves initial data collection, [[Exploratory Data Analysis]] (EDA), and data quality verification to uncover early insights, missing values, and anomalies.
        
3. **[[Data Preparation]]**:
    
    - **Significance**: Transforms raw data into the final modeling dataset through cleaning, imputation, feature engineering, normalization, and encoding. This phase typically consumes $60\%\text{–}80\%$ of project effort.
        
4. **[[Modeling]]**:
    
    - **Significance**: Selects and applies appropriate statistical or machine learning algorithms (e.g., [[Decision Trees]], [[Logistic Regression]]), tuning hyperparameters to optimize predictive performance.
        
5. **[[Evaluation]]**:
    
    - **Significance**: Assesses model performance against technical metrics and original business objectives to ensure there are no overlooked business issues before production rollout.
        
6. **[[Deployment]]**:
    
    - **Significance**: Integrates the validated model into operational workflows (e.g., via APIs, batch scoring pipelines, or dashboards) along with ongoing monitoring and maintenance plans.
        

## Q3. Analyze the different types of Predictive Analytics techniques and explain their applications with suitable real-world examples. (5 Marks)

[[Predictive Analytics]] leverages historical patterns to estimate unknown future outcomes. Its core modeling techniques include:

  

1. **[[Regression Analysis]]**:
    
    - **Concept**: Models the mathematical relationship between independent predictor variables ($X$) and a continuous dependent variable ($Y$).
        
    - **Real-World Example**: Estimating real estate property prices or forecasting quarterly electricity demand based on weather and historical usage.
        
2. **[[Classification]] Techniques**:
    
    - **Concept**: Categorizes observations into predefined discrete classes using algorithms such as [[Decision Trees]], [[Random Forest]], [[Support Vector Machines]], and [[Logistic Regression]].
        
    - **Real-World Example**: Banking fraud detection systems classifying credit card transactions as `Legitimate` or `Fraudulent` in real time.
        
3. **[[Time Series Forecasting]]**:
    
    - **Concept**: Analyzes time-ordered data points to capture trend, seasonality, and cyclical components using models like [[ARIMA]] or exponential smoothing.
        
    - **Real-World Example**: Retail inventory management systems forecasting daily product stock requirements across warehouse locations.
        
4. **[[Neural Networks]] & [[Deep Learning]]**:
    
    - **Concept**: Multi-layered computational architectures capable of capturing complex, non-linear interactions in structured and unstructured data.
        
    - **Real-World Example**: Predictive maintenance in manufacturing, where sensor streams from industrial turbines predict mechanical failure before breakdown occurs.
        

## Q4. Describe difference between Linear Regression and Logistic Regression and Explain their working principles, assumptions, and applications. (5 Marks)

### Working Principles

- **[[Linear Regression]]**: Predicts a continuous numerical output $y$ as a weighted linear combination of input features $\mathbf{x}$, fitted using [[Ordinary Least Squares]] (OLS) to minimize residual sum of squares:
    
    $$\hat{y} = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_n x_n$$
    
- **[[Logistic Regression]]**: Predicts the probability $P(y=1\vert{}\mathbf{x}) \in [0, 1]$ for binary classification by passing a linear combination through the [[Sigmoid Function]], optimized via [[Maximum Likelihood Estimation]] (MLE):
    
    $$P(y=1\vert{}\mathbf{x}) = \frac{1}{1 + e^{-(\beta_0 + \beta_1 x_1 + \dots + \beta_n x_n)}}$$
    

### Key Differences

|**Feature**|**[[Linear Regression]]**|**[[Logistic Regression]]**|
|---|---|---|
|**Task Type**|Supervised [[Regression]]|Supervised [[Classification]]|
|**Target Variable ($y$)**|Continuous numerical values ($-\infty$ to $+\infty$)|Discrete categorical classes (e.g., $0$ or $1$)|
|**Curve / Decision Function**|Straight hyperplane|S-shaped [[Sigmoid Function]] curve|
|**Loss / Estimation Method**|[[Mean Squared Error]] (MSE) / OLS|[[Log-Loss]] (Binary Cross-Entropy) / MLE|

### Core Assumptions

- **Linear Regression**: Assumes a linear relationship between features and target, [[Homoscedasticity]] (constant error variance), independence of errors, no multicollinearity, and normally distributed residuals.
    
- **Logistic Regression**: Does **not** require normally distributed residuals or homoscedasticity; assumes linearity between independent variables and the **log-odds** ($\ln\frac{p}{1-p}$), independence of observations, and minimal multicollinearity.
    

### Applications

- **Linear Regression**: Salary estimation based on years of experience, crop yield prediction from rainfall, and sales revenue forecasting.
    
- **Logistic Regression**: Medical disease diagnosis (`Positive`/`Negative`), customer churn prediction (`Churn`/`Retain`), and email spam filtering.
    

## Q5. Discuss the importance of Model Evaluation Metrics (Accuracy, Precision, Recall, F1-Score) in classification. (5 Marks)

Evaluating a [[Classification]] model requires examining how its predictions align with actual ground-truth labels via a [[Confusion Matrix]], which defines:

- **True Positives ($TP$)**: Correctly predicted positive cases.
    
- **True Negatives ($TN$)**: Correctly predicted negative cases.
    
- **False Positives ($FP$)**: Negative cases incorrectly predicted as positive (Type I Error).
    
- **False Negatives ($FN$)**: Positive cases incorrectly predicted as negative (Type II Error).
    

### Core Evaluation Metrics

1. **[[Accuracy]]**:
    
    - **Formula**:
        
        $$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$
        
    - **Importance**: Measures overall correctness across all classes. It is reliable only when classes are balanced; on imbalanced datasets (e.g., $99\%$ non-fraud, $1\%$ fraud), a naive model predicting all negatives achieves $99\%$ accuracy while failing completely on the minority class.
        
2. **[[Precision]]**:
    
    - **Formula**:
        
        $$\text{Precision} = \frac{TP}{TP + FP}$$
        
    - **Importance**: Measures the reliability of positive predictions. Crucial when **False Positives are costly**—for example, in spam filtering, where flagging an important legitimate email as spam causes user disruption.
        
3. **[[Recall]] (Sensitivity)**:
    
    - **Formula**:
        
        $$\text{Recall} = \frac{TP}{TP + FN}$$
        
    - **Importance**: Measures the model's ability to capture all actual positive cases. Crucial when **False Negatives are dangerous**—for example, in cancer screening or fraud detection, where missing a true positive case carries severe consequences.
        
4. **[[F1-Score]]**:
    
    - **Formula**:
        
        $$\text{F1-Score} = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$
        
    - **Importance**: Computes the [[Harmonic Mean]] of Precision and Recall, penalizing extreme imbalances between the two. It serves as the primary single-number benchmark for evaluating classifiers on **imbalanced datasets**.
## Q6. Conclude the working procedure of K-Means Clustering and explain all steps in detail. (5 Marks)

[[K-Means Clustering]] is an unsupervised [[Partitioning Clustering]] algorithm that groups $n$ unlabeled observations into $K$ disjoint clusters by minimizing intra-cluster variance, known as the [[Within-Cluster Sum of Squares]] (WCSS):

  

$$J = \sum_{j=1}^{K} \sum_{\mathbf{x}_i \in C_j} \Vert{}\mathbf{x}_i - \boldsymbol{\mu}_j\Vert{}^2$$

### Step-by-Step Working Procedure

1. **Select the Number of Clusters ($K$)**:
    
    - Specify the target number of clusters $K$ beforehand (commonly determined using domain knowledge or the [[Elbow Method]]).
        
2. **Initialize Cluster Centroids**:
    
    - Randomly select $K$ data points from the dataset (or use smart initialization such as [[K-Means++]]) to serve as initial cluster centroids $\boldsymbol{\mu}_1, \boldsymbol{\mu}_2, \dots, \boldsymbol{\mu}_K$.
        
3. **Cluster Assignment Step**:
    
    - Compute the [[Euclidean Distance]] between each data point $\mathbf{x}_i$ and every centroid $\boldsymbol{\mu}_j$, assigning $\mathbf{x}_i$ to the nearest cluster $C_j$:
        
        $$C_j = \left\{ \mathbf{x}_i : \Vert{}\mathbf{x}_i - \boldsymbol{\mu}_j\Vert{}^2 \le \Vert{}\mathbf{x}_i - \boldsymbol{\mu}_l\Vert{}^2 \quad \forall l, 1 \le l \le K \right\}$$
        
4. **Centroid Update Step**:
    
    - Recalculate each centroid $\boldsymbol{\mu}_j$ as the arithmetic mean of all observations currently assigned to cluster $C_j$:
        
        $$\boldsymbol{\mu}_j = \frac{1}{\vert{}C_j\vert{}} \sum_{\mathbf{x}_i \in C_j} \mathbf{x}_i$$
        
5. **Convergence Check**:
    
    - Repeat Steps 3 and 4 iteratively until cluster assignments no longer change, centroid coordinates stabilize ($\Vert{}\boldsymbol{\mu}_j^{(t)} - \boldsymbol{\mu}_j^{(t-1)}\Vert{} < \epsilon$), or a maximum iteration limit is reached.
        

## Q7. Explain different techniques for handling imbalanced datasets with suitable examples. (5 Marks)

An [[Imbalanced Dataset]] occurs when target class distributions are heavily skewed (e.g., $98\%$ majority class vs. $2\%$ minority class), causing standard classifiers to exhibit bias toward the majority class.

  

### Key Handling Techniques

1. **Data-Level Resampling Techniques**:
    
    - **[[Random Undersampling]]**: Randomly removes instances from the majority class to balance class proportions.
        
        - _Example_: In a dataset of $100,000$ legitimate transactions and $1,000$ fraudulent ones, undersampling selects $1,000$ legitimate records to match the fraud count. _(Trade-off: Risks discarding useful majority patterns)._
            
    - **[[Random Oversampling]]**: Duplicates existing minority class instances to match the majority count. _(Trade-off: Can cause [[Overfitting]] due to exact repetition)._
        
    - **[[SMOTE]] (_Synthetic Minority Over-sampling Technique_)**: Generates new synthetic minority examples by interpolating along line segments connecting a minority sample $\mathbf{x}_i$ and its $k$ nearest minority neighbors $\mathbf{x}_{zi}$:
        
        $$\mathbf{x}_{\text{new}} = \mathbf{x}_i + \lambda (\mathbf{x}_{zi} - \mathbf{x}_i), \quad \lambda \in [0, 1]$$
        
        - _Example_: Creating realistic synthetic positive profiles in rare disease diagnosis without simple duplication.
            
2. **Algorithm-Level Techniques ([[Cost-Sensitive Learning]])**:
    
    - Assigns higher misclassification penalties (class weights) to the minority class in the [[Loss Function]], forcing the algorithm to prioritize minority recall.
        
    - _Example_: Setting `class_weight='balanced'` in [[Logistic Regression]] or [[Support Vector Machines]] during cancer screening so a False Negative incurs a much higher penalty than a False Positive.
        
3. **Ensemble Methods & Threshold Tuning**:
    
    - Uses specialized ensemble algorithms like [[Balanced Random Forest]] or adjusts the classification probability threshold (e.g., lowering cutoff from $0.50$ to $0.20$) to capture more minority positives.
        

## Q8. Compose the working procedure of the Apriori algorithm for identifying frequent itemsets and generating association rules using a suitable market basket example. (5 Marks)

The [[Apriori Algorithm]] discovers frequent itemsets and generates [[Association Rules]] in transactional databases using the **Apriori Principle**: _every non-empty subset of a frequent itemset must also be frequent_ (anti-monotonicity of support).

  

### Key Metrics

- **[[Support]]**: Frequency of itemset $X$ across $N$ total transactions:
    
    $$\text{Support}(X) = \frac{\text{Count}(X)}{N}$$
    
- **[[Confidence]]**: Conditional probability that $Y$ is purchased given $X$ is purchased:
    
    $$\text{Confidence}(X \rightarrow Y) = \frac{\text{Support}(X \cup Y)}{\text{Support}(X)}$$
    
- **[[Lift]]**: Strength of association beyond random chance ($\text{Lift} > 1$ indicates positive correlation):
    
    $$\text{Lift}(X \rightarrow Y) = \frac{\text{Confidence}(X \rightarrow Y)}{\text{Support}(Y)}$$
    

### Worked Market Basket Example

Consider $N = 4$ retail transactions with **Minimum Support** $= 50\%$ ($\text{Count} \ge 2$) and **Minimum Confidence** $= 75\%$:

  

|**Transaction ID**|**Items Purchased**|
|---|---|
|T1|`{Bread, Milk}`|
|T2|`{Bread, Diaper, Beer, Eggs}`|
|T3|`{Milk, Diaper, Beer, Cola}`|
|T4|`{Bread, Milk, Diaper, Beer}`|

1. **Step 1 — Generate 1-Itemsets ($C_1 \rightarrow L_1$)**:
    
    - Counts: `Bread` ($3$), `Milk` ($3$), `Diaper` ($3$), `Beer` ($3$), `Eggs` ($1$), `Cola` ($1$).
        
    - **Pruning**: Drop `Eggs` and `Cola` ($\text{Count} < 2$).
        
    - Frequent 1-Itemsets ($L_1$): `{Bread}`, `{Milk}`, `{Diaper}`, `{Beer}`.
        
2. **Step 2 — Generate 2-Itemsets ($C_2 \rightarrow L_2$)**:
    
    - Candidate pairs and counts: `{Bread, Milk}` ($2$), `{Bread, Diaper}` ($2$), `{Bread, Beer}` ($2$), `{Milk, Diaper}` ($2$), `{Milk, Beer}` ($2$), `{Diaper, Beer}` ($3$).
        
    - All pairs meet $\text{Count} \ge 2$, forming $L_2$.
        
3. **Step 3 — Generate 3-Itemsets ($C_3 \rightarrow L_3$)**:
    
    - Candidate triples meeting subset pruning: `{Bread, Diaper, Beer}` ($2$) and `{Milk, Diaper, Beer}` ($2$). Both have $\text{Support} = 2/4 = 50\%$, forming $L_3$.
        
4. **Step 4 — Generate Association Rules**:
    
    - From `{Diaper, Beer}` ($\text{Count} = 3$):
        
        - Rule $\text{Diaper} \rightarrow \text{Beer}$: $\text{Confidence} = \frac{3}{3} = 100\% \ge 75\%$ (**Accepted**).
            
        - Rule $\text{Beer} \rightarrow \text{Diaper}$: $\text{Confidence} = \frac{3}{3} = 100\% \ge 75\%$ (**Accepted**).
            

## Q9. Evaluate the relationship between two fields in IBM SPSS Modeler and justify its significance in predictive modeling with a suitable example. (5 Marks)

In [[IBM SPSS Modeler]], evaluating bivariate relationships during the [[Data Understanding]] phase identifies which predictor variables carry genuine explanatory power toward a target variable.

  

### Evaluation Nodes & Methods in IBM SPSS Modeler

1. **[[Plot Node]] & [[Distribution Node]] (Visual Exploration)**:
    
    - **Continuous vs. Continuous**: Scatterplots in the **Plot Node** reveal linear trends, non-linear curves, clusters, or heteroscedasticity between two numeric fields.
        
    - **Categorical vs. Categorical**: Stacked bar charts in the **Distribution Node** display class proportions across categories using color overlays.
        
2. **[[Statistics Node]] & [[Means Node]] (Quantitative Testing)**:
    
    - **Continuous vs. Continuous**: Computes the [[Pearson Correlation Coefficient]] ($r \in [-1, 1]$):
        
        $$r = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum (x_i - \bar{x})^2 \sum (y_i - \bar{y})^2}}$$
        
    - **Categorical vs. Continuous**: The **Means Node** performs one-way [[ANOVA]] ($F$-test) to test whether group means differ significantly.
        
    - **Categorical vs. Categorical**: Cross-tabulation in the **Matrix Node** computes the [[Chi-Square Test]] ($\chi^2$) to test statistical independence.
        

### Significance in Predictive Modeling

- **[[Feature Selection]]**: Eliminates irrelevant noise variables ($r \approx 0$ or high $p$-value), reducing model complexity and preventing [[Overfitting]].
    
- **Detecting [[Multicollinearity]]**: Identifies redundant predictors that are strongly correlated with each other ($\vert{}r\vert{} > 0.85$), stabilizing coefficient estimates in [[Linear Regression]] and [[Logistic Regression]].
    
- **Guiding Feature Transformations**: Reveals non-linear relationships that require logarithmic transformations or binning prior to modeling.
    

### Suitable Example

- **Telecom Churn Prediction**: Using the **Means Node** to compare `Monthly_Charges` (continuous) against `Churn` (`Yes`/`No`), an analyst discovers churners pay an average of $\$82/\text{month}$ versus $\$54/\text{month}$ for retained customers ($p < 0.001$). Simultaneously, the **Matrix Node** shows `Contract_Type = Month-to-Month` has a high $\chi^2$ association with `Churn`. Both fields are confirmed as high-value predictors and retained for modeling.
    

## Q10. What is Data Mining? Describe the Advantages & Disadvantages of Data Mining. (5 Marks)

[[Data Mining]] is the computational process of discovering valid, novel, potentially useful, and understandable patterns, correlations, and anomalies within large datasets by combining techniques from [[Machine Learning]], statistics, and database systems. It serves as the core analytical stage within the broader [[Knowledge Discovery in Databases]] (KDD) pipeline.

### Advantages of Data Mining

1. **Informed Strategic Decision-Making**: Replaces intuition with empirical evidence, enabling organizations to uncover hidden market trends, optimize pricing, and allocate resources effectively.
    
2. **Fraud Detection & Risk Mitigation**: Identifies anomalous behavioral signatures in real time across banking, insurance, and cybersecurity systems before major financial losses occur.
    
3. **Enhanced Customer Retention & Personalization**: Enables granular [[Customer Segmentation]], churn prediction, and targeted product recommendations (e.g., [[Market Basket Analysis]]).
    
4. **Operational Efficiency & Cost Reduction**: Streamlines supply chains, forecasts inventory demand accurately, and enables predictive maintenance on industrial equipment.
    

### Disadvantages of Data Mining

1. **Privacy & Data Security Risks**: Aggregating and analyzing granular personal records creates significant ethical and legal exposure regarding user surveillance and data breaches.
    
2. **Sensitivity to Poor Data Quality**: Subject to the _Garbage In, Garbage Out_ (GIGO) principle—noisy, incomplete, or biased historical data produces flawed and discriminatory models.
    
3. **High Computational & Implementation Cost**: Requires substantial storage infrastructure, processing power, specialized software, and skilled data science personnel.
    
4. **Risk of Spurious Correlations**: Automated search across massive feature spaces can uncover statistically coincidental patterns that lack real-world causal validity and fail on unseen data.
## Q11. Analyze the concepts of internal join, outer join, partial outer join, and anti join in data merging, with suitable examples. (5 Marks)

In [[Data Merging]] (such as the **Merge Node** in [[IBM SPSS Modeler]] or relational SQL operations), join types determine how records from two tables—Table $A$ (Left) and Table $B$ (Right)—are combined based on a shared key field $K$.

  

### Comparison of Join Operations

Suppose **Table A (Customers)** has keys $\{1, 2, 3\}$ and **Table B (Orders)** has keys $\{2, 3, 4\}$:

  

1. **[[Inner Join]] (Internal Join)**:
    
    - **Concept**: Retains only records whose key values exist in **both** input tables ($A \cap B$). Unmatched records from either table are discarded.
        
    - **Example**: Merging Customers $\{1, 2, 3\}$ with Orders $\{2, 3, 4\}$ outputs records only for keys $\{2, 3\}$—customers who have placed at least one order.
        
2. **[[Full Outer Join]] (Outer Join)**:
    
    - **Concept**: Retains **all** records from both tables ($A \cup B$). Where a key matches, fields are combined; where no match exists, missing fields from the opposite table are populated with `NULL` (`$null$`).
        
    - **Example**: Merging Customers $\{1, 2, 3\}$ with Orders $\{2, 3, 4\}$ outputs keys $\{1, 2, 3, 4\}$, preserving customer $1$ (with `NULL` order details) and order $4$ (with `NULL` customer details).
        
3. **[[Partial Outer Join]] (Left / Right Outer Join)**:
    
    - **Concept**: Designated as the primary table in [[IBM SPSS Modeler]], it retains **all** records from the primary table (e.g., Left table $A$) along with matching records from the secondary table ($B$). Unmatched secondary records are dropped, while unmatched primary rows receive `NULL` for secondary fields.
        
    - **Example**: A Left Partial Outer Join with Customers as primary outputs keys $\{1, 2, 3\}$—keeping all registered customers even if customer $1$ has no orders yet.
        
4. **[[Anti-Join]]**:
    
    - **Concept**: Returns only records from one table that have **no matching key** in the other table ($A \setminus B$).
        
    - **Example**: An Anti-Join of Customers against Orders outputs only key $\{1\}$—identifying inactive customers who have never made a purchase for targeted re-engagement campaigns.
        

## Q12. Apply Label Encoding and One-Hot Encoding to convert categorical data into numerical form with suitable examples. (5 Marks)

Machine learning models require numerical tensors rather than raw text strings. [[Feature Encoding]] maps categorical variables into numeric formats suited to downstream algorithms.

  

### 1. [[Label Encoding]]

- **Application**: Assigns each unique category $c_i$ in a single column an integer $i \in \{0, 1, \dots, K-1\}$:
    
    $$f(c_i) = i$$
    
- **When to Apply**: Best for target labels ($y$) or tree-based algorithms ([[Decision Trees]], [[XGBoost]]) that split on thresholds without assuming linear distance between integers.
    
- **Worked Example**: Converting a `Department` feature with categories `{Finance, HR, IT}`:
    

|**Record ID**|**Original Department**|**Label Encoded Department**|
|---|---|---|
|1|Finance|0|
|2|HR|1|
|3|IT|2|
|4|Finance|0|

### 2. [[One-Hot Encoding]]

- **Application**: Expands a categorical variable with $K$ distinct values into $K$ binary indicator columns $\mathbf{v} \in \{0, 1\}^K$, setting $1$ for the active category and $0$ otherwise:
    
    $$\mathbf{v}_j = \begin{cases} 1 & \text{if } j = i \\ 0 & \text{if } j \neq i \end{cases}$$
    
- **When to Apply**: Essential for [[Nominal Data]] used in distance-based or linear algorithms ([[K-Nearest Neighbors]], [[Linear Regression]], [[Neural Networks]]) so the model does not infer false numerical magnitude ($2 > 1 > 0$).
    
- **Worked Example**: Converting the same `Department` column into binary columns:
    

|**Record ID**|**Original Department**|**Dept_Finance**|**Dept_HR**|**Dept_IT**|
|---|---|---|---|---|
|1|Finance|1|0|0|
|2|HR|0|1|0|
|3|IT|0|0|1|
|4|Finance|1|0|0|

## Q13. Discuss the steps involved in identifying the modeling objective in IBM SPSS Modeler. Why is it crucial to clearly define the modeling objective before initiating a data analysis or modeling project? (5 Marks)

Aligned with the [[Business Understanding]] phase of [[CRISP-DM]], defining the [[Modeling Objective]] translates a business problem into an actionable analytical structure in [[IBM SPSS Modeler]].

  

### Steps to Identify the Modeling Objective

1. **Translate Business Goals into Data Mining Goals**:
    
    - Convert high-level organizational needs (e.g., _"reduce customer attrition"_) into a specific technical problem (e.g., _"predict the probability of a subscriber canceling within 30 days"_).
        
2. **Determine the Learning Paradigm & Target Variable**:
    
    - Decide whether the problem requires **Supervised Learning** (a defined target field exists) or **Unsupervised Learning** (pattern discovery/clustering with no target field).
        
3. **Identify Data Measurement Levels via the [[Type Node]]**:
    
    - Inspect field storage and measurement levels (`Flag`, `Nominal`, `Ordinal`, `Continuous`) and explicitly assign field roles (`Input`, `Target`, `Both`, `None`, `Partition`).
        
    - _Continuous Target_ $\rightarrow$ [[Regression]] models (e.g., Linear Regression, CHAID).
        
    - _Flag/Nominal Target_ $\rightarrow$ [[Classification]] models (e.g., C5.0, Logistic Regression).
        
    - _No Target_ $\rightarrow$ [[Clustering]] or [[Association Rule Mining]] (e.g., K-Means, Apriori).
        
4. **Establish Evaluation & Success Criteria**:
    
    - Define both business KPIs (e.g., $15\%$ reduction in churn cost) and technical metrics (e.g., [[AUC-ROC]], [[F1-Score]], or [[RMSE]]).
        

### Why Defining the Objective First is Crucial

- **Prevents Misaligned Algorithm Selection**: Choosing between regression, classification, and clustering depends strictly on target field definition and measurement scale.
    
- **Guides [[Unit of Analysis]] & Feature Engineering**: Determines whether raw logs must be aggregated to customer, session, or transaction grain before modeling.
    
- **Avoids Wasted Effort & [[Scope Creep]]**: Data preparation consumes up to $80\%$ of project time; a clear objective ensures only relevant fields and records are cleaned and transformed.
    
- **Provides Objective Validation Benchmarks**: Establishes clear criteria during the [[Evaluation]] phase to decide whether a model is ready for production deployment.
    

## Q14. Develop a data transformation workflow using CLEM expressions, Derive, and Reclassify nodes in IBM SPSS Modeler. (5 Marks)

In [[IBM SPSS Modeler]], [[CLEM]] (_Control Language for Expression Manipulation_) is the built-in formula language used inside **Field Ops** nodes to engineer new features, clean anomalies, and standardize categorical values.

### Visual Stream Workflow

Plaintext

```
+---------------+      +---------------+      +------------------+      +--------------------+      +---------------+
|  Source Node  | ---> |   Type Node   | ---> |   Derive Node    | ---> |  Reclassify Node   | ---> |  Table / Out  |
| (Customer.csv)|      | (Set Roles)   |      | (CLEM Formulas)  |      | (Group Categories) |      | (Verify Data) |
+---------------+      +---------------+      +------------------+      +--------------------+      +---------------+
```

### Step-by-Step Workflow Implementation

1. **Data Ingestion & Metadata Setup (`Source` $\rightarrow$ `Type Node`)**:
    
    - Connect a **Var. File** source node (`Customer_Data.csv`) to a **Type Node** to instantiate field measurement levels (`Income`, `Debt`, `Total_Spend`, `Tenure_Months`, `Education_Raw`).
        
2. **Feature Engineering with the [[Derive Node]] & [[CLEM]] Expressions**:
    
    - Attach a **Derive Node** to compute new predictive attributes using CLEM syntax:
        
        - **Derive Mode — Formula (`Debt_to_Income_Ratio`)**: Computes financial risk ratio while guarding against division by zero:
            
            Plaintext
            
            ```
            if Income > 0 then Debt / Income else 0.0 endif
            ```
            
        - **Derive Mode — Flag (`High_Value_Flag`)**: Creates a binary indicator (`1` or `0`) for high-spending long-term customers:
            
            Plaintext
            
            ```
            (Total_Spend > 5000) and (Tenure_Months >= 12)
            ```
            
        - **Derive Mode — Conditional (`Age_Group`)**: Discretizes continuous `Age` into life-stage brackets:
            
            Plaintext
            
            ```
            if Age < 25 then "Youth" elseif Age <= 55 then "Adult" else "Senior" endif
            ```
            
3. **Standardizing Categories with the [[Reclassify Node]]**:
    
    - Connect a **Reclassify Node** downstream to consolidate inconsistent or high-cardinality values in `Education_Raw` into a clean ordinal field `Education_Clean`:
        
        - `"High School"`, `"HS"`, `"12th"` $\rightarrow$ `"Secondary"`
            
        - `"B.Tech"`, `"B.Sc"`, `"B.A."` $\rightarrow$ `"Undergraduate"`
            
        - `"M.Tech"`, `"MBA"`, `"PhD"` $\rightarrow$ `"Postgraduate"`
            
        - Unspecified / blank values $\rightarrow$ `"Unknown"`
            
4. **Verification (`Table Node`)**:
    
    - Attach a **Table Node** and run the stream to verify that `Debt_to_Income_Ratio`, `High_Value_Flag`, `Age_Group`, and `Education_Clean` are accurately populated without unexpected `$null$` values before feeding the stream into a **Modeling Node**.
## Q1. What is Predictive Analytics? Mention one application of Predictive Analytics. (2 Marks)

[[Predictive Analytics]] is a branch of advanced analytics that uses historical data, statistical algorithms, and [[Machine Learning]] techniques to identify patterns and forecast the probability of future events or unknown outcomes.

  

- **Application**: **Credit Risk Scoring** in banking, where models predict the likelihood of a loan applicant defaulting on repayments.
    

## Q2. List any four models used in Predictive Analytics. (2 Marks)

1. **[[Linear Regression]]** (for predicting continuous numerical outcomes)
    
2. **[[Logistic Regression]]** (for binary classification probabilities)
    
3. **[[Decision Trees]]** (e.g., C5.0, CART, CHAID)
    
4. **[[Artificial Neural Networks]]** (or [[Random Forest]] / [[ARIMA]] for time series)
    

## Q3. How does the CLEM Expression feature benefit data analysis in SPSS? (2 Marks)

[[CLEM]] (_Control Language for Expression Manipulation_) provides a built-in, SQL-like scripting syntax inside [[IBM SPSS Modeler]] nodes (such as **Derive**, **Select**, and **Filler**) that enables analysts to:

  

- Perform complex conditional logic, string manipulation, date calculations, and mathematical feature engineering directly within a visual stream without exporting data to external programming tools.
    

## Q4. State the relationship between Mean, Median, and Mode in a positively skewed distribution. (2 Marks)

In a [[Positively Skewed Distribution]] (right-skewed distribution, where the long tail extends toward higher values on the right), extreme high values pull the average upward, establishing the relationship:

  

$$\text{Mean} > \text{Median} > \text{Mode}$$

## Q5. What is the use of Filler node? (2 Marks)

The **[[Filler Node]]** (located under the **Field Ops** tab in [[IBM SPSS Modeler]]) is used during [[Data Cleaning]] to replace or impute undesirable field values—such as missing values (`$null$`), blank strings, or invalid outliers—with specified constants, conditional [[CLEM]] expressions, or statistical substitutes (like field mean or median) without creating a new column.

  

## Q6. What are the two main types of Statistics? Give one example of each. (2 Marks)

1. **[[Descriptive Statistics]]**: Summarizes, organizes, and describes the main features of a collected dataset without making generalizations beyond it.
    
    - _Example_: Calculating the average exam score ($\mu$) and standard deviation ($\sigma$) of a single classroom.
        
2. **[[Inferential Statistics]]**: Uses sample data to make predictions, generalizations, or hypothesis tests about a larger population.
    
    - _Example_: Conducting a political exit poll on $2,000$ voters to estimate the election outcome for an entire country.
        

## Q7. Calculate the Z-Score if X = 80, mean = 60, and standard deviation = 10. (2 Marks)

Given:

  

- Observation ($X$) $= 80$
    
- Mean ($\mu$) $= 60$
    
- Standard Deviation ($\sigma$) $= 10$
    

Using the [[Z-Score]] formula:

  

$$Z = \frac{X - \mu}{\sigma} = \frac{80 - 60}{10} = \frac{20}{10} = 2.0$$

The Z-Score is **$2.0$** (indicating $X$ lies $2$ standard deviations above the mean).

  

## Q8. Name a function in IBM SPSS Modeler that is used to improve data preparation efficiency. (2 Marks)

- **[[Auto Data Prep]] (ADP) Node**: Automatically analyzes input fields and applies optimal transformations—such as missing value imputation, outlier handling, date/time extraction, and feature scaling—in a single automated step._(Alternative valid CLEM/Node function: **SuperNode** for encapsulating reusable preparation sub-streams, or `@BLANK` / `@NULL` functions for rapid missing-value detection)._
    

## Q9. List the key components used to calculate precision and recall. (2 Marks)

[[Precision]] and [[Recall]] are derived from three key components of a [[Confusion Matrix]]:

  

1. **[[True Positives]] ($TP$)**: Positive instances correctly predicted as positive.
    
2. **[[False Positives]] ($FP$)**: Negative instances incorrectly predicted as positive.
    
3. **[[False Negatives]] ($FN$)**: Positive instances incorrectly predicted as negative.
    

$$\text{Precision} = \frac{TP}{TP + FP}, \qquad \text{Recall} = \frac{TP}{TP + FN}$$

## Q10. How does the Elbow Method help determine the optimal number of clusters? (2 Marks)

The **[[Elbow Method]]** plots the [[Within-Cluster Sum of Squares]] (WCSS / inertia) against different values of $K$ (number of clusters). As $K$ increases, WCSS decreases rapidly until reaching a distinct inflection point (the **"elbow"**) where adding more clusters yields diminishing returns in variance reduction—identifying that inflection point as the optimal $K$.
## Q11. Differentiate between support and confidence. (2 Marks)

In [[Association Rule Mining]] (e.g., [[Apriori Algorithm]]):

  

|**Metric**|**Definition**|**Formula**|
|---|---|---|
|**[[Support]]**|Measures how frequently an itemset $X$ appears across all $N$ transactions in the dataset (overall popularity).|$$\text{Support}(X) = \frac{\text{Count}(X)}{N}$$|
|**[[Confidence]]**|Measures the conditional probability that item $Y$ is purchased given that item $X$ has already been purchased (rule reliability).|$$\text{Confidence}(X \rightarrow Y) = \frac{\text{Support}(X \cup Y)}{\text{Support}(X)}$$|

## Q12. Define a confusion matrix in machine learning. (2 Marks)

A **[[Confusion Matrix]]** is an $N \times N$ tabular summary used to evaluate the performance of a [[Classification]] model (where $N$ is the number of target classes) by comparing actual ground-truth labels against predicted labels across four outcomes: **[[True Positives]] ($TP$)**, **[[True Negatives]] ($TN$)**, **[[False Positives]] ($FP$)**, and **[[False Negatives]] ($FN$)**.

  

## Q13. List any four evaluation metrics used in regression problems. (2 Marks)

1. **[[Mean Absolute Error]] (MAE)**:
    
    $$\text{MAE} = \frac{1}{n}\sum_{i=1}^{n} \vert{}y_i - \hat{y}_i\vert{}$$
    
2. **[[Mean Squared Error]] (MSE)**:
    
    $$\text{MSE} = \frac{1}{n}\sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$
    
3. **[[Root Mean Squared Error]] (RMSE)**:
    
    $$\text{RMSE} = \sqrt{\frac{1}{n}\sum_{i=1}^{n} (y_i - \hat{y}_i)^2}$$
    
4. **[[Coefficient of Determination]] ($R^2$ Score)**:
    
    $$R^2 = 1 - \frac{\sum_{i=1}^{n}(y_i - \hat{y}_i)^2}{\sum_{i=1}^{n}(y_i - \bar{y})^2}$$
    

## Q14. Compare Ordinal Encoding and One-Hot Encoding. (2 Marks)

|**Feature**|**[[Ordinal Encoding]]**|**[[One-Hot Encoding]]**|
|---|---|---|
|**Data Type**|Used for [[Ordinal Data]] with an inherent rank or order (e.g., `Low` < `Medium` < `High`).|Used for [[Nominal Data]] with no natural order (e.g., `Red`, `Blue`, `Green`).|
|**Output Structure**|Maps categories to ordered integers ($1, 2, 3$) inside a **single column**.|Creates $K$ separate **binary columns** ($0$ or $1$), avoiding false magnitude assumptions.|

## Q15. Define the Interquartile Range (IQR). (2 Marks)

The **[[Interquartile Range]] (IQR)** is a non-parametric measure of statistical dispersion that represents the spread of the middle $50\%$ of a sorted dataset. It is calculated as the difference between the third quartile ($Q_3$, $75\text{th}$ percentile) and the first quartile ($Q_1$, $25\text{th}$ percentile):

  

$$\text{IQR} = Q_3 - Q_1$$

## Q16. Define a Super Node in IBM SPSS Modeler. (2 Marks)

A **[[SuperNode]]** in [[IBM SPSS Modeler]] is a special container node that encapsulates a complex sequence of multiple connected nodes into a single, reusable icon on the [[Stream Canvas]]. It simplifies visual stream layout, hides implementation complexity, and allows parameterizing sub-streams for modular reuse.

  

## Q17. Describe the role of CLEM in IBM SPSS Modeler. (2 Marks)

[[CLEM]] (_Control Language for Expression Manipulation_) is the built-in formula and expression language in [[IBM SPSS Modeler]] used within nodes such as **Derive**, **Select**, and **Filler** to write conditional logic (`if-then-else`), mathematical computations, string operations, and date/time transformations during data preparation.

  

## Q19. Summarize the differences between the Append and Merge nodes in IBM SPSS Modeler. (2 Marks)

|**Feature**|**[[Append Node]]**|**[[Merge Node]]**|
|---|---|---|
|**Direction of Combination**|Combines datasets **vertically** by stacking rows (records) from multiple sources with matching fields.|Combines datasets **horizontally** by joining columns (fields) from multiple sources using a common key field.|
|**SQL Equivalent**|Analogous to SQL `UNION` / `UNION ALL`.|Analogous to SQL `JOIN` (Inner, Outer, Anti-Join).|

## Q20. What is the use of Aggregate node? (2 Marks)

The **[[Aggregate Node]]** (under the **Record Ops** tab in [[IBM SPSS Modeler]]) groups multiple detailed records sharing a common key field (such as `Customer_ID`) and summarizes them into a single row per group by computing summary statistics such as `SUM`, `MEAN`, `MIN`, `MAX`, `COUNT`, and `STANDARD DEVIATION`.
## Q21. What is the use of Distinct node? (2 Marks)

The **[[Distinct Node]]** (under the **Record Ops** tab in [[IBM SPSS Modeler]]) identifies and removes duplicate records based on one or more specified key fields, retaining only a single unique occurrence (typically the first record) per distinct key group.

  

## Q22. What is the use of SetToFlag Node? (2 Marks)

The **[[SetToFlag Node]]** (under the **Field Ops** tab in [[IBM SPSS Modeler]]) transforms a nominal or categorical field into multiple binary flag fields (`1`/`0` or `True`/`False`), generating one indicator column for each distinct category value—optionally aggregating flags per entity key.

  

## Q23. What does the term "Aggregate" refer to in the unit of analysis? (2 Marks)

In the [[Unit of Analysis]], **[[Aggregate]]** refers to collapsing multiple granular or transactional records belonging to the same entity (e.g., `Customer_ID`) into a single summary record per entity by computing statistical metrics such as `SUM`, `MEAN`, `MIN`, `MAX`, or `COUNT`.

  

## Q24. Define Stream Node Palette in IBM SPSS Modeler. (2 Marks)

The **[[Nodes Palette]]** (Stream Node Palette) is the docked toolbar located at the bottom of the [[IBM SPSS Modeler]] interface that organizes all available data processing icons into functional tabs (**Sources**, **Record Ops**, **Field Ops**, **Graphs**, **Modeling**, **Output**, and **Export**) for dragging and connecting onto the [[Stream Canvas]].

  

## Q25. Define IBM Watson Studio. (2 Marks)

**[[IBM Watson Studio]]** is an integrated cloud and enterprise data science platform that enables data scientists, developers, and analysts to collaboratively prepare data, build, train, and deploy [[Machine Learning]] and [[Deep Learning]] models using tools such as Jupyter Notebooks, RStudio, AutoAI, and visual modeling flows (including [[IBM SPSS Modeler]] flows).

  

## Q26. Mention the difference between an existing field and a derived field. (2 Marks)

|**Feature**|**[[Existing Field]]**|**[[Derived Field]]**|
|---|---|---|
|**Origin**|Imported directly from the raw data source without structural creation.|Newly engineered during [[Data Preparation]] by applying formulas, functions, or conditional logic (e.g., via a [[Derive Node]]).|
|**Example**|Raw `Total_Sales` and `Units_Sold` columns from a CSV file.|Computed `Average_Price_Per_Unit = Total_Sales / Units_Sold`.|

## Q27. Mention the purpose of the Type node in IBM SPSS Modeler. (2 Marks)

The **[[Type Node]]** (under the **Field Ops** tab) defines and instantiates field metadata—specifically specifying each field's **measurement level** (`Continuous`, `Nominal`, `Ordinal`, `Flag`), **modeling role** (`Input`, `Target`, `Both`, `None`, `Partition`), and valid value ranges—so downstream modeling nodes interpret variables accurately.

  

## Q28. Illustrate an association rule using a market basket analysis example. (2 Marks)

An **[[Association Rule]]** expresses a co-occurrence relationship in the form $X \rightarrow Y$ (Antecedent $\rightarrow$ Consequent), indicating that customers who purchase itemset $X$ are likely to purchase itemset $Y$:

$$\text{Rule: } \{\text{Bread}, \text{Butter}\} \rightarrow \{\text{Milk}\}$$

- **Example**: Out of $N = 100$ supermarket transactions, if $20$ include `{Bread, Butter}` and $15$ include `{Bread, Butter, Milk}`:
    
    - **[[Support]]**: $\text{Support} = \frac{15}{100} = 15\%$
        
    - **[[Confidence]]**: $\text{Confidence} = \frac{15}{20} = 75\%$ _(meaning $75\%$ of shoppers who buy Bread and Butter also buy Milk)_.
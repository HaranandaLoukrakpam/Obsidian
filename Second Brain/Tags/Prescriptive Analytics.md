# [[Prescriptive Analytics]]

[[Prescriptive Analytics]] is the fourth and highest stage of the [[Data Analytics]] maturity model that combines outputs from [[Predictive Analytics]], domain rules, and [[Mathematical Optimization]] to recommend **what action should be taken** to achieve an optimal objective under real-world constraints.

## Core Techniques

* **[[Mathematical Optimization]]:** Finds exact or near-exact optimal allocations across finite resources:
  * **[[Linear Programming]] (LP):** Optimizes a linear objective subject to linear equality and inequality constraints (e.g., supply chain routing, production scheduling).
  * **[[Mixed-Integer Linear Programming]] (MILP):** Restricts select [[Decision Variables]] to integer or binary values (e.g., facility location, fleet assignment).
  * **[[Non-Linear Programming]] (NLP) & [[Convex Optimization]]:** Handles diminishing returns, quadratic risk penalties (e.g., [[Markowitz Portfolio Optimization]]), and non-linear pricing elasticity.
* **[[Stochastic Simulation]] & [[Monte Carlo Simulation]]:** Evaluates candidate policies across thousands of probabilistic scenarios to quantify tail risk and select robust decisions under uncertainty.
* **[[Decision Analysis]] & [[Decision Trees]]:** Maps sequential choices, chance events, and payoff utilities to maximize [[Expected Monetary Value]] (EMV) or [[Expected Utility]].
* **[[Reinforcement Learning]] (RL) & [[Multi-Armed Bandits]]:** Learns sequential decision policies dynamically through environment interaction and reward feedback (e.g., dynamic pricing, personalized recommendation ranking).
* **[[Heuristics]] & [[Metaheuristics]]:** Applies algorithms such as [[Genetic Algorithms]], [[Simulated Annealing]], and [[Tabu Search]] when problem scale makes exact optimization computationally intractable ([[NP-Hard]]).

## Foundational Formulations

* **General Constrained Optimization Problem:**
  $$\min_{x \in \mathcal{X}} f(x; \hat{\theta}) \quad \text{subject to } g_i(x) \le 0 \; (i = 1, \dots, m), \quad h_j(x) = 0 \; (j = 1, \dots, p)$$
  where $x$ is the vector of controllable [[Decision Variables]], $\hat{\theta}$ represents forecasted parameters from [[Predictive Analytics]], $f$ is the [[Objective Function]], and $g_i, h_j$ define operational constraints.
* **[[Linear Programming]] (Standard Matrix Form):**
  $$\max_{x} c^\top x \quad \text{subject to } Ax \le b, \; x \ge 0$$
* **[[Bellman Optimality Equation]] (Sequential Decision Making / [[Markov Decision Process]]):**
  $$V^*(s) = \max_{a \in \mathcal{A}} \left[ R(s, a) + \gamma \sum_{s' \in \mathcal{S}} P(s' \mid s, a) V^*(s') \right]$$

## Standard Tooling

* **Open-Source Solvers & Modeling Languages:** [[SciPy]] (`scipy.optimize`), [[PuLP]], [[Pyomo]], [[Google OR-Tools]], [[CVXPY]], [[HiGHS]].
* **Commercial Solvers:** [[Gurobi]], [[IBM CPLEX]], [[FICO Xpress]].
* **Reinforcement Learning & Bandits:** [[Gymnasium]], [[Ray RLlib]], [[Vowpal Wabbit]].

## Boundaries

* **Prescriptive vs. [[Predictive Analytics]]:** [[Predictive Analytics]] forecasts passive outcomes (e.g., forecasting next week's regional demand); [[Prescriptive Analytics]] actively chooses interventions (e.g., computing exact warehouse inventory transfers and reorder quantities to minimize stockouts and holding costs).
* **Limitations:** Output quality depends strictly on the accuracy of upstream predictive estimates and the completeness of modeled constraints—misspecified constraints or unmodeled feedback loops can produce brittle, suboptimal policies ([[Garbage In, Garbage Out]]).
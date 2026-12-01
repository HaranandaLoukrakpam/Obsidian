# [[Linear Programming]]

[[Linear Programming]] (LP) is a [[Mathematical Optimization]] technique used to find the maximum or minimum value of a linear [[Objective Function]] subject to a system of linear equality and inequality [[Constraints]] over real-valued [[Decision Variables]].

## Standard Mathematical Formulation

In canonical matrix form, a linear program seeks a vector $x \in \mathbb{R}^n$ that optimizes a linear objective over a convex [[Polytope]]:

$$\begin{aligned}
\max_{x} \quad & c^\top x \\
\text{subject to} \quad & Ax \le b \\
& x \ge 0
\end{aligned}$$

* **$x \in \mathbb{R}^n$:** Vector of continuous [[Decision Variables]].
* **$c \in \mathbb{R}^n$:** Cost or profit coefficient vector defining the [[Objective Function]] $Z = c_1 x_1 + c_2 x_2 + \dots + c_n x_n$.
* **$A \in \mathbb{R}^{m \times n}$ & $b \in \mathbb{R}^m$:** Constraint coefficient matrix and right-hand-side resource limits.
* **$x \ge 0$:** [[Non-Negativity Constraints]].

## Core Geometric & Theoretical Properties

* **[[Feasible Region]]:** The intersection of all linear half-spaces defined by the constraints, forming a bounded or unbounded [[Convex Polyhedron]].
* **[[Fundamental Theorem of Linear Programming]]:** If an optimal solution exists, at least one optimal solution occurs at a vertex ([[Extreme Point]] / [[Basic Feasible Solution]]) of the [[Feasible Region]].
* **[[Duality Theory]]:** Every primal LP has a corresponding **Dual LP** that provides tight upper/lower bounds and marginal resource valuations ([[Shadow Prices]]):
  $$\begin{aligned}
  \min_{y} \quad & b^\top y \\
  \text{subject to} \quad & A^\top y \ge c, \quad y \ge 0
  \end{aligned}$$
  By [[Strong Duality]], if both primal and dual are feasible, their optimal objective values are equal ($c^\top x^* = b^\top y^*$).
* **Solution Outcomes:** Every LP resolves to exactly one of four states: **Unique Optimal Solution**, **Alternative (Infinite) Optimal Solutions**, **Infeasible** (empty feasible set), or **Unbounded** ($Z \rightarrow \pm\infty$).

## Primary Solution Algorithms

* **[[Simplex Algorithm]]:** Traverses adjacent vertices along the edges of the [[Feasible Region]] in non-decreasing objective order; exponential worst-case complexity ($\mathcal{O}(2^n)$) on pathological polytopes ([[Klee-Minty Cube]]), but highly efficient in practice.
* **[[Interior-Point Methods]] (Barrier Methods):** Traverses the strict interior of the feasible polytope along a smooth central path; guarantees polynomial-time complexity ($\mathcal{O}(n^{3.5} L)$) and excels on large, sparse matrices.

## Standard Tooling & Variants

* **Python Modeling & Solvers:** [[SciPy]] (`scipy.optimize.linprog`), [[PuLP]], [[Pyomo]], [[CVXPY]], [[Google OR-Tools]], [[HiGHS]].
* **Commercial Solvers:** [[Gurobi]], [[IBM CPLEX]], [[FICO Xpress]].
* **Key Extensions:** [[Integer Linear Programming]] (ILP) and [[Mixed-Integer Linear Programming]] (MILP) when select variables are restricted to $\mathbb{Z}$ or $\{0, 1\}$.

## Boundaries

* **Assumptions:** Strictly requires **Proportionality** (linear scaling), **Additivity** (no cross-product interaction terms), **Divisibility** (continuous fractional variables), and **Certainty** (deterministic parameters).
* **Alternatives:** Use [[Mixed-Integer Linear Programming]] for discrete choices (e.g., routing, scheduling), [[Quadratic Programming]] (QP) for quadratic objectives (e.g., portfolio variance), and [[Non-Linear Programming]] (NLP) for curved constraints.
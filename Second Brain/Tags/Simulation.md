# [[Simulation]]

[[Simulation]] is the computational imitation of a real-world physical, biological, financial, or engineered system over time using a formal mathematical model, enabling experimentation, risk analysis, and system validation when analytical closed-form solutions are intractable or live testing is too costly or hazardous.

## Core Taxonomy

* **By Time Progression:**
  * **[[Continuous Simulation]]:** State variables evolve continuously over time, governed by [[Ordinary Differential Equations]] (ODEs) or [[Partial Differential Equations]] (PDEs) solved numerically via methods like [[Runge-Kutta]] or [[Finite Element Analysis]] (FEA).
  * **[[Discrete-Event Simulation]] (DES):** System state changes instantaneously at distinct, asynchronous timestamps triggered by scheduled events (e.g., network packet routing, hospital queuing, manufacturing lines).
  * **[[Agent-Based Modeling]] (ABM):** Simulates emergent macro-level behavior from autonomous micro-level agents following local interaction rules (e.g., epidemiology, traffic flow, market dynamics).
* **By Uncertainty Treatment:**
  * **[[Deterministic Simulation]]:** Fixed inputs and equations always yield identical trajectories.
  * **[[Stochastic Simulation]]:** Incorporates random variables and [[Probability Distributions]] via [[Pseudorandom Number Generators]] (PRNGs) to model uncertainty and noise.

## Foundational Formulations

* **State-Space Evolution (Discrete Time Step $\Delta t$):**
  $$s_{t+1} = f(s_t, u_t, \varepsilon_t; \theta)$$
  where $s_t$ is the system state vector, $u_t$ is the control input, $\varepsilon_t$ is stochastic process noise, and $\theta$ represents system parameters.
* **[[Monte Carlo Simulation]] Estimator:** Approximates an expected outcome $\mu = \mathbb{E}[g(X)]$ over $N$ independent random draws $x^{(1)}, \dots, x^{(N)} \sim p(x)$:
  $$\hat{\mu}_N = \frac{1}{N} \sum_{i=1}^{N} g\big(x^{(i)}\big), \quad \text{Standard Error} = \frac{\hat{\sigma}}{\sqrt{N}}$$
  Convergence rate is $\mathcal{O}(N^{-1/2})$ regardless of input dimensionality.

## Modeling Lifecycle

1. **[[Conceptual Modeling]]:** Define system boundaries, state variables, assumptions, and performance metrics.
2. **[[Model Implementation]]:** Translate logic into executable simulation code or solvers.
3. **[[Verification and Validation]] (V&V):**
   * **[[Verification]]:** Confirming the code accurately implements the mathematical specification ("building the model right").
   * **[[Validation]]:** Confirming the model accurately reproduces real-world empirical data ("building the right model").
4. **[[Experimentation]] & [[Sensitivity Analysis]]:** Run ensembles across parameter sweeps, apply [[Variance Reduction]] techniques (e.g., [[Antithetic Variates]], [[Importance Sampling]]), and construct [[Confidence Intervals]].

## Standard Tooling

* **General & Discrete-Event ([[Python]]):** [[SimPy]], [[Mesa]] (agent-based), [[SciPy]] (`scipy.integrate`).
* **Physics, Engineering & Robotics:** [[MATLAB]] / [[Simulink]], [[ANSYS]], [[OpenFOAM]] ([[Computational Fluid Dynamics]]), [[MuJoCo]], [[Gazebo]].
* **Reinforcement Learning Environments:** [[Gymnasium]], [[NVIDIA Isaac Lab]].

## Boundaries

* **Simulation vs. [[Analytical Modeling]]:** [[Analytical Modeling]] derives exact, closed-form equations (instant evaluation, high interpretability), whereas [[Simulation]] approximates system trajectories numerically when non-linearities, stochastic interactions, or complex boundary conditions prevent closed-form solutions.
* **Limitations:** Computationally intensive for high-fidelity grids or large Monte Carlo sample counts, and vulnerable to [[Sim-to-Real Gap]] discrepancies when unmodeled real-world dynamics diverge from synthetic assumptions.
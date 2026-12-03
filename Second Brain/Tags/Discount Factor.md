# [[Discount Factor]]

A [[Discount Factor]] ($\gamma$) is a scalar hyperparameter in [[Reinforcement Learning]], [[Markov Decision Processes]], and [[Financial Mathematics]] bounded within $\gamma \in [0, 1]$ that determines the present value of future rewards or cash flows by exponentially weighting delayed outcomes relative to immediate ones.

## Mathematical Formulation

### Reinforcement Learning ([[Markov Decision Process]])

In an infinite-horizon [[Markov Decision Process]] $\langle \mathcal{S}, \mathcal{A}, P, R, \gamma \rangle$, the [[Discount Factor]] $\gamma \in [0, 1)$ weights the infinite sum of future rewards $R_{t+k+1}$ to form the **discounted return** $G_t$:

$$G_t = R_{t+1} + \gamma R_{t+2} + \gamma^2 R_{t+3} + \dots = \sum_{k=0}^{\infty} \gamma^k R_{t+k+1}$$

* **[[Bellman Equation]] Integration:** Scales the expected value of successor states in recursive value estimation:
  $$V^\pi(s) = \sum_{a \in \mathcal{A}} \pi(a \mid s) \sum_{s' \in \mathcal{S}} P(s' \mid s, a) \Big[ R(s, a, s') + \gamma V^\pi(s') \Big]$$
* **Bounded Return Guarantee:** If single-step rewards are bounded such that $|R_t| \le R_{\max}$ for all $t$, choosing $\gamma < 1$ ensures the infinite geometric series converges to a finite value:
  $$|G_t| \le \sum_{k=0}^{\infty} \gamma^k R_{\max} = \frac{R_{\max}}{1 - \gamma}$$
* **Effective Planning Horizon:** Approximates the number of future time steps meaningfully influencing current decisions:
  $$H_{\text{eff}} \approx \frac{1}{1 - \gamma}$$

### Economics & [[Time Value of Money]]

In [[Finance]] and [[Capital Budgeting]], the single-period [[Discount Factor]] $DF(t)$ converts a future cash flow at time $t$ into its [[Present Value]] given discount rate $r$:

$$DF(t) = \frac{1}{(1 + r)^t} \quad \text{(discrete)}, \qquad DF(t) = e^{-rt} \quad \text{(continuous)}$$

## Behavioral Regimes in [[Reinforcement Learning]]

* **$\gamma = 0$ (Purely Myopic Agent):** Maximizes solely immediate reward $R_{t+1}$, completely ignoring long-term consequences ($G_t = R_{t+1}$).
* **$0 < \gamma < 1$ (Balanced Horizon):** Weighs near-term rewards higher than distant rewards; standard values in deep RL range from $\gamma = 0.90$ ($H_{\text{eff}} \approx 10$ steps) to $\gamma = 0.999$ ($H_{\text{eff}} \approx 1000$ steps).
* **$\gamma \rightarrow 1$ (Far-Sighted Agent):** Values future rewards nearly equally to immediate rewards; requires finite episodic tasks with guaranteed terminal states to prevent return divergence.

## Key Theoretical & Algorithmic Roles

* **Mathematical Convergence:** Acts as a **contraction mapping** modulus in the [[Bellman Operator]] $\mathcal{T}^\pi$:
  $$\|\mathcal{T}^\pi V_1 - \mathcal{T}^\pi V_2\|_\infty \le \gamma \|V_1 - V_2\|_\infty$$
  Guaranteeing a unique fixed point $V^\pi$ and exponential convergence of [[Value Iteration]] and [[Policy Iteration]] by Banach's Fixed-Point Theorem.
* **[[Bias-Variance Tradeoff]] in Advantage Estimation:** Lowering $\gamma$ reduces return estimation variance (by attenuating noisy distant rewards) at the cost of introducing structural bias toward short-term gains—explicitly balanced alongside $\lambda$ in [[Generalized Advantage Estimation]] (GAE).
* **Uncertainty & Survival Interpretation:** Mathematically equivalent to an undiscounted process where the agent faces a constant termination (hazard) probability of $1 - \gamma$ at every time step.

## Boundaries

* **[[Discount Factor]] ($\gamma$) vs. [[Eligibility Trace Decay]] ($\lambda$):** In [[Temporal Difference Learning]] ($\text{TD}(\lambda)$) and [[GAE]], $\gamma$ defines the **problem objective** (how much future environmental rewards matter to the MDP itself), whereas $\lambda \in [0, 1]$ is a **credit-assignment estimator parameter** controlling the weighting between $n$-step bootstrapped returns and full Monte Carlo rollouts.
* **[[Discount Factor]] vs. [[Learning Rate]] ($\alpha$):** $\gamma$ governs the temporal horizon of the target value function, while $\alpha$ controls the gradient or incremental step size used to update parameters toward that target.
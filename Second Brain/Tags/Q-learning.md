# [[Q-Learning]]

[[Q-Learning]] is a model-free, value-based, [[Off-Policy RL]] algorithm that learns the optimal action-value function $Q^*(s, a)$ directly from agent-environment interaction transitions without requiring prior knowledge of the environment's state transition probabilities or reward model.

## Mathematical Formulation

[[Q-Learning]] estimates the expected cumulative discounted return of taking action $a$ in state $s$ and subsequently following the optimal policy $\pi^*$:

$$Q^*(s, a) = \mathbb{E}\left[ R_{t+1} + \gamma \max_{a' \in \mathcal{A}} Q^*(S_{t+1}, a') \;\middle|\; S_t = s, A_t = a \right]$$

### Temporal Difference (TD) Update Rule

Upon observing transition tuple $(s_t, a_t, r_{t+1}, s_{t+1})$, the action-value estimate is updated incrementally via [[Temporal Difference Learning]]:

$$Q(s_t, a_t) \leftarrow Q(s_t, a_t) + \alpha \Big[ \underbrace{r_{t+1} + \gamma \max_{a' \in \mathcal{A}} Q(s_{t+1}, a')}_{\text{TD Target } (y_t)} - Q(s_t, a_t) \Big]$$

* **$\alpha \in (0, 1]$:** [[Learning Rate]] controlling step size toward the new target estimate.
* **$\gamma \in [0, 1)$:** [[Discount Factor]] weighting future rewards relative to immediate reward $r_{t+1}$.
* **$\delta_t = y_t - Q(s_t, a_t)$:** [[TD Error]] measuring the discrepancy between the bootstrapped target and current estimate.

## Algorithmic Execution & Behavior Policy

1. **Initialization:** Initialize lookup table $Q(s, a)$ arbitrarily for all $(s, a) \in \mathcal{S} \times \mathcal{A}$, setting $Q(\text{terminal}, \cdot) = 0$.
2. **Action Selection ([[Epsilon-Greedy Policy]]):** Balance [[Exploration vs. Exploitation Tradeoff]] at state $s_t$:
   $$a_t = \begin{cases} \text{random action from } \mathcal{A} & \text{with probability } \varepsilon \\ \arg\max_{a \in \mathcal{A}} Q(s_t, a) & \text{with probability } 1 - \varepsilon \end{cases}$$
3. **Environment Step & Update:** Execute $a_t$, observe $r_{t+1}$ and $s_{t+1}$, and apply the [[Q-Learning]] TD update rule using the greedy maximizing action in $s_{t+1}$ regardless of the exploratory action actually taken next.
4. **Policy Extraction:** Once converged, derive the deterministic optimal policy:
   $$\pi^*(s) = \arg\max_{a \in \mathcal{A}} Q^*(s, a)$$

## Key Theoretical Properties

* **[[Off-Policy RL]] Nature:** The **behavior policy** ($\varepsilon$-greedy) generating trajectories differs from the **target policy** (strictly greedy $\max_{a'} Q(s_{t+1}, a')$) being evaluated and improved.
* **Tabular Convergence Guarantee (Watkins & Dayan):** In finite discrete state-action spaces, $Q(s, a) \rightarrow Q^*(s, a)$ with probability $1$ provided every state-action pair is visited infinitely often and the learning rate schedule satisfies the [[Robbins-Monro Conditions]]:
  $$\sum_{t=0}^{\infty} \alpha_t = \infty, \quad \sum_{t=0}^{\infty} \alpha_t^2 < \infty$$
* **[[Maximization Bias]]:** Taking $\max_{a'} Q(s_{t+1}, a')$ over noisy value estimates introduces positive upward estimation bias (mitigated by [[Double Q-Learning]]).

## Deep Function Approximation Extensions

* **[[Deep Q-Network]] (DQN):** Replaces the tabular $Q$-table with a neural network $Q(s, a; \theta)$ to scale to high-dimensional continuous state spaces, stabilized by **[[Experience Replay]]** buffers and periodic **[[Target Networks]]** ($\theta^-$).
* **[[Double DQN]] (DDQN):** Decouples action selection from action evaluation ($r + \gamma Q(s', \arg\max_{a'} Q(s', a'; \theta); \theta^-)$) to eliminate [[Maximization Bias]].
* **[[Dueling DQN]] & [[Rainbow DQN]]:** Decomposes $Q(s, a) = V(s) + \big(A(s, a) - \frac{1}{|\mathcal{A}|}\sum_{a'} A(s, a')\big)$ and integrates [[Prioritized Experience Replay]], multi-step returns, and distributional RL.

## Boundaries

* **[[Q-Learning]] vs. [[SARSA]]:** [[Q-Learning]] is **off-policy** (updates using $\max_{a'} Q(s_{t+1}, a')$, learning the optimal path even near hazardous cliffs), whereas [[SARSA]] is **on-policy** (updates using $Q(s_{t+1}, a_{t+1})$ from the actual exploratory action taken, learning safer conservative paths).
* **Limitations:** Standard tabular [[Q-Learning]] suffers from the [[Curse of Dimensionality]] in large or continuous state spaces, cannot natively handle continuous action spaces without discretization or [[Actor-Critic Methods]] (e.g., [[DDPG]], [[SAC]]), and encounters instability under the [[Deadly Triad]] when combined naively with non-linear function approximators.
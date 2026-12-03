# [[Artificial Intelligence]]

[[Artificial Intelligence]] (AI) is a branch of [[Computer Science]] dedicated to designing and building computational systems capable of performing tasks that typically require human cognitive functions—such as perception, reasoning, learning, planning, natural language understanding, and autonomous decision-making.

## Core Paradigms & Subfields

* **[[Symbolic AI]] (GOFAI — Good Old-Fashioned AI):** Represents knowledge explicitly through formal logic, rules, ontologies, and [[Knowledge Graphs]], solving problems via deductive inference and deterministic search (e.g., [[Expert Systems]], [[Prolog]], [[Automated Theorem Proving]]).
* **[[Machine Learning]] (ML):** Enables systems to learn statistical patterns and predictive mappings directly from empirical [[Data]] without explicit rule programming, encompassing [[Supervised Learning]], [[Unsupervised Learning]], and [[Reinforcement Learning]].
* **[[Deep Learning]] (DL):** A specialized subfield of [[Machine Learning]] utilizing multi-layered artificial [[Neural Networks]] (e.g., [[Convolutional Neural Networks]], [[Recurrent Neural Networks]], [[Transformers]]) to automatically learn hierarchical feature representations from unstructured data.
* **[[Natural Language Processing]] (NLP) & [[Large Language Models]] (LLMs):** Enables machines to parse, generate, translate, and reason over human text using tokenization, contextual embeddings, and [[Self-Attention]] mechanisms.
* **[[Computer Vision]] (CV):** Extracts semantic understanding from digital images and video streams for tasks including [[Object Detection]], [[Image Segmentation]], and 3D scene reconstruction.
* **[[Planning and Search]] & [[Robotics]]:** Combines heuristic state-space search, [[Markov Decision Processes]], sensor fusion, and control theory to act physically or strategically in dynamic environments.

## Foundational Mathematical Formulations

* **[[Rational Agent]] Objective (Expected Utility Maximization):** Selects action $a^* \in \mathcal{A}$ maximizing expected utility given perceptual history $e$:
  $$a^* = \arg\max_{a \in \mathcal{A}} \sum_{s'} P(s' \mid e, a) \, U(s')$$
* **[[A* Search Algorithm]] (Informed State-Space Search):** Evaluates node $n$ by combining exact path cost $g(n)$ and an admissible heuristic estimate $h(n)$ to the goal:
  $$f(n) = g(n) + h(n)$$
* **[[Empirical Risk Minimization]] (Statistical Learning Core):** Finds hypothesis parameters $\theta^*$ minimizing average loss $\mathcal{L}$ across training distribution:
  $$\theta^* = \arg\min_{\theta \in \Theta} \frac{1}{N} \sum_{i=1}^{N} \mathcal{L}\big(f(x_i; \theta), y_i\big) + \lambda \Omega(\theta)$$
* **[[Scaled Dot-Product Attention]] (Modern Foundation Model Core):** Computes contextual token representations from Query ($Q$), Key ($K$), and Value ($V$) matrices:
  $$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V$$

## Capability Spectrum

1. **[[Artificial Narrow Intelligence]] (ANI / Weak AI):** Systems engineered and optimized for specific bounded tasks (e.g., medical imaging diagnostics, chess engines, code generation, autonomous navigation). Represents all currently deployed AI systems.
2. **[[Artificial General Intelligence]] (AGI / Strong AI):** A theoretical system possessing domain-general cognitive adaptability, transfer learning, and reasoning parity with humans across arbitrary intellectual tasks.
3. **[[Artificial Superintelligence]] (ASI):** A hypothetical intellect surpassing aggregate human cognitive performance across scientific creativity, strategic planning, and social reasoning.

## Standard Tooling & Infrastructure

* **Core Frameworks:** [[PyTorch]], [[TensorFlow]], [[JAX]], [[Scikit-learn]], [[Hugging Face Transformers]].
* **Reasoning, Orchestration & Symbolic Tools:** [[LangGraph]], [[vLLM]], [[ONNX]], [[Prolog]], [[Z3 Theorem Prover]].
* **Hardware Acceleration:** [[GPUs]] (CUDA/ROCm), [[TPUs]], and dedicated [[NPUs]].

## Boundaries

* **[[Artificial Intelligence]] vs. [[Machine Learning]] vs. [[Deep Learning]]:** [[Artificial Intelligence]] is the broadest umbrella encompassing any technique mimicking intelligent behavior (including rule-based logic and search); [[Machine Learning]] is the data-driven subset of AI; [[Deep Learning]] is the neural-network subset of [[Machine Learning]].
* **Limitations:** Current statistical and neural AI systems remain vulnerable to [[Hallucinations]], [[Adversarial Examples]], [[Distributional Shift]], opaque [[Black-Box Interpretability]], and high compute/energy overhead, lacking grounded causal world models without hybrid neuro-symbolic integration.
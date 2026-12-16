---
layout: teaching
title: "Advanced Topics in Reinforcement Learning"
summary: "A second course in RL focused on deep reinforcement learning, following Graesser & Keng: deriving the core theory in full and implementing each algorithm from scratch."
order: 5
date: 2026-02-01
status: "Planned"
tags: [Advanced Undergraduate Course, Graduate Course, Deep Reinforcement Learning, Reinforcement Learning]
---

## Course Overview

A second course in reinforcement learning for advanced undergraduates and beginning graduate students who already know the basics of MDPs and Bellman equations. The focus is on **deep** RL: what changes, both mathematically and practically, when a tabular value function or policy is replaced by a neural network. Following the progression of Graesser & Keng's *Foundations of Deep Reinforcement Learning: Theory and Practice in Python*, the course moves from core algorithms to practical diagnostics and environment design, while deriving in full the theoretical results that the introductory course only sketches.

## Course Description

Many deep RL algorithms can feel like an unrelated list of tricks unless you trace them back to what breaks under function approximation. In this course, we organize the major algorithm families around the specific tabular guarantees that fail when neural networks enter the loop: target networks, replay buffers, double estimators, trust regions, clipped objectives, and advantage estimators each address a concrete failure mode.

The course runs two tracks together. On the **mathematical track**, students derive the core results: the policy gradient theorem, contraction properties of Bellman and distributional Bellman operators, stochastic-approximation conditions for convergence, the performance difference lemma and monotonic improvement bound behind TRPO, the bias-variance structure of &lambda;-returns, and potential-based reward shaping. On the **implementation track**, students build each algorithm from scratch in PyTorch without an RL library and practice diagnosing runs when they fail.

The final part of the course covers engineering and environment design (states, actions, rewards, and transitions) before turning to the open failure modes that motivate current research.

## Relationship to Introduction to Reinforcement Learning

This course builds directly on [Introduction to Reinforcement Learning](/teaching/intro-reinforcement-learning/) (CS 401R). CS 401R takes a problem-first path through the data-assumption ladder and compresses the proofs around function approximation, the deadly triad, and the policy gradient theorem. Here we pick up where those compressions left off, rebuilding REINFORCE, DQN's stabilizing components, the policy gradient theorem, and PPO's objective rigorously before extending them.

Students looking for a paper-driven seminar on open research questions can take [Contemporary Topics in Reinforcement Learning](/teaching/contemporary-topics-rl/) either before or after this course.

## Learning Objectives

By the end of the course, students will be able to:

1. Derive the central results of deep RL from first principles, including the policy gradient theorem, Bellman operator contractions, and the monotonic improvement bound behind trust-region methods
2. Explain which tabular guarantee each deep RL algorithm compensates for, and the tradeoffs it introduces in bias, variance, or stability
3. Implement REINFORCE, SARSA, DQN and its main variants, A2C, PPO, and a parallelized actor-critic from scratch without an RL library
4. Diagnose failing deep RL runs systematically, separating code bugs from hyperparameter choices and poorly posed environments
5. Design state, action, and reward interfaces for an RL task and justify those choices
6. Run and report deep RL experiments so results are statistically grounded and reproducible
7. Recognize open failure modes such as representational collapse, loss of plasticity, and non-stationarity

## Mathematical Emphasis

Over the semester, students derive or prove:

- **Policy gradients:** score-function estimator, episodic policy gradient theorem, unbiasedness of state-dependent baselines, variance-minimizing baselines, compatible function approximation, and the deterministic policy gradient theorem
- **Operators and fixed points:** &gamma;-contraction of Bellman expectation and optimality operators in sup-norm, fixed-point existence and uniqueness, projected Bellman operators and Baird's counterexample, and contraction of the soft Bellman backup
- **Convergence of sampled updates:** TD learning as stochastic approximation, Robbins-Monro conditions, the ODE method for linear TD, and where those conditions fail under nonlinear approximation
- **Bias in value estimation:** Jensen's inequality and maximization bias, decoupling selection from evaluation in Double DQN, and importance-sampling corrections for prioritized replay
- **Distributional RL:** contraction of the distributional Bellman operator in maximal Wasserstein distance (and why it fails in KL), and quantile regression as 1-Wasserstein minimization
- **Return estimation:** *n*-step returns, &lambda;-returns, forward-backward equivalence, and the bias-variance decomposition of generalized advantage estimation (GAE)
- **Trust regions:** the performance difference lemma, local accuracy of surrogate objectives, TRPO's monotonic improvement bound via total variation and Pinsker's inequality, natural gradients via the Fisher information matrix, and PPO clipping as a first-order approximation
- **Off-policy corrections:** importance sampling variance, per-decision and weighted variants, and V-trace truncation
- **Reward design:** potential-based reward shaping and invariance of the optimal policy

## Conceptual Outline

The material follows the four parts of Graesser & Keng (chapter references in parentheses), followed by a fifth part covering failure modes that have become central since the book was published.

### Part I: Value-Based and Policy-Based Deep RL

1. **From Tabular Guarantees to Function Approximation** *(Ch. 1)*
   - The three learnable objects (&pi;, V/Q, and environment dynamics) and the resulting algorithm taxonomy
   - What changes under function approximation: semi-gradient updates, projected Bellman error, and Baird's counterexample
   - Optimization differences from supervised learning: non-stationary targets, correlated samples, and learner-controlled data distributions
2. **REINFORCE and the Policy Gradient Theorem** *(Ch. 2)*
   - Full derivation of the policy gradient theorem and the score-function / log-derivative estimator
   - Variance reduction: baselines as control variates, proof of unbiasedness for state-dependent baselines, and optimal baselines
   - Entropy regularization, on-policy sampling requirements, and data efficiency limits
3. **SARSA, Bootstrapping, and Stochastic Approximation** *(Ch. 3)*
   - Semi-gradient TD and SARSA with function approximation; Bellman operators as &gamma;-contractions
   - TD as stochastic approximation: Robbins-Monro conditions, the ODE argument, and linear on-policy convergence
   - *n*-step returns, &lambda;-returns, eligibility traces, and the bias-variance tradeoff between Monte Carlo and 1-step TD
4. **Deep Q-Networks and the Deadly Triad** *(Ch. 4)*
   - Off-policy Q-learning with neural networks and the deadly triad (bootstrapping, off-policy data, function approximation)
   - Experience replay for decorrelation and sample reuse; target networks for two-timescale stabilization
   - Practical exploration: &epsilon;-greedy vs. Boltzmann policies and annealing schedules
5. **Improving DQN: Bias, Priority, and Distributions** *(Ch. 5)*
   - Overestimation bias, Double DQN, and dueling network identifiability
   - Prioritized experience replay: sampling bias and importance-sampling corrections
   - Distributional value learning (C51 and quantile regression) and reading Rainbow as a systematic ablation

### Part II: Combined & Parallel Methods

6. **Advantage Actor-Critic** *(Ch. 6)*
   - Combining learned policies and value critics; advantage functions as baselines
   - Deriving generalized advantage estimation (GAE) and analyzing its bias-variance dependence on &lambda;
   - Shared vs. separate backbones, critic loss scaling, and bootstrapping pathologies
7. **Trust Regions and Proximal Policy Optimization** *(Ch. 7)*
   - Performance difference lemma and why unconstrained surrogate updates can degrade the policy
   - TRPO's monotonic improvement bound, KL constraints, and natural gradients via the Fisher matrix
   - PPO's clipped objective as a first-order alternative, what guarantees are traded away, and the implementation details that drive reported performance
8. **Parallelization, Scale, and Throughput** *(Ch. 8)*
   - Synchronous vs. asynchronous collection, vectorized environments, lock-free updates (A3C), and policy lag
   - Distributed actor-learner setups, the resulting off-policy gap, and V-trace truncation
   - Distinguishing sample efficiency from wall-clock efficiency
9. **Synthesis Across Algorithm Families** *(Ch. 9)*
   - Organizing algorithms by what is learned and how updates are formed
   - Maximum-entropy RL, soft policy iteration, and SAC
   - Deterministic policy gradients (DDPG and TD3) and the specific biases addressed by TD3's modifications

### Part III: Making Deep RL Work in Practice

10. **Debugging and Experiment Discipline** *(Ch. 10–11)*
    - Signs of life and a diagnostic checklist across environment, preprocessing, replay memory, losses, and network updates
    - Simplifying algorithms, tasks, and hyperparameters to isolate bugs
    - Spec-driven experiment configs, seed variance, ablations, and reporting interval estimates instead of best-of-*N* curves
11. **Architectures, Representations, and Optimization Pathologies** *(Ch. 12)*
    - Choosing MLPs, CNNs, or recurrent models depending on observability (MDP vs. POMDP)
    - Auxiliary prediction tasks, encoder sharing, and why a value loss alone often learns brittle features
    - RL-specific optimization issues: loss of plasticity, dormant units, feature rank collapse, primacy bias, and interventions (resets, shrink-and-perturb, normalization)
12. **Profiling, Hardware, and Bottlenecks** *(Ch. 13)*
    - Separating environment stepping, network updates, and data transfer budgets
    - Precision, replay buffer memory, batching, and matching hardware setups to algorithm families

### Part IV: Environment Design

13. **States and Actions** *(Ch. 14–15)*
    - Balancing state completeness and complexity; information loss from grayscaling, discretization, and hashing; frame stacking and standardization
    - Action space design: costs of discretizing continuous control, parameterized actions, and hierarchical actions
    - Structured and combinatorial action spaces where sub-actions interact, and separating action validity from action value
14. **Rewards and Transition Functions** *(Ch. 16–17)*
    - Dense vs. sparse rewards, potential-based reward shaping, and optimality invariance
    - Reward hacking and specification gaming as environment-design failures
    - Validating simulator dynamics and analyzing sim-to-real gaps as transition-model error

### Part V: Where Classical Deep RL Breaks

15. **Open Frontiers**
    - Non-stationarity and continual RL when tasks do not reset
    - Offline RL from fixed datasets, and why standard off-policy machinery fails without online collection
    - Temporal abstraction, options, and RL in foundation model post-training (connecting directly to [Contemporary Topics in RL](/teaching/contemporary-topics-rl/))

## Prerequisites

Two main paths into the course are expected: advanced undergraduates continuing from CS 401R, and beginning graduate students with equivalent RL preparation.

**Required:**

- **Reinforcement learning:** [CS 401R](/teaching/intro-reinforcement-learning/) or equivalent (MDPs, value functions, Bellman equations, TD learning, Q-learning, basic policy gradients)
- **Deep learning:** Backpropagation, optimizers, and hands-on experience training neural networks in PyTorch
- **Mathematics:** Multivariable calculus, linear algebra, probability (expectations, conditioning, variance decompositions), and comfort reading and writing proofs
- **Programming:** Strong Python and experience structuring and debugging a nontrivial codebase

**Recommended:**

- Exposure to convex optimization or numerical methods
- Familiarity with experiment tracking and version control

Measure-theoretic probability is not assumed; where technical conditions matter, we state them clearly and flag what is being assumed.

## Course Format & Assessment

- **Lectures (2× weekly, 75 min):** One derivation-focused lecture at the board and one session on implementation and live debugging
- **Implementation Lab (weekly, 90 min):** Build each method from scratch before comparing against reference implementations
- **Derivation Problem Sets (25%):** 5 proof and counterexample sets
- **Implementation Assignments (30%):** 4 from-scratch implementations (REINFORCE with baselines, DQN variants, A2C with GAE, parallel PPO) graded on correctness, reproducibility, and diagnostic write-ups
- **Midterm Exam (15%):** Derivations and algorithm analysis covering Parts I and II
- **Final Project (25%):** Individual or pair reproduction with an original ablation, or a new investigation (honest negative results are welcome)
- **Participation (5%):** Lab and lecture engagement

## Textbooks & Resources

### Primary Textbook
- Graesser & Keng, *Foundations of Deep Reinforcement Learning: Theory and Practice in Python* (Addison-Wesley, 2019)

### Mathematical Supplements
- Sutton & Barto, *Reinforcement Learning: An Introduction* (2nd ed.) — [free online](http://incompleteideas.net/book/the-book-2nd.html)
- Agarwal, Jiang, Kakade & Sun, *Reinforcement Learning: Theory and Algorithms*
- Bertsekas, *Dynamic Programming and Optimal Control*
- Original primary papers paired with each algorithm module

### Software & Tools
- Python 3.10+, PyTorch, Gymnasium
- CleanRL for single-file reference implementations (reviewed after students implement their own)
- Weights & Biases or TensorBoard for experiment tracking
- `rliable` for statistically sound evaluation and interval estimates

## Expected Workload

Plan on roughly 12–15 hours per week (lectures, lab, derivations, implementations, and the final project). Deep RL implementations tend to take longer than expected because subtle bugs often still produce agents that learn partially, requiring careful diagnostics to catch.

## Coming Soon

Problem sets, starter repositories, and lecture notes will be posted once the course is scheduled.

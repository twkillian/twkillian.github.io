---
layout: teaching
title: "Contemporary Topics in Reinforcement Learning"
summary: "A graduate seminar surveying open problems in RL, organized around the hidden assumptions of the classical formulation: given state, fixed agents, stationarity, plasticity, and online data."
order: 6
date: 2026-01-15
status: "Planned"
tags: [Graduate Course, Reinforcement Learning, Seminar, Survey]
---

## Course Overview

A graduate seminar surveying active research questions in reinforcement learning through primary literature. Each module pairs a framing lecture with student-led paper discussions. The aim is to help students situate new papers in the broader landscape, spot which assumptions a paper relaxes, and evaluate whether its empirical and theoretical evidence actually supports its claims.

## Course Description

The classical RL formulation is clean largely because it quietly relies on five assumptions: that the *state* is given to you, that the *agent* and its reward are well-defined, that the *task* stays stationary, that the *learner* retains its ability to keep learning, and that *data* can be collected safely online. Most active research directions in modern RL come from relaxing one or more of these assumptions.

The seminar is organized around that progression. Each unit names a standing assumption, looks at where it breaks down in practice, and surveys the literature built around it: representation learning, agency and temporal abstraction, continual learning and plasticity, offline and risk-sensitive RL, evaluation methodology, and foundation model post-training.

## Relationship to Other Courses

This is a paper-driven survey seminar rather than an algorithm-implementation course. [Introduction to Reinforcement Learning](/teaching/intro-reinforcement-learning/) covers the core formalism and algorithms, while [Advanced Topics in Reinforcement Learning](/teaching/advanced-rl-course/) develops deep RL theory and implementation in depth. Either provides enough background to follow the readings here, though this course assumes a graduate reading load and culminates in an original research project.

## Learning Objectives

By the end of the seminar, students will be able to:

1. Read a contemporary RL paper and identify which standing assumption it relaxes and at what cost
2. Explain how state representation, temporal abstraction, and network plasticity act as bottlenecks in deep RL
3. Situate continual and lifelong RL relative to standard episodic, stationary benchmarks
4. Compare competing formal accounts of agency and evaluate their usefulness in concrete settings
5. Critique empirical claims in RL, including sample sizes, seed variance, benchmark choice, and reproducibility
6. Write a conference-quality peer review of a recent RL paper
7. Formulate and defend an original research question

## Conceptual Outline

The seminar moves through six units, ordered by how early each classical assumption enters the problem formulation and how its breakdown shapes downstream methods.

### Unit I: Framing & Reading Critically

1. **Mapping the Standing Assumptions**
   - The five assumptions of classical RL and how active research subfields map onto relaxing them
   - Reading an RL paper critically: separating the claim, the evidence, the benchmark, and the gaps between them
   - Seminar mechanics: reading responses, paper critiques, and referee reports

### Unit II: Relaxing "The State Is Given"

2. **State Abstraction and Auxiliary Tasks**
   - Classes of state abstraction that preserve optimality vs. those that lose value-relevant structure
   - Auxiliary prediction tasks and general value functions (UNREAL and successors)
   - Why training representations solely through a value loss often underperforms
3. **Predictive and Self-Predictive Representations**
   - Successor representations and successor features: separating dynamics from rewards for transfer (generalized policy improvement)
   - Bisimulation metrics and behavioral equivalence
   - Latent dynamics, self-prediction (SPR, Dreamer-style world models), and preventing representation collapse
4. **Pretrained and Sequence Representations**
   - Using frozen pretrained vision and language encoders as state, and when they outperform end-to-end training
   - Trajectory sequence modeling (Decision Transformer and variants) and what is lost by framing control as conditional generation
   - Evaluating representation-learning claims skeptically

### Unit III: Relaxing "The Agent Is Well-Defined"

5. **Formal Accounts of Agency**
   - Goal-directedness, the intentional stance, causal characterizations of agency, and adaptation under intervention
   - Where the boundary between agent and environment is drawn, and why that choice matters
   - Optimization vs. agency: when intentional language helps and when it misleads
6. **Temporal Abstraction, Skills, and Autonomy**
   - Options, semi-MDPs, and the challenges of learning option terminations (option-critic)
   - Reward-free skill discovery via empowerment, diversity, and mutual-information objectives
   - Intrinsic motivation and exploration beyond coverage heuristics
7. **Agency in Deployed Systems**
   - LLM agents, multi-step tool use, and structured combinatorial action spaces
   - Reward hacking, specification gaming, and proxy misspecification
   - Oversight, monitorability, and interruptibility as system constraints

### Unit IV: Relaxing "The Task Stands Still" and "The Network Keeps Learning"

8. **Non-Stationarity and Continual RL**
   - Formal definitions of continual RL where learning never converges
   - The big-world perspective: capacity-limited agents in large environments, tracking vs. converging, and the discount factor as an implicit horizon
9. **Loss of Plasticity**
   - Separating plasticity loss from overfitting and catastrophic forgetting
   - Diagnostics that standard return curves hide: dormant units, primacy bias, effective feature rank, and gradient churn
   - Interventions and their costs (resets, shrink-and-perturb, normalization, optimizer choices), plus measuring plasticity directly during foundation model post-training
10. **Forgetting, Retention, and Continual Methods**
    - Catastrophic forgetting under learner-generated data distributions
    - Tradeoffs across replay, parameter regularization, modular architectures, and distillation
    - Multi-task and meta-RL as bounded special cases of the stability-plasticity problem

### Unit V: Relaxing "Data Is Cheap and Safe to Collect"

11. **Offline Reinforcement Learning**
    - Distribution shift and extrapolation error on fixed datasets
    - Method families: behavior regularization, conservative value estimation, in-sample updates, and sequence approaches
    - Small-data regimes and whether benchmark rankings hold when dataset sizes shrink
12. **Safety, Risk, and Irreversibility**
    - Constrained MDPs, Lagrangian methods, and risk-sensitive / distributional objectives beyond expected return
    - Dead-ends and irreversibility: identifying states where bad outcomes are already locked in and calibrating pessimism
    - Epistemic vs. aleatoric uncertainty under partial observability
13. **Evaluation, Reproducibility, and Benchmarks**
    - Off-policy evaluation (importance sampling, doubly robust estimators) and the role of confidence intervals
    - Statistical practice with limited seeds: interval estimates and performance profiles
    - Benchmark overfitting and what popular suites implicitly select for

### Unit VI: Frontiers & Domains

14. **RL for Foundation Models**
    - RLHF, reward modeling, RL from verifiable rewards (RLVR), and group-relative baselines (GRPO)
    - Cross-domain generalization of post-training recipes and which findings are domain-specific
    - Verifier uncertainty as partial observability, and compute allocation across rollouts, batch size, and updates
15. **Applied Domains That Push Back**
    - Clinical decision making, robotics and sim-to-real, automated scientific discovery, and large-scale self-play
    - Automatic environment and curriculum design
    - Mapping which assumptions bind hardest in each domain

## Prerequisites

**Required:**

- A prior RL course or equivalent background (MDPs, value functions, Bellman equations, policy gradients, Q-learning)
- Graduate-level machine learning and working familiarity with deep learning
- Probability, linear algebra, and optimization at the graduate ML level
- Proficiency in Python and a deep learning framework

**Recommended:**

- Prior experience implementing a deep RL algorithm
- Some experience writing or reviewing research papers

## Course Format & Assessment

Active attendance and preparation are central to the seminar. Each week combines one framing lecture with one student-led discussion of two to three papers.

- **Reading responses (15%):** Short weekly note before discussion highlighting one claim you buy, one you question, and why
- **Paper presentations (25%):** Leading two discussion sessions over the semester, covering both exposition and critique
- **Referee report (15%):** A full peer review of a recent submission or preprint written to conference standards
- **Research project (40%):** Proposal (5%), written report (25%), and final presentation (10%) on a reproduction with an extension or a new research question
- **Participation (5%):** Regular engagement in paper discussions

## Recommended Resources

### Background References
- Sutton & Barto, *Reinforcement Learning: An Introduction* (2nd ed.) for foundational formalism
- Agarwal, Jiang, Kakade & Sun, *Reinforcement Learning: Theory and Algorithms* for theoretical background
- Graesser & Keng, *Foundations of Deep Reinforcement Learning* for implementation details omitted in papers

### Reading List & Tools
The reading list is assembled fresh each offering around the six units above, pairing foundational papers with recent entries (including papers whose conclusions disagree). Common practical tools include Gymnasium, MinAtar, continual RL suites, D4RL/Minari, CleanRL, and `rliable`.

## Coming Soon

The reading list, presentation schedule, and project guidelines will be posted once the course is scheduled. Suggestions for papers are welcome.

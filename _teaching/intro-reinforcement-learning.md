---
layout: teaching
title: "Introduction to Reinforcement Learning"
summary: "Offered as CS 401R at BYU (Fall 2026). A problem-first introduction to RL that starts from a concrete goal and relaxes data assumptions step by step, introducing formalism as needed."
order: 1
date: 2026-03-01
status: "Offered Fall 2026"
tags: [Undergraduate Course, Reinforcement Learning, Introductory]
---

## Course Overview

Offered as **CS 401R at BYU in Fall 2026**, this is a problem-first introduction to reinforcement learning for second- and third-year undergraduates. Instead of starting with heavy formalism and reaching applications at the end, the course begins with a concrete goal (*you have a model that does something, and you want it to do better*) and gradually relaxes what you can assume about your data. Each relaxation (positives only → negatives → partial rollouts → off-policy data → unobserved state) motivates the next family of methods, and formalism is introduced when it becomes necessary.

## Course Description

Two through-lines organize the semester. The first is the **data-assumption ladder** above. The second is **dynamic programming as a recognition skill**: learning to spot recursive structure (where the best action now depends on the value of where you land next) and formulate problems accordingly. Dynamic programming is introduced informally in Part I, formalized in Week 6, and turned into value and policy iteration in Week 9. The course runs over 16 weeks (~2 lectures per week) with coding assignments and a final project.

## Learning Objectives

Two main outcomes anchor the course:

1. **Dynamic Programming:** recognize and formulate problems with recursive, optimal-substructure properties, and judge when exact dynamic programming versus sampling-based approximation is appropriate.
2. **Reinforcement Learning:** build fluency with both the mathematics of RL and the practical tools needed to solve small real-world problems.

Specifically, by the end of the semester students will be able to:

1. Understand the mathematical foundations of MDPs and RL
2. Formulate problems with recursive structure and choose between exact DP and sampling-based methods
3. Implement core RL algorithms from scratch
4. Judge when RL is a better fit than supervised learning or other ML methods
5. Debug and tune RL algorithms across different environments
6. Critically evaluate RL papers and applications
7. Apply RL techniques to a scoped, small-scale real-world problem

## Course Outline

### Part I: From Imitation to Self-Improvement (Weeks 1–5)

**Week 1: Framing + Mathematical Foundations Through SFT**

- Course philosophy: problem-first vs. formalism-first RL, and the ladder of weakening data assumptions
- Math review (linear algebra, probability, optimization) framed around supervised fine-tuning

**Week 2: Supervised Fine-Tuning as the Base Case**

- Maximum likelihood estimation with ground-truth positives; behavior cloning as MLE over expert demonstrations
- Limits of pure cloning: distribution shift and compounding errors in sequential tasks

**Week 3: Online Imitation**

- DAgger and interactive imitation: closing the loop between the policy's visited states and expert labels
- How the labeling bottleneck motivates learning from negative feedback

**Week 4: Learning From Negative Feedback**

- Why simply flipping the MLE sign is unstable; reward as a scalar weighting of log-likelihood
- Informal derivation of the REINFORCE estimator via the score-function / log-derivative trick

**Week 5: Policy Gradients From Your Own Behavior**

- REINFORCE in full: sampling trajectories, gradient variance, and baselines
- GRPO as a practical group-relative baseline in modern LLM fine-tuning
- Credit assignment and decomposing return recursively (value now = reward now + value of what comes next)

### Part II: When Trajectories Are Incomplete or Stale (Weeks 6–10)

**Week 6: The MDP Formalism (Now Motivated)**

- States, actions, transitions, rewards, discounting, and the Markov property; return and value functions (V<sup>&pi;</sup>, Q<sup>&pi;</sup>)
- Finite vs. infinite horizon; Bellman expectation equations from recursive return

**Week 7: On-Policy Value Learning**

- Partial rollouts and bootstrapping; Monte Carlo vs. Temporal Difference learning; the bias-variance tradeoff
- SARSA and on-policy TD control; using a learned value function as a baseline or critic for policy gradients

**Week 8: Off-Policy Data and Q-Learning**

- Learning from older or external trajectories; concrete differences between on-policy and off-policy learning
- Q-learning as off-policy TD control; the Bellman optimality equation; importance sampling and its variance pitfalls

**Week 9: The Formal Core: Value & Policy Iteration**

- Value iteration and policy iteration; contraction mappings, the Bellman operator, and tabular convergence
- Stochastic approximation of a fixed point: why TD and Q-learning converge (Robbins-Monro conditions)

**Week 10: Function Approximation**

- Moving from tables to parameterized functions (linear features → neural networks) and why tabular guarantees break
- The deadly triad; DQN and its stabilizing mechanisms (target networks, replay buffers)

### Part III: Unifying Theory & Structure (Weeks 11–12)

**Week 11: Actor-Critic and the Policy Gradient Theorem**

- The formal policy gradient theorem, deriving rigorously what REINFORCE approximated
- Advantage functions, A2C, deterministic policy gradients (DDPG), trust regions, and clipping (PPO)
- Method selection: given your data and problem constraints, which algorithm is warranted?

**Week 12: Partial Observability, Models, and Synthesis**

- POMDPs and belief states; connections to sequence models and context in LLMs; model-based RL
- Case study: modern LLM post-training (SFT → reward modeling → RLHF/GRPO) as a walk across the full course ladder

### Part IV: Guest Lectures & Projects (Weeks 13–16)

**Weeks 13–15: Guest Lectures & Project Development**

- Robotics and imitation learning: learning from both successful and failed demonstrations
- LLM post-training: a practitioner's view of RLHF, GRPO, and reward modeling
- Offline RL: the off-policy problem taken to its extreme on fixed datasets
- Model-based RL and planning: learning dynamics and planning (connecting to classical control / LQR)
- In-class project consultations and peer feedback sessions

**Week 16: Final Presentations**

- Student project presentations
- Course wrap-up and future directions

## Prerequisites

**Required:**

- **Programming:** Proficient in Python
- **Mathematics:** Linear algebra (vectors, matrices), probability (random variables, expectations), and calculus (derivatives, gradients)
- **Machine Learning:** Basic ML concepts (supervised learning, neural networks)

**Recommended:**

- Coursework in algorithms and data structures
- Experience with NumPy, PyTorch, or TensorFlow
- Exposure to optimization methods

## Course Format

- **Lectures (2× per week, 75 min):** Mix of theory, worked examples, live coding, and discussion
- **Lab Sessions (weekly, 90 min):** Guided implementation exercises, debugging practice, and project office hours
- **Programming Assignments (5):** Implement core RL algorithms, run them on provided environments, and analyze results
- **Final Project (teams of 2–3):** Propose an RL application, implement and evaluate a solution, and deliver a report and presentation

## Assessment

- **Programming Assignments (40%):** 5 assignments, 8% each
- **Midterm Exam (20%):** Covering Weeks 1–7
- **Final Project (30%):** Report (20%) + Presentation (10%)
- **Participation (10%):** Class engagement and lab attendance

## Textbooks & Resources

### Primary Textbook
- Sutton & Barto, *Reinforcement Learning: An Introduction* (2nd ed.) — [free online](http://incompleteideas.net/book/the-book-2nd.html)

### Supplementary Resources
- OpenAI Spinning Up in Deep RL
- DeepMind x UCL RL Lecture Series
- Selected research papers on key topics

### Software & Tools
- Python 3.10+, Gymnasium, PyTorch, and Weights & Biases (for experiment tracking)

## Course Policies

- **Collaboration:** Discuss assignment concepts with classmates, but write your own code. Full collaboration is encouraged within project teams; exams are individual work.
- **Late Work:** Assignments carry a 20% penalty per day late (up to 3 days). Final project presentations happen at the scheduled time.
- **Academic Integrity:** Cite all external resources and code, and do not share solutions with other students.

## Expected Workload

- Lectures: 2.5 hours/week
- Lab sessions: 1.5 hours/week
- Assignments: 5–8 hours/week
- Project: 10–15 hours/week (final 3 weeks)
- **Total:** ~10–12 hours/week

## Materials

Assignment specifications, starter code, and lecture slides are shared with enrolled students on the course website.

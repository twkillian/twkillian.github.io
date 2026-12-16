---
layout: research
title: "Fundamental Reinforcement Learning"
order: 1
date: 2026-08-01
status: "Ongoing"
summary: "Methodological work on offline RL and sequential decision making: irreversibility, delayed credit assignment, partial observability, and structured action spaces."
tags: [Reinforcement Learning, Offline RL, Credit Assignment, Uncertainty]
---

## Overview

Methodological work on the structural properties that separate deployed sequential decision problems from standard benchmarks: delayed feedback, partial observability, action spaces too large to enumerate, fixed datasets that record only prior decisions, and state transitions that cannot be reversed.

## Themes

- **Dead-ends and irreversibility:** identifying states from which a poor outcome is already determined, relating irreversibility to loss of influence and rare catastrophe, and establishing where pessimism toward unobserved actions is justified.
- **Credit assignment under delay:** testing whether delay thresholds exist beyond which learning breaks down, and how delay biases training signals across decisions.
- **Uncertainty and partial observability:** estimating value uncertainty from a single network over sampled completions of an incomplete observation, rather than relying on ensembles.
- **Action spaces and structure:** modeling sub-action dependencies in combinatorial spaces, learning action validity separately from action value, and quantifying the cost of discretizing continuous control.
- **Data and sample efficiency:** checking whether offline RL method rankings hold as dataset sizes drop below standard benchmark conventions.
- **Transfer and shared experience:** testing which representations of experience survive mismatch across agents or tasks (transitions, successor features, options, or learned structural priors).
- **Environment design:** automatic curriculum generation using learned models of environment validity instead of hand-specified mutation rules.

## Relevant prior work

<div class="prior-work-item">
  <div class="prior-work-title"><strong>Robust and Efficient Transfer Learning with Hidden Parameter Markov Decision Processes</strong> &middot; NeurIPS 2017 (also AAAI 2017)</div>
  <p class="prior-work-desc"><strong>Killian</strong>, Daulton, Konidaris, Doshi-Velez. Models families of related tasks through latent parameters governing their dynamics, enabling policy transfer across instances that differ in dynamics but not in task.</p>
  <div class="prior-work-links">
    <a href="/papers/KillianDaultonKonidarisFDV2017.pdf" class="pub-link">Paper</a>
    <a href="https://github.com/dtak/hip-mdp-public" class="pub-link">Code</a>
    <a href="/talks/hip-mdp_NIPS17oral.pdf" class="pub-link">Slides</a>
    <a href="https://www.facebook.com/nipsfoundation/videos/1554741347950432/" class="pub-link">Talk</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>Optimization Methods for Interpretable Differentiable Decision Trees Applied to Reinforcement Learning</strong> &middot; AISTATS 2020</div>
  <p class="prior-work-desc">Silva, <strong>Killian</strong>, Rodriguez Jimenez, Son, Gombolay. Gradient-trainable decision trees as RL policies, retaining inspectable structure.</p>
  <div class="prior-work-links">
    <a href="/papers/SilvaKillianJimenezSonGombolayAISTATS_2020.pdf" class="pub-link">Paper</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>Direct Policy Transfer with Hidden Parameter Markov Decision Processes</strong> &middot; Lifelong Learning Workshop, FAIM 2018</div>
  <p class="prior-work-desc">Yao, <strong>Killian</strong>, Konidaris, Doshi-Velez. Transfers policies directly across task instances given estimated latent parameters, without per-instance relearning.</p>
  <div class="prior-work-links">
    <a href="/papers/YaoKillianKonidarisFDV2018_ICML.pdf" class="pub-link">Paper</a>
    <a href="/papers/YaoKillianKonidarisFDV2018_ICML_oral.pdf" class="pub-link">Slides</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>Robust Autonomy Emerges from Self-Play</strong> &middot; ICML 2025</div>
  <p class="prior-work-desc">Cusumano-Towner et al., incl. <strong>Killian</strong>. Large-scale self-play with randomization over agent physical and behavioral characteristics, producing robust driving policies in simulation.</p>
  <div class="prior-work-links">
    <a href="https://arxiv.org/abs/2502.03349" class="pub-link">Paper</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>BraVE: Offline Reinforcement Learning for Discrete Combinatorial Action Spaces</strong> &middot; NeurIPS 2025</div>
  <p class="prior-work-desc">Landers, <strong>Killian</strong>, Barnes, Hartvigsen, Doryab. Tree-structured traversal captures sub-action dependencies while evaluating a linear number of joint actions, improving on prior methods by up to 20&times;.</p>
  <div class="prior-work-links">
    <a href="/papers/BraVE_LandersKillianBarnesHartvigsenDoryab_NeurIPS25.pdf" class="pub-link">Paper</a>
    <a href="https://github.com/matthewlanders/BraVE" class="pub-link">Code</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>Improving and Accelerating Offline RL in Large Discrete Action Spaces with Structured Policy Initialization</strong> &middot; ICLR 2026</div>
  <p class="prior-work-desc">Landers, <strong>Killian</strong>, Hartvigsen, Doryab. SPIN pretrains an action structure model on valid action patterns, then trains lightweight control heads: up to 39% higher reward and up to 12.8&times; faster convergence.</p>
  <div class="prior-work-links">
    <a href="/papers/SPIN_LandersKillianHartvigsenDoryab_ICLR26.pdf" class="pub-link">Paper</a>
    <a href="https://github.com/matthewlanders/SPIN" class="pub-link">Code</a>
  </div>
</div>

<p class="prior-work-note">
  Also relevant: <a href="https://arxiv.org/abs/2505.12109">SAINT</a>, modeling joint actions as unordered sets via self-attention, and <a href="/papers/KillianZhangHartvigsenAmini_2023IMLH.pdf">continuous-time evidential distributions</a> for uncertainty over irregularly sampled observations.
</p>

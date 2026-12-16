---
layout: research
title: "Foundation Model Post-Training and Reasoning"
order: 3
date: 2026-07-01
status: "Ongoing"
summary: "RL for foundation model reasoning: cross-domain generalization, compute allocation, post-training dynamics, distillation, and structured agentic actions."
tags: [Foundation Models, Post-training, Reasoning, RL for LLMs]
---

## Overview

Reinforcement learning applied to foundation model reasoning, with a focus on which post-training recipes generalize across domains, how RL changes a model's capacity for further learning, and how to allocate a fixed compute budget across an RL run.

## Themes

- **Post-training dynamics:** measuring loss of plasticity during RL post-training directly rather than relying on proxy symptoms like entropy collapse or degraded pass@k.
- **Distillation and specialization:** multi-teacher on-policy distillation across model families and scales, and decomposing models into domain specialists for recombination.
- **Uncertainty in the training signal:** formulating RLVR as partially observed, where neither reasoning validity nor verifier correctness is directly observable to the model.
- **Structured actions in agentic settings:** treating tool-call sequences as combinatorial action spaces and learning valid call structure from interaction logs.
- **Efficiency and oversight:** treating reasoning length and monitorability as explicit training objectives.

## Relevant prior work

<div class="prior-work-item">
  <div class="prior-work-title"><strong>Revisiting Reinforcement Learning for LLM Reasoning from A Cross-Domain Perspective</strong> &middot; NeurIPS 2025</div>
  <p class="prior-work-desc">Cheng et al., incl. <strong>Killian</strong>. Guru, an RL reasoning corpus spanning math, code, science, logic, simulation, and tabular reasoning, showing that several widely accepted findings in LLM RL are domain-specific.</p>
  <div class="prior-work-links">
    <a href="https://arxiv.org/abs/2506.14965" class="pub-link">Paper</a>
    <a href="https://guru-reasoning.github.io/" class="pub-link">Website</a>
    <a href="https://github.com/LLM360/Reasoning360" class="pub-link">Code</a>
    <a href="https://huggingface.co/datasets/LLM360/guru-RL-92k" class="pub-link">Data</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>IsoCompute Playbook: Optimally Scaling Sampling Compute for LLM RL</strong> &middot; ICML 2026</div>
  <p class="prior-work-desc">Cheng et al., incl. <strong>Killian</strong>. Scaling laws for allocating compute across parallel rollouts, problem batch size, and update steps, showing parallel rollouts per problem drive both quality on easy tasks and coverage on hard ones.</p>
  <div class="prior-work-links">
    <a href="https://compute-optimal-rl-llm-scaling.github.io/" class="pub-link">Website</a>
    <a href="https://arxiv.org/abs/2603.12151" class="pub-link">Paper</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>K2-Think: A Parameter-Efficient Reasoning System</strong> &middot; MBZUAI IFM Technical Report, 2025</div>
  <p class="prior-work-desc">Cheng et al., incl. <strong>Killian</strong>. A 32B reasoning system pairing long chain-of-thought training with test-time compute, competitive with much larger models on math, code, and science.</p>
  <div class="prior-work-links">
    <a href="https://www.k2think.ai/" class="pub-link">Website</a>
    <a href="https://arxiv.org/abs/2509.07604" class="pub-link">Paper</a>
    <a href="https://huggingface.co/LLM360/K2-Think" class="pub-link">Models</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>From Reasoning Traces to Reusable Modules</strong> &middot; ICML 2026</div>
  <p class="prior-work-desc">Kong et al., incl. <strong>Killian</strong>. Theoretical and empirical account of compositional generalization under RL: exploration provides the coverage needed to identify latent structure in reasoning traces, and training on compound traces generalizes better than training on isolated modules.</p>
  <div class="prior-work-links">
    <a href="/publications/" class="pub-link">Details</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>K2-V2: A 360-Open, Reasoning-Enhanced LLM</strong> &middot; MBZUAI IFM Technical Report, 2025</div>
  <p class="prior-work-desc">K2 Team, Institute of Foundation Models. A 360B-parameter reasoning-focused base model released with its full training history and data.</p>
  <div class="prior-work-links">
    <a href="https://ifm.ai/k2/" class="pub-link">Website</a>
    <a href="https://www.llm360.ai/reports/K2_V2_report.pdf" class="pub-link">Report</a>
    <a href="https://huggingface.co/datasets/LLM360/TxT360" class="pub-link">Data</a>
  </div>
</div>

<p class="prior-work-note">
  Also relevant: <a href="https://arxiv.org/abs/2510.10168">PALU</a> on concision as a Lagrangian trade-off between length and accuracy, <a href="https://arxiv.org/abs/2605.07021">Behavior Cue Reasoning</a> on monitorable reasoning, <a href="https://arxiv.org/abs/2605.30651">LARK</a> on trajectory selection for distillation by student learnability, and <a href="https://arxiv.org/abs/2605.22138">SR&sup2;AM</a> on self-regulated simulative planning.
</p>

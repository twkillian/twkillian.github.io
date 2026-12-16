---
layout: research
title: "Scientific Discovery and Other Applications"
order: 4
date: 2026-06-15
status: "Ongoing"
summary: "Sequential decision making for automated experimentation: embodied scientific reasoning, unresolved experimental outcomes, and simulator-backed synthetic data."
tags: [Scientific Discovery, Embodied Agents, Applications, Synthetic Data]
---

## Overview

Applying sequential decision making to automated experimentation and related settings where actions consume material irreversibly, instruments drift, and prior outcomes resolve only after the next decision has to be made. Connected to work in the AI Research organization at Lila Sciences.

## Themes

- **Embodied scientific reasoning:** extending text-based scientific reasoning benchmarks to the full experimental loop (hypothesis formation, execution, and interpretation under partial observability).
- **Decisions with unresolved outcomes:** selecting the next experiment while earlier runs remain pending, and learning from incomplete outcome records.
- **Synthetic data for underrepresented situations:** generating training data from simulators for rare configurations while measuring transfer to real experimental data.

## Relevant prior work

<div class="prior-work-item">
  <div class="prior-work-title"><strong>Robust Autonomy Emerges from Self-Play</strong> &middot; ICML 2025</div>
  <p class="prior-work-desc">Cusumano-Towner et al., incl. <strong>Killian</strong>. Self-play in a massively parallel simulator with randomization over agent physical and behavioral characteristics, relevant to understanding what simulated experience can substitute for.</p>
  <div class="prior-work-links">
    <a href="https://arxiv.org/abs/2502.03349" class="pub-link">Paper</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>Efficient Agentic Reasoning Through Self-Regulated Simulative Planning</strong> &middot; 2026</div>
  <p class="prior-work-desc">Deng et al., incl. <strong>Killian</strong>. SR&sup2;AM decomposes agent decision making into simulative reasoning via world-model prediction, self-regulation over when to plan, and reactive execution, matching larger models with 25.8&ndash;95.3% fewer reasoning tokens.</p>
  <div class="prior-work-links">
    <a href="https://arxiv.org/abs/2605.22138" class="pub-link">Paper</a>
    <a href="https://github.com/sailing-lab/sr2am" class="pub-link">Code</a>
  </div>
</div>

<p class="prior-work-note">
  Methods for this area draw substantially on the <a href="/research/fundamental-rl/">fundamental RL</a> and <a href="/research/foundation-model-post-training/">foundation model post-training</a> directions.
</p>

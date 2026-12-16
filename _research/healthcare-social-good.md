---
layout: research
title: "Healthcare and Social Good"
card_title: "Healthcare and<br>Social Good"
order: 2
date: 2026-07-15
status: "Ongoing"
summary: "Offline sequential decision making on observational clinical data: dead-end identification, treatment disparities, cross-site transfer, and irregular time-series uncertainty."
tags: [Healthcare, Offline RL, Equity, Causal Inference]
---

## Overview

Applied sequential decision making on observational health data, where records are confounded by prior clinical decisions, observations arrive irregularly, outcomes are delayed, patient populations differ across sites, and some clinical trajectories cannot be reversed.

## Themes

- **Dead-ends and irreversibility in clinical data:** identifying states and treatments to avoid from negative outcomes, and testing whether those methods hold in pediatric cohorts with faster physiology, weight-based dosing, and smaller sample sizes.
- **Equity and fairness:** distinguishing treatment differences driven by physiology, clinician bias, or resource constraints, and preventing learned policies from reproducing disparities.
- **Transfer across populations and sites:** grounding policy transfer in counterfactual reasoning rather than distributional similarity, and sharing learned structure across sites without sharing patient data.
- **Uncertainty over irregular observations:** calibrated estimates that widen naturally as time since the last measurement grows.
- **Sequential allocation beyond the clinic:** formulating humanitarian aid allocation as a sequential decision problem with delayed outcomes.

## Relevant prior work

<div class="prior-work-item">
  <div class="prior-work-title"><strong>Medical Dead-ends and Learning to Identify High-Risk States and Treatments</strong> &middot; NeurIPS 2021</div>
  <p class="prior-work-desc">Fatemi, <strong>Killian</strong>, Subramanian, Ghassemi. Uses negative outcomes in data-constrained offline settings to identify behaviors to avoid, separating value estimation over failure and success signals.</p>
  <div class="prior-work-links">
    <a href="/papers/FatemiKillianSubramanianGhassemi_2021NeurIPS.pdf" class="pub-link">Paper</a>
    <a href="https://github.com/microsoft/med-deadend" class="pub-link">Code</a>
    <a href="https://www.microsoft.com/en-us/research/blog/using-reinforcement-learning-to-identify-high-risk-states-and-treatments-in-healthcare/" class="pub-link">MSR Blog</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>An Empirical Study of Representation Learning for Reinforcement Learning in Healthcare</strong> &middot; ML4H, NeurIPS 2020</div>
  <p class="prior-work-desc"><strong>Killian</strong>, Zhang, Subramanian, Fatemi, Ghassemi. Systematic comparison of patient state representations for offline RL and their downstream impact on learned policies.</p>
  <div class="prior-work-links">
    <a href="/papers/KillianZhangSubramanianFatemiGhassemi_2020ML4H.pdf" class="pub-link">Paper</a>
    <a href="https://github.com/MLforHealth/rl_representations/" class="pub-link">Code</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>Counterfactually Guided Policy Transfer in Clinical Settings</strong> &middot; CHIL 2022</div>
  <p class="prior-work-desc"><strong>Killian</strong>, Ghassemi, Joshi. Combines causal inference with offline RL to support policy transfer between patient populations via counterfactual estimation.</p>
  <div class="prior-work-links">
    <a href="/papers/KillianGhassemiJoshi_2022CHIL.pdf" class="pub-link">Paper</a>
    <a href="/papers/KillianGhassemiJoshi_2022CHIL_poster.pdf" class="pub-link">Poster</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>Multiple Sclerosis Severity Classification From Clinical Text</strong> &middot; Clinical NLP Workshop, 2020</div>
  <p class="prior-work-desc">D'Costa, Denkovski, Malyska, Moon, Rufino, Yang, <strong>Killian</strong>, Ghassemi. Severity estimation from clinical notes alongside a released domain-specific language model.</p>
  <div class="prior-work-links">
    <a href="/papers/MSBERT_dCostaDenkovskiMalyskaMoonRufinoYangKillianGhassemiClinicalNLP_2020.pdf" class="pub-link">Paper</a>
    <a href="https://huggingface.co/NLP4H/ms_bert" class="pub-link">Model</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>Risk Sensitive Dead-end Identification in Safety-Critical Offline Reinforcement Learning</strong> &middot; TMLR 2023</div>
  <p class="prior-work-desc"><strong>Killian</strong>, Parbhoo, Ghassemi. Applies distributional RL to dead-end discovery, providing earlier identification with tunable risk tolerance.</p>
  <div class="prior-work-links">
    <a href="/papers/KillianParbhooGhassemi_2023TMLR.pdf" class="pub-link">Paper</a>
    <a href="https://openreview.net/forum?id=oKlEOT83gI" class="pub-link">Forum</a>
    <a href="https://github.com/MLforHealth/DistDeD" class="pub-link">Code</a>
  </div>
</div>

<div class="prior-work-item">
  <div class="prior-work-title"><strong>Clinically Motivated Sequential Decision Making Under Uncertainty in Offline Settings</strong> &middot; PhD Thesis, University of Toronto, 2024</div>
  <p class="prior-work-desc"><strong>Killian</strong>. Modeling decisions for deriving actionable insight from sequentially observed healthcare data.</p>
  <div class="prior-work-links">
    <a href="https://utoronto.scholaris.ca/items/dba5032c-47a8-4ed2-9cb3-2cbf90d26e11" class="pub-link">Thesis</a>
  </div>
</div>

<p class="prior-work-note">
  Also relevant: <a href="/publications/">Identifying Disparities in Sepsis Treatment using Inverse Reinforcement Learning</a> (Jeong, <strong>Killian</strong>, Kanjilal, Nayak, Ghassemi; NeurIPS workshops 2022) and <a href="/papers/KillianZhangHartvigsenAmini_2023IMLH.pdf">Continuous Time Evidential Distributions for Irregular Time Series</a>.
</p>

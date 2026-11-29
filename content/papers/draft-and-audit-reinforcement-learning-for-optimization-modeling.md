---
paperPDF: "https://raw.githubusercontent.com/mlresearch/v306/main/assets/min26g/min26g.pdf"
weight: 13
title: "Draft-and-Audit Reinforcement Learning for Optimization Modeling"
date: 2026-04-30T12:17:00-04:00
conference: true
author:
  - "Zeping Min"
  - "Weihang Xu"
  - "Zhengzhong Ricky You"
  - "Wotao Yin"
  - "Xinshang Wang"
journal: "ICML 2026"
summary: >-
  Natural language to optimization requires translating unstructured text into
  executable mathematical models. Beyond simple syntax errors, this task suffers
  from silent modeling failures, where incorrect formulations execute
  successfully but yield invalid results. We propose Draft-and-Audit RL
  (DA-RL), a framework that learns optimization modeling as a two-step iterative
  workflow.
tags:
  - "reinforcement learning"
  - "optimization modeling"
  - "large language models"
  - "ICML"
listFigure: "/publication-figures/draft-and-audit-pipeline.png"
listFigureAlt: "Draft-and-Audit RL pipeline overview"
---

*Proceedings of the 43rd International Conference on Machine Learning (ICML 2026)*, PMLR 306, 2026.

- Official ICML page: [paper](https://icml.cc/virtual/2026/poster/66426)

Natural language to optimization requires translating unstructured text into executable mathematical models. Beyond simple syntax errors, this task suffers from silent modeling failures, where incorrect formulations execute successfully but yield invalid results. We propose Draft-and-Audit RL (DA-RL), a framework that learns optimization modeling as a two-step iterative workflow. Unlike inference-time scaffolds that rely on intermediate solver feedback to guide repairs, DA-RL optimizes a shared-parameter policy using terminal-only verification: the model is rewarded solely based on the execution of the final audited program. This constraint forces the model to internalize rubric-guided revision as a learned capability and encourages the emergence of cross-turn synergy, where the policy learns to generate drafts that are structurally amenable to self-correction.

<!--more-->

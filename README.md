# Agentic Robotics: A Survey

A literature companion to **Agentic Robotics: A Survey**, organized around four connected functional perspectives: perception and state representation; action spaces and embodied interfaces; decision-making, planning and coordination; and feedback, recovery and capability improvement.

These perspectives overlap. A method may appear in multiple sections when it contributes different functions; the organization does not prescribe separate modules or a fixed execution sequence.

> **Current scope:** The chapter and subsection outline is in place. Literature entries are populated for Chapters 7 and 8; the remaining chapters contain headings only. Entries follow the current manuscript bibliography.

## Table of Contents

- [1. Introduction](#chapter-1)
- [2. Background: Robot Autonomy, Foundation Models, and Embodied Interfaces](#chapter-2)
  - [2.1. Foundations of Robot Autonomy](#chapter-2-1)
  - [2.2. Foundation Models and Robot Capabilities](#chapter-2-2)
  - [2.3. Embodied Interfaces and Execution Mechanisms](#chapter-2-3)
- [3. A Systems Framework for Agentic Robotics](#chapter-3)
  - [3.1. Defining Agentic Robotics](#chapter-3-1)
  - [3.2. Functional Organization](#chapter-3-2)
  - [3.3. System Interactions and Comparative Analysis](#chapter-3-3)
- [4. Perception and State Representation](#chapter-4)
  - [4.1. Open-Vocabulary Scene Representations](#chapter-4-1)
  - [4.2. Task-Relevant State Selection and Updating](#chapter-4-2)
  - [4.3. Temporal Context and Embodied Memory](#chapter-4-3)
- [5. Action Spaces and Embodied Interfaces](#chapter-5)
  - [5.1. Action Abstraction and Representation](#chapter-5-1)
  - [5.2. Programmatic, Tool, and Visual Interfaces](#chapter-5-2)
  - [5.3. Spatial Grounding and Physical Feasibility](#chapter-5-3)
  - [5.4. Information-Gathering and Assistance Actions](#chapter-5-4)
- [6. Agentic Decision-Making, Planning and Coordination](#chapter-6)
  - [6.1. Action Proposal and Selection](#chapter-6-1)
  - [6.2. Task Planning and Execution Coordination](#chapter-6-2)
  - [6.3. World Models and Predictive Action Evaluation](#chapter-6-3)
  - [6.4. Summary and Open Questions](#chapter-6-4)
- [7. Agentic Feedback, Recovery and Capability Improvement](#chapter-7)
  - [7.1. Semantic Feedback and Outcome Evaluation](#chapter-7-1)
  - [7.2. Closed-Loop Correction and Recovery](#chapter-7-2)
  - [7.3. Experience-Driven Adaptation and Learning](#chapter-7-3)
  - [7.4. Learning Harnesses and Recursive Self-Improvement](#chapter-7-4)
- [8. Benchmarks and Evaluation](#chapter-8)
  - [8.1. Perception and State Representation](#chapter-8-1)
  - [8.2. Action and Embodied Interaction](#chapter-8-2)
  - [8.3. Decision-Making, Planning and Coordination](#chapter-8-3)
  - [8.4. Feedback, Recovery and Capability Improvement](#chapter-8-4)
- [9. Challenges and Future Directions](#chapter-9)
- [10. Conclusion](#chapter-10)

<a id="chapter-1"></a>

## 1. Introduction

<a id="chapter-2"></a>

## 2. Background: Robot Autonomy, Foundation Models, and Embodied Interfaces

<a id="chapter-2-1"></a>

### 2.1. Foundations of Robot Autonomy

<a id="chapter-2-2"></a>

### 2.2. Foundation Models and Robot Capabilities

<a id="chapter-2-3"></a>

### 2.3. Embodied Interfaces and Execution Mechanisms

<a id="chapter-3"></a>

## 3. A Systems Framework for Agentic Robotics

<a id="chapter-3-1"></a>

### 3.1. Defining Agentic Robotics

<a id="chapter-3-2"></a>

### 3.2. Functional Organization

<a id="chapter-3-3"></a>

### 3.3. System Interactions and Comparative Analysis

<a id="chapter-4"></a>

## 4. Perception and State Representation

<a id="chapter-4-1"></a>

### 4.1. Open-Vocabulary Scene Representations

<a id="chapter-4-2"></a>

### 4.2. Task-Relevant State Selection and Updating

<a id="chapter-4-3"></a>

### 4.3. Temporal Context and Embodied Memory

<a id="chapter-5"></a>

## 5. Action Spaces and Embodied Interfaces

<a id="chapter-5-1"></a>

### 5.1. Action Abstraction and Representation

<a id="chapter-5-2"></a>

### 5.2. Programmatic, Tool, and Visual Interfaces

<a id="chapter-5-3"></a>

### 5.3. Spatial Grounding and Physical Feasibility

<a id="chapter-5-4"></a>

### 5.4. Information-Gathering and Assistance Actions

<a id="chapter-6"></a>

## 6. Agentic Decision-Making, Planning and Coordination

<a id="chapter-6-1"></a>

### 6.1. Action Proposal and Selection

<a id="chapter-6-2"></a>

### 6.2. Task Planning and Execution Coordination

<a id="chapter-6-3"></a>

### 6.3. World Models and Predictive Action Evaluation

<a id="chapter-6-4"></a>

### 6.4. Summary and Open Questions

<a id="chapter-7"></a>

## 7. Agentic Feedback, Recovery and Capability Improvement

From interpreting execution outcomes to recovering tasks, retaining useful experience, and organizing further improvement.

**Chapter foundations**

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Deliberation for autonomous robots: A survey<br><sub>Classical autonomy foundation</sub> | Artificial Intelligence / 2017 | [DOI](https://doi.org/10.1016/j.artint.2014.11.003) |
| Inner monologue: Embodied reasoning through planning with language models | arXiv / 2022 | [Paper](https://arxiv.org/abs/2207.05608) |
| Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections (DROC) | arXiv / 2023 | [Paper](https://arxiv.org/abs/2311.10678) |

<a id="chapter-7-1"></a>

### 7.1 Semantic Feedback and Outcome Evaluation

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Inner monologue: Embodied reasoning through planning with language models | arXiv / 2022 | [Paper](https://arxiv.org/abs/2207.05608) |
| Manipulate-Anything: Automating Real-World Robots using Vision-Language Models | arXiv / 2024 | [Paper](https://arxiv.org/abs/2406.18915) |
| Towards the Harness of Embodied Agents (Thea) | arXiv / 2026 | [Paper](https://arxiv.org/abs/2608.11246) |
| LIV: Language-Image Representations and Rewards for Robotic Control<br><sub>Enabling representation / reward method</sub> | ICML / 2023 | [Paper](https://proceedings.mlr.press/v202/ma23b.html) |
| RoboCLIP: One Demonstration is Enough to Learn Robot Policies<br><sub>Enabling reward method</sub> | arXiv / 2023 | [Paper](https://arxiv.org/abs/2310.07899) |
| Vision Language Models are In-Context Value Learners (GVL)<br><sub>Enabling progress evaluator</sub> | ICLR / 2025 | [Paper](https://openreview.net/forum?id=friHAl5ofG) |
| RL-VLM-F: Reinforcement Learning from Vision Language Foundation Model Feedback<br><sub>Enabling reward-learning method</sub> | arXiv / 2024 | [Paper](https://arxiv.org/abs/2402.03681) |
| Real-World Offline Reinforcement Learning from Vision Language Model Feedback (Offline RL-VLM-F)<br><sub>Enabling reward-learning method</sub> | arXiv / 2024 | [Paper](https://arxiv.org/abs/2411.05273) |
| RoboReward: General-Purpose Vision-Language Reward Models for Robotics<br><sub>Enabling reward model</sub> | arXiv / 2026 | [Paper](https://arxiv.org/abs/2601.00675) |
| Robometer: Scaling General-Purpose Robotic Reward Models via Trajectory Comparisons<br><sub>Enabling reward model</sub> | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.02115) |

<a id="chapter-7-2"></a>

### 7.2 Closed-Loop Correction and Recovery

| Paper | Venue / Year | Links |
| --- | --- | --- |
| REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction | arXiv / 2023 | [Paper](https://arxiv.org/abs/2306.15724) |
| AHA: A Vision-Language-Model for Detecting and Reasoning Over Failures in Robotic Manipulation | arXiv / 2024 | [Paper](https://arxiv.org/abs/2410.00371) |
| Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections (DROC) | arXiv / 2023 | [Paper](https://arxiv.org/abs/2311.10678) |
| ASPIRE: Agentic /Skills Discovery for Robotics | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.00272) |
| RACER: Rich Language-Guided Failure Recovery Policies for Imitation Learning | arXiv / 2024 | [Paper](https://arxiv.org/abs/2409.14674) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation (CaP-Agent0) | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.22435) |
| Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.08448) |
| CheckVLA: Execution-Time Verification with Action-Conditioned World Model for Long-Horizon Mobile Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.26789) |

<a id="chapter-7-3"></a>

### 7.3 Experience-Driven Adaptation and Learning

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections (DROC) | arXiv / 2023 | [Paper](https://arxiv.org/abs/2311.10678) |
| ASPIRE: Agentic /Skills Discovery for Robotics | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.00272) |
| Playful Agentic Robot Learning (RATs) | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.19419) |
| Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.08448) |
| Scaling Up and Distilling Down: Language-Guided Robot Skill Acquisition | arXiv / 2023 | [Paper](https://arxiv.org/abs/2307.14535) |
| RoboCat: A Self-Improving Generalist Agent for Robotic Manipulation | arXiv / 2023 | [Paper](https://arxiv.org/abs/2306.11706) |
| Visual Verification Enables Inference-time Steering and Autonomous Policy Improvement (VERITAS) | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.18247) |
| Bootstrap Your Own Skills: Learning to Solve New Tasks with Large Language Model Guidance (BOSS) | arXiv / 2023 | [Paper](https://arxiv.org/abs/2310.10021) |
| ReWiND: Language-Guided Rewards Teach Robot Policies without New Demonstrations | arXiv / 2025 | [Paper](https://arxiv.org/abs/2505.10911) |
| Precise and Dexterous Robotic Manipulation via Human-in-the-Loop Reinforcement Learning (HIL-SERL)<br><sub>Human-assisted learning method</sub> | arXiv / 2024 | [Paper](https://arxiv.org/abs/2410.21845) |
| π*₀.₆: a VLA That Learns From Experience (RECAP) | arXiv / 2025 | [Paper](https://arxiv.org/abs/2511.14759) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation (CaP-RL) | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.22435) |
| VLAW: Iterative Co-Improvement of Vision-Language-Action Policy and World Model | arXiv / 2026 | [Paper](https://arxiv.org/abs/2602.12063) |
| A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning (DAgger)<br><sub>Foundational imitation-learning method</sub> | AISTATS / 2011 | [Paper](https://proceedings.mlr.press/v15/ross11a.html) |
| HG-DAgger: Interactive Imitation Learning with Human Experts<br><sub>Foundational imitation-learning method</sub> | arXiv / 2018 | [Paper](https://arxiv.org/abs/1810.02890) |
| ThriftyDAgger: Budget-Aware Novelty and Risk Gating for Interactive Imitation Learning<br><sub>Foundational imitation-learning method</sub> | arXiv / 2021 | [Paper](https://arxiv.org/abs/2109.08273) |
| Efficient Online Reinforcement Learning with Offline Data (RLPD)<br><sub>Foundational RL method</sub> | arXiv / 2023 | [Paper](https://arxiv.org/abs/2302.02948) |
| ETA: A New Agentic Paradigm for Embodied Tasks (OpenETA) | arXiv / 2026 | [Paper](https://arxiv.org/abs/2608.03924) |

<a id="chapter-7-4"></a>

### 7.4 Learning Harnesses and Recursive Self-Improvement

| Paper | Venue / Year | Links |
| --- | --- | --- |
| AutoRT: Embodied foundation models for large scale orchestration of robotic agents | arXiv / 2024 | [Paper](https://arxiv.org/abs/2401.12963) |
| Playful Agentic Robot Learning (RATs) | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.19419) |
| Robot Fine-Tuning Made Easy: Pre-Training Rewards and Policies for Autonomous Real-World Reinforcement Learning (RoboFuME) | arXiv / 2023 | [Paper](https://arxiv.org/abs/2310.15145) |
| RoboClaw: An Agentic Framework for Scalable Long-Horizon Robotic Tasks | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.11558) |
| Eureka: Human-Level Reward Design via Coding Large Language Models | arXiv / 2023 | [Paper](https://arxiv.org/abs/2310.12931) |
| DrEureka: Language Model Guided Sim-To-Real Transfer | arXiv / 2024 | [Paper](https://arxiv.org/abs/2406.01967) |
| HARBOR: A Harness Framework for Agentic Robot Reinforcement Learning | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.08610) |
| ENPIRE: Agentic Robot Policy Self-Improvement in the Real World | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.19980) |
| ASPIRE: Agentic /Skills Discovery for Robotics | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.00272) |
| Bootstrap Your Own Skills: Learning to Solve New Tasks with Large Language Model Guidance (BOSS) | arXiv / 2023 | [Paper](https://arxiv.org/abs/2310.10021) |
| Leave no Trace: Learning to Reset for Safe and Autonomous Reinforcement Learning<br><sub>Enabling reset-learning method</sub> | arXiv / 2017 | [Paper](https://arxiv.org/abs/1711.06782) |
| SERL: A Software Suite for Sample-Efficient Robotic Reinforcement Learning<br><sub>Supporting RL infrastructure</sub> | arXiv / 2024 | [Paper](https://arxiv.org/abs/2401.16013) |
| Self-Evolving Embodied Agents via Skill-Harness Evolution (SHAPER) | arXiv / 2026 | [Paper](https://arxiv.org/abs/2608.11350) |
| ETA: A New Agentic Paradigm for Embodied Tasks (OpenETA) | arXiv / 2026 | [Paper](https://arxiv.org/abs/2608.03924) |
| A Self-Improving Coding Agent (SICA)<br><sub>General agent; software-task evidence</sub> | arXiv / 2025 | [Paper](https://arxiv.org/abs/2504.15228v2) |
| Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents<br><sub>General agent; software-task evidence</sub> | arXiv / 2025 | [Paper](https://arxiv.org/abs/2505.22954v1) |
| Hyperagents<br><sub>General agent; includes simulated robot reward design</sub> | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.19461v1) |
| RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.27612v1) |
| What Stops Recursive Self-Improvement in Robotics? Lessons from 123 Rounds of Agentic Skill Discovery | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.31760v1) |

<sub>Publication details follow the manuscript bibliography.</sub>

<a id="chapter-8"></a>

## 8. Benchmarks and Evaluation

<a id="chapter-8-1"></a>

### 8.1 Perception and State Representation

| Paper / Benchmark | Venue / Year | Links |
| --- | --- | --- |
| ScanQA: 3D question answering for spatial scene understanding | CVPR / 2022 | [Paper](https://arxiv.org/abs/2112.10482) |
| SQA3D: Situated question answering in 3D scenes | arXiv / 2022 | [Paper](https://arxiv.org/abs/2210.07474) |
| OpenEQA: Embodied Question Answering in the Era of Foundation Models | CVPR / 2024 | [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Majumdar_OpenEQA_Embodied_Question_Answering_in_the_Era_of_Foundation_Models_CVPR_2024_paper.html) |
| ESI-Bench: Towards Embodied Spatial Intelligence that Closes the Perception-Action Loop | arXiv / 2026 | [Paper](https://arxiv.org/abs/2605.18746v2) |
| **R2R**: Vision-and-Language Navigation: Interpreting Visually-Grounded Navigation Instructions in Real Environments | arXiv / 2018 | [Paper](https://arxiv.org/abs/1711.07280v3) |
| REVERIE: Remote Embodied Visual Referring Expression in Real Indoor Environments | arXiv / 2020 | [Paper](https://arxiv.org/abs/1904.10151v2) |
| GOAT-Bench: A Benchmark for Multi-Modal Lifelong Navigation | arXiv / 2024 | [Paper](https://arxiv.org/abs/2404.06609) |
| On Evaluation of Embodied Navigation Agents | arXiv / 2018 | [Paper](https://arxiv.org/abs/1807.06757v1) |
| RMBench: Memory-Dependent Robotic Manipulation Benchmark with Insights into Policy Design | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.01229) |
| MEMOBench: A Process Level Memory Benchmark for Robotic Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.07047) |
| RoboMemArena: A Comprehensive and Challenging Robotic Memory Benchmark | arXiv / 2026 | [Paper](https://arxiv.org/abs/2605.10921) |
| RoboMME: Benchmarking and Understanding Memory for Robotic Generalist Policies | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.04639) |
| MIKASA-Robo-VLA: Benchmarking Memory in VLA Models for Long-Horizon Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2610.00604v1) |

<a id="chapter-8-2"></a>

### 8.2 Action and Embodied Interaction

| Paper / Benchmark | Venue / Year | Links |
| --- | --- | --- |
| RLBench: The Robot Learning Benchmark & Learning Environment | arXiv / 2019 | [Paper](https://arxiv.org/abs/1909.12271) |
| ManiSkill3: GPU Parallelized Robotics Simulation and Rendering for Generalizable Embodied AI | arXiv / 2024 | [Paper](https://arxiv.org/abs/2410.00425) |
| ClevrSkills: Compositional Language and Visual Reasoning in Robotics | arXiv / 2024 | [Paper](https://arxiv.org/abs/2411.09052) |
| CALVIN: A Benchmark for Language-Conditioned Policy Learning for Long-Horizon Robot Manipulation Tasks | arXiv / 2021 | [Paper](https://arxiv.org/abs/2112.03227) |
| **VIMA-Bench**: VIMA: General Robot Manipulation with Multimodal Prompts | arXiv / 2022 | [Paper](https://arxiv.org/abs/2210.03094) |
| RoboCasa: Large-Scale Simulation of Everyday Tasks for Generalist Robots | arXiv / 2024 | [Paper](https://arxiv.org/abs/2406.02523) |
| RoboCasa365: A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.04356) |
| BEHAVIOR-1K: A Human-Centered, Embodied AI Benchmark with 1,000 Everyday Activities and Realistic Simulation | arXiv / 2024 | [Paper](https://arxiv.org/abs/2403.09227) |
| RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation | arXiv / 2025 | [Paper](https://arxiv.org/abs/2506.18088) |
| RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.04434v1) |
| DuoBench: A Reproducible Benchmark for Bimanual Manipulation in Simulation and the Real World | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.11901v1) |
| RoboEval: Where Robotic Manipulation Meets Structured and Scalable Evaluation | arXiv / 2025 | [Paper](https://arxiv.org/abs/2507.00435v2) |
| **HomeRobot OVMM**: HomeRobot: Open-Vocabulary Mobile Manipulation | arXiv / 2023 | [Paper](https://arxiv.org/abs/2306.11565v2) |
| BiGym: A Demo-Driven Mobile Bi-Manual Manipulation Benchmark | arXiv / 2024 | [Paper](https://chernyadev.github.io/bigym/static/paper/bigym_paper.pdf) |
| DexArt: Benchmarking Generalizable Dexterous Manipulation with Articulated Objects | arXiv / 2023 | [Paper](https://arxiv.org/abs/2305.05706v1) |
| FurnitureBench: Reproducible Real-World Benchmark for Long-Horizon Complex Manipulation | arXiv / 2023 | [Paper](https://arxiv.org/abs/2305.12821v1) |
| FMB: a Functional Manipulation Benchmark for Generalizable Robotic Learning | arXiv / 2024 | [Paper](https://arxiv.org/abs/2401.08553v3) |
| THE COLOSSEUM: A Benchmark for Evaluating Generalization for Robotic Manipulation | arXiv / 2024 | [Paper](https://arxiv.org/abs/2402.08191) |
| LIBERO-PRO: Towards Robust and Fair Evaluation of Vision-Language-Action Models Beyond Memorization | arXiv / 2025 | [Paper](https://arxiv.org/abs/2510.03827) |
| LIBERO-Plus: A Progressive Robustness Benchmark for Visual-Language-Action Models | CVPR / 2026 | [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Fei_LIBERO-Plus_A_Progressive_Robustness_Benchmark_for_Visual-Language-Action_Models_CVPR_2026_paper.html) |
| **SIMPLER**: Evaluating Real-World Robot Manipulation Policies in Simulation | arXiv / 2024 | [Paper](https://arxiv.org/abs/2405.05941) |
| REALM: A Real-to-Sim Validated Benchmark for Generalization in Robotic Manipulation | arXiv / 2025 | [Paper](https://arxiv.org/abs/2512.19562v1) |
| RoboArena: Distributed Real-World Evaluation of Generalist Robot Policies | arXiv / 2025 | [Paper](https://arxiv.org/abs/2506.18123v1) |

<a id="chapter-8-3"></a>

### 8.3 Decision-Making, Planning and Coordination

| Paper / Benchmark | Venue / Year | Links |
| --- | --- | --- |
| Embodied Agent Interface: Benchmarking LLMs for Embodied Decision Making | NeurIPS (Datasets and Benchmarks) / 2024 | [Paper](https://arxiv.org/abs/2410.07166) · [DOI](https://doi.org/10.52202/079017-3188) |
| EmbodiedBench: Comprehensive Benchmarking Multi-modal Large Language Models for Vision-Driven Embodied Agents | ICML / 2025 | [Paper](https://arxiv.org/abs/2502.09560) |
| EmbodiedEval: Evaluate Multimodal LLMs as Embodied Agents | arXiv / 2025 | [Paper](https://arxiv.org/abs/2501.11858v1) |
| VLABench: A Large-Scale Benchmark for Language-Conditioned Robotics Manipulation with Long-Horizon Reasoning Tasks | arXiv / 2024 | [Paper](https://arxiv.org/abs/2412.18194) |
| ALFRED: A Benchmark for Interpreting Grounded Instructions for Everyday Tasks | arXiv / 2019 | [Paper](https://arxiv.org/abs/1912.01734) |
| ALFWorld: Aligning Text and Embodied Environments for Interactive Learning | arXiv / 2021 | [Paper](https://arxiv.org/abs/2010.03768v2) |
| RoboCerebra: A Large-scale Benchmark for Long-horizon Robotic Manipulation Evaluation | arXiv / 2025 | [Paper](https://arxiv.org/abs/2506.06677v2) |
| **CaP-Bench (CaP-X)**: CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.22435) |
| **DynAfford (ADAPT)**: ADAPT: Benchmarking Commonsense Planning under Unspecified Affordance Constraints | arXiv / 2026 | [Paper](https://arxiv.org/abs/2604.14902v2) |
| WorldArena: A Unified Benchmark for Evaluating Perception and Functional Utility of Embodied World Models | arXiv / 2026 | [Paper](https://arxiv.org/abs/2602.08971) |
| RoboWM-Bench: A Benchmark for Evaluating World Models in Robotic Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2604.19092v2) |
| PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-agent Tasks | ICLR / 2025 | [Paper](https://openreview.net/forum?id=T5QLRRHyL1) · [arXiv](https://arxiv.org/abs/2411.00081) |
| TEACh: Task-driven Embodied Agents that Chat | arXiv / 2021 | [Paper](https://arxiv.org/abs/2110.00534) |
| **CVDN / NDH**: Vision-and-Dialog Navigation | arXiv / 2019 | [Paper](https://arxiv.org/abs/1907.04957v3) |
| **RoCoBench**: RoCo: Dialectic Multi-Robot Collaboration with Large Language Models | arXiv / 2023 | [Paper](https://arxiv.org/abs/2307.04738v1) |
| **Habitat-MAS**: EMOS: Embodiment-aware Heterogeneous Multi-robot Operating System with LLM Agents | arXiv / 2024 | [Paper](https://arxiv.org/abs/2410.22662v1) |
| **NIABench**: Assistance Without Interruption: A Benchmark and LLM-based Framework for Non-Intrusive Human-Robot Assistance | arXiv / 2026 | [Paper](https://arxiv.org/abs/2605.01368v1) |

<a id="chapter-8-4"></a>

### 8.4 Feedback, Recovery and Capability Improvement

| Paper / Benchmark | Venue / Year | Links |
| --- | --- | --- |
| RoboVQA: Multimodal Long-Horizon Reasoning for Robotics | arXiv / 2023 | [Paper](https://arxiv.org/abs/2311.00899) |
| Same Trajectory, Contradictory Rewards (ROBORMBENCH): Paraphrase Fragility in Vision Language Reward Models | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.05401) |
| REPAIR-Bench: A Benchmark for Robot Error Perception And Interaction Recovery | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.29937v1) |
| SafeManip: A Property-Driven Benchmark for Temporal Safety Evaluation in Robotic Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2605.12386v1) |
| IS-Bench: Evaluating Interactive Safety of VLM-Driven Embodied Agents in Daily Household Tasks | arXiv / 2025 | [Paper](https://arxiv.org/abs/2506.16402v3) |
| LIBERO-RECOVER: Beyond Task Success Towards Failure Recovery in Robotic Manipulation Models | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.05178) |
| RoboRecover: Benchmarking Robot Policy Recovery under Execution Deviations | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.28952v1) |
| AgenticLab: A Real-World Robot Agent Platform that Can See, Think, and Act | arXiv / 2026 | [Paper](https://arxiv.org/abs/2602.01662v3) |
| LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning | arXiv / 2023 | [Paper](https://arxiv.org/abs/2306.03310) |
| Continual World: A Robotic Benchmark For Continual Reinforcement Learning | arXiv / 2021 | [Paper](https://arxiv.org/abs/2105.10919v3) |
| **RoboCasa365: lifelong**: RoboCasa365: A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.04356) |

<a id="chapter-9"></a>

## 9. Challenges and Future Directions

<a id="chapter-10"></a>

## 10. Conclusion

---

Repository organization inspired by [Awesome 3D and 4D World Models](https://github.com/worldbench/awesome-3d-4d-world-models).

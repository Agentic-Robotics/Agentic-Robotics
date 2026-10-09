# Agentic Robotics: A Survey

A literature companion to **Agentic Robotics: A Survey**, organized around four connected functional perspectives: perception and state representation; action spaces and embodied interfaces; decision-making, planning and coordination; and feedback, recovery and capability improvement.

These perspectives overlap. A method may appear in multiple sections when it contributes different functions; the organization does not prescribe separate modules or a fixed execution sequence.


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
  - [8.5. Representative Results and Mechanism-Level Evidence](#chapter-8-5)
    - [8.5.1. Functional Coverage of the Available Evidence](#chapter-8-5-1)
    - [8.5.2. From Model Capability to Reliable Task Execution](#chapter-8-5-2)
    - [8.5.3. When Does Organizing an Executor Improve Performance?](#chapter-8-5-3)
    - [8.5.4. The Agentic Evaluation Gap and Physical Evidence](#chapter-8-5-4)
- [9. Challenges and Future Directions](#chapter-9)
- [10. Conclusion](#chapter-10)

<a id="chapter-1"></a>

## 1. Introduction

<a id="chapter-2"></a>

## 2. Background: Robot Autonomy, Foundation Models, and Embodied Interfaces

The formal setting of robot autonomy (partial observability, options, task and motion planning, layered architectures), what foundation models contribute to robot capabilities, and the embodied interfaces through which an agent invokes those capabilities.

<a id="chapter-2-1"></a>

### 2.1. Foundations of Robot Autonomy

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Deliberation for autonomous robots: A survey<br><sub>Classical autonomy foundation</sub> | Artificial Intelligence / 2017 | [DOI](https://doi.org/10.1016/j.artint.2014.11.003) |
| A Review of Robot Learning for Manipulation: Challenges, Representations, and Algorithms<br><sub>Survey</sub> | Journal of Machine Learning Research / 2021 | [Paper](https://arxiv.org/abs/1907.03146) |
| Planning and acting in partially observable stochastic domains<br><sub>Classical POMDP formulation</sub> | Artificial Intelligence / 1998 | [DOI](https://doi.org/10.1016/S0004-3702%2898%2900023-X) |
| Partially Observable Markov Decision Processes in Robotics: A Survey<br><sub>Survey</sub> | IEEE Transactions on Robotics / 2023 | [Paper](https://arxiv.org/abs/2209.10342) · [DOI](https://doi.org/10.1109/TRO.2022.3200138) |
| STRIPS: A New Approach to the Application of Theorem Proving to Problem Solving<br><sub>Classical planning foundation</sub> | Artificial Intelligence / 1971 | [DOI](https://doi.org/10.1016/0004-3702%2871%2990010-5) |
| Automated Planning and Acting<br><sub>Textbook</sub> | Cambridge University Press / 2016 | [DOI](https://doi.org/10.1017/CBO9781139583923) |
| Planning Algorithms<br><sub>Textbook</sub> | Cambridge University Press / 2006 | [DOI](https://doi.org/10.1017/CBO9780511546877) |
| Springer Handbook of Robotics<br><sub>Handbook</sub> | Springer / 2016 | [DOI](https://doi.org/10.1007/978-3-319-32552-1) |
| Integrated Task and Motion Planning<br><sub>TAMP survey</sub> | Annual Review of Control, Robotics, and Autonomous Systems / 2021 | [Paper](https://arxiv.org/abs/2010.01083) |
| On three-layer architectures<br><sub>Classical layered architecture</sub> | Artificial Intelligence and Mobile Robots (book chapter) / 1998 | [ACM DL](https://dl.acm.org/doi/10.5555/292092.292130) |
| The State of Robot Motion Generation<br><sub>Survey</sub> | ISRR / 2024 | [Paper](https://arxiv.org/abs/2410.12172) |
| Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning<br><sub>Options framework; foundational RL method</sub> | Artificial Intelligence / 1999 | [DOI](https://doi.org/10.1016/S0004-3702%2899%2900052-1) |

<a id="chapter-2-2"></a>

### 2.2. Foundation Models and Robot Capabilities

| Paper | Venue / Year | Links |
| --- | --- | --- |
| On the Opportunities and Risks of Foundation Models<br><sub>Foundation-model survey</sub> | arXiv / 2021 | [Paper](https://arxiv.org/abs/2108.07258) |
| Foundation Models for Decision Making: Problems, Methods, and Opportunities<br><sub>Survey</sub> | arXiv / 2023 | [Paper](https://arxiv.org/abs/2303.04129) |
| An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond<br><sub>Evaluation report</sub> | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.24170) |
| Open X-Embodiment: Robotic Learning Datasets and RT-X Models<br><sub>Dataset and models</sub> | ICRA / 2024 | [DOI](https://doi.org/10.1109/ICRA57147.2024.10611477) |
| DROID: A Large-Scale In-The-Wild Robot Manipulation Dataset<br><sub>Dataset</sub> | RSS / 2024 | [Paper](https://www.roboticsproceedings.org/rss20/p120.html) · [DOI](https://doi.org/10.15607/RSS.2024.XX.120) |
| Octo: An Open-Source Generalist Robot Policy | RSS / 2024 | [DOI](https://doi.org/10.15607/RSS.2024.XX.090) |
| Scaling Proprioceptive-Visual Learning with Heterogeneous Pre-trained Transformers (HPT) | NeurIPS / 2024 | [Paper](https://arxiv.org/abs/2409.20537) |
| A Survey on Vision-Language-Action Models for Embodied AI<br><sub>VLA survey</sub> | IEEE Transactions on Neural Networks and Learning Systems / 2026 | [Paper](https://arxiv.org/abs/2405.14093) · [DOI](https://doi.org/10.1109/TNNLS.2025.3650584) |
| FAST: Efficient Action Tokenization for Vision-Language-Action Models | RSS / 2025 | [Paper](https://arxiv.org/abs/2501.09747) |
| π₀: A Vision-Language-Action Flow Model for General Robot Control | RSS / 2025 | [Paper](https://arxiv.org/abs/2410.24164) · [DOI](https://doi.org/10.15607/RSS.2025.XXI.010) |
| π₀.₇: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities | arXiv / 2026 | [Paper](https://arxiv.org/abs/2604.15483) |
| PaLM-E: An Embodied Multimodal Language Model | ICML / 2023 | [Paper](https://proceedings.mlr.press/v202/driess23a.html) |
| Vision-Language Models as Success Detectors<br><sub>Enabling success detector</sub> | CoLLAs / 2023 | [Paper](https://arxiv.org/abs/2303.07280) |
| RoboReward: General-Purpose Vision-Language Reward Models for Robotics<br><sub>Enabling reward model; also in Chapter 7</sub> | arXiv / 2026 | [Paper](https://arxiv.org/abs/2601.00675) |
| SAM 2: Segment Anything in Images and Videos<br><sub>General vision model</sub> | ICLR / 2025 | [Paper](https://arxiv.org/abs/2408.00714) |
| Gemini Robotics 1.5: Pushing the Frontier of Generalist Robots with Advanced Embodied Reasoning, Thinking, and Motion Transfer | arXiv / 2025 | [Paper](https://arxiv.org/abs/2510.03342) |
| Language Models are Few-Shot Learners (GPT-3)<br><sub>General-purpose language model</sub> | NeurIPS / 2020 | [Paper](https://arxiv.org/abs/2005.14165) |
| Learning Transferable Visual Models From Natural Language Supervision (CLIP)<br><sub>Vision-language representation</sub> | ICML / 2021 | [Paper](https://arxiv.org/abs/2103.00020) |
| RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control | CoRL / 2023 | [Paper](https://proceedings.mlr.press/v229/zitkovich23a.html) |
| V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning<br><sub>Video foundation model</sub> | arXiv / 2025 | [Paper](https://arxiv.org/abs/2506.09985) |
| Cosmos World Foundation Model Platform for Physical AI<br><sub>World foundation model platform</sub> | arXiv / 2025 | [Paper](https://arxiv.org/abs/2501.03575) |
| Vision Language Models are In-Context Value Learners (GVL)<br><sub>Enabling progress evaluator; also in Chapter 7</sub> | ICLR / 2025 | [Paper](https://openreview.net/forum?id=friHAl5ofG) |

<a id="chapter-2-3"></a>

### 2.3. Embodied Interfaces and Execution Mechanisms

| Paper | Venue / Year | Links |
| --- | --- | --- |
| STRIPS: A New Approach to the Application of Theorem Proving to Problem Solving<br><sub>Classical planning foundation</sub> | Artificial Intelligence / 1971 | [DOI](https://doi.org/10.1016/0004-3702%2871%2990010-5) |
| Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning<br><sub>Options framework; foundational RL method</sub> | Artificial Intelligence / 1999 | [DOI](https://doi.org/10.1016/S0004-3702%2899%2900052-1) |
| Robot Operating System 2: Design, Architecture, and Uses in the Wild<br><sub>Robot middleware</sub> | Science Robotics / 2022 | [Paper](https://arxiv.org/abs/2211.07752) · [DOI](https://doi.org/10.1126/scirobotics.abm6074) |
| From Skills to Symbols: Learning Symbolic Representations for Abstract High-Level Planning<br><sub>Foundational skills-to-symbols method</sub> | Journal of Artificial Intelligence Research / 2018 | [Paper](https://jair.org/index.php/jair/article/view/11175) · [DOI](https://doi.org/10.1613/jair.5575) |
| SkiROS2: A Skill-Based Robot Control Platform for ROS<br><sub>Skill-based control platform</sub> | IROS / 2023 | [DOI](https://doi.org/10.1109/IROS55552.2023.10342216) |
| Toolformer: Language Models Can Teach Themselves to Use Tools<br><sub>General agent method</sub> | NeurIPS / 2023 | [Paper](https://arxiv.org/abs/2302.04761) · [DOI](https://doi.org/10.52202/075280-2997) |
| ReAct: Synergizing Reasoning and Acting in Language Models<br><sub>General agent method</sub> | ICLR / 2023 | [Paper](https://arxiv.org/abs/2210.03629) |
| Model Context Protocol Specification, Revision 2024-11-05 (MCP)<br><sub>Tool-interface specification</sub> | Specification / 2024 | [Spec](https://modelcontextprotocol.io/specification/2024-11-05) |
| ROS-MCP-Server: Connect AI Models with Robots using MCP and ROS<br><sub>Software; GitHub repository</sub> | GitHub / 2025 | [GitHub](https://github.com/robotmcp/ros-mcp-server) |
| Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents<br><sub>Also in Chapter 7</sub> | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.08448) |
| The Symbol Grounding Problem<br><sub>Symbol grounding; foundational</sub> | Physica D: Nonlinear Phenomena / 1990 | [DOI](https://doi.org/10.1016/0167-2789%2890%2990087-6) |
| The Ecological Approach to Visual Perception<br><sub>Affordance theory; foundational</sub> | Houghton Mifflin / 1979 | [DOI](https://doi.org/10.4324/9781315740218) |
| Affordances in Robotic Tasks – A Survey<br><sub>Survey</sub> | arXiv / 2020 | [Paper](https://arxiv.org/abs/2004.07400) |
| OK-Robot: What Really Matters in Integrating Open-Knowledge Models for Robotics | RSS / 2024 | [Paper](https://arxiv.org/abs/2401.12202) · [DOI](https://doi.org/10.15607/RSS.2024.XX.091) |
| Behavior Trees in Robotics and AI: An Introduction<br><sub>Behavior trees; textbook</sub> | CRC Press / 2018 | [Paper](https://arxiv.org/abs/1709.00084) |
| Towards the Harness of Embodied Agents (Thea)<br><sub>Also in Chapter 7</sub> | arXiv / 2026 | [Paper](https://arxiv.org/abs/2608.11246) |
| ETA: A New Agentic Paradigm for Embodied Tasks<br><sub>Also in Chapter 7</sub> | arXiv / 2026 | [Paper](https://arxiv.org/abs/2608.03924) |

<sub>Publication details follow the manuscript bibliography. A paper appears in every subsection that discusses it.</sub>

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

From proposing and selecting the next behavior to planning multi-step sequences, handing control between decision levels, dividing work among robots and people, and using predicted outcomes before the robot commits to an action.

<a id="chapter-6-1"></a>

### 6.1. Action Proposal and Selection

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Cognitive Architectures for Language Agents (CoALA)<br><sub>General agent architecture</sub> | Transactions on Machine Learning Research / 2024 | [Paper](https://arxiv.org/abs/2309.02427) |
| Do As I Can, Not As I Say: Grounding Language in Robotic Affordances (SayCan) | arXiv / 2022 | [Paper](https://arxiv.org/abs/2204.01691) |
| Grounded Decoding: Guiding Text Generation with Grounded Models for Embodied Agents | NeurIPS / 2023 | [Paper](https://arxiv.org/abs/2303.00855) |
| SayCanPay: Heuristic Planning with Large Language Models using Learnable Domain Knowledge | AAAI / 2024 | [Paper](https://arxiv.org/abs/2308.12682) · [DOI](https://doi.org/10.1609/aaai.v38i18.29991) |
| Code as Policies: Language Model Programs for Embodied Control | ICRA / 2023 | [Paper](https://arxiv.org/abs/2209.07753) |
| VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models | CoRL / 2023 | [Paper](https://arxiv.org/abs/2307.05973) |
| RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control | CoRL / 2023 | [Paper](https://proceedings.mlr.press/v229/zitkovich23a.html) |
| OpenVLA: An Open-Source Vision-Language-Action Model | CoRL / 2024 | [Paper](https://arxiv.org/abs/2406.09246) |
| π₀: A Vision-Language-Action Flow Model for General Robot Control | RSS / 2025 | [Paper](https://arxiv.org/abs/2410.24164) · [DOI](https://doi.org/10.15607/RSS.2025.XXI.010) |
| π₀.₅: a Vision-Language-Action Model with Open-World Generalization | arXiv / 2025 | [Paper](https://arxiv.org/abs/2504.16054) |
| Robotic Control via Embodied Chain-of-Thought Reasoning (ECoT) | CoRL / 2025 | [Paper](https://arxiv.org/abs/2407.08693) |
| Steering Your Generalists: Improving Robotic Foundation Models via Value Guidance (V-GPS) | CoRL / 2024 | [Paper](https://arxiv.org/abs/2410.13816) |
| RoboMonkey: Scaling Test-Time Sampling and Verification for Vision-Language-Action Models | CoRL / 2025 | [Paper](https://arxiv.org/abs/2506.17811) |
| Hume: Introducing System-2 Thinking in Visual-Language-Action Model | arXiv / 2025 | [Paper](https://arxiv.org/abs/2505.21432) |
| From Foresight to Forethought: VLM-In-the-Loop Policy Steering via Latent Alignment (FOREWARN) | RSS / 2025 | [Paper](https://arxiv.org/abs/2502.01828) · [DOI](https://doi.org/10.15607/RSS.2025.XXI.076) |
| Robots That Ask For Help: Uncertainty Alignment for Large Language Model Planners (KnowNo) | CoRL / 2023 | [Paper](https://arxiv.org/abs/2307.01928) |
| Introspective Planning: Aligning Robots' Uncertainty with Inherent Task Ambiguity | NeurIPS / 2024 | [Paper](https://arxiv.org/abs/2402.06529) |
| When to act, ask, or learn: Uncertainty-aware policy steering (UPS) | RSS / 2026 | [Paper](https://arxiv.org/abs/2602.22474) |

<a id="chapter-6-2"></a>

### 6.2. Task Planning and Execution Coordination

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning<br><sub>Options framework; foundational RL method</sub> | Artificial Intelligence / 1999 | [DOI](https://doi.org/10.1016/S0004-3702%2899%2900052-1) |
| On three-layer architectures<br><sub>Classical layered architecture</sub> | Artificial Intelligence and Mobile Robots (book chapter) / 1998 | [ACM DL](https://dl.acm.org/doi/10.5555/292092.292130) |
| Deliberation for autonomous robots: A survey<br><sub>Classical autonomy foundation</sub> | Artificial Intelligence / 2017 | [DOI](https://doi.org/10.1016/j.artint.2014.11.003) |

#### 6.2.1 Task Decomposition and Constraint Satisfaction

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Integrated Task and Motion Planning<br><sub>TAMP survey</sub> | Annual Review of Control, Robotics, and Autonomous Systems / 2021 | [Paper](https://arxiv.org/abs/2010.01083) |
| ProgPrompt: Generating Situated Robot Task Plans using Large Language Models | ICRA / 2023 | [Paper](https://arxiv.org/abs/2209.11302) · [DOI](https://doi.org/10.1109/ICRA48891.2023.10161317) |
| LLM-Planner: Few-Shot Grounded Planning for Embodied Agents with Large Language Models | ICCV / 2023 | [Paper](https://arxiv.org/abs/2212.04088) |
| Text2Motion: From Natural Language Instructions to Feasible Plans | Autonomous Robots / 2023 | [Paper](https://arxiv.org/abs/2303.12153) · [DOI](https://doi.org/10.1007/s10514-023-10131-7) |
| LLM+P: Empowering Large Language Models with Optimal Planning Proficiency | arXiv / 2023 | [Paper](https://arxiv.org/abs/2304.11477) |
| From Pixels to Predicates: Learning Symbolic World Models via Pretrained VLMs (pix2pred) | IEEE Robotics and Automation Letters / 2026 | [Paper](https://arxiv.org/abs/2501.00296) · [DOI](https://doi.org/10.1109/LRA.2026.3662533) |
| DELTA: Decomposed Efficient Long-Term Robot Task Planning using Large Language Models | ICRA / 2025 | [Paper](https://arxiv.org/abs/2404.03275) |
| SayPlan: Grounding Large Language Models using 3D Scene Graphs for Scalable Robot Task Planning | CoRL / 2023 | [Paper](https://arxiv.org/abs/2307.06135) |
| LLM³: Large Language Model-based Task and Motion Planning with Motion Failure Reasoning | IROS / 2024 | [Paper](https://arxiv.org/abs/2403.11552) · [DOI](https://doi.org/10.1109/IROS58592.2024.10801328) |
| Trust the PRoC3S: Solving Long-Horizon Robotics Problems with LLMs and Constraint Satisfaction | CoRL / 2025 | [Paper](https://proceedings.mlr.press/v270/curtis25a.html) |
| Open-World Task and Motion Planning via Vision-Language Model Generated Constraints (OWL-TAMP) | IEEE Robotics and Automation Letters / 2026 | [Paper](https://arxiv.org/abs/2411.08253) · [DOI](https://doi.org/10.1109/LRA.2026.3656799) |
| Guiding Long-Horizon Task and Motion Planning with Vision Language Models (VLM-TAMP) | ICRA / 2025 | [Paper](https://arxiv.org/abs/2410.02193) |
| TiPToP: A Modular Open-Vocabulary Robot Manipulation System That Plans | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.09971) |
| AutoTAMP: Autoregressive Task and Motion Planning with LLMs as Translators and Checkers | arXiv / 2023 | [Paper](https://arxiv.org/abs/2306.06531) |
| ReKep: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation | CoRL / 2025 | [Paper](https://proceedings.mlr.press/v270/huang25g.html) |
| LLMs Can't Plan, But Can Help Planning in LLM-Modulo Frameworks<br><sub>Position paper</sub> | ICML / 2024 | [Paper](https://arxiv.org/abs/2402.01817) |

#### 6.2.2 Hierarchical Execution and Scheduling

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models | arXiv / 2025 | [Paper](https://arxiv.org/abs/2502.19417) |
| HAMSTER: Hierarchical Action Models for Open-World Robot Manipulation | ICLR / 2025 | [Paper](https://arxiv.org/abs/2502.05485) |
| Steerable Vision-Language-Action Policies for Embodied Reasoning and Hierarchical Control | arXiv / 2026 | [Paper](https://arxiv.org/abs/2602.13193) |
| ThinkAct: Vision-Language-Action Reasoning via Reinforced Visual Latent Planning | NeurIPS / 2025 | [Paper](https://arxiv.org/abs/2507.16815) · [DOI](https://doi.org/10.52202/085713-2773) |
| Inner monologue: Embodied reasoning through planning with language models<br><sub>Also in Chapter 7</sub> | arXiv / 2022 | [Paper](https://arxiv.org/abs/2207.05608) |
| SayNav: Grounding Large Language Models for Dynamic Planning to Navigation in New Environments | ICAPS / 2024 | [Paper](https://arxiv.org/abs/2309.04077) · [DOI](https://doi.org/10.1609/icaps.v34i1.31506) |
| OneTwoVLA: A Unified Vision-Language-Action Model with Adaptive Reasoning | ICLR / 2026 | [Paper](https://arxiv.org/abs/2505.11917) |
| Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning<br><sub>Options framework; foundational RL method</sub> | Artificial Intelligence / 1999 | [DOI](https://doi.org/10.1016/S0004-3702%2899%2900052-1) |
| What Matters in Orchestrating Robot Policies: A Systematic Study of Hierarchical VLA Agents | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.10267) |
| Real-Time Execution of Action Chunking Flow Policies (RTC) | NeurIPS / 2025 | [Paper](https://arxiv.org/abs/2506.07339) · [DOI](https://doi.org/10.52202/085713-1122) |
| HiRT: Enhancing Robotic Control with Hierarchical Robot Transformers | CoRL / 2024 | [Paper](https://arxiv.org/abs/2410.05273) |
| Addressing the Orchestration Gap in Generalist Robots via Physical Agency (Pigey) | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.21725) |
| CoPAL: Corrective Planning of Robot Actions with Large Language Models | ICRA / 2024 | [Paper](https://arxiv.org/abs/2310.07263) · [DOI](https://doi.org/10.1109/ICRA57147.2024.10610434) |
| MALMM: Multi-Agent Large Language Models for Zero-Shot Robotic Manipulation | IROS / 2025 | [Paper](https://arxiv.org/abs/2411.17636) · [DOI](https://doi.org/10.1109/IROS60139.2025.11247340) |

#### 6.2.3 Multi-Robot and Human–Robot Coordination

| Paper | Venue / Year | Links |
| --- | --- | --- |
| SMART-LLM: Smart Multi-Agent Robot Task Planning using Large Language Models | IROS / 2024 | [Paper](https://arxiv.org/abs/2309.10062) · [DOI](https://doi.org/10.1109/IROS58592.2024.10802322) |
| RoCo: Dialectic Multi-Robot Collaboration with Large Language Models | ICRA / 2024 | [Paper](https://arxiv.org/abs/2307.04738) · [DOI](https://doi.org/10.1109/ICRA57147.2024.10610855) |
| Scalable Multi-Robot Collaboration with Large Language Models: Centralized or Decentralized Systems? | ICRA / 2024 | [Paper](https://arxiv.org/abs/2309.15943) · [DOI](https://doi.org/10.1109/ICRA57147.2024.10610676) |
| Building Cooperative Embodied Agents Modularly with Large Language Models (CoELA) | ICLR / 2024 | [Paper](https://arxiv.org/abs/2307.02485) |
| Long-Horizon Planning for Multi-Agent Robots in Partially Observable Environments (LLaMAR) | NeurIPS / 2024 | [Paper](https://arxiv.org/abs/2407.10031) |
| EMOS: Embodiment-aware Heterogeneous Multi-robot Operating System with LLM Agents | ICLR / 2025 | [Paper](https://arxiv.org/abs/2410.22662) |
| COHERENT: Collaboration of Heterogeneous Multi-Robot System with Large Language Models | ICRA / 2025 | [Paper](https://arxiv.org/abs/2409.15146) · [DOI](https://doi.org/10.1109/ICRA55743.2025.11127808) |
| LaMMA-P: Generalizable Multi-Agent Long-Horizon Task Allocation and Planning with LM-Driven PDDL Planner | ICRA / 2025 | [Paper](https://arxiv.org/abs/2409.20560) |
| PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-agent Tasks<br><sub>Benchmark</sub> | ICLR / 2025 | [Paper](https://arxiv.org/abs/2411.00081) |
| ProVox: Personalization and Proactive Planning for Situated Human-Robot Collaboration | IEEE Robotics and Automation Letters / 2025 | [Paper](https://arxiv.org/abs/2506.12248) |
| MOSAIC: Modular Foundation Models for Assistive and Interactive Cooking | CoRL / 2024 | [Paper](https://arxiv.org/abs/2402.18796) |
| Learning to Assist: Collaborative VLAs for Implicit Human-Robot Collaboration | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.12475) |

<a id="chapter-6-3"></a>

### 6.3. World Models and Predictive Action Evaluation

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Dyna, an integrated architecture for learning, planning, and reacting<br><sub>Foundational model-based RL</sub> | ACM SIGART Bulletin / 1991 | [DOI](https://doi.org/10.1145/122344.122377) |
| Mastering diverse control tasks through world models (DreamerV3)<br><sub>Model-based RL method</sub> | Nature / 2025 | [Paper](https://arxiv.org/abs/2301.04104) · [DOI](https://doi.org/10.1038/s41586-025-08744-2) |
| TD-MPC2: Scalable, Robust World Models for Continuous Control<br><sub>Model-based RL method</sub> | ICLR / 2024 | [Paper](https://arxiv.org/abs/2310.16828) |
| World Model for Robot Learning: A Comprehensive Survey<br><sub>World-model survey</sub> | The International Journal of Robotics Research / 2026 | [Paper](https://arxiv.org/abs/2605.00080) · [DOI](https://doi.org/10.1177/02783649261488980) |
| Learning Universal Policies via Text-Guided Video Generation (UniPi) | NeurIPS / 2023 | [Paper](https://arxiv.org/abs/2302.00111) |
| Compositional Foundation Models for Hierarchical Planning (HiP) | NeurIPS / 2023 | [Paper](https://arxiv.org/abs/2309.08587) |
| Video Language Planning (VLP) | ICLR / 2024 | [Paper](https://openreview.net/forum?id=9pKtcJcMP3) |
| Robotic Manipulation by Imitating Generated Videos Without Physical Demonstrations (RIGVid) | ICLR / 2026 | [Paper](https://arxiv.org/abs/2507.00990) |
| RoboDreamer: Learning Compositional World Models for Robot Imagination | ICML / 2024 | [Paper](https://proceedings.mlr.press/v235/zhou24f.html) |
| Learning to Act from Actionless Videos through Dense Correspondences (AVDC) | ICLR / 2024 | [Paper](https://arxiv.org/abs/2310.08576) |
| Zero-Shot Robotic Manipulation with Pretrained Image-Editing Diffusion Models (SuSIE) | ICLR / 2024 | [Paper](https://arxiv.org/abs/2310.10639) |
| DINO-WM: World Models on Pre-trained Visual Features enable Zero-shot Planning | ICML / 2025 | [Paper](https://arxiv.org/abs/2411.04983) |
| V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning<br><sub>Video foundation model</sub> | arXiv / 2025 | [Paper](https://arxiv.org/abs/2506.09985) |
| Navigation World Models (NWM) | CVPR / 2025 | [Paper](https://arxiv.org/abs/2412.03572) |
| Hierarchical Planning with Latent World Models (HWM) | arXiv / 2026 | [Paper](https://arxiv.org/abs/2604.03208) |
| FLIP: Flow-Centric Generative Planning as General-Purpose Manipulation World Model | ICLR / 2025 | [Paper](https://openreview.net/forum?id=B2N0nCVC91) |
| Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning | ICLR / 2026 | [Paper](https://arxiv.org/abs/2601.16163) |
| From Foresight to Forethought: VLM-In-the-Loop Policy Steering via Latent Alignment (FOREWARN) | RSS / 2025 | [Paper](https://arxiv.org/abs/2502.01828) · [DOI](https://doi.org/10.15607/RSS.2025.XXI.076) |
| Inference-Time Enhancement of Generative Robot Policies via Predictive World Modeling (GPC) | IEEE Robotics and Automation Letters / 2026 | [Paper](https://arxiv.org/abs/2502.00622) · [DOI](https://doi.org/10.1109/LRA.2026.3673995) |
| τ₀-VLA: a Hierarchical Robot Foundation Model with World-Model-Guided Test-Time Computation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2608.16885) |
| Unified World Models: Coupling Video and Action Diffusion for Pretraining on Large Robotic Datasets (UWM) | RSS / 2025 | [Paper](https://arxiv.org/abs/2504.02792) · [DOI](https://doi.org/10.15607/RSS.2025.XXI.015) |
| World Action Models are Zero-shot Policies (DreamZero) | arXiv / 2026 | [Paper](https://arxiv.org/abs/2602.15922) |
| Video Prediction Policy: A Generalist Robot Policy with Predictive Visual Representations (VPP) | ICML / 2025 | [Paper](https://arxiv.org/abs/2412.14803) |
| Predictive Inverse Dynamics Models are Scalable Learners for Robotic Manipulation (Seer) | ICLR / 2025 | [Paper](https://arxiv.org/abs/2412.15109) |
| Test-Time Scaling for World Action Models via Zero-Shot Geometric Evaluation (GeoBoN) | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.17454) |
| World-Coherent Decoding: Self-Verifying Test-Time Planning for World Action Models (WCD) | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.02159) |
| WorldArena: A Unified Benchmark for Evaluating Perception and Functional Utility of Embodied World Models<br><sub>Benchmark</sub> | arXiv / 2026 | [Paper](https://arxiv.org/abs/2602.08971) |
| World-in-World: World Models in a Closed-Loop World<br><sub>Benchmark</sub> | ICLR / 2026 | [Paper](https://arxiv.org/abs/2510.18135) |
| World Models That Know When They Don't Know: Controllable Video Generation with Calibrated Uncertainty | arXiv / 2025 | [Paper](https://arxiv.org/abs/2512.05927) |

<a id="chapter-6-4"></a>

### 6.4. Summary and Open Questions

| Paper | Venue / Year | Links |
| --- | --- | --- |
| What Matters in Orchestrating Robot Policies: A Systematic Study of Hierarchical VLA Agents | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.10267) |
| WorldArena: A Unified Benchmark for Evaluating Perception and Functional Utility of Embodied World Models<br><sub>Benchmark</sub> | arXiv / 2026 | [Paper](https://arxiv.org/abs/2602.08971) |
| World-in-World: World Models in a Closed-Loop World<br><sub>Benchmark</sub> | ICLR / 2026 | [Paper](https://arxiv.org/abs/2510.18135) |

<sub>Publication details follow the manuscript bibliography. A paper appears in every subsection that discusses it.</sub>

<a id="chapter-7"></a>

## 7. Agentic Feedback, Recovery and Capability Improvement

From interpreting execution outcomes to recovering tasks, retaining useful experience, and organizing further improvement.

**Chapter foundations**

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Deliberation for autonomous robots: A survey | Artificial Intelligence / 2017 | [Paper](https://doi.org/10.1016/j.artint.2014.11.003) |
| Inner monologue: Embodied reasoning through planning with language models | arXiv / 2022 | [Paper](https://arxiv.org/abs/2207.05608) |
| Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections | ICRA / 2024 | [Paper](https://doi.org/10.1109/ICRA57147.2024.10610455) |

<a id="chapter-7-1"></a>

### 7.1 Semantic Feedback and Outcome Evaluation

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Inner monologue: Embodied reasoning through planning with language models | arXiv / 2022 | [Paper](https://arxiv.org/abs/2207.05608) |
| Manipulate-Anything: Automating Real-World Robots using Vision-Language Models | CoRL / 2025 | [Paper](https://proceedings.mlr.press/v270/duan25a.html) |
| Towards the Harness of Embodied Agents | arXiv / 2026 | [Paper](https://arxiv.org/abs/2608.11246) |
| LIV: Language-Image Representations and Rewards for Robotic Control | ICML / 2023 | [Paper](https://proceedings.mlr.press/v202/ma23b.html) |
| RoboCLIP: One Demonstration is Enough to Learn Robot Policies | NeurIPS / 2023 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ae54ce310476218f26dd48c1626d5187-Abstract-Conference.html) |
| Vision Language Models are In-Context Value Learners | ICLR / 2025 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/54854cf15a24fff9f5134a8641136fe4-Abstract-Conference.html) |
| RL-VLM-F: Reinforcement Learning from Vision Language Foundation Model Feedback | ICML / 2024 | [Paper](https://proceedings.mlr.press/v235/wang24bn.html) |
| Real-World Offline Reinforcement Learning from Vision Language Model Feedback | IROS / 2025 | [Paper](https://doi.org/10.1109/IROS60139.2025.11246918) |
| RoboReward: General-Purpose Vision-Language Reward Models for Robotics | arXiv / 2026 | [Paper](https://arxiv.org/abs/2601.00675) |
| Robometer: Scaling General-Purpose Robotic Reward Models via Trajectory Comparisons | RSS / 2026 | [Paper](https://roboticsproceedings.org/rss22/p140.html) |

<a id="chapter-7-2"></a>

### 7.2 Closed-Loop Correction and Recovery

| Paper | Venue / Year | Links |
| --- | --- | --- |
| REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction | CoRL / 2023 | [Paper](https://proceedings.mlr.press/v229/liu23g.html) |
| AHA: A Vision-Language-Model for Detecting and Reasoning Over Failures in Robotic Manipulation | ICLR / 2025 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/70a06501001e1820fd1eb9ee821302d2-Abstract-Conference.html) |
| Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections | ICRA / 2024 | [Paper](https://doi.org/10.1109/ICRA57147.2024.10610455) |
| ASPIRE: Agentic /Skills Discovery for Robotics | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.00272) |
| RACER: Rich Language-Guided Failure Recovery Policies for Imitation Learning | ICRA / 2025 | [Paper](https://doi.org/10.1109/ICRA55743.2025.11127799) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.22435) |
| Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.08448) |
| CheckVLA: Execution-Time Verification with Action-Conditioned World Model for Long-Horizon Mobile Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.26789) |

<a id="chapter-7-3"></a>

### 7.3 Experience-Driven Adaptation and Learning

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections | ICRA / 2024 | [Paper](https://doi.org/10.1109/ICRA57147.2024.10610455) |
| Playful Agentic Robot Learning | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.19419) |
| Visual Verification Enables Inference-time Steering and Autonomous Policy Improvement | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.18247) |
| ASPIRE: Agentic /Skills Discovery for Robotics | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.00272) |
| Scaling Up and Distilling Down: Language-Guided Robot Skill Acquisition | CoRL / 2023 | [Paper](https://proceedings.mlr.press/v229/ha23a.html) |
| Bootstrap Your Own Skills: Learning to Solve New Tasks with Large Language Model Guidance | CoRL / 2023 | [Paper](https://proceedings.mlr.press/v229/zhang23a.html) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.22435) |
| VLAW: Iterative Co-Improvement of Vision-Language-Action Policy and World Model | arXiv / 2026 | [Paper](https://arxiv.org/abs/2602.12063) |
| Precise and dexterous robotic manipulation via human-in-the-loop reinforcement learning | Science Robotics / 2025 | [Paper](https://doi.org/10.1126/scirobotics.ads5033) |
| $\pi^*_0.6$: a VLA That Learns From Experience | arXiv / 2025 | [Paper](https://arxiv.org/abs/2511.14759) |
| A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning | Proceedings of the Fourteenth International Conference on Artificial Intelligence and Statistics / 2011 | [Paper](https://proceedings.mlr.press/v15/ross11a.html) |
| HG-DAgger: Interactive Imitation Learning with Human Experts | ICRA / 2019 | [Paper](https://doi.org/10.1109/ICRA.2019.8793698) |
| ThriftyDAgger: Budget-Aware Novelty and Risk Gating for Interactive Imitation Learning | CoRL / 2022 | [Paper](https://proceedings.mlr.press/v164/hoque22a.html) |
| ETA: A New Agentic Paradigm for Embodied Tasks | arXiv / 2026 | [Paper](https://arxiv.org/abs/2608.03924) |

<a id="chapter-7-4"></a>

### 7.4 Learning Harnesses and Recursive Self-Improvement

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Autort: Embodied foundation models for large scale orchestration of robotic agents | arXiv / 2024 | [Paper](https://arxiv.org/abs/2401.12963) |
| Playful Agentic Robot Learning | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.19419) |
| RoboClaw: An Agentic Framework for Scalable Long-Horizon Robotic Tasks | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.11558) |
| Eureka: Human-Level Reward Design via Coding Large Language Models | ICLR / 2024 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/70c26937fbf3d4600b69a129031b66ec-Abstract-Conference.html) |
| DrEureka: Language Model Guided Sim-To-Real Transfer | RSS / 2024 | [Paper](https://roboticsproceedings.org/rss20/p094.html) |
| HARBOR: A Harness Framework for Agentic Robot Reinforcement Learning | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.08610) |
| ENPIRE: Agentic Robot Policy Self-Improvement in the Real World | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.19980) |
| Bootstrap Your Own Skills: Learning to Solve New Tasks with Large Language Model Guidance | CoRL / 2023 | [Paper](https://proceedings.mlr.press/v229/zhang23a.html) |
| ASPIRE: Agentic /Skills Discovery for Robotics | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.00272) |
| Leave no Trace: Learning to Reset for Safe and Autonomous Reinforcement Learning | ICLR / 2018 | [Paper](https://openreview.net/forum?id=S1vuO-bCW) |
| Robot Fine-Tuning Made Easy: Pre-Training Rewards and Policies for Autonomous Real-World Reinforcement Learning | ICRA / 2024 | [Paper](https://doi.org/10.1109/ICRA57147.2024.10610421) |
| SERL: A Software Suite for Sample-Efficient Robotic Reinforcement Learning | ICRA / 2024 | [Paper](https://doi.org/10.1109/ICRA57147.2024.10610040) |
| Self-Evolving Embodied Agents via Skill-Harness Evolution | arXiv / 2026 | [Paper](https://arxiv.org/abs/2608.11350) |
| Darwin G\"odel Machine: Open-Ended Evolution of Self-Improving Agents | arXiv / 2025 | [Paper](https://arxiv.org/abs/2505.22954v1) |
| Hyperagents | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.19461v1) |
| ETA: A New Agentic Paradigm for Embodied Tasks | arXiv / 2026 | [Paper](https://arxiv.org/abs/2608.03924) |
| A Self-Improving Coding Agent | arXiv / 2025 | [Paper](https://arxiv.org/abs/2504.15228v2) |
| RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.27612v1) |
| What Stops Recursive Self-Improvement in Robotics? Lessons from 123 Rounds of Agentic Skill Discovery | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.31760v1) |

---

<a id="chapter-8"></a>

## 8. Benchmarks and Evaluation

Benchmarks organized by the capabilities they evaluate, followed by representative results and evidence scope.

<a id="chapter-8-1"></a>

### 8.1 Perception and State Representation

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Scanqa: 3d question answering for spatial scene understanding | CVPR / 2022 | [Paper](https://openaccess.thecvf.com/content/CVPR2022/html/Azuma_ScanQA_3D_Question_Answering_for_Spatial_Scene_Understanding_CVPR_2022_paper.html) |
| SQA3D: Situated Question Answering in 3D Scenes | ICLR / 2023 | [Paper](https://openreview.net/forum?id=IDJx97BC38) |
| OpenEQA: Embodied Question Answering in the Era of Foundation Models | CVPR / 2024 | [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Majumdar_OpenEQA_Embodied_Question_Answering_in_the_Era_of_Foundation_Models_CVPR_2024_paper.html) |
| ESI-Bench: Towards Embodied Spatial Intelligence that Closes the Perception-Action Loop | arXiv / 2026 | [Paper](https://arxiv.org/abs/2605.18746v2) |
| Vision-and-Language Navigation: Interpreting Visually-Grounded Navigation Instructions in Real Environments | CVPR / 2018 | [Paper](https://openaccess.thecvf.com/content_cvpr_2018/html/Anderson_Vision-and-Language_Navigation_Interpreting_CVPR_2018_paper.html) |
| REVERIE: Remote Embodied Visual Referring Expression in Real Indoor Environments | CVPR / 2020 | [Paper](https://openaccess.thecvf.com/content_CVPR_2020/html/Qi_REVERIE_Remote_Embodied_Visual_Referring_Expression_in_Real_Indoor_Environments_CVPR_2020_paper.html) |
| GOAT-Bench: A Benchmark for Multi-Modal Lifelong Navigation | CVPR / 2024 | [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Khanna_GOAT-Bench_A_Benchmark_for_Multi-Modal_Lifelong_Navigation_CVPR_2024_paper.html) |
| On Evaluation of Embodied Navigation Agents | arXiv / 2018 | [Paper](https://arxiv.org/abs/1807.06757v1) |
| RMBench: Memory-Dependent Robotic Manipulation Benchmark with Insights into Policy Design | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.01229) |
| MEMOBench: A Process Level Memory Benchmark for Robotic Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.07047) |
| RoboMemArena: A Comprehensive and Challenging Robotic Memory Benchmark | arXiv / 2026 | [Paper](https://arxiv.org/abs/2605.10921) |
| RoboMME: Benchmarking and Understanding Memory for Robotic Generalist Policies | ICML / 2026 | [Paper](https://proceedings.mlr.press/v306/dai26c.html) |
| MIKASA-Robo-VLA: Benchmarking Memory in VLA Models for Long-Horizon Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2610.00604v1) |

<a id="chapter-8-2"></a>

### 8.2 Action and Embodied Interaction

| Paper | Venue / Year | Links |
| --- | --- | --- |
| RLBench: The Robot Learning Benchmark & Learning Environment | ICRA / 2020 | [Paper](https://doi.org/10.1109/LRA.2020.2974707) |
| Demonstrating GPU Parallelized Robot Simulation and Rendering for Generalizable Embodied AI with ManiSkill3 | RSS / 2025 | [Paper](https://roboticsproceedings.org/rss21/p021.html) |
| ClevrSkills: Compositional Language And Visual Reasoning in Robotics | NeurIPS / 2024 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/439539557e9ba0d04055773ff1f3241c-Abstract-Datasets_and_Benchmarks_Track.html) |
| CALVIN: A Benchmark for Language-Conditioned Policy Learning for Long-Horizon Robot Manipulation Tasks | IEEE RA-L / 2022 | [Paper](https://doi.org/10.1109/LRA.2022.3180108) |
| VIMA: Robot Manipulation with Multimodal Prompts | ICML / 2023 | [Paper](https://proceedings.mlr.press/v202/jiang23b.html) |
| RoboCasa: Large-Scale Simulation of Household Tasks for Generalist Robots | RSS / 2024 | [Paper](https://roboticsproceedings.org/rss20/p050.html) |
| RoboCasa365: A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots | ICLR / 2026 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a05003fdb1e9562ab0c0a9719ea4de10-Abstract-Conference.html) |
| BEHAVIOR-1K: A Human-Centered, Embodied AI Benchmark with 1,000 Everyday Activities and Realistic Simulation | arXiv / 2024 | [Paper](https://arxiv.org/abs/2403.09227) |
| RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation | arXiv / 2025 | [Paper](https://arxiv.org/abs/2506.18088) |
| RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.04434v1) |
| DuoBench: A Reproducible Benchmark for Bimanual Manipulation in Simulation and the Real World | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.11901v1) |
| RoboEval: Where Robotic Manipulation Meets Structured and Scalable Evaluation | arXiv / 2025 | [Paper](https://arxiv.org/abs/2507.00435v2) |
| HomeRobot: Open-Vocabulary Mobile Manipulation | CoRL / 2023 | [Paper](https://proceedings.mlr.press/v229/yenamandra23a.html) |
| BiGym: A Demo-Driven Mobile Bi-Manual Manipulation Benchmark | CoRL / 2025 | [Paper](https://proceedings.mlr.press/v270/chernyadev25a.html) |
| DexArt: Benchmarking Generalizable Dexterous Manipulation With Articulated Objects | CVPR / 2023 | [Paper](https://openaccess.thecvf.com/content/CVPR2023/html/Bao_DexArt_Benchmarking_Generalizable_Dexterous_Manipulation_With_Articulated_Objects_CVPR_2023_paper.html) |
| FurnitureBench: Reproducible Real-World Benchmark for Long-Horizon Complex Manipulation | RSS / 2023 | [Paper](https://roboticsproceedings.org/rss19/p041.html) |
| FMB: A functional manipulation benchmark for generalizable robotic learning | The International Journal of Robotics Research / 2025 | [Paper](https://doi.org/10.1177/02783649241276017) |
| RobotWorld: Benchmarking Multimodal Agents for Robot Use Across Diverse Tasks and Embodiments | arXiv / 2026 | [Paper](https://arxiv.org/abs/2610.10409v1) |
| THE COLOSSEUM: A Benchmark for Evaluating Generalization for Robotic Manipulation | RSS / 2024 | [Paper](https://www.roboticsproceedings.org/rss20/p133.html) |
| LIBERO-PRO: Towards Robust and Fair Evaluation of Vision-Language-Action Models Beyond Memorization | arXiv / 2025 | [Paper](https://arxiv.org/abs/2510.03827) |
| LIBERO-Plus: A Progressive Robustness Benchmark for Visual-Language-Action Models | CVPR / 2026 | [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Fei_LIBERO-Plus_A_Progressive_Robustness_Benchmark_for_Visual-Language-Action_Models_CVPR_2026_paper.html) |
| Evaluating Real-World Robot Manipulation Policies in Simulation | CoRL / 2025 | [Paper](https://proceedings.mlr.press/v270/li25c.html) |
| REALM: A Real-to-Sim Validated Benchmark for Generalization in Robotic Manipulation | arXiv / 2025 | [Paper](https://arxiv.org/abs/2512.19562v1) |
| RoboArena: Distributed Real-World Evaluation of Generalist Robot Policies | CoRL / 2025 | [Paper](https://proceedings.mlr.press/v305/atreya25a.html) |

<a id="chapter-8-3"></a>

### 8.3 Decision-Making, Planning and Coordination

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Embodied Agent Interface: Benchmarking LLMs for Embodied Decision Making | NeurIPS / 2024 | [Paper](https://doi.org/10.52202/079017-3188) |
| EmbodiedBench: Comprehensive Benchmarking Multi-modal Large Language Models for Vision-Driven Embodied Agents | ICML / 2025 | [Paper](https://proceedings.mlr.press/v267/yang25f.html) |
| EmbodiedEval: Evaluate Multimodal LLMs as Embodied Agents | arXiv / 2025 | [Paper](https://arxiv.org/abs/2501.11858v1) |
| VLABench: A Large-Scale Benchmark for Language-Conditioned Robotics Manipulation with Long-Horizon Reasoning Tasks | ICCV / 2025 | [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Zhang_VLABench_A_Large-Scale_Benchmark_for_Language-Conditioned_Robotics_Manipulation_with_Long-Horizon_ICCV_2025_paper.html) |
| ALFRED: A Benchmark for Interpreting Grounded Instructions for Everyday Tasks | CVPR / 2020 | [Paper](https://openaccess.thecvf.com/content_CVPR_2020/html/Shridhar_ALFRED_A_Benchmark_for_Interpreting_Grounded_Instructions_for_Everyday_Tasks_CVPR_2020_paper.html) |
| ALFWorld: Aligning Text and Embodied Environments for Interactive Learning | ICLR / 2021 | [Paper](https://openreview.net/forum?id=OIX0YcCdTn) |
| RoboCerebra: A Large-scale Benchmark for Long-horizon Robotic Manipulation Evaluation | NeurIPS / 2025 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/aed3899aa23ae06868aeb2e2a856485d-Abstract-Datasets_and_Benchmarks_Track.html) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.22435) |
| ADAPT: Benchmarking Commonsense Planning under Unspecified Affordance Constraints | arXiv / 2026 | [Paper](https://arxiv.org/abs/2604.14902v2) |
| What Matters in Orchestrating Robot Policies: A Systematic Study of Hierarchical VLA Agents | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.10267) |
| WorldArena: A Unified Benchmark for Evaluating Perception and Functional Utility of Embodied World Models | arXiv / 2026 | [Paper](https://arxiv.org/abs/2602.08971) |
| RoboWM-Bench: A Benchmark for Evaluating World Models in Robotic Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2604.19092v2) |
| PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-agent Tasks | ICLR / 2025 | [Paper](https://openreview.net/forum?id=T5QLRRHyL1) |
| TEACh: Task-Driven Embodied Agents That Chat | AAAI / 2022 | [Paper](https://doi.org/10.1609/aaai.v36i2.20097) |
| Vision-and-Dialog Navigation | CoRL / 2020 | [Paper](https://proceedings.mlr.press/v100/thomason20a.html) |
| RoCo: Dialectic Multi-Robot Collaboration with Large Language Models | ICRA / 2024 | [Paper](https://doi.org/10.1109/ICRA57147.2024.10610855) |
| EMOS: Embodiment-aware Heterogeneous Multi-robot Operating System with LLM Agents | ICLR / 2025 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/8ec46cecdae5407662899c5f6698cd8b-Abstract-Conference.html) |
| Assistance Without Interruption: A Benchmark and LLM-based Framework for Non-Intrusive Human-Robot Assistance | arXiv / 2026 | [Paper](https://arxiv.org/abs/2605.01368v1) |

<a id="chapter-8-4"></a>

### 8.4 Feedback, Recovery and Capability Improvement

| Paper | Venue / Year | Links |
| --- | --- | --- |
| RoboVQA: Multimodal Long-Horizon Reasoning for Robotics | ICRA / 2024 | [Paper](https://doi.org/10.1109/ICRA57147.2024.10610216) |
| Same Trajectory, Contradictory Rewards (ROBORMBENCH): Paraphrase Fragility in Vision Language Reward Models | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.05401) |
| REPAIR-Bench: A Benchmark for Robot Error Perception And Interaction Recovery | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.29937v1) |
| SafeManip: A Property-Driven Benchmark for Temporal Safety Evaluation in Robotic Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2605.12386v1) |
| IS-Bench: Evaluating Interactive Safety of VLM-Driven Embodied Agents in Daily Household Tasks | arXiv / 2025 | [Paper](https://arxiv.org/abs/2506.16402v3) |
| LIBERO-RECOVER: Beyond Task Success Towards Failure Recovery in Robotic Manipulation Models | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.05178) |
| RoboRecover: Benchmarking Robot Policy Recovery under Execution Deviations | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.28952v1) |
| AgenticLab: A Real-World Robot Agent Platform that Can See, Think, and Act | arXiv / 2026 | [Paper](https://arxiv.org/abs/2602.01662v3) |
| LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning | NeurIPS / 2023 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/8c3c666820ea055a77726d66fc7d447f-Abstract-Datasets_and_Benchmarks.html) |
| Continual World: A Robotic Benchmark For Continual Reinforcement Learning | NeurIPS / 2021 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2021/hash/ef8446f35513a8d6aa2308357a268a7e-Abstract.html) |
| RoboCasa365: A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots | ICLR / 2026 | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a05003fdb1e9562ab0c0a9719ea4de10-Abstract-Conference.html) |
| CheckVLA: Execution-Time Verification with Action-Conditioned World Model for Long-Horizon Mobile Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.26789) |
| Playful Agentic Robot Learning | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.19419) |
| Visual Verification Enables Inference-time Steering and Autonomous Policy Improvement | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.18247) |
| Bootstrap Your Own Skills: Learning to Solve New Tasks with Large Language Model Guidance | CoRL / 2023 | [Paper](https://proceedings.mlr.press/v229/zhang23a.html) |
| ENPIRE: Agentic Robot Policy Self-Improvement in the Real World | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.19980) |

<a id="chapter-8-5"></a>

### 8.5 Representative Results and Mechanism-Level Evidence


<a id="chapter-8-5-1"></a>

#### 8.5.1 Functional Coverage of the Available Evidence

| Paper | Venue / Year | Links |
| --- | --- | --- |
| OpenEQA: Embodied Question Answering in the Era of Foundation Models | CVPR / 2024 | [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Majumdar_OpenEQA_Embodied_Question_Answering_in_the_Era_of_Foundation_Models_CVPR_2024_paper.html) |
| ESI-Bench: Towards Embodied Spatial Intelligence that Closes the Perception-Action Loop | arXiv / 2026 | [Paper](https://arxiv.org/abs/2605.18746v2) |
| GOAT-Bench: A Benchmark for Multi-Modal Lifelong Navigation | CVPR / 2024 | [Paper](https://openaccess.thecvf.com/content/CVPR2024/html/Khanna_GOAT-Bench_A_Benchmark_for_Multi-Modal_Lifelong_Navigation_CVPR_2024_paper.html) |
| RoboMME: Benchmarking and Understanding Memory for Robotic Generalist Policies | ICML / 2026 | [Paper](https://proceedings.mlr.press/v306/dai26c.html) |
| EmbodiedBench: Comprehensive Benchmarking Multi-modal Large Language Models for Vision-Driven Embodied Agents | ICML / 2025 | [Paper](https://proceedings.mlr.press/v267/yang25f.html) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2603.22435) |
| LIBERO-Agent: Evaluating General-Purpose Agents for Direct Embodied Manipulation | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.39507) |
| RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies | arXiv / 2026 | [Paper](https://arxiv.org/abs/2607.04434v1) |
| Opus 5.5 on RoboDojo-RC Tier 1 | Project / public report / 2026 | [Paper](https://robocurve.org/opus-5-5-robodojo-rc-tier-1/) |
| RobotWorld: Benchmarking Multimodal Agents for Robot Use Across Diverse Tasks and Embodiments | arXiv / 2026 | [Paper](https://arxiv.org/abs/2610.10409v1) |
| EmbodiedSWE: Coding Agents for Long Horizon Dexterous Robotics | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.27308v2) |
| Embodied Agent Interface: Benchmarking LLMs for Embodied Decision Making | NeurIPS / 2024 | [Paper](https://doi.org/10.52202/079017-3188) |
| PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-agent Tasks | ICLR / 2025 | [Paper](https://openreview.net/forum?id=T5QLRRHyL1) |
| RoCo: Dialectic Multi-Robot Collaboration with Large Language Models | ICRA / 2024 | [Paper](https://doi.org/10.1109/ICRA57147.2024.10610855) |
| RoboCerebra: A Large-scale Benchmark for Long-horizon Robotic Manipulation Evaluation | NeurIPS / 2025 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/aed3899aa23ae06868aeb2e2a856485d-Abstract-Datasets_and_Benchmarks_Track.html) |
| REPAIR-Bench: A Benchmark for Robot Error Perception And Interaction Recovery | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.29937v1) |
| AgenticLab: A Real-World Robot Agent Platform that Can See, Think, and Act | arXiv / 2026 | [Paper](https://arxiv.org/abs/2602.01662v3) |
| LIBERO-RECOVER: Beyond Task Success Towards Failure Recovery in Robotic Manipulation Models | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.05178) |
| RoboRecover: Benchmarking Robot Policy Recovery under Execution Deviations | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.28952v1) |
| LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning | NeurIPS / 2023 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/8c3c666820ea055a77726d66fc7d447f-Abstract-Datasets_and_Benchmarks.html) |

<a id="chapter-8-5-2"></a>

#### 8.5.2 From Model Capability to Reliable Task Execution

| Paper | Venue / Year | Links |
| --- | --- | --- |
| RobotWorld: Benchmarking Multimodal Agents for Robot Use Across Diverse Tasks and Embodiments | arXiv / 2026 | [Paper](https://arxiv.org/abs/2610.10409v1) |
| RoboDojo Official Leaderboard | Project / public report / 2026 | [Paper](https://robodojo-benchmark.com/leaderboard) |
| An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.24170) |

<a id="chapter-8-5-3"></a>

#### 8.5.3 When Does Organizing an Executor Improve Performance?

| Paper | Venue / Year | Links |
| --- | --- | --- |
| Systematically Exploring the Capabilities of GPT-6 Astra as Embodied Policies | arXiv / 2026 | [Paper](https://arxiv.org/abs/2609.38537) |
| What Matters in Orchestrating Robot Policies: A Systematic Study of Hierarchical VLA Agents | arXiv / 2026 | [Paper](https://arxiv.org/abs/2606.10267) |
| RoboCerebra: A Large-scale Benchmark for Long-horizon Robotic Manipulation Evaluation | NeurIPS / 2025 | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/aed3899aa23ae06868aeb2e2a856485d-Abstract-Datasets_and_Benchmarks_Track.html) |

<a id="chapter-8-5-4"></a>

#### 8.5.4 The Agentic Evaluation Gap and Physical Evidence


---

<a id="chapter-9"></a>

## 9. Challenges and Future Directions

<a id="chapter-10"></a>

## 10. Conclusion

---

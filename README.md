# Agentic Robotics: A Survey

A literature companion to **Agentic Robotics: A Survey**, organized around four connected functional perspectives: perception and state representation; agentic action interfaces and execution requirements; decision-making, planning and coordination; and closed-loop feedback and capability improvement.

These perspectives overlap. A work may appear in multiple sections when it supports different functional discussions. The organization is a reading map, not an exclusive classification or a fixed execution sequence.

**Manuscript alignment:** 29 October 2026. This companion follows the manuscript’s nine-section structure and includes all **257 distinct cited references**, including references in tables and captions. Entries are deduplicated within each section.

**Reading the references:** Publication links lead to publisher or official proceedings records where identified; arXiv links provide preprints or the specific versions discussed in the manuscript. Books, software, specifications, and project reports are labeled accordingly. Years follow the cited publication record and may differ from the conference event year or the initial arXiv submission year. Inclusion does not imply that every listed resource is peer reviewed.

<!-- Source manuscript revision: 75ad36190045198bc44bb06616bc8188e964986c; bibliography keys are retained in HTML comments for traceability. -->

## Table of Contents

- [1. Introduction](#chapter-1)
  - [1.1. Scope and Perspective](#chapter-1-1)
  - [1.2. Contributions and Organization](#chapter-1-2)
- [2. Background: Robot Autonomy, Foundation Models, and Embodied Interfaces](#chapter-2)
  - [2.1. Foundations of Robot Autonomy](#chapter-2-1)
  - [2.2. Foundation Models and Robot Capabilities](#chapter-2-2)
  - [2.3. Embodied Interfaces and Execution Mechanisms](#chapter-2-3)
- [3. Perception and State Representation](#chapter-3)
  - [3.1. Scene Understanding and Environment Representation](#chapter-3-1)
  - [3.2. Task-Relevant Information Selection and Access](#chapter-3-2)
  - [3.3. Dynamic State Maintenance and Environmental Memory](#chapter-3-3)
- [4. Agentic Action Interfaces and Execution Requirements](#chapter-4)
  - [4.1. Action Interfaces and Invocation Scope](#chapter-4-1)
  - [4.2. Action Specification and Input Requirements](#chapter-4-2)
  - [4.3. Execution Requirements and Feasibility Checks](#chapter-4-3)
- [5. Agentic Decision-Making, Planning and Coordination](#chapter-5)
  - [5.1. Action Proposal and Selection](#chapter-5-1)
  - [5.2. Task Planning and Execution Coordination](#chapter-5-2)
    - [5.2.1. Task Decomposition and Constraint Satisfaction](#chapter-5-2-1)
    - [5.2.2. Hierarchical Execution and Scheduling](#chapter-5-2-2)
    - [5.2.3. Multi-Robot and Human-Robot Coordination](#chapter-5-2-3)
  - [5.3. World Models and Predictive Action Evaluation](#chapter-5-3)
- [6. Closed-Loop Feedback and Capability Improvement](#chapter-6)
  - [6.1. Semantic Feedback and Outcome Evaluation](#chapter-6-1)
  - [6.2. Closed-Loop Correction and Recovery](#chapter-6-2)
  - [6.3. Adaptation and Learning from Experience](#chapter-6-3)
  - [6.4. Learning Harnesses and Recursive Self-Improvement](#chapter-6-4)
- [7. Benchmarks and Evaluation](#chapter-7)
  - [7.1. Perception and State Representation](#chapter-7-1)
  - [7.2. Action and Embodied Interaction](#chapter-7-2)
  - [7.3. Decision-Making, Planning and Coordination](#chapter-7-3)
  - [7.4. Closed-Loop Feedback and Capability Improvement](#chapter-7-4)
  - [7.5. Comparative Results and Evaluation Gaps](#chapter-7-5)
    - [7.5.1. Performance across Models and Tasks](#chapter-7-5-1)
    - [7.5.2. Within-Study Configuration Comparisons](#chapter-7-5-2)
    - [7.5.3. Coverage and Remaining Evaluation Needs](#chapter-7-5-3)
- [8. Challenges and Future Directions](#chapter-8)
  - [8.1. Organizing Available Capabilities for Task Execution](#chapter-8-1)
  - [8.2. Coordinating Decisions and Execution under Uncertainty](#chapter-8-2)
  - [8.3. From Task Adaptation to Continual Capability Improvement](#chapter-8-3)
  - [8.4. Evaluating Sustained Autonomy and Capability Improvement](#chapter-8-4)
- [9. Conclusion](#chapter-9)

<a id="chapter-1"></a>

## 1. Introduction

Agentic robotics studies how robotic systems organize and adapt physical behavior toward specified goals. The survey connects the information available to a system, the behaviors it can invoke, the decisions it makes during execution, and the ways it uses outcomes to recover or improve. Stronger model capabilities motivate this investigation, but physical effectiveness depends on the complete system and its operating conditions.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Deliberation for autonomous robots: A survey <!-- bib:ingrand2017deliberation --> | Artificial Intelligence / 2017 | [Publication](https://doi.org/10.1016/j.artint.2014.11.003) |
| Integrated Task and Motion Planning <!-- bib:garrett2021integrated --> | Annual Review of Control, Robotics, and Autonomous Systems / 2021 | [Publication](https://doi.org/10.1146/annurev-control-091420-084139) |
| GPT-6 Astra: A New Generation of Intelligence <!-- bib:openai2026astraintro --> | Official model release report / 2026 | [Official source](https://openai.com/index/gpt-6-astra/) |
| Introducing Claude Opus 5.5 <!-- bib:anthropic2026opus55intro --> | Official model release report / 2026 | [Official source](https://www.anthropic.com/claude-opus-5-5) |
| An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond <!-- bib:zhang2026unexpectedrobotpolicyearly --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.24170) |
| PaLM-E: An Embodied Multimodal Language Model <!-- bib:pmlr-v202-driess23a --> | ICML / 2023 | [Publication](https://proceedings.mlr.press/v202/driess23a.html) |
| RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control <!-- bib:pmlr-v229-zitkovich23a --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/zitkovich23a.html) |
| V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning <!-- bib:assran2025v --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2506.09985) |
| World Action Models are Zero-shot Policies <!-- bib:ye2026dreamzero --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2602.15922) |
| LLM+P: Empowering Large Language Models with Optimal Planning Proficiency <!-- bib:liu2023llmp --> | arXiv preprint / 2023 | [arXiv](https://arxiv.org/abs/2304.11477) |
| Code as Policies: Language Model Programs for Embodied Control <!-- bib:liang2023code --> | ICRA / 2023 | [Publication](https://doi.org/10.1109/icra48891.2023.10160591) |
| Gemini Robotics 1.5: Pushing the Frontier of Generalist Robots with Advanced Embodied Reasoning, Thinking, and Motion Transfer <!-- bib:geminiroboticsteam2025gr15 --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2510.03342) |
| A Review of Robot Learning for Manipulation: Challenges, Representations, and Algorithms <!-- bib:kroemer2021review --> | Journal of Machine Learning Research / 2021 | [Publication](https://www.jmlr.org/beta/papers/v22/19-804.html) |
| π*₀.₆: a VLA That Learns From Experience <!-- bib:intelligence2025pi06vlalearnsexperience --> | RSS / 2026 | [Publication](https://doi.org/10.15607/RSS.2026.XXII.087) · [arXiv](https://arxiv.org/abs/2511.14759) |
| RoboClaw: An Agentic Framework for Scalable Long-Horizon Robotic Tasks <!-- bib:li2026roboclawagenticframeworkscalable --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2603.11558) |

<a id="chapter-1-1"></a>

### 1.1. Scope and Perspective

The focus is on systems in which foundation models contribute to behavioral organization, together with the classical and learned mechanisms that support them. Autonomy is assessed at the system level: goals, subgoals, observations, and interventions supplied externally must be distinguished from choices made by the system. Learning and capability acquisition are included where present, rather than required of every agentic system.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Foundation models in robotics: Applications, challenges, and the future <!-- bib:firoozi2025foundation --> | The International Journal of Robotics Research / 2025 | [Publication](https://doi.org/10.1177/02783649241281508) |
| Towards Embodied Agentic AI: Review and Classification of LLM- and VLM-Driven Robot Autonomy and Interaction <!-- bib:salimpour2025towards --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2508.05294) |
| Agentic LLM-based robotic systems for real-world applications: a review on their agenticness and ethics <!-- bib:raptis2025agentic --> | Frontiers in Robotics and AI / 2025 | [Publication](https://doi.org/10.3389/frobt.2025.1605405) |

<a id="chapter-1-2"></a>

### 1.2. Contributions and Organization

The survey contributes a functional perspective on autonomous robotic behavior, a synthesis of the links between behavioral organization and physical execution, and an evaluation analysis that distinguishes supplied support from decisions a system must make for itself. Sections 3–6 develop the four functional perspectives; Section 7 examines benchmarks and comparative evidence; Section 8 discusses remaining challenges.


<a id="chapter-2"></a>

## 2. Background: Robot Autonomy, Foundation Models, and Embodied Interfaces

Classical autonomy provides the foundations for interpreting what foundation models add to robotic systems. This section connects partial observability, planning, temporally extended actions, and execution architectures to model capabilities and embodied interfaces.


<a id="chapter-2-1"></a>

### 2.1. Foundations of Robot Autonomy

Partial observability requires a robot to reason from incomplete observations and retained information. Task and motion planning, feedback control, layered architectures, and options provide complementary ways to organize decisions and execution at different levels of abstraction.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Deliberation for autonomous robots: A survey <!-- bib:ingrand2017deliberation --> | Artificial Intelligence / 2017 | [Publication](https://doi.org/10.1016/j.artint.2014.11.003) |
| A Review of Robot Learning for Manipulation: Challenges, Representations, and Algorithms <!-- bib:kroemer2021review --> | Journal of Machine Learning Research / 2021 | [Publication](https://www.jmlr.org/beta/papers/v22/19-804.html) |
| Planning and acting in partially observable stochastic domains <!-- bib:kaelbling1998planning --> | Artificial Intelligence / 1998 | [Publication](https://doi.org/10.1016/s0004-3702%2898%2900023-x) |
| Partially Observable Markov Decision Processes in Robotics: A Survey <!-- bib:lauri2023pomdp --> | IEEE Transactions on Robotics / 2023 | [Publication](https://doi.org/10.1109/TRO.2022.3200138) · [arXiv](https://arxiv.org/abs/2209.10342) |
| Strips: A new approach to the application of theorem proving to problem solving <!-- bib:fikes1971strips --> | Artificial Intelligence / 1971 | [Publication](https://doi.org/10.1016/0004-3702%2871%2990010-5) |
| Automated Planning and Acting <!-- bib:ghallab2016acting --> | Cambridge University Press / 2016 | [Publication](https://doi.org/10.1017/cbo9781139583923) |
| Planning Algorithms <!-- bib:lavalle2006planning --> | Cambridge University Press / 2006 | [Publication](https://doi.org/10.1017/CBO9780511546877) |
| Springer Handbook of Robotics <!-- bib:siciliano2016springer --> | Springer / 2016 | [Publication](https://doi.org/10.1007/978-3-319-32552-1) |
| Integrated Task and Motion Planning <!-- bib:garrett2021integrated --> | Annual Review of Control, Robotics, and Autonomous Systems / 2021 | [Publication](https://doi.org/10.1146/annurev-control-091420-084139) |
| On three-layer architectures <!-- bib:gat1998three --> | Artificial Intelligence and Mobile Robots (book chapter) / 1998 | [Author PDF](https://flownet.com/gat/papers/tla.pdf) |
| The State of Robot Motion Generation <!-- bib:bekris2024state --> | ISRR / 2024 | [arXiv](https://arxiv.org/abs/2410.12172) |
| Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning <!-- bib:sutton1999between --> | Artificial Intelligence / 1999 | [Publication](https://doi.org/10.1016/S0004-3702%2899%2900052-1) |

<a id="chapter-2-2"></a>

### 2.2. Foundation Models and Robot Capabilities

Language, vision-language, vision-language-action, predictive, and evaluation models provide different outputs and interfaces. Their roles in a system depend on how those outputs support scene interpretation, action generation, prediction, or outcome assessment; a model family does not determine a fixed architectural role.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| On the Opportunities and Risks of Foundation Models <!-- bib:bommasani2021opportunities --> | arXiv preprint / 2021 | [arXiv](https://arxiv.org/abs/2108.07258) |
| Foundation Models for Decision Making: Problems, Methods, and Opportunities <!-- bib:yang2023foundation --> | arXiv preprint / 2023 | [arXiv](https://arxiv.org/abs/2303.04129) |
| An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond <!-- bib:zhang2026unexpectedrobotpolicyearly --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.24170) |
| Open X-Embodiment: Robotic Learning Datasets and RT-X Models <!-- bib:oneill2024open --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/icra57147.2024.10611477) |
| DROID: A Large-Scale In-The-Wild Robot Manipulation Dataset <!-- bib:khazatsky2024droid --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.120) |
| Octo: An Open-Source Generalist Robot Policy <!-- bib:ghosh2024octo --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.090) |
| Scaling Proprioceptive-Visual Learning with Heterogeneous Pre-trained Transformers <!-- bib:wang2024hpt --> | NeurIPS / 2024 | [Publication](https://doi.org/10.52202/079017-3952) |
| A Survey on Vision--Language--Action Models for Embodied AI <!-- bib:ma2026vlasurvey --> | IEEE Transactions on Neural Networks and Learning Systems / 2026 | [Publication](https://doi.org/10.1109/TNNLS.2025.3650584) · [arXiv](https://arxiv.org/abs/2405.14093) |
| FAST: Efficient Action Tokenization for Vision-Language-Action Models <!-- bib:pertsch2025fast --> | RSS / 2025 | [Publication](https://doi.org/10.15607/RSS.2025.XXI.012) · [arXiv](https://arxiv.org/abs/2501.09747) |
| π₀: A Vision-Language-Action Flow Model for General Robot Control <!-- bib:black2024pi0 --> | RSS / 2025 | [Publication](https://doi.org/10.15607/RSS.2025.XXI.010) · [arXiv](https://arxiv.org/abs/2410.24164) |
| π₀.₇: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities <!-- bib:ai2026pi07 --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2604.15483) |
| PaLM-E: An Embodied Multimodal Language Model <!-- bib:pmlr-v202-driess23a --> | ICML / 2023 | [Publication](https://proceedings.mlr.press/v202/driess23a.html) |
| Vision-Language Models as Success Detectors <!-- bib:du2023vision --> | CoLLAs / 2023 | [Publication](https://proceedings.mlr.press/v232/du23b.html) · [arXiv](https://arxiv.org/abs/2303.07280) |
| RoboReward: General-Purpose Vision-Language Reward Models for Robotics <!-- bib:lee2026roboreward --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2601.00675) |
| SAM 2: Segment Anything in Images and Videos <!-- bib:ravi2025sam2 --> | ICLR / 2025 | [arXiv](https://arxiv.org/abs/2408.00714) |
| Gemini Robotics 1.5: Pushing the Frontier of Generalist Robots with Advanced Embodied Reasoning, Thinking, and Motion Transfer <!-- bib:geminiroboticsteam2025gr15 --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2510.03342) |
| Language Models are Few-Shot Learners <!-- bib:brown2020language --> | NeurIPS / 2020 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2020/hash/1457c0d6bfcb4967418bfb8ac142f64a-Abstract.html) · [arXiv](https://arxiv.org/abs/2005.14165) |
| Learning Transferable Visual Models From Natural Language Supervision <!-- bib:radford2021clip --> | ICML / 2021 | [Publication](https://proceedings.mlr.press/v139/radford21a.html) |
| RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control <!-- bib:pmlr-v229-zitkovich23a --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/zitkovich23a.html) |
| V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning <!-- bib:assran2025v --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2506.09985) |
| Cosmos World Foundation Model Platform for Physical AI <!-- bib:agarwal2025cosmos --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2501.03575) |
| Vision Language Models are In-Context Value Learners <!-- bib:ma2025gvl --> | ICLR / 2025 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2025/hash/54854cf15a24fff9f5134a8641136fe4-Abstract-Conference.html) |

<a id="chapter-2-3"></a>

### 2.3. Embodied Interfaces and Execution Mechanisms

An embodied interface connects a decision component to an executable capability. The survey examines invocation, supported behavior, execution conditions, returned results and status, and control return, while distinguishing an accepted request or terminated invocation from a verified task outcome.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Strips: A new approach to the application of theorem proving to problem solving <!-- bib:fikes1971strips --> | Artificial Intelligence / 1971 | [Publication](https://doi.org/10.1016/0004-3702%2871%2990010-5) |
| Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning <!-- bib:sutton1999between --> | Artificial Intelligence / 1999 | [Publication](https://doi.org/10.1016/S0004-3702%2899%2900052-1) |
| From Skills to Symbols: Learning Symbolic Representations for Abstract High-Level Planning <!-- bib:konidaris2018skills --> | Journal of Artificial Intelligence Research / 2018 | [Publication](https://doi.org/10.1613/jair.5575) |
| Robot Operating System 2: Design, architecture, and uses in the wild <!-- bib:macenski2022ros2 --> | Science Robotics / 2022 | [Publication](https://doi.org/10.1126/scirobotics.abm6074) · [arXiv](https://arxiv.org/abs/2211.07752) |
| Behavior Trees in Robotics and AI: An Introduction <!-- bib:colledanchise2018behavior --> | CRC Press / 2018 | [Publication](https://doi.org/10.1201/9780429489105) · [arXiv](https://arxiv.org/abs/1709.00084) |
| SkiROS2: A Skill-Based Robot Control Platform for ROS <!-- bib:mayr2023skiros2 --> | IROS / 2023 | [Publication](https://doi.org/10.1109/IROS55552.2023.10342216) |
| Toolformer: Language Models Can Teach Themselves to Use Tools <!-- bib:schick2023toolformer --> | NeurIPS / 2023 | [Publication](https://doi.org/10.52202/075280-2997) · [arXiv](https://arxiv.org/abs/2302.04761) |
| ReAct: Synergizing Reasoning and Acting in Language Models <!-- bib:yao2023react --> | ICLR / 2023 | [arXiv](https://arxiv.org/abs/2210.03629) |
| Model Context Protocol Specification, Revision 2024-11-05 <!-- bib:anthropic2024mcp --> | Protocol specification / 2024 | [Official source](https://modelcontextprotocol.io/specification/2024-11-05) |
| ROS-MCP-Server: Connect AI Models with Robots using MCP and ROS <!-- bib:varghese2025rosmcp --> | GitHub software repository / 2025 | [Official source](https://github.com/robotmcp/ros-mcp-server) |
| The symbol grounding problem <!-- bib:harnad1990symbol --> | Physica D: Nonlinear Phenomena / 1990 | [Publication](https://doi.org/10.1016/0167-2789%2890%2990087-6) |
| The Ecological Approach to Visual Perception <!-- bib:gibson1979ecological --> | Houghton Mifflin (original edition) / 1979 | [2014 reissue](https://doi.org/10.4324/9781315740218) |
| Affordances in Robotic Tasks -- A Survey <!-- bib:ardon2020affordances --> | arXiv preprint / 2020 | [arXiv](https://arxiv.org/abs/2004.07400) |

<a id="chapter-3"></a>

## 3. Perception and State Representation

Perception and memory make environmental information available for decisions. The analysis separates how a scene is represented, how task-relevant information is selected or queried, and how retained information is updated when the environment changes.


<a id="chapter-3-1"></a>

### 3.1. Scene Understanding and Environment Representation

Visual observations, metric and semantic maps, and object-centered relational records expose different properties of a scene. Their usefulness depends on the information needed by the action interface, the accuracy of the underlying perception, and whether object identities and relations remain consistent during interaction.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| PaLM-E: An Embodied Multimodal Language Model <!-- bib:pmlr-v202-driess23a --> | ICML / 2023 | [Publication](https://proceedings.mlr.press/v202/driess23a.html) |
| RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control <!-- bib:pmlr-v229-zitkovich23a --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/zitkovich23a.html) |
| Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models <!-- bib:shi2025hi --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/shi25d.html) · [arXiv](https://arxiv.org/abs/2502.19417) |
| Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents <!-- bib:zhang2026harnessvla --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.08448) |
| Visual Language Maps for Robot Navigation <!-- bib:VLMaps --> | ICRA / 2023 | [Publication](https://doi.org/10.1109/icra48891.2023.10160969) |
| ConceptFusion: Open-set multimodal 3D mapping <!-- bib:Conceptfusion --> | RSS / 2023 | [Publication](https://doi.org/10.15607/RSS.2023.XIX.066) · [arXiv](https://arxiv.org/abs/2302.07241) |
| Language-Grounded Dynamic Scene Graphs for Interactive Object Search With Mobile Manipulation <!-- bib:MoMaLLM --> | IEEE Robotics and Automation Letters / 2024 | [Publication](https://doi.org/10.1109/lra.2024.3441495) · [arXiv](https://arxiv.org/abs/2403.08605) |
| SG-Nav: Online 3D Scene Graph Prompting for LLM-based Zero-shot Object Navigation <!-- bib:sg-nav --> | NeurIPS / 2024 | [Publication](https://doi.org/10.52202/079017-0171) |
| Towards the Harness of Embodied Agents <!-- bib:wang2026thea --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.11246) |
| Hydra: A Real-time Spatial Perception System for 3D Scene Graph Construction and Optimization <!-- bib:hydra --> | RSS / 2022 | [Publication](https://doi.org/10.15607/RSS.2022.XVIII.050) · [arXiv](https://arxiv.org/abs/2201.13360) |
| ConceptGraphs: Open-Vocabulary 3D Scene Graphs for Perception and Planning <!-- bib:Conceptgraphs --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/icra57147.2024.10610243) |
| Hierarchical Open-Vocabulary 3D Scene Graphs for Language-Grounded Robot Navigation <!-- bib:HOV-SG --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.077) |

<a id="chapter-3-2"></a>

### 3.2. Task-Relevant Information Selection and Access

Task context can be selected during representation construction, retrieved from stored records, or obtained through perception tools. Efficient selection must retain behavioral dependencies and allow missing detail to be recovered; hiding information from the current context is different from never storing it.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| <i>Clio:</i> Real-Time Task-Driven Open-Set 3D Scene Graphs <!-- bib:Clio --> | IEEE Robotics and Automation Letters / 2024 | [Publication](https://doi.org/10.1109/lra.2024.3451395) · [arXiv](https://arxiv.org/abs/2404.13696) |
| Taskography: Evaluating robot task planning over large 3D scene graphs <!-- bib:agia2022taskography --> | CoRL proceedings / 2022 | [Publication](https://proceedings.mlr.press/v164/agia22a.html) · [arXiv](https://arxiv.org/abs/2207.05006) |
| SayPlan: Grounding Large Language Models using 3D Scene Graphs for Scalable Robot Task Planning <!-- bib:rana2023sayplan --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/rana23a.html) · [arXiv](https://arxiv.org/abs/2307.06135) |
| Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models <!-- bib:shi2025hi --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/shi25d.html) · [arXiv](https://arxiv.org/abs/2502.19417) |
| Towards the Harness of Embodied Agents <!-- bib:wang2026thea --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.11246) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation <!-- bib:c5capx --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/fu26u.html) · [arXiv](https://arxiv.org/abs/2603.22435) |
| Instruct2Act: Mapping Multi-modality Instructions to Robotic Actions with Large Language Model <!-- bib:c5instruct2act --> | arXiv preprint / 2023 | [arXiv](https://arxiv.org/abs/2305.11176) |
| Demonstrating OK-Robot: What Really Matters in Integrating Open-Knowledge Models for Robotics <!-- bib:liu2024okrobot --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.091) |
| EmbodiedRAG: Dynamic 3D Scene Graph Retrieval for Efficient and Scalable Robot Task Planning <!-- bib:EmbodiedRAGSceneGraph --> | arXiv preprint / 2024 | [arXiv](https://arxiv.org/abs/2410.23968) |

<a id="chapter-3-3"></a>

### 3.3. Dynamic State Maintenance and Environmental Memory

Historical evidence can condition an action policy or support higher-level reasoning. Descriptions, snapshots, and spatial or relational records preserve different information, while state-update mechanisms must distinguish a past observation or issued command from evidence of the current physical state.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| MemoryVLA: Perceptual-Cognitive Memory in Vision-Language-Action Models for Robotic Manipulation <!-- bib:MemoryVLA --> | ICLR / 2026 | [Publication](https://iclr.cc/virtual/2026/poster/10011504) · [arXiv](https://arxiv.org/abs/2508.19236) |
| RoboMemory: A Brain-inspired Multi-memory Agentic Framework for Interactive Environmental Learning in Physical Embodied Systems <!-- bib:RoboMemory --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2508.01415) |
| ReMEmbR: Building and Reasoning Over Long-Horizon Spatio-Temporal Memory for Robot Navigation <!-- bib:ReMEmbR --> | ICRA / 2025 | [Publication](https://doi.org/10.1109/icra55743.2025.11127706) · [arXiv](https://arxiv.org/abs/2409.13682) |
| 3D-Mem: 3D Scene Memory for Embodied Exploration and Reasoning <!-- bib:ThreeDMem --> | CVPR / 2025 | [Publication](https://doi.org/10.1109/cvpr52734.2025.01612) · [arXiv](https://arxiv.org/abs/2411.17735) |
| Statler: State-Maintaining Language Models for Embodied Reasoning <!-- bib:Statler --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/icra57147.2024.10610634) · [arXiv](https://arxiv.org/abs/2306.17840) |
| Dynamem: Online Dynamic Spatio-Semantic Memory for Open World Mobile Manipulation <!-- bib:DynaMem --> | ICRA / 2025 | [Publication](https://doi.org/10.1109/icra55743.2025.11127619) · [arXiv](https://arxiv.org/abs/2411.04999) |
| Language-Grounded Dynamic Scene Graphs for Interactive Object Search With Mobile Manipulation <!-- bib:MoMaLLM --> | IEEE Robotics and Automation Letters / 2024 | [Publication](https://doi.org/10.1109/lra.2024.3441495) · [arXiv](https://arxiv.org/abs/2403.08605) |
| Towards the Harness of Embodied Agents <!-- bib:wang2026thea --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.11246) |

<a id="chapter-4"></a>

## 4. Agentic Action Interfaces and Execution Requirements

An agent must relate an intended operation to available execution capabilities and the current scene. This section examines the scope of a single invocation, the information required to specify it, and the execution conditions that can be checked or enforced.


<a id="chapter-4-1"></a>

### 4.1. Action Interfaces and Invocation Scope

Skills, learned policies, and generated programs differ in the behavior covered by one invocation and in what they handle internally. Invocation scope, stopping conditions, and delegated control determine which choices remain with the caller.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Do As I Can, Not As I Say: Grounding Language in Robotic Affordances <!-- bib:ahn2022can --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v205/ichter23a.html) · [arXiv](https://arxiv.org/abs/2204.01691) |
| Language-Grounded Dynamic Scene Graphs for Interactive Object Search With Mobile Manipulation <!-- bib:MoMaLLM --> | IEEE Robotics and Automation Letters / 2024 | [Publication](https://doi.org/10.1109/lra.2024.3441495) · [arXiv](https://arxiv.org/abs/2403.08605) |
| Sequential Composition of Dynamically Dexterous Robot Behaviors <!-- bib:burridge1999sequential --> | The International Journal of Robotics Research / 1999 | [Publication](https://doi.org/10.1177/02783649922066385) |
| SkiROS2: A Skill-Based Robot Control Platform for ROS <!-- bib:mayr2023skiros2 --> | IROS / 2023 | [Publication](https://doi.org/10.1109/IROS55552.2023.10342216) |
| Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models <!-- bib:shi2025hi --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/shi25d.html) · [arXiv](https://arxiv.org/abs/2502.19417) |
| CLIPort: What and Where Pathways for Robotic Manipulation <!-- bib:c5cliport --> | CoRL proceedings / 2022 | [Publication](https://proceedings.mlr.press/v164/shridhar22a.html) · [arXiv](https://arxiv.org/abs/2109.12098) |
| RT-H: Action Hierarchies using Language <!-- bib:c5rth --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.049) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation <!-- bib:c5capx --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/fu26u.html) · [arXiv](https://arxiv.org/abs/2603.22435) |
| Towards the Harness of Embodied Agents <!-- bib:wang2026thea --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.11246) |
| Robots That Ask For Help: Uncertainty Alignment for Large Language Model Planners <!-- bib:ren2023knowno --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/ren23a.html) · [arXiv](https://arxiv.org/abs/2307.01928) |
| Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware <!-- bib:c5act --> | RSS / 2023 | [Publication](https://doi.org/10.15607/RSS.2023.XIX.016) · [arXiv](https://arxiv.org/abs/2304.13705) |
| Real-Time Execution of Action Chunking Flow Policies <!-- bib:black2025rtc --> | NeurIPS / 2025 | [Publication](https://doi.org/10.52202/085713-1122) · [arXiv](https://arxiv.org/abs/2506.07339) |
| Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents <!-- bib:zhang2026harnessvla --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.08448) |

<a id="chapter-4-2"></a>

### 4.2. Action Specification and Input Requirements

Action specifications may use language, object references, spatial targets, visual inputs, or program parameters. The required grounding depends on the interface: information that is sufficient for requesting a skill may not be sufficient for specifying robot motion directly.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Towards the Harness of Embodied Agents <!-- bib:wang2026thea --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.11246) |
| Enabling Extensible Embodied Capabilities with Tools <!-- bib:c5etp --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2605.26637) |
| Robot Operating System 2: Design, architecture, and uses in the wild <!-- bib:macenski2022ros2 --> | Science Robotics / 2022 | [Publication](https://doi.org/10.1126/scirobotics.abm6074) · [arXiv](https://arxiv.org/abs/2211.07752) |
| SkiROS2: A Skill-Based Robot Control Platform for ROS <!-- bib:mayr2023skiros2 --> | IROS / 2023 | [Publication](https://doi.org/10.1109/IROS55552.2023.10342216) |
| HAMSTER: Hierarchical Action Models For Open-World Robot Manipulation <!-- bib:li2025hamster --> | ICLR / 2025 | [arXiv](https://arxiv.org/abs/2502.05485) |
| PIVOT: Iterative Visual Prompting Elicits Actionable Knowledge for VLMs <!-- bib:c5pivot --> | ICML / 2024 | [Publication](https://proceedings.mlr.press/v235/nasiriany24a.html) · [arXiv](https://arxiv.org/abs/2402.07872) |
| VIA: Visual Interface Agent for Robot Control <!-- bib:c5visualinterface --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.11119v1) |
| Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents <!-- bib:zhang2026harnessvla --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.08448) |
| Code as Policies: Language Model Programs for Embodied Control <!-- bib:liang2023code --> | ICRA / 2023 | [Publication](https://doi.org/10.1109/icra48891.2023.10160591) |
| Instruct2Act: Mapping Multi-modality Instructions to Robotic Actions with Large Language Model <!-- bib:c5instruct2act --> | arXiv preprint / 2023 | [arXiv](https://arxiv.org/abs/2305.11176) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation <!-- bib:c5capx --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/fu26u.html) · [arXiv](https://arxiv.org/abs/2603.22435) |
| DexHoldem: An Agentic Robotics Benchmark for Dexterous Manipulation in Texas Hold'em <!-- bib:chen2026dexholdem --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2605.18727) |

<a id="chapter-4-3"></a>

### 4.3. Execution Requirements and Feasibility Checks

Planning and runtime mechanisms can search for feasible parameters, check modeled constraints, or restrict execution. These checks have specific scopes; call acceptance, successful checking, primitive termination, and observed task success must remain distinct.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents <!-- bib:zhang2026harnessvla --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.08448) |
| DexHoldem: An Agentic Robotics Benchmark for Dexterous Manipulation in Texas Hold'em <!-- bib:chen2026dexholdem --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2605.18727) |
| Integrated Task and Motion Planning <!-- bib:garrett2021integrated --> | Annual Review of Control, Robotics, and Autonomous Systems / 2021 | [Publication](https://doi.org/10.1146/annurev-control-091420-084139) |
| LLM3:Large Language Model-based Task and Motion Planning with Motion Failure Reasoning <!-- bib:wang2024llm3 --> | IROS / 2024 | [Publication](https://doi.org/10.1109/IROS58592.2024.10801328) · [arXiv](https://arxiv.org/abs/2403.11552) |
| Trust the PRoC3S: Solving Long-Horizon Robotics Problems with LLMs and Constraint Satisfaction <!-- bib:curtis2024proc3s --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/curtis25a.html) |
| Towards the Harness of Embodied Agents <!-- bib:wang2026thea --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.11246) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation <!-- bib:c5capx --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/fu26u.html) · [arXiv](https://arxiv.org/abs/2603.22435) |

<a id="chapter-5"></a>

## 5. Agentic Decision-Making, Planning and Coordination

Decision-making connects available actions to task goals. The survey examines proposal and selection, planning and execution coordination, and the use of predicted outcomes to guide action selection or generation.


<a id="chapter-5-1"></a>

### 5.1. Action Proposal and Selection

An agent may select grounded skills, generate programs or objectives, or propose actions directly. Candidate evaluation and uncertainty-aware deferral support these choices, but depend on the available candidates, the evaluator, and the action interface.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Cognitive Architectures for Language Agents <!-- bib:sumers2024coala --> | Transactions on Machine Learning Research / 2024 | [arXiv](https://arxiv.org/abs/2309.02427) |
| Do As I Can, Not As I Say: Grounding Language in Robotic Affordances <!-- bib:ahn2022can --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v205/ichter23a.html) · [arXiv](https://arxiv.org/abs/2204.01691) |
| SayCanPay: Heuristic Planning with Large Language Models Using Learnable Domain Knowledge <!-- bib:hazra2024saycanpay --> | AAAI / 2024 | [Publication](https://doi.org/10.1609/aaai.v38i18.29991) · [arXiv](https://arxiv.org/abs/2308.12682) |
| Grounded Decoding: Guiding Text Generation with Grounded Models for Embodied Agents <!-- bib:huang2023grounded --> | NeurIPS / 2023 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2023/hash/bb3cfcb0284642a973dd631ec9184f2f-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2303.00855) |
| Code as Policies: Language Model Programs for Embodied Control <!-- bib:liang2023code --> | ICRA / 2023 | [Publication](https://doi.org/10.1109/icra48891.2023.10160591) |
| VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models <!-- bib:huang2023voxposer --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/huang23b.html) · [arXiv](https://arxiv.org/abs/2307.05973) |
| RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control <!-- bib:pmlr-v229-zitkovich23a --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/zitkovich23a.html) |
| OpenVLA: An Open-Source Vision-Language-Action Model <!-- bib:kim2024openvla --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/kim25c.html) · [arXiv](https://arxiv.org/abs/2406.09246) |
| π₀: A Vision-Language-Action Flow Model for General Robot Control <!-- bib:black2024pi0 --> | RSS / 2025 | [Publication](https://doi.org/10.15607/RSS.2025.XXI.010) · [arXiv](https://arxiv.org/abs/2410.24164) |
| π₀.₅: a Vision-Language-Action Model with Open-World Generalization <!-- bib:intelligence2025pi05visionlanguageactionmodelopenworld --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v305/black25a.html) · [arXiv](https://arxiv.org/abs/2504.16054) |
| Robotic Control via Embodied Chain-of-Thought Reasoning <!-- bib:zawalski2024ecot --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/zawalski25a.html) · [arXiv](https://arxiv.org/abs/2407.08693) |
| Steering Your Generalists: Improving Robotic Foundation Models via Value Guidance <!-- bib:nakamoto2024vgps --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/nakamoto25a.html) |
| RoboMonkey: Scaling Test-Time Sampling and Verification for Vision-Language-Action Models <!-- bib:kwok2025robomonkey --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v305/kwok25a.html) · [arXiv](https://arxiv.org/abs/2506.17811) |
| Hume: Introducing System-2 Thinking in Visual-Language-Action Model <!-- bib:song2025hume --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2505.21432) |
| From Foresight to Forethought: VLM-In-the-Loop Policy Steering via Latent Alignment <!-- bib:wu2025forewarn --> | RSS / 2025 | [Publication](https://doi.org/10.15607/RSS.2025.XXI.076) · [arXiv](https://arxiv.org/abs/2502.01828) |
| Robots That Ask For Help: Uncertainty Alignment for Large Language Model Planners <!-- bib:ren2023knowno --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/ren23a.html) · [arXiv](https://arxiv.org/abs/2307.01928) |
| Introspective Planning: Aligning Robots' Uncertainty with Inherent Task Ambiguity <!-- bib:liang2024introspective --> | NeurIPS / 2024 | [Publication PDF](https://papers.neurips.cc/paper_files/paper/2024/file/8451a20c5a7e0ee5671dda28f7daf7f3-Paper-Conference.pdf) · [arXiv](https://arxiv.org/abs/2402.06529) |
| When to Act, Ask, or Learn:  Uncertainty-Aware Policy Steering <!-- bib:yuan2026ups --> | RSS / 2026 | [Publication](https://doi.org/10.15607/RSS.2026.XXII.142) · [arXiv](https://arxiv.org/abs/2602.22474) |

<a id="chapter-5-2"></a>

### 5.2. Task Planning and Execution Coordination

Task execution requires more than selecting isolated actions. Planning establishes dependencies, execution scheduling determines when control returns, and coordination accounts for the capabilities and progress of other robots or people.


<a id="chapter-5-2-1"></a>

#### 5.2.1. Task Decomposition and Constraint Satisfaction

Symbolic planning and geometric checking provide complementary support for turning task goals into executable sequences. Foundation models may formulate planning problems, propose constraints, or revise plans using execution feedback; the contribution of each component depends on the supplied domain model and solver.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Integrated Task and Motion Planning <!-- bib:garrett2021integrated --> | Annual Review of Control, Robotics, and Autonomous Systems / 2021 | [Publication](https://doi.org/10.1146/annurev-control-091420-084139) |
| LLM+P: Empowering Large Language Models with Optimal Planning Proficiency <!-- bib:liu2023llmp --> | arXiv preprint / 2023 | [arXiv](https://arxiv.org/abs/2304.11477) |
| From Pixels to Predicates: Learning Symbolic World Models via Pretrained VLMs <!-- bib:athalye2026pix2pred --> | IEEE Robotics and Automation Letters / 2026 | [Publication](https://doi.org/10.1109/LRA.2026.3662533) · [arXiv](https://arxiv.org/abs/2501.00296) |
| DELTA: Decomposed Efficient Long-Term Robot Task Planning Using Large Language Models <!-- bib:liu2024delta --> | ICRA / 2025 | [Publication](https://doi.org/10.1109/icra55743.2025.11127838) · [arXiv](https://arxiv.org/abs/2404.03275) |
| SayPlan: Grounding Large Language Models using 3D Scene Graphs for Scalable Robot Task Planning <!-- bib:rana2023sayplan --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/rana23a.html) · [arXiv](https://arxiv.org/abs/2307.06135) |
| Trust the PRoC3S: Solving Long-Horizon Robotics Problems with LLMs and Constraint Satisfaction <!-- bib:curtis2024proc3s --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/curtis25a.html) |
| Open-World Task and Motion Planning via Vision-Language Model Generated Constraints <!-- bib:kumar2024owltamp --> | IEEE Robotics and Automation Letters / 2026 | [Publication](https://doi.org/10.1109/LRA.2026.3656799) · [arXiv](https://arxiv.org/abs/2411.08253) |
| Guiding Long-Horizon Task and Motion Planning with Vision Language Models <!-- bib:yang2025vlmtamp --> | ICRA / 2025 | [arXiv](https://arxiv.org/abs/2410.02193) |
| TiPToP: A Modular Open-Vocabulary Robot Manipulation System That Plans <!-- bib:shen2026tiptop --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2603.09971) |
| LLM3:Large Language Model-based Task and Motion Planning with Motion Failure Reasoning <!-- bib:wang2024llm3 --> | IROS / 2024 | [Publication](https://doi.org/10.1109/IROS58592.2024.10801328) · [arXiv](https://arxiv.org/abs/2403.11552) |
| AutoTAMP: Autoregressive Task and Motion Planning with LLMs as Translators and Checkers <!-- bib:c5autotamp --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/icra57147.2024.10611163) · [arXiv](https://arxiv.org/abs/2306.06531) |
| ReKep: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation <!-- bib:huang2025rekep --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/huang25g.html) |
| ProgPrompt: Generating Situated Robot Task Plans using Large Language Models <!-- bib:singh2023progprompt --> | ICRA / 2023 | [Publication](https://doi.org/10.1109/icra48891.2023.10161317) · [arXiv](https://arxiv.org/abs/2209.11302) |
| LLM-Planner: Few-Shot Grounded Planning for Embodied Agents with Large Language Models <!-- bib:song2023llmplanner --> | ICCV / 2023 | [Publication](https://doi.org/10.1109/iccv51070.2023.00280) · [arXiv](https://arxiv.org/abs/2212.04088) |
| Text2Motion: from natural language instructions to feasible plans <!-- bib:lin2023text2motion --> | Autonomous Robots / 2023 | [Publication](https://doi.org/10.1007/s10514-023-10131-7) · [arXiv](https://arxiv.org/abs/2303.12153) |

<a id="chapter-5-2-2"></a>

#### 5.2.2. Hierarchical Execution and Scheduling

Hierarchical systems differ in what is handed to lower levels and in when high-level decisions are revisited. Termination, interruption, periodic scheduling, and asynchronous action generation impose different timing and monitoring requirements, while returned control does not by itself establish completion.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models <!-- bib:shi2025hi --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/shi25d.html) · [arXiv](https://arxiv.org/abs/2502.19417) |
| HAMSTER: Hierarchical Action Models For Open-World Robot Manipulation <!-- bib:li2025hamster --> | ICLR / 2025 | [arXiv](https://arxiv.org/abs/2502.05485) |
| ThinkAct: Vision-Language-Action Reasoning via Reinforced Visual Latent Planning <!-- bib:huang2025thinkact --> | NeurIPS / 2025 | [Publication](https://doi.org/10.52202/085713-2773) · [arXiv](https://arxiv.org/abs/2507.16815) |
| Inner Monologue: Embodied Reasoning through Planning with Language Models <!-- bib:huang2022inner --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v205/huang23c.html) · [arXiv](https://arxiv.org/abs/2207.05608) |
| SayNav: Grounding Large Language Models for Dynamic Planning to Navigation in New Environments <!-- bib:rajvanshi2024saynav --> | ICAPS / 2024 | [Publication](https://doi.org/10.1609/icaps.v34i1.31506) · [arXiv](https://arxiv.org/abs/2309.04077) |
| OneTwoVLA: A Unified Vision-Language-Action Model with Adaptive Reasoning <!-- bib:lin2025onetwovla --> | ICLR / 2026 | [arXiv](https://arxiv.org/abs/2505.11917) |
| Real-Time Execution of Action Chunking Flow Policies <!-- bib:black2025rtc --> | NeurIPS / 2025 | [Publication](https://doi.org/10.52202/085713-1122) · [arXiv](https://arxiv.org/abs/2506.07339) |
| HiRT: Enhancing Robotic Control with Hierarchical Robot Transformers <!-- bib:zhang2024hirt --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/zhang25b.html) · [arXiv](https://arxiv.org/abs/2410.05273) |
| Addressing the Orchestration Gap in Generalist Robots via Physical Agency <!-- bib:galanti2026pigey --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.21725) |
| CoPAL: Corrective Planning of Robot Actions with Large Language Models <!-- bib:joublin2024copal --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610434) · [arXiv](https://arxiv.org/abs/2310.07263) |
| MALMM: Multi-Agent Large Language Models for Zero-Shot Robotic Manipulation <!-- bib:singh2024malmm --> | IROS / 2025 | [Publication](https://doi.org/10.1109/IROS60139.2025.11247340) · [arXiv](https://arxiv.org/abs/2411.17636) |

<a id="chapter-5-2-3"></a>

#### 5.2.3. Multi-Robot and Human-Robot Coordination

Multi-robot and human-robot systems must allocate work and track dependencies across participants. Centralized planning, negotiation, heterogeneous capability descriptions, and partner-aware timing are evaluated in relation to the information and assistance available to each participant.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| SMART-LLM: Smart Multi-Agent Robot Task Planning using Large Language Models <!-- bib:kannan2024smartllm --> | IROS / 2024 | [Publication](https://doi.org/10.1109/IROS58592.2024.10802322) · [arXiv](https://arxiv.org/abs/2309.10062) |
| RoCo: Dialectic Multi-Robot Collaboration with Large Language Models <!-- bib:mandi2024roco --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610855) · [arXiv](https://arxiv.org/abs/2307.04738) |
| Scalable Multi-Robot Collaboration with Large Language Models: Centralized or Decentralized Systems? <!-- bib:chen2024scalable --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610676) · [arXiv](https://arxiv.org/abs/2309.15943) |
| EMOS: Embodiment-aware Heterogeneous Multi-robot Operating System with LLM Agents <!-- bib:chen2025emos --> | ICLR / 2025 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2025/hash/8ec46cecdae5407662899c5f6698cd8b-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2410.22662) |
| COHERENT: Collaboration of Heterogeneous Multi-Robot System with Large Language Models <!-- bib:liu2025coherent --> | ICRA / 2025 | [Publication](https://doi.org/10.1109/ICRA55743.2025.11127808) · [arXiv](https://arxiv.org/abs/2409.15146) |
| LaMMA-P: Generalizable Multi-Agent Long-Horizon Task Allocation and Planning with LM-Driven PDDL Planner <!-- bib:zhang2025lammap --> | ICRA / 2025 | [Publication](https://doi.org/10.1109/icra55743.2025.11127951) · [arXiv](https://arxiv.org/abs/2409.20560) |
| Building Cooperative Embodied Agents Modularly with Large Language Models <!-- bib:zhang2024coela --> | ICLR / 2024 | [Publication PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/54b8b4e0b4ba4aad112e84f32e3b5dbb-Paper-Conference.pdf) · [arXiv](https://arxiv.org/abs/2307.02485) |
| PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-agent Tasks <!-- bib:chang2025partnr --> | ICLR / 2025 | [arXiv](https://arxiv.org/abs/2411.00081) |
| ProVox: Personalization and Proactive Planning for Situated Human-Robot Collaboration <!-- bib:grannen2025provox --> | IEEE Robotics and Automation Letters / 2025 | [Publication](https://doi.org/10.1109/lra.2025.3583460) · [arXiv](https://arxiv.org/abs/2506.12248) |
| MOSAIC: Modular Foundation Models for Assistive and Interactive Cooking <!-- bib:wang2024mosaic --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/wang25h.html) · [arXiv](https://arxiv.org/abs/2402.18796) |
| Learning to Assist: Collaborative VLAs for Implicit Human-Robot Collaboration <!-- bib:xu2026learnassist --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.12475) |

<a id="chapter-5-3"></a>

### 5.3. World Models and Predictive Action Evaluation

Prediction can support generated visual plans, scoring of candidate consequences, or action generation that jointly models future states. These uses should be distinguished: visual plausibility alone does not establish physical feasibility or the usefulness of a prediction for control.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Dyna, an integrated architecture for learning, planning, and reacting <!-- bib:sutton1991dyna --> | ACM SIGART Bulletin / 1991 | [Publication](https://doi.org/10.1145/122344.122377) |
| Mastering diverse control tasks through world models <!-- bib:hafner2025dreamerv3 --> | Nature / 2025 | [Publication](https://doi.org/10.1038/s41586-025-08744-2) · [arXiv](https://arxiv.org/abs/2301.04104) |
| TD-MPC2: Scalable, Robust World Models for Continuous Control <!-- bib:hansen2024tdmpc2 --> | ICLR / 2024 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2024/hash/cf73d57b6dcda32b293df7c2d5341f49-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2310.16828) |
| Learning Universal Policies via Text-Guided Video Generation <!-- bib:du2023unipi --> | NeurIPS / 2023 | [Publication PDF](https://proceedings.neurips.cc/paper_files/paper/2023/file/1d5b9233ad716a43be5c0d3023cb82d0-Paper-Conference.pdf) · [arXiv](https://arxiv.org/abs/2302.00111) |
| Compositional Foundation Models for Hierarchical Planning <!-- bib:ajay2023hip --> | NeurIPS / 2023 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2023/hash/46a126492ea6fb87410e55a58df2e189-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2309.08587) |
| Video Language Planning <!-- bib:du2024vlp --> | ICLR / 2024 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2024/hash/848784373188ddf641079524e89e0ac9-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2310.10625) |
| Robotic Manipulation by Imitating Generated Videos Without Physical Demonstrations <!-- bib:patel2026rigvid --> | ICLR / 2026 | [Publication PDF](https://openreview.net/pdf/3932dc40a766cac472d3e9eec9189af31cb221ed.pdf) · [arXiv](https://arxiv.org/abs/2507.00990) |
| Learning to Act from Actionless Videos through Dense Correspondences <!-- bib:ko2024avdc --> | ICLR / 2024 | [arXiv](https://arxiv.org/abs/2310.08576) |
| Zero-Shot Robotic Manipulation with Pretrained Image-Editing Diffusion Models <!-- bib:black2024susie --> | ICLR / 2024 | [Publication PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/8ea50bf458f6070548b11babbe0bf89b-Paper-Conference.pdf) · [arXiv](https://arxiv.org/abs/2310.10639) |
| DINO-WM: World Models on Pre-trained Visual Features enable Zero-shot Planning <!-- bib:zhou2024dinowm --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/zhou25t.html) · [arXiv](https://arxiv.org/abs/2411.04983) |
| V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning <!-- bib:assran2025v --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2506.09985) |
| Hierarchical Planning with Latent World Models <!-- bib:zhang2026hwm --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2604.03208v1) |
| Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning <!-- bib:kim2026cosmos --> | ICLR / 2026 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2026/hash/748becc400a57c0e31cfe6a2e7951467-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2601.16163) |
| From Foresight to Forethought: VLM-In-the-Loop Policy Steering via Latent Alignment <!-- bib:wu2025forewarn --> | RSS / 2025 | [Publication](https://doi.org/10.15607/RSS.2025.XXI.076) · [arXiv](https://arxiv.org/abs/2502.01828) |
| Unified World Models: Coupling Video and Action Diffusion for Pretraining on Large Robotic Datasets <!-- bib:zhu2025uwm --> | RSS / 2025 | [Publication](https://doi.org/10.15607/RSS.2025.XXI.015) · [arXiv](https://arxiv.org/abs/2504.02792) |
| World Action Models are Zero-shot Policies <!-- bib:ye2026dreamzero --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2602.15922) |
| Video Prediction Policy: A Generalist Robot Policy with Predictive Visual Representations <!-- bib:hu2025vpp --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/hu25g.html) · [arXiv](https://arxiv.org/abs/2412.14803) |
| Predictive Inverse Dynamics Models are Scalable Learners for Robotic Manipulation <!-- bib:tian2025seer --> | ICLR / 2025 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2025/hash/e5b5c402bb7bd5e60bede6961d6fe39e-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2412.15109) |
| Test-Time Scaling for World Action Models via Zero-Shot Geometric Evaluation <!-- bib:zhao2026geobon --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.17454) |
| World-Coherent Decoding: Self-Verifying Test-Time Planning for World Action Models <!-- bib:zhang2026wcd --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.02159) |

<a id="chapter-6"></a>

## 6. Closed-Loop Feedback and Capability Improvement

Execution feedback supports outcome assessment, correction of the current task, retention of experience, and the organization of further learning. These functions are connected but need not occur in a fixed sequence, and successful recovery does not by itself demonstrate learning.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Feedback Systems: An Introduction for Scientists and Engineers <!-- bib:astrom2008feedback --> | Princeton University Press (book) / 2008 | [Publication](https://authors.library.caltech.edu/records/yzs24-xsx88) |
| Deliberation for autonomous robots: A survey <!-- bib:ingrand2017deliberation --> | Artificial Intelligence / 2017 | [Publication](https://doi.org/10.1016/j.artint.2014.11.003) |

<a id="chapter-6-1"></a>

### 6.1. Semantic Feedback and Outcome Evaluation

Completion verification, progress estimation, and preference or reward learning provide different forms of feedback. The observation window and decision rule determine whether an assessment can support online task advancement, retrospective evaluation, or policy learning.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Inner Monologue: Embodied Reasoning through Planning with Language Models <!-- bib:huang2022inner --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v205/huang23c.html) · [arXiv](https://arxiv.org/abs/2207.05608) |
| Manipulate-Anything: Automating Real-World Robots using Vision-Language Models <!-- bib:c7pub_c5manipulateanything --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/duan25a.html) |
| Towards the Harness of Embodied Agents <!-- bib:wang2026thea --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.11246) |
| LIV: Language-Image Representations and Rewards for Robotic Control <!-- bib:c7liv --> | ICML / 2023 | [Publication](https://proceedings.mlr.press/v202/ma23b.html) |
| RoboCLIP: One Demonstration is Enough to Learn Robot Policies <!-- bib:c7roboclip --> | NeurIPS / 2023 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ae54ce310476218f26dd48c1626d5187-Abstract-Conference.html) |
| Vision Language Models are In-Context Value Learners <!-- bib:ma2025gvl --> | ICLR / 2025 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2025/hash/54854cf15a24fff9f5134a8641136fe4-Abstract-Conference.html) |
| RL-VLM-F: Reinforcement Learning from Vision Language Foundation Model Feedback <!-- bib:c7rlvlmf --> | ICML / 2024 | [Publication](https://proceedings.mlr.press/v235/wang24bn.html) |
| Real-World Offline Reinforcement Learning from Vision Language Model Feedback <!-- bib:c7offlinevlmf --> | IROS / 2025 | [Publication](https://doi.org/10.1109/IROS60139.2025.11246918) |
| RoboReward: General-Purpose Vision-Language Reward Models for Robotics <!-- bib:lee2026roboreward --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2601.00675) |
| Robometer: Scaling General-Purpose Robotic Reward Models via Trajectory Comparisons <!-- bib:c7robometer --> | RSS / 2026 | [Publication](https://doi.org/10.15607/RSS.2026.XXII.140) |

<a id="chapter-6-2"></a>

### 6.2. Closed-Loop Correction and Recovery

Recovery connects diagnosis to an executable intervention: revising an action, program, plan, or the conditions under which a policy is invoked. Its effectiveness also depends on timing, observation of the changed scene, and verification that execution can continue.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction <!-- bib:c7pub_REFLECT --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/liu23g.html) |
| AHA: A Vision-Language-Model for Detecting and Reasoning Over Failures in Robotic Manipulation <!-- bib:c7aha --> | ICLR / 2025 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2025/hash/70a06501001e1820fd1eb9ee821302d2-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2410.00371) |
| RACER: Rich Language-Guided Failure Recovery Policies for Imitation Learning <!-- bib:c7racer --> | ICRA / 2025 | [Publication](https://doi.org/10.1109/ICRA55743.2025.11127799) |
| Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections <!-- bib:c7droc --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610455) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation <!-- bib:c5capx --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/fu26u.html) · [arXiv](https://arxiv.org/abs/2603.22435) |
| ASPIRE: Agentic /Skills Discovery for Robotics <!-- bib:c7aspire --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.00272v1) |
| Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents <!-- bib:zhang2026harnessvla --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.08448) |
| CheckVLA: Execution-Time Verification with Action-Conditioned World Model for Long-Horizon Mobile Manipulation <!-- bib:c7checkvla --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.26789) |
| DexHoldem: An Agentic Robotics Benchmark for Dexterous Manipulation in Texas Hold'em <!-- bib:chen2026dexholdem --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2605.18727) |

<a id="chapter-6-3"></a>

### 6.3. Adaptation and Learning from Experience

Experience can be retained as correction guidance, reusable programs, or updated model parameters. Acquisition and subsequent use must be evaluated separately, including whether proposed changes meet adoption criteria and whether they improve later behavior without unacceptable regressions.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections <!-- bib:c7droc --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610455) |
| ASPIRE: Agentic /Skills Discovery for Robotics <!-- bib:c7aspire --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.00272v1) |
| Playful Agentic Robot Learning <!-- bib:c7rats --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.19419) |
| Scaling Up and Distilling Down: Language-Guided Robot Skill Acquisition <!-- bib:c7scalingup --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/ha23a.html) |
| Visual Verification Enables Inference-time Steering and Autonomous Policy Improvement <!-- bib:c7veritas --> | RSS / 2026 | [Publication](https://doi.org/10.15607/RSS.2026.XXII.079) · [arXiv](https://arxiv.org/abs/2606.18247) |
| Bootstrap Your Own Skills: Learning to Solve New Tasks with Large Language Model Guidance <!-- bib:c7boss --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/zhang23a.html) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation <!-- bib:c5capx --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/fu26u.html) · [arXiv](https://arxiv.org/abs/2603.22435) |
| VLAW: Iterative Co-Improvement of Vision-Language-Action Policy and World Model <!-- bib:c7vlaw --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/guo26i.html) · [arXiv](https://arxiv.org/abs/2602.12063) |
| A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning <!-- bib:c7dagger --> | AISTATS / 2011 | [Publication](https://proceedings.mlr.press/v15/ross11a.html) |
| HG-DAgger: Interactive Imitation Learning with Human Experts <!-- bib:c7hgdagger --> | ICRA / 2019 | [Publication](https://doi.org/10.1109/ICRA.2019.8793698) |
| ThriftyDAgger: Budget-Aware Novelty and Risk Gating for Interactive Imitation Learning <!-- bib:c7thrifty --> | CoRL proceedings / 2022 | [Publication](https://proceedings.mlr.press/v164/hoque22a.html) |
| Precise and dexterous robotic manipulation via human-in-the-loop reinforcement learning <!-- bib:c7hilserl --> | Science Robotics / 2025 | [Publication](https://doi.org/10.1126/scirobotics.ads5033) |
| π*₀.₆: a VLA That Learns From Experience <!-- bib:intelligence2025pi06vlalearnsexperience --> | RSS / 2026 | [Publication](https://doi.org/10.15607/RSS.2026.XXII.087) · [arXiv](https://arxiv.org/abs/2511.14759) |
| ETA: A New Agentic Paradigm for Embodied Tasks <!-- bib:chen2026eta --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.03924) |

<a id="chapter-6-4"></a>

### 6.4. Learning Harnesses and Recursive Self-Improvement

Learning harnesses connect practice selection and revision decisions to collection, resets, training, and verification. Recursive improvement concerns how updated policies, programs, agents, or harnesses participate in later rounds; better task performance and a stronger ability to produce further improvements require separate evidence. Software-agent studies are included as precedents, not as direct evidence of physical robot improvement.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| AutoRT: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents <!-- bib:ahn2024autort --> | arXiv preprint / 2024 | [arXiv](https://arxiv.org/abs/2401.12963) |
| Eureka: Human-Level Reward Design via Coding Large Language Models <!-- bib:c7eureka --> | ICLR / 2024 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2024/hash/70c26937fbf3d4600b69a129031b66ec-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2310.12931) |
| DrEureka: Language Model Guided Sim-To-Real Transfer <!-- bib:c7dreureka --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.094) |
| HARBOR: A Harness Framework for Agentic Robot Reinforcement Learning <!-- bib:c7harbor --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.08610) |
| ENPIRE: Agentic Robot Policy Self-Improvement in the Real World <!-- bib:c7enpire --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.19980) |
| EmbodiRSI: Recursive Self-Improvement for Data-Efficient Robot Adaptation <!-- bib:c7embodirsi --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.38905v3) |
| Embodied Turing Machines: Stateful Code for Robot Recursive Self-Improvement <!-- bib:c7coap --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2610.12369v1) |
| Physical RSI 1.0: Recursive Self-Harness for Scaling Embodied Skills <!-- bib:physicalrsi2026 --> | Project website and open-source software / 2026 | [Official source](https://mmlab.hk/research/PhysicalRSI) |
| A Self-Improving Coding Agent <!-- bib:c7sica --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2504.15228v2) |
| Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents <!-- bib:c7dgm --> | ICLR / 2026 | [Official source](https://iclr.cc/virtual/2026/poster/10007327) · [arXiv](https://arxiv.org/abs/2505.22954) |
| Hyperagents <!-- bib:c7hyperagents --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2603.19461v1) |
| Playful Agentic Robot Learning <!-- bib:c7rats --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.19419) |
| Bootstrap Your Own Skills: Learning to Solve New Tasks with Large Language Model Guidance <!-- bib:c7boss --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/zhang23a.html) |
| RoboClaw: An Agentic Framework for Scalable Long-Horizon Robotic Tasks <!-- bib:li2026roboclawagenticframeworkscalable --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2603.11558) |
| Leave no Trace: Learning to Reset for Safe and Autonomous Reinforcement Learning <!-- bib:c7leavenotrace --> | ICLR / 2018 | [Publication PDF](https://openreview.net/pdf/2cbc181de7f174a5de23a150263e0ea74d256c52.pdf) · [arXiv](https://arxiv.org/abs/1711.06782) |
| Robot Fine-Tuning Made Easy: Pre-Training Rewards and Policies for Autonomous Real-World Reinforcement Learning <!-- bib:c7robofume --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610421) |
| SERL: A Software Suite for Sample-Efficient Robotic Reinforcement Learning <!-- bib:c7serl --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610040) |
| Self-Evolving Embodied Agents via Skill-Harness Evolution <!-- bib:c7shaper --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.11350) |
| RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement <!-- bib:c7regenharness --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.27612v1) |
| What Stops Recursive Self-Improvement in Robotics? Lessons from 123 Rounds of Agentic Skill Discovery <!-- bib:c7rsi123 --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.31760v1) |

<a id="chapter-7"></a>

## 7. Benchmarks and Evaluation

Evaluation distinguishes capabilities supplied by a benchmark from decisions exercised by the evaluated system. The section examines functional coverage, observation and control interfaces, recovery and learning protocols, and comparative results under the original study conditions. The documentation below also supports the manuscript's table of EFE interaction modes.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Embodied First Exam <!-- bib:c8efedocs --> | Official benchmark documentation / 2026 | [Official source](https://github.com/mll-lab-nu/embodied-first-exam) |

<a id="chapter-7-1"></a>

### 7.1. Perception and State Representation

Perception benchmarks differ in whether observations and histories are supplied or must be acquired through interaction. Memory evaluation should test whether earlier information changes later choices, with attention to exploration budgets, history access, and success timing.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| ScanQA: 3D Question Answering for Spatial Scene Understanding <!-- bib:azuma2022scanqa --> | CVPR / 2022 | [Publication](https://openaccess.thecvf.com/content/CVPR2022/html/Azuma_ScanQA_3D_Question_Answering_for_Spatial_Scene_Understanding_CVPR_2022_paper.html) |
| SQA3D: Situated Question Answering in 3D Scenes <!-- bib:c8pub_ma2022sqa3d --> | ICLR / 2023 | [Publication PDF](https://openreview.net/pdf/7c0e4e7d24c7883389f21b015135c6bfd4f50b62.pdf) · [arXiv](https://arxiv.org/abs/2210.07474) |
| OpenEQA: Embodied Question Answering in the Era of Foundation Models <!-- bib:OpenEQA --> | CVPR / 2024 | [Publication](https://openaccess.thecvf.com/content/CVPR2024/html/Majumdar_OpenEQA_Embodied_Question_Answering_in_the_Era_of_Foundation_Models_CVPR_2024_paper.html) |
| ESI-Bench: Towards Embodied Spatial Intelligence that Closes the Perception-Action Loop <!-- bib:c8esi --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2605.18746v2) |
| Vision-and-Language Navigation: Interpreting Visually-Grounded Navigation Instructions in Real Environments <!-- bib:c8r2r --> | CVPR / 2018 | [Publication](https://openaccess.thecvf.com/content_cvpr_2018/html/Anderson_Vision-and-Language_Navigation_Interpreting_CVPR_2018_paper.html) · [arXiv](https://arxiv.org/abs/1711.07280v3) |
| REVERIE: Remote Embodied Visual Referring Expression in Real Indoor Environments <!-- bib:c8reverie --> | CVPR / 2020 | [Publication](https://openaccess.thecvf.com/content_CVPR_2020/html/Qi_REVERIE_Remote_Embodied_Visual_Referring_Expression_in_Real_Indoor_Environments_CVPR_2020_paper.html) · [arXiv](https://arxiv.org/abs/1904.10151v2) |
| GOAT-Bench: A Benchmark for Multi-Modal Lifelong Navigation <!-- bib:c8pub_GOATBench --> | CVPR / 2024 | [Publication](https://openaccess.thecvf.com/content/CVPR2024/html/Khanna_GOAT-Bench_A_Benchmark_for_Multi-Modal_Lifelong_Navigation_CVPR_2024_paper.html) · [arXiv](https://arxiv.org/abs/2404.06609) |
| RoboMME: Benchmarking and Understanding Memory for Robotic Generalist Policies <!-- bib:c8pub_RoboMME --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/dai26c.html) |
| MIKASA-Robo-VLA: Benchmarking Memory in VLA Models for Long-Horizon Manipulation <!-- bib:c8mikasavla --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2610.00604v1) |
| RMBench: Memory-Dependent Robotic Manipulation Benchmark with Insights into Policy Design <!-- bib:RMBench --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2603.01229) |
| MEMOBench: A Process Level Memory Benchmark for Robotic Manipulation <!-- bib:MEMOBench --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.07047) |
| RoboMemArena: A Comprehensive and Challenging Robotic Memory Benchmark <!-- bib:RoboMemArena --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2605.10921) |

<a id="chapter-7-2"></a>

### 7.2. Action and Embodied Interaction

Execution results depend on the supplied goals, observations, primitives, controllers, and budgets. Task families, perturbation tests, simulation-to-real comparisons, and physical evaluations reveal complementary demands, but their success measures and levels of execution support are not interchangeable.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| RLBench: The Robot Learning Benchmark & Learning Environment <!-- bib:c8pub_c5rlbench --> | IEEE Robotics and Automation Letters / 2020 | [Publication](https://doi.org/10.1109/LRA.2020.2974707) |
| Demonstrating GPU Parallelized Robot Simulation and Rendering for Generalizable Embodied AI with ManiSkill3 <!-- bib:c8pub_c5maniskill3 --> | RSS / 2025 | [Publication](https://doi.org/10.15607/RSS.2025.XXI.021) |
| CALVIN: A Benchmark for Language-Conditioned Policy Learning for Long-Horizon Robot Manipulation Tasks <!-- bib:c8pub_c5calvin --> | IEEE Robotics and Automation Letters / 2022 | [Publication](https://doi.org/10.1109/LRA.2022.3180108) |
| VIMA: Robot Manipulation with Multimodal Prompts <!-- bib:c8pub_c5vima --> | ICML / 2023 | [Publication](https://proceedings.mlr.press/v202/jiang23b.html) |
| RoboCasa: Large-Scale Simulation of Household Tasks for Generalist Robots <!-- bib:c8pub_c5robocasa --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.050) |
| RoboCasa365: A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots <!-- bib:c8pub_c5robocasa365 --> | ICLR / 2026 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a05003fdb1e9562ab0c0a9719ea4de10-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2603.04356) |
| RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation <!-- bib:c5robotwin2 --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/chen26j.html) · [arXiv](https://arxiv.org/abs/2506.18088) |
| ClevrSkills: Compositional Language And Visual Reasoning in Robotics <!-- bib:c8pub_c5clevrskills --> | NeurIPS / 2024 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2024/hash/439539557e9ba0d04055773ff1f3241c-Abstract-Datasets_and_Benchmarks_Track.html) |
| BEHAVIOR-1K: A Human-Centered, Embodied AI Benchmark with 1,000 Everyday Activities and Realistic Simulation <!-- bib:c5behavior --> | arXiv preprint / 2024 | [arXiv](https://arxiv.org/abs/2403.09227) |
| RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies <!-- bib:c8robodojo --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.04434v1) |
| DuoBench: A Reproducible Benchmark for Bimanual Manipulation in Simulation and the Real World <!-- bib:c8duobench --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.11901v1) |
| Robo Eval: Where Robotic Manipulation Meets Structured and Scalable Evaluation <!-- bib:c8roboeval --> | ICRA / 2026 | [Publication](https://doi.org/10.1109/icra57385.2026.11697082) · [arXiv](https://arxiv.org/abs/2507.00435) |
| HomeRobot: Open-Vocabulary Mobile Manipulation <!-- bib:c8homerobot --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/yenamandra23a.html) |
| BiGym: A Demo-Driven Mobile Bi-Manual Manipulation Benchmark <!-- bib:c8bigym --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/chernyadev25a.html) |
| DexArt: Benchmarking Generalizable Dexterous Manipulation With Articulated Objects <!-- bib:c8dexart --> | CVPR / 2023 | [Publication](https://openaccess.thecvf.com/content/CVPR2023/html/Bao_DexArt_Benchmarking_Generalizable_Dexterous_Manipulation_With_Articulated_Objects_CVPR_2023_paper.html) · [arXiv](https://arxiv.org/abs/2305.05706) |
| FurnitureBench: Reproducible Real-World Benchmark for Long-Horizon Complex Manipulation <!-- bib:c8furniture --> | RSS / 2023 | [Publication](https://doi.org/10.15607/RSS.2023.XIX.041) |
| FMB: A functional manipulation benchmark for generalizable robotic learning <!-- bib:c8fmb --> | The International Journal of Robotics Research / 2025 | [Publication](https://doi.org/10.1177/02783649241276017) |
| RobotWorld: Benchmarking Multimodal Agents for Robot Use Across Diverse Tasks and Embodiments <!-- bib:c8robotworld --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2610.10409v1) |
| Embodied First Exam <!-- bib:c8efe --> | Project technical report / 2026 | [Official source](https://www.embodied-first-exam.ai/blogs/first-exam/) |
| Embodied First Exam <!-- bib:c8efedocs --> | Official benchmark documentation / 2026 | [Official source](https://github.com/mll-lab-nu/embodied-first-exam) |
| THE COLOSSEUM: A Benchmark for Evaluating Generalization for Robotic Manipulation <!-- bib:c8pub_c5colosseum --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.133) |
| LIBERO-PRO: Towards Robust and Fair Evaluation of Vision-Language-Action Models Beyond Memorization <!-- bib:c5liberopro --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2510.03827) |
| LIBERO-Plus: A Progressive Robustness Benchmark for Visual-Language-Action Models <!-- bib:c8liberoplus --> | CVPR / 2026 | [Publication](https://openaccess.thecvf.com/content/CVPR2026/html/Fei_LIBERO-Plus_A_Progressive_Robustness_Benchmark_for_Visual-Language-Action_Models_CVPR_2026_paper.html) |
| Evaluating Real-World Robot Manipulation Policies in Simulation <!-- bib:c8pub_c5simpler --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/li25c.html) |
| REALM: A Real-to-Sim Validated Benchmark for Generalization in Robotic Manipulation <!-- bib:c8realm --> | IEEE Robotics and Automation Letters / 2026 | [Publication](https://doi.org/10.1109/lra.2026.3692088) · [arXiv](https://arxiv.org/abs/2512.19562) |
| RoboArena: Distributed Real-World Evaluation of Generalist Robot Policies <!-- bib:c8roboarena --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v305/atreya25a.html) |

<a id="chapter-7-3"></a>

### 7.3. Decision-Making, Planning and Coordination

Planning and coordination benchmarks vary in whether goals, decompositions, dialogue histories, or partner behavior are supplied. Evaluation should distinguish plan agreement from executed completion and account for adaptation costs, grounding pipelines, and partner capabilities.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Embodied Agent Interface: Benchmarking LLMs for Embodied Decision Making <!-- bib:li2024eai --> | NeurIPS / 2024 | [Publication](https://doi.org/10.52202/079017-3188) · [arXiv](https://arxiv.org/abs/2410.07166) |
| EmbodiedBench: Comprehensive Benchmarking Multi-modal Large Language Models for Vision-Driven Embodied Agents <!-- bib:yang2025embodiedbench --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/yang25f.html) · [arXiv](https://arxiv.org/abs/2502.09560) |
| ALFRED: A Benchmark for Interpreting Grounded Instructions for Everyday Tasks <!-- bib:c8pub_c5alfred --> | CVPR / 2020 | [Publication](https://openaccess.thecvf.com/content_CVPR_2020/html/Shridhar_ALFRED_A_Benchmark_for_Interpreting_Grounded_Instructions_for_Everyday_Tasks_CVPR_2020_paper.html) · [arXiv](https://arxiv.org/abs/1912.01734) |
| ALFWorld: Aligning Text and Embodied Environments for Interactive Learning <!-- bib:c8alfworld --> | ICLR / 2021 | [OpenReview](https://openreview.net/forum?id=OIX0YcCdTn) · [arXiv](https://arxiv.org/abs/2010.03768) |
| EmbodiedEval: Evaluate Multimodal LLMs as Embodied Agents <!-- bib:c8embodiedeval --> | CVPR Workshops / 2026 | [Publication](https://openaccess.thecvf.com/content/CVPR2026W/Viscale/html/Cheng_EmbodiedEval_Evaluate_Multimodal_LLMs_as_Embodied_Agents_CVPRW_2026_paper.html) |
| VLABench: A Large-Scale Benchmark for Language-Conditioned Robotics Manipulation with Long-Horizon Reasoning Tasks <!-- bib:c8pub_c5vlabench --> | ICCV / 2025 | [Publication](https://openaccess.thecvf.com/content/ICCV2025/html/Zhang_VLABench_A_Large-Scale_Benchmark_for_Language-Conditioned_Robotics_Manipulation_with_Long-Horizon_ICCV_2025_paper.html) · [arXiv](https://arxiv.org/abs/2412.18194) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation <!-- bib:c5capx --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/fu26u.html) · [arXiv](https://arxiv.org/abs/2603.22435) |
| ADAPT: Benchmarking Commonsense Planning under Unspecified Affordance Constraints <!-- bib:c8dynafford --> | ACL / 2026 | [Publication](https://doi.org/10.18653/v1/2026.acl-long.1109) · [arXiv](https://arxiv.org/abs/2604.14902) |
| WorldArena: A unified benchmark for evaluating perception and functional utility of embodied world models <!-- bib:shang2026worldarena --> | AI Open / 2026 | [Publication](https://doi.org/10.1016/j.aiopen.2026.07.002) · [arXiv](https://arxiv.org/abs/2602.08971) |
| RoboWM-Bench: A Benchmark for Evaluating World Models in Robotic Manipulation <!-- bib:c8robowm --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2604.19092v2) |
| RoboCerebra: A Large-scale Benchmark for Long-horizon Robotic Manipulation Evaluation <!-- bib:c8robocerebra --> | NeurIPS / 2025 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2025/hash/aed3899aa23ae06868aeb2e2a856485d-Abstract-Datasets_and_Benchmarks_Track.html) |
| PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-agent Tasks <!-- bib:chang2025partnr --> | ICLR / 2025 | [arXiv](https://arxiv.org/abs/2411.00081) |
| RoCo: Dialectic Multi-Robot Collaboration with Large Language Models <!-- bib:mandi2024roco --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610855) · [arXiv](https://arxiv.org/abs/2307.04738) |
| EMOS: Embodiment-aware Heterogeneous Multi-robot Operating System with LLM Agents <!-- bib:chen2025emos --> | ICLR / 2025 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2025/hash/8ec46cecdae5407662899c5f6698cd8b-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2410.22662) |
| TEACh: Task-Driven Embodied Agents That Chat <!-- bib:c8pub_c5teach --> | AAAI / 2022 | [Publication](https://doi.org/10.1609/aaai.v36i2.20097) |
| Vision-and-Dialog Navigation <!-- bib:c8cvdn --> | CoRL proceedings / 2020 | [Publication](https://proceedings.mlr.press/v100/thomason20a.html) |
| Assistance Without Interruption: A Benchmark and LLM-based Framework for Non-Intrusive Human-Robot Assistance <!-- bib:c8nia --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2605.01368v1) |

<a id="chapter-7-4"></a>

### 7.4. Closed-Loop Feedback and Capability Improvement

Outcome judgment, failure recovery, and retained improvement require different tests. Evaluation should separate failure detection from recovery starting at a supplied deviation, distinguish development feedback from final testing, and measure both gains and regressions across subsequent tasks.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| RoboVQA: Multimodal Long-Horizon Reasoning for Robotics <!-- bib:c8pub_RoboVQA --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610216) |
| Same Trajectory, Contradictory Rewards (ROBORMBENCH): Paraphrase Fragility in Vision Language Reward Models <!-- bib:c7robormbench --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.05401) |
| REPAIR-Bench: A Benchmark for Robot Error Perception And Interaction Recovery <!-- bib:c8repair --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.29937v1) |
| SafeManip: A Property-Driven Benchmark for Temporal Safety Evaluation in Robotic Manipulation <!-- bib:c8safemanip --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2605.12386v1) |
| IS-Bench: Evaluating Interactive Safety of VLM-Driven Embodied Agents in Daily Household Tasks <!-- bib:c8isbench --> | AAAI / 2026 | [Publication](https://doi.org/10.1609/aaai.v40i42.40880) · [arXiv](https://arxiv.org/abs/2506.16402) |
| Embodied First Exam <!-- bib:c8efedocs --> | Official benchmark documentation / 2026 | [Official source](https://github.com/mll-lab-nu/embodied-first-exam) |
| LIBERO-RECOVER: Beyond Task Success Towards Failure Recovery in Robotic Manipulation Models <!-- bib:c7recover --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.05178v1) |
| RoboRecover: Benchmarking Robot Policy Recovery under Execution Deviations <!-- bib:c8roborecover --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.28952v1) |
| AgenticLab: A Real-World Robot Agent Platform that Can See, Think, and Act <!-- bib:c8agenticlab --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2602.01662v3) |
| CheckVLA: Execution-Time Verification with Action-Conditioned World Model for Long-Horizon Mobile Manipulation <!-- bib:c7checkvla --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.26789) |
| LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning <!-- bib:c8pub_c5libero --> | NeurIPS / 2023 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2023/hash/8c3c666820ea055a77726d66fc7d447f-Abstract-Datasets_and_Benchmarks.html) |
| Continual World: A Robotic Benchmark For Continual Reinforcement Learning <!-- bib:c8continualworld --> | NeurIPS / 2021 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2021/hash/ef8446f35513a8d6aa2308357a268a7e-Abstract.html) · [arXiv](https://arxiv.org/abs/2105.10919v3) |
| RoboCasa365: A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots <!-- bib:c8pub_c5robocasa365 --> | ICLR / 2026 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a05003fdb1e9562ab0c0a9719ea4de10-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2603.04356) |
| Playful Agentic Robot Learning <!-- bib:c7rats --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.19419) |
| Visual Verification Enables Inference-time Steering and Autonomous Policy Improvement <!-- bib:c7veritas --> | RSS / 2026 | [Publication](https://doi.org/10.15607/RSS.2026.XXII.079) · [arXiv](https://arxiv.org/abs/2606.18247) |
| Bootstrap Your Own Skills: Learning to Solve New Tasks with Large Language Model Guidance <!-- bib:c7boss --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/zhang23a.html) |
| ENPIRE: Agentic Robot Policy Self-Improvement in the Real World <!-- bib:c7enpire --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.19980) |

<a id="chapter-7-5"></a>

### 7.5. Comparative Results and Evaluation Gaps

The manuscript compares models across tasks and examines configuration changes within individual studies. Results belong to complete evaluated configurations; cross-system comparisons do not isolate component effects. The tables below index the sources of those analyses rather than reproduce a live leaderboard.


<a id="chapter-7-5-1"></a>

#### 7.5.1. Performance across Models and Tasks

Cross-domain execution, capability-specific profiles, and planning versus manipulation reveal variation hidden by aggregate scores. The manuscript draws on RobotWorld, a dated RoboDojo leaderboard snapshot, and Embodied Agent Arena, interpreting resource use and task completion within their respective protocols.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| RobotWorld: Benchmarking Multimodal Agents for Robot Use Across Diverse Tasks and Embodiments <!-- bib:c8robotworld --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2610.10409v1) |
| RoboDojo <!-- bib:c8dojodocs --> | Official leaderboard and protocols / 2026 | [Official source](https://robodojo-benchmark.com/leaderboard?bench=sim) |
| An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond <!-- bib:zhang2026unexpectedrobotpolicyearly --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.24170) |
| Are Frontier VLM Agents Ready to Be Robot Generalists? An Empirical Study with the Embodied Agent Arena <!-- bib:c8eaa --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2610.00854v3) |

<a id="chapter-7-5-2"></a>

#### 7.5.2. Within-Study Configuration Comparisons

Within-study comparisons examine policy assistance, hierarchical organization, and online supervision. The manuscript retains unchanged and negative outcomes and interprets each comparison within its own task conditions; configurations that change several mechanisms do not isolate a single causal contribution.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Systematically Exploring the Capabilities of GPT-6 Astra as Embodied Policies <!-- bib:c8galbotastra --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.38537v1) |
| What Matters in Orchestrating Robot Policies: A Systematic Study of Hierarchical VLA Agents <!-- bib:hu2026orchestrating --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.10267) |
| RoboCerebra: A Large-scale Benchmark for Long-horizon Robotic Manipulation Evaluation <!-- bib:c8robocerebra --> | NeurIPS / 2025 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2025/hash/aed3899aa23ae06868aeb2e2a856485d-Abstract-Datasets_and_Benchmarks_Track.html) |

<a id="chapter-7-5-3"></a>

#### 7.5.3. Coverage and Remaining Evaluation Needs

Performance differences do not establish how fully agentic capabilities have been tested. Supplied histories, subgoals, and failure states leave some autonomous decisions outside the comparison, while physical robustness, coordination, retained learning, and improvement ability require additional evidence.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Embodied First Exam <!-- bib:c8efedocs --> | Official benchmark documentation / 2026 | [Official source](https://github.com/mll-lab-nu/embodied-first-exam) |

<a id="chapter-8"></a>

## 8. Challenges and Future Directions

The remaining challenges concern how systems recognize capability limits, coordinate decisions with changing execution conditions, and choose and assess useful revisions. Progress requires evidence that these mechanisms improve sustained task execution and subsequent capability use.


<a id="chapter-8-1"></a>

### 8.1. Organizing Available Capabilities for Task Execution

Capability use requires judging applicability and ensuring that the outcome of one behavior permits the next. Research should examine the information, composition mechanisms, and checks that address specific limitations, including the conditions for safe and effective transitions between capabilities.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation <!-- bib:c5capx --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/fu26u.html) · [arXiv](https://arxiv.org/abs/2603.22435) |
| Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents <!-- bib:zhang2026harnessvla --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.08448) |
| Trust the PRoC3S: Solving Long-Horizon Robotics Problems with LLMs and Constraint Satisfaction <!-- bib:curtis2024proc3s --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/curtis25a.html) |

<a id="chapter-8-2"></a>

### 8.2. Coordinating Decisions and Execution under Uncertainty

An agent must determine when its observations or retained state are inadequate for the next action and when further information justifies delaying execution. Coordination extends this problem to partner progress, communication, and the timing of observation, intervention, or replanning.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Real-Time Execution of Action Chunking Flow Policies <!-- bib:black2025rtc --> | NeurIPS / 2025 | [Publication](https://doi.org/10.52202/085713-1122) · [arXiv](https://arxiv.org/abs/2506.07339) |

<a id="chapter-8-3"></a>

### 8.3. From Task Adaptation to Continual Capability Improvement

Continual improvement requires identifying what should change, selecting informative practice, and testing candidate revisions on subsequent tasks. Updates to skills, programs, policies, or learning harnesses should be assessed for both gains and regressions; repeated revision alone does not establish improved improvement ability.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Playful Agentic Robot Learning <!-- bib:c7rats --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.19419) |
| GaP: A Graph-as-Policy Multi-Agent Self-Learning Harness For Variational Automation Tasks <!-- bib:chen2026gap --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.05369v2) |
| ETA: A New Agentic Paradigm for Embodied Tasks <!-- bib:chen2026eta --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.03924) |

<a id="chapter-8-4"></a>

### 8.4. Evaluating Sustained Autonomy and Capability Improvement

Evaluation should connect autonomous choices to outcomes using appropriate comparisons, repeated trials, and task sequences. Recovery assessments should include detection, intervention selection, and continuation; learning assessments should separate update selection from final testing and report resource and assistance costs.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| What Matters in Orchestrating Robot Policies: A Systematic Study of Hierarchical VLA Agents <!-- bib:hu2026orchestrating --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.10267) |

<a id="chapter-9"></a>

## 9. Conclusion

Agentic robotics connects behavioral choices to the robot's available capabilities and physical execution conditions. The survey emphasizes how information supports action, how outcomes guide continuation or correction, and how evidence from interaction can support decisions about retaining or revising capabilities. Sustained autonomy and capability improvement must be established under explicit evaluation conditions.


---

This companion summarizes the manuscript’s scope and organizes its sources. Quantitative comparisons, protocol details, and limitations should be read in the manuscript and the linked original sources.

## Edition and Version Notes

- Gibson’s book is cited in its original 1979 edition; the linked DOI identifies the 2014 Classic Edition reissue.
- The AgenticLab link points to arXiv version 3, matching the cited title; version 4 is titled PLanAR.
- RoboDojo is a live resource and may differ from the manuscript’s dated snapshot.

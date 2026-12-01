# Agentic Robotics: A Functional Perspective

<p align="center">
  Shaoli&nbsp;Hu<sup>1,*</sup>, Kaichen&nbsp;Zhou<sup>2,3,*</sup>, Xuan&nbsp;Qi<sup>4,*</sup>, Yuhong&nbsp;Zhao<sup>1,*</sup>, Yue&nbsp;Ma<sup>1</sup>, Feng&nbsp;Chen<sup>5</sup>, Yuelei&nbsp;Li<sup>6</sup>, Zhuoyang&nbsp;Liu<sup>7</sup>, Ao&nbsp;Qu<sup>2</sup>, Mazeyu&nbsp;Ji<sup>1</sup>, Ruihai&nbsp;Wu<sup>6</sup>, Xiaomeng&nbsp;Hu<sup>8</sup>, Zhiqin&nbsp;Yang<sup>1</sup>, Chenxin&nbsp;Li<sup>8</sup>, Tsung-Yi&nbsp;Ho<sup>8</sup>, Zhiyong&nbsp;Fan<sup>1</sup>, Qifeng&nbsp;Chen<sup>1</sup>, Jinhua&nbsp;Zhao<sup>2</sup>, Wenhan&nbsp;Luo<sup>1</sup>, Mengyu&nbsp;Wang<sup>3</sup>, Mac&nbsp;Schwager<sup>9</sup>, Paul&nbsp;Liang<sup>2</sup>, Fangneng&nbsp;Zhan<sup>1,✉</sup>
</p>

<p align="center">
  <sup>1</sup>&nbsp;HKUST &nbsp; <sup>2</sup>&nbsp;MIT &nbsp; <sup>3</sup>&nbsp;Harvard &nbsp; <sup>4</sup>&nbsp;UW &nbsp; <sup>5</sup>&nbsp;HKU &nbsp; <sup>6</sup>&nbsp;Caltech &nbsp; <sup>7</sup>&nbsp;UC Berkeley &nbsp; <sup>8</sup>&nbsp;CUHK &nbsp; <sup>9</sup>&nbsp;Stanford
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2611.39572">📄 arXiv:2611.39572</a> &nbsp;·&nbsp; ✉ <a href="mailto:fnzhan@ust.hk">fnzhan@ust.hk</a>
</p>

<p align="center">
  <img src="assets/affiliations.png" width="900" alt="Institutional logos in affiliation order: HKUST, MIT, Harvard, UW, HKU, Caltech, UC Berkeley, CUHK, Stanford">
</p>

Agentic robotics studies how robots autonomously select and coordinate available capabilities to achieve goals, using interaction feedback to revise their behavior. Recent foundation models offer new ways to interpret goals, plan actions, and assess outcomes, but translating these abilities into effective physical behavior requires decisions grounded in the robot’s observations, execution capabilities, and operating constraints. This survey investigates how recent robotic systems address this challenge through four functional aspects: perception and state representation; action interfaces and execution requirements; decision-making, planning, and coordination; and closed-loop feedback and capability improvement. Across these aspects, we analyze how foundation models, classical robotic methods, and learned policies contribute to acquiring relevant information, choosing feasible actions, and adjusting execution in agentic robotic pipelines. Within these pipelines, we further investigate how closed-loop feedback connects task execution with capability improvement, including changes to skills, programs, and models. We review benchmarks and reported results to assess how existing evaluations measure agentic execution and capability improvement, accounting for task demands, operating conditions, and externally provided information and execution support. We conclude by outlining research directions for reliable agentic execution and capability improvement, emphasizing how to perform evaluation reliably across tasks in real-world operation.

<!-- Source manuscript revision: a0d806c11cf693cd08a6ecaeca7afe060da654a6; bibliography keys are retained in HTML comments for traceability. -->

[![A robot observes, grasps and places a cup in a cabinet.](assets/figures/fig-01-overview.png)](assets/figures/fig-01-overview.png)

**Figure 1.** The cup-placement task connects perception, action interfaces, planning and feedback across the survey.

## Table of Contents

- [1. Introduction](#chapter-1)
- [2. Background: Robot Autonomy, Foundation Models, and Embodied Interfaces](#chapter-2)
  - [2.1. Foundations of Robot Autonomy](#chapter-2-1)
  - [2.2. Foundation Models and Robot Capabilities](#chapter-2-2)
- [3. Perception and State Representation](#chapter-3)
  - [3.1. Scene Representation and Understanding](#chapter-3-1)
  - [3.2. Task-Relevant Information Selection and Access](#chapter-3-2)
  - [3.3. Dynamic State Maintenance and Environmental Memory](#chapter-3-3)
- [4. Agentic Action Interfaces and Execution Requirements](#chapter-4)
  - [4.1. Action Specification and Delegation](#chapter-4-1)
  - [4.2. Execution Requirements and Feasibility Checks](#chapter-4-2)
- [5. Agentic Decision-Making, Planning and Coordination](#chapter-5)
  - [5.1. Action Proposal and Selection](#chapter-5-1)
  - [5.2. Task Planning and Execution Coordination](#chapter-5-2)
  - [5.3. Predictive Models for Action Evaluation and Planning](#chapter-5-3)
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
    - [7.5.3. Synthesis and Limits of the Reported Evidence](#chapter-7-5-3)
- [8. Challenges and Future Directions](#chapter-8)
  - [8.1. Agent-Directed Software–Hardware Co-Development](#chapter-8-1)
  - [8.2. Multimodal Sensing and Understanding for Physical Action](#chapter-8-2)
  - [8.3. Adaptive Multi-Agent and Multi-Robot Coordination](#chapter-8-3)
  - [8.4. Evaluating Sustained Autonomy and Capability Development](#chapter-8-4)
- [9. Conclusion](#chapter-9)
- [Contributing](#contributing)
- [Citation](#citation)

<a id="chapter-1"></a>

## 1. Introduction

A robot asked to put away a cup must find it, select a grasp it can execute, and decide what to do if the cup slips. The survey follows decisions like these across perception, action interfaces, planning, and feedback. It also asks what the system can retain for the next task and what evidence would establish a lasting gain.

[![Four branches link representative studies to the survey subsections.](assets/figures/fig-02-survey-map.png)](assets/figures/fig-02-survey-map.png)

**Figure 2.** The branches locate representative studies within the four functional sections.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning <!-- bib:sutton1999between --> | Artificial Intelligence / 1999 | [Publication](https://doi.org/10.1016/S0004-3702%2899%2900052-1) |
| Feedback Systems: An Introduction for Scientists and Engineers <!-- bib:astrom2008feedback --> | Princeton University Press (book) / 2008 | [Publication](https://authors.library.caltech.edu/records/yzs24-xsx88) |
| Deliberation for autonomous robots: A survey <!-- bib:ingrand2017deliberation --> | Artificial Intelligence / 2017 | [Publication](https://doi.org/10.1016/j.artint.2014.11.003) |
| Integrated Task and Motion Planning <!-- bib:garrett2021integrated --> | Annual Review of Control, Robotics, and Autonomous Systems / 2021 | [Publication](https://doi.org/10.1146/annurev-control-091420-084139) |
| Do As I Can, Not As I Say: Grounding Language in Robotic Affordances <!-- bib:ahn2022can --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v205/ichter23a.html) · [arXiv](https://arxiv.org/abs/2204.01691) |
| Inner Monologue: Embodied Reasoning through Planning with Language Models <!-- bib:huang2022inner --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v205/huang23c.html) · [arXiv](https://arxiv.org/abs/2207.05608) |
| REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction <!-- bib:c7pub_REFLECT --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/liu23g.html) |
| GPT-6 Astra: A New Generation of Intelligence <!-- bib:openai2026astraintro --> | Official model release report / 2026 | [Official source](https://openai.com/index/gpt-6-astra/) |
| Introducing Claude Opus 5.5 <!-- bib:anthropic2026opus55intro --> | Official model release report / 2026 | [Official source](https://www.anthropic.com/claude-opus-5-5) |
| An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond <!-- bib:zhang2026unexpectedrobotpolicyearly --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.24170) |
| Code as Policies: Language Model Programs for Embodied Control <!-- bib:liang2023code --> | ICRA / 2023 | [Publication](https://doi.org/10.1109/icra48891.2023.10160591) |
| RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control <!-- bib:pmlr-v229-zitkovich23a --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/zitkovich23a.html) |
| World Action Models are Zero-shot Policies <!-- bib:ye2026dreamzero --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2602.15922) |
| Gemini Robotics 1.5: Pushing the Frontier of Generalist Robots with Advanced Embodied Reasoning, Thinking, and Motion Transfer <!-- bib:geminiroboticsteam2025gr15 --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2510.03342) |
| RoboClaw: An Agentic Framework for Scalable Long-Horizon Robotic Tasks <!-- bib:li2026roboclawagenticframeworkscalable --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2603.11558) |
| Foundation models in robotics: Applications, challenges, and the future <!-- bib:firoozi2025foundation --> | The International Journal of Robotics Research / 2025 | [Publication](https://doi.org/10.1177/02783649241281508) |
| Towards Embodied Agentic AI: Review and Classification of LLM- and VLM-Driven Robot Autonomy and Interaction <!-- bib:salimpour2025towards --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2508.05294) |
| Agentic LLM-based robotic systems for real-world applications: a review on their agenticness and ethics <!-- bib:raptis2025agentic --> | Frontiers in Robotics and AI / 2025 | [Publication](https://doi.org/10.3389/frobt.2025.1605405) |

<a id="chapter-2"></a>

## 2. Background: Robot Autonomy, Foundation Models, and Embodied Interfaces

Classical autonomy provides the foundations for interpreting what foundation models add to robotic systems. This section connects partial observability, planning, temporally extended actions, and execution architectures to model capabilities and embodied interfaces.

<a id="chapter-2-1"></a>

### 2.1. Foundations of Robot Autonomy

Partial observability requires a robot to reason from incomplete observations and retained information. Task and motion planning, feedback control, layered architectures, and options provide complementary ways to organize decisions and execution at different levels of abstraction.

<details>
<summary>Belief updates and option execution (Eqs. 1–4)</summary>

As a cup moves out of view, the robot can update its belief about the cup’s location and use an option to control its actions until termination, interruption, or timeout.

<p align="center">
  <img src="assets/equations/section-2.svg" width="401" alt="Belief given interaction history, discrete belief update, option selection and primitive actions, and the next decision time (equations 1–4).">
</p>

</details>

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

Foundation models can interpret an instruction, generate control code or actions, predict physical outcomes, and assess progress. The section traces how each output reaches the robot and what observations, tools, and execution support it requires.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| On the Opportunities and Risks of Foundation Models <!-- bib:bommasani2021opportunities --> | arXiv preprint / 2021 | [arXiv](https://arxiv.org/abs/2108.07258) |
| Foundation Models for Decision Making: Problems, Methods, and Opportunities <!-- bib:yang2023foundation --> | arXiv preprint / 2023 | [arXiv](https://arxiv.org/abs/2303.04129) |
| An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond <!-- bib:zhang2026unexpectedrobotpolicyearly --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.24170) |
| Open X-Embodiment: Robotic Learning Datasets and RT-X Models <!-- bib:oneill2024open --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/icra57147.2024.10611477) |
| DROID: A Large-Scale In-The-Wild Robot Manipulation Dataset <!-- bib:khazatsky2024droid --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.120) · [arXiv](https://arxiv.org/abs/2403.12945) |
| Octo: An Open-Source Generalist Robot Policy <!-- bib:ghosh2024octo --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.090) · [arXiv](https://arxiv.org/abs/2405.12213) |
| Scaling Proprioceptive-Visual Learning with Heterogeneous Pre-trained Transformers <!-- bib:wang2024hpt --> | NeurIPS / 2024 | [Publication](https://doi.org/10.52202/079017-3952) |
| A Survey on Vision--Language--Action Models for Embodied AI <!-- bib:ma2026vlasurvey --> | IEEE Transactions on Neural Networks and Learning Systems / 2026 | [Publication](https://doi.org/10.1109/TNNLS.2025.3650584) · [arXiv](https://arxiv.org/abs/2405.14093) |
| GPT-6 Astra: A New Generation of Intelligence <!-- bib:openai2026astraintro --> | Official model release report / 2026 | [Official source](https://openai.com/index/gpt-6-astra/) |
| Introducing Claude Opus 5.5 <!-- bib:anthropic2026opus55intro --> | Official model release report / 2026 | [Official source](https://www.anthropic.com/claude-opus-5-5) |
| Gemini 4 Argon <!-- bib:google2026gemini4 --> | Model documentation / 2026 | [Official source](https://ai.google.dev/gemini-api/docs/models) |
| The Llama 3 Herd of Models <!-- bib:grattafiori2024llama3 --> | arXiv preprint / 2024 | [arXiv](https://arxiv.org/abs/2407.21783) |
| Qwen3 Technical Report <!-- bib:yang2025qwen3 --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2505.09388) |
| DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence <!-- bib:deepseekai2026v4 --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.19348) |
| Kimi K3: Open Frontier Intelligence <!-- bib:kimiteam2026k3 --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.24653) |
| GLM-5: from Vibe Coding to Agentic Engineering <!-- bib:glm5team2026glm5 --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2602.15763) |
| FAST: Efficient Action Tokenization for Vision-Language-Action Models <!-- bib:pertsch2025fast --> | RSS / 2025 | [Publication](https://doi.org/10.15607/RSS.2025.XXI.012) · [arXiv](https://arxiv.org/abs/2501.09747) |
| π₀: A Vision-Language-Action Flow Model for General Robot Control <!-- bib:black2024pi0 --> | RSS / 2025 | [Publication](https://doi.org/10.15607/RSS.2025.XXI.010) · [arXiv](https://arxiv.org/abs/2410.24164) |
| π₀.₇: a Steerable Generalist Robotic Foundation Model with Emergent Capabilities <!-- bib:ai2026pi07 --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2604.15483) |
| PaLM-E: An Embodied Multimodal Language Model <!-- bib:pmlr-v202-driess23a --> | ICML / 2023 | [Publication](https://proceedings.mlr.press/v202/driess23a.html) |
| Vision-Language Models as Success Detectors <!-- bib:du2023vision --> | CoLLAs / 2023 | [Publication](https://proceedings.mlr.press/v232/du23b.html) · [arXiv](https://arxiv.org/abs/2303.07280) |
| RoboReward: General-Purpose Vision-Language Reward Models for Robotics <!-- bib:lee2026roboreward --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2601.00675) |
| SAM 2: Segment Anything in Images and Videos <!-- bib:ravi2025sam2 --> | ICLR / 2025 | [arXiv](https://arxiv.org/abs/2408.00714) |
| Gemini Robotics 1.5: Pushing the Frontier of Generalist Robots with Advanced Embodied Reasoning, Thinking, and Motion Transfer <!-- bib:geminiroboticsteam2025gr15 --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2510.03342) |
| Robot Operating System 2: Design, architecture, and uses in the wild <!-- bib:macenski2022ros2 --> | Science Robotics / 2022 | [Publication](https://doi.org/10.1126/scirobotics.abm6074) · [arXiv](https://arxiv.org/abs/2211.07752) |
| Behavior Trees in Robotics and AI: An Introduction <!-- bib:colledanchise2018behavior --> | CRC Press / 2018 | [Publication](https://doi.org/10.1201/9780429489105) · [arXiv](https://arxiv.org/abs/1709.00084) |
| Toolformer: Language Models Can Teach Themselves to Use Tools <!-- bib:schick2023toolformer --> | NeurIPS / 2023 | [Publication](https://doi.org/10.52202/075280-2997) · [arXiv](https://arxiv.org/abs/2302.04761) |
| ReAct: Synergizing Reasoning and Acting in Language Models <!-- bib:yao2023react --> | ICLR / 2023 | [arXiv](https://arxiv.org/abs/2210.03629) |
| Model Context Protocol Specification, Revision 2024-11-05 <!-- bib:anthropic2024mcp --> | Protocol specification / 2024 | [Official source](https://modelcontextprotocol.io/specification/2024-11-05) |
| ROS-MCP-Server: Connect AI Models with Robots using MCP and ROS <!-- bib:varghese2025rosmcp --> | GitHub software repository / 2025 | [Official source](https://github.com/robotmcp/ros-mcp-server) |
| Language Models are Few-Shot Learners <!-- bib:brown2020language --> | NeurIPS / 2020 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2020/hash/1457c0d6bfcb4967418bfb8ac142f64a-Abstract.html) · [arXiv](https://arxiv.org/abs/2005.14165) |
| Learning Transferable Visual Models From Natural Language Supervision <!-- bib:radford2021clip --> | ICML / 2021 | [Publication](https://proceedings.mlr.press/v139/radford21a.html) |
| RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control <!-- bib:pmlr-v229-zitkovich23a --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/zitkovich23a.html) |
| V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning <!-- bib:assran2025v --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2506.09985) |
| Cosmos World Foundation Model Platform for Physical AI <!-- bib:agarwal2025cosmos --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2501.03575) |
| Vision Language Models are In-Context Value Learners <!-- bib:ma2025gvl --> | ICLR / 2025 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2025/hash/54854cf15a24fff9f5134a8641136fe4-Abstract-Conference.html) |

<a id="chapter-3"></a>

## 3. Perception and State Representation

Perception and memory make environmental information available for decisions. The analysis separates how a scene is represented, how task-relevant information is selected or queried, and how retained information is updated when the environment changes.

[![Three panels show scene representation, information access and memory updates.](assets/figures/fig-03-perception.png)](assets/figures/fig-03-perception.png)

**Figure 3.** A robot builds a scene representation, retrieves the details needed for its next action and updates its memory as the scene changes.

A new camera view updates the robot’s memory of the scene, and the placement goal guides which details it retrieves about the cup and shelf.

<p align="center">
  <img src="assets/equations/section-3.svg" width="214" alt="The maintained state is updated from the previous state, observation, and action. The goal selects decision context from that state (equations 5 and 6).">
</p>

<a id="chapter-3-1"></a>

### 3.1. Scene Representation and Understanding

Camera views, spatial maps, and object records expose different properties of a scene. SpatialHarness illustrates how a synchronized simulated scene can supply a view of an alignment that is difficult to see from the physical cameras.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| PaLM-E: An Embodied Multimodal Language Model <!-- bib:pmlr-v202-driess23a --> | ICML / 2023 | [Publication](https://proceedings.mlr.press/v202/driess23a.html) |
| RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control <!-- bib:pmlr-v229-zitkovich23a --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/zitkovich23a.html) |
| Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models <!-- bib:shi2025hi --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/shi25d.html) · [arXiv](https://arxiv.org/abs/2502.19417) |
| Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents <!-- bib:zhang2026harnessvla --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.08448) |
| SpatialHarness: Test-Time Spatial Scaffolding for Fine Robotic Manipulation <!-- bib:wang2026spatialharness --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2610.12457) |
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

Which details should reach the agent at the start of a task, and which can it request later? An object record can tell the agent where a cup was last seen. If a grasp requires a fresh depth measurement, Robo-Harness K1 lets the agent request one and measure again after moving.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models <!-- bib:shi2025hi --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/shi25d.html) · [arXiv](https://arxiv.org/abs/2502.19417) |
| Towards the Harness of Embodied Agents <!-- bib:wang2026thea --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.11246) |
| <i>Clio:</i> Real-Time Task-Driven Open-Set 3D Scene Graphs <!-- bib:Clio --> | IEEE Robotics and Automation Letters / 2024 | [Publication](https://doi.org/10.1109/lra.2024.3451395) · [arXiv](https://arxiv.org/abs/2404.13696) |
| Taskography: Evaluating robot task planning over large 3D scene graphs <!-- bib:agia2022taskography --> | CoRL proceedings / 2022 | [Publication](https://proceedings.mlr.press/v164/agia22a.html) · [arXiv](https://arxiv.org/abs/2207.05006) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation <!-- bib:c5capx --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/fu26u.html) · [arXiv](https://arxiv.org/abs/2603.22435) |
| Instruct2Act: Mapping Multi-modality Instructions to Robotic Actions with Large Language Model <!-- bib:c5instruct2act --> | arXiv preprint / 2023 | [arXiv](https://arxiv.org/abs/2305.11176) |
| Demonstrating OK-Robot: What Really Matters in Integrating Open-Knowledge Models for Robotics <!-- bib:liu2024okrobot --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.091) |
| Robo-Harness K1: Harnessing Robot-Use Agents via Perception Augmentation <!-- bib:li2026roboharnessk1 --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.29389) |
| SayPlan: Grounding Large Language Models using 3D Scene Graphs for Scalable Robot Task Planning <!-- bib:rana2023sayplan --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/rana23a.html) · [arXiv](https://arxiv.org/abs/2307.06135) |
| EmbodiedRAG: Dynamic 3D Scene Graph Retrieval for Efficient and Scalable Robot Task Planning <!-- bib:EmbodiedRAGSceneGraph --> | arXiv preprint / 2024 | [arXiv](https://arxiv.org/abs/2410.23968) |

<a id="chapter-3-3"></a>

### 3.3. Dynamic State Maintenance and Environmental Memory

An earlier observation can help locate a cup after it leaves view. The robot must also track what may have changed since that observation. Object and transition memories can preserve both a part’s state and how an earlier action changed it.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| ReMEmbR: Building and Reasoning Over Long-Horizon Spatio-Temporal Memory for Robot Navigation <!-- bib:ReMEmbR --> | ICRA / 2025 | [Publication](https://doi.org/10.1109/icra55743.2025.11127706) · [arXiv](https://arxiv.org/abs/2409.13682) |
| 3D-Mem: 3D Scene Memory for Embodied Exploration and Reasoning <!-- bib:ThreeDMem --> | CVPR / 2025 | [Publication](https://doi.org/10.1109/cvpr52734.2025.01612) · [arXiv](https://arxiv.org/abs/2411.17735) |
| RoboMemory: A Brain-inspired Multi-memory Agentic Framework for Interactive Environmental Learning in Physical Embodied Systems <!-- bib:RoboMemory --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2508.01415) |
| Statler: State-Maintaining Language Models for Embodied Reasoning <!-- bib:Statler --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/icra57147.2024.10610634) · [arXiv](https://arxiv.org/abs/2306.17840) |
| Dynamem: Online Dynamic Spatio-Semantic Memory for Open World Mobile Manipulation <!-- bib:DynaMem --> | ICRA / 2025 | [Publication](https://doi.org/10.1109/icra55743.2025.11127619) · [arXiv](https://arxiv.org/abs/2411.04999) |
| Language-Grounded Dynamic Scene Graphs for Interactive Object Search With Mobile Manipulation <!-- bib:MoMaLLM --> | IEEE Robotics and Automation Letters / 2024 | [Publication](https://doi.org/10.1109/lra.2024.3441495) · [arXiv](https://arxiv.org/abs/2403.08605) |
| Towards the Harness of Embodied Agents <!-- bib:wang2026thea --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.11246) |
| MemoryVLA: Perceptual-Cognitive Memory in Vision-Language-Action Models for Robotic Manipulation <!-- bib:MemoryVLA --> | ICLR / 2026 | [Publication](https://iclr.cc/virtual/2026/poster/10011504) · [arXiv](https://arxiv.org/abs/2508.19236) |
| Analytic Concept-Centric Memory for Agentic Embodied Manipulation <!-- bib:sun2026analyticmemory --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.29774) |

<a id="chapter-4"></a>

## 4. Agentic Action Interfaces and Execution Requirements

An agent must relate an intended operation to available execution capabilities and the current scene. This section examines the scope of a single invocation, the information required to specify it, and the execution conditions that can be checked or enforced.

[![Action interfaces divide responsibility between the caller and the executor.](assets/figures/fig-04-action-interfaces.png)](assets/figures/fig-04-action-interfaces.png)

**Figure 4.** The grasp interface determines who supplies the target pose and which execution conditions the robot can check.

During a grasp, the skill uses its invocation parameters and the interaction history to produce each primitive action until the next decision.

<p align="center">
  <img src="assets/equations/section-4.svg" width="325" alt="The option policy generates primitive actions from history and invocation parameters until the next decision (equation 7).">
</p>

<a id="chapter-4-1"></a>

### 4.1. Action Specification and Delegation

A grasp request might name an object, supply a target pose, or specify a control program. The interface determines which parameters the caller supplies and which steps the executor handles. Agent as Policy illustrates how an agent can revise its commands after observing the robot’s response.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Language-Grounded Dynamic Scene Graphs for Interactive Object Search With Mobile Manipulation <!-- bib:MoMaLLM --> | IEEE Robotics and Automation Letters / 2024 | [Publication](https://doi.org/10.1109/lra.2024.3441495) · [arXiv](https://arxiv.org/abs/2403.08605) |
| Do As I Can, Not As I Say: Grounding Language in Robotic Affordances <!-- bib:ahn2022can --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v205/ichter23a.html) · [arXiv](https://arxiv.org/abs/2204.01691) |
| Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models <!-- bib:shi2025hi --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/shi25d.html) · [arXiv](https://arxiv.org/abs/2502.19417) |
| CLIPort: What and Where Pathways for Robotic Manipulation <!-- bib:c5cliport --> | CoRL proceedings / 2022 | [Publication](https://proceedings.mlr.press/v164/shridhar22a.html) · [arXiv](https://arxiv.org/abs/2109.12098) |
| RT-H: Action Hierarchies using Language <!-- bib:c5rth --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.049) · [arXiv](https://arxiv.org/abs/2403.01823) |
| Towards the Harness of Embodied Agents <!-- bib:wang2026thea --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.11246) |
| Sequential Composition of Dynamically Dexterous Robot Behaviors <!-- bib:burridge1999sequential --> | The International Journal of Robotics Research / 1999 | [Publication](https://doi.org/10.1177/02783649922066385) |
| SkiROS2: A Skill-Based Robot Control Platform for ROS <!-- bib:mayr2023skiros2 --> | IROS / 2023 | [Publication](https://doi.org/10.1109/IROS55552.2023.10342216) |
| DexHoldem: An Agentic Robotics Benchmark for Dexterous Manipulation in Texas Hold'em <!-- bib:chen2026dexholdem --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2605.18727) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation <!-- bib:c5capx --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/fu26u.html) · [arXiv](https://arxiv.org/abs/2603.22435) |
| Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware <!-- bib:c5act --> | RSS / 2023 | [Publication](https://doi.org/10.15607/RSS.2023.XIX.016) · [arXiv](https://arxiv.org/abs/2304.13705) |
| Real-Time Execution of Action Chunking Flow Policies <!-- bib:black2025rtc --> | NeurIPS / 2025 | [Publication](https://doi.org/10.52202/085713-1122) · [arXiv](https://arxiv.org/abs/2506.07339) |
| Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents <!-- bib:zhang2026harnessvla --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.08448) |
| LLM3:Large Language Model-based Task and Motion Planning with Motion Failure Reasoning <!-- bib:wang2024llm3 --> | IROS / 2024 | [Publication](https://doi.org/10.1109/IROS58592.2024.10801328) · [arXiv](https://arxiv.org/abs/2403.11552) |
| Trust the PRoC3S: Solving Long-Horizon Robotics Problems with LLMs and Constraint Satisfaction <!-- bib:curtis2024proc3s --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/curtis25a.html) |
| Enabling Extensible Embodied Capabilities with Tools <!-- bib:c5etp --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2605.26637) |
| Robot Operating System 2: Design, architecture, and uses in the wild <!-- bib:macenski2022ros2 --> | Science Robotics / 2022 | [Publication](https://doi.org/10.1126/scirobotics.abm6074) · [arXiv](https://arxiv.org/abs/2211.07752) |
| HAMSTER: Hierarchical Action Models For Open-World Robot Manipulation <!-- bib:li2025hamster --> | ICLR / 2025 | [arXiv](https://arxiv.org/abs/2502.05485) |
| PIVOT: Iterative Visual Prompting Elicits Actionable Knowledge for VLMs <!-- bib:c5pivot --> | ICML / 2024 | [Publication](https://proceedings.mlr.press/v235/nasiriany24a.html) · [arXiv](https://arxiv.org/abs/2402.07872) |
| VIA: Visual Interface Agent for Robot Control <!-- bib:c5visualinterface --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.11119v1) |
| Robots That Ask For Help: Uncertainty Alignment for Large Language Model Planners <!-- bib:ren2023knowno --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/ren23a.html) · [arXiv](https://arxiv.org/abs/2307.01928) |
| Code as Policies: Language Model Programs for Embodied Control <!-- bib:liang2023code --> | ICRA / 2023 | [Publication](https://doi.org/10.1109/icra48891.2023.10160591) |
| Instruct2Act: Mapping Multi-modality Instructions to Robotic Actions with Large Language Model <!-- bib:c5instruct2act --> | arXiv preprint / 2023 | [arXiv](https://arxiv.org/abs/2305.11176) |
| Agent as Policy for Robotic Manipulation <!-- bib:jia2026agentaspolicy --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.12541) |

<a id="chapter-4-2"></a>

### 4.2. Execution Requirements and Feasibility Checks

Before motion begins, an executor can check whether a target pose is reachable or a path is clear. During motion, Auriga’s simulated executor can halt a trajectory and report how far it has deviated. A reachability check establishes that the robot can reach a pose under the modeled conditions. Confirming a grasp also requires evidence about contact with the object.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Harness VLA: Steering Frozen VLAs into Reliable Manipulation Primitives via Memory-Guided Agents <!-- bib:zhang2026harnessvla --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.08448) |
| DexHoldem: An Agentic Robotics Benchmark for Dexterous Manipulation in Texas Hold'em <!-- bib:chen2026dexholdem --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2605.18727) |
| Integrated Task and Motion Planning <!-- bib:garrett2021integrated --> | Annual Review of Control, Robotics, and Autonomous Systems / 2021 | [Publication](https://doi.org/10.1146/annurev-control-091420-084139) |
| LLM3:Large Language Model-based Task and Motion Planning with Motion Failure Reasoning <!-- bib:wang2024llm3 --> | IROS / 2024 | [Publication](https://doi.org/10.1109/IROS58592.2024.10801328) · [arXiv](https://arxiv.org/abs/2403.11552) |
| Trust the PRoC3S: Solving Long-Horizon Robotics Problems with LLMs and Constraint Satisfaction <!-- bib:curtis2024proc3s --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/curtis25a.html) |
| Towards the Harness of Embodied Agents <!-- bib:wang2026thea --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.11246) |
| Auriga Technical Report: A Task-Agnostic Agent Harness for Zero-Shot Embodied Manipulation <!-- bib:wang2026auriga --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2611.01112) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation <!-- bib:c5capx --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/fu26u.html) · [arXiv](https://arxiv.org/abs/2603.22435) |

<a id="chapter-5"></a>

## 5. Agentic Decision-Making, Planning and Coordination

Decision-making connects available actions to task goals. The survey examines proposal and selection, planning and execution coordination, and the use of predicted outcomes to guide action selection or generation.

[![Diagram of action selection, planning, coordination and predictive evaluation.](assets/figures/fig-05-decision-making.png)](assets/figures/fig-05-decision-making.png)

**Figure 5.** Candidate actions can be evaluated through predicted outcomes and organized into a plan that respects task dependencies.

Given the goal and the current scene context, the robot selects a skill and its parameters together, such as a grasp and a target pose.

<p align="center">
  <img src="assets/equations/section-5.svg" width="302" alt="The high-level policy selects an option and its parameters given decision context and goal (equation 8).">
</p>

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Inner Monologue: Embodied Reasoning through Planning with Language Models <!-- bib:huang2022inner --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v205/huang23c.html) · [arXiv](https://arxiv.org/abs/2207.05608) |
| Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models <!-- bib:shi2025hi --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/shi25d.html) · [arXiv](https://arxiv.org/abs/2502.19417) |
| HAMSTER: Hierarchical Action Models For Open-World Robot Manipulation <!-- bib:li2025hamster --> | ICLR / 2025 | [arXiv](https://arxiv.org/abs/2502.05485) |
| OneTwoVLA: A Unified Vision-Language-Action Model with Adaptive Reasoning <!-- bib:lin2025onetwovla --> | ICLR / 2026 | [arXiv](https://arxiv.org/abs/2505.11917) |
| What Matters in Orchestrating Robot Policies: A Systematic Study of Hierarchical VLA Agents <!-- bib:hu2026orchestrating --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.10267) |
| CoPAL: Corrective Planning of Robot Actions with Large Language Models <!-- bib:joublin2024copal --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610434) · [arXiv](https://arxiv.org/abs/2310.07263) |
| MALMM: Multi-Agent Large Language Models for Zero-Shot Robotic Manipulation <!-- bib:singh2024malmm --> | IROS / 2025 | [Publication](https://doi.org/10.1109/IROS60139.2025.11247340) · [arXiv](https://arxiv.org/abs/2411.17636) |
| Addressing the Orchestration Gap in Generalist Robots via Physical Agency <!-- bib:galanti2026pigey --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.21725) |

<a id="chapter-5-1"></a>

### 5.1. Action Proposal and Selection

A robot agent can select a skill from a library, generate a control program or planning objective, or use actions proposed by a learned policy. When several candidates are available, the agent must judge which one fits the task and can be executed. If that choice remains uncertain, it can ask for help before acting.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Do As I Can, Not As I Say: Grounding Language in Robotic Affordances <!-- bib:ahn2022can --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v205/ichter23a.html) · [arXiv](https://arxiv.org/abs/2204.01691) |
| SayCanPay: Heuristic Planning with Large Language Models Using Learnable Domain Knowledge <!-- bib:hazra2024saycanpay --> | AAAI / 2024 | [Publication](https://doi.org/10.1609/aaai.v38i18.29991) · [arXiv](https://arxiv.org/abs/2308.12682) |
| Grounded Decoding: Guiding Text Generation with Grounded Models for Embodied Agents <!-- bib:huang2023grounded --> | NeurIPS / 2023 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2023/hash/bb3cfcb0284642a973dd631ec9184f2f-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2303.00855) |
| CLASP: Language-Driven Robot Skill Selection and Composition using Task-Parameterized Learning <!-- bib:knauer2026clasp --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.08169) |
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

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Integrated Task and Motion Planning <!-- bib:garrett2021integrated --> | Annual Review of Control, Robotics, and Autonomous Systems / 2021 | [Publication](https://doi.org/10.1146/annurev-control-091420-084139) |
| LLM+P: Empowering Large Language Models with Optimal Planning Proficiency <!-- bib:liu2023llmp --> | arXiv preprint / 2023 | [arXiv](https://arxiv.org/abs/2304.11477) |
| SayPlan: Grounding Large Language Models using 3D Scene Graphs for Scalable Robot Task Planning <!-- bib:rana2023sayplan --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/rana23a.html) · [arXiv](https://arxiv.org/abs/2307.06135) |
| Trust the PRoC3S: Solving Long-Horizon Robotics Problems with LLMs and Constraint Satisfaction <!-- bib:curtis2024proc3s --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/curtis25a.html) |
| ReKep: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation <!-- bib:huang2025rekep --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/huang25g.html) |
| LLM3:Large Language Model-based Task and Motion Planning with Motion Failure Reasoning <!-- bib:wang2024llm3 --> | IROS / 2024 | [Publication](https://doi.org/10.1109/IROS58592.2024.10801328) · [arXiv](https://arxiv.org/abs/2403.11552) |
| Text2Motion: from natural language instructions to feasible plans <!-- bib:lin2023text2motion --> | Autonomous Robots / 2023 | [Publication](https://doi.org/10.1007/s10514-023-10131-7) · [arXiv](https://arxiv.org/abs/2303.12153) |
| Inner Monologue: Embodied Reasoning through Planning with Language Models <!-- bib:huang2022inner --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v205/huang23c.html) · [arXiv](https://arxiv.org/abs/2207.05608) |
| Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models <!-- bib:shi2025hi --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/shi25d.html) · [arXiv](https://arxiv.org/abs/2502.19417) |
| OneTwoVLA: A Unified Vision-Language-Action Model with Adaptive Reasoning <!-- bib:lin2025onetwovla --> | ICLR / 2026 | [arXiv](https://arxiv.org/abs/2505.11917) |
| ProgPrompt: Generating Situated Robot Task Plans using Large Language Models <!-- bib:singh2023progprompt --> | ICRA / 2023 | [Publication](https://doi.org/10.1109/icra48891.2023.10161317) · [arXiv](https://arxiv.org/abs/2209.11302) |
| LLM-Planner: Few-Shot Grounded Planning for Embodied Agents with Large Language Models <!-- bib:song2023llmplanner --> | ICCV / 2023 | [Publication](https://doi.org/10.1109/iccv51070.2023.00280) · [arXiv](https://arxiv.org/abs/2212.04088) |
| MALMM: Multi-Agent Large Language Models for Zero-Shot Robotic Manipulation <!-- bib:singh2024malmm --> | IROS / 2025 | [Publication](https://doi.org/10.1109/IROS60139.2025.11247340) · [arXiv](https://arxiv.org/abs/2411.17636) |
| Real-Time Execution of Action Chunking Flow Policies <!-- bib:black2025rtc --> | NeurIPS / 2025 | [Publication](https://doi.org/10.52202/085713-1122) · [arXiv](https://arxiv.org/abs/2506.07339) |
| HiRT: Enhancing Robotic Control with Hierarchical Robot Transformers <!-- bib:zhang2024hirt --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/zhang25b.html) · [arXiv](https://arxiv.org/abs/2410.05273) |
| SMART-LLM: Smart Multi-Agent Robot Task Planning using Large Language Models <!-- bib:kannan2024smartllm --> | IROS / 2024 | [Publication](https://doi.org/10.1109/IROS58592.2024.10802322) · [arXiv](https://arxiv.org/abs/2309.10062) |
| RoCo: Dialectic Multi-Robot Collaboration with Large Language Models <!-- bib:mandi2024roco --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610855) · [arXiv](https://arxiv.org/abs/2307.04738) |
| COHERENT: Collaboration of Heterogeneous Multi-Robot System with Large Language Models <!-- bib:liu2025coherent --> | ICRA / 2025 | [Publication](https://doi.org/10.1109/ICRA55743.2025.11127808) · [arXiv](https://arxiv.org/abs/2409.15146) |
| Building Cooperative Embodied Agents Modularly with Large Language Models <!-- bib:zhang2024coela --> | ICLR / 2024 | [Publication PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/54b8b4e0b4ba4aad112e84f32e3b5dbb-Paper-Conference.pdf) · [arXiv](https://arxiv.org/abs/2307.02485) |
| MOSAIC: Modular Foundation Models for Assistive and Interactive Cooking <!-- bib:wang2024mosaic --> | CoRL proceedings / 2025 | [Publication](https://proceedings.mlr.press/v270/wang25h.html) · [arXiv](https://arxiv.org/abs/2402.18796) |
| Learning to Assist: Collaborative VLAs for Implicit Human-Robot Collaboration <!-- bib:xu2026learnassist --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.12475) |
| ProVox: Personalization and Proactive Planning for Situated Human-Robot Collaboration <!-- bib:grannen2025provox --> | IEEE Robotics and Automation Letters / 2025 | [Publication](https://doi.org/10.1109/lra.2025.3583460) · [arXiv](https://arxiv.org/abs/2506.12248) |
| PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-agent Tasks <!-- bib:chang2025partnr --> | ICLR / 2025 | [arXiv](https://arxiv.org/abs/2411.00081) |

<a id="chapter-5-3"></a>

### 5.3. Predictive Models for Action Evaluation and Planning

A robot can plan toward an imagined future, compare candidate actions by their predicted consequences, or use a forecast while generating its next movement. The section examines where prediction enters the decision and whether the resulting task gains justify the extra computation.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Follow Your Pose: Pose-Guided Text-to-Video Generation Using Pose-Free Videos <!-- bib:ma2024follow --> | AAAI / 2024 | [Publication](https://ojs.aaai.org/index.php/AAAI/article/view/28206) |
| Learning Universal Policies via Text-Guided Video Generation <!-- bib:du2023unipi --> | NeurIPS / 2023 | [Publication PDF](https://proceedings.neurips.cc/paper_files/paper/2023/file/1d5b9233ad716a43be5c0d3023cb82d0-Paper-Conference.pdf) · [arXiv](https://arxiv.org/abs/2302.00111) |
| Video Language Planning <!-- bib:du2024vlp --> | ICLR / 2024 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2024/hash/848784373188ddf641079524e89e0ac9-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2310.10625) |
| Robotic Manipulation by Imitating Generated Videos Without Physical Demonstrations <!-- bib:patel2026rigvid --> | ICLR / 2026 | [Publication PDF](https://openreview.net/pdf/3932dc40a766cac472d3e9eec9189af31cb221ed.pdf) · [arXiv](https://arxiv.org/abs/2507.00990) |
| Zero-Shot Robotic Manipulation with Pretrained Image-Editing Diffusion Models <!-- bib:black2024susie --> | ICLR / 2024 | [Publication PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/8ea50bf458f6070548b11babbe0bf89b-Paper-Conference.pdf) · [arXiv](https://arxiv.org/abs/2310.10639) |
| DINO-WM: World Models on Pre-trained Visual Features enable Zero-shot Planning <!-- bib:zhou2024dinowm --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/zhou25t.html) · [arXiv](https://arxiv.org/abs/2411.04983) |
| V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning <!-- bib:assran2025v --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2506.09985) |
| Hierarchical Planning with Latent World Models <!-- bib:zhang2026hwm --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2604.03208v1) |
| World Action Planner: Generalizable Robot Decision-Making with Action-Conditioned World Models <!-- bib:zhang2026worldactionplanner --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.27599) |
| Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning <!-- bib:kim2026cosmos --> | ICLR / 2026 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2026/hash/748becc400a57c0e31cfe6a2e7951467-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2601.16163) |
| From Foresight to Forethought: VLM-In-the-Loop Policy Steering via Latent Alignment <!-- bib:wu2025forewarn --> | RSS / 2025 | [Publication](https://doi.org/10.15607/RSS.2025.XXI.076) · [arXiv](https://arxiv.org/abs/2502.01828) |
| EmbodiedSkills: World Action Model-augmented Cascaded Skills for Vision-Language-Action Agent <!-- bib:wang2026embodiedskills --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.01281) |
| Unified World Models: Coupling Video and Action Diffusion for Pretraining on Large Robotic Datasets <!-- bib:zhu2025uwm --> | RSS / 2025 | [Publication](https://doi.org/10.15607/RSS.2025.XXI.015) · [arXiv](https://arxiv.org/abs/2504.02792) |
| World Action Models are Zero-shot Policies <!-- bib:ye2026dreamzero --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2602.15922) |
| Video Prediction Policy: A Generalist Robot Policy with Predictive Visual Representations <!-- bib:hu2025vpp --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/hu25g.html) · [arXiv](https://arxiv.org/abs/2412.14803) |
| Predictive Inverse Dynamics Models are Scalable Learners for Robotic Manipulation <!-- bib:tian2025seer --> | ICLR / 2025 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2025/hash/e5b5c402bb7bd5e60bede6961d6fe39e-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2412.15109) |
| Test-Time Scaling for World Action Models via Zero-Shot Geometric Evaluation <!-- bib:zhao2026geobon --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.17454) |
| World-Coherent Decoding: Self-Verifying Test-Time Planning for World Action Models <!-- bib:zhang2026wcd --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.02159) |

<a id="chapter-6"></a>

## 6. Closed-Loop Feedback and Capability Improvement

Execution feedback supports outcome assessment, correction of the current task, retention of experience, and the organization of further learning. These functions are connected but need not occur in a fixed sequence, and successful recovery does not by itself demonstrate learning.

[![Feedback loops connect outcome assessment and recovery to updates retained across tasks.](assets/figures/fig-07-feedback.png)](assets/figures/fig-07-feedback.png)

**Figure 7.** Feedback can guide recovery during the current task and inform changes that carry over to later tasks.

The robot can assess whether the cup reached the shelf during this attempt and use evidence from experience to update a skill for later tasks.

<p align="center">
  <img src="assets/equations/section-6.svg" width="220" alt="Execution assessment: yₜ = 𝒱(history, goal, option, parameters). Retained update: Θⱼ₊₁ = Uⱼ(Θⱼ, 𝒟ⱼ) (equations 9 and 10).">
</p>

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
| Robometer: Scaling General-Purpose Robotic Reward Models via Trajectory Comparisons <!-- bib:c7robometer --> | RSS / 2026 | [Publication](https://doi.org/10.15607/RSS.2026.XXII.140) · [arXiv](https://arxiv.org/abs/2603.02115) |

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
| SteerAct: Unlocking Action Models through Few-Shot Temporal Steering <!-- bib:zhou2026steeract --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2610.25632) |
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

<a id="chapter-6-4"></a>

### 6.4. Learning Harnesses and Recursive Self-Improvement

A learning harness organizes practice trials, resets the environment, and tests proposed changes before adopting them. When the agent revises the harness itself, later trials can test whether the revised mechanism chooses more informative experiments or produces better updates under the same budget.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents <!-- bib:c7dgm --> | ICLR / 2026 | [Official source](https://iclr.cc/virtual/2026/poster/10007327) · [arXiv](https://arxiv.org/abs/2505.22954) |
| Hyperagents <!-- bib:c7hyperagents --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2603.19461v1) |
| AutoRT: Embodied Foundation Models for Large Scale Orchestration of Robotic Agents <!-- bib:ahn2024autort --> | arXiv preprint / 2024 | [arXiv](https://arxiv.org/abs/2401.12963) |
| RoboClaw: An Agentic Framework for Scalable Long-Horizon Robotic Tasks <!-- bib:li2026roboclawagenticframeworkscalable --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2603.11558) |
| Eureka: Human-Level Reward Design via Coding Large Language Models <!-- bib:c7eureka --> | ICLR / 2024 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2024/hash/70c26937fbf3d4600b69a129031b66ec-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2310.12931) |
| DrEureka: Language Model Guided Sim-To-Real Transfer <!-- bib:c7dreureka --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.094) |
| HARBOR: A Harness Framework for Agentic Robot Reinforcement Learning <!-- bib:c7harbor --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.08610) |
| ENPIRE: Agentic Robot Policy Self-Improvement in the Real World <!-- bib:c7enpire --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.19980) |
| EmbodiRSI: Recursive Self-Improvement for Data-Efficient Robot Adaptation <!-- bib:c7embodirsi --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.38905v3) |
| Embodied Turing Machines: Stateful Code for Robot Recursive Self-Improvement <!-- bib:c7coap --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2610.12369v1) |
| ETA: A New Agentic Paradigm for Embodied Tasks <!-- bib:chen2026eta --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.03924) |
| Physical RSI 1.0: Recursive Self-Harness for Scaling Embodied Skills <!-- bib:physicalrsi2026 --> | Project website and open-source software / 2026 | [Official source](https://mmlab.hk/research/PhysicalRSI) |
| A Self-Improving Coding Agent <!-- bib:c7sica --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2504.15228v2) |
| Playful Agentic Robot Learning <!-- bib:c7rats --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.19419) |
| Bootstrap Your Own Skills: Learning to Solve New Tasks with Large Language Model Guidance <!-- bib:c7boss --> | CoRL proceedings / 2023 | [Publication](https://proceedings.mlr.press/v229/zhang23a.html) |
| Leave no Trace: Learning to Reset for Safe and Autonomous Reinforcement Learning <!-- bib:c7leavenotrace --> | ICLR / 2018 | [Publication PDF](https://openreview.net/pdf/2cbc181de7f174a5de23a150263e0ea74d256c52.pdf) · [arXiv](https://arxiv.org/abs/1711.06782) |
| Robot Fine-Tuning Made Easy: Pre-Training Rewards and Policies for Autonomous Real-World Reinforcement Learning <!-- bib:c7robofume --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610421) |
| SERL: A Software Suite for Sample-Efficient Robotic Reinforcement Learning <!-- bib:c7serl --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610040) |
| Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation <!-- bib:gu2026real2worlds2real --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2611.31098) |
| Self-Evolving Embodied Agents via Skill-Harness Evolution <!-- bib:c7shaper --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2608.11350) |
| RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement <!-- bib:c7regenharness --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.27612v1) |
| What Stops Recursive Self-Improvement in Robotics? Lessons from 123 Rounds of Agentic Skill Discovery <!-- bib:c7rsi123 --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.31760v1) |

<a id="chapter-7"></a>

## 7. Benchmarks and Evaluation

Which decisions does a robot make during a benchmark, and which does the evaluation setup make for it? The section compares what systems can observe, which actions they can invoke, and what help they receive during execution and recovery. These conditions shape how the reported scores can be interpreted.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| RLBench: The Robot Learning Benchmark & Learning Environment <!-- bib:c8pub_c5rlbench --> | IEEE Robotics and Automation Letters / 2020 | [Publication](https://doi.org/10.1109/LRA.2020.2974707) |
| CALVIN: A Benchmark for Language-Conditioned Policy Learning for Long-Horizon Robot Manipulation Tasks <!-- bib:c8pub_c5calvin --> | IEEE Robotics and Automation Letters / 2022 | [Publication](https://doi.org/10.1109/LRA.2022.3180108) |
| LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning <!-- bib:c8pub_c5libero --> | NeurIPS / 2023 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2023/hash/8c3c666820ea055a77726d66fc7d447f-Abstract-Datasets_and_Benchmarks.html) |
| BEHAVIOR-1K: A Human-Centered, Embodied AI Benchmark with 1,000 Everyday Activities and Realistic Simulation <!-- bib:c5behavior --> | arXiv preprint / 2024 | [arXiv](https://arxiv.org/abs/2403.09227) |
| RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies <!-- bib:c8robodojo --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.04434v1) |
| THE COLOSSEUM: A Benchmark for Evaluating Generalization for Robotic Manipulation <!-- bib:c8pub_c5colosseum --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.133) · [arXiv](https://arxiv.org/abs/2402.08191) |
| OpenEQA: Embodied Question Answering in the Era of Foundation Models <!-- bib:OpenEQA --> | CVPR / 2024 | [Publication](https://openaccess.thecvf.com/content/CVPR2024/html/Majumdar_OpenEQA_Embodied_Question_Answering_in_the_Era_of_Foundation_Models_CVPR_2024_paper.html) |
| GOAT-Bench: A Benchmark for Multi-Modal Lifelong Navigation <!-- bib:c8pub_GOATBench --> | CVPR / 2024 | [Publication](https://openaccess.thecvf.com/content/CVPR2024/html/Khanna_GOAT-Bench_A_Benchmark_for_Multi-Modal_Lifelong_Navigation_CVPR_2024_paper.html) · [arXiv](https://arxiv.org/abs/2404.06609) |
| RoboMME: Benchmarking and Understanding Memory for Robotic Generalist Policies <!-- bib:c8pub_RoboMME --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/dai26c.html) |
| EmbodiedBench: Comprehensive Benchmarking Multi-modal Large Language Models for Vision-Driven Embodied Agents <!-- bib:yang2025embodiedbench --> | ICML / 2025 | [Publication](https://proceedings.mlr.press/v267/yang25f.html) · [arXiv](https://arxiv.org/abs/2502.09560) |
| Embodied Agent Interface: Benchmarking LLMs for Embodied Decision Making <!-- bib:li2024eai --> | NeurIPS / 2024 | [Publication](https://doi.org/10.52202/079017-3188) · [arXiv](https://arxiv.org/abs/2410.07166) |
| PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-agent Tasks <!-- bib:chang2025partnr --> | ICLR / 2025 | [arXiv](https://arxiv.org/abs/2411.00081) |
| RoCo: Dialectic Multi-Robot Collaboration with Large Language Models <!-- bib:mandi2024roco --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610855) · [arXiv](https://arxiv.org/abs/2307.04738) |
| CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation <!-- bib:c5capx --> | ICML / 2026 | [Publication](https://proceedings.mlr.press/v306/fu26u.html) · [arXiv](https://arxiv.org/abs/2603.22435) |
| RobotWorld: Benchmarking Multimodal Agents for Robot Use Across Diverse Tasks and Embodiments <!-- bib:c8robotworld --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2610.10409v1) |
| IS-Bench: Evaluating Interactive Safety of VLM-Driven Embodied Agents in Daily Household Tasks <!-- bib:c8isbench --> | AAAI / 2026 | [Publication](https://doi.org/10.1609/aaai.v40i42.40880) · [arXiv](https://arxiv.org/abs/2506.16402) |
| REPAIR-Bench: A Benchmark for Robot Error Perception And Interaction Recovery <!-- bib:c8repair --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.29937v1) |
| LIBERO-RECOVER: Beyond Task Success Towards Failure Recovery in Robotic Manipulation Models <!-- bib:c7recover --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.05178v1) |
| Embodied First Exam <!-- bib:c8efe --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2611.12177) |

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
| Embodied First Exam <!-- bib:c8efe --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2611.12177) |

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
| Embodied First Exam <!-- bib:c8efe --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2611.12177) |
| THE COLOSSEUM: A Benchmark for Evaluating Generalization for Robotic Manipulation <!-- bib:c8pub_c5colosseum --> | RSS / 2024 | [Publication](https://doi.org/10.15607/RSS.2024.XX.133) · [arXiv](https://arxiv.org/abs/2402.08191) |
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
| Embodied Playground: A Long-Horizon Agentic Robotics Benchmark for Physical, Strategic, and Spatial Reasoning <!-- bib:c8embodiedplayground --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2610.27039) |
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
| Embodied First Exam <!-- bib:c8efe --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2611.12177) |
| LIBERO-RECOVER: Beyond Task Success Towards Failure Recovery in Robotic Manipulation Models <!-- bib:c7recover --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.05178v1) |
| RoboRecover: Benchmarking Robot Policy Recovery under Execution Deviations <!-- bib:c8roborecover --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.28952v1) |
| PLanAR: Planning-Language-Grounded Agentic Reasoning for Robot Manipulation <!-- bib:c8agenticlab --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2602.01662) |
| CheckVLA: Execution-Time Verification with Action-Conditioned World Model for Long-Horizon Mobile Manipulation <!-- bib:c7checkvla --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.26789) |
| LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning <!-- bib:c8pub_c5libero --> | NeurIPS / 2023 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2023/hash/8c3c666820ea055a77726d66fc7d447f-Abstract-Datasets_and_Benchmarks.html) |
| Continual World: A Robotic Benchmark For Continual Reinforcement Learning <!-- bib:c8continualworld --> | NeurIPS / 2021 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2021/hash/ef8446f35513a8d6aa2308357a268a7e-Abstract.html) · [arXiv](https://arxiv.org/abs/2105.10919v3) |
| RoboCasa365: A Large-Scale Simulation Framework for Training and Benchmarking Generalist Robots <!-- bib:c8pub_c5robocasa365 --> | ICLR / 2026 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a05003fdb1e9562ab0c0a9719ea4de10-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2603.04356) |

<a id="chapter-7-5"></a>

### 7.5. Comparative Results and Evaluation Gaps

Within each benchmark, the survey examines how performance varies with task demands. Within individual studies, it asks how outcomes change when researchers vary the execution support or the way agents organize a task. The strength of each comparison depends on what else changes alongside the mechanism under study.

<a id="chapter-7-5-1"></a>

#### 7.5.1. Performance across Models and Tasks

Cross-domain execution, capability-specific profiles, and planning versus manipulation reveal variation hidden by aggregate scores. The manuscript draws on RobotWorld, a dated RoboDojo leaderboard snapshot, and Embodied Agent Arena, interpreting resource use and task completion within their respective protocols.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| RobotWorld: Benchmarking Multimodal Agents for Robot Use Across Diverse Tasks and Embodiments <!-- bib:c8robotworld --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2610.10409v1) |
| RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies <!-- bib:c8robodojo --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2607.04434v1) |
| An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond <!-- bib:zhang2026unexpectedrobotpolicyearly --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.24170) |
| Are Frontier VLM Agents Ready to Be Robot Generalists? An Empirical Study with the Embodied Agent Arena <!-- bib:c8eaa --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2610.00854v3) |

<a id="chapter-7-5-2"></a>

#### 7.5.2. Within-Study Configuration Comparisons

Within-study comparisons vary policy assistance, hierarchical control, supervision, or team organization. RoboTeam adds an example in which completion counts, elapsed time, and token use reveal different aspects of coordination.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Systematically Exploring the Capabilities of GPT-6 Astra as Embodied Policies <!-- bib:c8galbotastra --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.38537v1) |
| What Matters in Orchestrating Robot Policies: A Systematic Study of Hierarchical VLA Agents <!-- bib:hu2026orchestrating --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2606.10267) |
| RoboCerebra: A Large-scale Benchmark for Long-horizon Robotic Manipulation Evaluation <!-- bib:c8robocerebra --> | NeurIPS / 2025 | [Publication](https://proceedings.neurips.cc/paper_files/paper/2025/hash/aed3899aa23ae06868aeb2e2a856485d-Abstract-Datasets_and_Benchmarks_Track.html) |
| RoboTeam: Benchmarking Vision-Based Multi-Agent Control of Many Robot Arms in Real Time <!-- bib:fan2026roboteam --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2611.22138) |

<a id="chapter-7-5-3"></a>

#### 7.5.3. Synthesis and Limits of the Reported Evidence

Training, observation access, tools, and runtime budgets affect how scores can be compared. The reported results chiefly concern execution and organization in simulation. Sustained autonomy on hardware and retention across tasks require additional evidence.

<a id="chapter-8"></a>

## 8. Challenges and Future Directions

Three research directions concern how an agent changes its physical capabilities, chooses what to sense, and coordinates a robot team. Section 8.4 sets out how to evaluate the resulting decisions over repeated tasks.

[![Four panels illustrate hardware changes, sensing, multi-robot coordination and evaluation.](assets/figures/fig-09-future-directions.png)](assets/figures/fig-09-future-directions.png)

**Figure 9.** A shared cup-handling scenario illustrates the three research directions and how their effects might be evaluated over repeated tasks.

<a id="chapter-8-1"></a>

### 8.1. Agent-Directed Software–Hardware Co-Development

A slipping grasp could reflect a pose error, a control setting, or a physical limit. Diagnostic trials help the agent compare software changes, tool reconfiguration, and redesign while accounting for fabrication, integration, and the skills affected by a body change.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| RoboGrammar: Graph Grammar for Terrain-Optimized Robot Design <!-- bib:sec8zhao2020robogrammar --> | ACM Transactions on Graphics / 2020 | [Publication](https://doi.org/10.1145/3414685.3417831) |
| RoboMoRe: LLM-based Robot Co-design via Joint Optimization of Morphology and Reward <!-- bib:sec8fang2025robomore --> | arXiv preprint / 2025 | [arXiv](https://arxiv.org/abs/2506.00276) |
| When Search Becomes Memory: Accelerating Robot Design Discovery with Self-Evolving Skills <!-- bib:sec8wang2026autorobotist --> | EMNLP / 2026 | [Publication](https://aclanthology.org/2026.emnlp-main.368/) |

<a id="chapter-8-2"></a>

### 8.2. Multimodal Sensing and Understanding for Physical Action

Seeing a cup between the gripper fingers leaves its stability uncertain. Contact signals can help the robot decide whether to lift or adjust the grasp. The section also examines how an agent selects a sensing action, interprets the result, and receives it in time to act.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| Integrating Vision and Olfaction via Multi-Modal LLM for Robotic Odor Source Localization <!-- bib:hassan2024integrating --> | Sensors / 2024 | [Publication](https://doi.org/10.3390/s24247875) |
| Binding Touch to Everything: Learning Unified Multimodal Tactile Representations <!-- bib:sec8yang2024unitouch --> | CVPR / 2024 | [Publication](https://openaccess.thecvf.com/content/CVPR2024/html/Yang_Binding_Touch_to_Everything_Learning_Unified_Multimodal_Tactile_Representations_CVPR_2024_paper.html) |
| Beyond Sight: Finetuning Generalist Robot Policies with Heterogeneous Sensors via Language Grounding <!-- bib:sec8jones2025fuse --> | ICRA / 2025 | [arXiv](https://arxiv.org/abs/2501.04693) |
| Revisiting Active Perception <!-- bib:sec8bajcsy2016active --> | Autonomous Robots / 2018 | [Publication](https://doi.org/10.1007/s10514-017-9615-3) |
| T-WLA: Bridging Slow Vision and Fast Touch with a World-Language-Action Model <!-- bib:zhou2026twla --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2610.28814) |

<a id="chapter-8-3"></a>

### 8.3. Adaptive Multi-Agent and Multi-Robot Coordination

Software agents can share planning and supervision, while robots executing a joint plan must coordinate access to tools and workspace. At a handover, the receiving robot needs evidence that its partner has completed the preceding step. If a tool becomes unavailable or a robot loses a capability, the team must decide which assignments to revise.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| MALMM: Multi-Agent Large Language Models for Zero-Shot Robotic Manipulation <!-- bib:singh2024malmm --> | IROS / 2025 | [Publication](https://doi.org/10.1109/IROS60139.2025.11247340) · [arXiv](https://arxiv.org/abs/2411.17636) |
| SMART-LLM: Smart Multi-Agent Robot Task Planning using Large Language Models <!-- bib:kannan2024smartllm --> | IROS / 2024 | [Publication](https://doi.org/10.1109/IROS58592.2024.10802322) · [arXiv](https://arxiv.org/abs/2309.10062) |
| RoCo: Dialectic Multi-Robot Collaboration with Large Language Models <!-- bib:mandi2024roco --> | ICRA / 2024 | [Publication](https://doi.org/10.1109/ICRA57147.2024.10610855) · [arXiv](https://arxiv.org/abs/2307.04738) |
| EMOS: Embodiment-aware Heterogeneous Multi-robot Operating System with LLM Agents <!-- bib:chen2025emos --> | ICLR / 2025 | [Publication](https://proceedings.iclr.cc/paper_files/paper/2025/hash/8ec46cecdae5407662899c5f6698cd8b-Abstract-Conference.html) · [arXiv](https://arxiv.org/abs/2410.22662) |

<a id="chapter-8-4"></a>

### 8.4. Evaluating Sustained Autonomy and Capability Development

Repeated task sequences reveal who detects a failure, initiates recovery, and supplies a reset. Matched comparisons can then test which intervention helped, whether gains persist on later tasks, and whether a revised learning mechanism produces better subsequent updates.

| Paper / resource | Publication / year | Links |
| --- | --- | --- |
| LIBERO-RECOVER: Beyond Task Success Towards Failure Recovery in Robotic Manipulation Models <!-- bib:c7recover --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.05178v1) |
| RoboRecover: Benchmarking Robot Policy Recovery under Execution Deviations <!-- bib:c8roborecover --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2609.28952v1) |
| Hyperagents <!-- bib:c7hyperagents --> | arXiv preprint / 2026 | [arXiv](https://arxiv.org/abs/2603.19461v1) |

<a id="chapter-9"></a>

## 9. Conclusion

The survey assesses autonomy at the level of the complete robotic system. It distinguishes recovery during one task, gains retained across tasks, and improvements in how the system produces later updates. Each claim calls for different evidence about execution and external support.

## 🤗 Contributing

To suggest a paper, open an [issue](https://github.com/Agentic-Robotics/Agentic-Robotics/issues) with its official link, the subsection where it fits, and a sentence explaining its relevance. You can also submit a pull request using the existing table format. Corrections to entries, links and section assignments are welcome.

## 📁 Citation

If you use this survey in your work, please cite it using the following BibTeX entry.

```bibtex
@misc{hu2026agenticrobotics,
  title  = {{Agentic Robotics: A Functional Perspective}},
  author = {Hu, Shaoli and Zhou, Kaichen and Qi, Xuan and
            Zhao, Yuhong and Ma, Yue and Chen, Feng and
            Li, Yuelei and Liu, Zhuoyang and Qu, Ao and
            Ji, Mazeyu and Wu, Ruihai and Hu, Xiaomeng and
            Yang, Zhiqin and Li, Chenxin and Ho, Tsung-Yi and
            Fan, Zhiyong and Chen, Qifeng and Zhao, Jinhua and
            Luo, Wenhan and Wang, Mengyu and Schwager, Mac and
            Liang, Paul and Zhan, Fangneng},
  year   = {2026},
  eprint = {2611.39572},
  archivePrefix = {arXiv},
  url    = {https://arxiv.org/abs/2611.39572}
}
```

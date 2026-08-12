<div align="center">

# Awesome Tactile/Force-aware Robot Learning

<p align="center">
  Shilin Shan<sup>1,*,‡</sup>,
  Chuhao Zhou<sup>1,*</sup>,
  Ruize Wang<sup>1,*</sup>,
  Xinyan Chen<sup>1,*</sup>,
  Xiangyu Chen<sup>1,*</sup>,
  Xinyu Zhou<sup>1,*</sup>,<br>
  Boyu Ma<sup>1,*</sup>,
  Iris Yuxuan Hu<sup>1</sup>,
  Jingliang Li<sup>1</sup>,
  Celeste Yuxuan Hu<sup>1</sup>,
  Geng Li<sup>1</sup>,
  Guohao Chen<sup>1</sup>,
  Tianrui Zhu<sup>1</sup>,
  Zhe Li<sup>1</sup>,<br>
  Yanjie Ze<sup>2</sup>,
  Haoran Geng<sup>3</sup>,
  Zhiyang Dou<sup>4</sup>,
  Jianxin Bi<sup>5</sup>,
  Yuejiang Liu<sup>2</sup>,
  Jianshu Zhou<sup>5</sup>,
  Jiachen Li<sup>6</sup>,<br>
  Paul Liang<sup>4</sup>,
  Tatsuya Harada<sup>7</sup>,
  Robert Katzschmann<sup>8</sup>,
  Harold Soh<sup>5</sup>,
  Na Li<sup>9</sup>,
  Edward Johns<sup>10</sup>,<br>
  Danica Kragic<sup>11</sup>,
  Jan Peters<sup>12</sup>,
  Wojciech Matusik<sup>4</sup>,
  Masayoshi Tomizuka<sup>3</sup>,
  Jitendra Malik<sup>3</sup>,
  Jianfei Yang<sup>1,†</sup>
</p>

<p align="center">
  <sup>1</sup>Nanyang Technological University,
  <sup>2</sup>Stanford University,
  <sup>3</sup>University of California, Berkeley,<br>
  <sup>4</sup>Massachusetts Institute of Technology,
  <sup>5</sup>National University of Singapore,
  <sup>6</sup>Georgia Institute of Technology,<br>
  <sup>7</sup>The University of Tokyo,
  <sup>8</sup>ETH Zurich,
  <sup>9</sup>Harvard University,
  <sup>10</sup>Imperial College London,<br>
  <sup>11</sup>KTH Royal Institute of Technology,
  <sup>12</sup>Technical University of Darmstadt<br>
  <sup>*</sup>Equal Contribution,
  <sup>‡</sup>Project Lead,
  <sup>†</sup>Corresponding Author
</p>

</div>

This repository accompanies our survey **Learning Physical Interaction: A Survey of
Tactile- and Force-aware Robot Learning**. Papers are grouped by each method's **primary model structure** from the survey architecture table. Each paper appears once; multimodal and multi-phase attributes are summarized under the entry.

## Table of Contents

- [Papers by Primary Model Structure](#papers-by-primary-model-structure)
  - [Vision-Language-Action Models](#visionlanguageaction-models)
  - [Reinforcement Learning Policies](#reinforcement-learning-policies)
  - [Diffusion Policy Models](#diffusion-policy-models)
  - [Action Chunking Transformer Policies](#action-chunking-transformer-policies)
  - [Regression-based Policies](#regressionbased-policies)
  - [Mixed Architecture](#mixed-architecture)
  - [Other / Not Specified Architecture](#other-not-specified-architecture)

---

<a id="papers-by-primary-model-structure"></a>

## Papers by Primary Model Structure

<a id="visionlanguageaction-models"></a>

### Vision-Language-Action Models

- **TA-VLA: Elucidating the Design Space of Torque-aware Vision-Language-Action Models**

  `Modalities:` Language, Vision: Image, Force: Joint Torque, State: Joint Angle  
  `Fusion:` Attention Conditioning  
  `Observation Prediction:` Force  
  [![arXiv](https://img.shields.io/badge/arXiv-2509.07962-b31b1b.svg)](https://arxiv.org/abs/2509.07962)

- **(FuSe) Beyond Sight: Finetuning Generalist Robot Policies with Heterogeneous Sensors via Language Grounding**

  `Modalities:` Language, Vision: Image, Tactile: Visual-Tactile, State: Joint Angle, Other: Audio  
  `Representation Learning:` MCA  
  `Fusion:` Attention Conditioning  
  `Low-level Controller:` Position  
  [![arXiv](https://img.shields.io/badge/arXiv-2501.04693-b31b1b.svg)](https://arxiv.org/abs/2501.04693)

- **ForceVLA: Enhancing VLA Models with a Force-aware MoE for Contact-rich Manipulation**

  `Modalities:` Language, Vision: Image, Force: EEF Wrench, State: EEF Pose  
  `Fusion:` MoE  
  [![arXiv](https://img.shields.io/badge/arXiv-2505.22159-b31b1b.svg)](https://arxiv.org/abs/2505.22159) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://sites.google.com/view/forcevla2025)

- **ForceVLA2: Unleashing Hybrid Force-Position Control with Force Awareness for Contact-Rich Manipulation**

  `Modalities:` Language, Vision: Image, Force: EEF Wrench, State: EEF Pose, Joint Angle  
  `Fusion:` Attention Conditioning, MoE  
  `Low-level Controller:` Hybrid F/P  
  [![arXiv](https://img.shields.io/badge/arXiv-2603.15169-b31b1b.svg)](https://arxiv.org/abs/2603.15169) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://sites.google.com/view/force-vla2/home)

- **TACTILE-VLA: Unlocking Vision-Language-Action Model's Physical Knowledge for Tactile Generalization**

  `Modalities:` Language, Vision: Image, Tactile: Visual-Tactile, State: EEF Pose  
  `Fusion:` Attention Conditioning  
  `Low-level Controller:` Hybrid F/P  
  [![arXiv](https://img.shields.io/badge/arXiv-2507.09160-b31b1b.svg)](https://arxiv.org/abs/2507.09160)

- **TLA: Tactile-Language-Action Model for Contact-Rich Manipulation**

  `Modalities:` Language, Tactile: Visual-Tactile  
  `Fusion:` Attention Conditioning  
  [![arXiv](https://img.shields.io/badge/arXiv-2503.08548-b31b1b.svg)](https://arxiv.org/abs/2503.08548) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://sites.google.com/view/tactile-language-action/)

- **CRAFT: Adapting VLA Models to Contact-rich Manipulation via Force-aware Curriculum Fine-tuning**

  `Modalities:` Language, Vision: Image, Force: Joint Torque, State: Joint Angle  
  `Fusion:` Attention Conditioning  
  `Low-level Controller:` Impedance  
  [![arXiv](https://img.shields.io/badge/arXiv-2602.12532-b31b1b.svg)](https://arxiv.org/abs/2602.12532)

- **(TaF-VLA) Tactile-Force Alignment in Vision-Language-Action Models for Force-aware Manipulation**

  `Modalities:` Language, Vision: Image, Force: EEF Wrench, Tactile: Visual-Tactile, State: EEF Pose  
  `Representation Learning:` VQR  
  `Fusion:` Attention Conditioning  
  [![arXiv](https://img.shields.io/badge/arXiv-2601.20321-b31b1b.svg)](https://arxiv.org/abs/2601.20321)

- **OmniVTLA: Vision-Tactile-Language-Action Model with Semantic-Aligned Tactile Sensing**

  `Modalities:` Language, Vision: Image, Tactile: Tactile Matrix, Contact Points, State: EEF Pose  
  `Fusion:` Attention Conditioning  
  [![arXiv](https://img.shields.io/badge/arXiv-2508.08706-b31b1b.svg)](https://arxiv.org/abs/2508.08706)

- **VLA-Touch: Enhancing Vision-Language-Action Models with Dual-Level Tactile Feedback**

  `Modalities:` Language, Vision: Image, Tactile: Tactile-synthetic Force, Visual-Tactile, State: EEF Pose  
  `Fusion:` Attention Conditioning  
  `Action Refinement:` DP  
  `Low-level Controller:` Position & Impedance  
  [![arXiv](https://img.shields.io/badge/arXiv-2507.17294-b31b1b.svg)](https://arxiv.org/abs/2507.17294) [![GitHub](https://img.shields.io/badge/GitHub-code-181717.svg?logo=github)](https://github.com/jxbi1010/VLA-Touch)

- **VTLA: Vision-Tactile-Language-Action Model with Preference Learning for Insertion Manipulation**

  `Modalities:` Language, Vision: Image, Tactile: Visual-Tactile  
  `Fusion:` Attention Conditioning  
  [![arXiv](https://img.shields.io/badge/arXiv-2505.09577-b31b1b.svg)](https://arxiv.org/abs/2505.09577) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://sites.google.com/view/vtla)

- **TacVLA: Contact-Aware Tactile Fusion for Robust Vision-Language-Action Manipulation**

  `Modalities:` Language, Vision: Image, Tactile: Tactile Matrix, State: EEF Pose  
  `Fusion:` Attention Conditioning, Gated Filter  
  [![arXiv](https://img.shields.io/badge/arXiv-2603.12665-b31b1b.svg)](https://arxiv.org/abs/2603.12665) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://sites.google.com/view/tacvla)


<a id="reinforcement-learning-policies"></a>

### Reinforcement Learning Policies

- **FORGE: Force-Guided Exploration for Robust Contact-Rich Manipulation under Uncertainty**

  `Modalities:` Force: EEF Wrench, State: EEF Pose  
  `Fusion:` Attention Conditioning  
  `Low-level Controller:` Impedance  
  [![arXiv](https://img.shields.io/badge/arXiv-2408.04587-b31b1b.svg)](https://arxiv.org/abs/2408.04587) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://noseworm.github.io/forge/)

- **(M3L) The Power of the Senses: Generalizable Manipulation from Vision and Touch through Masked Multimodal Learning**

  `Modalities:` Vision: Image, Tactile: Visual-Tactile  
  `Representation Learning:` MAE  
  `Fusion:` Attention Conditioning  
  [![arXiv](https://img.shields.io/badge/arXiv-2311.00924-b31b1b.svg)](https://arxiv.org/abs/2311.00924)

- **(HIL-SERL) Precise and Dexterous Robotic Manipulation via Human-in-the-Loop Reinforcement Learning**

  `Modalities:` Vision: Image, Force: EEF Wrench, State: EEF Pose  
  `Fusion:` Attention Conditioning  
  `Low-level Controller:` Impedance  
  [![arXiv](https://img.shields.io/badge/arXiv-2410.21845-b31b1b.svg)](https://arxiv.org/abs/2410.21845) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://hil-serl.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-code-181717.svg?logo=github)](https://github.com/rail-berkeley/hil-serl)

- **(OGRL-VT) Sim-to-Real Contact-Rich Pivoting via Optimization-Guided RL with Vision and Touch**

  `Modalities:` Vision: Image, Force: EEF Wrench, State: EEF Pose, Object Pose  
  `Fusion:` Simple Concatenation  
  `Observation Prediction:` State  
  `Low-level Controller:` Impedance  

- **VTAO-BiManip: Masked Visual-Tactile-Action Pre-training with Object Understanding for Bimanual Dexterous Manipulation**

  `Modalities:` Vision: Image, Tactile: Contact Points, State: Object Pose  
  `Representation Learning:` MAE  
  `Fusion:` Attention Conditioning  
  `Low-level Controller:` Position  
  [![arXiv](https://img.shields.io/badge/arXiv-2501.03606-b31b1b.svg)](https://arxiv.org/abs/2501.03606)


<a id="diffusion-policy-models"></a>

### Diffusion Policy Models

- **(UPPFC) Learning a Unified Policy for Position and Force Control in Legged Loco-Manipulation**

  `Modalities:` Vision: Image, Force: EEF Wrench, State: Joint Angle  
  `Fusion:` FiLM, Attention Conditioning  
  `Action Refinement:` RL  
  `Observation Prediction:` Force  
  `Low-level Controller:` Position  
  [![arXiv](https://img.shields.io/badge/arXiv-2505.20829-b31b1b.svg)](https://arxiv.org/abs/2505.20829)

- **(ACP) Adaptive Compliance Policy: Learning Approximate Compliance for Diffusion Guided Control**

  `Modalities:` Vision: Image, Force: EEF Wrench, State: EEF Pose  
  `Fusion:` FiLM, Attention Conditioning  
  `Low-level Controller:` Admittance  
  [![arXiv](https://img.shields.io/badge/arXiv-2410.09309-b31b1b.svg)](https://arxiv.org/abs/2410.09309) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://adaptive-compliance.github.io/)

- **(AdmitDiff) Admittance Visuomotor Policy Learning for General-Purpose Contact-Rich Manipulations**

  `Modalities:` Vision: Image, Force: EEF Wrench, State: EEF Pose, Joint Angle  
  `Fusion:` FiLM, Attention Conditioning  
  `Low-level Controller:` Admittance  
  [![arXiv](https://img.shields.io/badge/arXiv-2409.14440-b31b1b.svg)](https://arxiv.org/abs/2409.14440) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://ryanjiao.github.io/AdmitDiffPolicy/)

- **DexForce: Extracting Force-informed Actions from Kinesthetic Demonstrations for Dexterous Manipulation**

  `Modalities:` Vision: Image, Force: EEF Wrench, State: EEF Pose  
  `Fusion:` FiLM, Attention Conditioning  
  `Low-level Controller:` Impedance  
  [![arXiv](https://img.shields.io/badge/arXiv-2501.10356-b31b1b.svg)](https://arxiv.org/abs/2501.10356)

- **FoAR: Force-Aware Reactive Policy for Contact-Rich Robotic Manipulation**

  `Modalities:` Vision: Image, Depth, Point Cloud, Force: EEF Wrench, State: EEF Pose  
  `Fusion:` FiLM, Attention Conditioning, Gated Filter  
  `Action Refinement:` Algo-Based  
  `Low-level Controller:` Position  
  [![arXiv](https://img.shields.io/badge/arXiv-2411.15753-b31b1b.svg)](https://arxiv.org/abs/2411.15753) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://tonyfang.net/FoAR/)

- **ForceMimic: Force-Centric Imitation Learning with Force-Motion Capture System for Contact-Rich Manipulation**

  `Modalities:` Vision: Image, Depth, Point Cloud, Force: EEF Wrench, State: Object Pose  
  `Fusion:` FiLM, Attention Conditioning  
  `Low-level Controller:` Position & Hybrid F/P  
  [![arXiv](https://img.shields.io/badge/arXiv-2410.07554-b31b1b.svg)](https://arxiv.org/abs/2410.07554) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://forcemimic.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-code-181717.svg?logo=github)](https://github.com/ForceMimic/hybridil)

- **(DIPCOM) Learning Diffusion Policies from Demonstrations for Compliant Contact-Rich Manipulation**

  `Modalities:` Vision: Image, Force: EEF Wrench, State: EEF Pose  
  `Fusion:` Attention Conditioning  
  `Low-level Controller:` FDCC  
  [![arXiv](https://img.shields.io/badge/arXiv-2410.19235-b31b1b.svg)](https://arxiv.org/abs/2410.19235)

- **(HATO) Learning Visuotactile Skills with Two Multifingered Hands**

  `Modalities:` Vision: Image, Depth, Tactile: Contact Points, State: EEF Pose  
  `Fusion:` FiLM, Attention Conditioning  
  `Low-level Controller:` Position  
  [![arXiv](https://img.shields.io/badge/arXiv-2404.16823-b31b1b.svg)](https://arxiv.org/abs/2404.16823) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://toruowo.github.io/hato/) [![GitHub](https://img.shields.io/badge/GitHub-code-181717.svg?logo=github)](https://github.com/toruowo/hato)

- **(RDP) Reactive Diffusion Policy: Slow-Fast Visual-Tactile Policy Learning for Contact-Rich Manipulation**

  `Modalities:` Vision: Image, Force: EEF Wrench, Joint Torque, Tactile: Visual-Tactile, State: EEF Pose  
  `Fusion:` FiLM, Attention Conditioning  
  `Action Refinement:` ACT  
  [![arXiv](https://img.shields.io/badge/arXiv-2503.02881-b31b1b.svg)](https://arxiv.org/abs/2503.02881) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://reactive-diffusion-policy.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-code-181717.svg?logo=github)](https://github.com/xiaoxiaoxh/reactive_diffusion_policy)

- **(DWF) Robotic Compliant Object Prying Using Diffusion Policy Guided by Vision and Force Observations**

  `Modalities:` Vision: Image, Force: Joint Torque, State: EEF Pose  
  `Fusion:` FiLM, Attention Conditioning  
  [![arXiv](https://img.shields.io/badge/arXiv-2503.03998-b31b1b.svg)](https://arxiv.org/abs/2503.03998) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://rros-lab.github.io/diffusion-with-force.github.io/)

- **TacDiffusion: Force-Domain Diffusion Policy for Precise Tactile Manipulation**

  `Modalities:` Force: EEF Wrench, Joint Torque, State: EEF Pose, Joint Angle  
  `Fusion:` Attention Conditioning  
  `Action Refinement:` Model-Based  
  `Low-level Controller:` Impedance  
  [![arXiv](https://img.shields.io/badge/arXiv-2409.11047-b31b1b.svg)](https://arxiv.org/abs/2409.11047)

- **(FARM) Tactile-Conditioned Diffusion Policy for Force-Aware Robotic Manipulation**

  `Modalities:` Vision: Image, Tactile: Visual-Tactile, State: EEF Pose  
  `Fusion:` FiLM, Attention Conditioning  
  `Low-level Controller:` Impedance  
  [![arXiv](https://img.shields.io/badge/arXiv-2510.13324-b31b1b.svg)](https://arxiv.org/abs/2510.13324) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://tactile-farm.github.io/)

- **3D-ViTac: Learning Fine-Grained Manipulation with Visuo-Tactile Sensing**

  `Modalities:` Vision: Point Cloud, Tactile: Visual-Tactile, State: Joint Angle  
  `Fusion:` FiLM, Attention Conditioning  
  [![arXiv](https://img.shields.io/badge/arXiv-2410.24091-b31b1b.svg)](https://arxiv.org/abs/2410.24091) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://binghao-huang.github.io/3D-ViTac/)

- **UniT: Data Efficient Tactile Representation with Generalization to Unseen Objects**

  `Modalities:` Vision: Image, Tactile: Visual-Tactile, State: Joint Angle  
  `Representation Learning:` VQR  
  `Fusion:` FiLM, Attention Conditioning  
  `Low-level Controller:` Position  


  [![arXiv](https://img.shields.io/badge/arXiv-2408.06481-b31b1b.svg)](https://arxiv.org/abs/2408.06481) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://zhengtongxu.github.io/unit-website/) [![GitHub](https://img.shields.io/badge/GitHub-code-181717.svg?logo=github)](https://github.com/ZhengtongXu/UniT)

- **ManipForce: Force-Guided Policy Learning with Frequency-Aware Representation for Contact-Rich Manipulation**

  `Modalities:` Vision: Image, Force: EEF Wrench  
  `Fusion:` Attention Conditioning  
  [![arXiv](https://img.shields.io/badge/arXiv-2509.19047-b31b1b.svg)](https://arxiv.org/abs/2509.19047)

- **Force Policy: Learning Hybrid Force-Position Control Policy under Interaction Frame for Contact-Rich Manipulation**

  `Modalities:` Vision: Image, Depth, Force: EEF Wrench, State: EEF Pose  
  `Fusion:` FiLM, Gated Filter  
  `Action Refinement:` DP  
  `Low-level Controller:` Hybrid F/P  
  [![arXiv](https://img.shields.io/badge/arXiv-2602.22088-b31b1b.svg)](https://arxiv.org/abs/2602.22088) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://force-policy.github.io/)

- **KineDex: Learning Tactile-Informed Visuomotor Policies via Kinesthetic Teaching for Dexterous Manipulation**

  `Modalities:` Vision: Image, Tactile: Tactile-synthetic Force, Tactile Matrix, State: EEF Pose, Joint Angle  
  `Fusion:` Attention Conditioning  
  `Action Refinement:` Model-Based  
  [![arXiv](https://img.shields.io/badge/arXiv-2505.01974-b31b1b.svg)](https://arxiv.org/abs/2505.01974)

- **OmniVTA: Visuo-Tactile World Modeling for Contact-Rich Robotic Manipulation**

  `Modalities:` Vision: Image, Tactile: Visual-Tactile, State: EEF Pose  
  `Fusion:` FiLM, Attention Conditioning, Gated Filter  
  `Action Refinement:` Regression  
  [![arXiv](https://img.shields.io/badge/arXiv-2603.19201-b31b1b.svg)](https://arxiv.org/abs/2603.19201) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://mrsecant.github.io/OmniVTA)

- **(3DTacDex) Canonical Representation and Force-Based Pretraining of 3D Tactile for Dexterous Visuo-Tactile Policy Learning**

  `Modalities:` Vision: Image, Tactile: Tactile-synthetic Force, Contact Points, State: EEF Pose, Joint Angle  
  `Representation Learning:` MAE  
  `Fusion:` Attention Conditioning  
  `Low-level Controller:` Position  
  [![arXiv](https://img.shields.io/badge/arXiv-2409.17549-b31b1b.svg)](https://arxiv.org/abs/2409.17549) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://3dtacdex.github.io)

- **TouchGuide: Inference-Time Steering of Visuomotor Policies via Touch Guidance**

  `Modalities:` Language, Vision: Image, Force: EEF Wrench, Tactile: Tactile Matrix, State: EEF Pose  
  `Fusion:` Diffusion Step  
  [![arXiv](https://img.shields.io/badge/arXiv-2601.20239-b31b1b.svg)](https://arxiv.org/abs/2601.20239)


<a id="action-chunking-transformer-policies"></a>

### Action Chunking Transformer Policies

- **(Comp-ACT) Learning Variable Compliance Control from a Few Demonstrations for Bimanual Robot with Haptic Feedback Teleoperation System**

  `Modalities:` Vision: Image, Force: EEF Wrench, State: EEF Pose  
  `Fusion:` Attention Conditioning  
  `Low-level Controller:` FDCC  
  [![arXiv](https://img.shields.io/badge/arXiv-2406.14990-b31b1b.svg)](https://arxiv.org/abs/2406.14990) [![GitHub](https://img.shields.io/badge/GitHub-code-181717.svg?logo=github)](https://github.com/omron-sinicx/CompACT)

- **Bi-ACT: Bilateral Control-Based Imitation Learning via Action Chunking with Transformer**

  `Modalities:` Vision: Image, Force: Joint Torque, State: Joint Angle  
  `Fusion:` Attention Conditioning  
  `Low-level Controller:` Bilateral  
  [![arXiv](https://img.shields.io/badge/arXiv-2401.17698-b31b1b.svg)](https://arxiv.org/abs/2401.17698)

- **ViTacFormer: Learning Cross-Modal Representation for Visuo-Tactile Dexterous Manipulation**

  `Modalities:` Vision: Image, Tactile: Visual-Tactile, State: Joint Angle  
  `Fusion:` Attention Conditioning  
  `Observation Prediction:` Tactile  
  [![arXiv](https://img.shields.io/badge/arXiv-2506.15953-b31b1b.svg)](https://arxiv.org/abs/2506.15953)

- **FILIC: Dual-Loop Force-Guided Imitation Learning with Impedance Torque Control for Contact-Rich Manipulation Tasks**

  `Modalities:` Vision: Image, Force: Joint Torque, State: Joint Angle  
  `Fusion:` Attention Conditioning  
  `Observation Prediction:` Force  
  `Low-level Controller:` Impedance  
  [![arXiv](https://img.shields.io/badge/arXiv-2509.17053-b31b1b.svg)](https://arxiv.org/abs/2509.17053) [![GitHub](https://img.shields.io/badge/GitHub-code-181717.svg?logo=github)](https://github.com/TATP-233/FILIC)

- **(ViTaL) Touch Begins Where Vision Ends: Generalizable Policies for Contact-Rich Manipulation**

  `Modalities:` Language, Vision: Image, Tactile: Tactile Matrix  
  `Fusion:` Attention Conditioning  
  `Action Refinement:` RL  
  [![arXiv](https://img.shields.io/badge/arXiv-2506.13762-b31b1b.svg)](https://arxiv.org/abs/2506.13762) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://vitalprecise.github.io)

- **TACT: Humanoid Whole-Body Contact Manipulation through Deep Imitation Learning with Tactile Modality**

  `Modalities:` Vision: Image, Force: EEF Wrench, Tactile: Contact Points, State: EEF Pose, Joint Angle  
  `Fusion:` Attention Conditioning  
  `Action Refinement:` Model-Based  
  `Low-level Controller:` Position  
  [![arXiv](https://img.shields.io/badge/arXiv-2506.15146-b31b1b.svg)](https://arxiv.org/abs/2506.15146)

- **FACTR: Force-Attending Curriculum Training for Contact-Rich Policy Learning**

  `Modalities:` Vision: Image, Force: Joint Torque, State: Joint Angle  
  `Fusion:` Attention Conditioning  
  [![arXiv](https://img.shields.io/badge/arXiv-2502.17432-b31b1b.svg)](https://arxiv.org/abs/2502.17432) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://jasonjzliu.com/factr/)

- **EquiContact: A Hierarchical SE(3) Vision-to-Force Equivariant Policy for Spatially Generalizable Contact-Rich Tasks**

  `Modalities:` Language, Vision: Image, Force: EEF Wrench, State: EEF Pose  
  `Fusion:` FiLM  
  `Low-level Controller:` Admittance  
  [![arXiv](https://img.shields.io/badge/arXiv-2507.10961-b31b1b.svg)](https://arxiv.org/abs/2507.10961) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://sites.google.com/berkeley.edu/equicontact)

- **ReTac-ACT: A State-Gated Vision-Tactile Fusion Transformer for Precision Assembly**

  `Modalities:` Vision: Image, Tactile: Visual-Tactile, State: EEF Pose, Joint Angle  
  `Representation Learning:` MCA+AR  
  `Fusion:` Attention Conditioning, Gated Filter  
  [![arXiv](https://img.shields.io/badge/arXiv-2603.09565-b31b1b.svg)](https://arxiv.org/abs/2603.09565)


<a id="regressionbased-policies"></a>

### Regression-based Policies

- **(MFMIL) Multimodal and Force-Matched Imitation Learning with a See-Through Visuotactile Sensor**

  `Modalities:` Vision: Image, Tactile: Visual-Tactile, State: EEF Pose  
  `Fusion:` Simple Concatenation  
  `Low-level Controller:` Impedance  
  [![arXiv](https://img.shields.io/badge/arXiv-2311.01248-b31b1b.svg)](https://arxiv.org/abs/2311.01248) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://papers.starslab.ca/sts-il/)

- **ForceSight: Text-Guided Mobile Manipulation with Visual-Force Goals**

  `Modalities:` Language, Vision: Image, Depth, Force: EEF Wrench, State: EEF Pose  
  `Fusion:` Attention Conditioning  
  `Action Refinement:` Model-Based  
  [![arXiv](https://img.shields.io/badge/arXiv-2309.12312-b31b1b.svg)](https://arxiv.org/abs/2309.12312) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://force-sight.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-code-181717.svg?logo=github)](https://github.com/force-sight/forcesight)


<a id="mixed-architecture"></a>

### Mixed Architecture

- **(MoDE-VLA) Towards Human-Like Manipulation through RL-Augmented Teleoperation and Mixture-of-Dexterous-Experts VLA**

  `Primary Model Structures:` VLA and RL  
  `Modalities:` Language, Vision: Image, Force: EEF Wrench, Joint Torque, Tactile: Contact Points, State: Joint Angle  
  `Fusion:` Attention Conditioning, MoE  
  `Observation Prediction:` State  
  `Low-level Controller:` Position  
  [![arXiv](https://img.shields.io/badge/arXiv-2603.08122-b31b1b.svg)](https://arxiv.org/abs/2603.08122)

- **ViTaS: Visual Tactile Soft Fusion Contrastive Learning for Visuomotor Learning**

  `Primary Model Structures:` RL and DP  
  `Modalities:` Language, Tactile: Visual-Tactile  
  `Representation Learning:` MCA+AR  
  `Fusion:` Attention Conditioning  
  [![arXiv](https://img.shields.io/badge/arXiv-2602.11643-b31b1b.svg)](https://arxiv.org/abs/2602.11643) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://skyrainwind.github.io/ViTaS/index.html)

- **ARCH: Hierarchical Hybrid Learning for Long-Horizon Contact-Rich Robotic Assembly**

  `Primary Model Structures:` RL and MP  
  `Modalities:` Vision: Image, Force: EEF Wrench, State: EEF Pose, Object Pose  
  `Fusion:` FiLM, Attention Conditioning  
  [![arXiv](https://img.shields.io/badge/arXiv-2409.16451-b31b1b.svg)](https://arxiv.org/abs/2409.16451) [![Website](https://img.shields.io/badge/Website-page-0A66C2.svg)](https://long-horizon-assembly.github.io)

- **(VT-HMD) Visual-Tactile Pretraining and Online Multitask Learning for Humanlike Manipulation Dexterity**

  `Primary Model Structures:` RL and Regression  
  `Modalities:` Language, Vision: Image, Tactile: Contact Points, State: Joint Angle, Other: Task Indicator  
  `Representation Learning:` MAE  
  `Fusion:` Attention Conditioning  
  `Low-level Controller:` Position  



  [![Paper](https://img.shields.io/badge/Paper-Science%20Robotics-4B5D67.svg)](https://www.science.org/doi/10.1126/scirobotics.ady2869)

<a id="other-not-specified-architecture"></a>

### Other / Not Specified Architecture

- **(FCLM) Learning Force Control for Legged Manipulation**

  `Primary Model Structure:` Not specified  
  `Modalities:` State: Joint Angle  
  `Fusion:` Attention Conditioning  
  `Action Refinement:` RL  
  `Observation Prediction:` Force, State  
  `Low-level Controller:` Position  
  [![arXiv](https://img.shields.io/badge/arXiv-2405.01402-b31b1b.svg)](https://arxiv.org/abs/2405.01402)

## Citations

If you find this repository useful, please consider citing the **original papers** listed above and/or citing this collection:

```bibtex
@misc{shan2026learningphysicalinteraction,
  title         = {Learning Physical Interaction: A Survey of Tactile- and Force-aware Robot Learning},
  author        = {Shilin Shan and Chuhao Zhou and Ruize Wang and Xinyan Chen and Xiangyu Chen and Xinyu Zhou and Boyu Ma and Iris Yuxuan Hu and Jingliang Li and Celeste Yuxuan Hu and Geng Li and Guohao Chen and Tianrui Zhu and Zhe Li and Yanjie Ze and Haoran Geng and Zhiyang Dou and Jianxin Bi and Yuejiang Liu and Jianshu Zhou and Jiachen Li and Paul Liang and Tatsuya Harada and Robert Katzschmann and Harold Soh and Na Li and Edward Johns and Danica Kragic and Jan Peters and Wojciech Matusik and Masayoshi Tomizuka and Jitendra Malik and Jianfei Yang},
  year          = {2026},
  eprint        = {2608.07558},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO},
  url           = {https://arxiv.org/abs/2608.07558}
}
```



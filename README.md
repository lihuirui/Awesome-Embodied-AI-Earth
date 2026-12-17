# Awesome Embodied AI for Earth / 具身智能 × 地球·水文

> Curated **Embodied AI** papers, code, simulators & benchmarks — with **extra focus on Earth / hydrology applications** (underwater & marine robots, construction & infrastructure robots, disaster prevention & response, environmental / hydrological monitoring).

> 收录具身智能（Embodied AI）代表性工作，并**着重**地球科学 / 水文相关应用：水下与海洋机器人、建筑与基础设施机器人、灾害防治与应急、环境与水文监测。

**Last updated:** 2026-12-17 (Asia/Shanghai)

**Rules:** only verified links (arXiv / GitHub / publisher). Do **not** invent titles, IDs, or stars. Seed list in [`data/papers.json`](data/papers.json).

## Table of Contents

- [Surveys / 综述](#surveys--综述)
- [Foundation Embodied AI / 具身智能基础](#foundation-embodied-ai--具身智能基础)
- [Simulators & Benchmarks / 仿真与基准](#simulators--benchmarks--仿真与基准)
- [Earth & Hydrology Applications / 地球与水文科学应用](#earth--hydrology-applications--地球与水文科学应用)
  - [Underwater & Marine / 水下与海洋](#underwater--marine--水下与海洋)
  - [Construction & Infrastructure / 建筑与基础设施](#construction--infrastructure--建筑与基础设施)
  - [Disaster Prevention & Response / 灾害防治与应急](#disaster-prevention--response--灾害防治与应急)
  - [Environmental & Hydrological Monitoring / 环境与水文监测](#environmental--hydrological-monitoring--环境与水文监测)
- [Datasets / 数据集](#datasets--数据集)
- [Toolkits & Resources / 工具与资源](#toolkits--resources--工具与资源)
- [Related Awesome Lists / 相关列表](#related-awesome-lists--相关列表)
- [Maintenance](#maintenance)

---

## Surveys / 综述

- **A Survey on Vision-Language-Action Models for Embodied AI** — Yueen Ma et al. (2024) [[arXiv](https://arxiv.org/abs/2405.14093)] [[Code](https://github.com/yueen-ma/Awesome-VLA)] *(TNNLS 2025)* — _First dedicated VLA survey + taxonomy._
- **Vision-Language-Action Models for Robotics: A Review Towards Real-World Applications** — Kento Kawaharazuka et al. (2025) [[arXiv](https://arxiv.org/abs/2510.07077)] *(IEEE Access)* — _Full-stack VLA review toward deployment._
- **Aligning Cyber Space with Physical World: A Comprehensive Survey on Embodied AI** — Yang Liu et al. (2024) [[arXiv](https://arxiv.org/abs/2407.06886)] — _Broad embodied AI survey (robots, sims, agents)._
- **Toward General-Purpose Robots via Foundation Models: A Survey and Beyond** — Yafei Hu et al. (2023) [[arXiv](https://arxiv.org/abs/2312.08782)] — _Foundation-model path to generalist robots._
- **Deep Learning for Visual Navigation of Underwater Robots** (2023) [[arXiv](https://arxiv.org/abs/2310.19495)] — _Underwater visual nav: perception, datasets, IL/RL._
- **Sonar-based Deep Learning in Underwater Robotics: Overview, Robustness and Challenges** (2024) [[arXiv](https://arxiv.org/abs/2412.11840)] — _Sonar DL perception/SLAM + robustness gaps._
- **A Survey on Unmanned Surface Vehicles for Disaster Robotics: Main Challenges and Directions** — Jorge et al. (2019) [[MDPI Sensors](https://www.mdpi.com/1424-8220/19/3/702)] — _USVs for disaster robotics (flood/landslide-related sensing)._
- **State-of-the-Art Underwater Vehicles and Technologies Enabling Smart Ocean: Survey and Classifications** — Jiajie Xu et al. (2024) [[arXiv](https://arxiv.org/abs/2412.18667)] — _Survey and taxonomy of ROVs/AUVs/HUVs/USVs and smart-ocean enabling technologies._
- **Human-Machine Interfaces for Subsea Telerobotics: From Soda-straw to Natural Language Interactions** — Adnan Abdullah et al. (2024) [[arXiv](https://arxiv.org/abs/2412.01753)] — _Review of subsea telerobotics HMIs from narrow first-person consoles to gesture, VR, and natural-language interfaces._
- **World Models for Ocean Engineering: A Critical Review of Maritime Autonomy, Adaptive Latent Prediction, Digital Twins, and Biodiversity Monitoring** — Basma Dokkara et al. (2026) [[arXiv](https://arxiv.org/abs/2611.28978)] — _Critical review of world models for ocean engineering: maritime autonomy, latent prediction, digital twins and biodiversity monitoring._

## Foundation Embodied AI / 具身智能基础

### Vision-Language-Action (VLA) & generalist policies

- **RT-1: Robotics Transformer for Real-World Control at Scale** — Anthony Brohan et al. (2022) [[arXiv](https://arxiv.org/abs/2212.06817)] — _Early large-scale real-robot transformer policy._
- **RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control** — Brianna Zitkovich et al. (2023) [[arXiv](https://arxiv.org/abs/2307.15818)] — _VLM backbone → robot actions._
- **Open X-Embodiment: Robotic Learning Datasets and RT-X Models** — Abby O'Neill et al. (2023) [[arXiv](https://arxiv.org/abs/2310.08864)] [[Project](https://robotics-transformer-x.github.io/)] — _Cross-embodiment dataset + RT-X._
- **OpenVLA: An Open-Source Vision-Language-Action Model** — Moo Jin Kim et al. (2024) [[arXiv](https://arxiv.org/abs/2406.09246)] [[Code](https://github.com/openvla/openvla)] — _Open 7B-class VLA on OXE._
- **Octo: An Open-Source Generalist Robot Policy** — Octo Model Team et al. (2024) [[arXiv](https://arxiv.org/abs/2405.12213)] [[Code](https://github.com/octo-models/octo)] — _Transformer generalist from mixed robot data._
- **π₀: A Vision-Language-Action Flow Model for General Robot Control** — Physical Intelligence et al. (2024) [[arXiv](https://arxiv.org/abs/2410.24164)] [[Code](https://github.com/Physical-Intelligence/openpi)] — _Flow-matching VLA (openpi)._
- **π₀.₅: a Vision-Language-Action Model with Open-World Generalization** — Physical Intelligence et al. (2025) [[arXiv](https://arxiv.org/abs/2504.16054)] [[Code](https://github.com/Physical-Intelligence/openpi)] — _Open-world generalization follow-up._
- **GR-2: A Generative Video-Language-Action Model with Web-Scale Knowledge for Robot Manipulation** — Chi-Lam Cheang et al. (2024) [[arXiv](https://arxiv.org/abs/2410.06158)] — _Video-language-action generative policy._

### LLM agents / reward / humanoids

- **Do As I Can, Not As I Say: Grounding Language in Robotic Affordances (SayCan)** — Michael Ahn et al. (2022) [[arXiv](https://arxiv.org/abs/2204.01691)] — _LLM planning grounded in affordances._
- **Eureka: Human-Level Reward Design via Coding Large Language Models** — Yecheng Jason Ma et al. (2023) [[arXiv](https://arxiv.org/abs/2310.12931)] — _LLM-written reward functions for robot learning._
- **Humanoid Locomotion as Next Token Prediction** — Ilija Radosavovic et al. (2024) [[arXiv](https://arxiv.org/abs/2402.19469)] — _Humanoid control as sequence modeling._

## Simulators & Benchmarks / 仿真与基准

- **Habitat: A Platform for Embodied AI Research** — Manolis Savva et al. (2019) [[arXiv](https://arxiv.org/abs/1904.01201)] [[Code](https://github.com/facebookresearch/habitat-sim)] — _High-performance indoor embodied sim._
- **Isaac Lab** — [[GitHub](https://github.com/isaac-sim/IsaacLab)] — _Unified robot learning with multi-physics/renderer support._
- **ManiSkill** — [[GitHub](https://github.com/mani-skill/ManiSkill)] — _GPU-parallel manipulation simulator & benchmark._
- **robosuite** — [[GitHub](https://github.com/ARISE-Initiative/robosuite)] — _Modular robot learning simulation framework._
- **MuJoCo** — [[GitHub](https://github.com/google-deepmind/mujoco)] — _General-purpose contact physics engine._
- **AirSim** — [[GitHub](https://github.com/microsoft/AirSim)] — _UE/Unity sim for autonomous vehicles (incl. aerial)._
- **UUV Simulator** — [[GitHub](https://github.com/uuvsimulator/uuv_simulator)] — _Gazebo/ROS packages for underwater robotics simulation._
- **Project DAVE** — [[GitHub](https://github.com/Field-Robotics-Lab/dave)] — _Underwater vehicle simulation stack (Field Robotics Lab)._
- **Virtual RobotX (VRX)** — [[GitHub](https://github.com/osrf/vrx)] — _Surface vessel autonomy competition / sim resources._
- **RoboCup Rescue Simulator** — [[GitHub](https://github.com/roborescue/rcrs-server)] — _Disaster-response multi-agent simulation._
- **AquaWorld: Structure-Consistent Underwater World Generation for Robot Simulation** — Bin Peng et al. (2026) [[arXiv](https://arxiv.org/abs/2609.22670)] — _Language-conditioned underwater world generation that keeps terrain, assets, tasks, and currents consistent for robot sim._
- **Swim2Real: Vision-Language Models for Simulator Calibration of a Soft Robotic Fish** — Kevin Qiu et al. (2026) [[arXiv](https://arxiv.org/abs/2603.20827)] [[Code](https://github.com/kevinxqiu/swim2real)] [[Project](https://swim2real.github.io)] [[DOI](https://doi.org/10.1109/LRA.2026.3752343)] *(IEEE RA-L 2026)* — _Uses a VLM to calibrate a soft-aquatic-robot simulator from limited pool recordings._
- **SPARC: RoboCup Standard Platform for Autonomous Rescue Competition with Initial Datasets, Software, and Simulation Environments** — Yuezhong Wang et al. (2026) [[arXiv](https://arxiv.org/abs/2611.15443)] *(IEEE SSRR 2026)* — _RoboCup Rescue standard platform (Unitree A2-W) with initial datasets, software, and simulation for autonomous rescue / embodied AI._
- **ASTRA: ASV Simulator for Transferable Realistic Autonomy** — Tsimafei Lazouski et al. (2026) [[arXiv](https://arxiv.org/abs/2611.21789)] [[Code](https://github.com/UMich-CURLY/ASTRA)] — _Open-source Isaac Sim + ROS 2 ASV simulator with Fossen-style dynamics, waves, and a BlueBoat sensor stack for sim-to-real marine autonomy._
- **OceanSim: A GPU-Accelerated Underwater Robot Perception Simulation Framework** — Jingyu Song et al. (2025) [[arXiv](https://arxiv.org/abs/2503.01074)] [[Code](https://github.com/umfieldrobotics/OceanSim)] *(IROS 2025)* — _GPU-accelerated underwater robot perception simulator._

## Earth & Hydrology Applications / 地球与水文科学应用

> This section is the **priority growth area** of the list. Contributions especially welcome.

### Underwater & Marine / 水下与海洋

- **Deep Learning for Visual Navigation of Underwater Robots** (2023) [[arXiv](https://arxiv.org/abs/2310.19495)] — _Survey of DL visual navigation for AUVs._
- **Sonar-based Deep Learning in Underwater Robotics** (2024) [[arXiv](https://arxiv.org/abs/2412.11840)] — _Sonar DL tasks, datasets, simulators, robustness._
- **BlueOS** — [[GitHub](https://github.com/bluerobotics/BlueOS)] — _Open platform for ROV / USV / robotic system ops (Blue Robotics)._
- **UUV Simulator** — [[GitHub](https://github.com/uuvsimulator/uuv_simulator)] — _Classic Gazebo underwater robot simulation._
- **BRUCE (BlueRov Underwater SLAM and Exploration)** — [[GitHub](https://github.com/jinkunw/bruce)] — _BlueROV SLAM / exploration codebase._
- **Embodied at Sea: Imitation Learning for Multi-Task Underwater Manipulation** — Greta Perez-Haiek et al. (2026) [[arXiv](https://arxiv.org/abs/2610.38199)] [[Project](https://lair-research-nyu.github.io/Embodied-at-Sea/)] — _Field underwater manipulation via imitation/VLA (DynamicVLA); 1616 episodes and on-hardware pool rollouts._
- **AquaWAM: A Dynamics-aware World Action Model for Underwater Embodied Agents** — Cunhao Zhu et al. (2026) [[arXiv](https://arxiv.org/abs/2609.33299)] — _World-action model that accounts for underwater passive dynamics (inertia, buoyancy, drag, drift)._
- **AquaBEV-Nav: Learned BEV Occupancy for Underwater Navigation and Exploration** — Trung Tien Dong et al. (2026) [[arXiv](https://arxiv.org/abs/2609.32156)] — _Learned bird's-eye-view occupancy for underwater navigation and exploration._
- **CoralPlan: Observation Skill Selection and Execution for Underwater Robotic Inspection** — Yuer Gao et al. (2026) [[arXiv](https://arxiv.org/abs/2609.31211)] — _Selects and executes observation skills for underwater robotic inspection._

- **Reliability-Adaptive Multimodal Relative Pose Tracking for Underwater Leader-Follower Robots** — Mingyang Yang et al. (2026) [[arXiv](https://arxiv.org/abs/2611.11940)] — _Reliability-adaptive visual–acoustic–hydrodynamic pose tracking for underwater leader-follower formation._
- **FATHOM: World-Model-Guided Diffusion Action-Trajectory Selection for Sparse-Marker AUV Tracking** — Xiaorui Wang et al. (2026) [[arXiv](https://arxiv.org/abs/2611.08898)] — _World-model-guided diffusion for cooperative AUV tracking from sparse active-light markers._
- **Gaussian Process-Augmented Model Predictive Contouring Control for 6-DoF Trajectory Tracking with a Holonomic AUV** — David Dörner et al. (2026) [[arXiv](https://arxiv.org/abs/2611.14373)] — _6-DoF MPCC with a Gaussian-process residual for holonomic AUV close-range inspection tracking._
- **Cognitive and Behavioural Effects of Haptic Feedback for ROV Teleoperation in Hazardous Environments** — Joshua Brown et al. (2026) [[arXiv](https://arxiv.org/abs/2611.06689)] *(IEEE Telepresence 2026)* — _In-water study of haptic feedback for ROV teleoperation under cross-currents._
- **A Layered View of LLM Support in Underwater Robotics** — Federico Celi et al. (2026) [[arXiv](https://arxiv.org/abs/2611.06162)] *(I-RIM 3D 2026 workshop extended abstract)* — _Discusses practical LLM roles for operating underwater robots under limited communications and expensive field time._
- **Modeling and Estimation of a Towed Marine System** — Josef Matouš et al. (2026) [[arXiv](https://arxiv.org/abs/2611.12568)] — _Lumped-mass modeling and Lyapunov-based estimation for a dual-ASV towed towfish system._
- **Human-Machine Interfaces for Subsea Telerobotics: From Soda-straw to Natural Language Interactions** — Adnan Abdullah et al. (2024) [[arXiv](https://arxiv.org/abs/2412.01753)] — _Survey of subsea telerobotics interfaces from first-person consoles to VR, gesture, and language._
- **Swim2Real: Vision-Language Models for Simulator Calibration of a Soft Robotic Fish** — Kevin Qiu et al. (2026) [[arXiv](https://arxiv.org/abs/2603.20827)] [[Code](https://github.com/kevinxqiu/swim2real)] *(IEEE RA-L 2026)* — _VLM-based simulator calibration for a soft robotic fish from pool recordings._
- **LLM-Assisted Planning with Distributed Onboard Behaviour Tree Execution for Multi-AUV Missions** — Ehsan Khorrambakht et al. (2026) [[arXiv](https://arxiv.org/abs/2611.04518)] — _Hierarchical LLM + MILP planning with distributed onboard behaviour-tree execution for multi-AUV missions under limited communications._
- **M-CROSS: A Multisensor Simulation Dataset for SLAM across Water--Land Transitions** — Yan Dong et al. (2026) [[arXiv](https://arxiv.org/abs/2611.19765)] — _Multisensor simulation dataset and benchmark for SLAM across continuous water–land transitions (LiDAR, sonar, stereo, IMU, DVL, depth)._
- **NereidVLA: Learning to Understand and Navigate the Underwater World** — Chenjie Zhao et al. (2026) [[arXiv](https://arxiv.org/abs/2611.24864)] [[Code](https://github.com/SKY-Zhu-91/NereidVLA)] — _Underwater VLA that transfers marine spatial pretraining (Sea2Know) to language-conditioned 3D navigation; 78.75% success in laboratory-pool trials._
- **BRINA: Bottom-Referenced Inertial Navigation with AKAZE, a Sonar SLAM for Autonomous Marine Vehicles** — Adolfo Damiano Cafaro et al. (2026) [[arXiv](https://arxiv.org/abs/2611.27817)] — _Sonar-inertial SLAM that uses forward-looking sonar as the only exteroceptive sensor, estimating seabed altitude to recover metric scale without a DVL._
- **Joint Optimization of Fleet Size, Localization Infrastructure, and Trajectories for Multi-AUV Persistent Monitoring** — Jan Mikołajczyk et al. (2026) [[arXiv](https://arxiv.org/abs/2611.27539)] — _Jointly optimizes fleet size, localization infrastructure, and trajectories for persistent multi-AUV monitoring of subsea infrastructure (e.g. offshore wind foundations and cables)._
- **Learning-Based System Identification for DVL-Constrained AUV Localization** — Mingxi Zhou et al. (2026) [[arXiv](https://arxiv.org/abs/2611.25854)] — _Learns feedforward networks to predict AUV velocity for inertial localization when DVL bottom lock is unavailable._
- **Differentiable Hydrodynamics for Whole-Body MPC of Underwater Robots** — Hefan Wang et al. (2026) [[arXiv](https://arxiv.org/abs/2611.25373)] — _Differentiable analytical hydrodynamics for real-time whole-body MPC of underwater vehicle–manipulator systems._
- **TRIDENT: Efficient Triple-Task Learning of Dehazing, Depth, and Uncertainty Estimation for Underwater 3-D Robot Visual Perception** — Geonmo Yang, Younggun Cho (2024) [[arXiv](https://arxiv.org/abs/2611.22224)] [[Code](https://github.com/sparolab/TRIDENT)] *(IEEE Sensors Journal 2024)* — _Lightweight triple-task network for underwater dehazing, depth, and uncertainty, aimed at 3-D robot visual perception._
- **ASTRA: ASV Simulator for Transferable Realistic Autonomy** — Tsimafei Lazouski et al. (2026) [[arXiv](https://arxiv.org/abs/2611.21789)] [[Code](https://github.com/UMich-CURLY/ASTRA)] — _Open-source Isaac Sim + ROS 2 ASV simulator with Fossen-style dynamics, waves, and a BlueBoat sensor stack for sim-to-real marine autonomy._
- **A Self-Organizing Swarm Control Model for Underwater Robots Based on Turing-Type Reaction-Diffusion Principles** — Takeshi Ishida (2026) [[arXiv](https://arxiv.org/abs/2611.31637)] — _Decentralized underwater swarm formation using Turing-type reaction–diffusion rules, without GPS or neighbor position/velocity sharing._
- **Neural Implicit Representation for Bathymetry Estimation using Sidescan Sonar Imagery** — Tianxiang Lin et al. (2026) [[arXiv](https://arxiv.org/abs/2611.33118)] — _Neural implicit representation for seafloor bathymetry estimation from AUV sidescan sonar imagery._
- **One Ocean, Many Tasks: A Data-Grounded Simulation Suite and Benchmark for Marine Robotics** — Shuaijun Liu et al. (2026) [[arXiv](https://arxiv.org/abs/2611.34925)] — _OneOcean: data-grounded marine-robotics simulation suite and benchmark with real bathymetry, currents, tides and optional pollution fields._
- **GeoCAM: Self-Supervised Sonar-Optical Representation Learning via Geographic Overlap Supervision** — Fadi Abdeladhim Zidi et al. (2026) [[arXiv](https://arxiv.org/abs/2611.34218)] — _GeoCAM: self-supervised side-scan sonar ↔ underwater optical representation learning supervised by geographic overlap, for benthic habitat mapping._
- **Joint-ID: Transformer-based Joint Image Enhancement and Depth Estimation for Underwater Environments** — Geonmo Yang et al. (2026) [[arXiv](https://arxiv.org/abs/2611.22212)] — _Transformer that jointly enhances underwater images and estimates depth for visually guided underwater robots._
- **A Physics-Informed EKF with Cross-Covariance Awareness for Underwater Navigation** — Arup Kumar Sahoo and Itzik Klein (2026) [[arXiv](https://arxiv.org/abs/2612.01340)] — _Cross-covariance-aware physics-informed EKF for AUV inertial/DVL navigation, evaluated on real trajectories._
- **Land-Water Co-Simulation of an Amphibious Quadruped Leg: Joint Loads, Speed Effects and Hydrodynamic Sensitivity** — Akash Kumar and Jagadeesh Kadiyam (2026) [[arXiv](https://arxiv.org/abs/2611.41707)] — _Same-leg Gazebo and Stonefish co-simulation of seabed and shoreline walking loads, including buoyancy, drag, and added mass._
- **TEOD-Planner: Tracking-Error-Aware Whole-Body Planning for USVs in Narrow Waterways** — Tianren Liu et al. (2026) [[arXiv](https://arxiv.org/abs/2611.37054)] — _Deforms a USV's whole-body occupancy from predicted tracking error for collision-free planning in narrow waterways, with real obstacle-course runs._
- **5th Workshop on Maritime Computer Vision (MaCVi): Challenge Overview** — Benjamin Kiefer et al. (2026) [[arXiv](https://arxiv.org/abs/2611.38779)] *(WACV 2027 workshop)* — _MaCVi 2027 tracks for 3D sonar diver detection, embedded underwater restoration and segmentation, and boat monocular visual odometry._
- **A Residual-Stabilized Reduced-Order Newtonian FSI Framework for Underwater Tendon-Driven Continuum Robots** — Zhenye Luo et al. (2026) [[arXiv](https://arxiv.org/abs/2612.05400)] — _Reduced-order Newtonian fluid–structure model for underwater tendon-driven continuum robots, with lower water-tank velocity error than a buoyancy, drag, and added-mass baseline._
- **A Simulation Framework for Evaluating Deep-Sea Nodule Collection Using Digital Asset Decoupling and Robot-Centric Streaming** — Shimin Yu et al. (2026) [[arXiv](https://arxiv.org/abs/2612.05073)] — _Robot-centric streaming simulation for deep-sea nodule collection that keeps global nodule state; MuJoCo collector results are comparable in magnitude to engineering references._
- **Swim-out-of-Sim: Precise and Robust Underwater Manipulation with Sim-to-Real Controller** — Juhyun Jung et al. (2026) [[arXiv](https://arxiv.org/abs/2612.09232)] — _Land-only UMI policy plus a simulation-trained RL tracker with a CFD-fitted drag surrogate; preliminary 3 mm peg-in-hole trials on a real ROV, with no in-water training data._
- **FlowSeek: Flowing with Meta-Context for Landmark-Guided Active Search in Distributionally Shifted Underwater Environments** — Xinyu Wang et al. (2026) [[arXiv](https://arxiv.org/abs/2612.09080)] — _Landmark-guided active search for underwater robots under distribution shift, combining diffusion landmark scores with a conditional rectified-flow navigator._
- **OmniSVIn: Omnidirectional Underwater Visual-Inertial SLAM** — Jinyuan Guo and Ioannis Rekleitis (2026) [[arXiv](https://arxiv.org/abs/2612.06509)] [[Project](https://omnisvin.github.io/)] — _Omnidirectional underwater VI-SLAM from a dual-opposing-fisheye camera, evaluated on the OmniAqua cave and shipwreck sequences._
- **ROLLER: Unlocking 3D SLAM for Underwater Robots with a Rotating Forward Looking Sonar** — Simon Archieri et al. (2026) [[arXiv](https://arxiv.org/abs/2612.10819)] [[DOI](https://doi.org/10.1109/TRO.2026.3760662)] *(IEEE T-RO)* — _3D SLAM from a forward-looking sonar using controlled roll sweeps to recover scatterer elevation, with pose-graph drift correction._
- **SURA: A Modular and Reconfigurable Architecture for Heterogeneous Surface and Underwater Robotic Systems** — Salvador Lopez-Barajas et al. (2026) [[arXiv](https://arxiv.org/abs/2612.11216)] [[Docs](https://sura-framework.readthedocs.io/en/latest/overview.html)] — _Open-source, modular ROS 2 architecture for heterogeneous teams of surface and underwater vehicles._
- **FEEL: Embodied Energetic Perception in Unstructured Flows via Expectation Mismatch** — Linhao Jin et al. (2026) [[arXiv](https://arxiv.org/abs/2612.10003)] — _Swimming robot senses flow disturbances by comparing measured motor torque with its learned nominal dynamics, estimating incremental mechanical power._
- **SoRoLily: Coupling Strain-based Models with Unsteady Flow for Soft Robot Simulation** — Mohammed Tarnini et al. (2026) [[arXiv](https://arxiv.org/abs/2612.14937)] — _Two-way fluid–structure interaction framework for simulating underwater soft robots in 2D and 3D._
- **Uncertainty-Guided Path Planning for Robust Underwater Localization** — Zibin Lin et al. (2026) [[arXiv](https://arxiv.org/abs/2612.18633)] — _MCTS local planner that steers underwater robots toward perceptually rich paths to keep visual localization reliable, tested in simulation and real-world settings._
- **Real-Time Underwater Object Detection: A Rigorous Benchmark of Onboard vs. Offboard Deployment for Autonomous Robots** — Rawda Alsamahi et al. (2026) [[arXiv](https://arxiv.org/abs/2612.21759)] — _System-level benchmark comparing onboard and offboard YOLO11 inference for eight-class underwater object detection on a hardware-constrained bio-inspired robot._
- **UW-Evolve: Failure-Driven Recursive Evolution for Underwater Perception and Control** — Chenghao Liu et al. (2026) [[arXiv](https://arxiv.org/abs/2612.23990)] — _Self-evolving harness of perception and control tools that adapts frozen foundation models to underwater image/video understanding and closed-loop control, e.g. boat following._
- **Bilinear Koopman Model Predictive Contouring Control for Unmanned Surface Vessels** — Marko Kozlov et al. (2026) [[arXiv](https://arxiv.org/abs/2612.24219)] — _Bilinear Koopman model predictive contouring controller for high-speed path following of differential-thrust USVs, identified from simulated and measured vessel data._

### Construction & Infrastructure / 建筑与基础设施

- **Navigation2** — [[GitHub](https://github.com/ros-navigation/navigation2)] — _ROS 2 navigation stack widely used for mobile inspection robots._
- **PX4 Autopilot** — [[GitHub](https://github.com/PX4/PX4-Autopilot)] — _Open autopilot for drones used in infrastructure inspection._
- **mav_voxblox_planning** — [[GitHub](https://github.com/ethz-asl/mav_voxblox_planning)] — _MAV planning with voxblox maps (inspection / mapping)._
- **Sample-Efficient Robot Skill Learning for Construction Tasks: Benchmarking Hierarchical Reinforcement Learning and Vision-Language-Action VLA Model** — Zhaofeng Hu et al. (2025) [[arXiv](https://arxiv.org/abs/2512.14031)] — _Benchmarks hierarchical RL vs. a VLA model for sample-efficient construction-robot skill learning._
- **Generalizable Skill Learning for Construction Robots with Crowdsourced Natural Language Instructions, Composable Skills Standardization, and Large Language Model** — Hongrui Yu et al. (2025) [[arXiv](https://arxiv.org/abs/2509.02876)] — _LLM + crowdsourced language instructions for generalizable construction-robot skill learning._
- **Learning Interaction-Aware Path Corrections from Unlabeled Trajectories: A LiDAR-Based Sim-to-Real GNN Framework for Construction Robots** — Yilong Chen et al. (2026) [[arXiv](https://arxiv.org/abs/2610.34060)] — _LiDAR GNN sim-to-real framework that learns interaction-aware path corrections for construction robots._
- **BIM-Discrepancy-Driven Active Sensing for Risk-Aware UAV-UGV Navigation** — Hesam Mojtahedi et al. (2025) [[arXiv](https://arxiv.org/abs/2511.14037)] — _Uses BIM discrepancies to drive active sensing for risk-aware UAV-UGV inspection navigation._

- **A human-in-the-loop Control Paradigm for Construction Robotics: From VR-Guided Teleoperation to Semi-Autonomous Dual-Arm Operation** — Jinhua Chen et al. (2026) [[arXiv](https://arxiv.org/abs/2611.14062)] — _HITL paradigm spanning VR teleoperation, shared control, and rule-based autonomy for dual-arm construction tasks._
- **Joint-State Inference for Autonomous Excavators Using Cab-View Vision-Control Fusion** — Junwei Li et al. (2026) [[arXiv](https://arxiv.org/abs/2611.13690)] — _Infers excavator joint states from cab-view vision and control signals, without extra joint sensors or markers._
- **When to Trust the BIM: Identifiability-Aware LiDAR-Inertial--BIM Fusion under As-Built Deviations** — Yujie Zhang et al. (2026) [[arXiv](https://arxiv.org/abs/2611.09045)] — _Identifiability-aware LIO–BIM fusion that accounts for as-built deviations during robot localization._
- **Reading the Room: Scale-ambiguous Semantic Registration of Sparse VSLAM Maps to Floor Plans in Partially Built Environments** — Bjorn Stragier et al. (2026) [[arXiv](https://arxiv.org/abs/2610.29647)] — _Registers scale-ambiguous VSLAM maps to 2D floor plans in partially built sites, for robotic construction tasks such as progress tracking._
- **Multi-Agent Coordination Through Stigmergy for Canal Network Formation on Real Terrain** — Jordan Kennedy et al. (2026) [[arXiv](https://arxiv.org/abs/2611.32966)] — _Beaver-inspired stigmergic coordination of terrain-modifying robot swarms for canal-network construction on real landscapes._
- **Subterra: An Open-Source Validated Benchmark for GNSS-Denied Tunnel Navigation** — Abhishek Seetharamu et al. (2026) [[arXiv](https://arxiv.org/abs/2611.38817)] — _MuJoCo/Gymnasium tunnel benchmark reconstructed from real LiDAR, with a Unitree B2 quadruped for GNSS-denied infrastructure navigation._
- **Action from a Reference Image** — Yuhan Qi et al. (2026) [[arXiv](https://arxiv.org/abs/2612.03827)] — _Reference-image world-action model (RefWAM) for language-underspecified tasks such as excavation, with the JouleClaw dataset of five construction operations (38,232 trajectories)._
- **A Scoping Review of State-of-the-Art Industrial Use Cases, Hardware Platforms, and Reproducibility of Quadruped Robots** — Panna Zsoldos et al. (2026) [[arXiv](https://arxiv.org/abs/2612.05736)] [[DOI](https://doi.org/10.1109/SISY71351.2026.11738471)] *(IEEE SISY 2026)* — _PRISMA-ScR review of 88 industrial quadruped studies; leading domains include energy, general industry, construction and AEC, and mining, with inspection and exploration as the main tasks._
- **PowerVLA: A Progress-Guided and Execution-Aware Vision-Language-Action Framework for Power Distribution Operations** — Guowei Wang et al. (2026) [[arXiv](https://arxiv.org/abs/2612.09076)] — _Dexterous VLA for live power-distribution work on wheeled and bipedal humanoids; progress signals monitor execution and relabel trajectories for offline policy optimization._
- **Visuo-Functional Semantic Anchors for Cross-Category Grasp Region Transfer between Construction Hand Tools** — Yifan Wang et al. (2026) [[arXiv](https://arxiv.org/abs/2612.12425)] — _Transfers grasp-region knowledge across construction hand tools using visuo-functional correspondences queried from a VLM._
- **DebrisBench: Evaluating and Improving Robotic Grasping and Sorting of Construction and Demolition Waste** — Jiuyi Xu et al. (2026) [[arXiv](https://arxiv.org/abs/2612.16100)] — _Benchmark for robotic grasping and material sorting of construction and demolition debris heaps (simulation + real photos)._
- **Modular Information Contracts for Robotic Construction Tasks** — Panagiotis Petropoulakis et al. (2026) [[arXiv](https://arxiv.org/abs/2612.16512)] [[Code](https://github.com/PetropoulakisPanagiotis/construction-robotics-task-contracts)] — _Task-centric modular information contracts linking construction information with heterogeneous robot capabilities (ISARC 2027 submission)._
- **AGX Cave: A Physics-Based Learning Framework for Autonomous Heavy Machinery and Mobile Robots** — Karam Daaboul et al. (2026) [[arXiv](https://arxiv.org/abs/2612.15111)] [[Code](https://github.com/Algoryx/agxcave)] — _Open-source physics-based learning framework (AGX Dynamics) for articulated machines on deformable terrain, with excavation bucket-filling and truck-loading RL experiments._
- **Risk-Aware Autonomous Inspection Planning for Offshore Wind Farms under Uncertain Wind-Dependent Energy Demand** — Roya Khalili-Amirabadi and Khatere Ghorbani-Moghadam (2026) [[arXiv](https://arxiv.org/abs/2612.22718)] — _Risk-aware route planning for a single autonomous UAV doing priority-weighted inspection of offshore wind turbines under uncertain wind-dependent energy demand._

### Disaster Prevention & Response / 灾害防治与应急

- **Deep Learning for Rapid Landslide Detection using SAR Datacubes** (2022) [[arXiv](https://arxiv.org/abs/2211.02869)] [[Code](https://github.com/iprapas/landslide-sar-unet)] — _Sentinel-1 SAR → landslide segmentation (emergency mapping)._
- **A Survey on Unmanned Surface Vehicles for Disaster Robotics** (2019) [[MDPI Sensors](https://www.mdpi.com/1424-8220/19/3/702)] — _USV roles in disaster scenarios incl. flood/landslide sensing._
- **Artificial intelligence based framework for robotic search and rescue operations conducted jointly by international teams** — Magid et al. (2020) [[DOI](https://doi.org/10.1007/978-981-13-9267-2_2)] — _Heterogeneous UAV/UGV/USV/UUV teams for flood & landslide sites._
- **RoboCup Rescue Simulator** — [[GitHub](https://github.com/roborescue/rcrs-server)] — _Standardized disaster-response robotics simulation._
- **A Simulation-Grounded Agentic VLM Framework for Wildfire Monitoring and Reporting** — Duowen Chen et al. (2026) [[arXiv](https://arxiv.org/abs/2610.02451)] — _Agentic vision-language framework, grounded in simulation, for wildfire monitoring and reporting._
- **Multi-Agent Reinforcement Learning for Autonomous UAV Exploration in Wildfire Response** — Caden Chandra et al. (2026) [[arXiv](https://arxiv.org/abs/2609.10433)] — _Multi-agent RL for autonomous UAV exploration during wildfire response._
- **D3ARC: Time-Critical Distributed Disaster Detection for Asynchronous Cooperative Multi-Robot Systems** — Nikolaos Koursioumpas et al. (2026) [[arXiv](https://arxiv.org/abs/2609.07350)] — _Time-critical distributed disaster detection for asynchronous cooperative multi-robot teams._

- **PA-SaR: Perception-Aware Learning, Control, and Coordination for Multi-Robot Search and Rescue** — Jokūbas Dimša et al. (2026) [[arXiv](https://arxiv.org/abs/2611.11648)] [[Code](https://github.com/svenschoonebeek/Perception-Aware-Search-and-Rescue)] — _Perception-aware learning and coordination for multi-robot search, rescue, and victim guidance._
- **Cognitive Multi-Agent Search and Rescue: Language-Grounded Hierarchical Reinforcement Learning for Collaborative Robotics** — Sepideh Ravanbakhsh and Hamidreza Moradi (2026) [[arXiv](https://arxiv.org/abs/2611.13161)] — _Language-grounded hierarchical RL for coordinating heterogeneous SAR robot teams._
- **Maximizing Detection Probability in UAV Search Missions using Random-Key Optimizers** — Antonio Dantas et al. (2026) [[arXiv](https://arxiv.org/abs/2611.12317)] — _Data-driven random-key optimization for real-time UAV path planning in search-and-rescue missions._
- **Beyond Memory Limits: A Hierarchical Spatio-Temporal Map Representation for Large-Scale 3D Autonomous Exploration** — Yizhe Zhang et al. (2026) [[arXiv](https://arxiv.org/abs/2611.11489)] — _Memory-efficient hierarchical maps for UAV exploration in large-scale, including disaster-affected, environments._
- **LandslideFM: A Foundation Model Towards Unified Landslide Perception and Understanding** — Shanwen Wang et al. (2026) [[arXiv](https://arxiv.org/abs/2611.12936)] [[Code](https://github.com/wangshanwen001/LandslideFM)] — _Unified foundation model connecting landslide visual perception with contextual scene understanding._
- **Terrain-Aware Thompson Sampling for Multi-Drone Search and Rescue** — Riana Gagnon Souleiman and Giovanni Beltrame (2026) [[arXiv](https://arxiv.org/abs/2611.14685)] *(DARS 2026)* — _Decentralized terrain-aware multi-drone Thompson Sampling for SAR, using lost-person behavior models over terrain._
- **SPARC: RoboCup Standard Platform for Autonomous Rescue Competition with Initial Datasets, Software, and Simulation Environments** — Yuezhong Wang et al. (2026) [[arXiv](https://arxiv.org/abs/2611.15443)] *(IEEE SSRR 2026)* — _Standard rescue-robot platform (Unitree A2-W) plus initial datasets, software, and simulation for accessible autonomous rescue research._
- **Memory-Efficient Parallel Policy Learning for Collapse-Reactive Retreat via Hybrid Terrain Modeling** — Yuki Kadokawa et al. (2026) [[arXiv](https://arxiv.org/abs/2611.16337)] — _Parallel policy learning so a robot can retreat when contact collapses uninspected terrain at disaster sites and unstable slopes._
- **DisasterVLG: Vision-Language Grounding and Evidence-Based Reasoning for Disaster Scene Understanding** — Ali Diba et al. (2026) [[arXiv](https://arxiv.org/abs/2611.12144)] — _Large-scale disaster scene dataset (1.24M images, 33M annotations) for vision-language grounding, incident assessment, and crisis VQA._
- **RescueVLM: Model-Agnostic Vision-Language Framework for Rescue Drone Imagery** — Niklas Voigt et al. (2026) [[arXiv](https://arxiv.org/abs/2611.18813)] [[Code](https://github.com/RoblabWh/RescueVLM)] — _On-premise, training-free, model-agnostic VLM triage for rescue-drone imagery: ranked shortlist, SVG overlays, and a GPS map from a natural-language query._
- **I See You: Initial Multi-Robot LiDAR Registration with Mutual-Observation Checks** — Jonathan Lichtenfeld, Oskar von Stryk (2026) [[arXiv](https://arxiv.org/abs/2611.26276)] — _Infrastructure-free initial multi-robot LiDAR registration with mutual-observation checks, motivated by parallel SAR coverage._
- **Drone Navigation for Fast, Safe Emergency Response** — Pranav Nedunghat et al. (2026) [[arXiv](https://arxiv.org/abs/2611.19818)] — _Real-time minimum-time UAV trajectories with obstacle-avoidance guarantees for emergency supply delivery and survivor search._
- **A ROS2 based Human-In-The-Loop Framework for UAV Search and Rescue Operations** — Anubhav Pandey et al. (2026) [[arXiv](https://arxiv.org/abs/2611.29507)] — _ROS2 human-in-the-loop framework for UAV search-and-rescue operations._
- **Real-Time On-Drone Hyperspectral Anomaly Detection for Wilderness Search and Rescue** — Jacqueline Liu et al. (2026) [[arXiv](https://arxiv.org/abs/2611.27017)] — _On-drone hyperspectral anomaly pipeline (SABL) that groups spectral anomalies into candidate regions for wilderness search and rescue._
- **RESCUE Jumper: A Centimeter-Scale Rolling and Jumping Robot for Search and Rescue** — Kiran Marques et al. (2026) [[arXiv](https://arxiv.org/abs/2611.23531)] [[Code](https://github.com/kmarques-24/Jumper_Materials)] — _125 g centimeter-scale robot that rolls and jumps, reusing its wheel actuators to clear steps and gaps in confined search-and-rescue spaces._
- **Event-Based Person Detection for Maritime UAV Search** — Zijie Ning et al. (2026) [[arXiv](https://arxiv.org/abs/2611.23088)] — _Event-camera person detection for maritime UAV search, more robust to exposure blur than frame detectors, with onboard timing on a Jetson Orin Nano._
- **Query-Composition Sensitivity of Open-Vocabulary Detectors in Under-Canopy Search and Rescue** — Deokyun Kim et al. (2026) [[arXiv](https://arxiv.org/abs/2611.40643)] [[Code](https://github.com/DeokyunKim/OVD-forest-search)] — _How text-query wording changes open-vocabulary detection of people and belongings for micro-aerial-vehicle under-canopy search and rescue, with the ForestBelongings benchmark._
- **Posterior Structure-Guided Receding-Horizon Planning for Wildland Fire Monitoring** — Fangrui Guo et al. (2026) [[arXiv](https://arxiv.org/abs/2612.02856)] — _Receding-horizon motion planner for wildland-fire monitoring that uses posterior covariance structure instead of ensemble rollouts, evaluated in closed-loop wildfire simulations._
- **DisasterWorld: A Benchmark for Survivor Search in Immediate Post-Disaster Response** — Krrish Jain et al. (2026) [[arXiv](https://arxiv.org/abs/2612.06219)] [[Project](https://disasterworld.github.io/)] — _Multi-robot survivor-search benchmark with 120 physics-settled urban and suburban scenes across hurricane, tornado, fire, and earthquake damage._
- **FireNav: A Physics-Grounded Benchmark for Cooperative Multi-Agent Navigation in Dynamic Indoor Fire Environments** — Shengding Liu et al. (2026) [[arXiv](https://arxiv.org/abs/2612.12106)] — _Physics-grounded benchmark for cooperative multi-robot search-and-rescue navigation in dynamic indoor fires._
- **SCOUTS: Multi-rescuee Escorting and Risk Clearance in Unknown Environments under Limited Communication** — Yanze Bao, Zhuoli Tian, Meng Guo (2026) [[arXiv](https://arxiv.org/abs/2612.16691)] — _Multi-robot escorting of rescuees through unknown hazardous spaces, jointly planning exploration, meetings, and risk clearance for disaster response._
- **CogScheduler: Agentic LLM-in-the-Loop Multi-UAV Scheduling for Critical Infrastructure Protection in Wildfires** — Zhicong Sun, Jacqueline T. Y. Lo, Jinxing Hu (2026) [[arXiv](https://arxiv.org/abs/2612.16773)] *(IEEE T-ASE)* — _Closed-loop LLM-agent plus scheduler for multi-UAV protection of critical infrastructure at the wildland–urban interface._
- **Monocular Vision-Based Flood Depth Assessment for Autonomous Aerial Search and Rescue: A Unified Segmentation and Depth Estimation Framework** — Zarin Anjum Madhiha et al. (2026) [[arXiv](https://arxiv.org/abs/2612.18392)] — _Joint segmentation and monocular depth estimation so lightweight drones can judge flood depth and prioritize victims in aerial search and rescue._
- **Resilient Planning of Heterogeneous Robot Teams Under Signal Temporal Logic Specifications** — Yibo Zhang et al. (2026) [[arXiv](https://arxiv.org/abs/2612.18953)] *(IEEE CDC 2026)* — _Hierarchical task and path planning that lets heterogeneous robot teams adapt to dynamic task arrivals in online emergency-response missions under STL constraints._
- **Quad-Explorer: A Voxel-Centric Autonomous 3D Exploration System for Quadrupedal Search and Rescue in Complex Environments** — Zhe Chen et al. (2026) [[arXiv](https://arxiv.org/abs/2612.20830)] — _Terrain-aware voxel mapping and reachability-guided 3D exploration for quadruped robots in complex unknown environments, aimed at autonomous search and rescue._

### Environmental & Hydrological Monitoring / 环境与水文监测

- **Virtual RobotX (VRX)** — [[GitHub](https://github.com/osrf/vrx)] — _Surface autonomy tasks relevant to coastal / harbor monitoring._
- **BlueOS** — [[GitHub](https://github.com/bluerobotics/BlueOS)] — _Payload ops for ROV/USV monitoring platforms._
- **Constraint-Driven Multi-USV Coverage Path Generation for Aquatic Environmental Monitoring** — Yo Toyomoto et al. (2024) [[arXiv](https://arxiv.org/abs/2411.00579)] [[DOI](https://doi.org/10.1109/TCST.2025.3572776)] — _Constraint-driven multi-USV coverage planning for aquatic environmental monitoring (IEEE TCST)._
- **Towards Design and Development of a Low-Cost Unmanned Surface Vehicle for Aquaculture Water Quality Monitoring in Shallow Water Environments** — Aiyelari Temilolorun and Yogang Singh (2024) [[arXiv](https://arxiv.org/abs/2410.09513)] — _Low-cost USV design for aquaculture water-quality monitoring in shallow waters._
- **3D Water Quality Mapping using Invariant Extended Kalman Filtering for Underwater Robot Localization** — Kaustubh Joshi et al. (2024) [[arXiv](https://arxiv.org/abs/2409.11578)] — _Underwater-robot localization (invariant EKF) for 3D water-quality mapping in aquaculture settings._
- **High-Resolution Water Sampling via a Solar-Powered Autonomous Surface Vehicle** — Misael Mamani et al. (2025) [[arXiv](https://arxiv.org/abs/2512.09798)] — _Solar-powered ASV that collects high-resolution water samples for environmental monitoring._
- **Active Tracking of Marine Pollution Sources: An Uncertainty-Aware Categorical Bayesian Framework for Unmanned Surface Vehicles** — Song Ma et al. (2025) [[arXiv](https://arxiv.org/abs/2509.20593)] — _Uncertainty-aware Bayesian planner for USVs that actively track marine pollution sources._
- **An Autonomous, 3D Printed, Waterjet-Powered, Open-Source Robotic Trimaran for Environmental Inspection and Monitoring** — Reuben O'Brien et al. (2024) [[arXiv](https://arxiv.org/abs/2610.07398)] [[DOI](https://doi.org/10.1109/IROS58592.2024.10801622)] — _Open-source 3D-printed waterjet trimaran for environmental inspection (IROS 2024; Best Application Paper finalist)._
- **Graph-Based RL for Sequential Rendezvous Planning with Multiple Patrolling USVs** — Seung Woo Han et al. (2026) [[arXiv](https://arxiv.org/abs/2611.12205)] — _Graph-based reinforcement learning for sequential rendezvous and fleet management of patrolling unmanned surface vehicles._
- **In Situ Monitoring and Predictive Modeling of Harmful Algal Blooms with Autonomous Surface Vehicles** — Nenyi Kweku Nkensen Dadson et al. (2026) [[arXiv](https://arxiv.org/abs/2611.18501)] — _BlueBoat ASV field system for in-situ water-quality / harmful algal bloom monitoring with a depth-controlled sonde, side-scan sonar, and event-camera payloads (Lake Pontchartrain)._
- **Better Calibrated, Better Planned: Uncertainty-Aware Multi-ASV Informative Path Planning for Oil Spill Monitoring** — Alejandro Casado-Pérez et al. (2026) [[arXiv](https://arxiv.org/abs/2611.21783)] — _Uncertainty-calibrated informative path planning for multi-ASV oil-spill monitoring under time and energy limits._
- **Worth Another Look: Constrained World-Model Planning for Visual Inspection** — Ziyue Kang et al. (2026) [[arXiv](https://arxiv.org/abs/2611.24187)] — _Constrained world-model planning that budgets detector queries, crops, and enhancements for visual inspection under tight compute limits._
- **FERN: Fourier Evidential Regression Network for Robotic Information Gathering** — Sourav Raxit and Abdullah Al Redwan Newaz (2026) [[arXiv](https://arxiv.org/abs/2612.04879)] [[Project](https://fern-rig.github.io/)] — _Evidential uncertainty model for robotic information gathering; field tests guide an autonomous aerial vehicle collecting imagery over a coastal marshland._
- **STAR: Sensing Transport Across Regions for Robotic Gas Source Localization** — Mengsheng Wang et al. (2026) [[arXiv](https://arxiv.org/abs/2612.05331)] — _Multi-robot gas-source localization from concentration and wind transport across region boundaries, with onboard CO2 experiments._
- **Dynamic Ergodic Sampling for Reconstructing Pollutant Plumes in Unknown Marine Currents** — Farhad Ibrahimzade et al. (2026) [[arXiv](https://arxiv.org/abs/2612.07807)] — _An underwater robot measures local current and pollutant concentration; a dynamic ergodic controller reconstructs the plume now and 30 minutes ahead in unknown coastal currents._
- **FleetClaw: An LLM-integrated coordination layer to increase operator situational awareness for heterogeneous robotic fleets with multimodal data sources** — Rabea Rogge et al. (2026) [[arXiv](https://arxiv.org/abs/2612.16809)] — _LLM coordination layer that helps operators combine multimodal data from heterogeneous ocean-observing robotic fleets._
- **AoII-Based Persistent Monitoring for Unmanned Surface Vehicles in Spatiotemporal Fields** — Razan Andigani et al. (2026) [[arXiv](https://arxiv.org/abs/2612.08053)] *(SSRR 2026)* — _Age-of-Incorrect-Information planner for USV persistent monitoring (port surveillance, environmental monitoring, search and rescue), with weather-aware perception, evaluated in the VRX simulator._

## Datasets / 数据集

- **Open X-Embodiment (OXE)** — [[arXiv](https://arxiv.org/abs/2310.08864)] [[Project](https://robotics-transformer-x.github.io/)] — _Large multi-robot manipulation corpus for VLA / RT-X._
- **Landslide SAR datacubes** — [[arXiv](https://arxiv.org/abs/2211.02869)] [[Code](https://github.com/iprapas/landslide-sar-unet)] — _ML-ready Sentinel-1 cubes + landslide masks._
- **SPARC** — [[arXiv](https://arxiv.org/abs/2611.15443)] — _Initial datasets, software, and simulation for the RoboCup Rescue standard platform (Unitree A2-W)._
- **DisasterVLG** — [[arXiv](https://arxiv.org/abs/2611.12144)] — _1.24M disaster images from 142 countries with 33M annotations for captioning, incident assessment, and crisis VQA._
- **M-CROSS** — [[arXiv](https://arxiv.org/abs/2611.19765)] — _Multisensor simulation dataset and benchmark for SLAM across continuous water–land transitions._

## Toolkits & Resources / 工具与资源

- **LeRobot** — [[GitHub](https://github.com/huggingface/lerobot)] — _Accessible end-to-end robot learning toolkit (Hugging Face)._
- **openpi** — [[GitHub](https://github.com/Physical-Intelligence/openpi)] — _Open implementation around π-series VLAs._
- **OpenVLA** — [[GitHub](https://github.com/openvla/openvla)] — _Training / inference for OpenVLA._
- **Octo** — [[GitHub](https://github.com/octo-models/octo)] — _Generalist robot policy codebase._

## Related Awesome Lists / 相关列表

- [yueen-ma/Awesome-VLA](https://github.com/yueen-ma/Awesome-VLA)
- [jonyzhang2023/awesome-embodied-vla-va-vln](https://github.com/jonyzhang2023/awesome-embodied-vla-va-vln)
- [zchoi/Awesome-Embodied-Robotics-and-Agent](https://github.com/zchoi/Awesome-Embodied-Robotics-and-Agent)
- [ChanganVR/awesome-embodied-vision](https://github.com/ChanganVR/awesome-embodied-vision)
- [haoranD/Awesome-Embodied-AI](https://github.com/haoranD/Awesome-Embodied-AI)
- Sibling lists by same maintainer: [awesome-ai-earth-science](https://github.com/lihuirui/awesome-ai-earth-science), [awesome-world-models](https://github.com/lihuirui/awesome-world-models)

## Maintenance

- Initial seed curated 2026-11-05 (manual + verified links; Gemini capacity was limited so first fill used lightweight search).
- Planned cadence: refresh about **every 3 days** — add newly verified arXiv/GitHub items, densify Earth/hydro sections, dedupe by arXiv id / URL.
- PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
- Refresh 2026-11-08: added 19 verified arXiv entries, focused on Earth/hydro (USV water-quality/monitoring, underwater embodied agents, construction-robot learning, disaster/wildfire robotics).
- Refresh 2026-11-11: added 17 verified arXiv entries (AUV/ROV tracking and teleoperation, USV/towfish marine systems, construction excavator/BIM localization, multi-robot SAR, landslide foundation model).
- Refresh 2026-11-14: added 6 verified arXiv entries (multi-AUV LLM planning, construction-site VSLAM-to-floor-plan registration, multi-drone SAR, RoboCup rescue standard platform, collapse-reactive retreat, disaster vision-language dataset).
- Refresh 2026-11-17: added 3 verified arXiv entries (water–land transition SLAM dataset M-CROSS, rescue-drone VLM triage RescueVLM, ASV in-situ harmful algal bloom / water-quality monitoring).
- Refresh 2026-11-23: added 10 verified arXiv entries (underwater VLA NereidVLA, sonar SLAM BRINA, multi-AUV persistent monitoring, DVL-constrained AUV localization, differentiable hydrodynamics MPC, TRIDENT underwater perception, ASV simulator ASTRA, multi-ASV oil-spill monitoring, multi-robot SAR LiDAR registration, emergency-response UAV navigation).
- Refresh 2026-12-08: added 5 verified arXiv entries (underwater pollutant-plume sampling, power-distribution VLA, underwater sim-to-real manipulation, underwater active search, omnidirectional underwater VI-SLAM).
- Refresh 2026-12-11: added 12 verified entries (underwater sonar SLAM ROLLER, SURA marine robot architecture, swimming-robot flow sensing FEEL, soft underwater robot simulator SoRoLily, OceanSim, construction-tool grasping, debris-sorting benchmark DebrisBench, construction information contracts, indoor-fire benchmark FireNav, rescuee escorting SCOUTS, wildfire multi-UAV scheduling CogScheduler, ocean fleet LLM coordination FleetClaw).
- Refresh 2026-12-14: added 5 verified arXiv entries (underwater localization-aware planning, physics-based heavy-machinery/excavation learning AGX Cave, flood-depth aerial SAR, emergency-response heterogeneous robot-team planning, USV persistent monitoring with AoII).

# Ecosystem

> Players in Physical AI — their solutions, reference architectures, and platform relevance

**Last Updated**: 2026-09-17

**Market context**: Physical AI VC funding exceeded $23B in H1 2026 (WSJ). Robotics specifically reached $18.8B, already exceeding full-year 2025 ($15B) and the 2021 peak ($14.1B). Funding is top-heavy: Waymo $16B Series D, Skild $1.4B, NEURA $1.4B, PI $1B. Humanoid robotics is the breakout category. Japan announced a national strategy targeting 10M AI-equipped robots across 18 sectors by 2040, with $65B public+private investment and a $6.2B sovereign AI compute consortium (Noetra). US government banned new foreign-made humanoids, robot dogs, and solar inverters citing national security risks (Jul 2026) — significant policy signal for domestic robotics manufacturing and supply chain sovereignty. Generalist AI reached $3B valuation on ~$200M Series B extension (Aug 2026, TechCrunch). Unitree became the first pure-play humanoid IPO in mainland China (Aug 2026, Shanghai STAR Market, ¥6.1B raised). XPeng's robotics unit Dogotix raised $900M+ at $6.3B+ valuation. Skild AI hit $100M ARR 10 months after first commercial deployment. UBTech began first consumer humanoid deliveries (U1, 13K+ pre-orders).

---

## Big Tech

*Established technology companies with major Physical AI initiatives*

### NVIDIA

**Type**: `Big Tech`
**About**: Largest industrial investor in world foundation models via the Cosmos platform. Frames world models as "the ChatGPT moment for robotics." Building a full-stack Physical AI platform spanning world models, simulation, robot foundation models, physics ML, edge inference, and digital twins. Co-signed open letter with 200+ companies ("Open Weights and American AI Leadership", Aug 2026) — positions open weights as a "practical technical requirement" for Physical AI, since every deployment demands specialization to specific robots, sensors, and environments. An investor in SSI and AMI Labs. Released open-source Physical AI agent skills and tools (May 2026, [github.com/NVIDIA/skills](https://github.com/NVIDIA/skills)) covering robotics, AV, vision AI, industrial digital twins, and healthcare — adopted by Pegatron (67% training time reduction), Delta Electronics, Foxconn, and Li Auto. Central to Japan's national Physical AI strategy (Jul 2026): supplying a Vera Rubin AI factory (13,750 Vera CPUs + 27,500 Rubin GPUs, 140 MW) to the Noetra consortium (~44 Japanese firms including SoftBank, Sony, NEC, Honda) backed by 1 trillion yen ($6.2B) over five years. Robotics coalition with Fanuc, Yaskawa, Kawasaki Heavy, Fujitsu, Hitachi, and others building on Cosmos models including Cosmos 3 Edge. Toyota extending integration into manufacturing simulation and vehicle software.

**Solutions**:

#### Cosmos Platform

- **What it does**: World foundation models for Physical AI — general-purpose video prediction models trained on 20M hours of real-world data for generating synthetic training data, sim-to-real transfer, and world simulation.
- **Building blocks covered**: [Latent World Models](building-blocks.md#latent-world-models), [Video Generation / Prediction Models](building-blocks.md#video-generation--prediction-models), [Sim-to-Real Transfer Pipeline](building-blocks.md#sim-to-real-transfer-pipeline)
- **Key features (functional)**: Cosmos 3 family (MoT architecture): Super (64B), Nano (16B), Edge (4B with 2B Nemotron reasoner). Cosmos-Predict2.5 (world simulation), Cosmos-Transfer2 / Transfer2.5 (sim2real from depth/segmentation/edge/HD map inputs), Cosmos-Reason2 (7B physical reasoning VLM, #1 on Hugging Face Physical Reasoning Leaderboard), Cosmos-Tokenizer. Distilled Cosmos Transfer collapses 70-step generation to 1 step for RTX PRO Server deployment. Edge runs on Jetson AGX Thor T5000 (~9 GB BF16, ~1.53s/action chunk, 32 steps at 15 Hz); uses OpenPI protocol for inference; post-trainable for Franka, UR, WidowX 250, SO101 embodiments in ~68 hours on 64×4 GB200. #1 on Artificial Analysis, PAI-Bench, Physics-IQ, RoboLab benchmarks
- **Key features (non-functional)**: Trained on 20M hours of video; open-weight models under OpenMDW 1.1 license (Linux Foundation); 2M+ total downloads. Cosmos Coalition expanding to Japan. Adopters: Doosan Robotics, LG, Samsung, Skild AI (robotics); Li Auto, Xiaomi, Afari (AV); Centific, Fogsphere, Linker Vision, Milestone Systems (vision AI); plus Lightwheel, Moon Surgical, Uber (AV data annotation), Magna (autonomous delivery)
- **Competes with**: Genie 3, Sora, GAIA series — on synthetic data generation and world simulation
- **Complements**: Isaac Sim (simulation source), GR00T (policy consumer), Omniverse (rendering)
- **Openness**: `OSS-single-vendor`
- **Lock-in vectors**: NVIDIA GPU dependency, Cosmos tokenizer format, integration with NVIDIA ecosystem
- **Source**: [Cosmos Platform](https://www.nvidia.com/en-us/ai/cosmos/), [GitHub](https://github.com/nvidia-cosmos)

#### Isaac Sim

- **What it does**: Physics-based simulation platform for developing and testing robot applications in photorealistic virtual environments.
- **Building blocks covered**: [Simulation Engines](building-blocks.md#simulation-engines), [Sim-to-Real Transfer Pipeline](building-blocks.md#sim-to-real-transfer-pipeline)
- **Key features (functional)**: High-fidelity physics (PhysX), photorealistic rendering, domain randomization, ROS2 integration, sensor simulation
- **Key features (non-functional)**: GPU-accelerated, multi-robot support, cloud deployment
- **Competes with**: Gazebo, Genesis World, MuJoCo — on fidelity and integration
- **Complements**: Cosmos (synthetic data), GR00T (policy training), Omniverse (rendering backbone)
- **Openness**: `Proprietary` (free for individual use)
- **Lock-in vectors**: NVIDIA GPU required, Omniverse dependency, proprietary scene format
- **Source**: [Isaac Sim](https://developer.nvidia.com/isaac-sim)

#### Isaac ROS

- **What it does**: GPU-accelerated middleware for robot perception, navigation, and manipulation, providing hardware-accelerated ROS 2 packages with agentic skill interfaces.
- **Building blocks covered**: [Robot Middleware](building-blocks.md#robot-middleware), [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime)
- **Key features (functional)**: GPU-accelerated perception (stereo depth via FoundationStereo, visual SLAM, object detection, FoundationPose 5.5x faster pose estimation), navigation stack, DNN inference integration, pick-and-place skill, agentic "Isaac skills" (structured multi-step workflows invocable by AI agents for setup, manipulation, perception fine-tuning). Isaac ROS Deploy ([GitHub](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_deploy)): ROS 2 packages for deploying trained policies (from Isaac Lab or GR00T) onto physical robots — loads LEAPP-exported models, runs ONNX inference via Triton, maps policy outputs to ros2_control interfaces. Includes safety controller gating.
- **Key features (non-functional)**: Jetson Orin Nano to Jetson Thor hardware span, real-time capable (cumotion: 2–5 ms path planning), ROS 2 Lyrical + Ubuntu 24.04 compatible. Vendor-neutral GPU-accelerated memory transport interface contributed upstream to OSRA (CUDA as reference implementation)
- **Competes with**: Standard ROS 2 perception stack — on latency and throughput via GPU acceleration
- **Complements**: ROS 2 (extends, not replaces), Jetson (target hardware), Isaac Sim (sim-to-real), NemoClaw/Nemotron (agentic orchestration via AgenticROS)
- **Openness**: `OSS-single-vendor`
- **Lock-in vectors**: Jetson/NVIDIA GPU required for acceleration benefits; contributed upstream GPU transport uses CUDA as reference, potentially entrenching CUDA as de facto standard
- **Source**: [Isaac ROS](https://developer.nvidia.com/isaac-ros), [GitHub](https://github.com/NVIDIA-ISAAC-ROS)

#### GR00T N1

- **What it does**: Open VLA foundation model for humanoid robots with dual-system architecture — System 1 (fast reactive control) + System 2 (deliberative reasoning via VLM).
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Cross-embodiment transfer, bimanual manipulation, dual-system architecture, pre-trained on diverse robot data
- **Key features (non-functional)**: Adopted by 1X, Agility, Figure AI, Boston Dynamics, Unitree, Sanctuary AI. Isaac GR00T Reference Humanoid Robot (GTC Taipei, Jun 2026): first open humanoid reference design combining Unitree H2 Plus + Sharpa Wave tactile hands + Jetson AGX Thor T5000 (Blackwell, 2070 FP4 TFLOPS). Partners: Ai2, ETH Zurich, Stanford, UCSD. Available from Unitree late 2026
- **Competes with**: pi0/pi0.5, Gemini Robotics, GEN-1.5 — on generalist robot control
- **Complements**: Isaac Sim (training), Cosmos (synthetic data), Jetson (deployment)
- **Openness**: `OSS-single-vendor`
- **Lock-in vectors**: Optimized for Jetson deployment, NVIDIA training infrastructure
- **Source**: [GR00T](https://developer.nvidia.com/groot), [Reference Robot](https://nvidianews.nvidia.com/news/nvidia-open-humanoid-robot-reference-design)

#### Omniverse

- **What it does**: Platform for building and operating digital twins — connects 3D design tools, simulation, and AI in a shared virtual environment using USD (Universal Scene Description).
- **Building blocks covered**: [Digital Twin Runtime](building-blocks.md#digital-twin-runtime), [Simulation Engines](building-blocks.md#simulation-engines)
- **Key features (functional)**: USD-based interoperability, real-time collaboration, physically accurate rendering, digital twin orchestration, connector ecosystem. NuRec libraries add RTX ray-traced 3D Gaussian splatting for large-scale world reconstruction from sensor data. New MJCF-to-OpenUSD SDKs enable interop for 250K+ MuJoCo developers. NuRec integrated into CARLA (150K+ developers), Foretellix AV toolchain, and Isaac Sim 5.0
- **Key features (non-functional)**: Cloud and on-prem deployment, multi-GPU scaling. DGX Cloud on Azure Marketplace for streaming OpenUSD/RTX at scale
- **Competes with**: Siemens Xcelerator, Eclipse Ditto — on industrial digital twin capability
- **Complements**: Isaac Sim (robot simulation layer), Cosmos (world model integration), PhysicsNeMo (physics ML)
- **Openness**: `Proprietary` (free tier available)
- **Lock-in vectors**: NVIDIA GPU required, USD format dependency, connector ecosystem
- **Source**: [Omniverse](https://www.nvidia.com/en-us/omniverse/)

#### Jetson

- **What it does**: Edge AI computing platform for deploying AI models on robots, autonomous machines, and IoT devices. Now a four-tier Blackwell-based family (Thor T2000–T5000) succeeding the Ampere-based Orin generation.
- **Building blocks covered**: [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime)
- **Key features (functional)**: TensorRT optimization, CUDA acceleration, JetPack 7.2.1 SDK, container support, Jetson Agent Skills (open-source AI-assisted BSP customization and memory optimization), NemoClaw blueprints for agentic orchestration
- **Key features (non-functional)**: 40–130W power range across tiers. Thor T3000 (865 FP4 TFLOPS, 32GB, 273 GB/s, 25GbE, ~70W) replaces AGX Orin; T2000 (400 FP4 TFLOPS, 16GB, 137 GB/s, 2×10GbE, ~40W) replaces Orin NX. All tiers share Blackwell GPU, Neoverse V3AE CPU, PCIe Gen5. IGX T3000 variant adds NVIDIA Halos for Robotics (functional safety). T3000/T2000 ship Q1 2027; T4000/T5000 shipping now. Not pin-compatible with Orin — new carrier boards required
- **Competes with**: Qualcomm RB series, Intel/Mobileye EyeQ — on edge AI performance
- **Complements**: Isaac ROS (middleware), GR00T (model deployment), Isaac Sim (sim-to-real target), Cosmos 3 Edge (4B on-device world model)
- **Openness**: `Proprietary` (JetPack SDK free, Jetson Agent Skills open-source)
- **Lock-in vectors**: NVIDIA-only hardware, CUDA dependency, TensorRT model format, Thor not pin-compatible with Orin (carrier board lock-in)
- **Source**: [Jetson Thor](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-thor/), [Jetson Agent Skills](https://github.com/NVIDIA-AI-IOT/jetson-device-skills)
- **Reference**: [Jetson Thor Family Analysis](../deliverables/references/nvidia-jetson-family.md)

#### PhysicsNeMo

- **What it does**: Framework for building physics-informed neural network models — surrogate models that approximate physical simulations orders of magnitude faster.
- **Building blocks covered**: [Physics-Informed ML Frameworks](building-blocks.md#physics-informed-ml-frameworks)
- **Key features (functional)**: PDE solvers, mesh-based models, Fourier Neural Operators, physics-informed loss functions
- **Key features (non-functional)**: Multi-GPU training, Omniverse integration
- **Competes with**: JAX-based physics simulators, custom PINN implementations — on ease of use and scale
- **Complements**: Omniverse (digital twin physics), Isaac Sim (simulation fidelity)
- **Openness**: `OSS-single-vendor`
- **Lock-in vectors**: NVIDIA GPU required, integration with NVIDIA stack
- **Source**: [PhysicsNeMo](https://developer.nvidia.com/physicsnemo), [GitHub](https://github.com/NVIDIA/physicsnemo)

#### NVIDIA AI Enterprise (NVAIE)

NVAIE is NVIDIA's end-to-end enterprise AI software platform, licensed per-GPU ($4,500/GPU/year, or bundled with H100/B200 purchases). Two layers:

- **Infrastructure Layer**: GPU Operator, Network Operator, NIM Operator, Run:ai (self-hosted + SaaS), Container Toolkit, GPU drivers, vGPU
- **Application Layer**: NIM (inference microservices), NeMo (Customizer, Evaluator, Guardrails), Omniverse, Cosmos WFMs, Isaac Sim/Lab, GR00T, Blueprints

- **Sources**: [NVAIE Software Stack](https://docs.nvidia.com/ai-enterprise/reference-architecture/latest/software-stack.html), [NVAIE Components](https://docs.nvidia.com/ai-enterprise/release-4/4.4/overview/whats-included.html), [NIM on OpenShift AI](https://developers.redhat.com/articles/2025/03/26/generative-ai-nvidia-nim-openshift-ai), [NIM Operator 3.0](https://developer.nvidia.com/blog/deploy-scalable-ai-inference-with-nvidia-nim-operator-3-0-0/)

**Implied reference architecture**: Full vertical integration from silicon (Jetson) through simulation (Isaac Sim/Omniverse) to foundation models (Cosmos/GR00T). Envisions a loop: Cosmos generates synthetic data, Isaac Sim provides simulation, GR00T trains robot policies, Jetson deploys at the edge, and Omniverse orchestrates digital twins. PhysicsNeMo handles physics-informed components. Every layer is GPU-accelerated and optimized for NVIDIA hardware.

Now validated via a concrete **[End-to-End Reference Robotics Workflow](https://docs.nvidia.com/learning/physical-ai/gr00t-e2e-workflow/latest/index.html)** (Unitree G1 + Jetson Thor, tabletop pick-and-place). Five stages: (1) teleoperation via Isaac Teleop/AGILE, (2) data collection (HDF5 in sim, MCAP on real robot), (3) conversion to LeRobot format, (4) GR00T 1.7 VLA post-training (2–4 hours), (5) LEAPP export → Isaac ROS Deploy → Jetson Thor. Sim and real paths are fully decoupled — each completable independently in 3–6 hours. Notable: adopts HuggingFace's LeRobot data format (open ecosystem alignment at the data layer) while keeping Isaac Lab-Arena, GR00T, and Jetson as the proprietary integration surface. Cosmos is not used in this workflow.

- **Source**: [NVIDIA Physical AI Platform](https://www.nvidia.com/en-us/ai/), [E2E Workflow](https://docs.nvidia.com/learning/physical-ai/gr00t-e2e-workflow/latest/index.html)

**Platform relevance**:

- **Partnership surface**: Middleware layer (Isaac ROS extends ROS2), simulation engines and models as workloads, GPU telemetry (DCGM), edge hardware (Jetson/IGX) — areas where NVIDIA complements without overlapping
- **Competitive surface**: Several NVAIE components target the same platform functions as existing enterprise Kubernetes AI stacks (inference serving, GPU scheduling, training orchestration, model routing)
- **What they need from a platform**: Standards-based interoperability beyond their ecosystem, fleet-level orchestration, safety certification frameworks, vendor-neutral model serving

---

### Meta AI (FAIR)

**Type**: `Big Tech`
**About**: Largest contributor to the JEPA ecosystem, having developed the full progression from I-JEPA to V-JEPA 2 and VL-JEPA. Post-LeCun departure (Jan 2026), Meta continues physical AI investment through Meta Superintelligence Labs and Meta Robotics Studio. Acquired Assured Robot Intelligence (ARI) in May 2026 for learning-based robot control.

**Solutions**:

#### V-JEPA Family

- **What it does**: Self-supervised video representation learning via joint-embedding predictive architecture — learns visual representations by predicting masked spatiotemporal regions in latent space rather than pixel space.
- **Building blocks covered**: [Latent World Models](building-blocks.md#latent-world-models)
- **Key features (functional)**: I-JEPA (images), V-JEPA (video), V-JEPA 2 (world model with planning), V-JEPA 2.1 (improved), VL-JEPA (vision-language)
- **Key features (non-functional)**: Open-weight models, Apache 2.0 license
- **Competes with**: VideoMAE, Cosmos latent models — on self-supervised video understanding
- **Complements**: EB-JEPA (energy-based training), downstream VLA models
- **Openness**: `OSS-single-vendor`
- **Lock-in vectors**: Minimal — open weights and code, standard PyTorch
- **Source**: [GitHub](https://github.com/facebookresearch)

#### EB-JEPA

- **What it does**: Energy-based training library for JEPA architectures — provides energy-based model primitives and training loops as an alternative to the EMA teacher-student paradigm.
- **Building blocks covered**: [Latent World Models](building-blocks.md#latent-world-models)
- **Key features (functional)**: Energy-based training, VICReg integration, configurable architectures
- **Key features (non-functional)**: Open-source, PyTorch-based
- **Competes with**: Standard SSL frameworks (DINO, MAE) — on JEPA-specific training
- **Complements**: V-JEPA family (shared architecture), downstream policy models
- **Openness**: `OSS-single-vendor`
- **Lock-in vectors**: Minimal
- **Source**: [GitHub](https://github.com/facebookresearch)

**Implied reference architecture**: JEPA as the perception backbone — V-JEPA learns world representations, VL-JEPA adds language grounding, and downstream models consume these representations for planning and action. Meta envisions JEPA replacing contrastive and generative pretraining for physical AI. Post-ARI acquisition, expects to connect JEPA representations to learned robot control.

**Platform relevance**:

- **Partnership surface**: JEPA models as perception building blocks, integration with robot middleware and simulation
- **Competitive surface**: Limited — Meta's focus is research and open-source, not commercial platforms
- **What they need from a platform**: Deployment infrastructure for JEPA models, integration with robot hardware, sim-to-real pipelines

---

### Google DeepMind

**Type**: `Big Tech`
**About**: Leading AI research lab (Alphabet) with multiple world-model-adjacent efforts spanning interactive world models, robotics foundation models, and physics engines. Gemini Omni (May 2026) fuses reasoning, video generation, and world simulation into a unified multimodal model explicitly positioned as a world model. Launched the Robotics Accelerator for EMEA (Jun-Sep 2026) — equity-free program for 15 early-stage European robotics startups with access to Gemini Robotics models, up to $350K in Google Cloud credits, and mentorship. Signals intent to build a robotics startup ecosystem around Gemini.

**Solutions**:

#### Gemini Robotics

- **What it does**: VLA foundation model for robot control — translates visual observations and language instructions into robot actions with embodied reasoning capabilities.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Gemini Robotics 2 (Jul 2026, whole body intelligence), Gemini Robotics-ER 2 (Jul 2026, video understanding + task orchestration + multi-robot collaboration), Gemini Robotics 1.5/On-Device (VLA), action chunking for high-frequency control, cross-embodiment (ALOHA 2, Franka, Apptronik Apollo)
- **Key features (non-functional)**: Cloud: ~250ms latency, 50Hz via action chunking; On-Device: <10ms inference, learns from 50 demos, cross-embodiment transfer. Gemini Robotics 2 adds whole-body locomotion+manipulation; ER 2 adds multi-robot coordination and video understanding for task planning
- **Competes with**: GR00T N1, pi0/pi0.5, GEN-1.5 — on generalist robot control
- **Complements**: Gemini Omni (reasoning backbone), Newton (physics simulation)
- **Openness**: `Proprietary` (API access)
- **Lock-in vectors**: Google Cloud dependency, Gemini API, proprietary model
- **Source**: [Gemini Robotics](https://deepmind.google/models/gemini-robotics/)

#### Genie 3

- **What it does**: Interactive world model generating playable 720p/24fps environments from text or image prompts — learns physics and dynamics from video data.
- **Building blocks covered**: [Video Generation / Prediction Models](building-blocks.md#video-generation--prediction-models), [Simulation Engines](building-blocks.md#simulation-engines)
- **Key features (functional)**: Interactive generation (responds to actions), 720p resolution, 24fps, physics-aware generation
- **Key features (non-functional)**: Prompt-driven world creation
- **Competes with**: Cosmos, Sora — on interactive world simulation
- **Complements**: Gemini Robotics (training environments), Gemini Omni (unified model)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Google Cloud, no open weights
- **Source**: [DeepMind Research](https://deepmind.google/research/)

#### Newton

- **What it does**: Physics engine co-developed with NVIDIA and Disney Research — aims to provide differentiable physics simulation for training and evaluating world models.
- **Building blocks covered**: [Simulation Engines](building-blocks.md#simulation-engines), [Physics-Informed ML Frameworks](building-blocks.md#physics-informed-ml-frameworks)
- **Key features (functional)**: Differentiable physics, multi-body dynamics, contact simulation
- **Key features (non-functional)**: (to be populated)
- **Competes with**: MuJoCo, PhysX, Genesis World — on differentiable physics simulation
- **Complements**: Genie 3 (physics backbone), Gemini Robotics (sim-to-real)
- **Openness**: (to be populated)
- **Lock-in vectors**: (to be populated)
- **Source**: [DeepMind](https://deepmind.google/research/)

**Implied reference architecture**: Gemini as universal backbone — Gemini Omni provides multimodal reasoning, Genie 3 generates interactive environments for training, Newton handles physics, and Gemini Robotics translates it all into robot actions. Envisions a single model family spanning language, vision, simulation, and control.

**Platform relevance**:

- **Partnership surface**: Newton physics engine (potential open collaboration), Gemini Robotics-ER for industrial inspection
- **Competitive surface**: Full-stack AI platform ambition overlaps broadly with any Physical AI platform
- **What they need from a platform**: Hardware-agnostic deployment (beyond Google Cloud), integration with diverse robot ecosystems, industrial certification

---

### Alibaba (Tongyi Lab)

**Type**: `Big Tech`
**About**: Alibaba's AI research unit Tongyi Lab entered the Physical AI space with the Qwen-Robot suite (June 2026) — a composable set of embodied intelligence models covering world modeling, manipulation, navigation, and agentic orchestration. Builds on the Qwen foundation model family. Pilot testing with Alibaba Cloud enterprise clients.

**Solutions**:

#### Qwen-RobotWorld

- **What it does**: Language-conditioned video world model predicting physically grounded future visual trajectories across manipulation, driving, navigation, and human-to-robot transfer. Uses natural language as the unified action interface.
- **Building blocks covered**: [Video Generation / Prediction Models](building-blocks.md#video-generation--prediction-models), [Latent World Models](building-blocks.md#latent-world-models)
- **Key features (functional)**: 60-layer double-stream MMDiT coupling frozen Qwen2.5-VL with video-VAE latents, 8.6M video-text corpus (200M+ frames, 20+ embodiments, 500+ action categories), progressive curriculum training
- **Key features (non-functional)**: 1st on EWMBench and DreamGen Bench, outperforms all open-source models on WorldModelBench and PBench
- **Competes with**: Cosmos (NVIDIA), Genie 3 (Google DeepMind), DreamZero — on video world models for robotics
- **Complements**: Qwen-RobotManip (VLA), Qwen-RobotNav (VLN), Qwen-RobotClaw (agent framework)
- **Openness**: (to be confirmed — technical report published, weights TBD)
- **Source**: [arXiv:2606.17030](https://arxiv.org/abs/2606.17030)

#### Qwen-RobotManip

- **What it does**: Generalist VLA model for robotic manipulation built on Qwen3.5-4B, with 80-dimensional unified action representation and relative perception for cross-hardware adaptation.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: 80-dim unified action representation, relative perception for cross-hardware transfer, dexterous manipulation
- **Key features (non-functional)**: Top 2 on RoboChallenge Table30 v1 benchmark (30 real-world tasks, 4 robot platforms)
- **Competes with**: pi0/pi0.5, GR00T N1, OpenVLA — on generalist VLA manipulation
- **Openness**: (to be confirmed)

#### Qwen-RobotNav

- **What it does**: Vision-language navigation model unifying instruction following, goal navigation, object tracking, and autonomous driving under controllable observation encoding and tool interfaces.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Competes with**: Gemini Robotics (navigation), specialized VLN models
- **Openness**: (to be confirmed)

#### Qwen-RobotClaw

- **What it does**: Robotic agent framework enabling Qwen VLM agents to invoke the Qwen-Robot Suite models as tools for physical world interaction, with context and memory management for long-horizon tasks.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Compositional model invocation via language, long-horizon task memory, tool-use interface connecting VLM reasoning to physical execution
- **Competes with**: Isaac Lab agent pipelines, custom VLA orchestration frameworks
- **Openness**: (to be confirmed)

**Implied reference architecture**: VLM-as-orchestrator pattern — general-purpose Qwen VLM reasons and plans, then invokes specialized robot models (world model, manipulation, navigation) as tools via RobotClaw. Distinct from monolithic VLA/WAM approaches. Deployed on Alibaba Cloud.

**Platform relevance**:

- **Partnership surface**: Full model suite needs deployment infrastructure, edge serving, cross-cloud portability
- **Competitive surface**: Alibaba Cloud as deployment platform competes with other cloud-based Physical AI offerings
- **What they need from a platform**: Hardware-agnostic deployment beyond Alibaba Cloud, integration with global robot ecosystems, industrial certification for Chinese-origin models

**Links**: [Qwen-Robot Blog](https://qwen.ai/blog?id=qwen-robotworld), [arXiv:2606.17030](https://arxiv.org/abs/2606.17030)

---

### Tesla

**Type**: `Big Tech`
**About**: Applies world model principles at production scale in its Full Self-Driving (FSD) system. Not a standalone world model product, but the largest-scale deployment of world-model-based prediction in production vehicles.

**Solutions**:

#### Full Self-Driving (FSD)

- **What it does**: End-to-end autonomous driving system using Occupancy Networks 2.0 — 3D voxel-based prediction of future occupancy states as a core world model component.
- **Building blocks covered**: [Latent World Models](building-blocks.md#latent-world-models), [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime)
- **Key features (functional)**: 3D occupancy prediction, end-to-end learned driving, temporal future prediction
- **Key features (non-functional)**: FSD v14 has 10x more parameters than v13; deployed on millions of production vehicles
- **Competes with**: Waymo, GAIA series — on autonomous driving world models
- **Complements**: (fully vertically integrated)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Tesla hardware only, fully closed system
- **Source**: [Tesla AI](https://www.tesla.com/AI)

**Implied reference architecture**: Fully vertical — custom silicon (HW4/5), custom inference stack, custom data engine (fleet-collected video), custom world model (Occupancy Networks), custom planner. No external dependencies or integration points by design.

**Platform relevance**:

- **Partnership surface**: Minimal — Tesla does not partner on AI stack
- **Competitive surface**: Autonomous driving world models
- **What they need from a platform**: Nothing — fully self-contained. Relevant as a benchmark for what production-scale world model deployment looks like.

---

### Siemens

**Type**: `Big Tech`
**About**: Industrial conglomerate building "autonomous digital twins" — AI-driven simulations that optimize manufacturing in real time. Partnership with NVIDIA (CES 2026) to create an "Industrial AI Operating System." First AI-driven adaptive factory in Erlangen, 2026.

**Solutions**:

#### Xcelerator

- **What it does**: Open digital business platform for industrial digital twins — connects IoT data, simulation, and AI for manufacturing optimization, predictive maintenance, and autonomous operations.
- **Building blocks covered**: [Digital Twin Runtime](building-blocks.md#digital-twin-runtime), [Simulation Engines](building-blocks.md#simulation-engines)
- **Key features (functional)**: Industrial IoT integration, CAD/PLM tools, simulation (Simcenter), low-code automation, PepsiCo digital twin reference case
- **Key features (non-functional)**: Cloud and on-prem, industrial-grade reliability
- **Competes with**: Omniverse (digital twins), Eclipse Ditto (open-source), PTC ThingWorx — on industrial digital twin capability
- **Complements**: NVIDIA Omniverse (rendering/physics via partnership), PhysicsNeMo (physics ML)
- **Openness**: `Proprietary` (marketplace with partner apps)
- **Lock-in vectors**: Siemens tool ecosystem (NX, Teamcenter), proprietary data formats, Siemens Cloud
- **Source**: [Xcelerator](https://xcelerator.siemens.com)

**Implied reference architecture**: Industrial AI Operating System built on Xcelerator + NVIDIA Omniverse. Siemens provides domain expertise (manufacturing processes, PLM, MES), NVIDIA provides GPU-accelerated simulation and AI. Digital twins feed autonomous control loops for factory optimization.

**Platform relevance**:

- **Partnership surface**: Industrial domain expertise, manufacturing process knowledge, OT integration
- **Competitive surface**: Industrial digital twins, factory automation AI
- **What they need from a platform**: AI model management for industrial models, safety/certification frameworks, cross-vendor interoperability

---

### Schneider Electric

**Type**: `Big Tech`
**About**: Energy management and industrial automation company deploying AI-driven digital twins for autonomous industrial operations. Targets 80% operational autonomy by 2030 across energy and chemicals verticals.

**Solutions**:

#### EcoStruxure

- **What it does**: IoT-enabled platform for energy management and industrial automation — integrates connected products, edge control, and cloud analytics with AI-driven digital twins.
- **Building blocks covered**: [Digital Twin Runtime](building-blocks.md#digital-twin-runtime), [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime)
- **Key features (functional)**: AI factory power digital twin (with ETAP on Omniverse), generative AI co-pilot for automation engineering, energy optimization, predictive maintenance
- **Key features (non-functional)**: Industrial-grade, targets 80% operational autonomy by 2030
- **Competes with**: Siemens Xcelerator, Honeywell Forge — on industrial automation and energy management
- **Complements**: NVIDIA Omniverse (rendering/physics), ETAP (power systems)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Schneider hardware ecosystem, proprietary protocols, EcoStruxure platform dependency
- **Source**: [EcoStruxure](https://www.se.com/ww/en/work/campaign/innovation/overview.jsp)

**Implied reference architecture**: Connected products at the edge feeding data to EcoStruxure cloud, with AI digital twins for autonomous decision-making. NVIDIA Omniverse provides simulation backbone for power and process digital twins. Generative AI co-pilot assists human operators during transition to autonomous operations.

**Platform relevance**:

- **Partnership surface**: Energy/utilities domain expertise, OT integration, edge deployment
- **Competitive surface**: Industrial digital twins for energy and process industries
- **What they need from a platform**: AI model lifecycle management, cross-vendor digital twin interoperability, safety certification for autonomous operations

---

### Cognizant

**Type**: `Big Tech`
**About**: Major IT services company that launched a "Sovereign Physical AI Platform" targeting industrial OT/IT convergence. The platform introduces an "Intelligence Spine" connecting physical edge systems to an agentic reasoning layer, addressing the bottleneck where separate equipment makers lack shared operational context.

**Solutions**:

#### Sovereign Physical AI Platform

- **What it does**: Connects physical edge equipment to an agentic reasoning layer via an "Intelligence Spine" — provides shared operational context across disparate industrial equipment from different manufacturers.
- **Building blocks covered**: [Digital Twin Runtime](building-blocks.md#digital-twin-runtime), [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime)
- **Key features (functional)**: Intelligence Spine bridging physical edge to agentic reasoning, cross-equipment shared operational context, industrial OT/IT convergence
- **Key features (non-functional)**: Enterprise IT services integration, targets multi-vendor industrial environments
- **Competes with**: Siemens Xcelerator, Schneider EcoStruxure — on industrial AI platforms; differentiates on vendor-neutral OT/IT convergence
- **Complements**: Industrial equipment OEMs (provides the missing shared context layer)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Cognizant services dependency, proprietary Intelligence Spine architecture

**Implied reference architecture**: Intelligence Spine as middleware between heterogeneous physical edge equipment and cloud-based agentic AI. Eliminates the need for each equipment maker to build its own AI stack by providing shared operational context and reasoning across the factory floor.

**Platform relevance**:

- **Partnership surface**: OT/IT convergence layer could complement or compete with platform edge management; IT services channel for enterprise deployment
- **Competitive surface**: Industrial AI platform positioning overlaps with enterprise Physical AI platform ambitions
- **What they need from a platform**: Edge runtime for Intelligence Spine deployment, AI model management, integration with diverse industrial protocols

---

### AMD

**Type**: `Big Tech`
**About**: Semiconductor company entering Physical AI edge compute with a heterogeneous CPU+GPU+NPU+FPGA portfolio targeting robotics. Announced Ryzen AI Embedded X100 series and Kria AI SoM at Advancing AI 2026 (Jul 2026) — first direct challenge to NVIDIA Jetson in robotics edge compute. Positions a body-metaphor architecture: X100 Kria SoM as "brain," Versal AI Edge Gen 2 as "spine," Zynq UltraScale+ for "joints," Spartan UltraScale+ for "sensors." Projects Physical AI silicon market at $200B by 2035.

**Solutions**:

#### Ryzen AI Embedded X100 / Kria AI SoM

- **What it does**: Edge AI compute platform for robotics and industrial automation — single embedded SoC combining CPU, GPU, and NPU with unified memory, paired with Kria system-on-module and robotics carrier card with FPGA.
- **Building blocks covered**: [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime)
- **Key features (functional)**: Up to 16 Zen 5 CPU cores, 40 RDNA 3.5 GPU CUs, 50 TOPS XDNA 2 NPU, up to 128 GB LPDDR5x unified memory. Kria AI Robotics Developer Platform combines SoM with FPGA carrier card and AMD Robotics Software Suite (ROCm + ROS 2). Deterministic control loop latency as low as 125 microseconds, AI inference under 92 ms on GPU. CUDA-to-ROCm migration tooling
- **Key features (non-functional)**: -40 to 105C operating range, 55W TDP, 10-year supply guarantee through 2037. Six SKUs including industrial-grade variants. SoMs from Congatec, iBase, IEI, Sapphire, Seavo. Sampling Jun 2026, mass production Q4 2026
- **Competes with**: NVIDIA Jetson Thor (T2000/T3000), Intel Core Ultra Embedded — on robotics edge AI compute. Claims up to 3x performance vs Intel Core Ultra Series 3 and Jetson T500 in specific workloads (e.g., medical ultrasound beamforming)
- **Complements**: ROS 2 (native support), AMD Versal/Zynq (real-time control tiers), Liquid AI (LFM deployment partner)
- **Openness**: `Proprietary` (ROCm is open-source; hardware and Kria platform are proprietary)
- **Lock-in vectors**: AMD hardware dependency, ROCm ecosystem (smaller than CUDA), FPGA carrier board design
- **Source**: [AMD Newsroom](https://newsroom.amd.com/news/aai-2026-kria-robotics-dev-platform/), [AMD Kria](https://www.amd.com/en/products/system-on-modules/kria/ai.html)

**Implied reference architecture**: Heterogeneous compute stack — X100 SoC for high-level AI reasoning (CPU+GPU+NPU), Versal AI Edge for mid-level sensor fusion and planning (FPGA+AI Engine), Zynq for real-time motor control, Spartan for sensor interfaces. Open software stack (Linux, ROCm, ROS 2, PyTorch, ONNX) differentiates from NVIDIA's CUDA-locked ecosystem.

**Platform relevance**:

- **Partnership surface**: ROCm as open GPU compute alternative to CUDA; ROS 2 native support; potential hardware platform for vendor-neutral Physical AI deployments. Liquid AI partnership signals LFM-on-AMD edge inference path
- **Competitive surface**: Direct Jetson competitor — offers an alternative for platform builders seeking to avoid NVIDIA hardware lock-in
- **What they need from a platform**: Software ecosystem depth to match CUDA/JetPack, model optimization tooling, fleet management integration

**Links**: [AMD Newsroom](https://newsroom.amd.com/news/aai-2026-kria-robotics-dev-platform/), [AMD Kria AI](https://www.amd.com/en/products/system-on-modules/kria/ai.html), [CNX Software](https://www.cnx-software.com/2026/07/24/amd-launches-ryzen-ai-embedded-x100-processors-kria-ai-som-and-physical-ai-robotics-developer-platform/)

---

### Amazon

**Type**: `Big Tech`
**About**: Largest deployer of warehouse robots globally (1M+ robots across 300+ fulfillment centers). Robotics AI is exclusively internal — no external robotics products or services. Reverse-acquihired [Covariant](#covariant-acquired-by-amazon-2024) (RFM-1, Pieter Abbeel) in Aug 2024 for ~$400M. Deprecated AWS RoboMaker (robotics cloud service) in 2024, signaling exit from robotics-as-a-service. Validates the warehouse automation use case at unprecedented scale but does not participate as a platform vendor or partner.

**Solutions**:

#### DeepFleet

- **What it does**: Generative AI foundation model for fleet coordination — predicts traffic patterns for mobile robot fleets, optimizes routing, reduces congestion. Trained on millions of hours of fulfillment center data.
- **Building blocks covered**: Fleet Management (internal)
- **Key features (functional)**: Real-time fleet coordination, traffic prediction, route optimization (~10% efficiency improvement)
- **Key features (non-functional)**: Operates across 1M+ robots in 300+ fulfillment centers
- **Openness**: `Proprietary`
- **Source**: [Amazon DeepFleet announcement](https://www.aboutamazon.com/news/operations/amazon-million-robots-ai-foundation-model)

#### Vulcan

- **What it does**: Dual-arm manipulation robot with tactile sensing ("sense of touch") for warehouse pick/stow tasks. AI-driven force feedback for handling items in tightly packed pods.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models) (internal)
- **Key features (functional)**: Tactile grasping, dual-arm coordination, ergonomic task offloading (top/bottom shelf access)
- **Key features (non-functional)**: Completed pilot, entering beta testing (2026)
- **Openness**: `Proprietary`
- **Source**: [Amazon Vulcan](https://www.aboutamazon.com/news/operations/amazon-vulcan-robot-pick-stow-touch)

**Implied reference architecture**: Captive fleet of 1M+ robots (Proteus, Hercules, Pegasus, Vulcan) coordinated by DeepFleet foundation model, with RFM-1/Covariant Brain technology for manipulation intelligence. All internal — no external platform exposure.

**Platform relevance**:

- **Partnership surface**: None for robotics. AWS remains relevant for general AI/ML (SageMaker, Bedrock) and as Intel Foundry customer (18A for AI Fabric chips)
- **Competitive surface**: None — Amazon's robotics is captive. Validates warehouse automation as the largest real-world Physical AI deployment
- **What they need from a platform**: Nothing external — Amazon builds its own infrastructure end-to-end

**Collaborations**: [Covariant](#covariant-acquired-by-amazon-2024) (acquihire), Rivr (acquired Mar 2026, last-mile delivery robots)

**Links**: [Amazon Robotics](https://www.aboutamazon.com/news/tag/robotics), [Amazon Science — Robotics](https://www.amazon.science/research-areas/robotics)

---

### AWS (Amazon Web Services)

**Type**: `Big Tech`
**About**: Amazon's $105B+ cloud division, distinct from Amazon Robotics (internal, captive). Positions as **horizontal compute substrate for Physical AI** — providing GPU training infrastructure, MaaS, edge runtimes, and digital twin services that partners' simulation engines and foundation models run on. Follows "infrastructure not application" pattern: builds no simulation engines or foundation models, instead partnering with NVIDIA, Physical Intelligence, and Hugging Face. Launched Strands Agents (Apache 2.0, May 2025) as open-source agent SDK, followed by experimental Strands Robots (Aug 2026) connecting agents to physical hardware via LeRobot and GR00T. Deprecated RoboMaker (Sep 2025) and IoT FleetWise (closing Apr 2027). Structures Physical AI story around six-capability reference architecture: Connect & Digitize → Store & Structure → Segment & Understand → Simulate/Train/Optimize → Deploy & Manage → Edge Inference.

**Solutions**:

#### SageMaker HyperPod

- **What it does**: Managed GPU cluster for distributed training on EKS. Auto-detects node failures, resumes from checkpoint. Used for VLA fine-tuning (π0), RL training (Isaac Lab), world model training (Cosmos).
- **Building blocks covered**: [Training Infrastructure](building-blocks.md#training-infrastructure)
- **Key features (functional)**: FSDP, DeepSpeed, NeMo integration; P5 (H100 × 8), P6 (B300 × 8), Trn2 instances
- **Key features (non-functional)**: K8s-native (EKS), auto-healing, ~20% premium over raw EC2
- **Openness**: `Proprietary` (managed service over OSS Kubernetes)

#### Amazon Bedrock

- **What it does**: Multi-provider MaaS — Claude, Llama, Titan, Mistral. Task planning for Physical AI via tool-use and function calling.
- **Building blocks covered**: [Model Serving](building-blocks.md#model-serving)
- **Key features (functional)**: Cross-region inference, guardrails, knowledge bases, agents
- **Key features (non-functional)**: Pay-per-token, multi-model routing
- **Openness**: `Proprietary`

#### Strands Agents + Strands Robots

- **What it does**: Open-source agent SDK (Python + TypeScript) with experimental robotics extension. Model-driven architecture — single `Agent(model, tools)` constructor. Robots extension adds `Robot()` class wrapping hardware config, LeRobot policies, GR00T VLA, MuJoCo sim, Zenoh mesh networking for multi-robot coordination.
- **Building blocks covered**: [Agentic Framework](building-blocks.md#agentic-framework)
- **Key features (functional)**: Multi-agent orchestration, edge-cloud System 1/System 2 split, hub-to-hardware workflow (sim → record → train → deploy), ROS 2 integration
- **Key features (non-functional)**: Apache 2.0, runs on any LLM backend (Bedrock, Ollama, llama.cpp). Robots: 166 GitHub stars (Sep 2026), experimental
- **Openness**: `OSS (single-vendor)` — Apache 2.0, AWS-maintained, no foundation governance

#### IoT Greengrass V2

- **What it does**: Edge runtime for ML inference on robots and industrial devices. Lambda-based local compute, OTA updates, fleet deployment.
- **Building blocks covered**: [Edge Runtime](building-blocks.md#edge-runtime)
- **Key features (functional)**: Component-based deployment, local Lambda execution, ML inference, MQTT bridge to IoT Core
- **Key features (non-functional)**: V1 sunset Jun 2026; V2 is current
- **Openness**: `Proprietary`

#### IoT TwinMaker

- **What it does**: Digital twin service — 3D scene composition, data connectors for industrial telemetry, Grafana visualization plugin.
- **Building blocks covered**: [Digital Twin Runtime](building-blocks.md#digital-twin-runtime)
- **Key features (functional)**: 3D scene editor, entity-component model, SiteWise + Timestream connectors
- **Key features (non-functional)**: Cloud-only, requires AWS IoT SiteWise for data ingestion
- **Openness**: `Proprietary` (Grafana plugin uses OSS Grafana)

**Implied reference architecture**: Six-layer Physical AI stack — (1) IoT SiteWise/Core/Kinesis for data ingestion, (2) S3/Timestream/Glue for storage, (3) Bedrock VLMs for understanding, (4) SageMaker HyperPod + partner engines (Isaac Sim, MuJoCo) for training, (5) EKS + Bedrock AgentCore for deployment, (6) Greengrass V2 for edge inference. Strands Agents provides the agentic orchestration layer across tiers.

**Platform relevance**:

- **Partnership surface**: Joint customers run OpenShift on EC2. SageMaker HyperPod EKS validates K8s for GPU training (supports OpenShift AI positioning). Strands Agents (Apache 2.0) could integrate with Red Hat's agentic stack (Kagenti + OpenShell)
- **Competitive surface**: EKS vs OpenShift (application runtime), Amazon Linux vs RHEL (OS), Bedrock vs self-managed inference, Greengrass vs MicroShift (edge)
- **What they need from a platform**: Enterprise hybrid/multi-cloud deployment (their gap), real-time edge OS (Greengrass is not RT-capable), device management at scale

**Collaborations**: NVIDIA (Isaac Sim on EC2, Cosmos on SageMaker), Physical Intelligence (π0 training), Hugging Face (LeRobot integration), Rockwell Automation (connected factory), Telexistence (convenience-store robots), Wayve (Trainium 2 training)

**Links**: [AWS Physical AI Blog](https://aws.amazon.com/blogs/physical-ai/), [Strands Agents](https://strandsagents.com/), [Strands Robots](https://github.com/strands-labs/robots), [Competitive profile](../../../deliverables/intel/companies/aws.md)

---

### Unity Technologies

**Type**: `Big Tech`
**About**: Publicly traded (NYSE: U, ~$2B annual revenue) real-time 3D engine company pivoting from games into industrial simulation, digital twins, and Physical AI. The same Unity engine powers both games and industrial applications — there is no separate "robotics engine." Unity's Physical AI strategy layers robotics-specific tooling (URDF import, sensor simulation, ROS 2 bridge) on the proprietary engine core via Unity Simulation Pro (Early Access Sep 2026), while open-sourcing integration libraries (ML-Agents, Perception, ROS-TCP-Connector) under Apache 2.0. Revenue is dominated by Grow Solutions (ads/monetization, 71%), with Industry/Create as a secondary revenue stream. Weathered a major trust crisis (Runtime Fee controversy, 2023) and leadership change (Matt Bromberg, ex-Zynga COO, replaced Riccitiello). Weta Digital acquisition ($1.63B, 2021) effectively unwound in 2023.

**Solutions**:

#### Unity Engine + Simulation Pro

- **What it does**: Real-time 3D simulation platform for robotics. Simulation Pro adds URDF import, sensor simulation (LiDAR, camera, IMU), ROS 2 bridge, and headless Linux builds for cloud-scale parallel simulation.
- **Building blocks covered**: [Simulation Engines](building-blocks.md#simulation-engines), [Digital Twin Runtime](building-blocks.md#digital-twin-runtime)
- **Key features (functional)**: PhysX physics, cross-platform rendering (OpenGL/Vulkan/DirectX/Metal), CAD import (Pixyz), PLC/OPC UA/MQTT connectivity, VFX Graph for weather simulation
- **Key features (non-functional)**: 6.5M+ creators, massive Asset Store ecosystem (~100M assets), cross-platform deployment (desktop, mobile, XR, WebGL)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary engine core; IDAO usage-based fee for Industry customers (2026); Pixyz CAD import proprietary
- **Source**: [Unity Robotics](https://unity.com/solutions/robotics), [Simulation Pro Early Access](https://unity.com/blog/unity-simulation-pro-early-access)

#### Unity ML-Agents

- **What it does**: PyTorch-based RL and imitation learning toolkit. Turns Unity scenes into Gymnasium-compatible training environments for robot policy training.
- **Building blocks covered**: [Post-Training Pipeline](building-blocks.md#post-training--fine-tuning-pipeline)
- **Key features (functional)**: PPO, SAC, GAIL, curriculum learning, self-play, multi-agent training
- **Key features (non-functional)**: Release 22 (current), Sentis integration for ONNX inference
- **Openness**: `OSS-single-vendor` (Apache 2.0; Unity CLA required)
- **Lock-in vectors**: Requires Unity Engine to run; training environments not portable to other engines
- **Source**: [GitHub](https://github.com/unity-technologies/ml-agents)

#### Unity Perception

- **What it does**: Synthetic data generation — bounding boxes, segmentation masks, depth maps with domain randomization for training data at scale.
- **Building blocks covered**: [Sim-to-Real Transfer Pipeline](building-blocks.md#sim-to-real-transfer-pipeline)
- **Key features (functional)**: Randomization of lighting, placement, textures; labeler pipeline; scenario execution
- **Key features (non-functional)**: Apache 2.0, integrates with Unity Perception Stats for analysis
- **Openness**: `OSS-single-vendor` (Apache 2.0)
- **Lock-in vectors**: Requires Unity Engine for scene rendering
- **Source**: [GitHub](https://github.com/Unity-Technologies/com.unity.perception)

#### Unity Sentis

- **What it does**: On-device ONNX model inference within Unity runtime. Runs pre-trained models for object recognition, pathfinding, robot motion without cloud.
- **Building blocks covered**: [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime)
- **Key features (functional)**: ONNX standard support, CPU/GPU inference, no cloud dependency
- **Key features (non-functional)**: Replaced deprecated Barracuda backend
- **Openness**: `Proprietary` (Unity package license)
- **Lock-in vectors**: Tied to Unity runtime; cannot serve models outside Unity scenes

**Implied reference architecture**: Robotics teams build simulation environments in Unity Engine, import robot models via URDF, simulate sensors (LiDAR, camera, IMU), connect to ROS 2, generate synthetic training data via Perception, train policies via ML-Agents, and deploy on-device inference via Sentis. Virtual commissioning connects PLC controllers to Unity digital twins via OPC UA/MQTT. All production use requires proprietary Unity Industry license.

**Platform relevance**:

- **Partnership surface**: Minimal — Unity's headless Linux simulation builds could run on OpenShift as GPU workloads, but no formal partnership exists. OSS tooling (ML-Agents, Perception) is interesting but tightly coupled to proprietary engine
- **Competitive surface**: None — Unity operates at the simulation/application layer, not platform infrastructure. No container platform, no OS, no model serving
- **What they need from a platform**: GPU scheduling and compute infrastructure for headless parallel simulation at scale. Unity builds are standard Linux processes — natural fit for OpenShift AI scheduling, if Unity gains industrial traction

**Collaborations**: SpiraTec (virtual commissioning), TIER IV/Autoware Foundation (AWSIM open-source AV simulator), Seiko Epson (robot simulator), Medtronic (surgical robot digital twin), KITECH (synthetic data for manufacturing), SEW-EURODRIVE (PLC validation)

**Links**: [Website](https://unity.com/), [Robotics](https://unity.com/solutions/robotics), [Industry](https://unity.com/industry), [GitHub](https://github.com/Unity-Technologies), [Investor Relations](https://investors.unity.com/)

---

## Startups

*Venture-backed companies building Physical AI products*

### AMI Labs

**Type**: `Startup`
**Stage/Scale**: Seed — $1.03B raised (March 2026) at $3.5B pre-money valuation (largest European seed round ever)
**About**: Paris-based startup founded by [Yann LeCun](#yann-lecun) (Chairman) in Jan 2026 after leaving Meta FAIR. Building JEPA-based world models for industrial, robotic, and healthcare applications as an alternative to the LLM paradigm. Offices in Paris, New York, Montreal, and Singapore.

**Key People**: Alex LeBrun (CEO), Laurent Solly (COO, ex-Meta VP Europe), Saining Xie (Chief Science Officer), Pascale Fung (Chief Research & Innovation Officer), Michael Rabbat (VP World Models)

**Focus Areas**: World models, JEPA, autonomous machine intelligence, robotics, industrial AI, healthcare

**Key Work**: Founded Jan 2026; focused on JEPA-based world models for Physical AI

**Collaborations**: NVIDIA (investor), Samsung (investor), Toyota Ventures (investor), Bezos Expeditions (investor)

**Platform relevance**:

- **Partnership surface**: JEPA world models as perception building blocks, potential early adopter of platform infrastructure
- **Competitive surface**: Could build own platform if successful at scale
- **What they need from a platform**: Deployment infrastructure, robot middleware integration, industrial data pipelines

**Links**: [MIT Tech Review announcement](https://www.technologyreview.com/2026/01/22/1131661/yann-lecuns-new-venture-ami-labs/), [TechCrunch $1B raise](https://techcrunch.com/2026/03/09/yann-lecuns-ami-labs-raises-1-03-billion-to-build-world-models/)

---

### Physical Intelligence (pi)

**Type**: `Startup`
**Stage/Scale**: $1B+ raised; reportedly raising $1B at $11B valuation (spring 2026). Investors: Bezos Expeditions, Khosla Ventures, Thrive Capital, Founders Fund, OpenAI Fund
**About**: Robotics foundation model company building vision-language-action (VLA) models for general-purpose robot manipulation. Co-founded by [Sergey Levine](#sergey-levine), [Chelsea Finn](#chelsea-finn), and Lachy Groom (ex-Stripe). ~80 employees; reportedly blown through their 5-10 year roadmap in 18 months. pi0/pi0.5 are policy models (not dynamics predictors) that represent a key consumer of world model outputs. pi0.5 (Apr 2026) claims first cross-embodiment generalization without per-robot fine-tuning. pi0.7 enables zero-shot task generalization to untrained tasks. Anthropic and PI held acquisition talks in spring 2026 (The Information, Jul 2026); PI CEO Karol Hausman denied the reports. OpenAI is an investor in PI, making it a stakeholder in a company its chief rival reportedly sought to acquire — a signal of how contested the Physical AI talent and model layer has become.

**Solutions**:

#### pi0 / pi0.5 / pi0.7

- **What it does**: VLA foundation models that translate visual observations and language instructions into dexterous robot actions. pi0.5 enables open-world generalization.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Cross-embodiment transfer, bimanual manipulation, open-world generalization (pi0.5), multi-task learning, MEM (multi-scale embodied memory for 10+ min tasks), RL Token for online RL fine-tuning
- **Key features (non-functional)**: 50Hz action generation via flow matching, trained on 10K+ hours robot data across 7 platforms
- **Competes with**: GR00T N1, Gemini Robotics, GEN-1.5 — on generalist robot policy
- **Complements**: World models (upstream perception), simulation platforms (training)
- **Openness**: `OSS-single-vendor` (via OpenPI)
- **Lock-in vectors**: Minimal — open-source release via OpenPI
- **Source**: [Website](https://www.physicalintelligence.company), [GitHub (OpenPI)](https://github.com/Physical-Intelligence/openpi)

**Platform relevance**:

- **Partnership surface**: VLA models as policy layer, OpenPI as integration point
- **Competitive surface**: Minimal — focused on models, not platforms
- **What they need from a platform**: Sim-to-real pipelines, model serving, robot middleware integration

**Links**: [Website](https://www.physicalintelligence.company), [GitHub (OpenPI)](https://github.com/Physical-Intelligence/openpi)

---

### Wayve

**Type**: `Startup`
**Stage/Scale**: $1.5B raised
**About**: UK-based autonomous driving company that built the GAIA series of generative world models (GAIA-1/2/3, 9B-15B params) for AV development. Deploying robotaxi service with Uber/Nissan (Tokyo pilot, late 2026). [Yann LeCun](#yann-lecun) is an investor.

**Solutions**:

#### GAIA Series

- **What it does**: Generative world models for autonomous driving — generates realistic driving scenarios for training and evaluating end-to-end driving systems.
- **Building blocks covered**: [Video Generation / Prediction Models](building-blocks.md#video-generation--prediction-models), [Sim-to-Real Transfer Pipeline](building-blocks.md#sim-to-real-transfer-pipeline)
- **Key features (functional)**: GAIA-1 (2023), GAIA-2 (2024), GAIA-3 (Dec 2025, 15B params, driving system evaluation), controllable scenario generation
- **Key features (non-functional)**: 9B-15B parameters, purpose-built for AV evaluation
- **Competes with**: Cosmos, Genie 3 — on driving world simulation
- **Complements**: End-to-end driving policies (downstream consumer)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Wayve driving stack dependency
- **Source**: [Research](https://wayve.ai/thinking/)

**Collaborations**: Uber, Nissan (robotaxi deployment), [Yann LeCun](#yann-lecun) (investor)

**Links**: [Website](https://wayve.ai), [Research](https://wayve.ai/thinking/)

---

### SteerAI

**Type**: `Startup`
**Stage/Scale**: Seed — undisclosed funding. Founded 2024, Abu Dhabi, UAE. 37 employees (as of Jul 2026)
**About**: Autonomous vehicle technology for off-road defense and industrial applications. Launched by VentureOne (ATRC's commercialization arm) with technology from Technology Innovation Institute (TII). Retrofits standard military and industrial vehicles with CoreX autonomous driving system for unmapped, GNSS-denied environments (deserts, rocky terrain). Acting CEO Michael Sonderby (ex-BCG Digital Ventures, former Danish military officer).

**Solutions**:

#### CoreX Autonomous Driving System

- **What it does**: Modular hardware kit + AI software stack enabling autonomous operation of existing vehicle fleets in off-road environments without maps or GPS. Provides perception, localization, and decision-making for challenging terrain.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime)
- **Key features (functional)**: Vehicle-agnostic retrofit system, off-road navigation in unmapped environments, GNSS-denied operation, AI perception and decision-making
- **Key features (non-functional)**: Deployed in UAE Land Forces trials (20 THeMIS UGVs via Milrem Robotics partnership), xRift purpose-built ATV platform
- **Competes with**: Waymo, Wayve — on autonomous driving, but focused on off-road defense/industrial vs on-road civilian
- **Complements**: Fleet management systems, edge computing platforms
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary CoreX system, TII technology dependency
- **Source**: [Website](https://steerai.ai/)

**Platform relevance**:

- **Partnership surface**: Off-road edge AI deployment use case; defense-oriented autonomy distinct from commercial robotics
- **Competitive surface**: Minimal — vertical application (defense AV), no platform ambitions disclosed
- **What they need from a platform**: Edge inference runtime, vehicle middleware, fleet orchestration

**Collaborations**: Milrem Robotics (UGV integration), UAE Land Forces (trials), Dell (edge hardware), AT&T (edge connectivity), Elistair (tethered drone integration for xRift)

**Links**: [Website](https://steerai.ai/), [UMEX 2026 xRift unveiling](https://steerai.ai/steerai-unveils-xrift-at-umex-new-autonomous-vehicle-brings-off-road-flexibility-to-the-gulf-region), [Milrem partnership](https://steerai.ai/milrem-robotics-partners-with-steerai.php)

---

### World Labs

**Type**: `Startup`
**Stage/Scale**: (to be researched)
**About**: Founded by [Fei-Fei Li](#fei-fei-li) to pursue "Spatial Intelligence" as the scaffolding for cognition. Targeting VFX pre-visualization, architectural design, and synthetic data generation for robot training.

**Solutions**:

#### Marble

- **What it does**: Reconstructs persistent 3D worlds from multimodal inputs (text, images, 360-degree panoramas) with human-AI co-creation via "Chisel" feature.
- **Building blocks covered**: [Simulation Engines](building-blocks.md#simulation-engines), [Video Generation / Prediction Models](building-blocks.md#video-generation--prediction-models)
- **Key features (functional)**: Multimodal 3D world reconstruction, persistent worlds, Chisel (interactive 3D editing by humans before AI visual fill)
- **Key features (non-functional)**: (to be populated)
- **Competes with**: Genie 3 — on 3D world generation from prompts
- **Complements**: Robot training pipelines (synthetic 3D data)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary model and platform
- **Source**: [Marble Blog](https://www.worldlabs.ai/blog/marble-world-model)

**Collaborations**: [Stanford](#stanford-svl--sail) (via [Fei-Fei Li](#fei-fei-li))

**Links**: [Website](https://www.worldlabs.ai/), [Marble Blog](https://www.worldlabs.ai/blog/marble-world-model)

---

### Figure AI

**Type**: `Startup`
**Stage/Scale**: $2.6B+ raised across three rounds. Valuation $39B (15x jump from $2.6B). Investors: Brookfield, Intel, NVIDIA, Qualcomm, Salesforce, T-Mobile, Microsoft, OpenAI
**About**: Humanoid robotics company building general-purpose humanoid robots (Figure 02, Figure 03) with in-house VLA models (Helix). BotQ factory producing 55 robots/week (Figure 03), 12K annual capacity. F.02 retired after BMW Spartanburg deployment (~1 year, 30K+ vehicles, 90K+ sheet metal parts loaded, 5mm precision, <2s cycle time). 350+ units produced with Helix AI. Figure 03 ($20K, Oct 2025) designed for home and enterprise deployment. BMW expanding deployment from Figure 02 to Figure 03 at Spartanburg plant (Jun 2026), validating the humanoid-in-manufacturing use case at scale.

**Solutions**:

#### Helix / Helix 02

- **What it does**: VLA foundation model with a three-tier "System 0/1/2" architecture for full-body humanoid control. System 2 (VLM, 7-9Hz) handles scene understanding and language; System 1 (visuomotor policy, 200Hz) translates perception to actions; System 0 (kilohertz-rate) provides learned balance and coordination.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Full-body humanoid control (walking + manipulation as one system), dual-robot coordination on shared tasks, dexterous manipulation (pill extraction, syringe dispensing), 1000+ hours human motion data for System 0
- **Key features (non-functional)**: System 1 at 200Hz, System 0 at kHz rates, 4-minute autonomous task sequences (dishwasher unload/reload) with no resets
- **Competes with**: pi0/pi0.5, GR00T N1, Gemini Robotics — on dexterous humanoid control
- **Complements**: Figure 03 hardware (embedded tactile sensing, palm cameras), NVIDIA Cosmos (training data)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Tightly coupled to Figure hardware (tactile sensing, palm cameras)
- **Source**: [Helix](https://www.figure.ai/helix), [Helix 02](https://www.figure.ai/news/helix-02)

**Platform relevance**:

- **Partnership surface**: Potential consumer of simulation and synthetic data pipelines; Figure 03 as hardware target for third-party policies
- **Competitive surface**: Vertically integrated (model + hardware + manufacturing) — limited platform play
- **What they need from a platform**: Sim-to-real pipelines, synthetic data at scale, edge deployment infrastructure

**Collaborations**: [NVIDIA](#nvidia) (Cosmos, GR00T N1 adopter)

**Links**: [Website](https://www.figure.ai/), [Helix](https://www.figure.ai/helix), [Helix 02](https://www.figure.ai/news/helix-02)

---

### Generalist AI

**Type**: `Startup`
**Stage/Scale**: $600M+ raised (Series B $400M + ~$200M extension, led by 8VC + Radical Ventures, Aug 2026). Valuation $3B (up from $2B)
**About**: Robotics foundation model company pursuing a "native embodied" approach — training directly on physical interaction data from wearable devices rather than internet images or teleoperation. Represents an alternative paradigm to VLAs (internet pretraining) and WAMs (video diffusion). GEN-1.5 (Aug 2026) demonstrates emergent one-shot in-context learning of physical tasks — the first credible GPT-3-style in-context learning for robot manipulation.

**Solutions**:

#### GEN-1.5

- **What it does**: Large multimodal embodied model with emergent one-shot and few-shot in-context learning of physical manipulation tasks. Successor to GEN-1, pretrained continuously for 8+ months on ~1.9M scenes from proprietary data engine (homes, warehouses, factories)
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Data Annotation & Curation for Physical AI](building-blocks.md#data-annotation--curation-for-physical-ai)
- **Key features (functional)**: One-shot in-context learning (59% avg success across 10 tasks from a single 3-12s video demo, zero gradient updates), few-shot gradient adaptation (83% avg success with 10 gradient steps on 5 min of data), 100 Hz action trajectories, 30s context/memory window, compositional generalization (chaining independent physical prompts), zero-shot sim-to-real transfer (no simulation data in pretraining), human-to-robot imitation (human demonstrates with own hands, robot reproduces), emergent novel tool use (banana as brush, dustpan for scooping), spontaneous bimanual coordination, self-correction, physical prompt engineering (drag-and-drop demo selection)
- **Key features (non-functional)**: No meta-learning architecture — capabilities emerged from scale alone (predictable scaling laws since GEN-0). Extreme one-step adaptation: 66.5% success with 1 gradient step on 1 min of data (weight change <0.15%). Architecture/parameter count undisclosed
- **Competes with**: pi0/pi0.5, GR00T N1, Gemini Robotics — on robot manipulation. Differentiates on data efficiency (one-shot learning) and native embodied training (not internet pretraining)
- **Complements**: Wearable data collection devices (data engine)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary data collection pipeline, closed model, no architecture details disclosed
- **Source**: [GEN-1.5 Blog](https://generalistai.com/blog/gen-1.5)

#### GEN-1

- **What it does**: Native embodied foundation model trained on 500K+ hours of human movement data captured via low-cost "data hands" (UMIs) for production manipulation tasks. Predecessor to GEN-1.5
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Data Annotation & Curation for Physical AI](building-blocks.md#data-annotation--curation-for-physical-ai)
- **Key features (functional)**: Native embodied training (not internet pretraining), wearable data collection, production manipulation
- **Key features (non-functional)**: 99% success rates on production tasks, 3x faster than SOTA (GEN-1, April 2026)
- **Competes with**: pi0/pi0.5, GR00T N1, Gemini Robotics — on robot manipulation
- **Complements**: Wearable data collection devices (data engine)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary data collection pipeline, closed model
- **Source**: [GEN-1 Blog](https://generalistai.com/blog/apr-02-2026-GEN-1)

**Links**: [Website](https://generalistai.com/), [GEN-1.5 Blog](https://generalistai.com/blog/gen-1.5), [GEN-1 Blog](https://generalistai.com/blog/apr-02-2026-GEN-1)

---

### Genesis AI

**Type**: `Startup`
**Stage/Scale**: Seed — $105M raised (one of the largest French seeds, matching Mistral's). Backers: Eclipse, Khosla Ventures, Bpifrance, Eric Schmidt, Daniela Rus, Vladlen Koltun
**About**: Full-stack robotics company building general-purpose robots with human-level physical manipulation. Founded Dec 2024 by Zhou Xian (PhD CMU) and Theophile Gervet (ex-Mistral). Offices in Paris, San Carlos CA, and London. Owns the full stack: foundation model (GENE), dexterous hands, simulation (Genesis World), and data engine (sensor gloves + egocentric video).

**Solutions**:

#### Genesis World

- **What it does**: Open-source multi-physics simulation platform with cross-platform compilation and path-traced rendering.
- **Building blocks covered**: [Simulation Engines](building-blocks.md#simulation-engines), [Sim-to-Real Transfer Pipeline](building-blocks.md#sim-to-real-transfer-pipeline)
- **Key features (functional)**: Multi-physics simulation, Quadrants compiler (CUDA, ROCm, Metal, Vulkan, x86/ARM64), Nyx renderer (path-traced, noise-free 1080p in <4ms)
- **Key features (non-functional)**: 29K GitHub stars, Apache 2.0 license, cross-platform
- **Competes with**: Isaac Sim, MuJoCo, Gazebo — on physics simulation for robotics
- **Complements**: GENE (training environment), robot hardware (sim-to-real)
- **Openness**: `OSS-single-vendor`
- **Lock-in vectors**: Minimal — Apache 2.0, cross-platform
- **Source**: [GitHub](https://github.com/Genesis-Embodied-AI)

#### GENE

- **What it does**: Flow-matching foundation model for dexterous manipulation — trained on proprietary data from sensor gloves and egocentric video.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: GENE-26.5 (May 2026): 20-step cooking, Rubik's Cube solving, lab automation
- **Key features (non-functional)**: Human-level manipulation benchmarks
- **Competes with**: pi0/pi0.5, GR00T N1, GEN-1.5 — on dexterous manipulation
- **Complements**: Genesis World (simulation training), custom dexterous hands (hardware)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary data pipeline, Genesis hardware ecosystem
- **Source**: [Blog](https://www.genesis.ai/blog/gene-26-5-advancing-robotic-manipulation-to-human-level)

**Links**: [Website](https://www.genesis.ai), [GitHub](https://github.com/Genesis-Embodied-AI)

---

### Periodic Labs

**Type**: `Startup`
**Stage/Scale**: Seed — $300M raised (Oct 2025). Led by Andreessen Horowitz; backed by Jeff Bezos, Eric Schmidt, Jeff Dean, NVentures
**About**: Building autonomous "AI scientists" — closed-loop self-driving laboratories where AI agents propose hypotheses, run physical experiments, and analyze results with minimal human intervention. Founders William Fedus and Ekin Dogus Cubuk cite contributions to ChatGPT, GNoME, and MatterGen.

**Focus Areas**: Autonomous science, self-driving labs, materials discovery, physical AI for scientific research

**Key Work**: AI scientist platform for materials discovery (high-temperature superconductors, chip designs)

**Links**: [Website](https://periodic.com/)

---

### Medra

**Type**: `Startup`
**Stage/Scale**: $52M raised
**About**: Building autonomous self-driving labs for drug discovery — integrating AI with robotic laboratory automation in closed-loop systems that design, execute, and learn from biological experiments.

**Focus Areas**: Autonomous drug discovery, self-driving labs, laboratory robotics, closed-loop experimentation

**Key Work**: Medra Platform (autonomous robotic system for biological experiments), Genentech partnership

**Collaborations**: Genentech (drug discovery partnership)

**Links**: [Website](https://www.medra.ai/)

---

### Robbyant (Ant Group)

**Type**: `Startup`
**Stage/Scale**: Division of Ant Group (Alibaba affiliate)
**About**: Embodied AI division of Ant Group building a six-model full-stack for embodied AI. The LingBot 2.0 family (July 2026) covers video-action models, VLAs, world models, spatial perception, vision, and video generation — the broadest open foundation model stack for robotics from a single vendor. Targets elderly care, medical assistance, and household deployment.

**Solutions**:

#### LingBot Family (2.0 stack, July 2026)

- **What it does**: Six-model embodied AI stack: LingBot-VA 2.0 (video-action foundation model), LingBot-VLA 2.0 (vision-language-action), LingBot-World 2.0 (interactive world model), LingBot-Depth 2.0 (spatial perception), LingBot-Vision (visual foundation model), LingBot-Video (video generation).
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Latent World Models](building-blocks.md#latent-world-models), [Video Generation / Prediction Models](building-blocks.md#video-generation--prediction-models)
- **Key features (functional)**: LingBot-VA 2.0 (native causal DiT, 150 Hz real-time inference, 20-shot generalization), LingBot-World 2.0 (interactive simulator, 1-hour playable world generation), LingBot-Depth 2.0 (spatial perception), LingBot-VLA 2.0 (outperforms GR00T N1.6)
- **Key features (non-functional)**: LingBot-VA 2.0: 92.9%/91.6% RoboTwin 2.0 Easy/Hard, 98.5% LIBERO, 150 Hz on single GPU (~24 GB VRAM); LingBot-World 2.0: 16 FPS, sub-second interaction latency
- **Competes with**: pi0/pi0.5/pi0.7, GR00T N1.7, DreamZero, Cosmos — across multiple building blocks
- **Complements**: LeRobot (LingBot-VA integrated as first-class policy in v0.6.0), vLLM-Omni community (targeted for serving integration)
- **Openness**: `OSS-single-vendor` (Apache-2.0; code + weights on GitHub/HuggingFace)
- **Lock-in vectors**: Ant Group ecosystem, single-vendor controlled
- **Source**: [GitHub](https://github.com/Robbyant), [LingBot-VA 2.0](https://github.com/Robbyant/lingbot-va), [LingBot-VLA 2.0](https://github.com/Robbyant/lingbot-vla-v2)

**Links**: [Website](https://technology.robbyant.com/), [GitHub](https://github.com/Robbyant)

---

### Skild AI

**Type**: `Startup`
**Stage/Scale**: Series B — $1.7B+ raised ($14.5M seed 2023, $300M Series A July 2024, $1.4B Series B Jan 2026). Valuation >$14B. Investors: SoftBank (lead), NVIDIA NVentures, Macquarie Capital, Bezos Expeditions, Lightspeed, Coatue
**About**: Building omni-bodied robotics foundation models — a single model that controls any robot form factor without prior knowledge of embodiment. Founded 2023 as CMU spinout. Offices in Pittsburgh, San Francisco, and Bengaluru. Hit $100M ARR 10 months after first commercial deployment (Aug 2026). NVIDIA collaboration on training infrastructure. S1 flagship model (Aug 2026) learns unseen 10-minute tasks from a single video demo without fine-tuning. Deployed with Foxconn on NVIDIA Blackwell assembly.

**Solutions**:

#### Skild Brain

- **What it does**: Omni-bodied robot foundation model pre-trained on large-scale simulation and internet video, post-trained with targeted real-world data. Controls quadrupeds, humanoids, tabletop arms, and mobile manipulators without embodiment-specific retraining.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Cross-embodiment generalization (zero/few-shot to new robot forms), spatial reasoning, real-time adaptation, internet-video affordance extraction (treats humans as "biological robots")
- **Key features (non-functional)**: Handles 1.5x body-weight payloads, 10x reduction in total cost of ownership ($4K-$15K vs $250K+ conventional)
- **Competes with**: pi0/pi0.5, GR00T N1, Gemini Robotics — on generalist cross-embodiment robot control
- **Complements**: NVIDIA Isaac Lab (simulation), Cosmos (data augmentation), Omniverse (rendering)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary model, NVIDIA infrastructure dependency
- **Source**: [Skild Brain Blog](https://www.skild.ai/blogs/building-the-general-purpose-robotic-brain)

#### S1

- **What it does**: Flagship foundation model that learns unseen multi-minute tasks from a single video demonstration — no fine-tuning or gradient updates required. Successor to Skild Brain with emergent one-shot task acquisition.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: One-shot learning from a single video demo (unseen 10-minute tasks), 66% success on unseen tasks (vs 9% language-conditioned baseline) at 100K hours training data, one demo equivalent to ~380 post-training episodes, no fine-tuning required
- **Key features (non-functional)**: Trained on 100K hours of data; NVIDIA collaboration on training infrastructure
- **Competes with**: GEN-1.5 (Generalist AI), pi0/pi0.5, GR00T N1 — on one-shot robot task learning. Closest comparison to GEN-1.5's emergent in-context learning
- **Complements**: Skild Brain (omni-bodied base), NVIDIA Cosmos (data augmentation), Foxconn (deployment partner)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary model, NVIDIA infrastructure dependency
- **Source**: [S1 Blog](https://skild.ai/blogs/s1)

Skild Brain and S1 deployed on Foxconn assembly lines building NVIDIA Blackwell GPU servers in Houston, TX. Partnership accelerates data flywheel — more tasks, more real-world data, smarter model. $100M ARR reached 10 months after first commercial deployment across warehousing, construction, and inspections.

**Implied reference architecture**: Software-only play — Skild Brain as a universal policy layer deployed on third-party robot hardware. Pre-training loop: simulation (Isaac Lab) + internet video → omni-bodied foundation model → post-training with customer-specific real-world data → deployment on customer robots.

**Platform relevance**:

- **Partnership surface**: Robot policy layer that needs deployment infrastructure, model serving, and sim-to-real pipelines
- **Competitive surface**: Minimal — focuses on brain, not platform or hardware
- **What they need from a platform**: Model hosting, edge deployment on diverse robot compute (not just Jetson), data pipelines for post-training

**Links**: [Website](https://www.skild.ai/), [NVIDIA Case Study](https://www.nvidia.com/en-us/case-studies/skild-ai/), [Foxconn deployment](https://technical.ly/entrepreneurship/pittsburgh-skild-ai-nvidia-foxconn-robotics-deployment/)

---

### 1X Technologies

**Type**: `Startup`
**Stage/Scale**: Series B — raised $125M (Jan 2025). Investors: EQT Ventures, Samsung Next, NVIDIA NVentures
**About**: Norwegian humanoid robotics company building household humanoid robots (NEO). Launched World Model Lab (June 2026) led by Sam Sinha (ex-Luma AI founding researcher). Distinctive approach: insists on force/action-consequence data paired with human-like embodiment rather than internet-pretrained VLAs. NEO factory opened in Hayward, CA — 58K sq ft, 200+ team, vertically integrated manufacturing. 10K+ home pre-orders for NEO; $20K outright or $499/month subscription. Deliveries expected end of 2026.

**Solutions**:

#### NEO

- **What it does**: Humanoid robot designed for household tasks (cleaning, laundry, basic meal prep) with full autonomy target.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: World-model-driven control (via World Model Lab), force/action-consequence learning, household task autonomy
- **Key features (non-functional)**: $20K price point (or $499/month subscription), NEO factory in Hayward CA (58K sq ft, 200+ team), 10K+ home pre-orders, deliveries expected end of 2026
- **Competes with**: Figure AI, Apptronik Apollo, Tesla Optimus, Unitree G1 — on household humanoid robotics
- **Complements**: NVIDIA GR00T N1 (adopter)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Vertically integrated hardware + software
- **Source**: [Website](https://www.1x.tech/)

**Platform relevance**:

- **Partnership surface**: World Model Lab may produce open research; robot hardware as deployment target
- **Competitive surface**: Vertically integrated — limited platform play
- **What they need from a platform**: Sim-to-real pipelines, world model training infrastructure, edge deployment

**Links**: [Website](https://www.1x.tech/), [Forbes (World Model Lab)](https://www.forbes.com/sites/johnkoetsier/2026/06/04/1x-launches-humanoid-robot-world-model-lab-you-cant-fine-tune-your-way-to-agi/)

---

### Unitree Robotics

**Type**: `Startup`
**Stage/Scale**: Shanghai STAR Market IPO (Aug 2026) — first pure-play humanoid IPO in mainland China. Raised ¥6.1B (~$905M). Shares surged 460% on day 1, then lost approximately half. FY2025: ~¥1.71B revenue (+335%), ~¥600M profit. Chinese firms led by Unitree account for >80% of global humanoid installations
**About**: Chinese robotics company building affordable quadruped and humanoid robots. G1 humanoid ($16K) and H2 Plus are volume leaders in humanoid production. 30K+ quadrupeds and 5,500+ humanoids shipped in 2025, targeting 20K in 2026. Over 40% revenue from outside China. G1 robots deployed at OpenAI, NVIDIA, Stanford, ETH Zurich, and top US academic institutions. Selected by NVIDIA as hardware partner for Isaac GR00T Reference Humanoid Robot — first open humanoid reference design combining H2 Plus + Sharpa tactile hands + Jetson AGX Thor. IPO earmarks ~$300M for AI model training over three years (VLA and WMA architectures). IPO review completed in 73 days — fastest since STAR Market pre-review mechanism. Televised autonomous kung fu routine (Feb 2026) and -47°C arctic endurance test demonstrated platform maturity.

**Solutions**:

#### G1 / H2 Plus

- **What it does**: Affordable humanoid robot platforms for research, education, and enterprise deployment.
- **Building blocks covered**: [Robot Hardware Platforms](building-blocks.md#robot-hardware-platforms)
- **Key features (functional)**: Full-body locomotion, standing jump 1.4m (exceeds own height), cold-weather autonomy (-47°C tested), kung fu-level dynamic motion
- **Key features (non-functional)**: G1 at $16K price point (130cm tall), H2 Plus as NVIDIA Isaac GR00T Reference Humanoid Robot base (available Oct 2026), 30K+ quadrupeds and 4K+ humanoids shipped since 2022. G1 deployed at OpenAI, NVIDIA, Stanford, ETH Zurich, UC San Diego
- **Competes with**: Figure AI Figure 03, Tesla Optimus, Agility Digit — on volume humanoid production
- **Complements**: NVIDIA Isaac GR00T (reference robot), LeRobot (supported hardware), third-party VLA models
- **Openness**: `Proprietary` (hardware), SDK available
- **Lock-in vectors**: Proprietary hardware, Chinese supply chain
- **Source**: [Website](https://www.unitree.com/)

**Platform relevance**:

- **Partnership surface**: Volume hardware platform for third-party software stacks; NVIDIA reference robot partnership; LeRobot integration; >40% international revenue signals global market reach
- **Competitive surface**: Hardware-focused — complementary to software platforms. IPO investment in VLA and WMA models could expand into software competition
- **What they need from a platform**: Robot middleware, fleet management, edge deployment infrastructure

**Links**: [Website](https://www.unitree.com/), [NVIDIA Reference Robot](https://nvidianews.nvidia.com/news/nvidia-open-humanoid-robot-reference-design), [Forbes](https://www.forbes.com/sites/jonmarkman/2026/04/27/unitree-g1-humanoid-robots-are-reshaping-the-robotics-investment-stack/), [IPO analysis](https://www.tanayj.com/p/unitrees-ipo-filing-the-state-of)

---

### Covariant (acquired by Amazon, 2024)

**Type**: `Startup`
**Stage/Scale**: $222M raised ($625M valuation at Series C, Apr 2023). Co-founded by [Pieter Abbeel](#pieter-abbeel), Peter Chen, Rocky Duan, Tianhao Zhang. **Effectively defunct** — reverse-acquihired by Amazon in Aug 2024 for ~$400M (below last valuation).
**About**: Was a robotics AI company building foundation models for industrial manipulation. RFM-1 was deployed on 100+ warehouse robot arms. Differentiator was years of real-world pick trajectory data from commercial deployments. In Aug 2024, Amazon hired the three co-founders (Abbeel, Chen, Duan) plus ~25% of staff and licensed RFM-1 non-exclusively for ~$400M — structured as a "reverse acquihire" to avoid antitrust scrutiny (same pattern as Microsoft/Inflection, Google/Character.AI). Remaining company (~20 people) led by COO Ted Stinson and co-founder Tianhao Zhang. No product updates since Aug 2024; described as a "zombie company" in a 2025 FTC whistleblower complaint. RFM-1 technology now powers Amazon's warehouse robotics fleet (1M+ robots).

**Solutions**:

#### RFM-1

- **What it does**: 8B-parameter multimodal any-to-any robotics foundation model. Tokenizes text, images, video, robot actions, and physical measurements into a common space for next-token prediction. Enables language-guided programming, physics world model prediction, and in-context learning.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Latent World Models](building-blocks.md#latent-world-models)
- **Key features (functional)**: Physics world model (predicts action outcomes via generated video), language-guided task specification, in-context learning (adapts grasping strategy on-the-fly from recent failures), any-to-any modality mapping
- **Key features (non-functional)**: Originally deployed on 100+ warehouse arms. Now absorbed into Amazon's robotics stack
- **Competes with**: pi0/pi0.5, GR00T N1, Gemini Robotics — on industrial manipulation (warehouse picking)
- **Complements**: Third-party robot arms (hardware-agnostic), warehouse management systems
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary model, now Amazon-controlled via non-exclusive license
- **Source**: [RFM-1](https://covariant.ai/rfm/)

**Platform relevance**:

- **Partnership surface**: No longer relevant — technology absorbed by Amazon for internal use
- **Competitive surface**: RFM-1 validates the robot foundation model approach for warehouse manipulation at scale
- **What they need from a platform**: N/A (Amazon runs its own infrastructure)

**Links**: [Website](https://covariant.ai/), [RFM-1](https://covariant.ai/rfm/), [IEEE Spectrum](https://spectrum.ieee.org/covariant-foundation-model), [Amazon deal announcement](https://www.aboutamazon.com/news/company-news/amazon-covariant-ai-robots), [Whistleblower report](https://www.hardresetmedia.com/p/whistleblower-ftc-complaint-about-amazon-covariant)

---

### BeingBeyond

**Type**: `Startup`
**Stage/Scale**: (to be researched)
**About**: Building a series of robot foundation models that combine VLA and WAM approaches. The Being-H family progresses from VLA-only (H0.5) to VLA+WAM hybrid (H0.7), demonstrating a clear path from language-grounded control to world-model-augmented planning.

**Solutions**:

#### Being-H0.5 / Being-H0.7

- **What it does**: Being-H0.5 is a VLM-based VLA for cross-embodiment generalization. Being-H0.7 adds a latent world-action model using V-JEPA 2.1 encodings with a Play-LMP-style prior/posterior latent interface, trained on 200K hours of egocentric human video + 15K hours of robot demonstrations.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Latent World Models](building-blocks.md#latent-world-models)
- **Key features (functional)**: V-JEPA 2.1 visual encoder with Perceiver resampler, InternVL3.5 understanding expert, Qwen3 action expert with flow-matching policy, MoT transformer backbone
- **Key features (non-functional)**: Fast inference via posterior branch removal at test time (latent interface without full video regeneration)
- **Competes with**: pi0/pi0.5/pi0.7, GR00T N1, LingBot-VA — on VLA+WAM hybrid robot foundation models
- **Complements**: V-JEPA 2.1 (visual backbone), Cosmos (data augmentation)
- **Openness**: `Proprietary`
- **Source**: [Being-H0.5](https://arxiv.org/abs/2601.12993), [Being-H0.7](https://arxiv.org/abs/2605.00078)

**Platform relevance**:

- **Partnership surface**: Hybrid VLA+WAM architecture needs model serving, edge deployment, V-JEPA integration
- **Competitive surface**: Minimal — focuses on model, not platform
- **What they need from a platform**: Model hosting, V-JEPA 2.1 serving, edge inference for latent planning

---

### Rhoda AI

**Type**: `Startup`
**Stage/Scale**: (to be researched)
**About**: Building Direct Video Action (DVA) models — inverse-dynamics WAMs that leverage causal video models as data-efficient robot policy learners. DVA leans on generated or predicted future rollouts to derive actions.

**Solutions**:

#### DVA (Direct Video Action)

- **What it does**: Inverse-dynamics WAM that generates future video rollouts then infers actions from predicted transitions. Positions causal video models as a data-efficient path to robot policies.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Video Generation / Prediction Models](building-blocks.md#video-generation--prediction-models)
- **Key features (functional)**: Causal video model backbone, inverse-dynamics action inference, data-efficient robot policy learning
- **Competes with**: DreamZero (joint prediction WAM), pi0/pi0.5 (VLA), LingBot-VA
- **Openness**: (to be researched)
- **Source**: [Research blog](https://rhoda.ai/research/direct-video-action)

---

### Sereact

**Type**: `Startup`
**Stage/Scale**: (to be researched) — deployed in industrial manipulation
**About**: Industrial robotics company that has added WAM-style foresight as a planning layer inside deployed manipulation systems. Cortex 2.0 represents an industry signal for WAM adoption in production, not just research.

**Solutions**:

#### Cortex 2.0

- **What it does**: WAM-style planning system that generates candidate future trajectories in visual latent space, scores them for expected progress, risk, and efficiency, and conditions execution on the best-scored rollout. Described in "Grounding World Models in Real-World Industrial Deployment" (arXiv:2604.20246).
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Latent World Models](building-blocks.md#latent-world-models)
- **Key features (functional)**: Visual latent space trajectory generation, multi-criteria scoring (progress, risk, efficiency), best-rollout conditioned execution
- **Key features (non-functional)**: Deployed in real industrial manipulation environments
- **Competes with**: pi0/pi0.5, GR00T N1 — on deployed robotic manipulation
- **Complements**: Simulation engines (for trajectory pre-training)
- **Openness**: `Proprietary`
- **Source**: [Project page](https://cortex2.sereact.ai), [Paper](https://arxiv.org/abs/2604.20246)

**Platform relevance**:

- **Partnership surface**: Industrial WAM deployment needs edge inference, model serving, safety certification
- **Competitive surface**: Minimal — niche industrial manipulation focus
- **What they need from a platform**: Edge deployment for real-time trajectory scoring, safety-certified runtimes

---

### Ultra Robotics

**Type**: `Startup`
**Stage/Scale**: $62M total. $50M Series A (Oct 2026, Framework Ventures) + $12M seed (Y Combinator, Next View). Brooklyn, NY. Founded 2024
**About**: Dual-arm stationary warehouse robots (OP1) for packing, sorting, and kitting in e-commerce fulfillment. Robots-as-a-Service model (monthly lease). Over 500K orders packed. Strategic partnership with Physical Intelligence — π0.6 model achieved 96.4% autonomy during full warehouse shifts (Feb 2026 deployment data). Rapid scaling: founding to $50M Series A in two years.

**Solutions**:

#### OP1 Warehouse Robot

- **What it does**: Dual-arm stationary robot handling packing, sorting, and kitting tasks in e-commerce warehouses. Powered by Physical Intelligence π0 VLA models for manipulation.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Dual-arm manipulation, packing/sorting/kitting, autonomous operation at 96.4% (π0.6 model)
- **Key features (non-functional)**: 500K+ orders packed, RaaS pricing model, deployed across multiple U.S. warehouses
- **Competes with**: Covariant (acquired by Amazon), Dexterity, RightHand Robotics — on warehouse manipulation
- **Complements**: Physical Intelligence (π0 model provider), warehouse operators (GXO, DHL, etc.)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary hardware, PI model dependency
- **Source**: [Fortune](https://fortune.com/2026/10/09/ultra-raises-62-million-fast-growing-robots-service-tie-up-ai-research-firm-physical-intelligence/)

**Platform relevance**:

- **Partnership surface**: Validates π0 VLA deployment at production scale. RaaS model needs fleet management, OTA model updates, and monitoring — platform needs
- **Competitive surface**: None — vertical solution, not platform
- **What they need from a platform**: Fleet management, model lifecycle (OTA updates for π0 policies), edge inference optimization, monitoring and observability

**Collaborations**: Physical Intelligence (π0 model partner), Y Combinator (investor)

**Links**: [Fortune coverage](https://fortune.com/2026/10/09/ultra-raises-62-million-fast-growing-robots-service-tie-up-ai-research-firm-physical-intelligence/)

---

### Logical Intelligence

**Type**: `Startup`
**Stage/Scale**: (to be researched). Investors: Pantera Capital
**About**: Building Energy-Based Reasoning Models (EBRMs) as an alternative to LLMs for critical systems. [Yann LeCun](#yann-lecun) serves as Founding Chair of the Technical Research Board, connecting directly to the JEPA/EBM research lineage.

**Solutions**:

#### Kona

- **What it does**: Energy-based reasoning model using energy minimization rather than next-token prediction — operates in continuous latent space with non-autoregressive trace generation for mathematical and logical reasoning.
- **Building blocks covered**: [Latent World Models](building-blocks.md#latent-world-models)
- **Key features (functional)**: Energy-based reasoning, constraint satisfaction, mathematical verification, deterministic outputs for critical systems
- **Key features (non-functional)**: (to be populated)
- **Competes with**: LLM-based reasoning (GPT, Claude, Gemini) — on deterministic reasoning for critical systems
- **Complements**: Aleph (verified coding AI, near-perfect PutnamBench score)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary model and API
- **Source**: [Kona Technical](https://logicalintelligence.com/kona-ebms-energy-based-models)

**Links**: [Website](https://logicalintelligence.com/), [Blog](https://logicalintelligence.com/blog/energy-based-models-for-reasoning)

---

### Verses AI

**Type**: `Startup`
**Stage/Scale**: (to be researched)
**About**: Pursues a biology-inspired approach to world models based on Active Inference and the Free Energy Principle. Key differentiator: creates a hierarchy of intelligent agents within a single robot body — every joint is an agent with its own local understanding.

**Solutions**:

#### AXIOM

- **What it does**: Active Inference architecture (Active eXpanding Inference with Object-centric Models) that unifies perception, planning, and control in a single generative model where agents actively seek to resolve epistemic uncertainty.
- **Building blocks covered**: [Latent World Models](building-blocks.md#latent-world-models), [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Hierarchical agent architecture (per-joint agents), active uncertainty resolution, object-centric modeling, recovery from unexpected problems without retraining
- **Key features (non-functional)**: (to be populated)
- **Competes with**: Standard VLA/world model approaches — on adaptive, uncertainty-aware control
- **Complements**: Karl Friston's Free Energy Principle (theoretical foundation)
- **Openness**: (to be populated)
- **Lock-in vectors**: (to be populated)
- **Source**: [Research](https://www.verses.ai/research)

**Collaborations**: Karl Friston (scientific advisor, Free Energy Principle originator)

**Links**: [Website](https://www.verses.ai/), [Research](https://www.verses.ai/research)

---

### Pathway

**Type**: `Startup`
**Stage/Scale**: (to be researched)
**About**: Company behind the Baby Dragon Hatchling (BDH) architecture — a biologically-inspired alternative to transformers demonstrating that scale-free spiking networks with Hebbian learning can match GPT-2 performance while providing built-in interpretability.

**Solutions**:

#### BDH (Baby Dragon Hatchling)

- **What it does**: Biologically-inspired language model using scale-free spiking networks with Hebbian learning as an alternative to transformers.
- **Building blocks covered**: [Latent World Models](building-blocks.md#latent-world-models)
- **Key features (functional)**: Scale-free spiking network, Hebbian learning, neuroscience-grounded interpretability, matches GPT-2 performance
- **Key features (non-functional)**: Open-source implementation
- **Competes with**: Transformers (GPT, Llama) — on interpretable language modeling
- **Complements**: Neuroscience research (biological plausibility)
- **Openness**: `OSS-single-vendor`
- **Lock-in vectors**: Minimal — open-source
- **Source**: [GitHub](https://github.com/pathwaycom/bdh)

**Collaborations**: [Adrian Kosowski](#adrian-kosowski) (lead researcher), University of Wroclaw

**Links**: [GitHub](https://github.com/pathwaycom/bdh), [Website](https://pathway.com)

---

### Nebius

**Type**: `Startup`
**Stage/Scale**: $582M Q2 2026 revenue (+454% YoY), $3B ARR. NASDAQ: NBIS. $2B NVIDIA strategic investment (Mar 2026). Anchor contracts: Meta ($27B), Microsoft ($19.4B)
**About**: Ex-Yandex AI cloud infrastructure provider (spun out Jul 2024, Amsterdam HQ), positioning as the cloud execution layer for Physical AI. Offers managed GPU clusters (H100/B200/GB200 NVL72) with integrated NVIDIA simulation and world-model tooling (OSMO, Cosmos, Isaac Sim/Lab) as a turnkey Physical AI platform. Physical AI Living Lab (first cohort Sep 2026, UK) funnels European robotics startups via NVIDIA Inception. Asset-light model (Jul 2026) allows partners to deploy Nebius stack in their own data centers. Subsidiary Avride builds autonomous delivery robots (Uber Eats in Austin/Dallas/Jersey City) and robotaxis (200 vehicles in Dallas on Uber app). Zero edge presence — structural gap for every customer deploying to real robots.

**Solutions**:

#### Physical AI Cloud

- **What it does**: Managed platform for the robotics lifecycle — training, simulation, synthetic data generation, and inference on GPU clusters with pre-integrated NVIDIA OSMO orchestration, Cosmos synthetic data, and Isaac Sim/Lab simulation
- **Building blocks covered**: Training infrastructure, simulation (managed), synthetic data generation (managed)
- **Key features (functional)**: NVIDIA OSMO orchestration, Cosmos synthetic data pipeline, Isaac Sim/Lab simulation, RTX PRO 6000 Blackwell GPUs, high-throughput storage, data labeling integration (Voxel51 FiftyOne)
- **Key features (non-functional)**: Managed service — Nebius handles infrastructure; customers focus on model development. Living Lab provides 6-month accelerator with engineering mentorship
- **Competes with**: CoreWeave, Lambda Labs, AWS/Azure/GCP — on AI cloud for Physical AI workloads
- **Complements**: Edge deployment platforms (RHEL Device Edge, Jetson), robot middleware (ROS 2)
- **Openness**: `Proprietary` (managed service wrapping NVIDIA OSS/proprietary tools)
- **Lock-in vectors**: NVIDIA GPU dependency (entire platform built on NVIDIA silicon + InfiniBand + CUDA), cloud-locked (no hybrid until asset-light model matures), proprietary inference stack (Eigen AI + Clarifai)
- **Source**: [Nebius Physical AI](https://nebius.com/newsroom/nebius-teams-with-nvidia-to-build-cloud-for-robotics-and-physical-ai)

**Platform relevance**:

- **Partnership surface**: Edge deployment (Nebius has none — every Physical AI customer deploying to robots needs edge infrastructure), OS for asset-light model partner deployments, fleet management
- **Competitive surface**: Managed Kubernetes for AI workloads competes with OpenShift AI in cloud tier; managed MLOps overlaps with RHOAI
- **What they need from a platform**: Edge OS and device management for robot deployment, fleet orchestration, on-prem Kubernetes for sovereign/regulated environments

**Collaborations**: [NVIDIA](#nvidia) ($2B strategic investment, OSMO/Cosmos/Isaac integration), Uber (Avride $375M co-investment), Voxel51 (data curation)

**Links**: [Website](https://nebius.com), [Intel Profile](../deliverables/intel/companies/nebius.md)

---

### Safe Superintelligence Inc. (SSI)

**Type**: `Startup`
**Stage/Scale**: $3B raised at $32B valuation (as of April 2025)
**About**: Israeli-American AI research company co-founded by [Ilya Sutskever](#ilya-sutskever), Daniel Gross, and Daniel Levy in June 2024. Single-mission company focused solely on building safe superintelligence — no products, no revenue, pure research. Sutskever advocates a "post-scaling" paradigm, betting on JEPA-style architectures and continual learning.

**Focus Areas**: Safe superintelligence, continual learning, generalization, alignment-as-generalization

**Key Work**: No publications (extremely secretive); Sutskever's public statements point to JEPA-style architectures, continual learning, and the "Big World Hypothesis" as research directions

**Collaborations**: Google Cloud (TPU access partnership, April 2025)

**Links**: [Website](https://ssi.inc/), [Wikipedia](https://en.wikipedia.org/wiki/Safe_Superintelligence_Inc.)

---

### OpenAI

**Type**: `Startup`
**Stage/Scale**: (to be researched)
**About**: Built Sora/Sora 2, diffusion transformer models for video generation positioned as "teaching AI to understand and simulate the physical world." Illustrates both the ambition and the commercial challenge of pixel-space world simulation at scale.

**Solutions**:

#### Sora

- **What it does**: Diffusion transformer for video generation — generates realistic video from text/image prompts with physical world simulation capabilities. Standalone product discontinued March 2026 due to unsustainable compute costs; model continues to exist.
- **Building blocks covered**: [Video Generation / Prediction Models](building-blocks.md#video-generation--prediction-models)
- **Key features (functional)**: Text-to-video generation, image-to-video, physics-aware generation (Sora 2 improved coherence)
- **Key features (non-functional)**: Sora 2 (Sept 2025) improved physics; product discontinued March 2026
- **Competes with**: Cosmos, Genie 3, Veo — on video generation
- **Complements**: (standalone, no integration ecosystem)
- **Openness**: `Proprietary`
- **Lock-in vectors**: OpenAI API dependency (while product existed)
- **Source**: [Website](https://openai.com)

**Links**: [Website](https://openai.com), [Research](https://openai.com/research)

---

### Intrinsic (Google)

**Type**: `Big Tech`
**Stage/Scale**: Alphabet X graduate (2021); folded into Google Feb 2026. Foxconn JV (Oct 2025)
**About**: Robotics software platform building the "Android for industrial robots." Flowstate dev environment + Intrinsic Vision Model (IVM) + Model M behavioral AI. Only ~10% of factories are fully automated; Intrinsic targets the other 90% by making robot programming accessible to non-experts. Now operates under Google alongside DeepMind, leveraging Gemini models and Google Cloud. In Sep 2026, open-sourced Intrinsic Core (control, motion planning, grasp planning, simulation, pose estimation, calibration) under Apache 2.0 — the "Android playbook" to commoditize infrastructure and monetize Gemini models.

**Solutions**:

#### Intrinsic Core

- **What it does**: Open-source runtime, SDK, and hardware-agnostic real-time control framework for industrial robotics. Released at ROSCon 2026. Provides the foundational infrastructure that Intrinsic uses in production — control, motion planning, grasp planning, pose estimation (via NVIDIA FoundationPose), and camera calibration.
- **Building blocks covered**: [Robot Middleware](building-blocks.md#robot-middleware), [Sim-to-Real Transfer Pipeline](building-blocks.md#sim-to-real-transfer-pipeline)
- **Key features (functional)**: Hardware-agnostic real-time control with dynamic trajectory adaptation from sensor feedback; collision-aware auto-generated motion paths; adaptive grasp planning across gripper types with real-time sensor feedback; 6DoF pose estimation (FoundationPose integration); camera calibration; Open Machine Tending Solution reference design (FANUC + UR supported out of box)
- **Key features (non-functional)**: ROS-compatible by design; same capabilities used in production manufacturing deployments
- **Competes with**: ROS 2/MoveIt (on integrated turnkey experience), NVIDIA Isaac ROS (on GPU-accelerated perception) — differentiates on production-proven integrated stack with OEM support
- **Complements**: ROS 2 (compatible middleware), Flowstate (commercial layer on top), Gemini Robotics (AI models that plug in), NVIDIA FoundationPose (integrated for pose estimation)
- **Openness**: `OSS-single-vendor` (Apache 2.0, GitHub `intrinsic-ai/intrinsic-core`)
- **Lock-in vectors**: Copybara sync from Google monorepo likely continues; Intrinsic Core is the open base, Flowstate + Gemini remain the proprietary value layer
- **Source**: [GitHub](https://github.com/intrinsic-ai/intrinsic-core), [Blog](https://www.intrinsic.ai/blog/posts/introducing-intrinsic-core)

#### Flowstate

- **What it does**: Hardware-agnostic, drag-and-drop developer environment for building and deploying AI-powered robot applications — from design through deployment, including sim-to-real. Now positioned as the commercial layer above open-source Intrinsic Core.
- **Building blocks covered**: [Robot Middleware](building-blocks.md#robot-middleware), [Sim-to-Real Transfer Pipeline](building-blocks.md#sim-to-real-transfer-pipeline)
- **Key features (functional)**: Visual workflow builder, modular AI capabilities (perception, motion planning, sensor-based control), hardware-agnostic (any robot/camera/sensor manufacturer)
- **Key features (non-functional)**: Web-based, sim-to-real with "a few clicks"
- **Competes with**: ROS2/MoveIt (on ease of use), NVIDIA Isaac (on platform completeness) — differentiates on accessibility for non-roboticists
- **Complements**: Intrinsic Core (open runtime foundation), NVIDIA Isaac Sim/Omniverse (rendering/physics), Google Gemini (reasoning), Google Cloud (infrastructure)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Google Cloud dependency (post-integration), Flowstate workflow format, Intrinsic API
- **Source**: [Flowstate](https://www.intrinsic.ai/flowstate)

#### Intrinsic Vision Model (IVM)

- **What it does**: Industrial perception foundation model — AI-powered pose estimation achieving sub-millimeter precision with standard RGB cameras and zero application-specific training.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Sub-mm pose estimation, zero-shot (no per-application training), standard RGB camera input
- **Key features (non-functional)**: 1st place in 7/11 ICCV 2025 benchmarks
- **Competes with**: Custom perception pipelines, Isaac Perceptor — on industrial pose estimation
- **Complements**: Flowstate (integrated perception capability), Intrinsic Core (open infrastructure layer)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Intrinsic platform dependency
- **Source**: [Intrinsic AI](https://www.intrinsic.ai/capabilities)

**Implied reference architecture**: Intrinsic Core (open-source) as the runtime foundation; Flowstate as the commercial developer layer on top; IVM for perception; Model M for behavior; Gemini for reasoning. NVIDIA FoundationPose integrated for pose estimation. Google Cloud for cloud workloads. Foxconn JV as manufacturing integration partner. Strategy: open infrastructure layer (Intrinsic Core) drives adoption → Gemini models and Flowstate SaaS monetize at scale.

**Platform relevance**:

- **Partnership surface**: Intrinsic Core open-sourcing creates integration opportunities — platform services (model serving, data pipelines, fleet management) can plug into the open runtime. Open Machine Tending Solution is a reference design that needs deployment infrastructure
- **Competitive surface**: Direct competitor for "robot platform" positioning; Google backing makes this a serious threat. The Android playbook (open infrastructure, proprietary AI) is explicitly designed to commoditize the layers where other platforms compete
- **What they need from a platform**: Vendor-neutral deployment (beyond Google Cloud), safety certification, multi-vendor fleet orchestration. Intrinsic Core on RHEL Device Edge would be a natural fit — replacing proprietary IntrinsicOS while keeping the open runtime

**Links**: [Website](https://www.intrinsic.ai/), [Intrinsic Core GitHub](https://github.com/intrinsic-ai/intrinsic-core), [Intrinsic Core Blog](https://www.intrinsic.ai/blog/posts/introducing-intrinsic-core), [TechCrunch (Google integration)](https://techcrunch.com/2026/02/25/alphabet-owned-robotics-software-company-intrinsic-joins-google/), [Foxconn JV](https://siliconangle.com/2025/11/20/alphabets-intrinsic-foxconn-plan-accelerate-factory-automation-smarter-robots/), [SiliconANGLE (Core announcement)](https://siliconangle.com/2026/09/22/googles-robotics-unit-intrinsic-open-sources-its-foundational-infrastructure-for-intelligent-robots/)

---

### Liquid AI

**Type**: `Startup`
**Stage/Scale**: $250M raised (Dec 2024). MIT CSAIL spinout. Cambridge, MA
**About**: Building edge-optimized Liquid Foundation Models (LFMs) using a novel "liquid neural network" architecture rooted in dynamical systems theory. Models from 350M–24B params run on GPUs, CPUs, or NPUs across phones, cars, wearables, and robots. Differentiates from cloud-centric AI companies by targeting on-device inference with frontier-grade performance at a fraction of the compute. Liquid Nanos (350M–2.6B) claim GPT-4o-class performance on specialized agentic tasks while running under 1GB.

**Solutions**:

#### Liquid Foundation Models (LFMs)

- **What it does**: General-purpose AI models purpose-built for edge deployment — text, vision-language, audio, and embedding models using proprietary device-aware architecture search.
- **Building blocks covered**: [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime), [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Multi-modal (text, vision-language, audio, embedding), Liquid Nanos (350M–2.6B for on-device), MoE architectures, LEAP fine-tuning/deployment platform
- **Key features (non-functional)**: Sub-1GB models, sub-20ms latency (Shopify deployment), runs on GPU/CPU/NPU across wearables to robots
- **Competes with**: Qualcomm AI Engine, MediaTek NeuroPilot, NVIDIA Jetson stack — on edge AI inference; also competes with Mistral/Llama on small efficient models
- **Complements**: AMD (hardware partnership), robot platforms (on-board inference)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary architecture, LEAP deployment platform, model format
- **Source**: [Website](https://www.liquid.ai/), [Models](https://www.liquid.ai/models)

**Platform relevance**:

- **Partnership surface**: LFMs as on-device inference layer for robot perception/control; LEAP as deployment target for platform-managed models
- **Competitive surface**: Edge inference runtime overlaps with platform edge deployment
- **What they need from a platform**: Model lifecycle management, fleet-wide model updates, integration with robot middleware

**Collaborations**: Mercedes-Benz (in-car intelligence), Shopify (sub-20ms models), AMD (hardware), Insilico Medicine (drug discovery), Robotec.ai (robotics demo)

**Links**: [Website](https://www.liquid.ai/), [Funding announcement](https://www.liquid.ai/blog/we-raised-250m-to-scale-capable-and-efficient-general-purpose-ai), [McKinsey analysis](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-case-for-liquid-foundation-models)

---

### Staer AI

**Type**: `Startup`
**Stage/Scale**: Pre-seed — €3.5M raised (Oct 2025, Pale Blue Dot, LDV Capital). Preparing €4.3M follow-on. Malmö, Sweden (fully remote)
**About**: Building spatial intelligence software for autonomous mobile robot fleets in warehouse and logistics environments. Founded by Jan Erik Solem (previous exits to Apple in 2010 and Meta in 2020) with team from Apple, Mapillary, and Meta with 15+ years computer vision experience. Sensor- and robot-agnostic platform solving multi-vendor fleet coordination.

**Solutions**:

#### Staer Platform

- **What it does**: Spatial intelligence + fleet orchestration for autonomous mobile robots — semantic 3D mapping, real-time activity monitoring, and multi-robot coordination from existing sensors.
- **Building blocks covered**: [Robot Middleware](building-blocks.md#robot-middleware), [Digital Twin Runtime](building-blocks.md#digital-twin-runtime)
- **Key features (functional)**: Semantic 3D facility maps, continuous cycle counts, multi-vendor robot coordination, sensor-agnostic (works with any robot's existing sensors), real-time congestion/bottleneck detection
- **Key features (non-functional)**: Cloud-based map service, continuous updates as robots traverse facility
- **Competes with**: 6 River Systems, Locus Robotics, Fetch Robotics — on warehouse fleet orchestration; differentiates on vendor-agnostic spatial intelligence layer
- **Complements**: Any mobile robot hardware (sensor-agnostic), warehouse management systems
- **Openness**: `Proprietary`
- **Lock-in vectors**: Cloud service dependency, proprietary spatial intelligence models
- **Source**: [Website](https://staer.ai/), [Platform](https://staer.ai/platform/)

**Platform relevance**:

- **Partnership surface**: Spatial intelligence as a building block for robot fleet management; vendor-agnostic approach aligns with platform philosophy
- **Competitive surface**: Fleet orchestration overlaps with platform fleet management capabilities
- **What they need from a platform**: Edge deployment for on-premise spatial processing, integration with broader robot middleware, scale beyond warehouses

**Links**: [Website](https://staer.ai/), [Funding](https://startupmafia.eu/malmo-based-robotics-startup-staer-raised-e3-5m-pre-seed-for-ai-driven-autonomous-robot-fleets), [Pale Blue Dot thesis](https://palebluedotvc.substack.com/p/why-spatial-intelligence-will-power)

---

### LiveKit

**Type**: `Startup`
**Stage/Scale**: $183M total raised. $1B valuation (Series C, Jan 2026, Index Ventures). San Francisco
**About**: Open-source (Apache 2.0) real-time media framework for voice, video, and physical AI agents. Built on WebRTC. 200K+ developers. Powers ChatGPT Advanced Voice Mode (OpenAI), used by xAI, Meta, Spotify. Positioned as the real-time communication infrastructure layer for AI agents — including robots that need cloud-based reasoning with low-latency media streaming.

**Solutions**:

#### LiveKit Agents Framework

- **What it does**: Open-source Python framework for building real-time voice/video AI agents with STT-LLM-TTS pipeline, turn detection, interruption handling, multi-agent handoff, and native MCP tool support.
- **Building blocks covered**: [Model Serving for Physical AI](building-blocks.md#model-serving-for-physical-ai), [Robot Middleware](building-blocks.md#robot-middleware)
- **Key features (functional)**: Voice/video/text multimodal agents, native MCP support, multi-agent handoff, tool use with any LLM, adaptive interruption handling
- **Key features (non-functional)**: 11K GitHub stars (agents), 19.3K stars (server), Apache 2.0, Python 1.5.x, sub-second latency
- **Competes with**: Daily.co, Twilio — on real-time media; Rasa, Voiceflow — on voice agents
- **Complements**: Any LLM (OpenAI, Anthropic, etc.), robot platforms (cloud brain connectivity), MCP servers
- **Openness**: `OSS-single-vendor`
- **Lock-in vectors**: LiveKit Cloud for managed deployment, proprietary cloud features beyond OSS
- **Source**: [Website](https://livekit.com/), [GitHub (agents)](https://github.com/livekit/agents), [GitHub (server)](https://github.com/livekit/livekit)

**Platform relevance**:

- **Partnership surface**: Real-time media layer for robot teleoperation, cloud-brain architectures, and voice-controlled robotics
- **Competitive surface**: Minimal — infrastructure layer, not a robot platform
- **What they need from a platform**: Integration with robot middleware (ROS2), edge-to-cloud media routing, fleet-scale agent orchestration

**Links**: [Website](https://livekit.com/), [Docs](https://docs.livekit.io/agents/), [Series C](https://siliconangle.com/2026/01/22/livekit-raises-100m-1b-valuation-scale-real-time-ai-media-platform/)

---

### Field AI

**Type**: `Startup`
**Stage/Scale**: $405M raised across two rounds ($314M co-led by Bezos Expeditions, Prysm Capital, Temasek). $2B valuation. Irvine, CA
**About**: Building "physics-first" Field Foundation Models (FFMs) — embodiment-agnostic autonomy software enabling robots to navigate dynamic unstructured environments without maps, GPS, or predefined trajectories. Founded by Ali Agha (ex-NASA JPL robotics technologist). Team from DeepMind, Google Brain, Tesla Autopilot, JPL, SpaceX, Zoox, Cruise. Proven across quadrupeds, humanoids, wheeled robots, and passenger-scale vehicles.

**Solutions**:

#### Field Foundation Models (FFMs)

- **What it does**: Physics-first foundation models for embodied intelligence in unstructured environments — designed from the ground up for uncertainty, risk, and physical constraints rather than retrofitted from vision/language models.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Sim-to-Real Transfer Pipeline](building-blocks.md#sim-to-real-transfer-pipeline)
- **Key features (functional)**: Hardware-agnostic (quadrupeds, humanoids, wheeled, vehicles), GPS/map-free navigation, dynamic environment adaptation without reprogramming, NVIDIA Cosmos world model integration for training
- **Key features (non-functional)**: Operates in unstructured/dynamic conditions, safety-aware decision-making
- **Competes with**: Skild Brain, Boston Dynamics (navigation), Waymo (AV segment) — on autonomous navigation in unstructured environments
- **Complements**: NVIDIA Cosmos (training data), Isaac Sim (simulation), any robot hardware (embodiment-agnostic)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary FFMs, NVIDIA infrastructure for training
- **Source**: [Website](https://www.fieldai.com/), [Funding](https://www.fieldai.com/news/fieldai-announces-over-400m-in-funds-raised-to-advance-embodied-ai-at-scale)

**Platform relevance**:

- **Partnership surface**: FFMs as autonomy layer for platform-managed robots; needs deployment infrastructure, fleet management
- **Competitive surface**: Minimal — focused on autonomy software, not platform
- **What they need from a platform**: Model hosting, edge deployment across diverse hardware, data pipelines, safety certification

**Links**: [Website](https://www.fieldai.com/), [The Robot Report](https://www.therobotreport.com/fieldai-raises-405m-scales-physics-first-foundation-models-robots/)

---

### Agility Robotics

**Type**: `Startup`
**Stage/Scale**: Going public via SPAC merger with Churchill Capital Corp XI (ticker: AGLT) at $2.5B valuation. $620M gross proceeds ($420M trust + $200M PIPE led by Foxconn). Previously ~$683M raised (Series C $400M, March 2025). Oregon State University spinout (2015). Salem, OR
**About**: First pure-play humanoid robotics company to trade publicly. Digit robot (5'9", 35 lb lift capacity) operating across 9 customer sites including Amazon, GXO, Schaeffler, Toyota, Spanx, and Mercado Libre — 100K+ totes moved, $300M+ in multi-year booked revenue (~1,000 robots). RoboFab manufacturing facility (70K sq ft) in Salem, OR. Robot-as-a-Service at $30/hr. Multi-year commercial agreement with GXO (industry first). Powered by NVIDIA Jetson AGX Thor.

**Solutions**:

#### Digit

- **What it does**: Bipedal humanoid robot purpose-built for logistics — tote handling, conveyor loading, warehouse traversal including ramps, curbs, and dock plates that stop wheeled robots.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime)
- **Key features (functional)**: Bipedal locomotion, 35 lb payload, 360° vision (cameras + lidar + IMU), human-scale environment navigation, tote handling
- **Key features (non-functional)**: $30/hr RaaS model, 100+ units deployed, RBR50 Robot of the Year (2023, 2024)
- **Competes with**: Figure AI, Apptronik Apollo, Tesla Optimus, 1X — on humanoid logistics
- **Complements**: NVIDIA Jetson AGX Thor (compute), Agility Arc (fleet orchestration platform)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Vertically integrated (hardware + software + manufacturing + fleet management)
- **Source**: [Website](https://www.agilityrobotics.com/), [Digit](https://www.agilityrobotics.com/digit)

**Platform relevance**:

- **Partnership surface**: Potential consumer of sim-to-real and training infrastructure; Agility Arc fleet platform could integrate with broader fleet management
- **Competitive surface**: Vertically integrated — limited platform interop by design
- **What they need from a platform**: Sim-to-real training infrastructure at scale, safety certification frameworks, multi-site fleet management

**Collaborations**: Amazon (investor + pilot customer), GXO (multi-year commercial deployment), NVIDIA (Jetson AGX Thor), Schaeffler, Toyota, Mercado Libre, Foxconn (PIPE lead for SPAC)

**Links**: [Website](https://www.agilityrobotics.com/), [GXO agreement](https://www.agilityrobotics.com/content/gxo-signs-industry-first-multi-year-agreement-with-agility-robotics), [SPAC announcement](https://techcrunch.com/2026/06/24/agility-robotics-plans-to-go-public-via-spac-in-a-2-5b-deal/), [Contrary Research profile](https://research.contrary.com/company/agility-robotics)

---

### General Intuition

**Type**: `Startup`
**Stage/Scale**: $454M total ($320M Series A at $2.3B valuation, June 2026; $134M seed closed January 2026). New York, NY
**About**: Trains world models on billions of hours of gameplay data from Medal (gaming clip platform, also founded by CEO Pim de Witte). Uses embedded action labels (button presses, controller inputs) as naturally-paired action-consequence data — no manual annotation required. Single model architecture powers both virtual agents and physical robots; demonstrated quadruped locomotion with 8 minutes of real-world fine-tuning data.

**Solutions**:

#### General Intuition World Model

- **What it does**: World model trained on game video with native action labels, transferable to physical robot control via minimal real-world fine-tuning.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Synthetic Data Generation](building-blocks.md#synthetic-data-generation)
- **Key features (functional)**: Gameplay-pretrained world model, cross-domain transfer (game → robot), 8 minutes of real-world data for quadruped locomotion
- **Key features (non-functional)**: $2.3B valuation, backed by Jeff Bezos, Eric Schmidt, Khosla Ventures, General Catalyst; researchers from Google DeepMind and MIT
- **Competes with**: Odyssey (game-based world models), DreamZero (NVIDIA), Cosmos (NVIDIA) — on world models for robotics
- **Complements**: Medal gaming data platform (proprietary data pipeline)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary Medal gameplay data pipeline, closed model weights
- **Source**: [TechCrunch](https://techcrunch.com/2026/06/25/general-intuitions-2-3b-bet-that-video-games-can-train-ai-agents-for-the-real-world/)

**Platform relevance**:

- **Partnership surface**: If models or training recipes are open-sourced, could provide a non-NVIDIA world model alternative
- **Competitive surface**: Fully proprietary — no open-source components announced
- **What they need from a platform**: GPU training infrastructure, sim-to-real transfer pipelines, edge inference for robot deployment

**Links**: [TechCrunch coverage](https://techcrunch.com/2026/06/25/general-intuitions-2-3b-bet-that-video-games-can-train-ai-agents-for-the-real-world/), [The Robot Report](https://www.therobotreport.com/general-intuition-raises-320m-uses-video-game-data-train-robots/)

---

### AI² Robotics

**Type**: `Startup`
**Stage/Scale**: $735M round at ~$3B valuation (June 2026). Shenzhen, China
**About**: Chinese wheeled humanoid robot company building the AlphaBot platform powered by "Alpha Brain" foundation model. Trades bipedal mobility for mechanical simplicity and durability — wheeled base with humanoid upper body. Targets industrial automation, biotech, public services, and retail. Investors include National Small and Medium Enterprises Development Fund, Sino Biopharmaceutical, Moutai Group, CICC Capital, GSR Ventures.

**Solutions**:

#### AlphaBot

- **What it does**: Wheeled humanoid robot platform with Alpha Brain foundation model for cross-environment task execution.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime)
- **Key features (functional)**: Wheeled locomotion + humanoid manipulation, Alpha Brain VLA foundation model, multi-environment deployment (industrial, biotech, retail, public services)
- **Competes with**: Agility Robotics (Digit), Figure AI (Figure 03), Unitree (G1/H2), 1X (NEO) — on humanoid-class robots
- **Openness**: `Proprietary`
- **Lock-in vectors**: Vertically integrated hardware + software + foundation model
- **Source**: [The Robot Report](https://www.therobotreport.com/ai%C2%B2-robotics-raises-735m-3b-valuation-wheeled-humanoid-robots/)

**Platform relevance**:

- **Partnership surface**: Limited — fully vertically integrated, China-based
- **Competitive surface**: Competitor to Western humanoid players; wheeled approach is distinct design tradeoff
- **What they need from a platform**: Sim-to-real training infrastructure, fleet management for multi-site deployment

**Links**: [The Robot Report](https://www.therobotreport.com/ai%C2%B2-robotics-raises-735m-3b-valuation-wheeled-humanoid-robots/), [SiliconANGLE](https://siliconangle.com/2026/06/29/chinese-robotics-outfits-ai2-robotics-x-square-robots-secure-funding-around-2-8b-valuation/)

---

### Mind Robotics

**Type**: `Startup`
**Stage/Scale**: >$1B total ($400M latest round led by Kleiner Perkins, May 2026; $500M Series A March 2026; $115M seed late 2025). >$3B valuation (per WSJ). Palo Alto, CA
**About**: Full-stack robotics platform for dexterous, reasoning-intensive manufacturing tasks. Founded by RJ Scaringe (Rivian co-founder), spun out November 2025. Rivian partnership provides live training environment at EV production facilities — real-time data from active manufacturing lines. Investors include Meritech Capital, Redpoint, SV Angel, Accel, a16z, Eclipse, Bain Capital Ventures, Greenoaks, Volkswagen Ventures, Salesforce Ventures.

**Solutions**:

#### Mind Robotics Platform

- **What it does**: Foundation models + purpose-built robots for manufacturing tasks requiring dexterous manipulation and multi-step reasoning.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Sim-to-Real Transfer](building-blocks.md#sim-to-real-transfer)
- **Key features (functional)**: Full-stack platform (foundation models + custom hardware + deployment infrastructure), Rivian manufacturing line as training environment, dexterous manipulation for EV assembly tasks
- **Key features (non-functional)**: $1B+ raised in <12 months, automotive validation via Rivian partnership
- **Competes with**: Figure AI, Agility Robotics, Apptronik — on manufacturing humanoid deployment
- **Openness**: `Proprietary`
- **Lock-in vectors**: Vertically integrated hardware + software + manufacturing data pipeline
- **Source**: [The Robot Report](https://www.therobotreport.com/mind-robotics-raises-400m-scale-ai-powered-robots-in-manufacturing/)

**Platform relevance**:

- **Partnership surface**: Limited — fully vertically integrated
- **Competitive surface**: Direct competitor for manufacturing robotics deployment. Rivian-as-training-environment approach is unique
- **What they need from a platform**: Training infrastructure, sim-to-real pipelines, Dassault/Siemens digital twin integration

**Links**: [The Robot Report](https://www.therobotreport.com/mind-robotics-raises-400m-scale-ai-powered-robots-in-manufacturing/), [Business Wire](https://www.businesswire.com/news/home/20260513731983/en/Mind-Robotics-Announces-%24400M-in-New-Funding-to-Expand-Industrial-Robotics-Deployment)

---

### Foxglove

**Type**: `Startup`
**Stage/Scale**: $58.7M total (Series B $40M, Nov 2025, led by Bessemer). 88 employees. San Francisco
**About**: Multimodal data and observability platform for robotics — the "Datadog for robots." Co-founded by Adrian Macneil and Roman Shtylman (both ex-Cruise). MCAP open-source logging format adopted as standard in ROS 2 and NVIDIA Isaac. Closed-sourced the viewer in March 2024 (Foxglove 2.0), triggering community forks (Flora, AD-EYE). Customers include NVIDIA, Amazon, Anduril, Wayve, Dexterity.

**Solutions**:

#### Foxglove Platform

- **What it does**: Full-stack observability for robotics — unified visualization and debugging of 3D, video, audio, GPS, and time-series sensor data. Combines data collection, analysis, and fleet-level insights.
- **Building blocks covered**: [Data Annotation & Curation for Physical AI](building-blocks.md#data-annotation--curation-for-physical-ai), [Evaluation & Benchmarking Infrastructure](building-blocks.md#evaluation--benchmarking-infrastructure)
- **Key features (functional)**: Multimodal data visualization (3D, video, audio, GPS, time-series), fleet-level observability, event/incident debugging, data pipeline for training. Unified Data Search and Curation (April 2026): cross-modal query across operational data without pre-ingestion into separate warehouses, plus tagging, annotation, and enrichment for training datasets. BYOS model (customers host data in own cloud storage; Foxglove provides managed indexing, query, and metadata workflows)
- **Key features (non-functional)**: Dexterity reports 20% dev time savings and $150K annual savings in tooling. Free Basic Seat tier (April 2026) for QA/triage/safety stakeholders beyond engineering
- **Competes with**: Custom internal tools, Webviz (predecessor) — on robotics observability
- **Complements**: ROS 2, NVIDIA Isaac, any robot middleware (via MCAP format)
- **Openness**: `OSS-single-vendor` (MCAP format is open-source; platform is proprietary)
- **Lock-in vectors**: Foxglove Cloud for fleet-level features, MCAP format adoption (though open)
- **Source**: [Website](https://foxglove.dev/), [MCAP](https://mcap.dev/)

#### MCAP

- **What it does**: Open-source container file format for multimodal robotics data — stores heterogeneous sensor data (images, point clouds, poses, time-series) in a single file with efficient random access.
- **Building blocks covered**: [Data Annotation & Curation for Physical AI](building-blocks.md#data-annotation--curation-for-physical-ai)
- **Key features (functional)**: Multi-topic, multi-format, efficient seeking, append-only writing
- **Key features (non-functional)**: Adopted by ROS 2 and NVIDIA Isaac as standard logging format
- **Competes with**: ROS bags (legacy), custom formats — on robotics data serialization
- **Openness**: `OSS-community` (MIT license)
- **Lock-in vectors**: Minimal — open format
- **Source**: [MCAP](https://mcap.dev/), [GitHub](https://github.com/foxglove/mcap)

**Platform relevance**:

- **Partnership surface**: Observability layer that any robot platform needs; MCAP as data format standard
- **Competitive surface**: Data pipeline overlaps with platform data management
- **What they need from a platform**: Integration with model training pipelines, fleet management, deployment infrastructure

**Links**: [Website](https://foxglove.dev/), [Funding](https://www.therobotreport.com/foxglove-raises-40m-scale-data-platform-roboticists/), [Foxglove 2.0](https://foxglove.dev/blog/foxglove-2-0-unifying-robotics-observability)

---

### Rerun

**Type**: `Startup`
**Stage/Scale**: $20.2M total (Seed $17M, Mar 2025, led by Point Nine). ~78 employees. Stockholm, Sweden
**About**: "The Data Layer for Physical AI" — multimodal data infrastructure for logging, visualizing, querying, and training on sensor data from robots, drones, and autonomous vehicles. Founded 2022 by Nikolaus West (CEO, ex-Volumental), Emil Ernerfeldt (CTO, creator of egui — largest Rust GUI framework), and Moritz Schiebold (COO, ex-Volumental CEO). Chief Architect Jeremy Leibs (ex-Willow Garage, created rosbag format). Team from Apple, AWS, Meta, Unity, Zipline. Open-core model: SDK is OSS (Apache-2.0 + MIT), commercial Rerun Hub for team-scale data catalog + GPU-direct training. Angel investors include Eric Jang (1X VP AI), Wes McKinney (pandas/Arrow creator). Adopted by LeRobot (Hugging Face), NVIDIA PyCuVSLAM, Meta Reality Labs (Project Aria), Google DeepMind (Brush), Unitree.

**Solutions**:

#### Rerun SDK

- **What it does**: Open-source SDK for logging, storing, querying, and visualizing multi-rate, multimodal Physical AI data. Column-chunk .rrd storage format. Built-in viewer (native + WASM browser). SDKs in Python, Rust, C++.
- **Building blocks covered**: [Sensor Data Ingestion](building-blocks.md#sensor-data-ingestion), [Robot Fleet Management & Observability](building-blocks.md#robot-fleet-management--observability)
- **Key features (functional)**: Logs images, point clouds, transforms, time series, joint states, video; timeline scrubbing with multi-view synchronization; dataframe/SQL queries; reads MCAP, LeRobot, .rrd formats; Blueprint APIs for programmatic layout; plugin system for custom views
- **Key features (non-functional)**: 11K GitHub stars, 781 forks, 78 releases. Rust-first (83.6%) for performance. WebAssembly browser viewer. Column-chunk storage 20-30x faster than naive time-series approaches
- **Competes with**: Foxglove, RViz — on robotics data visualization and debugging
- **Complements**: LeRobot, ROS 2, any robot middleware; ML training frameworks (PyTorch)
- **Openness**: `OSS-community` (Apache-2.0 + MIT dual license; no CLA required)
- **Lock-in vectors**: .rrd format is Rerun-specific (not an industry standard like MCAP)
- **Source**: [Website](https://rerun.io/), [GitHub](https://github.com/rerun-io/rerun)

#### Rerun Hub

- **What it does**: Commercial data catalog and training platform for Physical AI data. SQL-based querying across recordings, transformation layer (derived columns without copying raw data), GPU-direct dataloader for training (column-aware, codec-aware streaming).
- **Building blocks covered**: [Data Annotation & Curation for Physical AI](building-blocks.md#data-annotation--curation-for-physical-ai)
- **Key features (functional)**: SQL queries across recordings (down to columns, time ranges, values), transformations without duplicating raw data, GPU-direct training dataloader, shared viewer and recordings
- **Key features (non-functional)**: Cloud-hosted; early-access product (GA timing uncertain)
- **Competes with**: Foxglove Cloud, Scale AI — on robotics data management and curation
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary transformation engine, cloud-hosted catalog, .rrd format
- **Source**: [Website](https://rerun.io/)

**Platform relevance**:

- **Partnership surface**: Data visualization and management layer for any Physical AI platform; SDK integrates with LeRobot, ROS 2, PyTorch. Natural complement to OpenShift-based ML pipelines
- **Competitive surface**: None — Rerun has no platform components
- **What they need from a platform**: Container runtime for SDK/Viewer deployment, GPU infrastructure for Hub training features, fleet management for edge data collection

**Links**: [Website](https://rerun.io/), [GitHub](https://github.com/rerun-io/rerun), [Blog](https://rerun.io/blog), [$17M Seed announcement](https://techcrunch.com/2025/03/20/reruns-open-source-ai-platform-for-robots-drones-and-cars-revs-up-with-17m-seed/)

---

### Eka Robotics

**Type**: `Startup`
**Stage/Scale**: $163M total raised. $150M Series A (Oct 2026, a16z + F-Prime, $1.45B valuation) + $13M seed (E14 Fund). Cambridge, MA
**About**: Building Vision-Force-Action (VFA) foundation models — argues that language is a "helpful crutch" that misses the fundamental reality of force. Robots learn mass, friction, and inertia through sim-to-real RL rather than human imitation. Co-founded by MIT professor Pulkit Agrawal (Improbable AI Lab, IEEE Early Academic Career Award 2024) and ex-DeepMind researcher Tuomas Haarnoja (co-creator of SAC/Soft Actor-Critic). Team from MIT, Berkeley, Harvard, DeepMind, Boston Dynamics. Robots achieve 1,500 picks/hour (2.5× human baseline). Running undisclosed industrial pilots in pick-and-place and wire handling.

**Solutions**:

#### VFA Foundation Model

- **What it does**: Vision-Force-Action model that learns dexterous manipulation through self-supervised learning in high-fidelity simulation, then transfers to real-world via proprietary sim-to-real algorithms. Emphasizes force/torque sensing over language conditioning.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Sim-to-Real Transfer Pipeline](building-blocks.md#sim-to-real-transfer-pipeline)
- **Key features (functional)**: Force-based manipulation learning (not language-conditioned), self-supervised sim-to-real transfer, claims to bridge sim-to-real gap without human-in-the-loop
- **Key features (non-functional)**: Targets "superhuman" performance rather than human imitation
- **Competes with**: pi0/pi0.5 (VLA), GR00T N1 (VLA), GEN-1.5 (native embodied) — differentiates on force-first approach
- **Complements**: High-fidelity simulation (training environment), force/torque sensors (hardware)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary sim-to-real algorithms, proprietary VFA model
- **Source**: [Website](https://ekarobotics.com/)

**Platform relevance**:

- **Partnership surface**: VFA model needs simulation infrastructure, model serving, edge deployment
- **Competitive surface**: Minimal — focused on model, not platform
- **What they need from a platform**: High-fidelity simulation at scale, model lifecycle management, edge deployment for force control loops

**Links**: [Website](https://ekarobotics.com/), [Humanoids Daily profile](https://www.humanoidsdaily.com/news/the-era-of-eka-new-startup-unveils-vision-force-action-model-to-crack-dexterity)

---

### Encord

**Type**: `Startup`
**Stage/Scale**: (to be researched)
**About**: Data tooling company for Physical AI training data production. Originally focused on annotation and model evaluation for machine vision, Encord now operates a physical data production facility in San Leandro, CA where "pilots" generate robot training datasets using leader-follower rigs, egocentric video, and experimental modalities. Trialing brain-wave-reading headsets (from Zander Labs) that measure neural signals — error detection, intent, and surprise — during physical tasks to tag training data with cognitive state information. Core thesis: real-world physical training data is the binding constraint for robot foundation models, not compute or architecture. Estimates a dataset roughly 5x the size of YouTube's video corpus is needed for breakthrough performance. Claims densely annotated data is worth 100x sparse data while costing only 20x more to produce.

**Key People**: Vineeth Velmurugan (Head of Robot Learning, ex-OpenAI robotics, ex-Berkshire Grey)

**Focus Areas**: Physical AI training data production, data annotation, brain-wave-tagged training data, data quality

**Solutions**:

#### Encord Data Production Platform

- **What it does**: Physical data production facility and tooling pipeline for generating high-quality robot training data — including leader-follower teleoperation rigs, egocentric video capture, and experimental brain-wave headsets for cognitive state tagging.
- **Building blocks covered**: [Data Annotation & Curation for Physical AI](building-blocks.md#data-annotation--curation-for-physical-ai)
- **Key features (functional)**: Physical data production facility, leader-follower rigs, egocentric video, brain-wave cognitive state tagging (trial with Zander Labs), dense annotation pipelines
- **Key features (non-functional)**: Targets humanoid and warehouse robotics training data at scale
- **Competes with**: Scale AI, Labelbox — on Physical AI data; differentiates on physical data production (not just annotation of existing data)
- **Complements**: Robot foundation model companies (pi, Skild, Figure AI) as data supplier
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary data production pipeline, physical facility dependency
- **Source**: [TechCrunch](https://techcrunch.com/2026/07/26/are-brain-waves-the-next-unlock-for-physical-ai/)

**Platform relevance**:

- **Partnership surface**: Data production pipeline that feeds into model training infrastructure; brain-wave data as a novel modality for training data enrichment
- **Competitive surface**: Minimal — data production layer, not a platform
- **What they need from a platform**: Data pipeline integration, model training infrastructure, dataset management and versioning

**Links**: [TechCrunch (brain waves)](https://techcrunch.com/2026/07/26/are-brain-waves-the-next-unlock-for-physical-ai/)

---

### ANYbotics

**Type**: `Startup`
**Stage/Scale**: $150M+ total raised (Series B €127M, Sep 2025). Investors: Bessemer, Aramco Ventures, NGP Capital, Qualcomm Ventures, Climate Investment. Zurich, Switzerland. ETH Zurich spinout
**About**: Autonomous legged robots for industrial inspection in hazardous environments — oil/gas, power, mining, chemicals. 200+ ANYmal units shipped, conducting thousands of inspections weekly. ANYmal X (2026 launch) is world's first Ex-certified legged robot (approved for explosive atmospheres). Customers: bp, Equinor, ENI, Petrobras, SLB, Siemens Energy, GE Vernova, AWS, SAP.

**Solutions**:

#### ANYmal

- **What it does**: Quadruped inspection robot with onboard AI for autonomous navigation, stair climbing, and anomaly detection in industrial facilities. Patrols refineries, chemical plants, power stations, and mines.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime)
- **Key features (functional)**: Autonomous patrol, stair climbing, anomaly detection, CO₂ monitoring (Northern Lights CCS facility), automatic analysis and reporting
- **Key features (non-functional)**: 200+ units deployed, Ex-certified (ANYmal X), operates in hazardous/uncrewed facilities
- **Competes with**: Boston Dynamics Spot, Ghost Robotics — on industrial quadruped inspection
- **Complements**: NVIDIA (partner), SAP/AWS (enterprise integration), industrial IoT systems
- **Openness**: `Proprietary`
- **Lock-in vectors**: Vertically integrated (hardware + software), proprietary fleet management
- **Source**: [Website](https://www.anybotics.com/)

**Platform relevance**:

- **Partnership surface**: Industrial inspection needs fleet management, data analytics, integration with industrial IoT/digital twin platforms
- **Competitive surface**: Minimal — niche vertical player
- **What they need from a platform**: Fleet orchestration across sites, integration with industrial digital twins (Siemens Xcelerator, Omniverse), safety certification frameworks

**Links**: [Website](https://www.anybotics.com/), [Climate Investment](https://theaiinsider.tech/2025/09/23/anybotics-total-funding-at-150-million-after-climate-investments-joins-to-scale-autonomous-inspection-in-hazardous-sites/)

---

### Percepto

**Type**: `Startup`
**Stage/Scale**: Modi'in, Israel + Austin, TX. CEO Julien Bellanger. Multi-year contract with leading U.S. energy company
**About**: Autonomous drone inspection platform pivoting to software-first Physical AI for mission-critical infrastructure. Launched Axion (Oct 2026) — hardware-agnostic platform using 160+ specialized AI models trained on 100K+ hours of autonomous inspection data over a decade. Shift from drone OEM to SaaS infrastructure intelligence: customers can use existing drone fleets, third-party sensors, or previously collected data. Natural language queries over inspection findings. Identifies anomalies by understanding relationships between components (downed wire → surrounding infrastructure, thermal anomaly → expected asset behavior).

**Solutions**:

#### Axion Physical AI Platform

- **What it does**: Hardware-agnostic infrastructure inspection intelligence. Ingests data from any drone fleet, third-party sensors, or historical inspection archives. 160+ specialized AI models for anomaly detection, relationship-aware defect identification, and NL-queryable asset knowledge base.
- **Building blocks covered**: [Model Monitoring](building-blocks.md#model-monitoring), [Data Annotation & Curation for Physical AI](building-blocks.md#data-annotation--curation-for-physical-ai)
- **Key features (functional)**: Component-relationship-aware anomaly detection, NL query interface, multi-source data ingestion (drones, sensors, archives)
- **Key features (non-functional)**: 160+ specialized models, 100K+ hours training data, SaaS delivery, hardware-agnostic
- **Competes with**: ANYbotics (legged inspection), Field AI (autonomous exploration), DroneDeploy (drone analytics) — differentiates on software-only + decade of inspection data
- **Complements**: Drone fleet operators, energy/utility companies, industrial inspection workflows
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary models, SaaS platform
- **Source**: [Percepto](https://percepto.com/percepto-launches-hardware-agnostic-axion-platform-bringing-physical-ai-to-mission-critical-operations/)

**Platform relevance**:

- **Partnership surface**: Hardware-agnostic approach aligns with platform thinking — Axion needs infrastructure for model serving, data pipelines, and fleet integration
- **Competitive surface**: None — vertical solution
- **What they need from a platform**: Model serving infrastructure, data pipeline for multi-source ingestion, edge inference for real-time drone control, integration with industrial asset management systems

**Collaborations**: U.S. energy companies (undisclosed), drone OEMs

**Links**: [Website](https://percepto.com/), [Axion launch](https://percepto.com/percepto-launches-hardware-agnostic-axion-platform-bringing-physical-ai-to-mission-critical-operations/)

---

### Wuji Tech

**Type**: `Startup`
**Stage/Scale**: Funding undisclosed. Founded 2024. Shenzhen, China
**About**: Building biomimetic dexterous manipulation hardware — high-DOF robotic hands and teleoperation data gloves for robot foundation model training and deployment. Direct-drive actuation approach emphasizes torque transparency (backdrivable joints with minimal friction) over tactile sensor density. Hardware partner for Genesis AI's GENE foundation model stack. URDF models available for MuJoCo and Isaac Sim. Used in UniDex cross-embodiment foundation model research.

**Solutions**:

#### Wuji Hand 2

- **What it does**: 20-DOF biomimetic dexterous hand with direct-drive actuation, designed for dexterous manipulation research and humanoid robot integration. Debuted at ICRA 2026.
- **Building blocks covered**: [Robot Middleware](building-blocks.md#robot-middleware), [Sensor Data Ingestion](building-blocks.md#sensor-data-ingestion)
- **Key features (functional)**: 20 active DOF (4 per finger, full opposition with lateral abduction), MIT force-position hybrid control at 1000 Hz, FOC vector control, 0.05 Nm back-drive torque, 768-point tactile map, 6-axis IMU, three-layer design (skeleton + soft body + replaceable skin), min grasp diameter 0 mm, URDF models for simulation
- **Key features (non-functional)**: 745g, 180×80×40mm, ~15N fingertip force, 10kg static grasp, 300K+ grasp cycles (tested to ~1M), survives 80cm drops. Priced $5,500–$16,000 depending on configuration. Ethernet RJ45 interface, joint-level Python SDK
- **Competes with**: Sharpa Wave (1,000+ tactile pixels, selected for NVIDIA GR00T Reference Robot), AGILINK (AGIBOT spin-off, unicorn valuation) — differentiates on torque transparency and affordability for research labs
- **Complements**: Genesis AI (custom Genesis Hand 1.0 variant with 3ms latency), UniDex foundation model suite, any ROS 2-based robot arm (standard flange adapter for UR, Kinova, OpenArm)
- **Openness**: `Proprietary` (URDF models and Python SDK are open, hardware is proprietary)
- **Lock-in vectors**: Proprietary hardware design; open interfaces reduce lock-in
- **Source**: [Website](https://www.wuji.tech/en/hand), [Docs](https://docs.wuji.tech/docs/en/wuji-hand/latest/overview/), [GitHub](https://github.com/wuji-technology)

#### Wuji Glove

- **What it does**: Teleoperation data glove that captures hand pose and tactile pressure for robot demonstration collection and real-time teleoperation. Pairs with Wuji Hand for imitation learning data pipelines.
- **Building blocks covered**: [Sensor Data Ingestion](building-blocks.md#sensor-data-ingestion), [Data Annotation & Curation for Physical AI](building-blocks.md#data-annotation--curation-for-physical-ai)
- **Key features (functional)**: 526-point full-palm pressure sensor matrix (24×32 grid, 4mm resolution, 0.1N pressure resolution, 0–20N range) at 120 FPS; 5 electromagnetic fingertip pose receivers (6-DOF each, ≤2mm position accuracy, <5° orientation) at 120 FPS; 6-axis wrist IMU at 800 Hz (±16g accel, ±2000°/s gyro); ROS 2 teleoperation package with support for ACT, Diffusion Policy, and imitation learning pipelines
- **Key features (non-functional)**: 67.5g glove weight (192.6g with cable), ≤10ms motion-to-data latency, USB-C power (5V/1A), Ethernet data output, ≥100K press/bend cycles
- **Competes with**: MANUS Gloves, Rokoko Smartgloves, HaptX — differentiates on combined tactile+pose sensing at research-friendly price
- **Complements**: Wuji Hand (matched teleoperation pair), ROS 2 robot arms, imitation learning frameworks (ACT, Diffusion Policy)
- **Openness**: `Proprietary` (Python SDK and ROS 2 teleop package are open)
- **Lock-in vectors**: Electromagnetic tracking requires Wuji base station; open data formats reduce lock-in
- **Source**: [Website](https://www.wuji.tech/en/glove), [Docs](https://docs.wuji.tech/docs/en/wuji-glove/latest/introduction/), [ROS 2 teleop](https://github.com/wuji-technology/wuji-hand-teleop)

**Platform relevance**:

- **Partnership surface**: Hardware for robot data collection pipelines; teleoperation data feeds directly into foundation model training. Natural fit for a platform's data layer (ingest demos → train policies → deploy)
- **Competitive surface**: None — pure hardware play, needs platform infrastructure
- **What they need from a platform**: Data pipeline for teleoperation recordings, model training infrastructure, edge deployment for trained policies, fleet management for multi-robot setups

**Links**: [Website](https://www.wuji.tech/), [GitHub](https://github.com/wuji-technology), [Docs](https://docs.wuji.tech/), [UniDex paper (uses Wuji Hand)](https://arxiv.org/html/2603.22264v1), [Genesis AI partnership](https://www.humanoidsdaily.com/news/wuji-tech-confirmed-as-hardware-partner-for-genesis-ai-s-human-level-dexterity-breakthrough)

---

### Zeromatter

**Type**: `Startup`
**Stage/Scale**: $45M raised (Seed). Investors: Bessemer, Spark Capital, Brighton Park Capital, Linse Capital, AE Ventures. Founded 2021. Mountain View, CA. 87 employees
**About**: High-performance simulation platform — "one platform to build, test, and train anything." Founded by Ian Glow (ex-Tesla simulation team pioneer). Team from NVIDIA, Tesla, Cruise. Focuses on physics-based sensor simulation (cameras, LiDAR, radar, ultrasonics) producing virtual sensor data indistinguishable from reality. Serves autonomy, aerospace, automotive, agriculture, drones, and energy.

**Solutions**:

#### Zeromatter Simulation Platform

- **What it does**: Unified simulation environment with photorealistic sensor simulation, automatic environment generation, and multi-agent co-simulation for autonomous systems development.
- **Building blocks covered**: [Simulation Engines](building-blocks.md#simulation-engines), [Sim-to-Real Transfer Pipeline](building-blocks.md#sim-to-real-transfer-pipeline)
- **Key features (functional)**: Physics-based sensor models (camera, LiDAR, radar, ultrasonics), photorealistic rendering, automatic environment generation, multi-agent co-simulation, flight dynamics simulation
- **Key features (non-functional)**: Enterprise-grade, cross-domain (ground, air, sea)
- **Competes with**: Isaac Sim, Gazebo, Genesis World, Applied Intuition — on high-fidelity simulation for autonomous systems
- **Complements**: Any autonomy stack (sensor simulation input), ML training pipelines (synthetic data output)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary simulation engine, proprietary sensor models
- **Source**: [Website](https://zeromatter.com/)

**Platform relevance**:

- **Partnership surface**: Simulation layer that platform could integrate for synthetic data generation and policy evaluation
- **Competitive surface**: Simulation capabilities overlap with platform simulation offerings
- **What they need from a platform**: Integration with training pipelines, model evaluation frameworks, cloud/on-prem deployment options

**Links**: [Website](https://zeromatter.com/), [Linse Capital](https://www.linsecapital.com/portfolio/zeromatter)

---

### NODA AI

**Type**: `Startup`
**Stage/Scale**: $28.9M total ($25M Series A, Feb 2026, led by Bessemer). Strategic investment from Booz Allen Ventures (Apr 2026). Founded 2024. Austin, TX
**About**: Building vendor-agnostic, cross-platform orchestration layer for mixed-fleet autonomous operations in defense. Founded by Global War on Terrorism veterans. Coordinates manned and unmanned systems across domains (air, ground, sea) without building the vehicles themselves. Integrated with 30+ autonomous platforms. Selected by DoW to lead multi-domain collaborative autonomy orchestration.

**Solutions**:

#### NODA Orchestration Platform

- **What it does**: AI-powered reasoning engine for multi-domain autonomous systems orchestration — coordinates mixed fleets of manned and unmanned vehicles across air, ground, and maritime domains.
- **Building blocks covered**: [Robot Middleware](building-blocks.md#robot-middleware)
- **Key features (functional)**: Vendor-agnostic (30+ platform integrations), cross-domain orchestration (air/ground/sea), algorithmic warfare tactics, multi-agent coordination
- **Key features (non-functional)**: DoW and UK MoD customers, interoperable with major defense contractor systems
- **Competes with**: Anduril Lattice, Shield AI Hivemind — on autonomous systems orchestration
- **Complements**: Defense hardware platforms (any vendor), command and control systems (Booz Allen)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Defense procurement cycles, classified integrations
- **Source**: [Morningstar press release](https://www.morningstar.com/news/pr-newswire/20260226ny96396/noda-ai-raises-25-million-in-series-a-led-by-bessemer-venture-partners-to-accelerate-development-of-ai-powered-orchestration-platform-and-autonomous-plays-for-department-of-war-dow-and-intelligence-community)

**Platform relevance**:

- **Partnership surface**: Multi-domain orchestration patterns applicable to industrial multi-robot coordination
- **Competitive surface**: Defense-specific — no direct overlap with industrial platform
- **What they need from a platform**: Cross-vendor interoperability standards, real-time communication infrastructure, safety-certified runtimes

**Links**: [Bessemer funding](https://ventureburn.com/noda-ai-raises-25m-series-a-to-advance-defense-ai-platform/), [Booz Allen investment](https://investors.boozallen.com/news-releases/news-release-details/booz-allen-expands-autonomy-ecosystem-noda-ai-investment)

---

### Odyssey

**Type**: `Startup`
**Stage/Scale**: ~$340M+ total. $310M Series B (Jun 2026, AMD Ventures, AWS, IQT) + $18M Series A (Nov 2024, EQT, GV) + $9M seed (Jul 2024, GV, DCVC). NVentures/Samsung strategic investment (Feb 2026), but Series B pivoted to AMD/AWS. ~55 staff across London, Zurich, Palo Alto. Notable angels: Jeff Dean, Garry Tan, Kyle Vogt, Elad Gil, Guillermo Rauch
**About**: World model research lab building general-purpose learned simulation engines. Founded late 2023 by Oliver Cameron (ex-Cruise/Voyage CEO) and Jeff Hawke (founding engineer at Wayve). Positions as a learned simulation layer upstream of VLA policy training — multi-agent world models that generate training scenarios rather than outputting robot actions directly. PROWL adversarial RL framework and founders' AV pedigree hint at potential scope expansion into policy training. Notable for AWS/AMD pivot away from NVIDIA ecosystem after taking NVentures money. IQT (CIA-affiliated) backing signals defense as a target domain.

**Solutions**:

#### Agora-1

- **What it does**: Multi-agent world model that decouples simulation from rendering. World state model learns game dynamics directly from internal state; DiT-based rendering model generates consistent visuals from multiple independent viewpoints conditioned on shared state. Enables up to 4 agents interacting in a shared world simultaneously.
- **Building blocks covered**: [Latent World Models](building-blocks.md#latent-world-models), [Simulation Engines](building-blocks.md#simulation-engines)
- **Key features (functional)**: Multi-agent shared simulation (up to 4 agents), decoupled state/rendering architecture, direct state manipulation for novel scenario generation, consistent multi-viewpoint rendering, PROWL adversarial RL integration
- **Key features (non-functional)**: Real-time generation, scalable state representation (architecturally unbounded agent count)
- **Competes with**: Cosmos (NVIDIA), Genie 3 (Google DeepMind), Marble (World Labs), GameNGen — differentiates on multi-agent shared simulation; all competitors are single-agent
- **Complements**: VLA policies (pi0, GR00T, Helix) as downstream consumers of generated training data
- **Openness**: `Proprietary`
- **Lock-in vectors**: AWS/Trainium compute dependency, proprietary state representation format
- **Source**: [Agora-1 blog post](https://odyssey.ml/introducing-agora-1)

#### Odyssey-2 Max

- **What it does**: Physics-accurate world generation model for realistic environment simulation.
- **Building blocks covered**: [Latent World Models](building-blocks.md#latent-world-models)
- **Key features (functional)**: Accurate physics simulation in generated worlds
- **Competes with**: Cosmos-Predict2.5 — on physics-faithful video world generation
- **Openness**: `Proprietary`
- **Source**: [TechCrunch coverage](https://techcrunch.com/2025/05/28/odysseys-new-ai-model-streams-3d-interactive-worlds/)

#### Starchild-1

- **What it does**: Real-time multimodal world model — first model to generate interactive worlds in real time across multiple modalities.
- **Building blocks covered**: [Latent World Models](building-blocks.md#latent-world-models)
- **Key features (functional)**: Real-time generation, multimodal output
- **Competes with**: Genie 3 — on real-time interactive world generation
- **Openness**: `Proprietary`
- **Source**: [Odyssey website](https://odyssey.ml)

**Implied reference architecture**: Learned simulation engine that replaces or augments hand-authored simulators (Isaac Sim, MuJoCo) in the robot training pipeline. Odyssey world models generate diverse multi-agent training scenarios; downstream VLA/policy models consume these for training. PROWL framework creates a co-evolutionary loop where agents stress-test world models and world models challenge agents. Does not own the policy layer or hardware — expects partners for downstream deployment.

**Platform relevance**:

- **Partnership surface**: Learned simulation as a service — could complement platform-hosted robot training pipelines. Multi-agent coordination scenarios for fleet robotics. Defense simulation for multi-domain autonomous operations.
- **Competitive surface**: Overlaps with simulation & synthetic data building block; competes for the "world model as training data generator" role that Cosmos fills in NVIDIA's stack.
- **What they need from a platform**: Scalable compute infrastructure (AWS/Trainium currently), data pipelines for training data ingestion, deployment infrastructure for serving world models to downstream policy training.

**Collaborations**: AWS (preferred cloud, Trainium compute), AMD Ventures (GPU alternative), IQT (defense applications)

**Links**: [Website](https://odyssey.ml), [Agora-1](https://odyssey.ml/introducing-agora-1), [Series B coverage](https://techfundingnews.com/odyssey-310m-series-b-nvidia-amazon-amd-ai-world-models/)

---

### Perceptron

**Type**: `Startup`
**Stage/Scale**: (newly announced Aug 2026)
**About**: Founded by former Meta AI researchers to bring visual AI systems to industrial and manufacturing applications. Focused on factory-floor visual intelligence — bridging the gap between research-grade computer vision (DINO, SAM, V-JEPA) and production industrial deployment. Exit from stealth reported Aug 2026.

**Solutions**:

#### Industrial Visual AI

- **What it does**: Visual AI systems for factory floor applications — quality inspection, process monitoring, and manufacturing automation using foundation model-based perception.
- **Building blocks covered**: [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime)
- **Key features (functional)**: Factory-floor visual AI, foundation model-based perception for manufacturing
- **Key features (non-functional)**: Founded by ex-Meta researchers with DINO/SAM expertise
- **Competes with**: Cognex, Keyence, Landing AI — on industrial visual inspection; differentiates on foundation model approach
- **Complements**: Robot middleware (ROS2), edge inference runtimes
- **Openness**: (to be determined)
- **Lock-in vectors**: (to be determined)
- **Source**: [TechCrunch coverage](https://techcrunch.com/)

**Links**: (to be populated)

---

### NEURA Robotics

**Type**: `Startup`
**Stage/Scale**: Series C — up to $1.4B raised (Jun 2026, milestone-contingent) at $7B valuation. Largest private financing round by a German company. Investors: Tether (lead), Amazon, NVIDIA, Qualcomm, Bosch, Schaeffler, European Investment Bank. ~1,200 employees
**About**: German humanoid robotics company building "cognitive robots" with integrated perception and AI. Flagship 4NE-1 humanoid priced at ~$98K. Orderbook and deployment pipeline exceed $1B. Partnership with AWS for global rollout of Neuraverse training platform. Plans to scale to multi-million unit production by 2030 via "Neura Gyms" training environments. Large-scale shipments expected late 2026.

**Solutions**:

#### 4NE-1

- **What it does**: Humanoid robot with integrated cognitive capabilities for industrial and commercial deployment.
- **Building blocks covered**: [Robot Hardware Platforms](building-blocks.md#robot-hardware-platforms), [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Integrated perception and AI, cognitive robot control
- **Key features (non-functional)**: ~$98K price point, serial production scaling to multi-million units by 2030
- **Competes with**: Figure AI Figure 03, Unitree G1/H2, Agility Digit, 1X NEO — on humanoid robots for industrial deployment
- **Complements**: NVIDIA (investor, simulation/training), AWS (Neuraverse deployment)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Vertically integrated hardware + software, proprietary Neuraverse platform
- **Source**: [Website](https://neura-robotics.com/)

**Platform relevance**:

- **Partnership surface**: Humanoid hardware platform for third-party software; AWS/NVIDIA ecosystem alignment
- **Competitive surface**: Vertically integrated — limited platform interop
- **What they need from a platform**: Fleet management, sim-to-real training infrastructure, edge deployment, safety certification

**Collaborations**: Amazon (investor + AWS partnership), NVIDIA (investor), Bosch (investor), Schaeffler (investor)

**Links**: [Website](https://neura-robotics.com/), [Series C announcement](https://neura-robotics.com/record-series-c/), [Sifted coverage](https://sifted.eu/articles/neura-robotics-1-4bn-series-c)

---

### UBTech Robotics

**Type**: `Startup`
**Stage/Scale**: Public (HKEX: 9880). Shenzhen, China
**About**: Chinese humanoid robotics company. Launched U1 companion humanoid (Sep 2026) — the first mass-market consumer humanoid robot with 13,000+ pre-orders before first deliveries began mid-September 2026. Targets household companionship and assistance. Previously known for Walker series industrial humanoids and Yanshee educational robots.

**Solutions**:

#### U1

- **What it does**: Consumer companion humanoid robot designed for household interaction, companionship, and basic assistance tasks.
- **Building blocks covered**: [Robot Hardware Platforms](building-blocks.md#robot-hardware-platforms)
- **Key features (functional)**: Consumer-oriented humanoid, household companionship and assistance
- **Key features (non-functional)**: 13,000+ pre-orders, first consumer deliveries mid-September 2026, first mass-market consumer humanoid
- **Competes with**: 1X NEO, Figure AI Figure 03 (home segment), Tesla Optimus — on consumer humanoid robotics
- **Openness**: `Proprietary`
- **Lock-in vectors**: Vertically integrated hardware + software
- **Source**: [Website](https://www.ubtrobot.com/)

**Platform relevance**:

- **Partnership surface**: Consumer humanoid hardware platform; mass-market scale could drive demand for cloud-based AI services and fleet management
- **Competitive surface**: Minimal — consumer hardware focus
- **What they need from a platform**: Cloud AI services, OTA update infrastructure, consumer fleet management

**Links**: [Website](https://www.ubtrobot.com/)

---

### XPeng Robotics (Dogotix)

**Type**: `Startup`
**Stage/Scale**: Raised $900M+ (Aug 2026). Valuation $6.3B+. Robotics unit of XPeng Inc. (NYSE: XPEV)
**About**: XPeng's robotics division (operating as Dogotix) building the IRON humanoid robot. Spun out from XPeng's automotive AI platform, leveraging shared perception and planning technology. Targeting mass production by end of 2026.

**Solutions**:

#### IRON

- **What it does**: Humanoid robot platform leveraging XPeng's automotive AI stack for perception, planning, and control.
- **Building blocks covered**: [Robot Hardware Platforms](building-blocks.md#robot-hardware-platforms), [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Automotive-derived perception and planning, humanoid locomotion and manipulation
- **Key features (non-functional)**: Mass production targeted end of 2026; backed by $900M+ funding at $6.3B+ valuation
- **Competes with**: Unitree G1/H2, Figure AI Figure 03, NEURA 4NE-1 — on humanoid robots for commercial deployment
- **Openness**: `Proprietary`
- **Lock-in vectors**: XPeng ecosystem, Chinese supply chain
- **Source**: (to be populated)

**Platform relevance**:

- **Partnership surface**: Volume humanoid hardware from an automotive-robotics crossover; shared AV/robotics platform technology
- **Competitive surface**: Vertically integrated — limited platform interop
- **What they need from a platform**: Robot middleware, fleet management, sim-to-real training infrastructure

**Links**: (to be populated)

---

### AGIBOT

**Type**: `Startup`
**Stage/Scale**: Major Chinese humanoid robotics company. Shanghai. Co-founded by Peng Zhihui (President, CTO). Backed by major Chinese investors
**About**: Full-stack humanoid robotics company building both hardware platforms and AI foundation models. Third-generation humanoid hardware (AHA3) is first commercial "Three Intelligences in One" platform integrating locomotion, interaction, and task execution. WITA-Omni omni-modal foundation model integrates visual perception, speech, real-time dialogue, facial expressions, and physical actions — ranks #1 on Daily-Omni benchmark. GO-3 next-gen embodied AI foundation model in preview. Link-U OS 1.0 robot operating system launched alongside G2 Max industrial robot. Introduced "Worken" productivity metric (Effective Intelligent Work Hours = Active Robots × Autonomous Hours × Output Efficiency Ratio). Expanding through AGIBOT WORLD 2026, MEgo product family, and Genie Sim 3.0.

**Solutions**:

#### AHA3 Humanoid Architecture

- **What it does**: Third-generation humanoid hardware platform integrating locomotion, interaction, and task execution intelligence with advances in motor-drive technology, integrated computing, Wi-Fi 6 and 5G connectivity.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Three-intelligences-in-one architecture, high-speed connectivity, integrated computing
- **Key features (non-functional)**: Commercial production platform, not just research prototype
- **Openness**: `Proprietary`

#### WITA-Omni Foundation Model

- **What it does**: Omni-modal foundation model integrating visual perception, speech, real-time dialogue, facial expressions, and physical actions into continuous interaction system. Supports full-duplex conversation with coordinated speech and movement.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Agentic Framework](building-blocks.md#agentic-framework)
- **Key features (functional)**: Full-duplex conversation, coordinated speech + movement, on-device deployment
- **Key features (non-functional)**: #1 on Daily-Omni benchmark for embodied interaction
- **Competes with**: GR00T N1.7/N2 (NVIDIA), pi0 (Physical Intelligence), Gemini Robotics (Google) — on VLA/multimodal robot foundation models
- **Openness**: `Proprietary`

#### Link-U OS 1.0

- **What it does**: Robot operating system for AGIBOT hardware platforms. Launched alongside G2 Max industrial robot.
- **Building blocks covered**: [Robot Middleware](building-blocks.md#robot-middleware)
- **Competes with**: ROS 2 (OSRA), Isaac ROS (NVIDIA), Intrinsic Core (Google) — on robot middleware/OS
- **Openness**: `Proprietary`

**Platform relevance**:

- **Partnership surface**: Chinese ecosystem — limited direct partnership surface for Red Hat. Technical indicators (WITA-Omni rankings, AHA3 architecture) signal the competitive bar for humanoid AI
- **Competitive surface**: Link-U OS competes with open robot middleware. WITA-Omni competes with GR00T/pi0 for VLA leadership
- **What they need from a platform**: Likely building internal infrastructure; Chinese companies typically vertically integrated

**Collaborations**: NVIDIA (GR00T N models adopted), Genie Sim 3.0

**Links**: [Website](https://www.agibot.com/), [Innovation Day announcement](https://www.agibot.com/article/231/detail/131.html)

---

### Prometheus

**Type**: `Startup`
**Stage/Scale**: Series B — $12B raised (Jun 2026) at $41B valuation. Total funding >$18B (including $6.2B Series A, late 2025). Investors: JPMorgan, BlackRock, Goldman Sachs, DST Global, Arch Venture Partners, Jeff Bezos. ~150 employees across San Francisco, London, and Zurich
**About**: Building an "artificial general engineer" — AI that compresses the full design-to-manufacturing cycle for complex physical products (jet engines, drug compounds, chip designs). Co-led by Jeff Bezos (co-CEO) and Vik Bajaj (co-CEO, Stanford professor, co-founder of Alphabet's Verily). Team recruited from xAI, Meta, OpenAI, and DeepMind. Treats the entire design-to-manufacturing pipeline as an end-to-end AI problem rather than augmenting individual steps. Also raising "tens of billions" for a holding company to acquire businesses disrupted by industrial AI. Technical details remain undisclosed; emphasis on large compute budgets implies large-scale model training over physical/engineering data.

**Focus Areas**: AI-driven physical product design and manufacturing, generative engineering, industrial AI

**Platform relevance**:

- **Partnership surface**: If successful, Prometheus's AI-designed physical products would need manufacturing infrastructure, digital twins, and simulation validation
- **Competitive surface**: Targets industrial design/manufacturing AI — distinct from robotics platforms but overlaps on simulation and physics-informed ML
- **What they need from a platform**: Simulation infrastructure for design validation, physics-informed ML frameworks, manufacturing digital twins

**Links**: [TechCrunch](https://techcrunch.com/2026/06/11/jeff-bezoss-prometheus-raises-12b-to-build-an-artificial-general-engineer-for-the-physical-world/), [GeekWire](https://www.geekwire.com/2026/bezos-ai-startup-prometheus-raises-12b-at-41b-valuation-and-the-ceos-explain-what-theyre-doing/), [Axios](https://www.axios.com/2026/06/11/prometheus-bezos-industrial-ai)

---

### WIRobotics

**Type**: `Startup`
**Stage/Scale**: Undisclosed funding. South Korea (KOREATECH-affiliated). Part of Physical AI Fellowship (AWS + NVIDIA + MassRobotics)
**About**: Humanoid robot startup building ALLEX, an upper-body humanoid with 48 degrees of freedom designed to use human tools in existing workspaces rather than requiring environment redesign. Hardware emphasizes low friction, low inertia, and high backdrivability for force-sensitive manipulation. Head of AI Chris Ryu (ex-Google DeepMind, Figure, Amazon Frontier AI & Robotics). Fine-tunes NVIDIA GR00T N1.7 on real teleoperation data — achieved 100% drill grasp success and 50% bolt-tightening alignment. Key finding: data quality proved more valuable than data volume for VLA fine-tuning.

**Solutions**:

#### ALLEX Humanoid Platform

- **What it does**: Upper-body humanoid robot with highly dexterous hands and whole-body force sensing, designed for tool use in industrial settings (assembly, maintenance, inspection). Trained via imitation learning on teleoperated demonstrations.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: 48-DoF upper body, tool-use manipulation (drills, wrenches), GR00T N1.7 fine-tuning, LeRobot v2 data format
- **Key features (non-functional)**: High backdrivability for safe force interaction, continuous physical feedback
- **Competes with**: Figure (humanoid tool use), NEURA (cognitive humanoid), 1X (general humanoid) — differentiates on force-sensitive tool manipulation
- **Complements**: NVIDIA (GR00T VLA), AWS (GPU training), MassRobotics (fellowship)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary hardware, proprietary training data
- **Source**: [AWS Physical AI Blog](https://aws.amazon.com/blogs/physical-ai/how-wirobotics-is-teaching-humanoid-robots-to-use-human-tools-with-aws-and-nvidia/)

**Platform relevance**:

- **Partnership surface**: Uses GR00T N1.7 + LeRobot pipeline — validates the NVIDIA VLA fine-tuning workflow that Red Hat's training infra could serve
- **Competitive surface**: None — hardware + model company, not platform
- **What they need from a platform**: GPU training infrastructure (currently AWS EC2 g7e), model lifecycle management, edge deployment for real-time force control

**Collaborations**: NVIDIA (GR00T N1.7), AWS (Physical AI Fellowship, EC2 training), MassRobotics (fellowship)

**Links**: [Website](https://corp.wirobotics.com/), [AWS Physical AI Blog](https://aws.amazon.com/blogs/physical-ai/how-wirobotics-is-teaching-humanoid-robots-to-use-human-tools-with-aws-and-nvidia/)

---

### Telexistence

**Type**: `Startup`
**Stage/Scale**: Japanese robotics startup, 300+ robots deployed in major convenience-store chains. Participates in Physical AI Fellowship (AWS + NVIDIA + MassRobotics, 2nd cohort)
**About**: Full-stack robotics company (hardware + AI) building robots for physical retail environments — convenience stores in Japan. Owns the entire stack from robot hardware (TX-G2) to VLA model training. Currently runs VLA models mapping observations to motor commands, trained on teleoperation data. Notable for conducting one of the first real-world evaluations of NVIDIA's DreamZero World Action Model (14B parameters) for convenience-store tasks, with mixed results: 45% sim success on place tasks but 0% real-to-sim transfer, revealing fundamental domain gaps in joint distributions and state scales. Key operational insight: inference at ~583ms/step on B200 GPU (8× faster than RTX PRO 6000 via DiT caching and reduced denoising steps).

**Solutions**:

#### TX-G2 Robot + VLA Stack

- **What it does**: Humanoid-style robot for convenience-store tasks (cashier scanning, bag packing, shelf picking) with multi-camera VLA control (head + two wrist cameras).
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Sim-to-Real Transfer Pipeline](building-blocks.md#sim-to-real-transfer-pipeline)
- **Key features (functional)**: VLA-based manipulation, teleoperation data collection, DreamZero WAM evaluation (NVIDIA 14B world action model)
- **Key features (non-functional)**: 300+ robots deployed in live retail, multi-chain convenience-store operations
- **Competes with**: Covariant (acquired by Amazon) on retail manipulation — differentiates on full-stack ownership and Japanese retail focus
- **Complements**: NVIDIA (DreamZero, GR00T ecosystem), AWS (HyperPod training)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary hardware, proprietary training data from 300+ deployed robots
- **Source**: [AWS Physical AI Blog](https://aws.amazon.com/blogs/physical-ai/bringing-a-frontier-world-model-to-the-convenience-store-inside-telexistences-dreamzero-experiment-on-aws/)

#### DreamZero Evaluation (PoC)

- **What it does**: Evaluated NVIDIA's DreamZero WAM (14B params) as alternative to production VLA. DreamZero jointly generates action trajectories and multi-camera future video — robot "imagines" scene changes before acting.
- **Building blocks covered**: [Latent World Models](building-blocks.md#latent-world-models), [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Multi-camera video generation + action prediction, fine-tuned from DROID-AgiBot checkpoint, GenAI data curation pipeline (flagged ~39% noisy episodes)
- **Key features (non-functional)**: Trained on EC2 p6-b200.48xlarge (8× B200), evaluated in Genie Sim 3.0. Best sim result: 45% success. Real-to-sim transfer: 0% — cross-embodiment gap between AgiBot G1 pretraining and TX-G2 deployment
- **Openness**: `Proprietary` (NVIDIA DreamZero model, Telexistence data)
- **Source**: [AWS Physical AI Blog](https://aws.amazon.com/blogs/physical-ai/bringing-a-frontier-world-model-to-the-convenience-store-inside-telexistences-dreamzero-experiment-on-aws/)

**Platform relevance**:

- **Partnership surface**: Validates real-world VLA deployment at scale (300+ robots). DreamZero evaluation provides ground-truth data on world model transfer gaps — relevant for sim2real primer
- **Competitive surface**: None — vertical solution provider
- **What they need from a platform**: GPU training infrastructure (currently AWS), cross-embodiment model adaptation, edge inference optimization (583ms/step too slow for real-time manipulation)

**Collaborations**: NVIDIA (DreamZero evaluation, Physical AI Fellowship), AWS (Physical AI Fellowship, HyperPod training), MassRobotics (fellowship)

**Links**: [Website](https://tx-inc.com/en/), [AWS Physical AI Blog — DreamZero](https://aws.amazon.com/blogs/physical-ai/bringing-a-frontier-world-model-to-the-convenience-store-inside-telexistences-dreamzero-experiment-on-aws/)

---

### Tripo AI

**Type**: `Startup`
**Stage/Scale**: ~$200M raised across consecutive Series A rounds. Latest: $150M Series A3 (Jul 2026). Previous: $50M (Mar 2026, led by Alibaba, Baidu Ventures). Investors: Geely Capital, INCE Capital, Genesis Capital, CoStone Capital, 4399 Network, Giant Network. Beijing, China
**About**: 3D foundation model company building text/image-to-3D generation and interactive world models. Platform serves 6.5M+ creators, 90K+ developers, with ~100M 3D assets generated. Key differentiator: generates production-ready 3D with usable geometry, topology, and export formats — not just visual output. Project Eden world model research preview decouples state simulation from rendering, enabling persistent physics-aware environments for robotics simulation and digital twins.

**Solutions**:

#### Tripo 3D Foundation Models

- **What it does**: AI-powered 3D asset generation from text, images, or sketches — produces production-ready meshes with proper topology, texturing, rigging, and export formats for game engines, simulation, and manufacturing.
- **Building blocks covered**: [Simulation Engines](building-blocks.md#simulation-engines), [Data Annotation & Curation for Physical AI](building-blocks.md#data-annotation--curation-for-physical-ai)
- **Key features (functional)**: Tripo H3.1 (high-detail generation), Tripo P1.0 (polygon mesh trained on native mesh data for game engines and robotics simulation), 8K Texture Generation, Segmentation V2, auto rigging and animation
- **Key features (non-functional)**: 6.5M+ creators, 90K+ developers, ~100M assets generated. Integrates with Blender, Unity, Unreal Engine, ComfyUI, Godot
- **Competes with**: Marble (World Labs), Meshy, Luma AI — on AI 3D generation; differentiates on production-ready mesh quality
- **Complements**: Simulation engines (3D asset pipeline), robot training pipelines (synthetic 3D environments)
- **Openness**: `Proprietary` (API available)
- **Lock-in vectors**: Proprietary models, API-based access
- **Source**: [Website](https://www.tripo3d.ai/)

#### Project Eden

- **What it does**: World model research preview generating persistent, editable 3D environments with decoupled state simulation and rendering — environments maintain state over time with physics, memory, and multi-agent interaction support.
- **Building blocks covered**: [Simulation Engines](building-blocks.md#simulation-engines), [Latent World Models](building-blocks.md#latent-world-models)
- **Key features (functional)**: Persistent worlds with physics, decoupled state/rendering architecture, multi-agent interaction, editable environments
- **Competes with**: Genie 3, Marble, Agora-1 (Odyssey) — on interactive world generation for simulation
- **Openness**: `Proprietary` (research preview)
- **Source**: [Unite.AI coverage](https://www.unite.ai/tripo-ai-raises-150m-series-a3-as-3d-foundation-models-move-toward-interactive-worlds/)

**Platform relevance**:

- **Partnership surface**: 3D asset generation pipeline for simulation and digital twin construction; Project Eden as simulation environment for robot training
- **Competitive surface**: Overlaps with simulation asset generation and synthetic data pipelines
- **What they need from a platform**: Integration with robot simulation environments (Isaac Sim, Genesis World), physics validation, deployment infrastructure for 3D generation at scale

**Links**: [Website](https://www.tripo3d.ai/), [GlobeNewswire ($200M raise)](https://www.globenewswire.com/news-release/2026/06/01/3304603/0/en/tripo-ai-raises-nearly-200-million-in-series-a-and-series-a-financing-to-advance-ai-3d-and-world-model-roadmap.html), [SiliconANGLE ($150M A3)](https://siliconangle.com/2026/07/02/tripo-ai-secures-additional-150m-funding-enhance-3d-world-models/)

---

### Mistral AI

**Type**: `Startup`
**Stage/Scale**: Raising ~EUR 3B at ~EUR 20B valuation (2026). Paris, France
**About**: European LLM company now entering embodied AI. Acquired Emmi AI (Austria, May 2026) to build its AI Science Robotics group. Robostral Navigate (July 2026) is first robotics product: 8B-parameter VLM for single-RGB-camera robot navigation. Partnerships with Airbus and BMW signal industrial focus.

**Solutions**:

#### Robostral Navigate

- **What it does**: 8B-parameter VLM for embodied navigation from a single RGB camera. Accepts natural-language instructions and image history, outputs pointing-based waypoints (image coordinates + orientation) for hardware-agnostic deployment on wheeled, legged, and flying robots.
- **Building blocks covered**: [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Pointing-based navigation robust to camera intrinsics and world scale; fallback to displacement commands when target is outside field of view; trained entirely in simulation (~400K trajectories across 6K scenes); prefix-caching with tree-based attention masking reduces training tokens by 22x; CISPO online RL algorithm for failure recovery (+3.2% success rate)
- **Key features (non-functional)**: 76.6% success on unseen R2R-CE benchmark (beats multi-sensor systems by 4.5 pts, best single-camera by 9.7 pts); hardware-agnostic across wheeled, legged, and flying platforms; built fully in-house (no existing open-source VLMs)
- **Competes with**: GR00T N1, pi0, Gemini Robotics — on robot foundation models; differentiates on navigation-only scope with single-camera simplicity
- **Complements**: Robot middleware (ROS2), simulation platforms (training pipeline), fleet management systems
- **Openness**: `Proprietary` (no open release announced)
- **Lock-in vectors**: Proprietary model, potential Mistral API dependency
- **Source**: [Announcement](https://mistral.ai/news/robostral-navigate/)

**Platform relevance**:

- **Partnership surface**: Navigation model as a building block for mobile robot platforms; single-camera approach lowers hardware barrier for fleet deployment
- **Competitive surface**: Minimal — navigation-only scope, no platform ambitions yet
- **What they need from a platform**: Edge deployment infrastructure, robot middleware integration, fleet management, model serving for real-time inference

**Collaborations**: Airbus, BMW (industrial partnerships), Emmi AI (acquired May 2026)

**Links**: [Website](https://mistral.ai/), [Robostral Navigate](https://mistral.ai/news/robostral-navigate/)

---

### Stereolabs

**Type**: `Startup` (acquired by Ouster, Feb 2026)
**Stage/Scale**: $1.88M seed funding (Nov 2013), bootstrapped to exit. Acquired by Ouster (lidar company) for undisclosed amount in Feb 2026. San Francisco, USA. 57 employees. Founder/CEO: Cecile Schmollgruber
**About**: AI perception technology for automation based on stereo vision and spatial AI. Develops ZED camera family (stereo depth cameras) and ZED SDK spatial perception platform used by 100K+ developers and 22K+ businesses. Acquisition by Ouster (lidar) represents sensor fusion convergence: camera (stereo vision) + lidar for comprehensive spatial perception. TERRA AI (unified foundation model in ZED SDK 5.0) delivers multi-task vision: depth, semantic, objects, occupancy in real-time on embedded GPUs.

**Solutions**:

#### ZED Camera Family

- **What it does**: Stereo cameras for depth sensing and spatial perception in robotics, autonomous vehicles, and smart infrastructure. ZED X Nano targets robot manipulation and humanoids ("Physical AI"), ZED X for industrial/outdoor, ZED 2i for indoor robotics.
- **Building blocks covered**: [Sensor Data Ingestion](building-blocks.md#sensor-data-ingestion), [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime)
- **Key features (functional)**: Stereo depth + color capture, centimeter-level precision, 4K resolution (ZED X One), global shutter options, operates 24/7 in indoor/outdoor conditions
- **Key features (non-functional)**: Used in Monarch Tractors (autonomous electric tractors), 1,800+ scientific publications, compatible with ROS/ROS2, NVIDIA Jetson, Unity, Unreal Engine
- **Competes with**: Intel RealSense (discontinued), Luxonis OAK-D, Azure Kinect — on stereo depth cameras for robotics
- **Complements**: Robot middleware (ROS2), simulation platforms (Isaac Sim, Gazebo), robot foundation models (pi0, GR00T)
- **Openness**: `Proprietary` (hardware + software)
- **Lock-in vectors**: ZED SDK proprietary, camera hardware dependency
- **Source**: [Website](https://www.stereolabs.com/)

#### ZED SDK 5.0 with TERRA AI

- **What it does**: Spatial perception SDK with unified foundation model (TERRA AI) for multi-task AI vision: depth estimation, semantic segmentation, object detection, occupancy mapping in real-time on embedded GPUs/NPUs.
- **Building blocks covered**: [Edge AI Inference Runtime](building-blocks.md#edge-ai-inference-runtime), [Robot Foundation Models](building-blocks.md#robot-foundation-models)
- **Key features (functional)**: Multi-task vision model, 2-megapixel depth maps in 30ms on Jetson Orin Nano 8GB, 5× faster than previous version, superior accuracy in challenging conditions (low-light, reflective surfaces, fog, rain)
- **Key features (non-functional)**: 100K+ developers, integrations with ROS2, OpenCV, Docker, Python, C++, C#, TensorFlow, PyTorch, Nav2
- **Competes with**: NVIDIA Isaac perception stack, custom stereo vision pipelines — on spatial AI middleware
- **Complements**: NVIDIA Jetson (target hardware), ROS2 (integration), robot platforms
- **Openness**: `Proprietary` (closed SDK)
- **Lock-in vectors**: Requires ZED cameras, proprietary API
- **Source**: [ZED SDK 5.0 announcement](https://www.stereolabs.com/blog/introducing-zed-sdk-50)

**Platform relevance**:

- **Partnership surface**: Post-Ouster acquisition, potential lidar + stereo camera sensor fusion offerings for Physical AI perception; TERRA AI as spatial perception model; Jetson integration validates edge AI use case
- **Competitive surface**: Proprietary perception stack competes with open alternatives (ROS2 perception, Isaac ROS)
- **What they need from a platform**: Robot middleware integration, edge deployment infrastructure, model serving for TERRA AI inference

**Collaborations**: Ouster (acquired Feb 2026, lidar + camera fusion), Monarch Tractors (autonomous tractor deployment), NVIDIA (Jetson integration)

**Links**: [Website](https://www.stereolabs.com/), [GitHub (ZED SDK)](https://github.com/stereolabs/zed-sdk), [ZED SDK 5.0 with TERRA AI](https://www.prweb.com/releases/stereolabs-unveils-zed-sdk-5-with-terra-ai-revolutionizing-vision-based-sensing-302405461.html), [Crunchbase](https://www.crunchbase.com/organization/stereolabs)

---

### PhysicsX

**Type**: `Startup`
**Stage/Scale**: Series C — $489M cumulative funding, $2.4B valuation (mid-2026). London, UK
**About**: Trains deep learning surrogate models ("Large Physics Models") on high-fidelity simulation data to predict aerodynamics, thermal behavior, and structural stress in seconds vs hours/days for traditional simulation. Strategic investors include Siemens, Applied Materials, NVIDIA NVentures, and Temasek (Series C lead). Production deployments at General Motors (aero cycle cut from 2 weeks to minutes) and Jaguar Land Rover.

**Focus Areas**: Neural surrogates for CFD/FEA, automotive aerodynamics, thermal simulation, structural analysis

**Physical AI Relevance**:

- Directly competes with Emmi AI (Mistral) and Ansys SimAI on neural surrogate models for industrial simulation
- Siemens partnership provides integration path into industrial digital twin workflows
- NVIDIA investment suggests potential PhysicsNeMo integration

**Products/Solutions**:

- Neural surrogate training platform — proprietary. Trains on customer's existing simulation data
- Forward-deployed engineering team model (similar to Mistral Forge)

- **Building blocks covered**: [Physics-Informed ML Frameworks](building-blocks.md#physics-informed-ml-frameworks)
- **Competes with**: Emmi AI (Mistral), Ansys SimAI, Altair PhysicsAI — on industrial neural surrogates
- **Complements**: NVIDIA PhysicsNeMo (compute substrate), Siemens SimCenter (upstream simulation data)
- **Openness**: `Proprietary`
- **Lock-in vectors**: Proprietary models, proprietary training platform
- **Source**: [PhysicsX](https://www.physicsx.ai/)

**Links**: [Website](https://www.physicsx.ai/), [Series C announcement](https://www.techtimes.com/articles/318582/20260617/physics-ai-slashes-engineering-simulation-days-seconds-physicsx-raises-300m.htm)

---

### Pasteur Labs

**Type**: `Startup`
**Stage/Scale**: Early-stage. Paris / New York
**About**: Building a "Simulation Intelligence Platform" for AI-driven physics simulation. Acquired AI startup FOSAI (2026) to expand into space and defense applications. Deploying pre-release platform to dual-use (civil/defense) customers. Less public information available than PhysicsX; watch for further announcements.

**Focus Areas**: AI-driven physics simulation, space and defense applications, simulation intelligence

**Physical AI Relevance**:

- Emerging competitor in neural surrogate space alongside PhysicsX and Emmi AI (Mistral)
- FOSAI acquisition signals defense/aerospace focus — potential overlap with Mistral's Airbus deals
- Pre-release stage — limited public evidence of production deployments

**Products/Solutions**:

- Simulation Intelligence Platform — proprietary, pre-release

- **Building blocks covered**: [Physics-Informed ML Frameworks](building-blocks.md#physics-informed-ml-frameworks)
- **Competes with**: PhysicsX, Emmi AI (Mistral), Ansys SimAI — on AI-driven physics simulation
- **Openness**: `Proprietary`
- **Source**: [Pasteur Labs FOSAI acquisition](https://www.prnewswire.com/news-releases/pasteur-labs-acquires-ai-startup-fosai-to-accelerate-adoption-of-ai-driven-physics-simulation-for-space--defense-applications-302535200.html)

**Links**: [FOSAI acquisition PR](https://www.prnewswire.com/news-releases/pasteur-labs-acquires-ai-startup-fosai-to-accelerate-adoption-of-ai-driven-physics-simulation-for-space--defense-applications-302535200.html)

---

## OSS Communities

*Open-source communities and foundations governing key Physical AI infrastructure*

### Open Robotics / OSRA

**Type**: `OSS Community`
**About**: Governs ROS2 (Robot Operating System 2) and Gazebo — the de facto standard middleware and simulation platform for robotics research and increasingly for production deployments. ROS2 provides the publish-subscribe communication layer, hardware abstraction, and tool ecosystem that most robot software builds on. Gazebo provides physics-based simulation integrated with ROS2.

**Focus Areas**: Robot middleware, simulation, hardware abstraction, interoperability standards

**Key Projects**:

- **ROS2**: Middleware framework — DDS-based communication, lifecycle management, real-time capable. Building block: [Robot Middleware](building-blocks.md#robot-middleware)
- **Gazebo**: Multi-physics simulation with ROS2 integration, sensor simulation, environment modeling. Building block: [Simulation Engines](building-blocks.md#simulation-engines)

**Openness**: `OSS-community` (Apache 2.0)

**Platform relevance**:

- **Partnership surface**: ROS2 is the integration layer most robot platforms must support; Gazebo is baseline simulation
- **Competitive surface**: Minimal — community-governed, not commercially competitive
- **What they need from a platform**: Better cloud deployment, fleet management, model serving integration, real-time performance improvements

**Links**: [ROS2](https://www.ros.org/), [Gazebo](https://gazebosim.org/), [GitHub](https://github.com/ros2)

---

### vLLM Community

**Type**: `OSS Community`
**About**: Community developing vLLM — the leading open-source inference engine for large language models — and vLLM-Omni, which extends it to serve multimodal and Physical AI models (world models, VLAs, video-action models). Relevant as the emerging model serving layer for Physical AI workloads.

**Focus Areas**: Model serving, inference optimization, multimodal serving, Physical AI model deployment

**Key Projects**:

- **vLLM**: High-throughput LLM inference engine with PagedAttention. Building block: [Model Serving for Physical AI](building-blocks.md#model-serving-for-physical-ai)
- **vLLM-Omni**: Extension for multimodal and Physical AI model serving. Building block: [Model Serving for Physical AI](building-blocks.md#model-serving-for-physical-ai)

**Openness**: `OSS-community` (Apache 2.0)

**Platform relevance**:

- **Partnership surface**: Model serving backbone for Physical AI platforms, integration with robot middleware
- **Competitive surface**: Minimal — open-source serving layer
- **What they need from a platform**: Real-time serving guarantees, edge deployment support, integration with robot middleware and simulation

**Links**: [GitHub (vLLM)](https://github.com/vllm-project/vllm), [GitHub (vLLM-Omni)](https://github.com/vllm-project/vllm-omni)

---

### HuggingFace

**Type**: `OSS Community`
**About**: AI model hub and open-source ecosystem provider. Increasingly relevant to Physical AI through LeRobot (open-source robot learning framework), model hosting for robot foundation models, and datasets for embodied AI.

**Focus Areas**: Model hub, open-source ML tooling, robot learning, datasets

**Key Projects**:

- **LeRobot**: Open-source robot learning framework — standardized training, evaluation, and deployment of robot policies. Building block: [Robot Foundation Models](building-blocks.md#robot-foundation-models), [Post-Training / Fine-Tuning Pipeline](building-blocks.md#post-training--fine-tuning-pipeline)
- **Model Hub**: Hosting for world models, VLAs, and robot foundation models
- **Datasets**: Hosting for robot demonstration datasets, simulation data

**Openness**: `OSS-community` (Apache 2.0 for tools; hub is a mix)

**Platform relevance**:

- **Partnership surface**: Model distribution, dataset hosting, LeRobot as training framework
- **Competitive surface**: Model hub could compete with platform model management
- **What they need from a platform**: Deployment infrastructure beyond hosting, real-time serving, robot hardware integration

**Links**: [Website](https://huggingface.co/), [LeRobot](https://github.com/huggingface/lerobot)

---

### Eclipse Foundation

**Type**: `OSS Community`
**About**: Open-source foundation governing Eclipse Ditto — a framework for digital twins in IoT and industrial applications. Provides vendor-neutral digital twin infrastructure as an alternative to proprietary platforms.

**Focus Areas**: Digital twins, IoT, industrial open-source

**Key Projects**:

- **Eclipse Ditto**: Digital twin framework for IoT — manages digital representations of physical devices with APIs for state management, search, and change notification. Building block: [Digital Twin Runtime](building-blocks.md#digital-twin-runtime)

**Openness**: `OSS-community` (Eclipse Public License)

**Platform relevance**:

- **Partnership surface**: Vendor-neutral digital twin layer, integration with industrial IoT
- **Competitive surface**: Minimal — community-governed alternative to proprietary digital twins
- **What they need from a platform**: AI integration (current focus is state management, not AI), physics simulation, scale beyond IoT to full Physical AI twins

**Links**: [Eclipse Ditto](https://www.eclipse.org/ditto/), [GitHub](https://github.com/eclipse-ditto/ditto)

---

## Research Labs

*Universities and research institutions advancing Physical AI foundations*

### Meta FAIR / AMI Labs

**About**: Meta's Fundamental AI Research lab developed the JEPA ecosystem. Post-LeCun departure (Jan 2026), FAIR continues JEPA research while AMI Labs pursues commercial applications. The Galilai group (Randall Balestriero) leads theoretical foundations work.

**Focus Areas**: JEPA architectures, self-supervised learning, energy-based models, world models, identifiability theory

**Key Work**: I-JEPA, V-JEPA, V-JEPA 2, VL-JEPA, EB-JEPA, VICReg, LeJEPA, SIGReg, LeWorldModel, identifiability theory

**Key People**:

#### Yann LeCun

Turing Award laureate (2018) and originator of JEPA and the energy-based model framework. His 2022 position paper "A Path Towards Autonomous Machine Intelligence" laid out the JEPA vision. Former Chief AI Scientist at Meta FAIR; founded [AMI Labs](#ami-labs) in Jan 2026.

- **Focus**: JEPA, self-supervised learning, energy-based models, world models
- **Key Work**: I-JEPA, V-JEPA, V-JEPA 2, VL-JEPA, EB-JEPA; "A Path Towards Autonomous Machine Intelligence" (2022)
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=WLN3QrAAAAAJ), [Twitter](https://twitter.com/ylecun)

#### Adrien Bardes

Research Scientist at Meta FAIR and key architect of the JEPA ecosystem. Creator of VICReg — the variance-invariance-covariance regularization that solved collapse prevention for joint-embedding architectures. Co-author on V-JEPA 2, V-JEPA 2.1, VL-JEPA, JEPA-WMs ablation, and Hierarchical World Models.

- **Focus**: Self-supervised learning, JEPA, VICReg, world models for planning
- **Key Work**: VICReg (ICLR 2022), VICRegL (NeurIPS 2022), V-JEPA 2, VL-JEPA, Hierarchical Planning with Latent World Models
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=SvRU8F8AAAAJ), [Website](https://adrien987k.github.io/), [GitHub](https://github.com/Adrien987k)

#### Randall Balestriero

Research Scientist at Meta FAIR leading the Galilai group. Originated LeJEPA and SIGReg — a Gaussian regularization approach replacing the EMA teacher-student paradigm with explicit distributional constraints. Co-developed LeWorldModel, the first JEPA trained end-to-end from raw pixels with only two loss terms. Proved (with Klindt) that Gaussian regularization is necessary and sufficient for linear identifiability in JEPA architectures.

- **Focus**: LeJEPA, SIGReg, identifiability theory, self-supervised learning
- **Key Work**: LeJEPA (2025), SIGReg, LeWorldModel (2026-03), identifiability theory (2026-05), Le MuMo JEPA (2026-03)
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=osi2F5IAAAAJ), [GitHub](https://github.com/galilai-group)

**Links**: [FAIR GitHub](https://github.com/facebookresearch), [FAIR Blog](https://ai.meta.com/blog/)

---

### MIT CSAIL

**About**: MIT's Computer Science and Artificial Intelligence Laboratory hosts the Embodied Intelligence community, bringing together researchers working on physically grounded AI. Key groups: Computational Cognitive Science (commonsense reasoning, CLEVRER benchmark) and Distributed Robotics Laboratory (liquid neural networks, VISTA simulation).

**Focus Areas**: Embodied intelligence, commonsense reasoning, intuitive physics, distributed robotics, autonomous driving simulation

**Key Work**: CLEVRER benchmark (counterfactual video reasoning), liquid neural networks, VISTA simulation, Embodied Intelligence Summit

**Key People**:

#### Josh Tenenbaum

Professor studying how humans acquire commonsense understanding of the physical and social world from remarkably little data. His work on intuitive physics and probabilistic programs of thought has directly influenced world model benchmarks and evaluation methodology.

- **Focus**: Commonsense reasoning, intuitive physics, probabilistic programming, cognitive science
- **Key Work**: CLEVRER benchmark, BabyAI, probabilistic programs of thought, Bayesian models of cognition
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=rRJ9wTJMUB8C), [Homepage](https://cocosci.mit.edu/)

#### Daniela Rus

Director of MIT CSAIL and leader of the Distributed Robotics Laboratory. Pioneered liquid neural networks and VISTA simulations for safe autonomous driving training. Her "Science of Autonomy" research focuses on scalable multi-robot systems.

- **Focus**: Distributed robotics, liquid neural networks, autonomous driving simulation, science of autonomy
- **Key Work**: Liquid neural networks, VISTA simulation platform, distributed robotics systems
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=910z20QAAAAJ), [Homepage](https://www.csail.mit.edu/person/daniela-rus)

**Links**: [Website](https://www.csail.mit.edu/), [Embodied Intelligence](https://www.csail.mit.edu/research/embodied-intelligence-community-research)

---

### Stanford SVL / SAIL

**About**: Stanford's Vision and Learning Lab (SVL) and AI Lab (SAIL) develop methods for robot perception in real-world variability. Key research includes "Motion Intelligence" for humanoid robots and the "Common Ground" problem — how to create stable shared representations between humans and AI systems.

**Focus Areas**: Spatial intelligence, motion intelligence, common ground, humanoid robotics, visual understanding

**Key Work**: Motion Intelligence for humanoids, Common Ground research, Stanford HAI AI Index Report

**Key People**:

#### Fei-Fei Li

Stanford professor and co-director of Stanford HAI. Founded [World Labs](#world-labs) to pursue "Spatial Intelligence." Creator of ImageNet. Pioneered the Marble model for persistent 3D world reconstruction.

- **Focus**: Spatial intelligence, 3D world models, computer vision
- **Key Work**: ImageNet (2009), [World Labs](#world-labs) (founded 2024), Marble, Stanford HAI (co-director)
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=rDfyQnIAAAAJ), [Homepage](https://profiles.stanford.edu/fei-fei-li)

#### Chelsea Finn

Associate Professor, co-founder of [Physical Intelligence](#physical-intelligence-pi). Leads the IRIS lab (Intelligence through Robotic Interaction at Scale). Pioneer in meta-learning for robotics and few-shot adaptation.

- **Focus**: Robot learning, meta-learning, world models for manipulation, few-shot adaptation
- **Key Work**: MAML, Ctrl-World, RoboReward, co-founder of [Physical Intelligence](#physical-intelligence-pi)
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=vfPE6hgAAAAJ), [Homepage](https://ai.stanford.edu/~cbfinn/)

**Links**: [SVL](https://svl.stanford.edu/), [SAIL](https://ai.stanford.edu/), [HAI](https://hai.stanford.edu/)

---

### UC Berkeley RAIL

**About**: The Robotic AI and Learning Lab argues that robots will eventually outpace LLMs in data because they can autonomously collect physical experience cheaply. Pioneered offline RL and "extreme" robot designs that test architectures without hand-engineered crutches. Directly tied to [Physical Intelligence](#physical-intelligence-pi).

**Focus Areas**: Offline RL, robot learning, model-based RL, autonomous data collection, bimanual manipulation

**Key Work**: Offline RL methods, pi0/pi0.5 (via Physical Intelligence), extreme robot manipulation, "World Model for Robot Learning" survey (2026)

**Key People**:

#### Sergey Levine

Professor and co-founder of [Physical Intelligence](#physical-intelligence-pi). Argues robots will have a data advantage over language models. Pioneered offline RL methods for safe deployment.

- **Focus**: Offline RL, robot learning, model-based RL, autonomous data collection
- **Key Work**: Offline RL, pi0/pi0.5 (via Physical Intelligence), extreme robot designs
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=8R35rCwAAAAJ), [Homepage](https://people.eecs.berkeley.edu/~svlevine/)

#### Pieter Abbeel

UC Berkeley professor, co-founder of [Covariant](#covariant-acquired-by-amazon-2024). Joined [Amazon](#amazon) in Aug 2024 as part of the Covariant reverse-acquihire; leads AI robotics work in Amazon's Fulfillment Technologies & Robotics team. Co-authored the "World Model for Robot Learning" survey (2026) unifying the fragmented world model literature for robotics.

- **Focus**: Robot learning, deep RL, sim-to-real transfer, world models for robotics
- **Key Work**: World Model for Robot Learning survey (2026, with Jitendra Malik), Covariant RFM-1, Amazon robotics AI
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=X4Qth8YAAAAJ), [Homepage](https://people.eecs.berkeley.edu/~pabbeel/)

#### Jitendra Malik

Professor and Research Director at Meta. Pioneer in computer vision spanning four decades. Co-authored the "World Model for Robot Learning" survey (2026) bridging vision, world models, and robot policy learning.

- **Focus**: Computer vision, 3D understanding, embodied perception, world models for robotics
- **Key Work**: World Model for Robot Learning survey (2026, with Pieter Abbeel), Mesh R-CNN
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=oY9R5YQAAAAJ), [Homepage](https://people.eecs.berkeley.edu/~malik/)

**Links**: [Website](https://rail.eecs.berkeley.edu/)

---

### CMU Robotics Institute

**About**: Carnegie Mellon's Robotics Institute has been a birthplace of autonomous vehicle technology since 1984. Current research includes "World Modeling" (temporally abstract world models from offline demonstrations), "Physical Perception" using physics as meta-supervision, and error propagation analysis for navigation.

**Focus Areas**: World modeling, field robotics, autonomous vehicles, physical perception, error propagation

**Key Work**: World Modeling archive, temporally abstract world models, physical perception, AV technology

**Key People**:

#### Shubham Tulsiani

Assistant Professor focusing on "Physical Perception" — leveraging the laws of the physical world as meta-supervisory signals to reduce reliance on human annotation. Enables robots to build 3D understanding from minimal labeled data.

- **Focus**: Physical perception, 3D understanding, self-supervised learning from physics
- **Key Work**: Physical perception research, physics-as-supervision for 3D understanding
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=gPyFsMQAAAAJ), [Homepage](https://shubhtuls.github.io/)

#### Alonzo Kelly

Professor specializing in how errors accumulate and propagate in world models used for robot navigation. Research on odometry and triangulation error propagation is foundational to understanding world model prediction degradation.

- **Focus**: Error propagation, odometry, triangulation, mobile robotics, field robotics
- **Key Work**: Error propagation analysis for navigation systems, mobile robot localization
- **Links**: [Homepage](https://www.ri.cmu.edu/ri-faculty/alonzo-kelly/)

**Links**: [Website](https://www.ri.cmu.edu/), [World Modeling](https://www.ri.cmu.edu/research-topic/world-modeling/)

---

### Oxford OATML

**About**: The Oxford Applied and Theoretical Machine Learning group specializes in uncertainty quantification (UQ) for deep learning and world models. Their "Deep Ignorance" framework addresses when AI systems should recognize they lack sufficient knowledge to act — critical for safety in world-model-driven autonomous systems.

**Focus Areas**: Uncertainty quantification, Bayesian deep learning, verification, safe AI, autonomous discovery

**Key Work**: Bayesian UQ for LLMs and world models, step-wise verification for reasoning, Deep Ignorance framework

**Key People**:

#### Yarin Gal

Associate Professor and head of OATML. Specializes in uncertainty quantification applying Bayesian principles to build reliable verification for reasoning models and autonomous systems.

- **Focus**: Uncertainty quantification, Bayesian deep learning, safe AI, verification
- **Key Work**: Concrete Dropout, Bayesian deep learning framework, uncertainty-aware verification
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=H2BVqkwAAAAJ), [Homepage](https://www.cs.ox.ac.uk/people/yarin.gal/website/)

**Links**: [Website](https://oatml.cs.ox.ac.uk/), [Blog](https://oatml.cs.ox.ac.uk/blog.html)

---

### Mila

**About**: Quebec AI Institute, founded by Yoshua Bengio. Focuses on "System 2" deep learning — architectures that move beyond statistical correlation to causal reasoning. Bengio's "Scientist AI" proposal envisions non-agentic world models for understanding rather than acting.

**Focus Areas**: System 2 thinking, causal reasoning, scientific AI, safe AGI, compositional learning

**Key Work**: GFlowNets, System 2 deep learning, Scientist AI proposal

**Key People**:

#### Yoshua Bengio

Turing Award laureate (2018), founder and scientific director of Mila. Advocates for "System 2" deep learning and causal reasoning. His "Scientist AI" proposal envisions non-agentic world models focused on understanding, targeting "Scientific and Safe" AGI.

- **Focus**: System 2 thinking, causal reasoning, scientific AI, world models for understanding
- **Key Work**: "Scientist AI" proposal, GFlowNets, System 2 deep learning position papers
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=kukA0LcAAAAJ), [Homepage](https://yoshuabengio.org/)

**Links**: [Website](https://mila.quebec/), [Research](https://mila.quebec/en/publications/)

---

### BAAI (Beijing Academy of Artificial Intelligence)

**About**: Chinese government-backed AI research institute. Launched Wujie ("无界" / Boundless) Physical AI initiative at the 2026 Zhiyuan Conference (June 12). Claims "world's first general-purpose world foundation model" (Wujie Physis-v0.1) emphasizing physical consistency and causal action. Part of a broader June 2026 wave of 13 Chinese embodied AI models released at ~1 every 48 hours — including Alibaba Qwen-Robot suite, CasiaHand Brain-Si, GalaxyBot AstraBrain-WBC, and others.

**Focus Areas**: World foundation models, embodied AI, physical reasoning

**Key Work**:

- **Wujie Physis-v0.1**: World model predicting physical states via fusion of video, RGB-D, 3D point clouds, and force-tactile signals into a shared latent representation. Emphasizes physical consistency and causal action understanding
- **Wujie RoboBrain Orca**: Embodied brain model integrating language, vision, causal reasoning, and multimodal decoding

**Platform relevance**: BAAI models are typically open-weight (BAAI's previous FlagAI, Aquila models were open). If Wujie follows the same pattern, it could provide an alternative to NVIDIA Cosmos and Meta V-JEPA for world model pretraining. The multi-modal fusion approach (video + depth + point cloud + tactile) is architecturally distinct from both pixel-space (Cosmos) and latent-space (JEPA) approaches.

**Links**: [CGTN coverage](https://news.cgtn.com/news/2026-06-14/China-unveils-AI-world-model-that-understands-physical-world-1NYmex0KQlG/p.html), [eWeek](https://www.eweek.com/news/embodied-ai-robot-foundation-models/)

---

### Additional Researchers

*Key researchers not primarily affiliated with the labs above*

#### Ilya Sutskever

Co-founder and CEO of [Safe Superintelligence Inc. (SSI)](#safe-superintelligence-inc-ssi). Former chief scientist of OpenAI; co-inventor of AlexNet. Advocates a "post-scaling" paradigm shift — new learning methods over bigger models — with emphasis on continual learning, generalization, and JEPA-style architectures.

- **Focus**: Safe superintelligence, continual learning, generalization, post-scaling paradigm
- **Key Work**: AlexNet (2012), sequence-to-sequence learning (2014), co-founded OpenAI (2015), co-founded SSI (2024); "Big World Hypothesis"
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=x04W_mMAAAAJ&hl=en), [Twitter](https://twitter.com/ilyasut), [Homepage](https://www.cs.toronto.edu/~ilya/)

#### Adrian Kosowski

Lead researcher behind the BDH architecture at [Pathway](#pathway). Originated the biologically-inspired LLM design bridging transformers and neuroscience models.

- **Focus**: BDH, biologically-inspired architectures, spiking neural networks, interpretability
- **Key Work**: "The Dragon Hatchling: The Missing Link between the Transformer and Models of the Brain" (2025-09)
- **Links**: [GitHub](https://github.com/pathwaycom/bdh)

#### Yair Carmon

ML researcher at [SSI](#safe-superintelligence-inc-ssi) (Tel Aviv office). PhD from Stanford; background in adversarial robustness and optimization.

- **Focus**: Machine learning, adversarial robustness, optimization
- **Key Work**: Research at SSI (details undisclosed)
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=LyA_iI0AAAAJ)

#### Demis Hassabis

CEO of [Google DeepMind](#google-deepmind), Nobel Prize in Chemistry (2024, with John Jumper for AlphaFold). Publicly frames world models as the critical next step toward a universal AI assistant — plans to extend Gemini into a world model capable of planning and simulating physical dynamics.

- **Focus**: AGI, world models as path to universal AI, physics simulation, scientific discovery
- **Key Work**: AlphaGo/AlphaZero, AlphaFold (Nobel Prize 2024), Genie 3, Gemini, vision for Gemini as world model
- **Links**: [Google Scholar](https://scholar.google.com/citations?user=dYpPMQEAAAAJ), [Homepage](https://www.demishassabis.com/)

---

**Note**: Only includes seminal contributors and recognized thought leaders. Each entry follows the ecosystem-entry template from `templates/ecosystem-entry.md`. Solution entries follow `templates/solution-entry.md`.

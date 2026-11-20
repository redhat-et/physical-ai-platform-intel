# NVIDIA Skills Repo Analysis

**Date**: 2026-11-19 (refresh of 2026-06-25 analysis)
**Source**: https://github.com/NVIDIA/skills
**Purpose**: Component-up analysis of NVIDIA's agentic skill catalog to identify reusable workflow building blocks for Physical AI platform design.

---

## Overview

- **470 skills** across **68 products** (up from 224 skills / 33 products in June 2026), Apache 2.0 / CC BY 4.0 licensed
- Skills are **agentic instruction sets** (SKILL.md + references + evals), not code libraries
- Every skill is cryptographically signed and has evaluation benchmarks; the program is now branded **NVIDIA Verified Agent Skills** (see the [capability governance blog](https://developer.nvidia.com/blog/nvidia-verified-agent-skills-provide-capability-governance-for-ai-agents/))
- Follows the agentskills.io specification for portability across agent runtimes

### Catalog Mechanics (new since June)

- The repo is now explicitly a **catalog and mirror**: skills are maintained in their respective product repos and synced daily via an automated pipeline (per-product source repos are listed in the README help table)
- Distribution moved to the [`skills` CLI](https://github.com/vercel-labs/skills) (v1.5.16+): `npx skills add nvidia/skills --skill <name>`, with agent targets for Claude Code, Codex, Cursor, Kiro, and Snowflake Cortex; `npx skills update` handles revision/merge tracking
- Official docs at [docs.nvidia.com/skills](https://docs.nvidia.com/skills)
- `nvidia-skill-finder` skill provides catalog search/discovery from inside an agent
- Commit cadence is roughly daily (600+ commits since June), dominated by per-product sync jobs — the catalog is a live aggregation, not a curated snapshot

## Skill Families by Product

### Physical AI (13 skills) — The core

| Skill | What It Does |
|---|---|
| `physical-ai-defect-image-generation` | Orchestrates defect image generation with Cosmos AnomalyGen for AOI (PCBA, metal, glass) — OSMO-based |
| `physical-ai-video-data-augmentation` | Video data augmentation pipelines — OSMO-based |
| `physical-ai-neural-reconstruction` | Neural reconstruction workflows (NuRec) |
| `physical-ai-infrastructure-setup-and-resilient-scaling` | Kubernetes, OSMO, NIM Operator, NVCF setup |
| `physical-ai-physics-selection` | **New**: physics engine selection (Newton, PhysX, MuJoCo/MJX, Bullet, VSim, Genesis, Drake) with a Newton-first default policy |
| `isaac-cable-insertion-policy-training` | **New**: Isaac Lab RL policy training for DisplayPort insertion (standalone package, uv-managed) |
| `isaac-cable-insertion-policy-deployment` | **New**: LEAPP export → Isaac ROS Deploy + Isaac Sim 6.0 containers |
| `isaac-humanoid-cloud-control` | **New**: Unitree G1 cloud-navigation demos in Isaac Sim via Isaac ROS 4.6 + Mission Control |
| `isaac-mission-control-showcase` | **New**: end-to-end Mission Control fleet orchestration showcase (Nova Carter SIL) |
| `omniverse-cad-to-simready` | CAD/source-asset to SimReady USD pipeline |
| `omniverse-content-services` | **New**: USD content collaboration/access router (ovstorage, ovpackage, ovlive, usd-content-workspace, usd-caches experts) |
| `omniverse-realtime-viewer` | Realtime USD viewer |
| `omniverse-usd-performance-tuning` | USD performance optimization |

**Key observation (updated)**: the June gap analysis noted missing robotics-training, simulation-orchestration, and physics-selection skills. All three are now partially closed: Isaac Lab policy training/deployment skills exist (cable-insertion is the reference task), Cosmos Data Factory covers simulation/synthetic-data orchestration, and `physical-ai-physics-selection` codifies engine choice. The "Physical AI" label still covers a narrow slice — full workflows compose across TAO, CDF, DeepStream, VSS, Jetson, and Isaac families.

### Cosmos Data Factory — CDF (13 skills) — New family, replaces PAIDF branding

The Physical AI Data Factory (PAIDF) has been productized as **Cosmos Data Factory (CDF)** with one repo per component ([cdf-orchestration](https://github.com/NVIDIA/cdf-orchestration), cdf-simulation, cdf-curation-and-retrieval, cdf-anomalygen, cdf-augmentation, cdf-auto-labeling).

- **Orchestration (8)**: `cdf-orchestration-preflight` / `-setup` / `-write-dag`, plus workflow skills `cdf-defect-image-generation`, `cdf-video-data-augmentation`, `cdf-event-video-generation`, `cdf-image-attribute-augmentation`, `cdf-autonomous-vehicle-dataset-generation`
- **Components (5)**: `cdf-anomalygen`, `cdf-augmentation`, `cdf-auto-labeling`, `cdf-curation-and-retrieval`, `cdf-simulation`

**Architectural shift**: CDF Orchestration is **Airflow on Kubernetes** (DAGs and plugins baked into the controller image; can deploy GPU inference services and batch tasks in-cluster). **OSMO is now a secondary backend** — supported only for DAGs that ship an OSMO manifest, and OSMO runs accept external model endpoints only (empty `components.endpoints` in manifests). This is a move from OSMO-first to standard-Airflow-first orchestration.

New workflow of note: `cdf-autonomous-vehicle-dataset-generation` — driving-clip retrieval via Cosmos-Curator + Cosmos Dataset Search, then Cosmos3-Nano variant generation (RGB or World Scenario Model controls) with physical-plausibility evaluation.

### TAO Toolkit (82 skills) — Vision model training workhorse

Grew from 66 to 82 skills. Notable additions:

- **New model coverage**: DINOv3 (`tao-train-dinov3`, `tao-run-dinov3-ssl-deft`), Foundation/Stereo (`foundation-stereo`, `fast-foundation-stereo`), CoDETR, OCDNet, video-CLIP fine-tuning
- **New fine-tuning targets**: `tao-finetune-anomalygennext` (AnomalyGen-Next), `tao-finetune-kumo-anomaly` / `tao-finetune-kumo-forecast` (Kumo time-series/anomaly models — new NVIDIA acquisition), `paidf-cosmos-predict`
- **New DEFT variants**: `tao-run-deft-object-detection`, `tao-run-deft-od-aoi`, `tao-run-deft-pas`, `tao-run-deft-cr-its-mining`, `tao-run-deft-aoi-cosmos3`
- **Expanded mining/analysis**: `tao-mine-od-images`, `tao-mine-nearest-neighbors`, `tao-analyze-detection-kpi`, `tao-analyze-gaps-od-map`, `tao-generate-od-defects`, `tao-generate-anomalies`, `tao-generate-image-embeddings`
- **Platform additions**: `tao-setup`, `tao-list-capabilities`, `tao-artifacts`, `tao-data-io`, `tao-run-on-virtualenv`, `tao-token-efficient-execution`, `tao-validate-recipe-transfer`

### Video Search & Summarization — VSS (7 skills) — restructured

The 15 June-era deploy/manage skills were consolidated into a build + operate split for **VSS 3.3.0** (signed release published Nov 17):

- **Build**: `vss-build-vision-ai` — composes and deploys stock developer profiles (`base`, `alerts`, `lvs`, `search`) or the `warehouse` industry profile, or minimal delta overlays on a profile "Foundation"
- **Operate**: `vss-ask-video`, `vss-search-archive`, `vss-summarize-video`, `vss-generate-video-report`, `vss-generate-video-report-rag`, `vss-query-analytics`

Operations skills drive the new **`vss` CLI** rather than constructing REST endpoints.

### DeepStream (13 skills) — agentic SDK development

Grew from 2 to 13 skills, matching the DeepStream SDK's move to an open-source monorepo:

- `deepstream-dev`, `deepstream-generate-pipeline` (interactive gst-launch builder, BM25 retrieval over 270+ verified pipelines), `deepstream-profile-pipeline` (Nsight Systems), `deepstream-import-vision-model`, `deepstream-run-mv3dt` (multi-view 3D tracking reference app), `deepstream-sop` (SOP compliance microservice)
- **AMC camera calibration (4)**: `amc-setup-calibration-stack`, `amc-run-sample-calibration`, `amc-run-video-calibration`, `amc-run-rtsp-calibration`
- **RTVI/VSS integration (3)**: `rtvi-cv-customize-model`, `rtvi-vlm-customize-model`, `rtvi-cv-scaffold-vss-service` (scaffold a custom perception microservice publishing to the VSS `mdx-raw` Kafka topic; YOLO26 reference). Note: this scaffold skill is NVIDIA-proprietary licensed, unlike the rest of the catalog.

The DeepStream repo itself ships three additional skills not in the catalog: `deepstream-setup-on-wsl`, `inference-builder`, `deepstream-eval-and-finetune`.

### Jetson BSP (26 skills) + Jetson Device (14 skills) — Edge deployment

**BSP**: Download, init, flash, build, promote, validate images. Customize camera, clocks, fan, networking, PCIe, pinmux, USB, nvpmodel, uPHY, MGBE. Derive carrier board support, generate KB articles.

**Device**: Diagnostics, headless mode, inference memory tuning, LLM benchmarking/serving, memory audit/optimization, packaging, speculative decoding, plus a new **video sub-family** (`jetson-video-benchmark`, `-capability`, `-pipeline`, `-recipe`, `-setup`).

### Isaac for Healthcare — i4h (14 skills) — New vertical

Agentic skills for interventional healthcare robotics: workflow authoring, scene editing, teleop data collection, dataset replay/mimic/annotate/convert, fine-tuning, RL training, validation, end-to-end runs, and LeRobot visualization. Source: [isaac-for-healthcare/i4h-workflows](https://github.com/isaac-for-healthcare/i4h-workflows).

### Physics & Simulation (new families)

- **Newton (2) + ovnewton (1)**: setup/debug/optimize Newton physics simulations; `ovnewton-usage` connects Newton to Omniverse stages. Newton (with the MuJoCo Warp solver) is now NVIDIA's recommended default for new robot-learning workflows
- **Warp (3)**: kernel evaluation, compile-time optimization, gradient debugging
- **PhysicsNeMo (2)**, **FoundationPose (2)**: physics-ML and 6D pose perception pipelines

### Holoscan (8) + HoloHub (2) + Sensor Bridge (7) — Streaming sensor processing

Holoscan: install paths plus new `holoscan-app-debug-build-run` and `holoscan-module-lifecycle`. Sensor Bridge: expanded from 4 to 7 with FPGA IP-core skills (`hsb-ip-def`, `-packetizer`, `-create-top`).

### Medical AI (15 skills)

DICOM handling (3), medical image generation (5), segmentation & reasoning (7 — now including CTMR and VAE fine-tuning, plus `medtech-model-evidence-export`).

### Major New Non-Physical-AI Families

- **DOCA (53)**: BlueField DPU / ConnectX SDK — the largest new family
- **BioNeMo (37 + 3 BioIR)**: drug discovery NIMs, open models (CodonFM, KerMT, Complexa), genomics
- **NeMo MBridge (20)** + **NeMo Relay (10)** + **NeMo Fabric (2)**: training optimization; Relay is a new runtime for instrumenting/controlling AI agents across harnesses
- **FastGen (11)**: diffusion distillation/inference framework (NVlabs)
- **CompileIQ (7)**: compiler autotuning for CUDA C++/Triton/Helion
- **DOCA-adjacent infrastructure**: NVSHMEM (9), NIXL (1), CUDA-Q (2), PVA (6), Nsight (2), Triton IS (2)
- **Run:ai (5)**: cluster/workload health and quota diagnostics via MCP
- **NVIDIA FLARE (9)**: federated learning, including Auto-FL
- **ETHOS.md (3)**, **Auto Ontology (3)**, **skill-card-generator**: skill/agent governance tooling
- **Consumer/desktop MCP wrappers**: G-Assist, NVIDIA App, NVIDIA Broadcast, RTX Remix

## Composition Patterns

### 1. Orchestrator → Atomic Skills

`physical-ai-defect-image-generation` and now `cdf-defect-image-generation` coordinate infrastructure setup, data generation workflows, monitoring, and troubleshooting.

### 2. Skill Families with Shared Infrastructure

TAO skills share platform skills (`tao-run-on-kubernetes`, `tao-run-on-slurm`, `tao-setup`); CDF skills share `cdf-orchestration-preflight`/`-setup`.

### 3. Escalation Chains

Simple API skills → developer skills for deeper work (e.g., `cuopt-routing-api-python` → `cuopt-developer`).

### 4. Cross-Product Composition

A complete Physical AI workflow composes across families: Omniverse/CDF for simulation and scene setup, TAO for model training, DeepStream for inference pipelines, Jetson for edge deployment, VSS for video analytics.

### 5. Skill-to-Skill Dependency Resolution (new)

The Isaac skills introduce a formal dependency model: a parent skill resolves pinned upstream skill checkouts at runtime (`scripts/doctor.py dependencies`), records them in a manifest plus `upstream-versions.lock.json`, and delegates through adapter contracts instead of vendoring. `isaac-cable-insertion-policy-deployment` requires its training sibling installed alongside it.

### 6. Safety and Authorization Gates (new)

Skills that can affect physical or persistent state embed explicit operator-approval gates: `isaac-humanoid-cloud-control` requires named approval for every virtual gantry release and mission submission; CDF setup skills require approval before any Helm install or secret-touching mutation. Unauthenticated demo endpoints must stay on trusted networks.

## Workflow Mapping (Updated)

### Industrial Inspection / Defect Detection

Two parallel paths now exist:

```text
OSMO path (June):     physical-ai-defect-image-generation → tao-mine-aoi-images →
                      tao-run-deft-aoi → tao-run-inference-service → Jetson

CDF path (new):       cdf-orchestration-preflight → cdf-orchestration-setup (Airflow/Helm) →
                      cdf-defect-image-generation (DAG on K8s) or cdf-simulation
                      (board USD → CDFJob/JobOrder payload) → tao-run-deft-od-aoi →
                      deepstream-sop / DeepStream Inference Builder → Jetson
```

Day 2 operations: FOX Blueprint factory manager agent coordinates inspection, RCA (Kumo Anomaly), and fleet agents.

### Video Analytics

```text
[Build]  vss-build-vision-ai (stock profile or delta overlay; warehouse industry profile)
         → optionally scaffold custom perception: rtvi-cv-scaffold-vss-service (mdx-raw Kafka)
[Operate] vss-search-archive / vss-ask-video / vss-summarize-video /
         vss-generate-video-report / vss-query-analytics (via vss CLI)
[Train]  deepstream-eval-and-finetune + TAO skills → rtvi-cv-customize-model to swap detectors
```

### Robotics / Sim-to-Real

```text
[Scene]  omniverse-cad-to-simready → omniverse-content-services (USD content access)
[Engine] physical-ai-physics-selection (Newton-first; ovnewton for shared-stage Omniverse)
[Train]  isaac-cable-insertion-policy-training (Isaac Lab RL)
[Deploy] isaac-cable-insertion-policy-deployment (LEAPP → Isaac ROS Deploy + Isaac Sim 6.0)
[Demo]   isaac-humanoid-cloud-control / isaac-mission-control-showcase (fleet orchestration)
```

### Edge Deployment

```text
jetson-download-bsp → jetson-init-image → jetson-customize-* → jetson-build-source
  → jetson-flash-image → jetson-validate-image → jetson-promote-image
  → jetson-llm-serve / jetson-video-* (runtime) → jetson-diagnostic (monitoring)
```

## Key Observations for Red Hat Platform

### 1. Skills as First-Class Platform Capability — Now at Scale

470 signed, evaluated skills across 68 products in ~6 months of growth validates the thesis that agentic skills are a shipping product surface. The catalog mechanics (product repos as source of truth, daily sync, CLI distribution, update/merge handling) are a working reference for skill lifecycle management.

### 2. The "Thin Physical AI" Problem Persists — But Is Closing

Full workflows still compose across 5+ product families. The orchestration layer remains where platform value concentrates. The June gaps (robotics training, simulation orchestration, physics selection) are now partially filled, but each new skill deepens NVIDIA-stack coupling (Isaac, Cosmos, OSMO/Airflow+NGC).

### 3. Vendor-Agnostic Abstraction Opportunities (updated)

- TAO training → PyTorch + HuggingFace Trainer (DINOv3, RT-DETR etc. are open architectures)
- DeepStream → **now genuinely open**: DeepStream 9.2 sources are Apache-2.0 in a public monorepo (see [DeepStream repo](https://github.com/NVIDIA/DeepStream)); a GStreamer-based Red Hat stack can build on the open plugins directly
- Omniverse USD → OpenUSD ecosystem
- Jetson BSP → RHEL for Edge / MicroShift
- OSMO → CDF's Airflow-on-Kubernetes choice validates standard orchestrators for this class of workflow; the OSMO-specific value (content-addressed datasets, platform-aware GPU routing) is what remains differentiated

### 4. Remaining Gaps in NVIDIA's Skills Catalog

- No GR00T/VLA foundation-model fine-tuning skill (synthetic manipulation motion generation exists only as a blueprint)
- No Cosmos world-model training/fine-tuning skill (Cosmos3-Nano is consumed, not trained)
- No digital-twin/Mega-style fleet-simulation orchestration skill (Mission Control showcase is a demo, not a workflow)
- RLHF/preference-learning skills remain thin (NeMo-RL is LLM-focused)

## Next Steps

1. ~~Deep-dive the Physical AI skills~~ — done (see [nvidia-skills-deepread.md](nvidia-skills-deepread.md)); refresh covers CDF, Isaac policy training/deployment, VSS 3.3.0, DeepStream agentic skills
2. Track CDF evolution — Airflow DAG authoring (`cdf-orchestration-write-dag`) is the new workflow-definition surface
3. Assess DeepStream 9.2 open-source monorepo impact on the GStreamer partner strategy
4. Monitor the FOX Blueprint early-access program for a public repo
5. Evaluate Newton/ovnewton as the open physics-engine baseline for robotics simulation

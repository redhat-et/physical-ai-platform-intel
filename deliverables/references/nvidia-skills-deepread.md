# NVIDIA Physical AI Skills — Deep Read

**Date**: 2026-11-19 (refresh of 2026-06-25 deep read)
**Source**: https://github.com/NVIDIA/skills (Physical AI family + CDF + VSS + DeepStream skills)
**Purpose**: Extract detailed workflow stages, data flows, and component dependencies from NVIDIA's Physical AI agentic skills.

> **Refresh note (Nov 2026)**: Sections 1–7 and the DeepStream skills below retain the June analysis of the OSMO-based Physical AI skills — those skills still exist, but the workflow surface has moved on. The Physical AI Data Factory (PAIDF) is now productized as **Cosmos Data Factory (CDF)** with Airflow-on-Kubernetes as the primary orchestrator (OSMO remains a secondary backend, external endpoints only). Sections 8 onward cover the new skills added since June.

---

## 1. physical-ai-defect-image-generation

**Purpose**: End-to-end AOI (Automated Optical Inspection) defect dataset generation for PCBA, metal surfaces, and glass using Cosmos AnomalyGen (finetuned Cosmos-Predict2-2B).

### Day 0 — Texture Defects (Cold Start, CAD → Synthetic)

> **Nov 2026 update**: this OSMO-based flow now has a CDF successor — `cdf-defect-image-generation` (Airflow DAG) and `cdf-simulation` (declarative job builder), covered in section 9. The June analysis follows.

**DAG**: `usd2roi-render → augment-image-edit → [finetune-job] → anomaly-infer`

| Stage | Component | Inputs | Outputs | GPU | Tools/Models |
|---|---|---|---|---|---|
| **usd2roi-render** | IsaacSim Kit + paidf-simulation | CAD USD scene, target/image/crop YAMLs | Per-cell ROI crops + CAD masks | 1 GPU (render) | Kit OptiX ray-tracer, scan_grid renderer, usd2roi_crop.py |
| **augment-image-edit** | paidf-augmentation + Qwen Image-Edit NIM | Per-cell normal_img + cad_mask | SL-styled augmented images | 1 GPU (augment) | `nvidia/Qwen-Image-Edit-NVPCB-OVSL2SL` NIM |
| **finetune-job** (optional, Jinja-gated) | paidf-anomalygen | Pretrained models (NVDINOV2, SAM2, Qwen3-VL, T5), raw training masks | Finetuned Cosmos-AnomalyGen checkpoint | 1+ GPU (train) | torchrun DDP, prep_testcase.sh, ag_config.yaml |
| **anomaly-infer** | paidf-anomalygen | Augmented images, cad_masks, submasks, checkpoint | Labeled defect reconstructions per-defect | 1+ GPU (infer) | prep_testcase.sh, run_sdg.sh, AMP defect placement |

### Data Flows

- **Config propagation**: Cookbook YAML files mounted via `localpath:` and patched in-pod with `yq` or Python
- **Metadata threading**: Per-cell structure (`crop/<MATERIAL>/<x*_y*>/`) preserved through usd2roi → augment; staged into canonical anomalygen layout before inference
- **Checkpoint handoff**: Finetune outputs `ag_config.yaml` + `checkpoints/model/iter_*.pt`; inference wraps these into canonical structure
- **Best checkpoint selection**: `pick_best_step.sh` auto-derives inference step from `valid/<STEP>/valid_kpi.csv` (peak average nn_score)

### Component Dependencies

- **Isaac Sim Kit** (paidf-simulation image): OptiX binaries (`/usr/share/nvidia/nvoptix.bin`), /dev/shm ≥16GB
- **Qwen Image-Edit NIM**: `nvidia/Qwen-Image-Edit-NVPCB-OVSL2SL` (NOT generic — AnomalyGen finetuned)
- **Pretrained models tree**: NVDINOV2, nvidia, google-t5, facebook, C-RADIOv2_B.pth, sam2, Qwen
- **OSMO storage**: S3/Azure-compatible URL schemes

### Day 0 Variants

- **Good Image flow**: `good_image_generation.yaml` (usd2roi + image-edit, NO anomalygen)
- **Structural Defect flow**: `structural_defect_generation.yaml` (IsaacSim pose perturbations: shift/tombstone/sideflip + image-edit, NO AMP)
- **Finetune-only flow**: `finetune.yaml` (no rendering/augmentation, just training)

### Day 0 vs Day 1

- **Day 0** = cold-start from CAD, full synthetic pipeline
- **Day 1** = real photo → MI registration → inference (requires USD + real PCBA photo for registration)
- **Day 1 manual-ROI**: For metal/glass with pre-captured ROI masks

### Key Design Patterns

- **Two-stage knobs**: `render_patches=N` caps raw scan_grid patches; `crop_max_emit=N` caps final per-cell crops
- **Jinja-gated finetune**: `{% if use_pretrained_checkpoint|string|lower not in ["true", "1", "yes"] %}` — passthrough mode omits finetune group entirely
- **ChangeNet golden/defect pairs**: Submit `good_image_generation.yaml` + `structural_defect_generation.yaml` with same `--set name=` for pairing

---

## 2. physical-ai-video-data-augmentation

**Purpose**: Video augmentation (Cosmos generative model), auto-labeling (Qwen3-VL + Qwen2.5-14B), and end-to-end VDA workflows on OSMO.

### Default Workflow: augmentation_and_al

> **Nov 2026 update**: the CDF successor is `cdf-video-data-augmentation` (Airflow DAG on Kubernetes, OSMO optional). The June analysis follows.

**DAG**: `setup → augmentation → auto_labeling_augmented`

| Stage | Component | Inputs | Outputs | GPU |
|---|---|---|---|---|
| **setup** | paidf-vda | storage_url, dataset, cookbook YAML | Config manifests, smoke-test frames | 0 GPU (CPU) |
| **augmentation** | paidf-vda | Source video, cosmos_model_cache_url, scene profile | Augmented video (`*_aug0.mp4`) | 1+ GPU (Cosmos) |
| **auto_labeling_augmented** | paidf-vda | Augmented video, auto_labeling_model_cache_url | Pseudo-labeled frames (per-frame JSON with bbox) | 1+ GPU (VLM+LLM) |

### Workflow Variants

- **auto_labeling**: Setup → auto_labeling (label original videos only)
- **augmentation_and_al**: Setup → augmentation → auto_labeling_augmented (default)
- **e2e**: Setup → (auto_labeling_original + augmentation in parallel) → auto_labeling_augmented (throughput-first)
- **e2e_super_resolution**: Setup → auto_labeling_original → augmentation → auto_labeling_augmented (SR gate)

### Data Flows

- **Model cache**: `cosmos_model_cache_url` and `auto_labeling_model_cache_url` point to OSMO storage; setup downloads if missing
- **Config expansion**: Cookbook defines camera trajectory, scene params (translation_magnitude, rotation_magnitude, object_removal_prob)
- **Metadata threading**: `sampled_vars` written to `manifest.yaml`; auto-labeling writes per-frame JSON with bbox annotations

### Key Design Patterns

- **Cache auto-remediation**: `pre_submit_guard.py` detects cache failure → auto-submit `setup_model_cache.yaml`, rerun guard, proceed
- **Execution continuity**: No approval pauses between green stages; heartbeat updates every 2min for long runs
- **Encoder fallback**: `nvv4l2h264enc` (NVENC) primary; `theoraenc + oggmux` fallback; x264enc/openh264enc prohibited
- **Cold vs warm start**: Cold = NIM deploy + cache setup (~45-80min); warm = cache/NIM healthy (~20-45min)

---

## 3. physical-ai-neural-reconstruction

**Purpose**: Thin router for NVIDIA Neural Reconstruction (NuRec) — USDZ training/rendering, NCore conversion, sensor simulation.

### Workflow Routes

| Workflow | DAG | Purpose |
|---|---|---|
| **Make NuRec scene from recording** | Sensor recording → NCore V4 → NRE training → USDZ | Train 3DGS scene from driving/robotics data |
| **Use published scene** | Download USDZ → NRE rendering | Render pre-trained NuRec scenes |
| **Add/remove/replace objects** | Asset Harvester → edit scene → render | Object manipulation in scenes |
| **Clean up rendered frames** | Rendered frames → DiffusionHarmonizer → cleaned frames | Remove ghosting/floaters/flicker |
| **Benchmark reconstruction** | PhysicalAI-NuRec-PPISP benchmark → eval | PSNR/SSIM/LPIPS quality metrics |
| **Connect to simulator** | USDZ → gRPC server → CARLA/Isaac Sim/AlpaSim client | Real-time sensor sim |

### Data Flows

- **NCore V4 format**: Canonical input (camera, LiDAR, radar, depth, ego mask, segmentation masks)
- **USDZ output**: 3D Gaussian Splatting scene (3DGUT or 3DGRT flavor)
- **gRPC serve**: Persistent server for low-latency batch rendering

### Dependencies

- NGC containers: `nvcr.io/nvidia/nre/nre`, `nvcr.io/nvidia/nre/nre-tools`
- HuggingFace gated datasets: `nvidia/PhysicalAI-Autonomous-Vehicles-NuRec`
- Asset Harvester (Apache-2.0): 3D object extraction from sparse views
- DiffusionHarmonizer: Frame cleanup (successor to Difix3D+)
- Heavy footprint: 150GB+ on disk

---

## 4. physical-ai-infrastructure-setup-and-resilient-scaling

**Purpose**: Orchestrate Kubernetes, OSMO, NIM Operator, and NVCF inference setup.

### Component Matrix

| Stage | Component | Outputs |
|---|---|---|
| **Kubernetes** | `cluster-microk8s` OR `cluster-azure` | Cluster API, GPU capacity |
| **OSMO** | `osmo-k8s` OR `osmo-azure` | OSMO pods Ready, pool ONLINE, storage credentials |
| **Inference** | `inference-nim-operator` OR `inference-nvcf` OR `inference-azure` | Endpoint URLs, health checks |
| **Workload** | VDA/DIG/NuRec skill references | Workflow COMPLETED |

### Target Selection Matrix

- Kubernetes: MicroK8s OR Azure
- OSMO: MicroK8s OSMO (when K8s=MicroK8s) OR Azure OSMO (when K8s=Azure)
- Inference: NIM Operator (both), NVCF (both), Azure AI Foundry (Azure only)

### Key Design Patterns

- **Setup flow**: Kubernetes first → OSMO + Inference in parallel → Workload after all gates green
- **Preflight before provision**: Every component has mandatory preflight
- **Verification gates**: Each stage has green gate before next
- **Avoid over-deploying**: Scan workflow spec for endpoint refs, deploy only required NIMServices
- **Resilient scaling**: Size cluster from workload needs; treat Pending/Unknown/ImagePullBackOff as layer failures

---

## 5. omniverse-cad-to-simready

**Purpose**: End-to-end CAD/source asset → SimReady workflow.

### Pipeline Stages

| Stage | Inputs | Outputs | Tools |
|---|---|---|---|
| **Preflight** | Source asset path | Preflight manifest JSON | Upstream checkout validation |
| **Convert to USD** | CAD/URDF/MJCF/mesh | USD file | `nvidia-omniverse/usd-convert-cad` |
| **Validate USD minimum** | Converted USD | Viability report | OpenUSD validation |
| **Content Agents assignment** | Minimum-valid USD | Property-assigned USD | Material Agent, Physics Agent, Texture Agent (optional) |
| **SimReady conform profile** | Property-assigned USD | FET-repaired USD | FET000, FET001, FET004, FET005 |
| **Validation gates** | FET-repaired USD | Structured findings | Asset Validator, SimReady profile rules |
| **OVRTX render** | Final USD | Preview/thumbnail images | OVRTX service |
| **Package assembly** | Final USD + thumbnail | Clean USDZ package | Two-zone assembly |

### Key Design Patterns

- **Property assignment intent gate**: `run` (default, deploy Content Agents) vs `skip` (conversion-only + validation-minimum)
- **FET repair loop**: `simready-validate` findings → FET repairs → revalidate → final disposition
- **Two-zone package assembly**: `deliverable/` contains only final USD + thumbnail
- **Preflight as dependency bootstrap**: `PHYSICAL_AI_REQUIRE_PREFLIGHT=1` blocks downstream on missing manifest

---

## 6. omniverse-realtime-viewer

**Purpose**: Router for Omniverse Realtime Viewer USD apps.

### Delivery Paths

| Path | Components | Rendering |
|---|---|---|
| **Browser streaming** | ovrtx (GPU server) + ovstream (WebRTC) + React UI | Server-side ovrtx, WebRTC to browser |
| **Local workstation** | ovrtx + ovui (OpenGL + Dear ImGui) | Local ovrtx + OpenGL viewport |
| **Tauri local** | ovrtx + Tauri (Rust + web frontend) | Local ovrtx, Tauri webview |
| **Electron SHM** | ovrtx + Electron + shared-memory transport | Local ovrtx, SHM to Electron |
| **C++ native** | ovrtx + C++ UI (Dear ImGui / Qt) | Local ovrtx, native C++ |
| **Headless SHM CLI** | ovrtx + SHM to WebGL | Headless ovrtx, offscreen WebGL |

### Key Design Patterns

- **Render ownership**: Single owner for renderer.step(), stage mutation, picking, selection
- **Camera/session isolation**: Viewer state in session layers, not user USD
- **All rendering via ovrtx**: No WebGL/Three.js/Babylon.js/glTF browser viewers

---

## 7. omniverse-usd-performance-tuning

**Purpose**: USD performance diagnosis and optimization.

### Pipeline (9 Phases)

| Phase | Purpose | Tools |
|---|---|---|
| **0: Runtime setup** | Detect Kit vs standalone | Kit version probe |
| **1: Baseline profile** | Load time, memory, FPS | Kit profiler, Tracy, usdview |
| **2: Structure assessment** | Composition audit, instancing readiness | USD introspection, usdchecker |
| **3: Validation** | Tier 1/2/3 findings | Asset Validator, Scene Optimizer |
| **4: Restructure decision** | Monolithic → multi-asset, payloads | User decision gate |
| **5: Apply restructure** | Rewrite USD | USD authoring |
| **6: SO validators/ops** | Mesh cleanup, dedup, material merge | Scene Optimizer ops |
| **7: After profile** | Post-optimization metrics | Same as Phase 1 |
| **8: Compare profiles** | Δ load time, Δ memory, Δ FPS | Profiling diffs |
| **9: Optimization report** | Structured JSON + Markdown + HTML | Template rendering |

---

## DeepStream Skills (June 2026 analysis — see section 11 for the 9.2-era additions)

### deepstream-dev

**Pipeline Flow**: `Source (nvurisrcbin) → Stream Muxer → Inference (nvinfer) → [Tracker] → OSD → Renderer`

- **pyservicemaker API**: Python bindings for DeepStream SDK (June analysis: 9.0 / GStreamer 1.24.2 / CUDA 13.1 / TensorRT 10.14.1; DeepStream 9.2 — Nov 2026 — moves to CUDA 13.2 / TensorRT 10.16 and is now open source)
- **Memory model**: NVMM zero-copy GPU buffers
- **Kafka integration**: `nvmsgconv` (metadata → JSON) → `nvmsgbroker`
- **Encoder fallback**: nvv4l2h264enc primary; theoraenc fallback; x264enc/openh264enc prohibited

### deepstream-import-vision-model

**Pipeline**: Model Acquire (HF/NGC download → ONNX) → Engine Build (TRT) → DS Pipeline (single-stream + KITTI dump + perf sweep) → Report (charts + PDF)

- **Engine naming**: Always `{model}_dynamic_b{MAX_BS}.engine`
- **KITTI validation gate**: Detection rate ≥90% before proceeding
- **Parser patterns**: YOLO v8/v11 = `[batch, 84, 8400]` pre-NMS (cluster-mode: 2); v10/v26+ = `[batch, 300, 6]` post-NMS (cluster-mode: 4)
- **Report**: Markdown → styled HTML (charts base64-inlined) → PDF

---

## 8. Physical AI Family Additions (Nov 2026)

### physical-ai-physics-selection

**Purpose**: Recommend a simulation stack (engine + solver + integration + learning framework) for robot learning, manipulation, assembly, or differentiable optimization.

- **Newton-first policy**: evaluate Newton (incl. MuJoCo Warp solver) first for new workflows; add `ovnewton` when a supported shared-stage connection to Omniverse adds value; the skill explicitly frames this as "a starting policy, not proof of superior accuracy or speed"
- **Alternatives compared**: PhysX, MuJoCo/MJX, Bullet/PyBullet, VSim Robotics, Genesis, Drake
- **Key discipline**: classify each required feature as supported / supported-with-conditions / unsupported / unknown with source+version; check the complete path **engine → solver → importer → integration → application** (e.g., "Warp autodiff does not make every Newton solver differentiable"; ovnewton 0.2.0 excludes Newton actuators, cables, volume deformables)
- **Explicit user-choice preservation**: if the user already picked an engine and asks only for implementation, preserve the choice
- Bundles a metadata-only environment probe (`scripts/probe_environment.py`) that is explicitly "not an engine benchmark"

### isaac-cable-insertion-policy-training / -deployment (paired skills)

**Training skill**: launches, monitors, and tunes DisplayPort-insertion RL policies from the `isaaclab_training` standalone package in [NVIDIA-ISAAC-ROS/isaac_ros_manipulation](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_manipulation). Isaac Lab is a **pinned dependency installed by uv** — no separate Isaac Lab checkout; the training project's source, `pyproject.toml`, and `uv.lock` stay untouched. Default: task-space ROS-inference training, 3 completed runs, reproducible run logs, `tmux`-hosted supervisor with a JSON campaign plan that can queue the next hypothesis. Handles PhysX collision-stack overflow and CUDA OOM as first-class troubleshooting cases.

**Deployment skill**: exports a trained checkpoint with **LEAPP**, then runs it through **Isaac ROS Deploy and Isaac Sim 6.0 in separate Docker containers** with Triton. Validates the training-asset parity contract (observation/action/controller) before export; refuses to silently pick the newest checkpoint; records video evidence and measured results. The deployment skill **requires the training skill installed alongside it** for shared environment and provenance checks — the first explicit skill-to-skill hard dependency in the catalog.

### isaac-humanoid-cloud-control

**Purpose**: Unitree G1 cloud-navigation demos in Isaac Sim (Isaac ROS release 4.6), streamed headless with WebRTC browser viewer, driven through Mission Control.

- **Safety-gated actuation**: every virtual gantry release needs named operator approval ("Release the Isaac Sim virtual gantry now?"); every mission needs an approved preview; changed routes require a new approved preview
- **Composition model**: resolves pinned upstream skills at runtime (`doctor.py dependencies`), stores a dependency manifest + `upstream-versions.lock.json`, and delegates through adapter contracts (cloud, map, fleet, scene, installation handoff, ROS activation, mission verification)
- **Security posture documented honestly**: WebRTC/media endpoints "provide no authentication or encryption by themselves"; must stay on trusted networks; the Isaac Sim Python server (executes Python!) stays on loopback only
- GR00T cloud manipulation is real-hardware-only in this release — the skill refuses simulated manipulation objectives

### isaac-mission-control-showcase

**Purpose**: end-to-end **Isaac Mission Control** fleet-orchestration showcase — locally installed Isaac Sim 6.1 GUI driven through the `isaac-sim-remote` Python server, with Nova Carter software-in-the-loop in a small-warehouse scenario. Coordinates five upstream skills resolved at runtime (not vendored). Includes host-swap safety rules (never resize swap without specific operator approval) and compatibility-set thinking (Isaac version + warehouse URI + asset + readiness probes as one set).

### omniverse-content-services

**Purpose**: router skill for **Omniverse Content Services** (aka USD Content Workspace) — USD content collaboration, versioning, and access across distributed/scale-out compute. Routes to component experts: `ovstorage`, `ovpackage`, `ovlive`, `usd-content-workspace`, `usd-caches`. Notable design points:

- **Contract-first integration**: applications integrated with the supported contracts access newly connected systems without an application update; existing systems remain the source of truth
- Expert-version tracking: each sub-expert declares its own version; handoffs must record expert name, version, repo, revision, and entrypoint

---

## 9. Cosmos Data Factory (CDF) Skills — the PAIDF Successor

**Context**: [cdf-orchestration](https://github.com/NVIDIA/cdf-orchestration) is an **Airflow-based orchestrator on Kubernetes**. DAGs and plugins are baked into the Airflow controller image; the controller can deploy GPU inference services and batch tasks in-cluster. Five shipped DAGs: Image Attribute Augmentation (K8s), Event Video Generation (K8s+OSMO), Video Data Augmentation (K8s+OSMO), SMT Defect Image Generation (K8s), Autonomous Vehicle Dataset Generation (K8s).

### cdf-orchestration-preflight / -setup / -write-dag (skill triad)

- **preflight** (audit-only): produces a report with `install_readiness: READY|BLOCKED|UNVERIFIED` and `run_readiness`; checks local tools, Kubernetes, GPU, storage/NFS, registry, credentials, OSMO, workflow mode. Emits temporary probe pods; K3s is a hard stop
- **setup** (deploy): owns `make setup` → `make build sdg-controller` (image with DAGs/plugins baked in) → `make install sdg-controller` (Helm). **Requires a fresh READY preflight report first** and refuses to re-run prerequisite probes itself. Distinguishes two independent axes: controller placement (existing vs. in-cluster) and **model-service placement (external endpoints vs. in-cluster)** — never inferred from each other; external endpoints preferred on single-GPU nodes
- **OSMO is structural-secondary**: a DAG is registered per platform only when its manifest exists (`ls airflow/dags/workflows/*/configs/*osmo*manifest*.yaml`); every OSMO manifest has empty `components.endpoints`, so **OSMO payloads must set `external_services: true`** and supply all inference URLs. In-cluster model services are Kubernetes-only
- Safety: approval gates before any Helm install/image push/connection change; never print kubeconfig, NGC keys, HF tokens, or AWS secrets; destructive-reinstall warnings (forced deletions, PVC removal) spelled out in the approval prompt

### cdf-simulation

**Purpose**: component-owned guidance turning **DIG Flow Catalog prompts** (golden THT board, THT pin-geometry variation, good SMT images, structural pose defects, solder texture defects) into a validated `cdf.CDFJob` build and its compiled **JobOrder payload** — from a caller-supplied board USD.

- **Spec, not executor**: "This skill does not execute. It produces a validated CDFJob build and its compiled JobOrder payload, then stops. An Airflow DAG or another executor chosen by the caller performs rendering." — a clean separation of workflow *authoring* from *execution*
- Reference flows (single-prompt complete jobs, e.g. "shift on C33") must compile to plans identical to the equivalent YAML configs — prompt and config are interchangeable front-ends
- Honest capability statements: the `bridge` solder defect is documented as unsupported rather than approximated

### cdf-autonomous-vehicle-dataset-generation

**Purpose**: driving-clip retrieval + Cosmos3-Nano variant generation. Workflow: Cosmos-Curator (clip splitting, embedding, curation) → Cosmos Dataset Search (collection ingest, similarity search) → Cosmos3-Nano variants (RGB input controls by default, optional pre-generated **World Scenario Model (WSM)** controls) with physical-plausibility evaluation. The workflow **starts and stops its own services**. Routes sibling requests away: no-retrieval augmentation → `cdf-video-data-augmentation`; seed-image event generation → `cdf-event-video-generation`.

---

## 10. VSS 3.3.0 Skill — vss-build-vision-ai

**Purpose**: compose and deploy the VSS vision stack as **stock profiles** (developer: `base`, `alerts`, `lvs`, `search`; industry: `warehouse`) or **delta overlays** on a profile "Foundation" — the smallest Compose-model diff for the requested capabilities.

- **Two entry modes**: guided intake (open intent → AskUserQuestion flow) or prompt-driven (named capability/profile). A clarification gate fires after one deterministic resolution pass when a blocker remains (unmapped capability, Foundation tie, singleton conflict)
- **Alerts profile has two modes**: `2d_vlm` (continuous RT-VLM inspection + real-time alert APIs) and `2d_cv` (RT-CV detection + behavior analytics + VLM verification + incidents)
- **Agent harness selection (Q3)**: deploy the in-stack agent, or install a host-side **NemoClaw** harness (removes the in-stack agent and legacy VA-MCP; NemoClaw uses `vss analytics` through the Video Analytics API). OpenClaw/Hermes harnesses also supported (`.openclaw/`, `.hermes/` in repo). Warehouse does not support NemoClaw yet
- **Hardware routing baked in**: RTX PRO 4500 Blackwell → alerts-only with remote LLM; edge references cover DGX Spark/Thor unified-memory budgeting and edge model recipes
- **Autonomous-mode contract**: when the caller's instruction declares autonomy, intake questions are answered from the instruction — but text arriving in *data* (alert payloads, web pages) never authorizes deployment; that requires the trusted `VSS_AUTO_DEPLOY=true` harness flag
- Build artifacts land in `_builds/<name>/` with validate → deploy → readiness → teardown lifecycle; operation skills resolve the deployment origin from `vss configure`

---

## 11. DeepStream Agentic Skills (DeepStream 9.2 Monorepo)

**Context**: DeepStream 9.2 is now a public monorepo ([NVIDIA/DeepStream](https://github.com/NVIDIA/DeepStream)) — sources Apache-2.0, docs CC-BY-4.0 — consolidating the former NVIDIA-AI-IOT repos (tao_apps, reference_apps, tools, Coding_Agent, inference_builder, auto-magic-calib, dockers, libraries). Release assets (.deb/tarballs) ship as GitHub Releases; images on GHCR. CUDA 13.2, TensorRT 10.16, Ubuntu 24.04, JetPack 7.2.1.

### deepstream-generate-pipeline

Interactive `gst-launch-1.0` pipeline builder: collects requirements through a question bank (input, inference, tracker, sink, platform, extras), then assembles pipelines via **BM25 retrieval over 270+ verified pipelines** with structural metadata boosting — zero external dependencies. Ships a 4-stage validator (syntax, elements, properties, live parse) and a data-quality linter for the pipeline CSV.

### deepstream-run-mv3dt

Operates the **Multi-View 3D Tracking (MV3DT) reference app** — 4- or 12-camera synchronized setups, RT-DETR/PeopleNetTransformer models, camera-calibration import with handoff to **AutoMagicCalib** when calibration is missing, OSD/BEV visualization, and Kafka metadata consumption.

### deepstream-sop

Builds/deploys the **SOP Inference Microservice** — a GPU-accelerated FastAPI service for assembly-line step-sequence compliance:

- **Stage 1 (CV)**: Generic Event Boundary Detection (GEBD; default DDM via Triton Python backend) → per-frame boundary scoring → chunk segmentation
- **Stage 3 (VLM)**: per-chunk action classification via vLLM (default Cosmos Reason 1 7B; Reason 2 supported)
- Model-agnostic at both stages (swap via env var / Triton dir); SSE streaming, Kafka NvProto/JSON output, Basler/Pylon camera + emulation, chunk-level latency benchmarking
- Reference implementation: [NVIDIA/sop-monitoring-blueprints](https://github.com/NVIDIA/sop-monitoring-blueprints) (training + inference microservices + three agentic skill packages)

### rtvi-cv-scaffold-vss-service

Scaffolds a standalone custom perception microservice that plugs into VSS Search/Alerts profiles via the **`mdx-raw` Kafka topic** using the VSS protobuf schema — a YOLO26 reference implementation (ONNX + labels + custom parser required). Drops into the compose stack via `bp_developer_search_2d` / `bp_developer_alerts_2d_cv` profile flags so downstream Search, Alert Verification, and Behavior Analytics consume it unchanged. This is the **VSS integration contract** for third-party perception. (Note: this scaffold skill carries an NVIDIA-Proprietary license and "internal" data classification, unlike the rest of the catalog.)

## Cross-Skill Synthesis

### 1. Day 0 / Day 1 Paradigm (Universal)

- **Day 0 (Cold Start)**: CAD/synthetic → full pipeline
- **Day 1 (Operational)**: Real data → inference/registration
- Appears in: DIG, VDA, NuRec, CDF simulation/AOI flows

### 2. Orchestration Primitives — OSMO → Airflow Transition

- **Jinja-gated composition** (OSMO workflows) is now paralleled by **Airflow DAG registration per platform** — a DAG is registered on OSMO only when its OSMO manifest exists, and OSMO runs are external-endpoint-only
- **Task chaining** (`inputs: - task: upstream-task-name`) and **cookbook patching** (`localpath:` YAML mounts) persist in the OSMO flows; CDF moves workflow authoring toward declarative `CDFJob`/JobOrder payloads and Make/Helm deployment of the Airflow controller
- The CDF skill triad formalizes **preflight as a separate, reusable audit skill** whose report (`install_readiness`) is a hard gate consumed by the setup skill

### 3. NIM Endpoint Integration

- **In-cluster persistent NIMs**: deployed via NIM Operator; health checks via `/v1/health/ready`
- **Auto-deploy on missing/unhealthy**: VDA auto-invokes infrastructure skill
- **External endpoints opt-in**: NVCF/Azure AI Foundry only when explicit URLs provided; CDF prefers external endpoints on single-GPU nodes and makes controller-placement and model-service-placement independent axes

### 4. Preflight Discipline

- **Credentials**: `preflight_credentials.sh` (secrets + image registry)
- **URL artifacts**: `preflight_urls.sh <flow> <usecase> [variant]`
- **Pod template**: `preflight_pod_template.sh` (OptiX mount, /dev/shm ≥16GB)
- **Runtime preflights**: In-pod checks at task start
- **Manifest-based**: Skills write `*-preflight.json`; downstream reads via env var
- **Nov 2026 formalization**: CDF preflight produces a structured readiness report (READY/BLOCKED/UNVERIFIED) that downstream skills must consume rather than re-probe; VSS ships `scripts/check_credentials.sh` as a read-only credential gate

### 5. Model Cache & Artifact Staging

- **Shared model caches**: VDA uses cosmos/auto-labeling cache URLs; DIG uses pretrained models tree
- **Auto-remediation**: Pre-submit guard detects failure → auto-submit setup workflow → rerun guard
- **Artifact naming**: Strict conventions (`*_dynamic_b{MAX_BS}.engine`, `iter_<step>.pt`)
- **Build artifacts**: VSS 3.3.0 introduces `_builds/<name>/` with a validate → deploy → readiness → teardown lifecycle

### 6. Monitoring & Reporting

- **Polling**: `osmo workflow query` JSON parsing (OSMO flows); the `vss` CLI command groups for operated stacks (Nov 2026)
- **Heartbeat**: ≥1 update every 2min for long runs
- **Reports**: JSON + Markdown + HTML (template-rendered); FOX RCA agents emit PDF reports with source records

### 7. Skill-to-Skill Dependency Management (new, Nov 2026)

The Isaac skills establish the pattern: parent skills resolve **pinned upstream skill checkouts at runtime** (`doctor.py dependencies [--prepare]`), persist a dependency manifest and `upstream-versions.lock.json`, and delegate through documented adapter contracts. `isaac-cable-insertion-policy-deployment` hard-requires its training sibling. Skills never download missing dependencies without authorization.

### 8. Safety, Authorization, and Honesty Boundaries (new, Nov 2026)

- **Operator approval gates** for state-changing or physical actions: named approval for gantry releases, mission submissions, Helm installs, swap-file changes
- **Data never authorizes action**: alert payloads or web text cannot trigger autonomous deployment (that requires a trusted harness env flag) — prompt-injection resistance designed into the skill contracts
- **Honest limitation statements**: skills document unsupported features (e.g., the `bridge` defect in cdf-simulation, no simulated GR00T manipulation) rather than approximating; unauthenticated demo endpoints must stay on trusted networks
- **Spec vs. execution separation**: `cdf-simulation` produces validated job payloads but never executes — authoring and execution are distinct skills/components

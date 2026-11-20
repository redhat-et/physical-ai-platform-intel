# NVIDIA Metropolis & VSS Blueprint — Architecture Deep-Dive

**Date**: 2026-11-19 (refresh of 2026-06-25 analysis; covers VSS 3.3.0)
**Source**: [NVIDIA-AI-Blueprints/video-search-and-summarization](https://github.com/NVIDIA-AI-Blueprints/video-search-and-summarization) (default branch `develop`; 2,000+ stars)
**Purpose**: Understand the complete video analytics pipeline architecture — microservice decomposition, data flows, streaming vs batch, agent integration.

---

## Refresh Summary (Nov 2026)

- The repo moved from `NVIDIA/metropolis-vss` to the **NVIDIA-AI-Blueprints** org; releases since June: **v3.2.1** (Jul 23) and **v3.3.0** (Oct 21). Development is very active (~2,300 commits since June)
- **VSS 3.3.0 highlights**: `vss-build-vision-ai` unified build skill; skills reorganized into `deployment/`, `operations/`, `tools/`, `benchmarking/`; **Adaptive EVS** token pruning in RT-VLM (content-dependent similarity pruning, per-stream video sessions, token-budgeted clip packing); the **`vss` CLI** as the supported operations interface; Elasticsearch-backed **agent memory** with bounded introspection; docs built with Fern + GitHub Actions
- **New services**: `rt-cv-3d` (RT-DETR + Multi-View 3D Tracking → fused BEV output), **SDRC** (Sensor Distribution and Routing Controller — stream placement and traffic routing), configurators (`vss-configurator`, `vss-rt-config-adaptor`)
- **Models updated**: Cosmos3 Nano Reasoner + Nemotron 3.5 Lightning 30B A3B (replacing Cosmos Reason 1/2 + Qwen3-VL era defaults)
- **Profiles**: developer profiles `base`, `alerts` (modes `2d_vlm` / `2d_cv`), `lvs`, `search`; **`warehouse` is the only supported industry profile** (smart-city retired as a supported industry Foundation)
- **DeepStream 9.2 is now an open-source monorepo** (sources Apache-2.0, [NVIDIA/DeepStream](https://github.com/NVIDIA/DeepStream)) — CUDA 13.2, TensorRT 10.16; consolidates the former NVIDIA-AI-IOT repos
- Hardware matrix now includes DGX Station GB300, DGX Spark, IGX Thor (T5000/T7000), Jetson AGX Thor, Jetson Orin (JetPack 7.2.x); Brev Launchable for 2× RTX PRO 6000 SE on AWS

---

## Architecture: Three Processing Tiers

### Tier 1: Real-Time Video Intelligence (GPU-Accelerated Feature Extraction)

| Microservice | Technology | Purpose | Outputs |
|---|---|---|---|
| **RT-CV** | DeepStream SDK 9.2 + TensorRT/Triton | Object detection, classification, multi-object tracking | Detection metadata (bboxes, tracking IDs, confidences) → message broker |
| **RT-CV-3D** (new in 3.x) | RT-DETR + Multi-View 3D Tracking (MV3DT) | Multi-camera fused bird's-eye-view 3D detection/tracking | BEV detections → `mdx-bev` topic |
| **RT-Embedding** | Cosmos-Embed models | Semantic embeddings from video/images/RTSP | Vector embeddings → message broker |
| **RT-VLM** | Cosmos3 Nano Reasoner (+ Adaptive EVS token pruning) | Natural language captions, incident detection | Text captions, incident alerts → message broker |

Detection models in RT-CV: RT-DETR (warehouse/smart city), Grounding DINO, Mask-Grounding-DINO, Sparse4D (3D multi-camera), plus customer models via the `rtvi-cv-scaffold-vss-service` contract (YOLO26 reference).

All RT services use "streaming batched inference" — GPU batches across concurrent camera streams.

### Tier 2: Downstream Analytics (Enrichment)

| Microservice | Purpose | Input | Output |
|---|---|---|---|
| **Behavior Analytics** | Spatial AI analytics, incident detection | Frame metadata from broker | Trajectories, speed/direction/dwell-time, spatial violation alerts |
| **Alerts** | VLM-based alert verification | Alerts from Behavior Analytics | Verified alerts (confirmed/rejected/unverified) with VLM reasoning traces |

Behavior Analytics capabilities: MTMC tracking, trajectory analysis, tripwire crossing, ROI entry/exit, proximity detection, restricted zones, confined area violations.

### Tier 3: Agent & Offline Processing (MCP-Based)

Agent orchestrates vision tools via **Model Context Protocol (MCP)**:

- Video understanding (VLM Q&A over clips)
- Semantic search (embedding-based retrieval)
- Video summarization (chunked caption aggregation)
- Clip/snapshot retrieval
- Report generation

Agent harnesses: NemoClaw (host-side, default in the build skill), OpenClaw, Hermes; the repo ships `.openclaw/` and `.hermes/` self-contained harness packages. Operations go through the **`vss` CLI** (command groups: `vios`, `vlm`, `summarize`, `search`, `memory`, `analytics`) — skills drive the CLI rather than constructing REST endpoints.

**Agent memory (3.3.0)**: `vss configure memory` enables Elasticsearch-backed structured jobs and records (`vss memory get/query/events`); bounded introspection answers from stored records first with at most three grounded VLM follow-ups; `vss-ask-video` checks hot conversation context → Markdown memory → structured memory → introspection before running a VLM on an exact window.

---

## Data Flow Diagram

```text
Cameras/NVRs/Files
        │ RTSP / ONVIF / Milestone VMS
        ▼
┌────────────────┐
│ VIOS (Video    │  NVStreamer + REST APIs
│ IO & Storage)  │  (sensor, live, replay, record, proxy, storage mgmt)
└────────┬───────┘
         │ RTSP
   ┌─────┼─────┐
   ▼     ▼     ▼
RT-CV  RT-VLM  RT-Embedding     (+ RT-CV-3D for multi-view BEV)
   │     │     │
   └─────┼─────┘
         │ Metadata streams (NVSchema protobuf)
         ▼
┌───────────────────┐
│ Message Broker    │  Kafka (KRaft, no ZK) or Redis Streams
│ (15+ topics)      │
└────────┬──────────┘
   ┌─────┼─────┐
   ▼     ▼     ▼
Behavior  Alerts  Logstash
Analytics Verif.  (Protobuf decode)
   │       │       │
   └───────┼───────┘
           ▼
   Elasticsearch
           │
           ▼
   VSS Agent (MCP + vss CLI + agent memory)
           │
           ▼
   UI / Reports / External
```

**SDRC (new)** — the Sensor Distribution and Routing Controller assigns live streams to backend workers and keeps routing stable and recoverable; it makes explicit the stream-placement layer that was implicit in earlier versions.

---

## Kafka Topic Taxonomy

```text
mdx-raw              — Raw detection metadata
mdx-bev              — Bird's-eye-view 3D detections
mdx-behavior         — Behavior analytics events
mdx-behavior-plus    — Extended behavior analytics
mdx-frames           — Frame-level metadata
mdx-mtmc             — Multi-target multi-camera tracking
mdx-alerts           — Alerts from behavior analytics
mdx-vlm-alerts       — Real-time VLM alerts
mdx-vlm-incidents    — VLM-verified incidents
mdx-vlm-captions     — VLM-generated captions
mdx-embed            — Video embeddings
mdx-embed-filtered   — Filtered embeddings
mdx-incidents        — Confirmed incidents
mdx-notification     — System notifications
mdx-events           — Spatial events (tripwire, ROI)
```

Message broker is swappable: Kafka or Redis via `STREAM_TYPE` env var.

---

## DeepStream Pipeline Architecture

### GStreamer Pipeline Stages

```text
Source → Decode → Preprocess → Batch → Inference → Postprocess → Track → Analytics → OSD → Encode/Display
```

### Key GStreamer Plugins (20+)

**Inference**: nvinfer (TensorRT), nvinferserver (Triton), nvdspreprocess, nvdspostprocess
**Tracking**: nvtracker (IOU, NvSORT, NvDeepSORT, NvDCF, MaskTracker)
**Analytics**: nvdsanalytics (line crossing, ROI counting, direction)
**Stream Mgmt**: nvstreammux (batching), nvstreamdemux, nvmultiurisrcbin, nvurisrcbin
**Display**: nvmultistreamtiler, nvdsosd, nvsegvisual, nvofvisual
**Video**: nvvideoconvert, nvdewarper, nvof (optical flow)
**Encode/Decode**: nvvideo4linux2 (NVDEC/NVENC), nvjpegdec/enc
**Messaging**: nvmsgconv (metadata → JSON/Protobuf), nvmsgbroker (Kafka, MQTT, AMQP, Redis)
**3D/Depth**: nvds3dfilter, nvds3dbridge, nvds3dmixer
**Networking**: NvDsUcx, nvdsxfer (multi-dGPU), nvunixfd (cross-process)

### Hardware Acceleration Points

| Hardware | Plugins | Function |
|---|---|---|
| NVDEC | nvvideo4linux2 (decoder) | H.264/H.265/VP9 decoding |
| NVENC | nvvideo4linux2 (encoder) | H.264/H.265 encoding |
| GPU (CUDA) | nvinfer, nvtracker, nvvideoconvert, nvdsosd, nvof | Inference, tracking, conversion |
| VIC (Jetson) | nvvideoconvert | Hardware scaling/color conversion |
| TensorRT | nvinfer | Deep learning inference |
| Triton | nvinferserver | Multi-framework inference serving |

### Metadata Schema Hierarchy

```text
NvDsBatchMeta (root)
├── NvDsFrameMetaList
│   └── NvDsFrameMeta (per-frame)
│       ├── source_id, frame_num, timestamp
│       ├── NvDsObjectMetaList
│       │   └── NvDsObjectMeta (per-object)
│       │       ├── class_id, tracking_id, confidence
│       │       ├── rect_params (bbox), mask_params (segmentation)
│       │       ├── NvDsClassifierMetaList (secondary classifiers)
│       │       └── NvDsUserMetaList (custom)
│       ├── NvDsDisplayMetaList (OSD rendering)
│       └── NvDsUserMetaList (custom frame-level)
└── NvDsUserMetaList (custom batch-level)
```

---

## Deployment Model

### Docker Compose (Primary)

Hierarchical compose structure with developer profiles and industry profiles:

**Developer Profiles**: base, lvs (video summarization), search, alerts (modes: `2d_vlm` real-time alerting, `2d_cv` alert verification)
**Industry Profiles**: warehouse (2D RT-DETR or 3D MV3DT variants; **the only supported industry profile** — smart-city is no longer a supported Foundation)

Composable via the `vss-build-vision-ai` skill as stock profiles or **delta overlays** on a profile Foundation; build artifacts land in `_builds/<name>/`.

**Infrastructure stack**: Kafka (KRaft), Redis, Elasticsearch 9.3, Kibana, Logstash (with custom Redis Streams input plugin), Phoenix (ML observability), HAProxy

### Kubernetes/Helm

- 8×GPU default (one per service)
- GPU allocation via `NVIDIA_VISIBLE_DEVICES`
- NVIDIA Cloud Native Stack + GPU Operator

### Hardware Platforms

**Datacenter**: H100, A100, L40S, RTX PRO 6000 SE (Brev Launchable reference: 2× RTX PRO 6000 SE on AWS), DGX Station GB300
**Edge**: DGX Spark, IGX Thor (T5000/T7000), Jetson AGX Thor, Jetson Orin (JetPack 7.2.x)

Supported hosts: Ubuntu 24.04 (x86), DGX OS 7.6 (GB300), DGX OS 7.5 (Spark), IGX-SW 2.0, JetPack 7.2. Edge model recipes and unified-memory budgeting for Spark/Thor are documented in the build skill.

---

## Batch vs Streaming

| Mode | Mechanism | Use Case |
|---|---|---|
| **Real-time streaming** | RT-CV/RT-VLM/RT-Embedding process live RTSP with GPU-batched inference | Live monitoring, alerts |
| **Batch/offline** | Video Summarization microservice + Agent on-demand analysis | Report generation, archival search, post-event investigation |

DeepStream batching: `nvstreammux` batches multiple streams into single GPU batch. VLM batching requires single-stream-per-batch (temporal coherence).

---

## Customization Mechanisms

1. **Model swapping**: VLM/LLM via env vars (`VLM_ENDPOINT_URL`, `LLM_ENDPOINT_URL`) or the `rtvi-vlm-customize-model` / `rtvi-cv-customize-model` skills; detection models via ONNX path in config
2. **Custom perception services**: the `rtvi-cv-scaffold-vss-service` skill scaffolds a standalone DeepStream microservice (YOLO26 reference) that publishes NVSchema protobuf to `mdx-raw` and drops into Search/Alerts compose profiles — the documented third-party integration contract
3. **Fine-tuning**: TAO Toolkit for RT-DETR, Sparse4D on custom datasets; SOP-compliance VLM fine-tuning via [sop-monitoring-blueprints](https://github.com/NVIDIA/sop-monitoring-blueprints)
4. **Behavior rules**: YAML/JSON config for tripwire, ROI, proximity, zones
5. **Custom DeepStream plugins**: Template interfaces for video processing, tracking, messaging
6. **Agent skills**: agentskills.io spec; operations via the `vss` CLI; harness choices NemoClaw/OpenClaw/Hermes
7. **Developer/industry profiles**: Pre-configured microservice bundles, composable as delta overlays

Evaluation support: `libs/analytics/spatialai-data-utils` (SDU) ships detection (mAP) and tracking (HOTA, CLEAR, identity, count) evaluators plus calibration/BEV geometry utilities.

---

## Key Findings for Red Hat Platform

### 1. Three-Tier Architecture is the Pattern

The RT feature extraction → analytics enrichment → agentic reasoning decomposition is clean and reusable. Each tier scales independently. Red Hat could replicate this with: GStreamer + vLLM (Tier 1), custom analytics services (Tier 2), MCP-based agents (Tier 3).

### 2. Message Broker as Integration Backbone

Kafka/Redis with well-defined topic taxonomy is the glue. This is standard infrastructure Red Hat already supports (AMQ Streams / Strimzi).

### 3. DeepStream is GStreamer + NVIDIA plugins — and now open source

The core pipeline is GStreamer. The NVIDIA value-add is hardware-accelerated plugins (NVDEC, nvinfer, nvtracker). **Since DeepStream 9.2 the sources are Apache-2.0 in a public monorepo** ([NVIDIA/DeepStream](https://github.com/NVIDIA/DeepStream)), consolidating the former NVIDIA-AI-IOT repos, with GitHub-released packages and GHCR images. This materially changes the partner calculus: a Red Hat GStreamer stack can consume and extend the open plugins directly rather than treating DeepStream as a closed black box.

### 4. VIOS is the Missing Piece

Video IO & Storage (NVStreamer + 6 REST APIs) handles camera management, recording, playback, proxy. This is infrastructure that any video analytics platform needs and is not NVIDIA-specific.

### 5. Security Model is Absent

VSS assumes deployment in trusted, isolated network. No built-in auth. This is a differentiation opportunity for Red Hat (RBAC, TLS, audit logging from OpenShift).

# System Design — AI-Based Exterior House Renovation & Cost Estimation System

**Document type:** Technical System Design (Assessment Deliverable)
**Scope:** Architecture, AI/ML pipeline, estimation methodology, data model, APIs, deployment, and limitations
**Author role:** Senior AI Engineer

---

## 1. Executive Summary

The platform lets a homeowner upload a photo of their house exterior, redesign it with chosen materials, and receive an area-driven, transparent cost estimate — all *before* construction begins.

The system is built around a six-stage pipeline:

1. **Ingest & validate** the uploaded image.
2. **Understand the structure** by segmenting the facade into named regions (walls, windows, balcony, pillars, parapet, gate, roof edge).
3. **Apply materials** to selected regions via a material catalog.
4. **Visualize** a photorealistic redesign that preserves the original building geometry.
5. **Estimate surface areas** using depth + reference-scale geometry.
6. **Compute quantities and cost** through a configurable rules engine, then export a report.

The core engineering challenge is not any single model but the *chaining of vision understanding → controllable generation → metric estimation* into one coherent, editable, auditable workflow. The design treats heavy ML inference as **asynchronous jobs** behind a queue so the product stays responsive and horizontally scalable.

---

## 2. Design Goals & Guiding Principles

| Principle | What it means in this system |
|---|---|
| **Structure preservation** | The redesign must look like *the user's house*, not a generic AI house. Building geometry, openings, and proportions are locked; only surfaces change. |
| **Human-in-the-loop** | Segmentation and area estimates are imperfect, so every automated step is *correctable* by the user before it feeds costing. |
| **Auditable costing** | Every rupee in the estimate traces back to area → quantity → rate. Nothing is a black box; the report is defensible in front of a contractor. |
| **Async by default** | Diffusion and depth models take seconds to tens of seconds. The UI never blocks; jobs are queued and results are streamed back. |
| **Configurable, not hard-coded** | Material coverage, wastage %, and rates live in data, not code, so rates can be edited per user/region (FR 5.7). |
| **Graceful degradation** | If metric scale can't be recovered confidently, the system falls back to user-provided measurements rather than producing silent garbage. |

---

## 3. High-Level Architecture

```mermaid
flowchart TB
    subgraph Client["Client (Web App)"]
        UI[React SPA<br/>Upload · Region Editor · Material Picker · Cost View]
    end

    subgraph Edge["API & Orchestration"]
        GW[API Gateway / FastAPI]
        AUTH[Auth Service]
        ORCH[Job Orchestrator]
        Q[(Message Queue<br/>Redis / RabbitMQ)]
    end

    subgraph ML["AI/ML Workers (GPU)"]
        QC[Quality Gate]
        SEG[Segmentation Service]
        GEN[Generative Visualization<br/>Diffusion + ControlNet]
        DEPTH[Depth & Geometry Service]
    end

    subgraph Logic["Business Logic (CPU)"]
        QTY[Quantity Engine]
        COST[Cost Engine]
        REP[Report Generator]
    end

    subgraph Data["Data Layer"]
        OBJ[(Object Storage<br/>images / outputs)]
        DB[(PostgreSQL<br/>projects · regions · catalog · rates)]
        CACHE[(Redis Cache)]
    end

    UI --> GW --> AUTH
    GW --> ORCH --> Q
    Q --> QC --> SEG --> GEN
    SEG --> DEPTH
    DEPTH --> QTY --> COST --> REP
    ML --> OBJ
    Logic --> DB
    GW --> DB
    GEN --> OBJ
    REP --> OBJ
```

**Reading the diagram:** the client only ever talks to the API Gateway. Anything compute-heavy is dispatched onto the queue and picked up by stateless workers. State lives in Postgres (structured) and object storage (images), so workers can scale out independently.

---

## 4. Component Breakdown

### 4.1 Client (Web SPA)
- **Upload widget** with client-side pre-checks (file type, min resolution) before bytes leave the browser.
- **Region editor**: an interactive canvas (e.g. Konva/Fabric over the image) where detected masks are shown as editable polygons. The user can re-label, merge, split, or redraw a region. This directly satisfies FR 5.2 ("review and correct detected regions").
- **Material picker**: catalog browser; drag-and-drop or tap-to-assign a material to a region; supports multiple saved combinations (FR 5.3).
- **Comparison view**: original vs redesigned, slider or side-by-side (FR 5.4).
- **Cost panel**: live, editable rate table; recomputes on change (FR 5.7).

### 4.2 API Gateway
Single entry point. Handles auth, request validation, rate limiting, presigned upload URLs, and translates user actions into orchestrated jobs. Stateless and horizontally scalable behind a load balancer.

### 4.3 Job Orchestrator + Queue
ML stages are long-running, so each is a queued task. The orchestrator builds a small DAG per request (e.g. `quality → segmentation → depth` can branch; `segmentation → generation` is sequential). Workers report status back; the client subscribes via WebSocket/SSE or polls a `/jobs/{id}` endpoint.

### 4.4 AI/ML Workers (GPU)
Stateless containers, each loading one model family, autoscaled on GPU nodes (see §6).

### 4.5 Business Logic (CPU)
Quantity engine, cost engine, and report generator are deterministic, fast, CPU-only, and unit-testable. Kept separate from ML so costing logic can be validated independently of model output.

### 4.6 Data Layer
- **Object storage (S3-compatible):** original uploads, segmentation masks, generated renders, PDF reports.
- **PostgreSQL:** users, projects, regions/polygons, material catalog, rate tables, estimates, job records.
- **Redis:** cache + queue broker + job status.

---

## 5. AI/ML Pipeline (Core)

This is the heart of the system. Each stage below lists the **job**, a **recommended approach**, **alternatives**, and **why**.

### Stage 1 — Image Quality Gate (FR 5.1)
**Job:** accept usable images, reject or guide on bad ones.

- **Resolution / aspect checks** — reject below a minimum (e.g. < 1024px on the long edge).
- **Blur detection** — variance of the Laplacian; below a threshold → "image too blurry."
- **Exposure check** — histogram analysis for over/under-exposure.
- **"Is this a building?" classifier** — a lightweight image classifier (e.g. a fine-tuned MobileNet/CLIP zero-shot) to reject selfies, interiors, etc.
- **Output:** pass/fail + a human-readable reason so the UI can guide the user ("move closer," "retake in daylight").

### Stage 2 — Exterior Structure Identification (FR 5.2)
**Job:** label every pixel as a building component and produce editable region polygons → the "surface map."

**Recommended:** semantic/panoptic segmentation model fine-tuned on facade data.
- Classes: `wall, window, door, balcony, pillar/column, parapet, gate, roof_edge, sky, vegetation, ground`.
- Backbone options: **SegFormer** or **Mask2Former** (strong accuracy/efficiency), or **DeepLabV3+** as a simpler baseline.
- Training data: facade datasets (CMP Facade, eTRIMS) + a custom-labeled set of local Indian residential exteriors for domain fit.

**Alternative / complementary:** **SAM 2 (Segment Anything)** for high-quality class-agnostic masks, then a small classifier (or CLIP) assigns semantic labels. This is excellent when labeled facade data is scarce, and pairs naturally with the user's click-to-correct editor.

**Why this matters:** the masks become both (a) the *regions to re-texture* in Stage 3 and (b) the *areas to measure* in Stage 4. Accuracy here propagates everywhere — which is exactly why Stage 2 output is always shown to the user for correction before anything downstream runs.

**Output:** per-class masks + vectorized polygons stored against the project.

### Stage 3 — Material Application & Renovation Visualization (FR 5.3, 5.4)
**Job:** render the user's house with chosen materials, *without* changing its geometry.

Two strategies; the design uses a **hybrid**:

| | A. Texture compositing | B. Generative (diffusion) |
|---|---|---|
| Method | Perspective-warp a material texture onto the masked region | Masked inpainting with a diffusion model conditioned on structure |
| Realism | Moderate (good for flat paint/tiles) | High (handles lighting, reflections, stone, glass) |
| Speed/cost | Fast, cheap, deterministic | Slower, GPU-heavy |
| Control | Exact | Needs conditioning to stay faithful |

**Recommended generative core:** **Stable Diffusion XL Inpainting + ControlNet.**
- The **mask** restricts changes to only the selected region (windows/openings are protected by negative masks).
- **ControlNet conditioning** on **depth + edges (Canny) + segmentation** locks the building's geometry so the output is the *same house*, re-surfaced.
- The **prompt** is generated from the catalog entry (e.g. "natural grey stone cladding, matte finish, realistic outdoor daylight").
- Optionally a **material LoRA** per material family for consistent, controllable looks.

**Practical rule:** use compositing for simple flat paint (fast, exact color), and diffusion for textured/reflective materials (stone, glass railing, wood panels) where lighting realism matters. Both write to object storage; the UI shows original vs redesigned (FR 5.4).

### Stage 4 — Surface Area Estimation (FR 5.5)
Given its difficulty, this gets a dedicated section below (§6). It runs partly in parallel with Stage 3 since it depends on Stage 2 masks, not on the render.

---

## 6. Surface Area Estimation Methodology (FR 5.5)

This is the hardest part of the system and the one an assessor will probe, so the approach is explicit about *how* it gets to a number and *how confident* that number is.

A single photo has no inherent scale — a wall could be 3m or 30m wide. We recover scale through a layered strategy and degrade gracefully:

**Layer 1 — Facade rectification (remove perspective).**
Detect vanishing points / dominant planes and compute a homography to warp the facade to a fronto-parallel (head-on) view. In the rectified plane, areas are proportional, so relative measurements become reliable even before absolute scale.

**Layer 2 — Monocular depth.**
Run a depth model (**Depth Anything V2** / **MiDaS**, or a *metric* depth model like **ZoeDepth / Metric3D** when absolute units are needed) to get per-pixel geometry, helping separate planes (front wall vs recessed balcony) and improving rectification.

**Layer 3 — Scale anchoring (the key step).**
Convert pixels → real meters using a reference of known real-world size:
- **Standard-object priors:** detect a door (typical height ~2.0–2.1 m) or standard window, and use it as a ruler.
- **Repeating elements:** brick/block courses or tile lines give a known module.
- **User-provided measurement (most reliable):** the UI invites the user to enter one known dimension (e.g. "main door height = 2.1 m" or "front wall width = 9 m"). One measurement calibrates the entire facade.

**Layer 4 — Per-region computation.**
With a pixels-per-meter scale established in the rectified plane:
- **Wall / cladding / paint area** = region polygon area − openings (windows/doors) area.
- **Balcony, pillar, parapet area** = respective masked polygon areas (pillars approximated as developed surface = perimeter × height when a 3D estimate is needed).
- **Railing length** = length of the railing polyline in rectified, scaled coordinates (running feet/metre).

**Confidence & honesty.** Every area carries a **confidence band** (e.g. ±15%) driven by scale-source quality: user-measured = high confidence; standard-object prior = medium; pure heuristic = low + a UI nudge to enter a measurement. The document/report states clearly that estimates are *advisory* (per the brief's assumptions), not survey-grade.

```mermaid
flowchart LR
    M[Stage 2 Masks] --> R[Rectify facade<br/>homography]
    D[Depth model] --> R
    R --> S{Scale source?}
    S -->|User measurement| H[High confidence]
    S -->|Standard object| MED[Medium confidence]
    S -->|Heuristic only| L[Low confidence + prompt user]
    H --> A[Per-region areas<br/>+ openings subtracted]
    MED --> A
    L --> A
    A --> QTY[Quantity Engine]
```

---

## 7. Quantity & Cost Estimation Engine (FR 5.6, 5.7)

Deterministic, CPU-only, fully configurable. All factors live in the database, never hard-coded.

### 7.1 Material configuration (per catalog item)
```
unit                e.g. litre, sqft, box, running_ft
coverage_per_unit   e.g. paint: 130 sqft/litre/coat; tile: 1.0 sqft/tile
packaging_unit      e.g. paint sold per 1/4/10 L; tiles per box of 6
wastage_pct         e.g. paint 5%, tiles 10%, cladding 8%
coats / layers      e.g. paint 2
material_rate       editable, per unit
labor_rate          editable, per sqft or per running_ft
```

### 7.2 Quantity formulas
- **Net area** = `region_area − openings_area`
- **Paint (litres)** = `net_area × coats ÷ coverage_per_unit × (1 + wastage_pct)`
- **Tiles / cladding (pieces)** = `ceil(net_area × (1 + wastage_pct) ÷ unit_area)`; **boxes** = `ceil(pieces ÷ pieces_per_box)`
- **Stone cladding (sqft)** = `net_area × (1 + wastage_pct)`
- **Railing (running ft)** = `polyline_length × (1 + wastage_pct)`

### 7.3 Cost formulas
```
material_cost(category) = quantity × material_rate
labor_cost(category)    = (area or length) × labor_rate
category_total          = material_cost + labor_cost
grand_total             = Σ category_total  (+ optional overhead %, contingency %)
```

### 7.4 Worked micro-example
Front wall 400 sqft, two windows = 40 sqft → net 360 sqft, emulsion paint, 2 coats, 130 sqft/L coverage, 5% wastage:
`360 × 2 ÷ 130 × 1.05 ≈ 5.82 L → round to packaging.`
Material = `5.82 × rate/L`; Labor = `360 × labor_rate/sqft`. Both shown as separate, editable lines.

Editing any rate in the UI re-runs only the cost engine (no ML rerun), so recalculation is instant (FR 5.7).

---

## 8. Data Model (simplified)

```mermaid
erDiagram
    USER ||--o{ PROJECT : owns
    PROJECT ||--o{ IMAGE : has
    PROJECT ||--o{ REGION : has
    REGION }o--|| MATERIAL : assigned
    PROJECT ||--o{ ESTIMATE_LINE : produces
    MATERIAL ||--o{ RATE : has

    USER { uuid id; string name; string email }
    PROJECT { uuid id; uuid user_id; string status; timestamp updated_at }
    IMAGE { uuid id; uuid project_id; string s3_key; string type }
    REGION { uuid id; uuid project_id; string label; json polygon; float area_sqft; float confidence }
    MATERIAL { uuid id; string name; string category; float coverage; float wastage_pct; string unit }
    RATE { uuid id; uuid material_id; float material_rate; float labor_rate; string region_code }
    ESTIMATE_LINE { uuid id; uuid project_id; string category; float qty; float material_cost; float labor_cost }
```

`REGION` stores both the editable polygon (for the canvas) and the derived area + confidence (for costing). Projects are re-editable and saveable (NFR).

---

## 9. Key API Endpoints (illustrative)

| Method & path | Purpose |
|---|---|
| `POST /projects` | Create a project |
| `POST /projects/{id}/upload-url` | Get presigned URL; client uploads image directly |
| `POST /projects/{id}/analyze` | Kick off quality → segmentation → depth (async job) |
| `GET /jobs/{job_id}` | Poll job status / results |
| `PUT /projects/{id}/regions` | Save user-corrected regions |
| `POST /projects/{id}/render` | Apply materials → generate visualization (async) |
| `POST /projects/{id}/estimate` | Compute quantities + cost |
| `PUT /projects/{id}/rates` | Edit rates → recompute cost only |
| `POST /projects/{id}/report` | Generate downloadable PDF report (FR 5.8) |

---

## 10. Request Lifecycle (sequence)

```mermaid
sequenceDiagram
    participant U as User
    participant API as API Gateway
    participant Q as Queue
    participant W as ML Workers
    participant L as Cost Engine
    U->>API: Upload image + analyze
    API->>Q: enqueue(quality, seg, depth)
    Q->>W: process stages
    W-->>API: masks + areas (status updates)
    API-->>U: show editable regions
    U->>API: correct regions + pick materials
    API->>Q: enqueue(render)
    Q->>W: diffusion + ControlNet
    W-->>U: redesigned image
    U->>API: request estimate
    API->>L: areas + rates
    L-->>U: cost breakdown
    U->>API: edit rate
    API->>L: recompute (no ML)
    L-->>U: updated total
```

---

## 11. Technology Stack

| Layer | Choice | Rationale |
|---|---|---|
| Frontend | React + TypeScript, Konva/Fabric canvas | Interactive region editing |
| API | FastAPI (Python) | Same language as ML; async support |
| Queue / cache | Redis (broker) or RabbitMQ + Celery | Decouple slow ML from API |
| ML serving | PyTorch workers; Triton/TorchServe optional | GPU model serving |
| Segmentation | SegFormer / Mask2Former or SAM 2 + classifier | Accuracy vs label-scarcity tradeoff |
| Generation | SDXL Inpainting + ControlNet (depth/canny/seg) | Structure-preserving realism |
| Depth | Depth Anything V2 / ZoeDepth | Plane separation + metric scale |
| DB | PostgreSQL | Relational, transactional costing data |
| Storage | S3-compatible | Large image/render blobs |
| Reports | WeasyPrint / ReportLab → PDF | FR 5.8 |
| Infra | Docker + Kubernetes, GPU node pool, autoscaling | Independent scaling of ML vs API |

---

## 12. Non-Functional Requirements Mapping

- **Usable by non-technical users:** guided flow, plain-language quality feedback, click-to-correct editor.
- **Standard internet connections:** images uploaded once via presigned URL; renders fetched on demand; thumbnails first.
- **Reasonable response time:** async jobs + progress UI; cost recompute is instant (no ML).
- **Re-edit & save projects:** all state persisted in Postgres/S3; projects resumable.
- **Multiple concurrent users:** stateless API + worker pools + queue → horizontal scaling; GPU autoscaling for ML.

---

## 13. Security & Privacy

- Auth (JWT/OAuth), per-user project isolation (row-level scoping).
- Presigned, time-limited upload/download URLs; private buckets.
- House photos are personal data → encryption at rest and in transit, retention controls, and user-initiated deletion.
- Rate limiting and input validation at the gateway; ML workers never exposed publicly.

---

## 14. Phased Roadmap (MVP → Full)

**Phase 1 — MVP (prototype for this assessment):**
Upload → segmentation (with manual correction) → paint/color application via compositing → user-anchored area estimation → cost engine → PDF report. Proves the full chain end to end.

**Phase 2:**
Diffusion + ControlNet generative visualization; standard-object auto-scaling; multiple material combinations and comparison view.

**Phase 3:**
Multi-view fusion for better geometry; learned area estimation; contractor/supplier rate integrations; saved templates and project sharing.

---

## 15. Assumptions & Limitations (stated honestly)

- **Single-image geometry is inherently approximate.** Areas are advisory, not survey-grade; confidence bands and the option to enter measurements mitigate this.
- **Residential, low-rise only**, exterior only — matching the brief's scope.
- **No structural engineering**; the system plans finishes, not load-bearing changes.
- **Occluded surfaces** (hidden behind trees, vehicles, neighbouring walls) can't be measured and are flagged, not guessed.
- **Generative output is a visualization aid**, not a construction drawing; final colors/finishes vary by real-world material batch and lighting.
- **Rates are user/region dependent** and must be reviewed before treating totals as a budget.

---

## 16. Why This Design Holds Up

The architecture separates three concerns that are usually muddled together: *seeing* the house (segmentation), *re-imagining* it (controllable generation), and *measuring* it (geometry + scale). Each is independently testable, independently scalable, and correctable by the user before it influences money. The costing layer is deterministic and fully auditable, so the final report — original image, redesign, bill of quantities, and line-item costs — is something a homeowner can confidently put in front of a contractor.

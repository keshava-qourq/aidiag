# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

AIdiag is a synthetic-data-only proof of concept pairing a mobile-friendly patient flow with a dense clinician flow in one React SPA, backed by a FastAPI service, an explainable ASAS/SPARTAN engine, and an RQ/Redis background pipeline that keeps persona ingest-to-summary under 60 seconds.

Version 1, status approved. Two audiences share one codebase: patient side (persona-anchored session, merged provenance-tagged health story, one-question-per-screen intake, shareable visit-prep) and clinician side (risk-sorted worklist, evidence-linked case summary, decision/outcome capture). Backend hosts the rules engine, a reproducible synthetic FHIR R4 + claims generator, and the ingestion pipeline. PostgreSQL 16 stores patients, timeline, raw FHIR bundles (JSONB), signals, evaluations and evidence rows with 100% source linkage. A hosted Anthropic (Claude) call extracts imaging/note signals. S3 holds generated artifacts and shared visit-prep sheets. Patient-facing screens never show a risk score, tier or named disease, preserving the FDA non-device CDS posture.

### ARCH-COMP-web_frontend · approved · source: architecture:components:web_frontend

Single responsive React 19 SPA serves both the patient flow and the clinician flow from one codebase, with the patient side barred from rendering any score, tier, or named disease.

Patient & Clinician Web App (React 19). Patient flow: persona session, health story, intake, visit-prep, QR share, post-workup update. Clinician flow: worklist, one-page case summary, decision/outcome capture, demo replay. The design explicitly enforces that patient screens never render risk score, tier, or named disease.

### ARCH-COMP-api_backend · approved · source: architecture:components:api_backend

FastAPI 0.115 typed REST API handles opaque-token sessions, persona selection, timeline reads, intake, visit-prep/share, clinician worklist/case summary, and decision/outcome capture, enqueuing long-running work to the background worker.

Separates patient vs. clinician authorization so clinician-only payloads are never reachable from a patient session. Enqueues generation and ingestion jobs and reads engine results rather than computing them inline.

### ARCH-COMP-rules_engine · approved · source: architecture:components:rules_engine

The explainable ASAS/SPARTAN rules engine evaluates each patient against a configurable axSpA condition pack, assigning exactly one tier and linking every piece of evidence to its source record.

Python module inside the FastAPI 0.115 codebase. Assigns one of High/Moderate/Low/Insufficient history; lists ASAS/SPARTAN criteria met/missing; splits evidence for/against with each item linked to its source record; flags conflicting prior labels; builds a suggested workup with reasons; surfaces the ingested ML risk field. Returns Insufficient history (never Low) when reachable data is below the pack threshold.

### ARCH-COMP-ingestion_worker · approved · source: architecture:components:ingestion_worker

An RQ background worker runs synthetic data generation, FHIR/claims ingestion, hosted-LLM signal extraction, and engine evaluation off the web request path.

Python RQ worker sharing the FastAPI 0.115 codebase. Generates 7 personas plus the labeled cohort, ingests FHIR R4 + claims into the unified timeline, calls the hosted LLM for signal extraction, and triggers engine evaluation. Degrades gracefully when no LLM key is set: still ingests structured data and records the missing extraction rather than failing.

### ARCH-COMP-condition_pack_store · approved · source: architecture:components:condition_pack_store

Condition pack configuration (signals, codes, rules, thresholds, copy) is stored as reloadable JSONB rows plus seed files so threshold or copy changes take effect without code changes.

PostgreSQL 16 JSONB + Python loader. Only the axSpA pack is present in this release; the design anticipates multiple packs via the same mechanism.

### ARCH-COMP-database · approved · source: architecture:components:database

PostgreSQL 16 is the system of record for patients, the unified timeline, raw FHIR/claims JSONB, extracted signals, evaluations, evidence, and derived clinician/patient artifacts.

Stores patients, personas, sessions, unified timeline events, raw FHIR bundles and claims (JSONB), extracted signals, evaluations, evidence rows with mandatory source foreign keys, criteria results, conflicting labels, suggested workup, intake answers, decisions, workup outcomes, and condition packs.

### ARCH-COMP-redis_queue · approved · source: architecture:components:redis_queue

Redis 7 decouples generation and ingestion batch jobs from the web app so per-patient ingest-to-summary stays under the 60-second demo target.

Runs as redis:7-alpine; larger cohort generation runs process in the background without blocking interactive requests.

### ARCH-COMP-object_store · approved · source: architecture:components:object_store

Amazon S3 stores generated synthetic FHIR/claims artifacts, cohort exports, and shareable visit-prep sheets/QR images instead of the database.

Keeps large generated and shareable artifacts out of PostgreSQL, referenced by object key from visit_prep_shares and related records.

### ARCH-COMP-anthropic_llm · approved · source: architecture:components:anthropic_llm

A hosted Anthropic (Claude) API call reads imaging reports and clinical notes to extract axSpA signals and the exact text span each signal came from.

Enables the worker to attach extracted signals (e.g., sacroiliitis, iliac-side sclerosis, erosions) to timeline items with a link back to the source text, supporting the evidence-linking requirement.

### ARCH-CP-001 · approved · source: architecture:critical_paths:persona_ingest_to_summary

Selecting a persona for the live demo must produce a clinician case summary in under 60 seconds.

Backend enqueues ingestion; the worker merges FHIR and claims into the timeline, calls Claude for signal extraction, runs the engine, and the clinician case summary becomes available in under 60 seconds. This is the headline demo performance target.

### ARCH-CP-002 · approved · source: architecture:critical_paths:opaque_token_session

Sign-in issues an opaque bearer token in the response body; sign-out or idle timeout revokes it server-side.

Patient opens an invite link or picks a persona; the login response returns an opaque token that the SPA stores and sends as Authorization: Bearer on every call. Sign-out or idle expiry revokes the token server-side, after which the persona data is no longer reachable.

### ARCH-CP-003 · approved · source: architecture:critical_paths:explainable_evaluation

The engine reads the condition pack, scores criteria, and emits every evidence item bound to a source record so 100% of evidence links to a source.

Below-threshold reachable data yields Insufficient history, never Low. This path underlies the evidence-linkage metric and the tiering guarantee.

### ARCH-CP-004 · approved · source: architecture:critical_paths:patient_intake

One-question-per-screen intake persists answers across navigation and, on submit, feeds the timeline, engine, and visit-prep.

Each question carries a why-we-ask note. Answers persist as the patient moves back and forth; on submit they are stored, added to the timeline tagged 'You told us', and made available to the engine and visit-prep.

### ARCH-CP-005 · approved · source: architecture:critical_paths:visit_prep_share

From records plus completed intake, the backend builds a plain-language visit-prep sheet with no verdict and returns a shareable link/QR that opens the clinician view.

The sheet and QR image are stored in S3; opening the share link loads the clinician view of that case.

### ARCH-DATA-001 · approved · source: architecture:entities

The relational data model spans personas/patients/sessions through evidence, evaluations, decisions, outcomes, and visit-prep shares, enforcing mandatory source-record linkage for evidence.

Entities: personas (persona_code, scripted_journey, ground_truth_label, generation_seed); patients (persona_id, synthetic_identifier, ml_risk_score); sessions (token, role, patient_id, expiry/revocation); source_records (kind, fhir_resource_type, raw); timeline_events (source_record_id, event_date, provenance_tag, is_gap_marker); signals (timeline_event_id, source_record_id, signal_type, present, evidence_text, confidence, extracted_by); intake_answers (question_key, answer); condition_packs (code, version, config, is_active); evaluations (risk_tier, one_line_reason, reachable_history_level, ml_risk_score_display, what_we_need, lead_time_days); criteria_results (criterion_code, status, source_record_ids); evidence_items (direction, description, source_record_id, is_top_evidence); conflicting_labels (label, reason, source_record_id); suggested_workup (item, reason); clinician_decisions (decision, reason); workup_outcomes (outcome, details, lowered_tier); visit_prep_shares (share_token, sheet_object_key, qr_object_key, expires_at).

### ARCH-API-001 · approved · source: architecture:endpoints

18 REST endpoints cover session lifecycle, admin data generation/ingestion, patient timeline/intake/visit-prep/update, and clinician worklist/case-summary/decision/outcome/replay.

Session & persona: POST /sessions, POST /sessions/signout, GET /personas. Admin/ingest: POST /admin/generate, POST /patients/{patient_id}/ingest, GET /jobs/{job_id}. Patient: GET /patients/{patient_id}/timeline (no score/tier/disease for patient role), GET /intake/questions, PUT /intake/answers/{question_key}, POST /intake/submit, GET /visit-prep, POST /visit-prep/share, GET /patient/update. Clinician: GET /worklist, GET /cases/{patient_id}/summary, GET /cases/{patient_id}/full-packet, POST /cases/{patient_id}/decision, POST /cases/{patient_id}/outcome, GET /cases/{patient_id}/odyssey-replay. Config: GET /condition-packs.

### ARCH-DEPLOY-001 · approved · source: architecture:deployment_nodes

Deployment topology is AWS-based: S3/CloudFront for the SPA, Fargate/App Runner containers for the API and worker, RDS Postgres, Redis (ECS or ElastiCache), an S3 artifact bucket, and the external Anthropic API.

spa_host: React 19 SPA static hosting (S3 static website + CloudFront). api_service: FastAPI 0.115 app on AWS App Runner / ECS Fargate, Python 3.12 + Uvicorn. worker_service: RQ worker on ECS Fargate, same image as API, Python 3.12. postgres_db: Amazon RDS for PostgreSQL 16. redis_queue: Redis 7 (redis:7-alpine on ECS, or ElastiCache). artifact_bucket: Amazon S3 object storage. anthropic_api: Anthropic (Claude) hosted API, external SaaS.

### ARCH-TECH-frontend · approved · source: architecture:technology_decisions:Frontend

React 19 was chosen over Vue/Svelte to deliver both the patient and clinician flows as one responsive web app with no native build.

Reads the API base URL from VITE_API_BASE_URL and sends an Authorization: Bearer token on every call. Alternatives considered: Vue, Svelte.

### ARCH-TECH-backend · approved · source: architecture:technology_decisions:Backend

FastAPI 0.115 was chosen over Django REST Framework/Flask because the rules engine, synthetic data generator, and hosted-LLM calls are Python work that sits next to the engine/data libraries, and typed models fit the evidence-linked clinician payloads.

Alternatives considered: Django REST Framework, Flask.

### ARCH-TECH-database · approved · source: architecture:technology_decisions:Database

PostgreSQL 16 was chosen over MySQL/MongoDB because the domain is relational, with foreign keys enforcing the 100% source-linkage metric, while JSONB columns hold raw FHIR bundles and the ML risk field in the same store.

Alternatives considered: MySQL, MongoDB.

### ARCH-TECH-cloud · approved · source: architecture:technology_decisions:Cloud

AWS was chosen over GCP/Azure to host Postgres (RDS), object storage (S3), and the container runtime in one place, and because AWS offers HIPAA-eligible services plus a BAA for a later real-patient-data phase.

Rationale explicitly notes avoiding a re-platforming decision later when real patient data is introduced. Alternatives considered: Google Cloud Platform, Microsoft Azure.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web_frontend | Patient & Clinician Web App | React 19 | Single responsive React SPA serving the mobile-friendly patient flow (persona session, health story, intake, visit-prep, QR share, post-workup update) and the clinician flow (worklist, one-page case summary, decision/outcome capture, demo replay). Enforces that patient screens never render risk score, tier or named disease. | api_backend |
| api_backend | FastAPI Application | FastAPI 0.115 | Typed REST API: opaque-token sessions, persona selection, timeline reads, intake capture, visit-prep and share, clinician worklist and case summary, decision and outcome capture. Enqueues generation and ingestion jobs and reads engine results. Separates patient vs clinician authorization so clinician-only payloads are never reachable from a patient session. | database, redis_queue, object_store, rules_engine |
| rules_engine | Explainable ASAS/SPARTAN Engine | Python (FastAPI 0.115 module) | Evaluates each patient against the configurable axSpA condition pack: assigns exactly one tier (High/Moderate/Low/Insufficient history), lists ASAS/SPARTAN criteria met/missing, splits evidence for/against with each item linked to its source record, flags conflicting prior labels, builds the suggested workup with reasons, and surfaces the ingested ML risk field. Returns Insufficient history when reachable data is below the pack threshold, never Low. | database, condition_pack_store |
| ingestion_worker | RQ Background Worker | Python RQ worker (FastAPI 0.115 codebase) | Runs batch jobs off the web request path: synthetic data generation (7 personas and the labeled cohort), FHIR R4 + claims ingestion into the unified timeline, hosted-LLM signal extraction, and triggering engine evaluation. Degrades gracefully when no LLM key is set, still ingesting structured data and recording the missing extraction. | database, redis_queue, object_store, anthropic_llm, rules_engine |
| condition_pack_store | Condition Pack Configuration | PostgreSQL 16 JSONB + Python loader | Holds the axSpA signals, codes, rules, thresholds and copy as reloadable configuration (JSONB rows plus seed files) so a threshold or copy change takes effect on reload without code changes. Only the axSpA pack is present in this release. | database |
| database | PostgreSQL Database | PostgreSQL 16 | System of record: patients, personas, sessions, unified timeline events, raw FHIR bundles and claims (JSONB), extracted signals, evaluations, evidence rows with mandatory source foreign keys, criteria results, conflicting labels, suggested workup, intake answers, decisions, workup outcomes and condition packs. | — |
| redis_queue | Redis Job Queue | Redis 7 (redis:7-alpine) | Message queue that decouples generation and ingestion batch jobs from the web app so per-patient ingest-to-summary stays under the 60-second demo target while larger cohort runs process in the background. | — |
| object_store | Artifact & Share Store | Amazon S3 | Stores generated synthetic FHIR/claims artifacts, cohort exports, and shareable visit-prep sheets and QR images rather than loading them into the database. | — |
| anthropic_llm | Claude Signal Extraction | Anthropic (Claude) API | Hosted LLM that reads imaging reports and clinical notes to extract axSpA signals (e.g. sacroiliitis, iliac-side sclerosis, erosions) and the text span each came from, so the worker can attach signals to timeline items with a link back to the source text. | — |

```mermaid
graph TD
  c_web_frontend["Patient & Clinician Web App"]
  c_api_backend["FastAPI Application"]
  c_rules_engine["Explainable ASAS/SPARTAN Engine"]
  c_ingestion_worker["RQ Background Worker"]
  c_condition_pack_store["Condition Pack Configuration"]
  c_database["PostgreSQL Database"]
  c_redis_queue["Redis Job Queue"]
  c_object_store["Artifact & Share Store"]
  c_anthropic_llm["Claude Signal Extraction"]
  c_web_frontend --> c_api_backend
  c_api_backend --> c_database
  c_api_backend --> c_redis_queue
  c_api_backend --> c_object_store
  c_api_backend --> c_rules_engine
  c_rules_engine --> c_database
  c_rules_engine --> c_condition_pack_store
  c_ingestion_worker --> c_database
  c_ingestion_worker --> c_redis_queue
  c_ingestion_worker --> c_object_store
  c_ingestion_worker --> c_anthropic_llm
  c_ingestion_worker --> c_rules_engine
  c_condition_pack_store --> c_database
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Persona ingest-to-summary (under 60s)

A persona is selected for the live demo; the backend enqueues ingestion, the worker merges FHIR and claims into the timeline, calls Claude for signal extraction, runs the engine, and the clinician case summary becomes available in under 60 seconds.

- **Components:** web_frontend, api_backend, redis_queue, ingestion_worker, anthropic_llm, rules_engine, database, object_store
- **Modules:** app/api/sessions.py, app/ingestion/pipeline.py, app/ingestion/fhir_loader.py, app/ingestion/claims_loader.py, app/integrations/anthropic.py, app/engine/evaluate.py, app/workers/jobs.py
- **Key functions:** start_session(persona_code: str) -> Session, enqueue_ingest(patient_id: str) -> str, ingest_patient(patient_id: str) -> None, merge_timeline(patient_id: str) -> int, extract_signals(report_text, signal_definitions) -> dict, evaluate_case(patient_id: str, pack_code: str) -> Evaluation

```mermaid
sequenceDiagram
  participant P as Patient UI
  participant API as FastAPI
  participant Q as Redis Queue
  participant W as RQ Worker
  participant LLM as Claude
  participant DB as PostgreSQL
  P->>API: POST /sessions select persona
  API->>DB: load persona data refs
  API->>Q: enqueue ingest_patient
  API-->>P: session token and job id
  W->>Q: dequeue job
  W->>DB: merge FHIR and claims into timeline
  W->>LLM: extract signals from reports and notes
  LLM-->>W: signals with source text spans
  W->>DB: attach signals to timeline items
  W->>DB: run engine and store evaluation
  P->>API: GET /cases/{id}/summary
  API->>DB: read evaluation and evidence
  API-->>P: one-page case summary
```

### Opaque-token session sign-in and timeout

Patient opens an invite link or picks a persona; the login response returns an opaque token in the body that the SPA stores and sends as Authorization: Bearer on every call. Sign-out or idle expiry revokes the token server-side.

- **Components:** web_frontend, api_backend, database
- **Modules:** app/api/sessions.py, app/auth/tokens.py, app/auth/deps.py
- **Key functions:** start_session(persona_code: str, role: str) -> Session, resolve_token(token: str) -> SessionContext, revoke_session(token: str) -> None, is_expired(session) -> bool

```mermaid
sequenceDiagram
  participant P as Patient UI
  participant API as FastAPI
  participant DB as PostgreSQL
  P->>API: POST /sessions invite or persona
  API->>DB: create session with opaque token and expiry
  API-->>P: token in response body
  P->>API: GET /timeline with Bearer token
  API->>DB: resolve token and check expiry
  API-->>P: patient-scoped data no score or tier
  P->>API: POST /sessions/signout
  API->>DB: set revoked_at
  API-->>P: session ended
```

### Explainable evaluation with evidence linking

The engine reads the axSpA condition pack, scores criteria, and emits every evidence item (for and against) bound to a source record foreign key so 100% of evidence links to a source; below-threshold data yields Insufficient history, never Low.

- **Components:** rules_engine, condition_pack_store, database
- **Modules:** app/engine/evaluate.py, app/engine/criteria.py, app/engine/evidence.py, app/engine/sufficiency.py, app/engine/pack_loader.py
- **Key functions:** load_pack(pack_code: str) -> ConditionPack, assess_sufficiency(patient_id, pack) -> bool, evaluate_criteria(patient_id, pack) -> list, collect_evidence(patient_id, pack) -> list, assign_tier(criteria, evidence, sufficient) -> str

```mermaid
sequenceDiagram
  participant W as Worker
  participant E as Rules Engine
  participant CP as Condition Pack
  participant DB as PostgreSQL
  W->>E: evaluate_case patient and pack
  E->>CP: load signals rules thresholds copy
  E->>DB: read timeline signals and intake
  E->>E: check sufficiency threshold
  alt below threshold
    E->>DB: store tier Insufficient history and what-we-need list
  else sufficient
    E->>DB: store tier with evidence rows each linked to source record
  end
  E-->>W: evaluation stored
```

### Patient symptom intake

One-question-per-screen intake with a why-we-ask note; answers persist as the patient moves back and forth, and on submit are stored, added to the timeline tagged You told us, and made available to the engine and visit-prep.

- **Components:** web_frontend, api_backend, database
- **Modules:** app/api/intake.py, app/intake/schema.py, app/intake/store.py
- **Key functions:** get_intake_questions(pack_code: str) -> list, save_answer(session_id, question_key, answer) -> None, submit_intake(patient_id, session_id) -> int

```mermaid
sequenceDiagram
  participant P as Patient UI
  participant API as FastAPI
  participant DB as PostgreSQL
  P->>API: GET /intake/questions
  API-->>P: questions with why-we-ask copy
  P->>API: PUT /intake/answers per question
  API->>DB: upsert answer keyed by question
  P->>API: POST /intake/submit
  API->>DB: store answers and add timeline events tagged You told us
  API-->>P: intake complete
```

### Visit-prep generation and share link/QR

From records plus completed intake the backend builds a plain-language visit-prep sheet with no verdict, stores it and a QR image in S3, and returns a share link. Opening the share link loads the clinician view of that case.

- **Components:** web_frontend, api_backend, object_store, database
- **Modules:** app/api/visit_prep.py, app/visitprep/builder.py, app/visitprep/share.py, app/integrations/amazon_s3.py
- **Key functions:** build_visit_prep(patient_id: str) -> VisitPrep, create_share(patient_id: str) -> Share, render_qr(share_url: str) -> bytes, upload_artifact(key, content, content_type) -> dict

```mermaid
sequenceDiagram
  participant P as Patient UI
  participant API as FastAPI
  participant S3 as Amazon S3
  participant DB as PostgreSQL
  P->>API: GET /visit-prep
  API->>DB: read history and intake
  API-->>P: patterns and questions no score or disease
  P->>API: POST /visit-prep/share
  API->>S3: store sheet and QR image
  API->>DB: save share token
  API-->>P: share link and QR url
  Note over API,DB: opening link resolves to clinician case view
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| spa_host | React 19 SPA static hosting (S3 static website + CloudFront) | Static assets | CDN edge, single origin for the SPA | dev |
| api_service | FastAPI 0.115 app (AWS App Runner / ECS Fargate container) | Python 3.12, Uvicorn | Single small container for PoC (no load testing) | dev |
| worker_service | RQ worker (ECS Fargate container, same image as API) | Python 3.12 | Single worker for PoC; batch cohort jobs run here | dev |
| postgres_db | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | Single instance, HIPAA-eligible service for the later real-data phase | dev |
| redis_queue | Redis 7 (redis:7-alpine on ECS, or ElastiCache) | Redis 7 | Single node queue | dev |
| artifact_bucket | Amazon S3 bucket | Object storage | Managed | dev |
| anthropic_api | Anthropic (Claude) hosted API | External SaaS | Managed by provider | dev |

| Source | Target | Protocol |
|---|---|---|
| spa_host | api_service | HTTPS (Authorization: Bearer) |
| api_service | postgres_db | PostgreSQL/TLS |
| api_service | redis_queue | Redis protocol |
| api_service | artifact_bucket | HTTPS (S3 API) |
| worker_service | redis_queue | Redis protocol |
| worker_service | postgres_db | PostgreSQL/TLS |
| worker_service | artifact_bucket | HTTPS (S3 API) |
| worker_service | anthropic_api | HTTPS |

```mermaid
graph LR
  n_spa_host["spa_host<br/>React 19 SPA static hosting (S3 static website + CloudFront)"]
  n_api_service["api_service<br/>FastAPI 0.115 app (AWS App Runner / ECS Fargate container)"]
  n_worker_service["worker_service<br/>RQ worker (ECS Fargate container, same image as API)"]
  n_postgres_db["postgres_db<br/>Amazon RDS for PostgreSQL 16"]
  n_redis_queue["redis_queue<br/>Redis 7 (redis:7-alpine on ECS, or ElastiCache)"]
  n_artifact_bucket["artifact_bucket<br/>Amazon S3 bucket"]
  n_anthropic_api["anthropic_api<br/>Anthropic (Claude) hosted API"]
  n_spa_host -->|"HTTPS (Authorization: Bearer)"| n_api_service
  n_api_service -->|"PostgreSQL/TLS"| n_postgres_db
  n_api_service -->|"Redis protocol"| n_redis_queue
  n_api_service -->|"HTTPS (S3 API)"| n_artifact_bucket
  n_worker_service -->|"Redis protocol"| n_redis_queue
  n_worker_service -->|"PostgreSQL/TLS"| n_postgres_db
  n_worker_service -->|"HTTPS (S3 API)"| n_artifact_bucket
  n_worker_service -->|"HTTPS"| n_anthropic_api
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->

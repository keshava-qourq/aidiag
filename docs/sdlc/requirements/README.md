# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-001 · approved · source: requirements:technology_stack

Product owner approved an exact technology stack: FastAPI backend, AWS cloud, PostgreSQL 16 database, React 19 frontend.

Backend: FastAPI 0.115 -- keeps the explainable ASAS/SPARTAN rules engine, FHIR R4 + claims ingestion, synthetic-data generator and hosted-LLM calls in Python, with typed request/response models for evidence-linked payloads. Cloud: AWS -- PoC runs on synthetic data/no PHI today, but AWS's HIPAA-eligible services and BAA availability mean the hosting decision doesn't need to be redone when real patient-authorized data is added later; also hosts Postgres, object storage and container runtime in one place. Database: PostgreSQL 16 -- relational model (patients, encounters, claims, observations, decisions, provenance tags, evidence rows each pointing to an exact source record for the 100%-linkage metric); JSONB columns store raw FHIR R4 bundles and the precomputed ML risk field alongside structured tables. Frontend: React 19 -- single responsive web app serving both a mobile-friendly patient flow and a dense clinician view from one codebase, matching the decision not to build a native mobile app. Design must use exactly these; no substitutions.

### REQ-002 · approved · source: requirements:services

Product owner approved exactly three runtime services: Anthropic Claude for text-signal extraction, Amazon S3 for generated artifacts, and Redis as a background job queue.

AI provider: Anthropic (Claude), SaaS, env ANTHROPIC_API_KEY -- extracts signals from imaging reports/clinical notes (e.g. distinguishing real sacroiliitis wording from osteitis-condensans look-alikes) via hosted LLM rather than a self-trained model. File storage: Amazon S3, SaaS, env AWS_ACCESS_KEY_ID/AWS_SECRET_ACCESS_KEY/AWS_REGION/S3_BUCKET -- stores generated synthetic FHIR/claims bundles for seven personas plus a cohort, and shareable visit-prep sheets/QR outputs. Queue: Redis (container redis:7-alpine) -- runs cohort generation and ingestion as background batch jobs so the single-patient demo path stays under the 60-second target. Required API keys/env vars: ANTHROPIC_API_KEY, AWS_ACCESS_KEY_ID, AWS_REGION, AWS_SECRET_ACCESS_KEY, REDIS_URL, S3_BUCKET.

### REQ-003 · approved · source: requirements:scope

Defines delivery scope: a lightweight PoC covering synthetic data generation, ingestion, the explainable engine, patient and clinician web screens, and demo replay; explicitly excludes a native mobile app.

Delivery scope: lightweight, requirements version 1. In scope: synthetic-data generator for 7 personas and a cohort (FHIR + claims); synthetic persona selection to start a session; FHIR R4 and claims ingestion into a unified per-patient timeline; provenance tagging (Record / Insurance claim / You told us); patient health-story timeline view; explainable ASAS/SPARTAN rules and evidence-linking engine; risk tiers (High/Moderate/Low/Insufficient history); evidence for-and-against linked to source; conflicting-label call-outs; ASAS/SPARTAN criteria met/missing; suggested workup with reasoning; one-page clinician case summary; Insufficient-history handling (never shown as Low); ten-minute patient symptom intake with 'why we ask'; patient visit-prep sheet; shareable visit-prep link/QR code; precomputed ML risk score shown as a displayed field (not trained/run in-app); configurable axSpA condition pack; patient screens as a responsive web app only. Out of scope: native mobile (iOS/Android) patient app.

### REQ-004 · approved · source: requirements:functional:Access & sessions

Covers how a session is started, ended, and kept separate for patient vs. clinician views.

Start session with a persona: patients open an invite link or pick a synthetic persona, which starts a session and loads that persona's merged data. Sign out and session timeout: patient can sign out to end session (data then unreachable without restarting); idle sessions beyond a set lifetime expire and require re-entry. Separate patient and clinician views: patient screens never show risk score, tier, or named likely disease; clinician session sees tier/score/clinician-only content; clinician content is not reachable from a patient session.

### REQ-005 · approved · source: requirements:functional:Health story timeline

Covers merging FHIR and claims data into one provenance-tagged timeline, LLM-based signal extraction, the patient-facing timeline view, and the post-workup patient update.

Merge records and claims: FHIR R4 bundles and insurance claims are read into one dated per-patient timeline via the same pipeline (to later accept real patient-authorized data). Provenance tag on each item: every event carries exactly one tag of Record, Insurance claim, or You told us; intake answers tagged You told us. Extract signals from reports and notes: hosted LLM pulls signals (e.g. sacroiliitis wording, iliac-side sclerosis, erosions) from imaging reports/notes, each signal linked back to source text. Patient health story view: patient sees merged timeline with date + source tag per item; missing/unreachable history is clearly marked. Patient post-workup update: after a negative workup, patient sees a plain-language, non-alarming summary of what was ruled out, with no score or named disease.

### REQ-006 · approved · source: requirements:functional:Symptom intake

Covers the guided, one-question-per-screen patient symptom intake.

Guided symptom intake: ~10-minute intake, one question per screen, covering morning stiffness, night pain, NSAID response, alternating buttock pain, family history and a body map, each with a plain 'why we ask' explanation. Patient can move forward/back without losing answers; submitted answers are stored, added to the timeline tagged You told us, and made available to the engine and the visit-prep sheet.

### REQ-007 · approved · source: requirements:functional:Visit prep & sharing

Covers generating the plain-language visit-prep sheet and sharing it via link/QR code.

Generate visit-prep sheet: from records and completed intake, produces a plain-language history summary, patterns worth raising, and suggested questions -- with no risk score, tier, or named likely disease. Share by link or QR code: patient creates a shareable link and QR code for the case; opening it loads the clinician view of that case.

### REQ-008 · approved · source: requirements:functional:Clinician worklist

Covers the clinician's risk-sorted list of evaluated patients.

Risk-sorted worklist: clinicians see evaluated patients sorted by risk tier, each row showing a one-line reason and how much history is reachable; Insufficient history is its own status, never shown as Low. Selecting a row opens the patient's one-page case summary.

### REQ-009 · approved · source: requirements:functional:Case summary & decisions

Covers the clinician one-page case summary: criteria, risk tier, evidence, conflicting labels, suggested workup, the displayed ML score, and clinician decision/outcome capture.

ASAS/SPARTAN criteria met or missing, each met criterion linked to its satisfying source record(s). Assign a risk tier: exactly one of High, Moderate, Low or Insufficient history. Insufficient history handling: below the condition pack's sufficiency threshold returns Insufficient history (never Low) with a 'what we need' list of missing data. Evidence for and against: split evidence for/against axSpA, every item linked to its specific source record. Conflicting label call-outs: prior labels (e.g. fibromyalgia) that may not fit are named and flagged with reasoning. Suggested workup with reasons: e.g. HLA-B27, CRP/ESR, MRI of SI joints, rheumatology referral, each with a reason, framed as 'consider axSpA and here is why', with no treatment/ordering/scheduling/billing action. Display precomputed ML score: offline-computed score shown as a labeled clinician-only field (app never trains/runs the model); shows 'unavailable' when no score ingested, while rules-based tier/evidence still display. One-page case summary: single page shows tier, top evidence, evidence for/against, conflicting labels, criteria met/missing, and suggested workup; selecting a top evidence item opens its linked source in one step; rheumatologist gets the same page plus full timeline, labs and imaging. Capture clinician decision: agree/disagree/need-more-info with a reason, stored for later engine tuning, triggers no automated retraining. Capture post-workup outcome: clinician records outcome (e.g. HLA-B27 negative, normal CRP, MRI negative), stored and lowers the risk tier accordingly.

### REQ-010 · approved · source: requirements:functional:Demo replay

Covers the side-by-side odyssey replay demo view for a hero persona.

Side-by-side odyssey replay: for a hero persona, a demo viewer sees the real-world journey replayed against the copilot journey side by side, highlighting facts nobody connected, and showing computed lead time -- how much earlier the engine would have flagged the case versus the simulated diagnosis date.

### REQ-011 · approved · source: requirements:functional:Setup & condition pack

Covers generation of hero-persona and cohort synthetic datasets and the configurable axSpA condition pack.

Generate hero persona datasets: reproducible generator produces FHIR R4 resources and claims for the seven scripted hero personas, each matching its scripted journey (strong signals, weak/atypical, look-alike, side-door, insufficient history, fibromyalgia look-alike, flagged-then-negative). Generate a labeled cohort: cohort mode produces a larger set of synthetic patients each with a ground-truth label (axSpA or non-axSpA look-alike) so sensitivity, false-high rate and PPV can be computed. Configurable axSpA condition pack: signals, codes, rules, thresholds and copy held in a configurable pack read at evaluation time; reloading the pack changes behavior/copy without code changes; only the axSpA pack is present in this release.

### NFR-001 · approved · source: requirements:nfr:NFR-001

Privacy: the product runs entirely on synthetic data.

No real patient data or PHI is present; all identifiers are clearly synthetic.

### NFR-002 · approved · source: requirements:nfr:NFR-002

Compliance: patient-facing screens never show a verdict, to preserve a non-device clinical-decision-support posture.

No patient-facing screen ever shows a risk score, risk tier or named likely disease; it only organizes the patient's own data and offers patterns worth raising and questions to ask. Stated rationale: FDA non-device CDS posture.

### NFR-003 · approved · source: requirements:nfr:NFR-003

Security: clinician-only content cannot be reached from a patient session.

Clinician-only content such as the risk tier and score cannot be reached from a patient session.

### NFR-004 · approved · source: requirements:nfr:NFR-004

Security: sign-out and idle timeout both end a patient session.

A patient session ends on sign-out (persona data then unreachable without a new session) and also expires, requiring re-entry, after exceeding its configured idle lifetime.

### NFR-005 · approved · source: requirements:nfr:NFR-005

Performance: demo ingest-to-summary must complete under 60 seconds per patient.

For a single persona selected in the live demo, ingestion through to the case summary completes in under 60 seconds. Target: under 60 seconds per patient.

### NFR-006 · approved · source: requirements:nfr:NFR-006

Usability: patient symptom intake must be completable in under 10 minutes.

Target: under 10 minutes.

### NFR-007 · approved · source: requirements:nfr:NFR-007

Usability: the one-page clinician case summary must be reviewable in under 2 minutes.

Target: under 2 minutes per case review.

### NFR-008 · approved · source: requirements:nfr:NFR-008

Usability: patient screens must remain usable at small mobile-width browser sizes.

Patient screens render as a responsive web app that stays usable and readable at small mobile-width browser sizes.

### NFR-009 · approved · source: requirements:nfr:NFR-009

Maintainability: axSpA condition logic is configurable without code changes.

The axSpA condition logic lives in a configurable condition pack; changing a threshold or copy string and reloading the pack updates engine behavior and displayed copy without code changes.

### NFR-010 · approved · source: requirements:nfr:NFR-010

Maintainability: the synthetic-data generator must be deterministic/reproducible.

Running the generator twice with the same seed produces identical datasets, so demos and metric runs are repeatable. Target: identical datasets from the same seed.

### NFR-011 · approved · source: requirements:nfr:NFR-011

Compliance: every evidence item must link back to its source record.

Every evidence item on every case links back to the specific source record it was derived from, supporting trust and future CDS eligibility. Target: 100% of evidence items linked to a source.

### NFR-012 · approved · source: requirements:nfr:NFR-012

Availability: ingestion must degrade gracefully without a valid LLM API key.

If no valid hosted-LLM API key is configured, structured FHIR and claims still ingest, and the missing text extraction is reported rather than silently dropped.

### NFR-013 · approved · source: requirements:nfr:NFR-013

Scalability (accepted risk): load and volume testing is explicitly out of scope for this PoC.

Load and volume testing -- large record counts and throughput -- is out of scope for this proof of concept.

### NFR-014 · approved · source: requirements:nfr:NFR-014

Security (accepted risk): access is lightweight invite/link-based, not production identity management.

Access is lightweight invite/link-based for this proof of concept rather than full production identity management.

### NFR-015 · approved · source: requirements:nfr:NFR-015

Compliance (accepted risk): no production security certification is pursued in this PoC.

No production security certification (SOC 2 or HITRUST) is pursued in this proof of concept, though the design must not block it in a later phase.

### NFR-016 · approved · source: requirements:nfr:NFR-016

Maintainability (accepted risk): no automated retraining loop is built in this PoC.

Clinician decision feedback is stored for later engine tuning only; no automated retraining loop is built in this proof of concept.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-23

**Capabilities in scope:** Synthetic-data generator for 7 personas and a cohort (FHIR + claims), Synthetic persona selection to start a session, FHIR R4 and claims ingestion into a unified per-patient timeline, Provenance tagging (Record / Insurance claim / You told us), Patient 'health story' timeline view, Explainable ASAS/SPARTAN rules and evidence-linking engine, Risk tiers (High / Moderate / Low / Insufficient history), Evidence for-and-against, each linked to its source record, Conflicting-label call-outs on the case, ASAS/SPARTAN criteria met / missing, Suggested workup with reasoning, One-page clinician case summary, 'Insufficient history' handling (never shown as Low risk), Ten-minute patient symptom intake with 'why we ask', Patient visit-prep sheet (patterns to raise, questions to ask), Shareable visit-prep link / QR code, Precomputed ML risk score shown as a displayed field, Configurable axSpA condition pack (signals, rules, thresholds, copy), Patient screens as a responsive web app, no native iOS/Android app, ML risk score ingested as a field, not trained or run in the app

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The heart of this PoC is a Python-friendly job: an explainable ASAS/SPARTAN rules engine, FHIR R4 + claims ingestion, a synthetic-data generator, and calls to a hosted LLM to pull signals from imaging reports and notes. FastAPI keeps all of that in Python next to the libraries your engine and data generator will lean on, and its typed request/response models suit the structured, evidence-linked payloads the clinician screen consumes. |
| cloud | AWS | The PoC runs entirely on synthetic data with no PHI, so you don't need special health-data contracts today, but your stated goal is that the same pipeline later accepts real patient-authorized data. AWS offers the HIPAA-eligible services and BAA you'd need for that next phase, so starting here means the hosting decision doesn't have to be redone when you move past synthetic data. It also hosts the Postgres, object storage and container runtime this stack needs in one place. |
| database | PostgreSQL | Your data is relational by nature: patients, encounters, claims, observations, decisions and the provenance tag on every item, plus evidence rows that must each point back to an exact source record to hit your 100%-linkage metric. PostgreSQL enforces those links, and its JSONB columns let you store raw FHIR R4 bundles and the precomputed ML risk field alongside the structured tables, so one database covers both the raw ingest and the queryable timeline. |
| frontend | React | You're shipping one responsive web app that has to tell two very different stories well: a mobile-friendly patient flow (one-question-per-screen intake, merged timeline, visit-prep with a shareable QR) and a dense clinician view (worklist sorted by risk, one-page case summary with for/against evidence each clickable back to its source). React handles both inside a single codebase, which matches your decision to deliver patient and clinician screens as the same app rather than a native mobile build. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Synthetic Data Generation

A reproducible synthetic data generator produces FHIR R4 bundles plus insurance claims for the seven scripted hero personas (synth-hero-01..07) and a larger labeled cohort, feeding the same ingestion pipeline intended to later accept real patient-authorized data. Assumption: the PoC runs entirely on synthetic data, with no PHI, no live EHR/payer connections and no IRB. Assumption: load/volume testing (large record counts, throughput) is out of scope.

### US-001: Generate hero persona datasets

**Priority:** critical

> As a developer building the PoC, I want a generator that produces FHIR R4 bundles and claims for the seven scripted hero personas, so that every required journey has a reproducible dataset to drive the demo and the engine.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | the data generator is run | it completes | it produces a dataset for each of the seven hero personas (synth-hero-01 through synth-hero-07), each containing FHIR R4 resources (such as Patient, Encounter, Condition, Observation, MedicationRequest, Procedure, DiagnosticReport) and associated insurance claims |
| AC-002 | a persona's generated dataset | it is inspected | the record content matches the persona's scripted journey (for example strong signals, weak/atypical, look-alike, side-door, insufficient history, fibromyalgia look-alike, flagged-then-negative) |
| AC-003 | the generated data | it is reviewed for personal data | no real patient data or PHI is present and all identifiers are clearly synthetic |

### US-002: Generate a larger labeled cohort

**Priority:** high

> As a developer validating the engine, I want a larger labeled synthetic cohort of FHIR bundles and claims, so that the PoC success metrics (sensitivity, false-high rate, re-weighted PPV, lead time) can be computed.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | the generator is run in cohort mode | it completes | it produces a set of synthetic patients each carrying a ground-truth label (for example axSpA or non-axSpA look-alike) |
| AC-005 | the labeled cohort | metrics are computed against it | each patient's true label is available so sensitivity, false-high rate and PPV can be calculated |

### US-003: Reproducible generation

**Priority:** medium

> As a developer re-running the demo, I want the generator to produce the same data from the same seed, so that demos and metric runs are repeatable.

| ID | Given | When | Then |
|---|---|---|---|
| AC-006 | a fixed generation seed | the generator is run twice with that seed | both runs produce identical datasets |

## EPIC-002: Access and Persona Selection

Lightweight invite/link-based access for the PoC rather than full production identity management, with clinician and patient views kept separate. In the demo, a patient user starts a session by opening an invite link or picking a synthetic persona. Assumption: this is not production identity management (no SOC 2/HITRUST). Sign-in and session security are stated as checkable outcomes only.

### US-004: Start a patient session by selecting a persona

**Priority:** critical

> As a patient user (demo), I want to open an invite link or pick a synthetic persona, so that I can start a session anchored to that patient's data.

| ID | Given | When | Then |
|---|---|---|---|
| AC-007 | the patient entry screen | I open an invite link or select one of the synthetic personas | a session starts and the app loads that persona's merged data |
| AC-008 | an active patient session | I sign out | the session ends and the persona's data is no longer accessible without starting a new session |
| AC-009 | an active session | it has been idle beyond the configured session lifetime | the session expires and re-entry is required |

### US-005: Separate clinician and patient views

**Priority:** critical

> As a product owner, I want clinician-only content kept out of the patient view, so that the FDA non-device CDS posture is respected and the risk score stays clinician-facing.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | a patient session | any patient screen is shown | no risk score, risk tier or named likely disease is displayed anywhere on the patient side |
| AC-011 | a clinician session | the clinician opens a case | the risk tier, score and clinician-only content are available, and these are not reachable from a patient session |

## EPIC-003: Ingestion and Unified Provenance-Tagged Timeline

FHIR R4 records and insurance claims are ingested into a single per-patient timeline, with each item tagged by provenance (Record / Insurance claim / You told us). Imaging-report and clinical-note signal extraction uses a hosted LLM that requires an API key, rather than a self-trained NLP model.

### US-006: Ingest FHIR and claims into one timeline

**Priority:** critical

> As a developer, I want FHIR R4 bundles and claims merged into one chronological per-patient timeline, so that a patient's scattered history is visible in one place.

| ID | Given | When | Then |
|---|---|---|---|
| AC-012 | a persona's FHIR bundle and claims | they are ingested | all encounters, conditions, observations, medications, procedures, reports and claims appear as dated events in a single chronological timeline for that patient |
| AC-013 | the ingestion pipeline | it processes both FHIR data and claims | the same pipeline handles both sources, structured so it could later accept real patient-authorized data |

### US-007: Tag each item with its provenance

**Priority:** critical

> As a clinician or patient viewing the timeline, I want each item labeled Record, Insurance claim, or You told us, so that I can see where each piece of evidence came from and where gaps are.

| ID | Given | When | Then |
|---|---|---|---|
| AC-014 | an ingested timeline | any event is displayed | it carries exactly one provenance tag of Record, Insurance claim, or You told us |
| AC-015 | a patient intake answer | it is added to the timeline | it is tagged You told us |

### US-008: Extract signals from imaging reports and notes via hosted LLM

**Priority:** high

> As a developer, I want imaging-report and note text analyzed by a hosted LLM, so that signals such as sacroiliitis wording are extracted without training an in-house NLP model.

| ID | Given | When | Then |
|---|---|---|---|
| AC-016 | a configured hosted LLM API key (for example <your-api-key>) | a DiagnosticReport or note is ingested | the hosted LLM extracts relevant signals (such as sacroiliitis, iliac-side sclerosis, erosions) and attaches them to the timeline item with a link back to the source text |
| AC-017 | no valid LLM API key is configured | ingestion runs | structured FHIR and claims still ingest, and the missing text extraction is reported rather than silently dropped |

## EPIC-004: Patient Health Story Timeline

The patient-facing 'Your health story' screen shows the merged, provenance-tagged timeline in plain language, highlighting what is connected and what is missing. Delivered as a responsive, mobile-friendly web app; no native iOS/Android app is built. The patient side never shows a risk score or names a likely disease.

### US-009: View merged health story with provenance

**Priority:** high

> As a patient, I want to see my records and claims merged into one timeline with source tags, so that I can see my whole history without retelling it from scratch.

| ID | Given | When | Then |
|---|---|---|---|
| AC-018 | a patient session for a persona | I open 'Your health story' | I see the merged timeline with each item showing its date and provenance tag (Record / Insurance claim / You told us) |
| AC-019 | the health story view | it is rendered on a small mobile-width browser | the layout remains usable and readable as a responsive web page |
| AC-020 | the health story view | it is displayed | no risk score, risk tier or named likely disease appears anywhere on it |
| AC-021 | a persona with reachable gaps in history | the timeline is shown | missing or unreachable history is indicated so the gap is visible |

## EPIC-005: Patient Symptom Intake

A roughly ten-minute symptom intake presented one question per screen, each with a plain-language 'why we ask' explanation. Answers are added to the timeline tagged 'You told us' and feed the engine. Covers inflammatory back pain items, NSAID response, family history and a body map.

### US-010: Complete the symptom intake

**Priority:** high

> As a patient, I want a short guided symptom intake with one question per screen, so that I can add the details that records miss, such as stiffness and NSAID response.

| ID | Given | When | Then |
|---|---|---|---|
| AC-022 | a patient session | I start the symptom intake | questions are presented one per screen covering items such as morning stiffness, night pain, NSAID response, alternating buttock pain, family history and a body map |
| AC-023 | any intake question | it is shown | a 'why we ask' explanation is available for that question |
| AC-024 | I complete the intake | I submit my answers | the answers are stored and added to the timeline tagged You told us, and are available to the engine and the visit-prep sheet |
| AC-025 | an in-progress intake | I navigate between questions | I can move forward and back without losing previously entered answers |

## EPIC-006: Patient Visit-Prep Sheet and Sharing

A plain-language visit-prep sheet drawn from the same data: the patient's story, patterns worth raising, and suggested questions to ask, plus a shareable link and QR code. Per the FDA CDS posture, it never shows a risk score or names a likely disease.

### US-011: Generate a visit-prep sheet

**Priority:** high

> As a patient, I want a plain-language summary with patterns to raise and questions to ask, so that I can have a more productive conversation with my clinician.

| ID | Given | When | Then |
|---|---|---|---|
| AC-026 | a patient who has records and completed intake | I open 'Visit prep' | I see a plain-language summary of my history, patterns worth raising, and suggested questions to ask |
| AC-027 | the visit-prep sheet | it is displayed | it contains no risk score, no risk tier and no named likely disease, only patterns and questions |

### US-012: Share the visit-prep via link or QR code

**Priority:** medium

> As a patient, I want to share my case through a link or QR code, so that a clinician can open my organized case before or during the visit.

| ID | Given | When | Then |
|---|---|---|---|
| AC-028 | a generated visit-prep sheet | I choose to share | a shareable link and a QR code are produced for the case |
| AC-029 | a shared link or QR code | a clinician opens it | the clinician view of that case is loaded |

## EPIC-007: Explainable Rules and Evidence-Linking Engine

The transparent ASAS/SPARTAN rules and evidence-linking engine runs in-app: it evaluates criteria, assigns a risk tier (High / Moderate / Low / Insufficient history), lists evidence for and against each linked to its source record, calls out conflicting labels, and ingests the precomputed ML risk score as a displayed field. Assumption: the boosted-tree ML risk score is produced by an offline/external process and ingested as a field; it is not trained or run live, and no retraining loop is built.

### US-013: Evaluate ASAS/SPARTAN criteria met and missing

**Priority:** critical

> As a clinician, I want the engine to show which ASAS/SPARTAN criteria are met and which are missing, so that I can see the transparent rules basis for the case.

| ID | Given | When | Then |
|---|---|---|---|
| AC-030 | an ingested patient with intake | the engine evaluates the case | it lists each relevant ASAS/SPARTAN criterion as met or missing based on the patient's data |
| AC-031 | a criterion marked met | I inspect it | it links to the source record(s) that satisfy it |

### US-014: Assign a risk tier

**Priority:** critical

> As a clinician, I want each case assigned a tier of High, Moderate, Low or Insufficient history, so that I can prioritize and interpret the case.

| ID | Given | When | Then |
|---|---|---|---|
| AC-032 | an evaluated case | the engine completes | exactly one tier of High, Moderate, Low or Insufficient history is assigned |
| AC-033 | the strong-signals persona (hero-01) | the engine runs | the case is tiered High |
| AC-034 | the look-alike osteitis-condensans-ilii persona (hero-03) | the engine runs | the case is not tiered High and counter-evidence is listed |
| AC-035 | the fibromyalgia look-alike persona (hero-06) | the engine runs | the case is tiered Moderate at most and counter-evidence is listed |

### US-015: Never show insufficient history as Low risk

**Priority:** critical

> As a clinician, I want patients with too little reachable data shown as Insufficient history, never Low, so that no false reassurance is given.

| ID | Given | When | Then |
|---|---|---|---|
| AC-036 | the insufficient-history persona (hero-05) with only limited reachable records | the engine runs | the tier is Insufficient history and never Low |
| AC-037 | an Insufficient history case | it is displayed | a clear 'what we need' list of missing data (such as intake and older records) is shown |
| AC-038 | any case where reachable data is below the condition pack's sufficiency threshold | the engine runs | it returns Insufficient history rather than any scored tier |

### US-016: List evidence for and against, each linked to source

**Priority:** critical

> As a clinician, I want evidence for and evidence against, each linked to its source record, so that I can verify every item and trust the flag.

| ID | Given | When | Then |
|---|---|---|---|
| AC-039 | an evaluated case | the evidence is shown | it is split into evidence for and evidence against axSpA |
| AC-040 | any evidence item on any case | I inspect it | it links to the specific source record it was derived from, with 100% of evidence items linked to a source |

### US-017: Call out conflicting labels

**Priority:** high

> As a clinician, I want labels already in the record that may not fit called out, so that I can see where a prior label (such as fibromyalgia) may be misleading.

| ID | Given | When | Then |
|---|---|---|---|
| AC-041 | the weak/atypical persona (hero-02) labeled fibromyalgia and anxiety | the case summary is produced | the conflicting labels are named and the summary states why they may not fully explain the findings |
| AC-042 | a case with a prior diagnostic label contradicted by the evidence | the engine runs | that label is flagged as a conflicting label on the case |

### US-018: Suggest a workup with reasoning

**Priority:** high

> As a clinician, I want a suggested workup with the reasoning behind each item, so that I know what to order next and why, without being told to diagnose.

| ID | Given | When | Then |
|---|---|---|---|
| AC-043 | a flagged case | the summary is produced | it lists a suggested workup (such as HLA-B27, CRP/ESR, MRI of the SI joints, rheumatology referral) with a reason for each item |
| AC-044 | the suggested workup | it is displayed | it is framed as 'consider axSpA and here is why', and contains no treatment, ordering, scheduling or billing action |

### US-019: Display the precomputed ML risk score

**Priority:** medium

> As a clinician, I want the offline-computed ML risk score shown as a field, so that I have the model's view alongside the transparent rules.

| ID | Given | When | Then |
|---|---|---|---|
| AC-045 | a patient with a precomputed ML risk score ingested as a field | the clinician opens the case | the score is displayed as a labeled field on the clinician side only |
| AC-046 | the PoC application | a case is evaluated | no model training or live scoring is performed in the app; the score is only read from the ingested field |
| AC-047 | a patient with no ingested ML score | the case is shown | the rules-based tier and evidence still display and the score field indicates it is unavailable |

## EPIC-008: Clinician Worklist

A clinician web worklist of patients sorted by risk, each row showing a one-line reason and how much history is reachable.

### US-020: View a risk-sorted worklist

**Priority:** high

> As a clinician, I want a worklist of patients sorted by risk, so that I can see the highest-concern cases first.

| ID | Given | When | Then |
|---|---|---|---|
| AC-048 | a set of evaluated patients | the clinician opens the worklist | patients are listed sorted by risk tier, each row showing a one-line reason and an indication of how much history is reachable |
| AC-049 | an Insufficient history patient in the worklist | the list is shown | that patient is shown with the Insufficient history status and never as Low |
| AC-050 | a worklist row | the clinician selects it | the one-page case summary for that patient opens |

## EPIC-009: Clinician Case Summary and Decision Capture

A one-page clinician case summary with risk tier, top evidence each linked to its source, evidence for and against, conflicting labels, ASAS/SPARTAN criteria met/missing, and a suggested workup with reasoning. Includes decision capture (agree / disagree / need more info) stored for later engine tuning. The rheumatologist gets the same packet plus the full timeline, labs and imaging. Assumption: captured feedback is stored for later tuning but no automated retraining loop is built.

### US-021: Read a one-page case summary

**Priority:** critical

> As a PCP, I want a one-page summary with tier, top evidence, criteria and suggested workup, so that I can decide to refer or test within a short visit.

| ID | Given | When | Then |
|---|---|---|---|
| AC-051 | an evaluated patient | the clinician opens the case summary | a single page shows the risk tier, the top evidence items, evidence for and against, conflicting labels, ASAS/SPARTAN criteria met/missing, and the suggested workup |
| AC-052 | any top evidence item on the summary | the clinician selects it | it opens the linked source record in the timeline in one step |

### US-022: Capture a clinician decision

**Priority:** high

> As a clinician, I want to record agree, disagree or need more info with a reason, so that my feedback is stored to tune the engine later.

| ID | Given | When | Then |
|---|---|---|---|
| AC-053 | an open case summary | the clinician records agree, disagree or need more info with a reason | the decision and reason are stored against that case |
| AC-054 | a stored decision | the PoC runs | the feedback is retained for later engine tuning and no automated retraining is triggered |

### US-023: Give the rheumatologist the full packet

**Priority:** medium

> As a rheumatologist, I want the same summary plus the full timeline, labs and imaging, so that the first visit starts from the evidence, not from zero.

| ID | Given | When | Then |
|---|---|---|---|
| AC-055 | a referred case | the rheumatologist opens it | they see the same one-page summary plus the full timeline, lab values and imaging reports in one view |

## EPIC-010: Post-Workup Outcome and Patient Update

After a workup, the clinician captures the outcome; when a flagged case is ruled out, the tier is lowered and the patient sees a clear, non-alarming update of what was ruled out. Covers the flagged-then-negative journey.

### US-024: Capture a post-workup outcome

**Priority:** high

> As a clinician, I want to record the workup outcome on a flagged case, so that the case reflects what was confirmed or ruled out.

| ID | Given | When | Then |
|---|---|---|---|
| AC-056 | a flagged case (for example the flagged-then-negative journey) | the clinician records a negative workup outcome (such as HLA-B27 negative, normal CRP, MRI negative) | the outcome is stored and the risk tier is lowered accordingly |

### US-025: Show the patient a non-alarming update

**Priority:** medium

> As a patient, I want a clear, non-alarming update after my workup, so that I understand plainly what was ruled out.

| ID | Given | When | Then |
|---|---|---|---|
| AC-057 | a case with a recorded negative workup outcome | the patient opens their update | they see a plain-language, non-alarming summary of what was ruled out, with no risk score and no named likely disease |

## EPIC-011: Demo Odyssey Replay

A demo-viewer screen showing a side-by-side 'what happened vs. with the copilot' odyssey replay, with a computed lead time, so an evaluator can see the diagnostic journey shortened. The demo ingest-to-summary target is under 60 seconds per patient.

### US-026: Watch the side-by-side odyssey replay

**Priority:** high

> As a demo viewer, I want a side-by-side replay of what happened versus with the copilot, so that I can see the odyssey shortened convincingly.

| ID | Given | When | Then |
|---|---|---|---|
| AC-058 | a hero persona (for example Marcus, hero-01) | the demo viewer opens the odyssey replay | a side-by-side view shows the real-world journey against the copilot journey, highlighting the facts nobody connected |
| AC-059 | the replay for a persona | it is shown | the computed lead time (how much earlier the engine would have flagged versus the simulated diagnosis date) is displayed |
| AC-060 | a persona selected for the live demo | ingestion through to the case summary is run for that single patient | it completes in under 60 seconds |

## EPIC-012: Configurable axSpA Condition Pack

The axSpA condition logic (signals, codes, rules, thresholds, copy) is implemented as a configurable condition pack so a future condition would be a configuration/authoring job. Assumption: only the axSpA pack is authored in this PoC; the framework is configurable but no second condition ships.

### US-027: Author axSpA logic as a condition pack

**Priority:** high

> As a developer, I want the signals, codes, rules, thresholds and copy held in a configurable condition pack, so that a future condition is a configuration job rather than a rebuild.

| ID | Given | When | Then |
|---|---|---|---|
| AC-061 | the running PoC | the engine evaluates a case | it reads the axSpA signals, rules, thresholds and copy from a condition pack configuration rather than from hard-coded logic |
| AC-062 | a change to a threshold or copy string in the condition pack | the pack is reloaded | the engine's behavior and displayed copy reflect the change without code changes |
| AC-063 | this PoC release | the available condition packs are listed | only the axSpA pack is present |
<!-- sdlc:auto:end epics -->

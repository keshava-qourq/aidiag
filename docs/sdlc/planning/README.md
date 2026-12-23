# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

A reproducible synthetic data generator produces FHIR R4 bundles plus insurance claims for seven scripted hero personas and a larger labeled cohort, feeding the same ingestion pipeline intended to later accept real patient-authorized data.

Assumptions: PoC runs entirely on synthetic data, with no PHI, no live EHR/payer connections and no IRB; load/volume testing (large record counts, throughput) is out of scope.

**Related:** US-001, US-002, US-003

### EPIC-002 · approved · source: planning:EPIC-002

Lightweight invite/link-based access for the PoC rather than full production identity management, with clinician and patient views kept strictly separate.

In the demo, a patient user starts a session by opening an invite link or picking a synthetic persona. Assumption: not production identity management (no SOC 2/HITRUST); sign-in and session security are stated as checkable outcomes only.

**Related:** US-004, US-005

### EPIC-003 · approved · source: planning:EPIC-003

FHIR R4 records and insurance claims are ingested into a single per-patient timeline, with each item tagged by provenance.

Imaging-report and clinical-note signal extraction uses a hosted LLM that requires an API key, rather than a self-trained NLP model.

**Related:** US-006, US-007, US-008

### EPIC-004 · approved · source: planning:EPIC-004

The patient-facing 'Your health story' screen shows the merged, provenance-tagged timeline in plain language, highlighting what is connected and what is missing.

Delivered as a responsive, mobile-friendly web app; no native iOS/Android app is built. The patient side never shows a risk score or names a likely disease.

**Related:** US-009

### EPIC-005 · approved · source: planning:EPIC-005

A roughly ten-minute symptom intake presented one question per screen, each with a plain-language 'why we ask' explanation.

Answers are added to the timeline tagged 'You told us' and feed the engine. Covers inflammatory back pain items, NSAID response, family history and a body map.

**Related:** US-010

### EPIC-006 · approved · source: planning:EPIC-006

A plain-language visit-prep sheet drawn from the same data -- the patient's story, patterns worth raising, and suggested questions to ask -- plus a shareable link and QR code.

Per the FDA CDS posture, it never shows a risk score or names a likely disease.

**Related:** US-011, US-012

### EPIC-007 · approved · source: planning:EPIC-007

The transparent ASAS/SPARTAN rules and evidence-linking engine runs in-app: it evaluates criteria, assigns a risk tier, lists evidence for and against linked to source, calls out conflicting labels, and ingests the precomputed ML risk score as a displayed field.

Assumption: the boosted-tree ML risk score is produced by an offline/external process and ingested as a field; it is not trained or run live, and no retraining loop is built.

**Related:** US-013, US-014, US-015, US-016, US-017, US-018, US-019

### EPIC-008 · approved · source: planning:EPIC-008

A clinician web worklist of patients sorted by risk, each row showing a one-line reason and how much history is reachable.

**Related:** US-020

### EPIC-009 · approved · source: planning:EPIC-009

A one-page clinician case summary with risk tier, top evidence each linked to its source, evidence for and against, conflicting labels, ASAS/SPARTAN criteria met/missing, and a suggested workup with reasoning, plus decision capture.

Decision capture (agree / disagree / need more info) is stored for later engine tuning. The rheumatologist gets the same packet plus the full timeline, labs and imaging. Assumption: captured feedback is stored for later tuning but no automated retraining loop is built.

**Related:** US-021, US-022, US-023

### EPIC-010 · approved · source: planning:EPIC-010

After a workup, the clinician captures the outcome; when a flagged case is ruled out, the tier is lowered and the patient sees a clear, non-alarming update of what was ruled out.

Covers the flagged-then-negative journey.

**Related:** US-024, US-025

### EPIC-011 · approved · source: planning:EPIC-011

A demo-viewer screen showing a side-by-side 'what happened vs. with the copilot' odyssey replay, with a computed lead time, so an evaluator can see the diagnostic journey shortened.

The demo ingest-to-summary target is under 60 seconds per patient.

**Related:** US-026

### EPIC-012 · approved · source: planning:EPIC-012

The axSpA condition logic (signals, codes, rules, thresholds, copy) is implemented as a configurable condition pack so a future condition would be a configuration/authoring job.

Assumption: only the axSpA pack is authored in this PoC; the framework is configurable but no second condition ships.

**Related:** US-027
<!-- sdlc:auto:end narrative -->

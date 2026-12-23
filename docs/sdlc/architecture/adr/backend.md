<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-23

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django REST Framework
- Flask

## Decision Outcome

Chosen option: FastAPI 0.115, because The rules engine, synthetic FHIR/claims generator and hosted-LLM calls are Python work that sits next to the engine and data libraries; FastAPI 0.115 typed models fit the structured, evidence-linked payloads the clinician screen consumes.

## Consequences

Background generation and ingestion must run off-request on the RQ worker to keep the demo ingest-to-summary under 60 seconds; the API stays thin and orchestrates jobs.
<!-- sdlc:auto:end adr -->
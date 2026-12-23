<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-23

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- MongoDB

## Decision Outcome

Chosen option: PostgreSQL 16, because The domain is relational — patients, encounters, claims, observations, evaluations and evidence rows whose foreign keys enforce the 100% source-linkage metric — while JSONB columns hold raw FHIR R4 bundles and the precomputed ML risk field in the same store.

## Consequences

Full-text matching on report text is handled by the LLM extraction into structured signals plus Postgres queries; no separate search engine is introduced for this PoC.
<!-- sdlc:auto:end adr -->
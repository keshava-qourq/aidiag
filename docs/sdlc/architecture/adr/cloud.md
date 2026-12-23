<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-23

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Google Cloud Platform
- Microsoft Azure

## Decision Outcome

Chosen option: AWS, because AWS hosts the Postgres (RDS), object storage (S3) and container runtime this stack needs in one place, and offers HIPAA-eligible services plus a BAA for the later real-patient-data phase so the hosting decision is not redone.

## Consequences

This PoC uses synthetic data only, so HIPAA controls are enabled as good hygiene (encryption at rest/in transit) but no BAA is executed yet.
<!-- sdlc:auto:end adr -->
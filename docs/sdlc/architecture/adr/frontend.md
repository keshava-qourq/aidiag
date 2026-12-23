<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-23

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Svelte

## Decision Outcome

Chosen option: React 19, because One React 19 codebase delivers both the mobile-friendly patient flow and the dense clinician view as a responsive web app (no native build), reading the API base URL from VITE_API_BASE_URL and sending an Authorization: Bearer token on every call.

## Consequences

A single app must strictly gate clinician-only content; this is enforced on the server (role-scoped responses) rather than relying on client routing, so no verdict ever reaches a patient token.
<!-- sdlc:auto:end adr -->
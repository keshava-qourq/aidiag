# API Reference

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start endpoints -->
| Method | Path | Handler | Source | Summary |
|---|---|---|---|---|
| POST | /auth/login | login | `backend/app/auth.py:130` | — |
| GET | /auth/me | me | `backend/app/auth.py:138` | — |
| GET | /health | health | `backend/app/main.py:88` | Liveness probe, and the only route here that is not a stub. |
<!-- sdlc:auto:end endpoints -->

<!-- sdlc:auto:start drift -->
**Designed but missing:**

- GET /cases/{patient_id}/full-packet
- GET /cases/{patient_id}/odyssey-replay
- GET /cases/{patient_id}/summary
- GET /condition-packs
- GET /intake/questions
- GET /jobs/{job_id}
- GET /patient/update
- GET /patients/{patient_id}/timeline
- GET /personas
- GET /visit-prep
- GET /worklist
- POST /admin/generate
- POST /cases/{patient_id}/decision
- POST /cases/{patient_id}/outcome
- POST /intake/submit
- POST /patients/{patient_id}/ingest
- POST /sessions
- POST /sessions/signout
- POST /visit-prep/share
- PUT /intake/answers/{question_key}

**Code only:**

- GET /auth/me
- POST /auth/login
<!-- sdlc:auto:end drift -->

<!-- sdlc:auto:start source -->
Generated from commit `9d09ed7`
<!-- sdlc:auto:end source -->

# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `9d09ed7` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
AIdiag is a Quorq AI SDLC platform generated proof-of-concept for an 'axSpA Diagnostic Odyssey Copilot'. It is a two-part repository: an approved React 19 SPA (frontend/) that runs entirely on seeded sample data and has not yet been wired to a real backend, and a FastAPI 0.115 service (backend/) that was generated before any backend architecture was approved, so today it only exposes a health check and a minimal auth scaffold (login/me) plus per-route stubs returning typed placeholders. The backend uses SQLAlchemy models with Alembic migrations, defaults to a local SQLite file for zero-setup development, and expects PostgreSQL in CI/tests and production. Docker Compose provides local Postgres and Redis services for when the full architecture is implemented.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (current LTS) and npm, for the Vite 6 / React 19 frontend
- Python 3.12, for the FastAPI backend
- pip, for installing backend/requirements.txt
- Docker and Docker Compose (optional), to run the PostgreSQL 16 and Redis 7 services in docker-compose.yml
- PostgreSQL, required to run the backend's own pytest suite (per TESTING.md)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository.
2. Copy .env.example to .env and fill in any required values.
3. (Optional) From the repo root, run 'docker compose up -d' to start local PostgreSQL and Redis containers.
4. cd backend && pip install -r requirements.txt
5. cd frontend && npm install
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| backend dev server | `cd backend && uvicorn app.main:app --reload` | Runs the FastAPI service locally; applies Alembic migrations and seeds initial users on startup (app/main.py, app/seed.py). |
| frontend dev server | `cd frontend && npm run dev` | Starts the Vite dev server for the React SPA. |
| frontend build | `cd frontend && npm run build` | Bundles the app with Vite; does not typecheck. |
| frontend preview | `cd frontend && npm run preview` | Serves the production build locally. |
| local services | `docker compose up` | Starts PostgreSQL 16 and Redis 7 containers defined in docker-compose.yml. |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `backend/` | FastAPI service: app code, Alembic migrations, tests, and scripts. |
| `backend/app` | Application package: main.py entrypoint, database.py, models.py, schemas.py, auth.py, routers/, services.py, seed.py. |
| `backend/alembic` | Alembic migration environment and versioned migration scripts. |
| `backend/tests` | Unit and integration tests (pytest), plus fakes and shared fixtures. |
| `backend/scripts` | Utility scripts: OpenAPI export and a smoke test. |
| `frontend/` | React 19 + Vite single-page app, the approved and reviewed UI running on seeded sample data. |
| `frontend/src` | Application source: blocks/ (reusable UI blocks), api/ (generated OpenAPI client and schema), lib/ (api/navigate/ui/icon helpers), main.tsx entrypoint. |
| `frontend/e2e` | Playwright end-to-end specs and support helpers. |
| `.devcontainer/` | Dev container configuration for a consistent local environment. |
| `.quorq/` | Quorq platform metadata (handoff.json) for this generated project. |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend Pydantic models all extend ApiModel so JSON request/response bodies use camelCase field names (app/api_model.py).
- One FastAPI router per architecture component that owns endpoints, registered in app/main.py (app/routers/__init__.py).
- Unimplemented routes return a typed StubResponse placeholder rather than failing, so the service stays startable and its OpenAPI spec complete.
- One SQLAlchemy model class per entity in the approved data model (app/models.py).
- Database schema changes go through Alembic migrations only; the app never uses create_all, and runs 'alembic upgrade head' on startup (app/main.py).
- Backend session handling is request-scoped via the get_db dependency, opened per request and always closed.
- Frontend never calls fetch directly; all API calls go through the generated client in src/api/client.ts, regenerated via 'npm run gen:api' from the backend's OpenAPI document.
- Frontend session token is stored in localStorage and sent as a bearer token ahead of a shared project bearer (frontend/src/lib/api.ts).
- Backend linting/formatting uses ruff (ruff.toml); frontend uses ESLint and Prettier.
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| backend tests | `cd backend && pytest` | Runs unit and integration tests; requires PostgreSQL per TESTING.md. Writes a JUnit report to reports/junit/pytest.xml. |
| backend lint | `cd backend && ruff check .` | Lints the backend code with ruff. |
| backend format check | `cd backend && ruff format .` | Formats backend code with ruff. |
| frontend unit tests | `cd frontend && npm test` | Runs Vitest component tests beside the components they cover; writes JUnit output to reports/junit/vitest.xml and coverage to ./coverage. |
| frontend e2e tests | `cd frontend && npm run test:e2e` | Runs Playwright acceptance tests from e2e/; boots the backend (SQLite) and a built/served frontend locally unless E2E_BASE_URL is set. |
| e2e browser install | `cd frontend && npm run test:e2e:install` | Installs the Chromium browser Playwright needs, before the first e2e run. |
| frontend lint | `cd frontend && npm run lint` | Runs ESLint over the whole app; this is the gate the platform runs during development. |
| frontend typecheck | `cd frontend && npm run typecheck` | Runs tsc --noEmit; not run automatically by build, but worth fixing. |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Backend pytest fails or hangs against the default SQLite database. | Point DATABASE_URL at a running PostgreSQL instance (e.g. via 'docker compose up -d db') as described in TESTING.md before running pytest. |
| Frontend calls to the backend are blocked by CORS. | Set ALLOWED_ORIGINS (comma-separated) in the backend environment to include the frontend's origin; otherwise only http://localhost:5173 and http://127.0.0.1:5173 are allowed by default. |
| Backend fails at startup with 'alembic.ini is missing beside app/'. | Ensure alembic.ini and the alembic/ directory are present next to backend/app (they are copied into the Docker image by backend/Dockerfile); don't remove them when running locally. |
| 'npm run build' succeeds but the app has type errors. | Run 'npm run typecheck' (tsc --noEmit) separately; build does not typecheck by design. |
| Playwright e2e tests fail to start the backend. | Ensure a Python virtualenv with backend dependencies exists at backend/.venv, since playwright.config.ts invokes '.venv/bin/python -m uvicorn' directly. |
<!-- sdlc:auto:end troubleshooting -->

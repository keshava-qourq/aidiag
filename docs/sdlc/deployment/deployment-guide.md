# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| spa_host | React 19 SPA static hosting (S3 static website + CloudFront) | Static assets | CDN edge, single origin for the SPA | dev |
| api_service | FastAPI 0.115 app (AWS App Runner / ECS Fargate container) | Python 3.12, Uvicorn | Single small container for PoC (no load testing) | dev |
| worker_service | RQ worker (ECS Fargate container, same image as API) | Python 3.12 | Single worker for PoC; batch cohort jobs run here | dev |
| postgres_db | Amazon RDS for PostgreSQL 16 | PostgreSQL 16 | Single instance, HIPAA-eligible service for the later real-data phase | dev |
| redis_queue | Redis 7 (redis:7-alpine on ECS, or ElastiCache) | Redis 7 | Single node queue | dev |
| artifact_bucket | Amazon S3 bucket | Object storage | Managed | dev |
| anthropic_api | Anthropic (Claude) hosted API | External SaaS | Managed by provider | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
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
<!-- sdlc:auto:end topology -->

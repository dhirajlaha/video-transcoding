# Video Transcoding Platform

> Upload a video and get back streaming renditions (in progress). Built to practise production-style backend architecture: presigned uploads, a message queue, workers and clean boundaries.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO_(S3)-C72E49?style=flat-square&logo=minio&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Status](https://img.shields.io/badge/status-work_in_progress-orange?style=flat-square)

## Architecture

```mermaid
flowchart LR
    B[Browser<br/>React + Vite] -- 1. request upload --> API[FastAPI]
    API -- 2. presigned URL --> B
    B -- 3. PUT file directly --> S3[(MinIO / S3)]
    API -- domain event --> DB[(Postgres<br/>outbox)]
    DB -- 4. publish --> MQ[[RabbitMQ]]
    MQ -- 5. job --> WK[Worker]
    WK -- 6. FFmpeg transcode --> S3
```

- **Presigned uploads:** the browser uploads straight to object storage, so large files never pass through the API.
- **Domain events + transactional outbox:** creating an upload records a `VideoUploadCreated` event, and events are written to an outbox table in the same transaction as the data, so a relay can publish them to the queue without losing or inventing messages.
- **Queue-driven workers:** transcoding runs in separate worker processes consuming RabbitMQ, so the API stays fast and workers scale independently.
- **Hexagonal backend:** `domain` (entities, events) → `application` (use cases, ports) → `infrastructure` (Postgres, RabbitMQ, MinIO adapters). The core has no framework imports.
- **Typed API contract:** frontend types are generated from FastAPI's OpenAPI schema.

## Tech stack

| Area | Tools |
| --- | --- |
| Backend | FastAPI, Pydantic v2, SQLAlchemy, Alembic |
| Async work | RabbitMQ, Python worker, FFmpeg |
| Storage | PostgreSQL, MinIO (S3-compatible) |
| Frontend | Bun, React 19, Vite, TypeScript, Tailwind CSS, TanStack Query, React Hook Form, Zod |
| Quality | uv, Ruff, Mypy, pytest + coverage, ESLint, Prettier, pre-commit |
| Delivery | Docker Compose, GitHub Actions CI (lint, type-check, test, build) |

## Project structure

```text
apps/
  api/        FastAPI entrypoint
  worker/     queue worker entrypoint
  web/        React + Vite frontend
backend/
  domain/          entities and domain events
  application/     use cases and ports
  infrastructure/  database, outbox, queue, storage adapters
  config/          settings
docker/       compose.yaml and Dockerfiles
migrations/   Alembic
tests/
```

## Run it locally

```bash
cp .env.example .env

# Infrastructure: Postgres, RabbitMQ, MinIO, API and worker
make infra-up             # docker compose -f docker/compose.yaml up --build

# Or run the pieces natively
uv sync
make api                  # FastAPI on :8000
make worker               # queue consumer
bun install && make web   # Vite dev server (kept outside Docker for speed)

# Checks
make check                # lint, type-check and tests, backend + frontend
bun run generate:api      # regenerate frontend types from /openapi.json
```

## Roadmap

- [x] Monorepo, CI, Docker Compose infrastructure
- [x] Hexagonal backend skeleton with domain events
- [x] Presigned upload endpoint
- [x] RabbitMQ worker entrypoint
- [ ] FFmpeg transcoding into HLS renditions (360p / 720p / 1080p)
- [ ] Outbox relay publishing events to RabbitMQ
- [ ] Job status tracking and progress in the UI
- [ ] HLS playback in the browser

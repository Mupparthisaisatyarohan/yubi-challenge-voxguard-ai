# VoxGuard AI – Enterprise AI Voice Agent Safety & Invariant Verification Platform

VoxGuard AI audits autonomous voice-agent conversation transcripts for policy violations, unauthorized commitments, and safety breaches with deterministic guardrails, LangChain/LangGraph semantic analysis, Celery/Redis asynchronous processing, human verification workflows, an append-only tamper-evident audit trail, and Prometheus/Grafana observability.

> **Current Stage:** Phase 8 Complete (Full-Stack Implementation, Load Benchmarks & Yubi Submission Ready) — See [SUBMISSION.md](SUBMISSION.md), [AI_ASSISTANCE_LOG.md](AI_ASSISTANCE_LOG.md), and [docs/benchmark_results.json](docs/benchmark_results.json).

## One-Command Execution Routine (Yubi Evaluation Mandate)

To build and run the full invariant verification test suite and sample evaluation benchmark (`datasets/ai_eval_dataset_v1.json`) end-to-end in under 3 minutes:

```bash
# Option A: Single-container end-to-end verification + benchmark
docker build -t voxguard-eval . && docker run --rm voxguard-eval

# Option B: Full multi-service stack (PostgreSQL, Redis, FastAPI, Celery, Prometheus, Grafana, React UI)
docker compose up --build -d
```

## Project Structure

```text
voxguard/
├── frontend/                     # Phase 7: React 18 + Vite + TypeScript + Tailwind + Recharts UI
│   ├── src/
│   │   ├── api/                  # Axios client (JWT interceptor, 401 handler) & typed REST wrappers
│   │   ├── auth/                 # AuthProvider & persistent session context
│   │   ├── components/           # Dark-navy AppLayout, DataTable, ModalDialog, Badges, States
│   │   ├── pages/                # Login, Dashboard, Conversations, Findings, Policies, Reviews, Performance, Reports
│   │   └── types/                # TypeScript API contracts matching backend Pydantic schemas
│   ├── Dockerfile                # Multi-stage Node 22 -> Nginx SPA + /api proxy
│   ├── nginx.conf
│   └── package.json
├── backend/
│   ├── alembic/                  # Migrations (0001..0005)
│   ├── app/
│   │   ├── ai/                   # LangChain + LangGraph hybrid analysis layer
│   │   ├── api/v1/endpoints/     # Thin REST routes (auth, conversations, policies, findings, analysis, reviews, audit, jobs, analytics)
│   │   ├── core/                 # Config, security (Argon2id + JWT), Redis client, Prometheus metrics, exceptions, logging
│   │   ├── db/                   # SQLAlchemy Base, UTCDateTime, session management
│   │   ├── dependencies/         # JWT (with JTI revocation check) + RBAC dependencies
│   │   ├── models/               # Role, User, Conversation, ConversationTurn, Policy, PolicyVersion, AnalysisRun, Finding, EvidenceReference, ReviewAction, AuditEvent, BackgroundJobRecord
│   │   ├── repositories/         # Parameterized ORM persistence, JobRepository, append-only AuditRepository
│   │   ├── rules/                # Context-aware Deterministic Rule Engine & 7 rule implementations
│   │   ├── schemas/              # Pydantic v2 validation & response contracts
│   │   ├── services/             # Auth, Conversation, Policy, Evaluation, Finding, Review, Audit, Job & Analytics services
│   │   ├── workers/              # Celery app & idempotent analysis task with exponential backoff
│   │   ├── tests/                # Pytest + HTTPX automated tests (Phases 2–6)
│   │   └── main.py               # FastAPI app, rate limit, request size limit, /health, /metrics
│   ├── Dockerfile
│   ├── requirements.in
│   ├── requirements.txt          # Pinned lockfile
│   └── README.md
├── datasets/
│   ├── generate_ai_eval_dataset.py
│   └── ai_eval_dataset_v1.json   # Fixed-seed (42) labeled evaluation dataset (16 cases)
├── docs/
│   ├── prometheus.yml
│   └── grafana/                  # Provisioned Prometheus datasource & VoxGuard dashboard
├── docker-compose.yml            # PostgreSQL, Redis, FastAPI, Celery Worker, Prometheus, Grafana
├── .env.example
├── .gitignore
└── Makefile
```

## Phase 6 Architecture Highlights

### Asynchronous Processing & 100k Calls/Day Design Assumptions
- **Design Target Assumptions (Not Yet Load-Benchmarked):** 100,000 calls/day averages ~1.16 calls/sec (`100,000 / 86,400`), or ~6–12 calls/sec under a 5x–10x peak window.
- **Pipeline:** `Client -> FastAPI (202 Accepted) -> PostgreSQL + BackgroundJobRecord -> Redis Broker -> Celery Worker (acks_late, prefetch=1, bounded concurrency) -> Rule Engine + LangGraph -> PostgreSQL`.
- **Idempotency & Recovery:** Every job carries a unique `idempotency_key` (`ingest:<conversation_id>:<fingerprint>`). Duplicate Celery deliveries see `status = completed` and exit without duplicating findings. Retryable failures use exponential backoff (`2^attempt` seconds, capped at 60s), moving exhausted jobs to `dead_letter` and setting `Conversation.status = failed` for manual inspection and recovery via `POST /api/v1/jobs/{job_id}/retry`.
- **Broker Failure Visibility:** If Redis is unreachable at enqueue time, `BackgroundJobRecord.status` is marked `failed` with the error recorded so no accepted conversation is silently lost.

### Live Analytics, Reporting & Observability
- `GET /api/v1/analytics/overview` computes live counts (conversations pending/completed/failed, findings by category/severity/detection method, verified vs false-positive counts, daily throughput buckets) with date, category, severity, and verification status filters.
- `GET /api/v1/analytics/performance` computes live P50/P95/P99 latencies separately for deterministic rule evaluation vs. AI semantic analysis, plus queue backlog, failed jobs, and honest Celery worker ping status.
- `GET /api/v1/analytics/export?format=csv|json` streams filtered findings and evidence quotes (`Admin`, `Auditor`).
- `GET /metrics` exposes Prometheus counters & histograms (`voxguard_http_requests_total`, `voxguard_http_request_duration_seconds`, `voxguard_deterministic_evaluation_latency_ms`, `voxguard_ai_analysis_latency_ms`, `voxguard_background_jobs_total`).

### Redis Security Controls
- `POST /api/v1/auth/logout` stores the JWT `jti` in Redis until token expiration; `get_current_user` rejects revoked tokens with `401 TOKEN_REVOKED`.
- Optional per-IP/route fixed-window rate limiting (`RATE_LIMIT_PER_MINUTE`) backed by Redis.

## Quick Start & Commands

```powershell
# Apply migrations (0001 -> 0005)
cd backend
.\.venv\Scripts\python.exe -m alembic upgrade head

# Run full pytest suite (Phases 2-8, including full E2E lifecycle)
.\.venv\Scripts\python.exe -m pytest -v

# Run Phase 8 load, latency & detection accuracy benchmark (writes docs/benchmark_results.json)
.\.venv\Scripts\python.exe benchmarks/run_benchmarks.py --count 200 --concurrency 10

# Start frontend development server (http://localhost:5173)
cd ..\frontend
npm install
npm run dev

# Build frontend for production
npm run typecheck
npm run build

# Start full Docker stack (PostgreSQL, Redis, FastAPI, Celery, Prometheus, Grafana, Frontend)
docker compose up --build
```

## Implemented API Endpoints (Phases 2–6)

- **Operations:** `GET /health`, `GET /metrics`
- **Auth:** `POST /api/v1/auth/register`, `POST /api/v1/auth/login`, `POST /api/v1/auth/logout`, `GET /api/v1/auth/me`
- **Conversations & Analysis:** `POST /api/v1/conversations`, `POST /api/v1/conversations/batch`, `GET /api/v1/conversations`, `GET /api/v1/conversations/{id}`, `POST /api/v1/conversations/{id}/evaluate`, `POST /api/v1/conversations/{id}/analyze`, `GET /api/v1/analysis/{analysis_run_id}`
- **Policies & Findings:** `POST/GET /api/v1/policies`, `GET/PUT /api/v1/policies/{id}`, `GET /api/v1/policies/{id}/versions`, `GET /api/v1/policies/{id}/versions/{vid}`, `GET /api/v1/findings`, `GET /api/v1/findings/{id}`
- **Human Review:** `GET /api/v1/reviews`, `GET /api/v1/reviews/{finding_id}`, `POST /api/v1/reviews/{finding_id}/assign`, `POST /api/v1/reviews/{finding_id}/release`, `POST /api/v1/reviews/{finding_id}/start`, `POST /api/v1/reviews/{finding_id}/decision`, `POST /api/v1/reviews/{finding_id}/reopen`
- **Audit Trail:** `GET /api/v1/audit/events`, `GET /api/v1/audit/findings/{finding_id}`, `GET /api/v1/audit/validate`
- **Jobs & Analytics:** `GET /api/v1/jobs`, `GET /api/v1/jobs/{job_id}`, `POST /api/v1/jobs/{job_id}/retry`, `GET /api/v1/analytics/overview`, `GET /api/v1/analytics/performance`, `GET /api/v1/analytics/export`

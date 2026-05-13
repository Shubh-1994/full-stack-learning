# full-stack-learning — Mini E-commerce on GCP

A **learn-by-building** project. We grow a tiny e-commerce app from a local
FastAPI + React + Postgres MVP into a multi-service GCP deployment, **one
concept at a time**. Code is written only after the idea is understood.

See `Roadmap.md` for the full 14-phase plan.

## Stack (locked)

| Layer            | Choice                                                    |
| ---------------- | --------------------------------------------------------- |
| Frontend         | React 18 + Vite + TypeScript + Tailwind + TanStack Query  |
| Backend          | FastAPI + SQLAlchemy 2.0 + Alembic + Pydantic v2          |
| Database         | PostgreSQL 16 (Cloud SQL in prod)                         |
| Cache (later)    | Redis 7 (Memorystore in prod)                             |
| Queue (later)    | Cloud Tasks                                               |
| Compute (prod)   | Cloud Run, then GKE Autopilot (stretch)                   |
| CI/CD            | GitHub Actions + Workload Identity Federation             |
| IaC              | Terraform                                                 |
| Observability    | Cloud Logging + Monitoring + Trace                        |

## Folder layout

```
full-stack-learning/
├── backend/         FastAPI service          (Phase 1+)
├── frontend/        React + Vite SPA         (Phase 2+)
├── infra/           GCP runbooks + Terraform (Phase 6+)
├── docs/            One markdown per phase
├── .github/workflows/   CI/CD                (Phase 7+)
├── Roadmap.md       Full 14-phase plan
└── README.md        You are here
```

## Progress

Each phase has two files under `docs/phase-N/`:
- **`phaseN.md`** — technical record (assistant maintains).
- **`notes.md`** — personal learning notes (you maintain).

| Phase | Status | Technical record | My notes |
| ----- | ------ | ---------------- | -------- |
| 0  — Tooling + repo skeleton                | done    | [phase0.md](docs/phase-0/phase0.md)   | [notes.md](docs/phase-0/notes.md)   |
| 1  — Backend MVP (FastAPI + Postgres)       | pending | `docs/phase-1/phase1.md`              | `docs/phase-1/notes.md`             |
| 2  — Frontend MVP (React + Vite)            | pending | `docs/phase-2/phase2.md`              | `docs/phase-2/notes.md`             |
| 3  — JWT auth                               | pending | `docs/phase-3/phase3.md`              | `docs/phase-3/notes.md`             |
| 4  — Cart + Orders domain                   | pending | `docs/phase-4/phase4.md`              | `docs/phase-4/notes.md`             |
| 5  — Dockerize everything                   | pending | `docs/phase-5/phase5.md`              | `docs/phase-5/notes.md`             |
| 6  — First GCP deploy (Cloud Run + Cloud SQL)| pending| `docs/phase-6/phase6.md`              | `docs/phase-6/notes.md`             |
| 7  — CI/CD with GitHub Actions              | pending | `docs/phase-7/phase7.md`              | `docs/phase-7/notes.md`             |
| 8  — Observability                          | pending | `docs/phase-8/phase8.md`              | `docs/phase-8/notes.md`             |
| 9  — Redis caching                          | pending | `docs/phase-9/phase9.md`              | `docs/phase-9/notes.md`             |
| 10 — Cloud Tasks queue + worker             | pending | `docs/phase-10/phase10.md`            | `docs/phase-10/notes.md`            |
| 11 — Split into microservices               | pending | `docs/phase-11/phase11.md`            | `docs/phase-11/notes.md`            |
| 12 — Load balancer + custom domain + CDN    | pending | `docs/phase-12/phase12.md`            | `docs/phase-12/notes.md`            |
| 13 — Terraform all the things               | pending | `docs/phase-13/phase13.md`            | `docs/phase-13/notes.md`            |
| 14 — Stretch: GKE Autopilot                 | pending | `docs/phase-14/phase14.md`            | `docs/phase-14/notes.md`            |

## How we work

Each phase is broken into small **micro-steps**. For every step:

1. The idea is explained in plain language.
2. Questions are asked until it clicks.
3. Only then is code written.
4. We run / inspect / verify before moving on.

No future-phase concepts leak into earlier phases.

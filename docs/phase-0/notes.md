# Phase 0 Notes

## What I Learned

- Why monorepo structure matters
- Difference between backend/frontend/infra folders
- Basic terminal setup
- How Cursor integrates with projects

## Tools Installed

- Python
- Node
- Docker
- Cursor
- gcloud CLI

## Questions

- **Difference between Cloud Run and Kubernetes**
  > Both run your containers, but at very different levels of abstraction.
  >
  > **Cloud Run** is *serverless containers*. You hand Google a Docker image and a URL, Google handles everything else: provisioning, scaling (including to zero when idle), HTTPS, load balancing, autoscaling on traffic. You pay per request and per second of CPU. No servers to patch. The tradeoff: less control — no persistent disks, no background processes outside requests, 60-min max request time.
  >
  > **Kubernetes (GKE on GCP)** is a *container orchestrator*. You run a cluster of always-on virtual machines (nodes). You write YAML describing Deployments, Services, Ingresses, autoscalers, etc. You get full control: stateful workloads, custom networking, sidecars, cron jobs, anything. The tradeoff: you manage way more. Even GKE Autopilot (managed) still exposes the Kubernetes API.
  >
  > **Rule of thumb**: start with Cloud Run. Graduate to GKE only when you have many services, stateful needs, or specific networking requirements. In our roadmap we deploy to Cloud Run from Phase 6, then migrate to GKE in Phase 14 just to learn the difference.

- **Why use Docker locally**
  > Four practical reasons:
  >
  > 1. **Reproducible.** Every contributor gets the *exact* same Postgres 16 with the *exact* same settings. No "works on my machine" because someone has Postgres 14 from years ago.
  > 2. **Isolated.** The DB lives in a container, not on your laptop. When you uninstall it, nothing is left behind.
  > 3. **Disposable.** `docker compose down -v` wipes the database. Useful when you mess up a migration during learning — start over in 5 seconds.
  > 4. **Mirrors production.** In Phase 6 we ship containers to Cloud Run. Local containers behave the same way, so we hit production surprises early.

- **What is Docker and how it works**
  > Docker packages an application together with everything it needs to run (libraries, runtime, OS userspace) into an **image** — basically a stack of zipped filesystem layers plus some metadata. Images are immutable and shareable (pushed to/pulled from a registry like Docker Hub or Artifact Registry).
  >
  > Running an image creates a **container**: a normal process on your machine, but with its own filesystem view, its own network namespace, and its own process tree, all isolated from the host. On Linux this uses kernel features (namespaces + cgroups). On macOS, Docker Desktop runs a tiny Linux VM behind the scenes and pretends it's all native.
  >
  > Workflow: write a `Dockerfile` -> `docker build` produces an image -> `docker run` (or `docker compose up`) launches one or more containers from images. We'll do exactly this in Phase 1 (start a Postgres container) and Phase 5 (build our own backend and frontend images).

- **What is monorepo exactly**
  > A **monorepo** is one git repository containing multiple related projects — in our case `backend/`, `frontend/`, `infra/` all live together in `full-stack-learning`. The opposite is a **polyrepo**: one git repo per project.
  >
  > Why monorepo wins for us:
  > - **Atomic cross-cutting changes.** When the API contract changes, the backend route, the frontend client, and the docs change in a single PR. In polyrepo you'd open three PRs and coordinate.
  > - **Shared config.** One `.gitignore`, one CI workflow, one Roadmap.md.
  > - **Easy refactoring.** Rename a type — grep across the whole project.
  >
  > Where monorepos struggle: enormous codebases (think Google) need special tooling. For our scale it's pure upside.
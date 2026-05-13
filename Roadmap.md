Full-stack GCP Learning Roadmap (Mini E-commerce)

How to use this plan





Each phase is self-contained, runs end-to-end, and adds exactly one new concept so you never feel lost.



Each phase has: Goal, What you'll learn, Deliverable, Suggested branch name, and a Cursor prompt you can paste verbatim into a new chat.



Tackle one phase per sitting (1–3 hours). Do not skip ahead — later phases assume earlier files exist.



When a Cursor prompt says "explain as you go", keep it — that's the learning glue.

Stack choices (locked)





Frontend: React 18 + Vite + TypeScript + TanStack Query + Tailwind CSS + React Router



Backend: FastAPI + SQLAlchemy 2.0 + Alembic + Pydantic v2 + Uvicorn



DB: PostgreSQL 16 (local via Docker, prod via Cloud SQL)



Cloud: GCP — Cloud Run (compute), Cloud SQL (db), Artifact Registry (images), Secret Manager, Cloud Load Balancer, Memorystore (Redis), Cloud Tasks/Pub-Sub (queues), Cloud Logging/Monitoring



CI/CD: GitHub Actions



IaC (later): Terraform

Target monorepo layout (will exist by end of Phase 2)

full-stack-learning/
├── backend/        FastAPI service
│   ├── app/{api,models,schemas,services,core,db}
│   ├── tests/
│   ├── Dockerfile
│   ├── pyproject.toml
│   └── alembic.ini
├── frontend/       React + Vite + TS
│   ├── src/{components,pages,api,hooks,types}
│   ├── Dockerfile + nginx.conf
│   └── package.json
├── infra/          GCP scripts, later Terraform
├── .github/workflows/
├── docker-compose.yml
└── docs/           one markdown per phase: what I learned

End-state architecture (after Phase 12)

flowchart LR
    User[Browser] --> LB[Cloud Load Balancer + Cloud CDN]
    LB --> FE[Frontend Cloud Run<br/>nginx + React build]
    LB --> APIGW[API Gateway path /api]
    APIGW --> Catalog[Catalog Service<br/>Cloud Run]
    APIGW --> Orders[Orders Service<br/>Cloud Run]
    APIGW --> Users[Auth Service<br/>Cloud Run]
    Catalog --> Redis[(Memorystore Redis)]
    Catalog --> CSQL[(Cloud SQL Postgres)]
    Orders --> CSQL
    Users --> CSQL
    Orders --> Queue[Cloud Tasks / Pub-Sub]
    Queue --> Notif[Notification Worker<br/>Cloud Run]
    Notif --> Email[SendGrid / Mailgun]
    All -. logs/traces .-> Obs[Cloud Logging + Monitoring + Trace]

Learning progression at a glance

flowchart TD
    P0[Phase 0<br/>Tools + repo] --> P1[Phase 1<br/>FastAPI + Postgres local]
    P1 --> P2[Phase 2<br/>React frontend local]
    P2 --> P3[Phase 3<br/>Auth + JWT]
    P3 --> P4[Phase 4<br/>Cart + Orders domain]
    P4 --> P5[Phase 5<br/>Dockerize everything]
    P5 --> P6[Phase 6<br/>First GCP deploy]
    P6 --> P7[Phase 7<br/>CI/CD GitHub Actions]
    P7 --> P8[Phase 8<br/>Logs + monitoring]
    P8 --> P9[Phase 9<br/>Redis caching]
    P9 --> P10[Phase 10<br/>Queues + workers]
    P10 --> P11[Phase 11<br/>Split to microservices]
    P11 --> P12[Phase 12<br/>Load balancer + domain]
    P12 --> P13[Phase 13<br/>Terraform IaC]
    P13 --> P14[Phase 14 stretch<br/>GKE Autopilot]



Phase 0 — Foundations & Tooling

Goal: Have every tool installed and a clean monorepo skeleton.
Learn: Project layout, .gitignore hygiene, why a monorepo.
Deliverable: Empty backend/, frontend/, docs/, infra/ folders committed; docker --version, python3.12 --version, node --version, gcloud --version all work.
Branch: phase-0-bootstrap

Cursor prompt:

I'm starting a mini e-commerce learning project (FastAPI + React + Postgres -> GCP).
Workspace root: /Users/shubham.sharma/Desktop/full-stack-learning

Do these things in order and explain each one in 2-3 lines as you go:
1. Create folders: backend/, frontend/, infra/, docs/, .github/workflows/
2. Create a root .gitignore covering Python (.venv, __pycache__, *.pyc), Node (node_modules, dist), envs (.env, .env.*), IDE (.vscode, .idea), OS (.DS_Store), and Terraform (.terraform, *.tfstate*).
3. Create docs/phase-0.md with a short "what I installed and why" note.
4. Update root README.md with: project goal, stack table, link to docs/phase-X.md per phase (we'll fill them in later).
5. Verify locally I have: Python 3.12+, Node 20+, Docker Desktop, gcloud CLI. Print exactly which commands to run to install anything missing on macOS via Homebrew.

Do NOT install GCP yet. Do NOT create any backend or frontend code yet.



Phase 1 — Backend MVP: FastAPI + Postgres (local)

Goal: GET /products and POST /products work against a real Postgres running in Docker.
Learn: FastAPI routers, SQLAlchemy 2.0 declarative models, Pydantic schemas, Alembic migrations, dependency injection (Depends), pytest.
Deliverable: uvicorn runs locally, OpenAPI docs at /docs, one product can be created and listed.
Branch: phase-1-backend-mvp

Cursor prompt:

We're in Phase 1 of the e-commerce learning roadmap. Current state: empty backend/ folder.
Stack: FastAPI + SQLAlchemy 2.0 + Alembic + Pydantic v2 + Postgres 16.

Build the backend MVP. As you create each file, add a 3-line comment block at the top explaining what it does and why. Also write to docs/phase-1.md a beginner-friendly summary of: project layout, what SQLAlchemy does, what Alembic does, what Pydantic does.

Tasks:
1. backend/pyproject.toml using uv or pip-tools (pick one and justify) with deps: fastapi, uvicorn[standard], sqlalchemy>=2, alembic, psycopg[binary], pydantic-settings, python-dotenv, pytest, httpx.
2. backend/app/core/config.py - Settings via pydantic-settings, reads DATABASE_URL from env.
3. backend/app/core/db.py - SQLAlchemy engine + SessionLocal + get_db() dependency.
4. backend/app/models/product.py - Product model (id, name, slug unique, description, price_cents int, stock int, created_at, updated_at).
5. backend/app/schemas/product.py - ProductCreate, ProductRead, ProductUpdate Pydantic v2 models.
6. backend/app/services/product_service.py - functions: list_products, create_product, get_product. Keep DB access here, not in routes.
7. backend/app/api/products.py - APIRouter with GET /products, GET /products/{id}, POST /products.
8. backend/app/main.py - FastAPI app, includes router, CORS for http://localhost:5173.
9. backend/alembic.ini + backend/app/db/migrations/ - init alembic, generate first migration for Product.
10. docker-compose.yml at repo root with only a postgres service for now (postgres:16-alpine, named volume, port 5432, healthcheck).
11. backend/.env.example with DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/shop.
12. backend/tests/test_products.py - pytest fixtures using a transactional rollback pattern, plus 3 tests: create, list, get-by-id.
13. backend/README.md with exact commands to: create venv, install deps, start postgres via compose, run migrations, run uvicorn, run tests.

Confirm with me before installing anything globally. After writing files, print the exact command sequence I should run to verify everything works.



Phase 2 — Frontend MVP: React + Vite + TypeScript

Goal: A /products page lists products from the FastAPI backend.
Learn: Vite, file-based folder conventions, TanStack Query, typed API client, Tailwind, React Router.
Deliverable: npm run dev shows a styled product grid fetched from http://localhost:8000/products.
Branch: phase-2-frontend-mvp

Cursor prompt:

Phase 2 of the roadmap. Backend is running from Phase 1.
Build the frontend in frontend/ using Vite + React 18 + TypeScript + Tailwind + TanStack Query v5 + React Router v6.

For every new concept you introduce (TanStack Query, Tailwind config, Vite proxy), add 2-3 sentence inline explanations in docs/phase-2.md.

Tasks:
1. Scaffold with: npm create vite@latest frontend -- --template react-ts
2. Install: @tanstack/react-query, axios, react-router-dom, tailwindcss, postcss, autoprefixer. Configure Tailwind.
3. frontend/src/api/client.ts - axios instance reading VITE_API_BASE_URL from env, with response interceptor that throws typed errors.
4. frontend/src/types/product.ts - Product type matching the backend Pydantic ProductRead.
5. frontend/src/api/products.ts - listProducts(), getProduct(id).
6. frontend/src/hooks/useProducts.ts - useQuery hook wrapping listProducts.
7. frontend/src/pages/ProductsPage.tsx - grid of product cards, loading + error states.
8. frontend/src/pages/ProductDetailPage.tsx - single product view.
9. frontend/src/App.tsx - QueryClientProvider + BrowserRouter + routes / and /products/:id.
10. frontend/.env.development with VITE_API_BASE_URL=http://localhost:8000
11. vite.config.ts - dev proxy /api -> http://localhost:8000 (we'll standardize on /api prefix later).
12. Add a tiny seed script backend/scripts/seed.py that inserts 6 sample products so the UI isn't empty.
13. frontend/README.md with run instructions.

Stop and explain to me how TanStack Query's caching/invalidation works before writing the hook.



Phase 3 — Authentication (JWT)

Goal: Users can register, log in, see "Hi, {name}", and only authenticated users can hit protected endpoints.
Learn: Password hashing, JWT access tokens, FastAPI security dependencies, frontend auth context, protected routes, refresh tokens (optional stretch).
Deliverable: Working /auth/register, /auth/login, /auth/me endpoints and Login/Register pages.
Branch: phase-3-auth

Cursor prompt:

Phase 3: add JWT auth across backend and frontend.

Backend (FastAPI):
1. Add deps: passlib[bcrypt], python-jose[cryptography], pydantic[email].
2. backend/app/models/user.py - User (id, email unique, hashed_password, full_name, is_active, created_at).
3. backend/app/core/security.py - hash_password, verify_password, create_access_token, decode_token. Use HS256, expiry 60 min, secret from settings.
4. backend/app/api/auth.py - POST /auth/register, POST /auth/login (returns access_token), GET /auth/me (requires token).
5. backend/app/core/deps.py - get_current_user dependency that decodes Bearer token, loads user.
6. Alembic migration for users table.
7. Tests for register, login (success + wrong password), and /me (with + without token).

Frontend (React):
8. frontend/src/api/auth.ts - register, login, getMe.
9. frontend/src/hooks/useAuth.tsx - AuthContext + Provider, stores token in localStorage AND attaches axios Authorization header automatically.
10. frontend/src/pages/LoginPage.tsx and RegisterPage.tsx with form validation.
11. frontend/src/components/ProtectedRoute.tsx wrapper.
12. Navbar with conditional Login/Logout link.

Explain to me in docs/phase-3.md:
- Why we hash passwords with bcrypt (vs sha256)
- What's actually inside a JWT and what it does NOT do (it's not encrypted, only signed)
- Why storing JWT in localStorage is a trade-off, and what httpOnly cookies would change
- The exact request flow from frontend login button to backend /auth/login to /auth/me



Phase 4 — Cart, Orders, Checkout (domain modeling)

Goal: Logged-in user adds products to a cart and checks out, creating an Order with OrderItems atomically.
Learn: Multi-table relationships, foreign keys, transactions, money handling (always integer cents), idempotency.
Deliverable: End-to-end purchase flow with mock payment (no real Stripe yet).
Branch: phase-4-cart-orders

Cursor prompt:

Phase 4: build the shopping flow.

Domain model:
- Cart (one per user, lazy-created on first add)
- CartItem (cart_id, product_id, quantity) - unique on (cart_id, product_id)
- Order (id, user_id, status enum [pending, paid, cancelled], total_cents, created_at)
- OrderItem (order_id, product_id, quantity, unit_price_cents) - snapshot price at order time

Backend tasks:
1. SQLAlchemy models + Alembic migration.
2. Service layer: add_to_cart, remove_from_cart, get_cart, checkout. checkout MUST run in a single transaction: read cart -> create order + items -> decrement product stock -> empty cart -> commit. If anything fails, rollback.
3. Routes under /cart and /orders, all protected.
4. Mock payment: POST /orders/{id}/pay simply flips status to paid for now.
5. Tests: concurrent stock decrement edge case (use SELECT ... FOR UPDATE), checkout with empty cart returns 400.

Frontend tasks:
6. CartPage, CheckoutPage, OrderConfirmationPage, OrdersHistoryPage.
7. "Add to cart" button on ProductsPage and ProductDetailPage that mutates via TanStack Query and invalidates cart query.
8. Small CartIcon in navbar with item count.

In docs/phase-4.md explain:
- Why we store prices as integer cents not floats
- What SELECT FOR UPDATE does and the race condition it prevents
- Why OrderItem snapshots the price (instead of always joining Product)



Phase 5 — Dockerize everything

Goal: docker compose up from a fresh clone gives you the running app.
Learn: Multi-stage Dockerfiles, image layer caching, non-root containers, healthchecks, service networking, build-time vs run-time env.
Deliverable: Three services (db, backend, frontend) up via one command.
Branch: phase-5-docker

Cursor prompt:

Phase 5: containerize backend and frontend, wire everything via docker-compose.

Tasks:
1. backend/Dockerfile - multi-stage: build stage installs deps to a venv, runtime stage uses python:3.12-slim, runs as non-root user, exposes 8000, CMD uvicorn app.main:app --host 0.0.0.0 --port 8000. Add HEALTHCHECK hitting /healthz (add that route to backend if missing).
2. frontend/Dockerfile - multi-stage: node:20-alpine builds the Vite app, nginx:alpine serves dist/. Include frontend/nginx.conf with: SPA fallback (try_files $uri /index.html), /api proxy to http://backend:8000.
3. Update docker-compose.yml to include backend and frontend services with depends_on healthchecks. Use a .env file at root for shared vars.
4. backend/.dockerignore and frontend/.dockerignore (exclude node_modules, .venv, .git, tests, docs).
5. Add a make target or scripts/dev.sh: rebuild, up, down, logs, psql.
6. Update root README.md "Quick start" section: clone, copy .env.example, docker compose up, open http://localhost.

In docs/phase-5.md explain:
- Why multi-stage builds matter (image size, attack surface)
- The difference between ARG (build-time) and ENV (run-time) for VITE_API_BASE_URL
- Why frontend talks to /api through nginx instead of directly to backend:8000 from the browser

Validate with: docker compose up --build, then curl http://localhost/api/products and open http://localhost in a browser.



Phase 6 — First GCP deploy: Cloud Run + Cloud SQL

Goal: The app is live on a *.run.app URL.
Learn: GCP project structure, IAM service accounts, Artifact Registry, Cloud Run, Cloud SQL, Cloud SQL Auth Proxy, Secret Manager.
Deliverable: Public URL for frontend + backend, real Postgres on Cloud SQL.
Branch: phase-6-gcp-first-deploy

Cursor prompt:

Phase 6: deploy to GCP for the first time. I have gcloud installed and a Google account.

Walk me through this interactively. Do NOT run any gcloud command without showing me the command, what it does, and the expected cost. Pause and wait for me after each major step.

Steps:
1. Create a new GCP project (e.g. shop-learning-<random>). Enable billing. Enable APIs: run, sqladmin, artifactregistry, secretmanager, cloudbuild.
2. Create an Artifact Registry Docker repo in us-central1.
3. Create a Cloud SQL Postgres 16 instance, smallest tier (db-f1-micro or db-g1-small), public IP off / private IP if simple, with a 'shop' database and a non-root user. Store password in Secret Manager.
4. Create a dedicated service account 'shop-runtime' with only: roles/cloudsql.client, roles/secretmanager.secretAccessor, roles/logging.logWriter.
5. Build and push backend image: docker build, docker tag, docker push to Artifact Registry. Show me the exact tag scheme (e.g. region-docker.pkg.dev/PROJECT/REPO/backend:phase-6).
6. Deploy backend to Cloud Run with: --add-cloudsql-instances, --set-secrets DATABASE_URL=...:latest, --service-account shop-runtime, --no-allow-unauthenticated initially, then explain how to enable public access.
7. Run alembic migrations against Cloud SQL via Cloud SQL Auth Proxy from my laptop. Show me both options (proxy or Cloud Run job) and recommend one.
8. Build and deploy frontend image to Cloud Run. VITE_API_BASE_URL must be baked in at build time; use Cloud Build substitutions or pass --build-arg.
9. Verify the live URLs work; hit /products from the browser.

Write infra/gcp-setup.md as a runbook capturing every command I ran and a tiny architecture diagram. Write docs/phase-6.md with my "first cloud deploy" takeaways:
- What Cloud Run actually is (managed Knative, scale-to-zero, cold starts)
- Why Cloud SQL Auth Proxy exists
- Service account principle of least privilege



Phase 7 — CI/CD with GitHub Actions

Goal: git push origin main runs tests, builds images, and deploys to Cloud Run automatically.
Learn: GitHub Actions, Workload Identity Federation (keyless auth), monorepo path filters.
Deliverable: Two workflows: ci.yml (tests + lint on PRs) and deploy.yml (deploy on main).
Branch: phase-7-cicd

Cursor prompt:

Phase 7: set up GitHub Actions CI/CD with keyless auth to GCP (Workload Identity Federation, NOT a long-lived service account key).

Tasks:
1. Walk me through creating a Workload Identity Pool + Provider in GCP and binding it to a deploy service account 'gha-deployer' with roles: roles/run.admin, roles/artifactregistry.writer, roles/iam.serviceAccountUser, roles/cloudsql.client.
2. .github/workflows/ci.yml: on pull_request, with path filters for backend/** and frontend/**. Jobs: backend (ruff + pytest), frontend (eslint + tsc --noEmit + vitest if any).
3. .github/workflows/deploy.yml: on push to main, jobs build-backend, build-frontend, deploy-backend, deploy-frontend. Use google-github-actions/auth@v2 with WIF, google-github-actions/setup-gcloud, docker/build-push-action with cache-from/to=gha.
4. Add a deploy-migrations job that runs alembic upgrade head BEFORE deploy-backend, via a Cloud Run job or gcloud builds submit pattern. Pick the simpler one and explain the tradeoff.
5. Add commit SHA as the image tag for traceability and pin :latest for the deployed revision.
6. README: add CI/CD section with status badges.

docs/phase-7.md should explain: what WIF is and why it's safer than a JSON key, the difference between CI and CD, and how to roll back a Cloud Run revision (gcloud run services update-traffic).



Phase 8 — Observability: logs, metrics, traces, alerts

Goal: When something breaks in prod, you can find out why within 2 minutes.
Learn: Structured logging, correlation IDs, Cloud Logging filters, Cloud Monitoring dashboards + uptime checks, OpenTelemetry tracing basics.
Deliverable: JSON logs in Cloud Logging, one custom dashboard, one alert that emails you on 5xx spikes.
Branch: phase-8-observability

Cursor prompt:

Phase 8: make the app observable in production.

Tasks:
1. backend/app/core/logging.py - configure stdlib logging to emit JSON via python-json-logger, include request_id, user_id, path, method, status, duration_ms.
2. Add FastAPI middleware that generates a request_id (UUID), puts it in a ContextVar, and adds it to the response header X-Request-Id. Frontend axios interceptor should log + display this on errors.
3. Add OpenTelemetry: opentelemetry-instrumentation-fastapi, opentelemetry-instrumentation-sqlalchemy, exporter to Cloud Trace. Show traces in GCP console.
4. Replace all print() with logger calls.
5. In GCP: create a Cloud Monitoring dashboard with: Cloud Run request count, p50/p95/p99 latency, 5xx rate, Cloud SQL CPU + connections. Create an alert policy: 5xx rate > 1% for 5 min sends email.
6. Add a tiny /healthz (already exists) and /readyz that checks DB connectivity.

docs/phase-8.md: explain the three pillars (logs/metrics/traces), what a correlation ID is, and how you'd debug "a user reports checkout is slow."



Phase 9 — Caching with Redis (Memorystore)

Goal: Hot endpoints (GET /products, GET /products/{id}) serve from Redis when possible.
Learn: Cache-aside pattern, TTLs, cache invalidation on writes, the two hard problems in CS.
Deliverable: GET /products p95 latency drops measurably; cache hits visible in logs.
Branch: phase-9-redis-cache

Cursor prompt:

Phase 9: introduce Redis caching.

Tasks:
1. Locally: add redis:7-alpine to docker-compose.yml.
2. Backend: add redis-py + a thin backend/app/core/cache.py wrapper exposing get_json, set_json (with TTL), delete, delete_prefix.
3. Apply cache-aside pattern to product_service.list_products (key includes query params, TTL 60s) and get_product (key product:{id}, TTL 300s).
4. On product create/update/delete: invalidate keys (delete product:{id} and delete_prefix products:list:*).
5. Add a cache_hit/miss boolean to logs so you can grep in Cloud Logging.
6. GCP: provision a Memorystore Redis (Basic tier, 1 GB), put it in the same VPC as Cloud Run. Update Cloud Run to use a Serverless VPC Access Connector. Store REDIS_URL in Secret Manager.

docs/phase-9.md must answer:
- Cache-aside vs write-through vs write-behind: which did we pick and why
- Why cache invalidation is hard (stale data scenarios)
- What "thundering herd" is and one way to mitigate it
- When NOT to cache (writes, per-user-specific data, low read volume)



Phase 10 — Async background jobs (Cloud Tasks)

Goal: After checkout, send a confirmation email asynchronously without making the user wait.
Learn: Producer/consumer pattern, at-least-once delivery, idempotency keys, Cloud Tasks vs Pub/Sub.
Deliverable: A separate worker Cloud Run service that processes order events.
Branch: phase-10-queues

Cursor prompt:

Phase 10: add a queue + worker for asynchronous order processing.

First, explain to me the difference between Cloud Tasks (HTTP-targeted, retry built-in, great for fan-out to a worker) and Pub/Sub (true pub/sub, multiple subscribers). Recommend Cloud Tasks for this use case and justify.

Tasks:
1. Create a worker app: backend/worker/main.py - FastAPI app with a single POST /tasks/send-order-email endpoint that requires an OIDC token from Cloud Tasks. Reuse the same SQLAlchemy session factory.
2. When POST /orders/{id}/pay succeeds in the main backend, enqueue a Cloud Tasks task targeting the worker's URL with payload {order_id, idempotency_key}.
3. Worker: load order, render an email template (jinja2), send via a mock SMTP for local + SendGrid/Mailgun in prod. Track sent emails in a table 'email_log' with unique constraint on idempotency_key.
4. Add a local fake: docker-compose adds a mailhog service (port 8025 web UI) so you can see emails locally.
5. Deploy worker as a second Cloud Run service. Cloud Tasks queue created in GCP. Grant the main backend's service account roles/cloudtasks.enqueuer, and the worker's invoker role to the Cloud Tasks service agent.

docs/phase-10.md cover:
- At-least-once vs exactly-once delivery
- Why idempotency keys are mandatory, not optional
- Retry + backoff config we set on the queue
- When to choose Pub/Sub instead (multiple consumers, event streaming)



Phase 11 — Split into microservices

Goal: Three independently deployable services + an API gateway / reverse proxy.
Learn: Service boundaries, shared vs separate DBs, service-to-service auth, the cost of distribution.
Deliverable: catalog-service, orders-service, auth-service each deployed; backwards-compatible URLs.
Branch: phase-11-microservices

Cursor prompt:

Phase 11: split the monolith into microservices. Be honest with me about what this costs in complexity.

First, walk through the proposed split and pause for my approval:
- catalog-service: products (read-heavy, cached) - owns 'products' table
- orders-service: cart + orders + checkout - owns 'carts', 'cart_items', 'orders', 'order_items' tables
- auth-service: users + JWT issuance - owns 'users' table, exposes /auth/* and a /internal/verify-token endpoint

Database choice: keep one Cloud SQL instance but give each service its own schema (catalog, orders, auth). Each service connects only to its schema. Justify this vs one-DB-per-service for our scale.

Tasks:
1. Restructure repo into services/catalog, services/orders, services/auth, each with its own pyproject.toml, Dockerfile, app/. Share a tiny internal lib in libs/common (logging, config base, telemetry).
2. Service-to-service auth: orders-service calls catalog-service via Cloud Run service-to-service auth (ID tokens). Add a thin HTTP client wrapper in libs/common that auto-attaches the ID token.
3. Orders-service must call catalog-service to validate product + price during checkout (no more cross-schema joins).
4. Auth verification: option A every service decodes JWT independently with the shared public key, option B services call auth-service /internal/verify-token. Recommend A and explain.
5. Update frontend to keep using /api/* prefixes; routing decisions move to the load balancer in Phase 12. For now route via nginx in the frontend container.
6. Update docker-compose, GitHub Actions matrix builds (one job per service), and Cloud Run deploys.

docs/phase-11.md: list the costs you just inherited (distributed transactions, eventual consistency, more deploys, more failure modes, harder local dev) and how to mitigate each.



Phase 12 — Cloud Load Balancer, custom domain, CDN

Goal: One domain (e.g. shop.yourname.dev) routes to frontend and backend services with HTTPS and a CDN in front.
Learn: GCP HTTPS Load Balancer, serverless NEGs, URL maps, managed SSL certs, Cloud CDN, custom domains.
Deliverable: https://shop.yourname.dev serves the app; /api/catalog/*, /api/orders/*, /api/auth/* route to the right service.
Branch: phase-12-load-balancer

Cursor prompt:

Phase 12: put a global HTTPS Load Balancer in front of everything, with a real domain and Cloud CDN.

Walk me through this interactively, costs included (LB has a fixed ~$18/mo cost - confirm I'm okay with that before starting).

Tasks:
1. Buy/own a domain (I already have / will use yourname.dev). Add domain to Cloud Domains or external DNS.
2. Create serverless NEGs for each Cloud Run service: frontend, catalog, orders, auth.
3. Create a backend service per NEG. Enable Cloud CDN on the frontend backend service only.
4. Create a URL map:
   - /api/catalog/* -> catalog NEG (strip prefix or rewrite as needed)
   - /api/orders/*  -> orders NEG
   - /api/auth/*    -> auth NEG
   - /*             -> frontend NEG (default)
5. Create a managed SSL cert for shop.yourname.dev, HTTPS proxy, global forwarding rule on port 443. HTTP -> HTTPS redirect.
6. Cloud Armor: attach a basic WAF policy with rate limiting (e.g. 100 rpm per IP) and OWASP top-10 preconfigured rules.
7. Update frontend VITE_API_BASE_URL to https://shop.yourname.dev/api and remove direct Cloud Run URLs from the codebase.

docs/phase-12.md: cover global vs regional LB, what Cloud Armor is, why we put CDN only on the frontend, and how the request hops from browser -> LB -> NEG -> Cloud Run -> Cloud SQL look in a trace.



Phase 13 — Infrastructure as Code (Terraform)

Goal: All GCP infra is checked in; terraform apply recreates the whole environment.
Learn: Terraform fundamentals, state backends, modules, environments (dev/prod), drift.
Deliverable: infra/terraform/ with a clean structure and a working remote state in GCS.
Branch: phase-13-terraform

Cursor prompt:

Phase 13: Terraform everything we built manually.

Tasks:
1. infra/terraform/ with structure: environments/{dev,prod}/{main.tf, variables.tf, terraform.tfvars}, modules/{cloud_run_service, cloud_sql, artifact_registry, load_balancer, workload_identity, redis, cloud_tasks}.
2. Remote state in a GCS bucket with versioning + encryption + state locking.
3. Reproduce one module at a time, starting with artifact_registry (low risk), then cloud_sql, then cloud_run_service, then redis + cloud_tasks, then load_balancer last (most complex).
4. Import existing resources rather than recreate where possible (terraform import).
5. A GitHub Actions workflow infra.yml that runs terraform plan on PRs touching infra/terraform/** and terraform apply on main with manual approval.

docs/phase-13.md: explain terraform state, why we use remote state with locking, the difference between resources and data sources, and when to use modules vs raw resources.



Phase 14 — Stretch: Kubernetes on GKE Autopilot

Goal: Run the same services on GKE Autopilot instead of Cloud Run.
Learn: Pods, Deployments, Services, Ingress, ConfigMaps, Secrets, Horizontal Pod Autoscaler.
Deliverable: Same app, but running on GKE behind the same LB.
Branch: phase-14-gke

Cursor prompt:

Phase 14 (stretch): migrate from Cloud Run to GKE Autopilot to learn Kubernetes.

Tasks:
1. Create a GKE Autopilot cluster (regional).
2. infra/k8s/ with one Deployment + Service per microservice, ConfigMap for non-secret env, External Secrets Operator (or CSI driver) to mount GCP Secret Manager secrets.
3. HorizontalPodAutoscaler on CPU + custom metric.
4. Migrate the HTTPS Load Balancer to a GKE Gateway / Ingress with the same URL map.
5. Run a side-by-side canary for 1 week (10% traffic to GKE, 90% to Cloud Run) and compare cost + latency.

docs/phase-14.md: Cloud Run vs GKE trade-off matrix (operational overhead, cost, flexibility, cold starts), and honest verdict for our scale.



After Phase 14 — open-ended directions

Pick based on what you enjoyed most:





Data/analytics path: BigQuery + scheduled exports + Looker Studio for order analytics



Search path: add Algolia or Elasticsearch for product search with typo tolerance



Real payments: replace mock payment with Stripe + webhooks (great queue + idempotency exercise)



Real-time path: WebSockets/SSE for order status updates, Cloud Pub/Sub



Frontend path: migrate to Next.js with SSR for SEO on product pages



Security path: pen-test with OWASP ZAP, add rate limits, CSRF, secret scanning, Dependabot

Working agreements with your future Cursor sessions

When you start a new chat for a phase, paste the Cursor prompt as the first message. Then add this one-liner at the end of every phase prompt you use:



"After completing the tasks, update docs/phase-N.md with what you built and the 3 most important things I should understand. Then update the root README.md checklist marking this phase done."

This keeps your learning notes accumulating automatically.
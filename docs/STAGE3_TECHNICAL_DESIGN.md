# DevFlow — Stage 3 Technical Design

**Project:** DevFlow  
**Document:** Stage 3 Technical Design Specification  
**Version:** 1.1 — Deployment-first revision
**Date:** 2026-12-03
**Status:** Deployment-first order approved; detailed implementation decisions pending
**Prerequisite:** Stage 1 MVP and Stage 2 collaboration features completed  
**Scope:** Previously approved Stage 3 features only

---

## 1. Purpose and boundaries

DevFlow already has a MERN application with authentication, workspaces, projects, tasks, a Kanban board, and the Stage 2 collaboration features (sprints, comments, activity history, real-time updates, notifications, dependencies, and concurrent-editing protection). Stage 3 makes that application easier to integrate, run, update, observe, and maintain.

**Stage 3 includes:** GitHub repository and pull-request integration, webhooks, background processing, measurable performance improvements, advanced reporting, Docker, CI/CD, production monitoring, and a production release.

**Stage 3 does not include:** replacing the MERN stack, rebuilding Stage 1/2, creating microservices, hosting Git repositories, creating a code editor, adding billing, adding AI coding features, building native mobile apps, or promising support for millions of users.

**Design principle:** preserve approved business rules and the existing `docs/UI_UX_DESIGN.md`; new integration screens must use the same visual system.

### 1.1 Starting checkpoint (before changing code)

The repository was inspected on 2026-12-03 (documentation review only). D0 must independently verify the actual Stage 2 implementation before provisioning:

- [ ] Record versions of Node.js, React, Express, Mongoose, MongoDB, and Socket.IO.
- [ ] Confirm the Stage 2 test suite passes and document existing failures.
- [ ] Confirm the current database collections, indexes, and migrations or scripts.
- [ ] Identify how notification delivery, real-time updates, and background tasks currently work.
- [ ] Check current deployment, hosting restrictions, secrets, and GitHub repository settings.
- [ ] Confirm the existing API prefix and the authorization mechanisms.
- [ ] Create a release tag or recoverable snapshot for the Stage 2 baseline.

Do not silently assume the repository matches the old planning documents. If it differs, document the difference and propose the smallest safe change.

### 1.2 Release sequence and repository findings

Execute D0–D7 first: baseline → Linux → Docker (M29) → AWS → manual deployment (M31 part 1) → HTTPS/security → CI/CD (M30) → **v1.0.0** (M31 part 2). Then M24 → M25 → M26 → M27 → M28 → remaining M31 improvements. M29/M30 are extended only as new services arrive. Stage 3 completion is distinct from the first stable release.

The inspected source uses Node 24, React/Vite, Express, Mongoose, Socket.IO, Vitest/Supertest and Playwright; package lockfiles exist in both apps. There are no tracked Docker/Compose/workflow files or Redis/BullMQ worker dependencies. The notification deadline scan starts within the API; keep one API replica initially. Stage 2 release evidence reports prior tests, not a fresh test run. The actual Stage 2 guide uses M16–M27; Stage 3 M24–M31 are **stage-qualified identifiers**, not replacements for historical milestones. Existing tag v1.0.0-mvp is historical; proposed v1.1.0-collaboration in Stage 2 release notes remains historical planning, not the new stable release tag. Never move existing tags.

| Actual deployment detail | Planning implication |
|---|---|
| backend/src/server.ts listens on 127.0.0.1:3000 | D2 must make bind address configurable for container networking (0.0.0.0 inside API container only); preserve local default. |
| Production start script requires .env | D2 choose runtime-injected environment with compatible start command or protected mounted env file; never copy secrets into image. |
| frontend/vite.config.ts proxies /api and /socket.io in development | Production serves built dist via Caddy; proxy both paths unchanged before SPA fallback. No Vite dev server in production. |
| /api/health returns static status | Liveness only; add dependency-aware readiness during deployment implementation. |
| NODE_ENV=production enables secure __Host- cookies and HTTPS origins | Use exact public HTTPS APP_ORIGINS and PASSWORD_RESET_ORIGIN; test cookies and proxy/rate limits. |
| Database name devflow_db selected explicitly | Separate production and nonproduction deployments/credentials; URI database suffix alone does not isolate them. |
| SMTP_HOST and MAIL_FROM required in production; SMTP credentials paired | Choose TLS-capable SMTP provider supporting 465/587, check AWS outbound rules and cost; prove password recovery. |
| Native argon2 dependency | Build/test image on target CPU architecture; do not copy Mac node_modules into Linux. |

## 2. Overall architecture

**Eventual Stage 3 architecture (after v1.0.0):** keep the existing **modular monolith**: one React frontend, one Express API, one MongoDB database. Add a separate Node.js worker process and Redis when M26 begins. GitHub is an external system, not another DevFlow service.

```mermaid
flowchart TB
  Browser[React + TypeScript UI] -->|HTTPS /api/v1, session cookies| API[Express modular API]
  API -->|Mongoose| DB[(MongoDB)]
  API -->|Existing Socket.IO| Live[Realtime clients]
  API -->|GitHub App installation tokens| GH[GitHub REST API]
  GH -->|Signed webhook over HTTPS| Hook[Webhook intake / raw body]
  Hook -->|Verify and persist delivery| DB
  Hook --> API
  API -->|Enqueue jobs| Redis[(Redis / BullMQ)]
  Redis --> Worker[Separate Node.js Worker]
  Worker -->|Read/update state| DB
  Worker -->|Rate-limited API access| GH
  API --> Obs[Logs / Metrics / Traces]
  Worker --> Obs
```

*The webhook receiver is a route in the Express API, not a new public microservice. The diagram shows the eventual M26 design; Redis and the worker are not required in M24–M25.*

### 2.1 Components and responsibilities

| Component | Responsibilities | Must not do |
|---|---|---|
| React | Repository connection screens, linked PR details, analytics charts, existing UI | Store GitHub App private keys, bypass authorization |
| Express | Authenticate DevFlow users, authorize project actions, call integrations, receive webhooks, expose APIs | Perform long webhook processing before acknowledging |
| MongoDB | Store DevFlow data, installation/project links, PR links, durable webhook receipts | Store raw private keys or unencrypted tokens unnecessarily |
| GitHub App | Scoped repository access, installation authorization, webhooks | Receive broader permission than needed |
| Redis/BullMQ | Deliver delayed/retryable jobs | Become the only durable record of accepted webhook events |
| Worker | Process GitHub updates, eligible notifications, and other slow tasks | Serve browser traffic |
| Monitoring | Collect safe operational data and report failures | Expose credentials or private task content |

### 2.2 Code organization (suggested, adapt to the repository)

```text
backend/src/
  modules/
    github/
      github.routes.ts
      github.controller.ts
      github.service.ts
      github.adapter.ts
      github.repository.ts
      github.webhook.ts
    analytics/
      analytics.routes.ts
      analytics.service.ts
      analytics.repository.ts
    ...existing-stage-1-and-2-modules/
  infrastructure/
    queue/
    logging/
    metrics/
    health/
  worker/
    index.ts
    processors/
    schedulers/
frontend/src/features/
  github/
  analytics/
  ...existing-features/
infra/
  docker/
  compose/
.github/workflows/
docs/stage3/
```

Only create the files needed for the current milestone; do not generate empty layers merely to follow this example.

---

## 3. M24 — GitHub integration design

### 3.1 Chosen integration model

Use a **GitHub App**, rather than asking users to paste personal access tokens into DevFlow. The App is installed into a chosen GitHub account and granted access to selected repositories. Its installation tokens are created server-side and used for supported API calls.

For Stage 3, request only the permissions needed to list repository metadata and read pull-request information. Confirm the exact permission names and event subscriptions against GitHub documentation during registration. Do not request repository write permission unless a separately approved use case requires it.

**Important trust rule:** a DevFlow user cannot connect an arbitrary `installationId` or `repositoryId` just because they know it. The backend must establish that the user is authorized to manage the DevFlow project *and* is entitled to connect the selected GitHub installation/repository, using a verified GitHub App user-authorization or installation-linking flow. Bind redirects to a signed, single-use state value. Recheck installation and repository access with GitHub before saving the link.

### 3.2 User flow

1. An authorized Owner or assigned Project Manager opens **Project Settings → GitHub**.
2. They select **Connect GitHub** and go through the GitHub App installation/authorization flow.
3. DevFlow validates callback state and the user's ability to manage the installation.
4. DevFlow fetches repositories accessible to that installation.
5. The user selects one repository for that DevFlow project.
6. DevFlow stores the verified connection; the UI shows the repository and connection health.
7. Authorized project members can view linked pull requests on tasks.
8. The Owner/assigned Manager can disconnect the repository; DevFlow stops new synchronization and makes historical links read-only or removes them according to a documented policy.

**Initial mapping:** one connected GitHub repository per DevFlow project. This is a Stage 3 implementation constraint, not a new Stage 1/2 business rule. If multiple projects legitimately need the same repository, implement unambiguous routing rather than guessing which task a webhook belongs to.

### 3.3 Pull-request linking

- A project member may select a pull request from the connected repository and link it to a task they may view/edit under existing DevFlow permissions.
- Record the GitHub repository ID, pull-request number and stable GitHub PR ID, URL, title, state, and last synchronization time.
- Validate the selected pull request through GitHub before creating the link.
- Provide a view of linked PRs in the existing task-details UI.
- A merged pull request **does not automatically mean the DevFlow task is Done**. Existing manager approval rules still apply.
- Avoid copying code, diff content, or credentials into DevFlow; this feature is a link and activity view.

### 3.4 Failure handling

Handle expired installation tokens, revoked installations, insufficient GitHub permissions, removed repositories, GitHub API rate limits, and temporary network errors. Show a clear *connection needs attention* state rather than hiding failures.

---

## 4. M25 — Webhook design and event flow

### 4.1 Webhook events

Initially subscribe to the specific `pull_request` events required to keep linked pull requests up to date; include installation lifecycle events if required to detect removal or suspension. Avoid subscribing to all GitHub events. Write the event/action allowlist explicitly in code and tests.

### 4.2 Secure intake flow

```mermaid
sequenceDiagram
  participant GitHub
  participant API as DevFlow API
  participant Mongo as MongoDB
  participant Processor as Processor / later Worker
  GitHub->>API: POST /integrations/github/webhook (raw bytes)
  API->>API: Validate HMAC-SHA256 signature
  API->>API: Validate delivery ID, event and installation mapping
  API->>Mongo: Insert unique durable delivery record
  alt Duplicate delivery
    Mongo-->>API: Duplicate key
    API-->>GitHub: 2xx (already accepted)
  else First valid delivery
    Mongo-->>API: Saved
    API-->>GitHub: 2xx promptly
    API->>Processor: Process stored event (M25) / enqueue (M26)
    Processor->>Mongo: Update linked PR and event state
  end
```

**Must implement:**

- Receive the **raw request body** before generic JSON parsing changes its bytes.
- Calculate HMAC-SHA256 using the configured webhook secret and compare to `X-Hub-Signature-256` with a timing-safe comparison.
- Reject absent/invalid signatures and enforce a reasonable request-size limit.
- Read GitHub's delivery identifier (`X-GitHub-Delivery`) and use a unique index to prevent duplicate effects.
- Check that installation and repository IDs belong to a verified DevFlow project connection.
- Persist the accepted event or enough recoverable metadata durably **before** returning success; acknowledge quickly, targeting GitHub's current 10-second limit.
- Validate event type and action. Ignore unsupported events safely with a recorded outcome.
- Reconcile current PR state using GitHub when necessary because events may arrive out of order.
- Store only required fields; do not log raw payloads containing potentially private content.
- Provide a way to retry failed *stored* deliveries without replaying unsafe side effects.

### 4.3 M25 → M26 transition

At M25, use a small, controlled processor that reads durable delivery records and updates linked PRs. At M26, move this processing to BullMQ workers. **Never depend on `queue.add()` alone after acknowledging a webhook:** keep a recoverable MongoDB record and a scheduled re-enqueue/reconciliation mechanism for accepted events that were not processed.

### 4.4 Idempotency and ordering

A webhook might be delivered more than once. Each delivery must have one effective outcome. Deduplicate using its stable delivery ID; make downstream updates idempotent as well because a queue job can retry. Before overwriting a PR's state, compare event freshness or fetch the current authoritative state from GitHub. Never let an old `opened` delivery overwrite a newer merged state.

---

## 5. New Stage 3 database collections

**Do not modify or replace the approved Stage 1/2 collections merely to add integration metadata.** Add these supporting collections only as each feature becomes necessary. Names below are proposals to confirm against existing repository naming conventions.

| Collection | Main fields | Main indexes / constraints |
|---|---|---|
| `github_installations` | `installationId`, `accountId`, `accountLogin`, `status`, `lastCheckedAt` | Unique `installationId` |
| `github_project_connections` | `projectId`, `workspaceId`, `installationId`, `repositoryId`, `repositoryFullName`, `status`, `connectedBy`, `connectedAt` | Unique `projectId`; indexes on `installationId`, `repositoryId`, `workspaceId` |
| `github_pull_request_links` | `taskId`, `projectId`, `repositoryId`, `githubPrId`, `number`, `url`, `title`, `state`, `mergedAt`, `syncedAt` | Unique (`taskId`, `githubPrId`); index `repositoryId + githubPrId` |
| `github_webhook_deliveries` | `deliveryId`, `installationId`, `repositoryId`, `event`, `action`, `status`, `attemptCount`, `receivedAt`, `processedAt`, `errorCode`, `minimalPayload` | Unique `deliveryId`; index `status + receivedAt` |
| `job_outbox` *(only if needed)* | `type`, `aggregateId`, `payloadRef`, `status`, `createdAt`, `publishedAt` | Index `status + createdAt`; unique deduplication key where needed |

### 5.1 Relationships and security

```mermaid
erDiagram
  WORKSPACES ||--o{ PROJECTS : contains
  PROJECTS ||--o| GITHUB_PROJECT_CONNECTIONS : optionally_connects
  GITHUB_INSTALLATIONS ||--o{ GITHUB_PROJECT_CONNECTIONS : authorizes
  PROJECTS ||--o{ TASKS : contains
  TASKS ||--o{ GITHUB_PULL_REQUEST_LINKS : links
  GITHUB_PROJECT_CONNECTIONS ||--o{ GITHUB_WEBHOOK_DELIVERIES : receives
```

The existing `workspaces`, `projects`, and `tasks` remain the source of permission checks. `workspaceId` on an integration record is a convenient scope key but must remain consistent with the parent project. Create/update integrations only after checking the current project's authorization and repository access.

### 5.2 Data retention

Define a limited retention period for full or minimal event payloads and detailed error data. Keep only what is necessary to diagnose delivery failures and avoid storing GitHub secrets, installation access tokens, or source code. If encrypted user authorization credentials are required, store them securely outside ordinary application documents wherever possible; document rotation and revocation.

---

## 6. Proposed Stage 3 REST API additions

Keep the existing `/api/v1` prefix and its JSON/error conventions. The routes below **extend**, but do not change, the previously approved Stage 1/2 contracts. Final request/response schema IDs should be documented before coding M24.

| Method | Route (under `/api/v1`) | Authorization | Purpose |
|---|---|---|---|
| GET | `/integrations/github/setup?projectId=...` | Owner/assigned Manager | Begin verified GitHub App linking; returns setup URL/state |
| GET | `/integrations/github/callback` | Valid signed state and GitHub authorization | Complete verified linking flow; return safely to frontend |
| GET | `/integrations/github/repositories?installationId=...` | Authorized linking session | List accessible repositories |
| GET | `/projects/:projectId/github/connection` | Project reader | View connection status |
| POST | `/projects/:projectId/github/connection` | Owner/assigned Manager + verified installation | Connect a selected repository |
| DELETE | `/projects/:projectId/github/connection` | Owner/assigned Manager | Disconnect repository |
| GET | `/tasks/:taskId/github/pull-requests` | Authorized task reader | List linked PRs |
| POST | `/tasks/:taskId/github/pull-requests` | Authorized project member under task rules | Link an accessible PR |
| DELETE | `/tasks/:taskId/github/pull-requests/:linkId` | Authorized project member under task rules | Unlink PR |
| POST | `/integrations/github/webhook` | Public endpoint; **GitHub HMAC required** | Receive delivery |
| GET | `/projects/:projectId/analytics` | Authorized project reader | Advanced project/sprint statistics |

**Do not** treat `/integrations/github/callback` as evidence of authorization by itself. Its state, GitHub identity/installation authorization, selected project, and expiry must all be validated before a connection can be saved. Use redirects that do not expose sensitive tokens. No DevFlow session cookie or CSRF token is sent to GitHub as a credential.

### 6.1 Response and error rules

- Continue returning `{ "data": ... }` for success and the existing structured error format.
- Return `401` for missing DevFlow authentication, `403` for forbidden actions, `404` for hidden/nonexistent resources, `409` for conflicting links, and `429` or a suitable integration error when external rate limits are reached.
- Return a clear `connection_status` or similar field when a previously linked installation has been revoked.
- Never expose private GitHub installation credentials to the React client.
- Public webhook routes use signature validation instead of normal DevFlow cookie/CSRF authentication; scope the CSRF exemption *only* to this signed webhook endpoint.

---

## 7. M26 — Redis and BullMQ worker design

### 7.1 Why introduce background jobs?

HTTP requests should respond promptly. Work that can be safely completed later should run outside the request handler. Examples within the **approved scope** include GitHub webhook processing, GitHub API synchronization, and existing Stage 2 notification delivery where it currently blocks requests.

### 7.2 Queue structure

Suggested queue names:

- `github-events` — apply previously verified, durable webhook events.
- `github-sync` — reconcile pull-request information.
- `notifications` — move suitable existing notification delivery off the request path.

Each job contains references and small identifiers, not passwords, large private payloads, or API tokens. Workers retrieve the necessary data securely from MongoDB.

### 7.3 Reliability requirements

- Configure bounded retries and exponential backoff for temporary failures; avoid retrying permanent errors forever.
- Make workers idempotent: a retry must not duplicate a notification or overwrite correct PR state.
- Give jobs stable deduplication identifiers where useful, but do not rely solely on a queue job ID for durable business correctness.
- Keep failed-job information and provide a controlled retry method.
- Record events durably before enqueueing and have a reconciliation process for unqueued/unprocessed events.
- Configure Redis persistence, authentication, and an eviction policy compatible with the queue; monitor memory and backlog.
- Implement graceful shutdown and worker health reporting.
- Keep the application useful if Redis is temporarily unavailable: regular project/task CRUD must not depend on the queue. Queue-dependent work can be delayed and recovered.

### 7.4 Testing failure cases

Test worker crashes, Redis restarts, duplicate jobs, network errors, GitHub rate limiting, partial MongoDB updates, job replays, and out-of-order webhooks.

---

## 8. M27 — Performance and scalability design

### 8.1 Measure before optimizing

Take a baseline on a recorded machine/environment and database dataset. Measure:

- API response-time percentiles (p50 and p95), not only averages.
- Requests per second and error rate.
- Database query time and MongoDB `explain` plans.
- Socket.IO connection count and update latency (Stage 2 feature).
- Job queue waiting time, processing duration, and failure/retry count.
- CPU, memory, and Node.js event-loop delay.

Use repeatable load-test scenarios such as **login, list projects, filter tasks, open a Kanban board, fetch dashboards, and apply valid task updates**. Test a realistic mixture of reads and writes. Document simulated user counts, hardware, and rate limits; do not claim production scalability based on a single laptop test.

### 8.2 Optimization order

1. Fix clearly slow database queries and missing indexes.
2. Avoid N+1 reads, oversized payloads, and unnecessarily repeated API calls.
3. Apply correct pagination, field projection, and efficient aggregation.
4. Check frontend request caching and refetch rules.
5. Introduce Redis caching **only** for proven hot read paths and define invalidation rules.
6. Re-test and compare results; keep only improvements supported by data.

If multiple API instances are deployed, review the Stage 2 Socket.IO broadcast/session topology. Add an appropriate cross-instance adapter and connection-routing strategy only if horizontal scaling is actually used and tested.

### 8.3 Suggested acceptance evidence

For at least three key user workflows, provide before/after p50, p95, error rate, throughput, environment, and dataset size. Success is **measurable improvement or a documented explanation of why no change was necessary**, not an invented performance number.

---

## 9. M28 — Advanced analytics design

Use existing Stage 1 tasks and Stage 2 sprints/activity records. Possible approved Stage 3 reports:

- Task completion count by day/week.
- Sprint completion percentage and carryover count.
- Tasks created vs. tasks completed over time.
- Work in progress by status.
- Current workload by assignee, from active assignments.
- Project-level trends and comparisons across date ranges.

Define every metric precisely. Example:

**Sprint completion rate** = number of sprint tasks completed by the sprint end / number of tasks committed when the sprint started × 100. This metric requires either a reliable commitment snapshot in Stage 2 or a documented fallback; **do not pretend the current sprint membership equals the original commitment**.

**Reporting rules:**

- Reuse existing task/sprint access permissions; authorized project members see only accessible project reports.
- Avoid presenting workload metrics as a definitive judgment about developer quality.
- Use MongoDB aggregations and suitable indexes; do not create duplicate counters until the measurements justify them.
- Ensure date boundaries and time zones match the conventions already used in Stage 1/2.
- Empty projects and sprints must show clear zero/empty states.
- Use the approved Studio Light/Studio Dark design language.

---

## 10. Deployment-first infrastructure and M29 — Docker

### 10.1 First-release topology

```mermaid
flowchart TB
  U[Users / browser] -->|DNS lookup| DNS[Existing DNS provider]
  U -->|HTTPS 443 / WSS| C
  subgraph AWS[AWS VPC / public subnet]
    subgraph EC2[EC2 Ubuntu LTS]
      C[Caddy / container] -->|Static files / SPA| F[React dist]
      C -->|/api and /socket.io| A[Express + Socket.IO]
      A -. M26 only .-> R[(Redis)]
      R -. M26 only .-> W[Worker]
    end
  end
  A -->|TLS / authenticated driver| M[(MongoDB Atlas)]
  W -. Future TLS .-> M
  A -->|TLS SMTP| MAIL[Mail provider]
  G[GitHub repository] --> CI[GitHub Actions CI / approved CD]
  CI -->|Versioned images| REG[Container registry]
  REG -->|Pull approved digest| EC2
  CI -->|Authorized deploy| EC2
```

DNS resolves the selected hostname to the public endpoint. Caddy terminates TLS, serves React assets including SPA deep links, and forwards REST requests under /api (including /api/v1 and /api/health) and Socket.IO polling/upgrades under /socket.io to the internal API without stripping prefixes. Browser uses the same origin and secure cookies; Socket.IO upgrades to WSS and reconnects after interruption. Express enforces existing auth, CSRF and RBAC, then accesses Atlas over TLS. Only Caddy publishes ports; API, Redis and worker remain internal. GitHub Actions builds and tests code; the GitHub App integration is a later and independent feature.

Single EC2 is intentionally not highly available: VM failure, reboot or expiration can cause downtime. No Kubernetes, microservices, NAT gateway, paid load balancer or other unnecessary services. Redis/worker absent in v1.0.0; M26 extends the same Compose design.

### 10.2 Linux server design (D1/D3)

| Topic | Practical DevFlow use |
|---|---|
| SSH | Key pair, verify host fingerprint, use unprivileged Ubuntu user; protect private key, disable password/root login after validating alternative access. |
| Files and permissions | Learn pwd, ls, cd, mkdir, cp, mv, chmod, chown; deployment under /opt/devflow, restricted environment files, persistent Caddy data. |
| Processes and services | ps, top, systemctl, journalctl; investigate API/Docker startup and reboot behavior. Docker group membership is root-equivalent; restrict it. |
| Package management | apt update/upgrade and supported security updates; confirm Ubuntu LTS architecture and patch/reboot schedule. |
| Networking | ip, ss, curl, dig; understand loopback, TCP, DNS, routing, private/public IP and TLS. |
| Firewall | Security group plus host firewall; verify actual Docker-published ports because Docker networking can bypass ordinary UFW policy. |
| Resource monitoring | df -h, du, free -h, top, docker stats; rotate logs, inspect disk, memory, CPU and restart counts. |
| Configuration | Environment values injected at runtime; use restricted files, never shell history or logs for secrets. |

Use a local Ubuntu VM on the Mac M2 for D1, before using AWS credits. Run backend with isolated MongoDB test data and local SMTP; practice service troubleshooting. Do not use production data for learning.

### 10.3 Docker design

- Build versioned API image using multi-stage Node 24 builds, lockfiles and production dependencies; build React with Vite and copy dist to Caddy image (or equivalent documented static delivery). Use non-root where practical; restrict file permissions and capabilities. No development server or source bind mounts in production.
- Compose hosts Caddy and API on a private network. Only Caddy maps 80/443; local development may publish loopback ports. Bind API on container interface, not host public port. Compose service DNS replaces localhost between containers.
- Use separate local/production Compose configurations; local permits rapid reload and a transaction-capable replica set or isolated Atlas. CI uses disposable services; staging is local or temporary isolated host, not a permanently paid duplicate machine.
- Keep Caddy certificate/state/config volumes across recreation; MongoDB Atlas holds application data externally. M26 adds Redis persistence and queue-safe settings and worker start command; no unnecessary database container in production.
- Add .dockerignore excluding .env, node_modules, test outputs and Git metadata. Pin supported base versions; tag images with release + commit and record immutable digest. Test clean build, startup, restart, health, shutdown and rollback.
- A container running is not necessarily ready. Probe /api/health for liveness, add readiness for DB connectivity; Compose startup ordering is not continuous health enforcement. Use suitable restart policy and validate reboot recovery; alert on crash loops.
- Mac M2 is ARM64; choose target EC2 ARM64 (Graviton) or AMD64 (x86) after cost/compatibility verification. Build with matching platform or Buildx multi-platform images, test native argon2 and browser/runtime artifacts on target architecture. Do not assume emulated performance equals native.

### 10.4 AWS compute, networking and cost (D3)

Account snapshot supplied on 2026-12-03: active AWS Free Plan, initial USD 100 credit, displayed expiration 2027-06-03; additional learning credits may be available. Not independently checked against account console. Verify actual balance, date, instance/AMI/region eligibility and service restrictions before any provisioning. Credits cover eligible metered usage; they are not perpetual zero-cost resources. Free Plan ends at the earlier of credit exhaustion or six months; AWS documents suspension and a 90-day paid-upgrade recovery window, followed by deletion. Export before expiry; do not rely on recovery or upgrade. Do not enroll in paid services or actions that automatically upgrade the account.

- Compare available Ubuntu LTS eligible instances, e.g. t3/t4g variants if offered in selected region; measure memory (including builds), CPU burst credits, disk and networking. Pick smallest tested adequate instance; build images in CI rather than on tiny VM. Choose a region with acceptable Sri Lanka latency, Atlas proximity and credit-covered availability.
- Use existing/default or simple dedicated VPC, one public subnet, internet gateway and route to internet; instance needs outbound Atlas/SMTP/registry access. Understand subnet CIDR, private address and public IPv4. No NAT gateway. Confirm public IP stability across stop/start; a reserved address may incur costs even idle. Update DNS and Atlas allowlist if IP changes.
- Security group ingress: TCP 22 only administrator's current IP (or a verified eligible secure alternative), TCP 80 for redirect/cert validation and TCP 443 for HTTPS. Keep 3000, 5173, 27017 and 6379 closed. During D4 restrict access to tester/tunnel; never use plaintext real credentials. Restrict outbound where practical without breaking DNS, TLS, Atlas, SMTP and updates.
- Use encrypted EBS root volume, smallest adequate capacity and documented deletion behavior; review snapshots and retention. Use IAM least privilege, MFA, no root access keys; separate human and CI identity. Avoid broad administrator permissions for deployment.
- Use existing DNS/domain or cost-checked subdomain; DNS A record points to stable public endpoint. Verify resolution, certificate issuance/renewal, 80→443 redirects. Do not buy a domain without approval.
- Before launch estimate monthly credit burn = instance hourly rate × running hours + EBS GB-month/snapshots + public IPv4 hours + data transfer + any monitoring/registry/DNS charges. Check regional pricing, burst-credit mode and taxes/eligibility; no assumption that instance, disk or IP is free. Check Atlas, SMTP, registry and domain costs separately (AWS credits need not cover them).
- Check Billing credits/Free Plan dashboard and eligible alerts daily during setup and weekly thereafter. Set a conservative reserve and shutdown/export trigger (e.g. 20% remaining or 30 days before expiry, whichever comes first); do not rely on budgets to stop consumption automatically. Check all regions, stop unused compute (storage/IP may still consume credits), delete unneeded instances/volumes/snapshots/IPs after verified backups. Maintain encrypted off-AWS copies of configuration, data and release metadata. If safe credit coverage cannot be confirmed, pause AWS and continue locally; no paid upgrade.

### 10.5 MongoDB Atlas and recovery

Use Atlas transaction-capable replica set, verify actual free-tier limits, capacity and features. Separate production and development deployments because app explicitly selects devflow_db; test runtime uses devflow_test, never production credentials. Create dedicated least-privilege database user scoped to production DB including required index initialization; separate backup and test users. Store TLS SRV URI as secret, use driver certificate verification, no public wildcard IP access; allow only EC2 stable outbound address and approved temporary maintenance IPs. Reconcile DNS/allowlist on address change.

Test startup, index creation, transactions, timeouts and recovery after a temporary network outage; do not blindly retry non-idempotent writes. Use encrypted, off-AWS logical backups via supported MongoDB tools, quiesce writes for consistent snapshot when oplog/managed snapshots unavailable. Atlas free tier may not include managed backups; optional backup offerings may cost money. Verify restore into a separate transaction-capable deployment, validate users/tasks/sprints/indexes and record restore duration, target RPO/RTO (initial daily backup, target 24h data loss and 2h recovery, verify feasibility). Keep limited retention, protect credentials, remove test copies safely. Never restore over live data without explicit approval and rollback plan.

---

## 11. M30 — CI/CD pipeline

### 11.1 Continuous Integration (CI)

On each pull request, run independent checks where possible:

1. Install dependencies from a locked dependency file.
2. Frontend lint and applicable format checks; backend has no lint script today, document or add one separately when needed.
3. TypeScript type checks.
4. Unit tests.
5. Integration tests using isolated test services.
6. Frontend and backend build.
7. Selected security/dependency checks.
8. Optional targeted E2E tests against a test environment.

Require successful checks before merging protected branches. Use least-privilege `GITHUB_TOKEN` permissions, pin third-party actions to verified commit SHAs, and avoid running untrusted pull-request code with production secrets.

### 11.2 Continuous Delivery / Deployment (CD)

For an approved branch or release tag:

1. Reuse the tested build artifact or produce a versioned image.
2. Deploy to staging.
3. Run health checks and smoke tests, including login, password reset, task management and Socket.IO; add GitHub/worker health after M24–M26.
4. Require an explicit production approval gate where available.
5. Deploy the versioned artifact to production.
6. Verify post-deploy health, metrics, and error rate.
7. Roll back to the previous known-good image/release when necessary.

AWS EC2 is selected. Build once, publish to a cost-checked registry (e.g. GHCR subject to quota), deploy the same immutable digests from reviewed release tag. Separate untrusted PR CI from release CD; no production secrets in PR jobs. Prefer GitHub environment approval if available; otherwise explicit manually authorized release job restricted to reviewed tag/commit. Use narrowly scoped registry credentials and a dedicated deploy identity; AWS OIDC if AWS API access is needed, otherwise restricted SSH with verified host key or eligible secure remote management. Do not open SSH to the world for dynamic runner IPs; choose a verified secure path or manual approved deployment until it exists. Store production secrets on server with restrictive permissions; never upload env files as artifacts. Use isolated staging rehearsal and record smoke results. If health fails, stop rollout, restore previous paired frontend/API digests and config; use compatible data changes or rehearsed restore with write freeze and reconciliation.

Actual commands: npm ci under each app; backend typecheck, build, test, test:db; frontend build (includes TypeScript), lint; backend test:e2e using Playwright Chromium. Test against isolated MongoDB replica set and temporary SMTP; Redis only after M26. Track CI quotas and artifact retention. No paid CI service required.

### 11.3 Release lifecycle

Use feature branches and reviewed PRs to main. Record commit, lockfile versions, image digests and configuration revision. First stable cloud release is v1.0.0 (Stage 1 + 2), subject to D7 gates; existing historical tags remain untouched. Verify tag availability locally and remotely; deploy the reviewed candidate SHA and record its immutable digests, then create the annotated stable tag on that exact SHA only after successful production verification. Never rebuild different artifacts for the stable tag. Align app package versions at actual release time, not in this documentation update. Future compatible features use 1.x minor increments and fixes use patch increments (e.g. v1.1.0 GitHub integration, only if actually shipped); breaking contracts require major version review. Build/test → staging → approval → deploy paired images → smoke/monitor → stable tag and release notes on success, or rollback on failure. Record known limitations, test evidence and restore/rollback runbook. Never silently retag an existing release.

---

## 12. M31 — Monitoring, operations, and security

M31 part 1 (D4–D5) establishes deployment, security and basic observation; part 2 (D7) verifies release; remaining integration/queue monitoring and Stage 3 acceptance follow M28. Monitor current services only until new ones exist.

### 12.1 Observability

Implement:

- Structured logs with timestamp, level, service, request/correlation ID, route, safe error code, and latency.
- Liveness and readiness checks: API running is different from API ready to serve real requests.
- Application metrics: request latency/error rates, active real-time connections, queue backlog, job failures, webhook processing age, database availability.
- Traces for selected expensive paths if worthwhile; OpenTelemetry can be used but is not mandatory to meet the concept.
- Error reporting and alerts for failures affecting user workflows.

**Never log:** passwords, session cookies, CSRF values, GitHub App private keys/tokens, raw reset links, or complete private payloads.

Start with Caddy and Docker logs (bounded rotation), API latency/error rate and safe correlation IDs, EC2 CPU/status metrics, host memory/disk, Atlas dashboard and external HTTPS probe if free/eligible. Set practical thresholds (e.g. disk >80%, persistent health failures), send alerts to operator via a verified cost-checked channel; rehearse alert and recovery. No paid log ingestion by default. Document severity, owner, response and evidence; redact personal content.

### 12.2 Security review

Verify:

- Existing session, CSRF, rate-limit, RBAC, and workspace-isolation controls still pass.
- GitHub App permissions are minimal and revoked installations stop working.
- Webhook raw-body signatures, IDs, and event routing are validated.
- GitHub API requests target documented trusted hosts and reject unsafe redirects/SSRF-style inputs.
- The API, worker, MongoDB, and Redis use appropriate networking, encryption, and secret rotation.
- Container dependencies and CI actions are reviewed and kept current.
- Backups and at least one restore rehearsal are documented.

Caddy proxy must preserve paths and WebSocket upgrade behavior; verify Express trust-proxy configuration limited to the actual trusted hop so rate limiting uses correct client IP without trusting spoofed forwarded headers. Require secure HttpOnly session cookie, same-site policy and CSRF checks; verify Origin restrictions and cross-workspace denial. Check TLS renewal, SMTP TLS and password reset, no secrets in images, no direct API reachability. Update OS/images on a tested schedule. Rotate secrets with documented session impact.

### 12.3 First release checklist (D7)

- [ ] Full Stage 1/2 tests pass; HTTPS login/reset, CSRF, workspace permissions, Kanban/sprints/comments/notifications and two-client realtime verified.
- [ ] Health, logs, alerts, encrypted backup and isolated restore, restart and rollback verified.
- [ ] Cost reserve, expiration and exit plan confirmed; versioned images and v1.0.0 tag/release notes ready.

### 12.4 Final Stage 3 release checklist (after M28)

- [ ] CI and smoke tests pass.
- [ ] Project and task workflows still pass.
- [ ] Stage 2 live updates, notifications, sprints, and dependencies pass.
- [ ] GitHub install/connect/link and webhook flows pass.
- [ ] Webhook duplicates/replays do not cause repeated effects.
- [ ] Worker can recover jobs after a restart.
- [ ] HTTPS, secret handling, backups, and monitoring are confirmed.
- [ ] Rollback plan tested.
- [ ] Deployment and incident-response instructions written.
- [ ] Stage 3 tag/release notes created with actual measured results.

---

## 13. Quality targets and test matrix

These are **proposed engineering acceptance checks**, not promises of a specific traffic capacity.

| Area | Test | Passing evidence |
|---|---|---|
| GitHub linking | Unauthorized DevFlow member tries to connect repo | Denied; existing RBAC intact |
| GitHub authorization | Forged installation/repository ID or callback state | Rejected; no connection stored |
| GitHub revocation | App removed or repository access removed | Connection marked unavailable, no unauthorized sync |
| Webhook security | Invalid/missing HMAC signature | Rejected before processing |
| Webhook reliability | Same GitHub delivery sent twice | Single effective update |
| Webhook ordering | Old event follows new event | Current authoritative state preserved |
| Queue recovery | Worker or Redis restarted | Accepted durable events eventually recover |
| Performance | Repeatable tests before/after | Document p95, throughput, errors, environment |
| Analytics | Test known task/sprint dataset | Accurate results and boundary handling |
| Docker | Fresh clean environment | Full stack starts with documented instructions |
| CI | Open PR with intentionally broken test | CI fails and blocks merge as configured |
| CD | Fault injected after deployment | Health checks detect it; rollback documented |
| Security | Cross-workspace requests | Denied across new and existing endpoints |
| Monitoring | Simulated job/webhook failure | Error identifiable by request/delivery/job ID |

### 13.1 Suggested test tools

Reuse existing Vitest, Supertest, and Playwright. Add a repeatable load-testing tool (for example, k6) only for M27. Prefer Testcontainers or isolated CI service containers for Redis and MongoDB integration tests. Mock GitHub responses in most tests; keep a small separate end-to-end test using a dedicated GitHub test installation.

---

## 14. Engineering trade-offs and interview preparation

| Decision | Why chosen | Alternative/trade-off |
|---|---|---|
| GitHub App | Scoped repository access and webhook integration | User PATs are simpler initially but harder to manage securely |
| Modular monolith | Keeps existing code and mental model | Microservices would add deployment/network complexity |
| Durable webhook delivery record | Enables retries and deduplication | Queue-only intake risks lost work when enqueue fails |
| BullMQ worker | Retries and separates slow work from HTTP | Direct processing simpler but harms responsiveness/recovery |
| Cache only after profiling | Prevents invalidation complexity without benefit | Cache-everything creates stale data risk |
| Derived analytics | Consistent with actual tasks and sprints | Precomputed counters are faster but harder to keep correct |
| Docker/Compose | Reproducible multi-process setup | Manual machine setup is more fragile |
| CI/CD approval gates | Reduces unsafe production deployments | Fully automatic deployment may be faster but riskier |

You should be able to explain **why** each choice was made, how it fails, how it recovers, what it costs, and which measurements support it.

---

## 15. Decisions to confirm at implementation time

These do **not** change the approved Stage 3 product scope:

1. Actual Stage 2 architecture and naming after repository audit.
2. GitHub App setup/authorization callback details and minimum permissions, based on current GitHub APIs.
3. AWS region, eligible instance/architecture, DNS hostname and stable public address, SMTP provider, secure CI deploy path, Atlas tier/backup capacity; Redis service only at M26.
4. Performance test dataset, hardware, and measurable service objectives.
5. Monitoring provider (or self-hosted approach) and data retention policies.
6. A precise policy for how historical PR links appear after a repository disconnect.

Record choices in short Architecture Decision Records (ADRs), with reasons and alternatives.

---

## 16. Official technical references

Deployment references (review live eligibility/quotas at implementation):
- AWS Free Plan: https://aws.amazon.com/free/free-tier-faqs/
- EC2 eligibility: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html
- Billing: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html
- Ubuntu server: https://ubuntu.com/server/docs
- Caddy HTTPS: https://caddyserver.com/docs/automatic-https
- Caddy proxy: https://caddyserver.com/docs/caddyfile/directives/reverse_proxy
- Atlas IP access: https://www.mongodb.com/docs/atlas/security/add-ip-address-to-list/
- Atlas limits: https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/
- Docker multi-platform: https://docs.docker.com/build/building/multi-platform/
- GitHub Actions: https://docs.github.com/en/actions

Existing feature references:

- GitHub Apps and installation authentication: https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation
- GitHub App permissions: https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app
- GitHub webhook signature validation: https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries
- GitHub webhook best practices: https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks
- BullMQ idempotent jobs: https://docs.bullmq.io/patterns/idempotent-jobs
- BullMQ production guidance: https://docs.bullmq.io/guide/going-to-production
- Docker Compose: https://docs.docker.com/compose/
- GitHub Actions security: https://docs.github.com/en/actions/how-tos/secure-your-work
- OpenTelemetry for JavaScript: https://opentelemetry.io/docs/languages/js/

---

**Document status:** Deployment-first revision; implementation and provisioning remain separate future tasks. See the companion milestone plan for gates and learning tasks.

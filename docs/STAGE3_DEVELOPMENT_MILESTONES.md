# DevFlow — Stage 3 Development Milestone Plan (M24–M31)

**Project:** DevFlow  
**Document:** Stage 3 Implementation and Learning Plan  
**Version:** 1.1 — Deployment-first revision
**Date:** 2026-12-03
**Status:** Deployment-first order approved; detailed implementation decisions pending
**Starting point:** Stage 2 complete  
**Source of truth:** Approved Stage 1/2 designs and `STAGE3_TECHNICAL_DESIGN.md`  
**Development approach:** You write the code; AI is a teacher, reviewer, and hint provider.

---

## 1. Goal

Stage 1 built DevFlow. Stage 2 made it collaborative. **Stage 3 will make it integration-ready and operable in production.** Do not restart the project, replace the stack, or rewrite completed Stage 2 modules without a measured reason.

### 1.1 Milestone map

| Milestone | Goal | Main outputs | Prerequisite |
|---|---|---|---|
| M24 | GitHub integration | Verified GitHub App connection and PR links | D7 / v1.0.0 |
| M25 | Webhook ingestion | Secure, deduplicated GitHub event updates | M24 |
| M26 | Background processing | Redis, BullMQ, recoverable workers | M25 |
| M27 | Performance | Load-test evidence and targeted improvements | M26 |
| M28 | Advanced analytics | Accurate sprint/task trend reports | M27 |
| M29 | Docker | D2: app containers; extend for worker/Redis at M26 | D1 |
| M30 | CI/CD | D6: automated verification and controlled deployment | D5 |
| M31 | Production release | D4/D5 manual deployment, D7 stable release, final operational improvements | D3; D6 for D7; M28 for final review |

**Execution order:** D0 → D1 → D2 (M29) → D3 → D4 (M31 part 1) → D5 → D6 (M30) → D7 (M31 part 2, v1.0.0) → M24 → M25 → M26 → M27 → M28 → remaining M31. Extend M29/M30 when new services appear; do not repeat completed work. IDs M24–M31 are Stage 3 identifiers; the existing Stage 2 guide also uses M24–M27, so qualify references by stage. Stage 1/2 scope and documentation are unchanged.

### 1.2 Rules for independent learning

1. Read the relevant section of the technical design and existing implementation first.
2. Find the official documentation for the technology you will use.
3. Write a short plan of your own before coding.
4. Build the smallest working vertical slice, then expand it.
5. Write automated tests, including failure cases.
6. Compare the implementation to the approved API/database/business rules.
7. Record one design decision and one thing you learned.
8. Commit the working change to Git.
9. Ask AI for an explanation, hint, or review—not an entire replacement feature.

**AI-review prompt template:** “Review my implementation against `docs/STAGE3_TECHNICAL_DESIGN.md`, this milestone, and existing approved rules. Identify correctness, security, and maintainability issues. Do not implement the feature for me. Give hints and references first.”

---

## 2. DevFlow v1.0.0 Deployment Track — before M24

All checklists are future implementation tasks, not completed work. Follow the companion technical design sections 10–12. First release is a stable Stage 1/2 deployment, not Stage 3 completion. Work locally before spending credits; no real production data in tests.

### D0 — Stage 2 Baseline Verification

**Objective:** Establish a recoverable, tested Stage 2 baseline.

**Prerequisites and dependencies:** Clean checkout, Node 24, both lockfiles and isolated transaction-capable MongoDB.

**Technologies and theory to learn:** Git, TypeScript, Vitest, Supertest, Playwright; regression testing, dependency inventory and reproducibility.

**Practical implementation checklist:**

- [ ] Record exact commit, existing tags (including v1.0.0-mvp), Node/npm versions and dependency versions; review README, STAGE2_RELEASE.md and prior evidence.
- [ ] Review both .env.example files and server entrypoint; identify localhost binding, required .env startup, explicit devflow_db name, SMTP and Socket.IO proxy paths.
- [ ] Install locked dependencies with npm ci in each app; run backend typecheck/build/test, frontend build/lint, backend test:db and test:e2e with isolated DB and Chromium; record commands and results.
- [ ] Rehearse registration/login/reset, invitations, RBAC, tasks/boards, sprint, comments, dependencies, filters, dashboard, conflict protection, notifications and two-browser realtime.
- [ ] Inventory only actual dependencies; record that deadline scan is in API and no current Redis/worker is required; list known deployment blockers and owners.
- [ ] Record recoverable snapshot/commit and independently verify backup of any existing data; do not move historical tags.

**Security and cost:** No production URI in CI/test; verify no secrets in outputs. No AWS needed.

**Testing procedure:** Repeat from fresh checkout, check health via /api/health, confirm no test touches production; compare prior release evidence to fresh results.

**Expected result and completion criteria:** Baseline report with commit, versions, pass/fail counts, issues and rollback reference. Done when all release-blocking failures have fixes or an explicitly approved resolution.

**Interview questions:** What is regression testing? Why use npm ci? Why does a URI database suffix not isolate this app? Why is a static health endpoint insufficient?

### D1 — Linux Fundamentals

**Objective:** Run and troubleshoot DevFlow backend on Ubuntu before deploying containers.

**Prerequisites and dependencies:** D0; local Ubuntu LTS VM on Mac M2 using ARM64 image.

**Technologies and theory to learn:** Ubuntu, SSH, apt, filesystem, Linux users, process management, TCP/IP, DNS, logs and permissions; privilege separation and services.

**Practical implementation checklist:**

- [ ] Create local VM; identify its IP and architecture; establish key-based SSH and verify fingerprint.
- [ ] Practice pwd, ls, cd, mkdir, chmod, chown and file ownership; compare normal user and sudo.
- [ ] Install supported Node 24 and Git; clone baseline, configure protected local .env and isolated MongoDB/SMTP.
- [ ] Run backend manually, inspect process with ps/top, listening port with ss, health using curl locally and SSH tunnel from Mac.
- [ ] Practice systemctl/journalctl with a local service and controlled restart; use df/free to inspect resource consumption.
- [ ] Practice apt security updates, firewall rules and network diagnosis with ip/dig; document errors and fixes.

**Security and cost:** Keep VM private; no public backend/DB ports, passwords or credentials in shell history. Local VM avoids credit burn.

**Testing procedure:** Stop/start process and reboot VM; verify SSH, API health and logs; demonstrate diagnosing a closed port and permission error.

**Expected result and completion criteria:** Linux command notes plus working backend on VM. Done when you can independently connect, start, inspect and troubleshoot the service.

**Interview questions:** What is SSH? What is a process vs service? How do chmod and chown differ? Why are loopback and private IP different?

### D2 — Docker Containerization (M29)

**Objective:** Build reproducible Stage 1/2 containers locally.

**Prerequisites and dependencies:** D1; Node 24 lockfiles, target platform chosen provisionally; Docker Engine/Desktop and Compose.

**Technologies and theory to learn:** Docker images, containers, Dockerfiles, multi-stage layers, volumes, networks, service DNS, health checks and restart policies; ARM64/AMD64.

**Practical implementation checklist:**

- [ ] Study image build/run/inspect/logs/exec and Compose lifecycle; choose Caddy static-server image for React dist and API image.
- [ ] Plan a configurable internal API bind address (current 127.0.0.1 cannot be reached from separate Caddy container), and start command compatible with runtime env injection; preserve local behavior.
- [ ] Create multi-stage builds with lockfiles, non-root where practical and .dockerignore; exclude secrets and host node_modules (native argon2).
- [ ] Define local and production Compose mapping; publish only proxy in production, internal API network, persistent Caddy state; use disposable replica set or isolated Atlas for local testing.
- [ ] Add liveness/readiness and restart behavior, check native architecture; tag test images by commit and record digest.
- [ ] Document fresh checkout build/start/stop/logs/test/cleanup; reserve worker/Redis changes for M26.

**Security and cost:** No DB/Redis host public mapping; no real credentials in image layers; audit dependencies and target architecture; local builds avoid AWS usage.

**Testing procedure:** Fresh build/start; test full D0 workflows including deep links, REST, Socket.IO, password reset and restart; inspect images and network from host; check memory.

**Expected result and completion criteria:** Working Compose on Mac/Ubuntu, verified matching target image architecture and documentation. Done when reproducible from clean checkout and persists required state/reconnects after restart.

**Interview questions:** Image vs container? Why multi-stage builds? Why does localhost fail across containers? Volume vs bind mount? What is readiness?

### D3 — AWS Infrastructure Setup

**Objective:** Prepare one secure, credit-covered Ubuntu EC2 host.

**Prerequisites and dependencies:** D2; active Free Plan explicitly verified, region/AMI/instance eligible, credit estimate accepted.

**Technologies and theory to learn:** AWS EC2, VPC, public subnet, internet gateway, routes, security groups, EBS, IAM, DNS and IP addressing; defense in depth and least privilege.

**Practical implementation checklist:**

- [ ] Read AWS Free Plan FAQ; confirm actual remaining credits and expiry; supplied snapshot initial USD 100, June 3 2027, not live verified.
- [ ] Compare eligible ARM64/AMD64 instance, Ubuntu LTS AMI, region and memory; estimate instance hours, EBS, IPv4, transfer, snapshots and other costs. Check SMTP/Atlas/domain/registry separately.
- [ ] Set monitoring and reserve/exit triggers (20% remaining or 30 days before expiry); avoid account upgrade and paid-only actions. If uncertain, stop before launch.
- [ ] Choose simple public subnet with internet gateway and route, no NAT gateway/LB; configure encrypted EBS and SSH key.
- [ ] Create security group with SSH only administrator IP; initially restrict test access; open 80/443 only when required. Never permit 3000/5173/27017/6379 publicly.
- [ ] Launch eligible host, verify fingerprint, SSH, OS/CPU/disk/memory, update packages and configure host firewall; record stable address decision and verify cost/eligibility.

**Security and cost:** Use MFA and scoped IAM; protect key; Docker port exposure can bypass UFW. Review AWS Billing daily during setup, weekly after. No automatic upgrade; backup outside AWS before credits/date expire.

**Testing procedure:** Confirm SSH from allowed IP, denied from disallowed source where practical, outbound DNS/TLS and intended ports; verify console shows Free Plan and expected metered usage.

**Expected result and completion criteria:** EC2 inventory, access/network diagram and cost worksheet. Done when secure host is reachable and ongoing credit coverage is verified.

**Interview questions:** What is a VPC? Security group vs firewall? Public vs private subnet? Why can EBS/IP still consume credits after stopping EC2?

### D4 — Manual Cloud Deployment (M31, Part 1)

**Objective:** Deploy the current containers manually to AWS and validate the remote app.

**Prerequisites and dependencies:** D3; target images from D2; isolated production Atlas deployment and SMTP choice.

**Technologies and theory to learn:** Docker Engine on Ubuntu, Compose, Caddy, MongoDB Atlas TLS, runtime config, reverse proxies, HTTP and WebSocket routing.

**Practical implementation checklist:**

- [ ] Install official Docker Engine and Compose plugin; ensure deploy directory and secrets protected; verify version/architecture.
- [ ] Create dedicated Atlas production database user and IP access list for EC2 stable outbound address; verify transactions and indexes; separate nonproduction DB deployments.
- [ ] Configure production runtime env (MONGODB_URI, CSRF_SECRET, APP_ORIGINS, PASSWORD_RESET_ORIGIN, SMTP_HOST/PORT/MAIL_FROM and paired credentials); use exact HTTPS origin for production.
- [ ] Pull verified tagged images; start Compose; proxy /api and /socket.io unchanged; serve built React with SPA fallback.
- [ ] Before public TLS is ready, use SSH tunnel or restricted isolated test setup with disposable nonproduction credentials; do not expose real auth over HTTP.
- [ ] Inspect logs and health, test REST and Socket.IO polling/upgrades through proxy; verify internal port not public. Record deployment commands and previous image/config versions.

**Security and cost:** Never expose Atlas wildcard IP or credentials in images; restrict access; verify SMTP TLS/port availability and cost; no Redis until M26.

**Testing procedure:** Test health, deep-link refresh, two-client realtime and restart; verify Atlas connections and firewall; repeat secure authentication after D5.

**Expected result and completion criteria:** Manual remote deployment with documented rollback inventory. Done when app connectivity and proxy routing validated without exposing production credentials.

**Interview questions:** What is a reverse proxy? Why use TLS for Atlas? How do WebSockets differ from HTTP? Why use runtime secrets?

### D5 — HTTPS, Security, and Reliability

**Objective:** Secure and observe the running application; establish recoverability.

**Prerequisites and dependencies:** D4; selected cost-approved DNS hostname, access to DNS, TLS-capable mail provider.

**Technologies and theory to learn:** DNS, HTTPS/TLS, certificates, secure cookies, CSRF, proxy trust, health monitoring, backups, RPO/RTO and incident response.

**Practical implementation checklist:**

- [ ] Point DNS record to selected public address; verify resolution and Caddy certificate issuance, renewal persistence and HTTP redirect.
- [ ] Set production mode, exact origins and secure session cookies; check trusted proxy hop and correct IP-based rate limits; reject spoofed forwarded headers.
- [ ] Test login, CSRF rejection, cross-workspace authorization failure, reset email link delivery and Socket.IO auth/reconnect over HTTPS.
- [ ] Verify readiness checks include DB reachability, liveness remains distinct; configure bounded logs and metrics (CPU, disk, memory, errors, health, Atlas), choose cost-checked alert channel.
- [ ] Create encrypted consistent backup to off-AWS storage; rehearse restore to separate DB and validate data/indexes, measure duration; document initial RPO 24h/RTO 2h targets or justified alternatives.
- [ ] Reboot VM and verify restart/cert state; test failed health alert, recover from broken config in isolated staging and rotate secrets safely.

**Security and cost:** 80/443 only public, SSH restricted; no secrets or private content in logs; review Atlas backup limitations and avoid paid backup subscription without approval.

**Testing procedure:** Check valid cert, HTTPS redirect, browser cookie flags, unauthorized API responses, no direct API port, two-client WSS, successful reset mail, restore and alert evidence.

**Expected result and completion criteria:** Secure HTTPS deployment and basic operations runbook. Done when all security and recovery tests pass and no unresolved release blocker remains.

**Interview questions:** What is DNS? TLS vs HTTPS? Why HttpOnly/Secure cookies and CSRF? Liveness vs readiness? RPO vs RTO?

### D6 — CI/CD Pipeline (M30)

**Objective:** Automate repeatable verification and approved deployments.

**Prerequisites and dependencies:** D5, isolated staging/test services and verified secure deployment path.

**Technologies and theory to learn:** GitHub Actions, runners, workflow jobs, artifacts, image registries, least privilege, OIDC/SSH and deployment approvals; CI vs CD and immutable artifacts.

**Practical implementation checklist:**

- [ ] Create PR CI using npm ci, backend typecheck/build/unit/DB tests, frontend build/lint and Playwright E2E; backend lint not currently available, document or add separately.
- [ ] Use isolated transaction-capable DB and temporary SMTP; no production credentials in PR; add failure-case checks and dependency/image review.
- [ ] Pin reviewed actions by SHA; minimize GITHUB_TOKEN, separate release secrets and require protected reviewed commit/tag deployment.
- [ ] Build image once for target architecture; publish versioned artifact/digest to cost-checked registry; verify pull and record digests.
- [ ] Set explicit approval (GitHub environment if supported or reviewed manual release dispatch). Prefer AWS OIDC for AWS APIs or verified restricted SSH/eligible management path; never widen SSH for dynamic runners.
- [ ] Deploy same images to isolated staging (local or temporary host), smoke test, verify production deployment procedure without publishing a stable release yet; rehearse failed deployment and previous paired-digest rollback in staging.

**Security and cost:** Check Actions/registry quotas and retention; no paid CI services or persistent duplicate EC2; protect host key and credentials. If secure automated deployment blocked, keep manual gate and resolve before marking D6 complete.

**Testing procedure:** Failing tests block release; untrusted PR cannot obtain secrets; same digest is promoted without rebuilding (production promotion verified at D7); simulate failed smoke and validate rollback/recovery.

**Expected result and completion criteria:** Working CI/CD with run logs, approval evidence and documented rollback. Done when checks are mandatory and approved releases can deploy repeatably without secret leakage.

**Interview questions:** CI vs continuous delivery? What is an immutable artifact? Why pin actions? When use OIDC? How would you roll back?

### D7 — DevFlow v1.0.0 Release (M31, Part 2)

**Objective:** Release the tested Stage 1/2 app as first stable cloud version.

**Prerequisites and dependencies:** D0–D6 gates passed, no release-blocking security or cost concerns.

**Technologies and theory to learn:** Semantic versioning, Git tags, release notes, smoke testing, operational readiness and incident response.

**Practical implementation checklist:**

- [ ] Review actual commit and package versions; run full regression suite against isolated services; verify all Stage 1/2 acceptance scenarios.
- [ ] Verify deployed HTTPS, API health/readiness, login/reset, boards/sprints, permissions, notifications and two-user Socket.IO; verify monitoring alerts and backup/restore evidence.
- [ ] Confirm credits, expiry, reserve and off-AWS exit plan; document single-host downtime and known limitations (no GitHub integration/worker/advanced analytics yet).
- [ ] Confirm v1.0.0 tag is unused locally/remotely; preserve v1.0.0-mvp and historical Stage 2 tags. Approve exact release commit; align app versions during implementation.
- [ ] Deploy the approved release candidate commit and immutable images through D6, run production smoke and observe metrics; roll back if gate fails. After successful verification, create annotated v1.0.0 tag on that exact commit and associate it with those same image digests.
- [ ] Publish release notes, operations and rollback instructions, record tag/commit/image digests and actual test evidence.

**Security and cost:** Do not mark production-ready just because page opens; no paid upgrade; preserve backups and do not tag a failed release.

**Testing procedure:** Full CI plus production smoke, restart, restore and previously rehearsed rollback; verify final remote tag maps to approved SHA.

**Expected result and completion criteria:** DevFlow v1.0.0 release record with evidence. Done when release is healthy, secure, recoverable, cost-covered and documented; M24 can begin.

**Interview questions:** What is semantic versioning? Tag vs branch vs image digest? What is a release gate? How do you recover from a bad release?

### D0 verification command reference (run later, from repository root)

| Purpose | Command |
|---|---|
| Install dependencies | `npm --prefix backend ci`; `npm --prefix frontend ci` |
| TypeScript and build | `npm --prefix backend run typecheck`; `npm --prefix backend run build`; `npm --prefix frontend run build` |
| Frontend lint | `npm --prefix frontend run lint` |
| Unit tests | `npm --prefix backend test` |
| Database tests | `npm --prefix backend run test:db` |
| Browser setup and tests | `npm --prefix backend exec -- playwright install --only-shell chromium`; `npm --prefix backend run test:e2e` |

Before running DB/E2E checks, follow the README and Stage 2 release instructions to configure a disposable transaction-capable MongoDB deployment and separate test credentials. These commands were identified from the repository; they were not run during the documentation revision.

### Learning references

- [Ubuntu Server](https://ubuntu.com/server/docs) — D1/D3 Linux, SSH, services.
- [Docker Compose](https://docs.docker.com/compose/) and [multi-platform builds](https://docs.docker.com/build/building/multi-platform/) — D2.
- [AWS Free Plan FAQ](https://aws.amazon.com/free/free-tier-faqs/) and [EC2 eligibility](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html) — D3; credits and expiry must be checked before provisioning.
- [Caddy reverse proxy](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy), [automatic HTTPS](https://caddyserver.com/docs/automatic-https), [Atlas IP access](https://www.mongodb.com/docs/atlas/security/add-ip-address-to-list/) — D4/D5.
- [GitHub Actions](https://docs.github.com/en/actions) — D6/D7; see technical design for release and security decisions.

---

## After v1.0.0 — remaining feature milestones

Use the D6 release process for every subsequent 1.x release. Minor versions add compatible functionality, patch versions fix defects; assign versions based on actual shipped changes. Keep feature branches, approved commit, tag, paired image digests and rollback evidence. The historical Stage 2 milestone IDs are unchanged.

# M24 — GitHub Integration

## Objective

Allow an authorized workspace Owner or assigned Project Manager to connect a GitHub repository to a DevFlow project, and allow authorized project members to link/view pull requests on tasks.

## Prerequisites

- D7 complete: v1.0.0 released with Stage 2 baseline and deployment gates passed.
- Understand current DevFlow authentication, workspace/project RBAC, and task-detail UI.
- Read GitHub's current GitHub Apps documentation.

## Learn first

- REST APIs and status codes; external API pagination and rate limits.
- GitHub Apps vs. OAuth Apps vs. personal access tokens.
- App installations, permissions, and short-lived installation tokens.
- OAuth/state validation where needed for the user authorization flow.
- Adapter Pattern and the principle of least privilege.

## Coding tasks

### Part A — Plan and configure

- [ ] Create a separate development GitHub App (do not use real production credentials locally).
- [ ] Choose only needed repository metadata and pull-request read permissions.
- [ ] Decide on and document the verified installation/user-linking flow.
- [ ] List the repository and task linking use cases and their permissions.
- [ ] Define safe environment variables and update `.env.example`.

### Part B — Database and backend

- [ ] Define installation metadata and project connection schemas.
- [ ] Define the pull-request linking schema with unique constraints.
- [ ] Implement a GitHub API adapter behind a small interface.
- [ ] Implement server-side installation token creation and expiration handling.
- [ ] Verify callback state and the user's right to connect selected repositories.
- [ ] Add service checks: authorized DevFlow project, verified installation, valid repository.
- [ ] Implement connect, view status, list accessible repositories, and disconnect operations.
- [ ] Implement task-to-pull-request linking/unlinking and PR reading.
- [ ] Handle missing/revoked permissions and GitHub rate limits safely.

### Part C — Frontend

- [ ] Add **Project Settings → GitHub** following `UI_UX_DESIGN.md`.
- [ ] Show connection status, selected repository, and disconnect confirmation.
- [ ] Add a linked pull-requests section to the existing task-details UI.
- [ ] Handle loading, empty, permission-denied, and connection-expired states.
- [ ] Preserve task status approval rules; do not automatically mark Done on merge.

### Part D — Documentation

- [ ] Document GitHub App registration and test installation setup.
- [ ] Record the permission decisions and alternatives in an ADR.
- [ ] Document the new REST contracts and data collections.

## Suggested API coverage

- `GET /integrations/github/setup?projectId=...`
- `GET /integrations/github/callback`
- `GET /integrations/github/repositories?installationId=...`
- `GET/POST/DELETE /projects/:projectId/github/connection`
- `GET/POST /tasks/:taskId/github/pull-requests`
- `DELETE /tasks/:taskId/github/pull-requests/:linkId`

Follow the exact endpoint semantics in the Stage 3 Technical Design; normalize implementation names with existing conventions.

## Tests to write

- [ ] Project Owner/assigned Manager can connect an authorized repository.
- [ ] Developer cannot change a project-level connection without permission.
- [ ] Forged `installationId`, `repositoryId`, or callback state is rejected.
- [ ] GitHub installation revoked/removed produces a safe failure state.
- [ ] Invalid PR number, mismatched repository, and duplicate PR link are rejected.
- [ ] Authorized project member can view linked PR details.
- [ ] Connecting GitHub does not change existing task completion permissions.

## Interview questions

1. Why did you choose a GitHub App instead of asking for a personal access token?
2. What is OAuth state, and what attack does it help prevent?
3. How do installation tokens differ from user tokens?
4. Where did you apply the Adapter Pattern?
5. How do you handle an external API's rate limit or outage?

**Configuration and infrastructure dependencies:** GitHub App development installation, isolated staging and existing API/frontend deployment; no extra cloud service.

**Security and cost:** Use scoped App credentials; keep tokens server-side; check rate limits and costs before enabling external calls.

**Expected result and release verification:** Deploy via M30 only after tests; prove authorized connect/link/disconnect and revocation in staging.

**Done when:** a genuine test installation connects securely to a DevFlow project, tasks can show verified PR links, authorization tests pass, and the feature works without changing Stage 1/2 workflows.

---

# M25 — GitHub Webhooks and Durable Events

## Objective

Receive GitHub events safely and keep already linked pull requests updated without repeatedly polling GitHub.

## Prerequisites

- M24 GitHub App and project/PR linking complete.
- Understand current webhook event/payload structure.

## Learn first

- Webhooks vs. polling.
- HMAC-SHA256 and timing-safe signature comparison.
- Raw HTTP request bodies.
- Event delivery IDs, at-least-once delivery, idempotency.
- Event ordering, duplicate delivery, and eventual consistency.

## Coding tasks

### Part A — Webhook receiver

- [ ] Register only required `pull_request` and necessary installation lifecycle events.
- [ ] Add a dedicated `POST /api/v1/integrations/github/webhook` route.
- [ ] Preserve raw bytes for HMAC verification **before** JSON parsing.
- [ ] Verify the GitHub HMAC signature using `X-Hub-Signature-256`.
- [ ] Apply body-size limits and supported-event/action validation.
- [ ] Validate installation and repository mappings to a DevFlow project.
- [ ] Exempt this signed endpoint only from browser session/CSRF checks; do not open other routes.

### Part B — Durable processing

- [ ] Create `github_webhook_deliveries` with a unique delivery ID.
- [ ] Persist accepted deliveries before replying 2xx.
- [ ] Return 2xx promptly for accepted or duplicate deliveries.
- [ ] Implement a simple processor that updates linked PR state/activity from accepted events.
- [ ] Make updates safe to replay; avoid stale out-of-order state overwrites.
- [ ] Mark processed/failed status and store safe error information.
- [ ] Add a recovery/retry command for durable failed/unprocessed deliveries.
- [ ] Handle installation removal and repository access revocation.

### Part C — Verification

- [ ] Use a dedicated GitHub testing repository and real webhook deliveries.
- [ ] Test open, edit, close, merge, and duplicate deliveries as relevant.
- [ ] Confirm PR state updates correctly in DevFlow.
- [ ] Confirm task completion still requires authorized approval.
- [ ] Document how to test locally using a webhook forwarding setup.

## Tests to write

- [ ] Invalid signature rejected before writes.
- [ ] Missing signature rejected.
- [ ] Duplicate delivery causes one effective update.
- [ ] Old delivery cannot overwrite newer authoritative PR state.
- [ ] Unknown event/action is safely ignored and recorded.
- [ ] Unknown/unlinked installation does not change DevFlow data.
- [ ] Simulated processing failure leaves a recoverable event record.

## Interview questions

1. What is a webhook and how is it different from polling?
2. Why must the raw body be preserved for signature checking?
3. What does idempotency mean in event processing?
4. Why can webhook events arrive twice or out of order?
5. Why should the webhook receiver acknowledge quickly?

**Configuration and infrastructure dependencies:** M24 verified connection; existing Caddy HTTPS /api path, dedicated webhook secret and MongoDB durable receipt index.

**Security and cost:** No public new port or broad CSRF bypass; HMAC raw bytes, safe logging and bounded payload retention.

**Expected result and release verification:** Send valid, duplicate, out-of-order and invalid deliveries in test installation; verify durable receipt, prompt acknowledgement and recovery.

**Done when:** verified real GitHub deliveries update linked PR information reliably, duplicates are harmless, and accepted failures can be retried.

---

# M26 — Redis, BullMQ, and Background Workers

## Objective

Move slow or retryable work out of HTTP request handlers into recoverable background jobs.

## Prerequisites

- M25 durable webhook receipts and processor work.
- Understand async programming, Redis, and Node.js processes.

## Learn first

- Message queues, producers, consumers, workers.
- Redis persistence and memory eviction.
- BullMQ jobs, attempts, retries, backoff, job IDs.
- At-least-once processing, idempotent handlers.
- Outbox/reconciliation patterns and graceful shutdown.

## Coding tasks

### Part A — Infrastructure

- [ ] Configure local Redis securely; do not expose it publicly.
- [ ] Add BullMQ as required by the current package version.
- [ ] Create a separate Node.js worker entry point/process.
- [ ] Implement safe queue and worker connections and shutdown handling.
- [ ] Configure queue names and job identifiers.

### Part B — Move actual work

- [ ] Put verified persisted GitHub webhook processing into `github-events` jobs.
- [ ] Add bounded retries and exponential backoff for temporary GitHub/DB failures.
- [ ] Ensure job handlers read valid state from MongoDB and are replay-safe.
- [ ] Add a recovery scan for webhook records accepted but never queued or still unprocessed.
- [ ] Add a suitable notification job only if existing Stage 2 notification delivery benefits from it.
- [ ] Keep regular project/task operations working during a Redis outage.
- [ ] Log job IDs, delivery IDs, errors, and processing times safely.

### Part C — Tests and operational controls

- [ ] Simulate a worker crash during job execution.
- [ ] Restart Redis and verify recovery behavior.
- [ ] Replay the same job and confirm no duplicate effect.
- [ ] Test GitHub API timeouts and rate limits.
- [ ] Document how to inspect failed jobs and retry them safely.

## Interview questions

1. What is a message queue?
2. Why is a worker process different from an Express route handler?
3. What does at-least-once processing mean?
4. Why should jobs be idempotent?
5. What is exponential backoff?
6. How do you prevent accepted events from being lost between MongoDB and Redis?

**Configuration and infrastructure dependencies:** M25 durable records; extend M29 Compose with Redis/worker and M30 CI/images/health gates; estimate EC2 capacity before rollout.

**Security and cost:** Redis private, authenticated, persistent; no public 6379; check memory/credit cost and stay local if host insufficient.

**Expected result and release verification:** Restart worker and Redis separately; prove queued event recovery and no duplicated notifications; verify existing CRUD remains available.

**Done when:** slow GitHub event processing runs in a worker; temporary failures retry correctly; duplicate jobs are harmless; and acknowledged webhook events can recover after failures.

---

# M27 — Performance Testing and Optimization

## Objective

Use measurements to identify DevFlow bottlenecks and improve the most important ones.

## Prerequisites

- M26 worker and queue integrated.
- All prior functional/security tests still passing.

## Learn first

- Throughput, latency, percentiles (p50/p95/p99), and error rates.
- Load testing vs. stress testing.
- MongoDB indexes, `explain`, slow queries, aggregation.
- Node.js event-loop delay, memory and CPU usage.
- Caching, cache invalidation, and stale data.

## Coding tasks

### Part A — Baseline

- [ ] Select repeatable scenarios: login, list projects, filter tasks, Kanban, dashboard, task updates, notifications.
- [ ] Prepare safe synthetic test data, not production personal data.
- [ ] Choose a test environment and record machine resources.
- [ ] Configure a load-testing tool such as k6.
- [ ] Record p50/p95, requests/sec, error rate, CPU/memory, query times.
- [ ] Record Socket.IO behavior and queue backlog during realistic activity.

### Part B — Diagnose

- [ ] Identify the slowest high-value workflows.
- [ ] Inspect MongoDB execution plans for those workflows.
- [ ] Check unnecessary requests, N+1 queries, oversized JSON, and excessive frontend refetches.
- [ ] Form a performance hypothesis before making each change.

### Part C — Improve and compare

- [ ] Add or adjust indexes only when justified by query patterns.
- [ ] Improve projections, pagination, and aggregation where necessary.
- [ ] Reduce redundant frontend queries.
- [ ] Consider Redis caching only when there is a measured read-heavy bottleneck.
- [ ] If adding cache, define key scope, TTL, invalidation, and workspace isolation.
- [ ] Re-run the same tests and publish before/after measurements.
- [ ] Keep changes only if they improve real outcomes without correctness regressions.

## Tests to write

- [ ] Existing behavior remains correct after optimization.
- [ ] Cache never leaks workspace data if caching is used.
- [ ] Cache invalidation after task update works if caching is used.
- [ ] Load tests show documented baseline and repeatable post-change results.
- [ ] Error rates and authorization checks remain acceptable under tested load.

## Interview questions

1. What is p95 latency and why is it useful?
2. What is a database index and its trade-off?
3. How did you find your slowest operation?
4. Why isn't adding Redis always an improvement?
5. What is cache invalidation?
6. What evidence proves an optimization helped?

**Configuration and infrastructure dependencies:** M26 working; isolated realistic dataset and repeatable test tools, recorded target machine.

**Security and cost:** Avoid load-testing production/Atlas free limits or exhausting credits; mask sensitive data.

**Expected result and release verification:** Compare at least three workflows before/after with p50/p95, throughput, errors and environment; document why any optimization was skipped.

**Done when:** a reproducible performance report exists, significant bottlenecks are addressed or explained, and no reliability/security regressions were introduced.

---

# M28 — Advanced Analytics

## Objective

Add useful project and sprint reports using the existing Stage 2 data.

## Prerequisites

- M27 performance baseline and indexing review complete.
- Existing sprint, task, and activity-history data confirmed.

## Learn first

- MongoDB aggregation pipelines.
- Grouping by date and status.
- Derived metrics vs. stored snapshots.
- Time zones, date boundaries, and historical data accuracy.
- Chart accessibility, misleading comparisons, and empty states.

## Coding tasks

### Part A — Define reports

- [ ] Write precise definitions for completion trend, throughput, work in progress, sprint completion, and carryover.
- [ ] Inspect whether Stage 2 keeps a sprint-start commitment snapshot; if not, document limits rather than inventing history.
- [ ] Decide which date ranges the existing UI needs.
- [ ] Document project access rules for reports.

### Part B — Backend

- [ ] Implement `GET /api/v1/projects/:projectId/analytics` using the existing API conventions.
- [ ] Implement MongoDB aggregations for approved reports.
- [ ] Add necessary indexes based on actual query plans.
- [ ] Handle zero-task/empty-sprint and missing-history cases.
- [ ] Reuse the existing project authorization checks.

### Part C — Frontend

- [ ] Add charts and statistic cards consistent with Studio Light/Studio Dark.
- [ ] Include clear units, date ranges, legends, and accessible alternatives to charts.
- [ ] Display loading/empty/error states.
- [ ] Avoid misleading developer rankings or unsupported conclusions.

## Tests to write

- [ ] Known small dataset produces exactly expected values.
- [ ] Completed/overdue/rollover rules match definitions.
- [ ] Date boundaries and zero-task cases are correct.
- [ ] Unauthorized workspace/project reporting is denied.
- [ ] Performance is acceptable on a large synthetic test dataset.

## Interview questions

1. What is MongoDB aggregation?
2. Why do reporting metrics need precise definitions?
3. What is derived data, and when would you precompute it?
4. How do indexes affect aggregation?
5. Why does missing historical data limit certain metrics?

**Configuration and infrastructure dependencies:** M27 baseline; existing tasks/sprints/activity and approved metric definitions; no new infrastructure by default.

**Security and cost:** Authorize per project, avoid cross-tenant data, consider aggregate query cost and index growth.

**Expected result and release verification:** Compare fixtures to hand-calculated results; test empty, date/time boundaries, permission failures and UI themes.

**Done when:** authorized users can view correct, understandable trend and sprint reports, and every report's calculation is documented and tested.

---

# M29 — Docker and Reproducible Environments (D2 + M26 extension)

D2 includes all initial security, costs, expected results and checks; at M26 verify new internal services, health and target memory budget.

## Objective

Make DevFlow easy to run consistently on different machines and in deployment environments.

## Prerequisites

- D1 complete for initial Docker work; M24–M28 are not initial prerequisites. Extend at M26 as worker/Redis become necessary.
- Understand frontend/API/Atlas startup today; worker and Redis are future services.

## Learn first

- Containers, images, and Dockerfiles.
- Multi-stage builds and `.dockerignore`.
- Docker networks, ports, volumes, and health checks.
- Docker Compose.
- Environment variables and secret management.

## Coding tasks

### Part A — Images

- [ ] Create an API Dockerfile with a production build.
- [ ] At M26 only: create worker image/reusable build with a worker start command.
- [ ] Create the frontend build/delivery image or document the static-hosting approach.
- [ ] Use non-root execution and minimal dependencies where practical.
- [ ] Add `.dockerignore` and verify secrets are not included in images.

### Part B — Compose

- [ ] Define local Compose services for frontend/API and transaction-capable MongoDB setup or managed connection; add worker/Redis during M26.
- [ ] Use internal networks, volumes, and health checks.
- [ ] Keep MongoDB and Redis off the public network.
- [ ] Supply a safe `.env.example`.
- [ ] Document local commands for build/start/stop/logs/test/cleanup.

### Part C — Verify

- [ ] Start from a fresh checkout following only the README.
- [ ] Run existing user workflows and Stage 2 realtime updates.
- [ ] At M26, test one GitHub webhook to worker processing path in a test environment.
- [ ] Restart API/proxy and verify recovery; at M26 repeat for worker/Redis.
- [ ] Check container logs and resource usage.

## Interview questions

1. What is Docker and what problem does it solve?
2. What is the difference between an image and container?
3. What is Docker Compose?
4. Why are volumes useful?
5. Why use multi-stage builds?
6. What is the difference between a container being alive and ready?

**Done when:** a new developer can start a complete development/test environment from the repository documentation, and API/realtime flows work after container restarts (D2); at M26 worker/Redis recovery is also verified.

---

# M30 — CI/CD With GitHub Actions (D6 + later extensions)

D6 includes configuration, tests, cost controls and release gates; extend tests/artifacts for new features without duplicating workflows.

## Objective

Automate checks on code changes and support safe, repeatable deployment.

## Prerequisites

- D5 complete; M29 initial images and environment instructions verified.
- Unit/integration/E2E test commands working locally.

## Learn first

- CI vs. CD vs. continuous deployment.
- GitHub Actions workflows, jobs, runners, artifacts, caching.
- Secrets, environment approvals, and least-privilege tokens.
- Protected branches, pinned action versions, staged rollout and rollback.

## Coding tasks

### Part A — Continuous integration

- [ ] Add a GitHub Actions workflow for pull requests.
- [ ] Use dependency lockfiles and reliable install commands.
- [ ] Run frontend lint, type checks, unit tests, and backend/frontend builds; backend lint not yet scripted.
- [ ] Run integration tests with isolated test database services; add Redis at M26.
- [ ] Add selected Playwright E2E tests where practical.
- [ ] Keep test logs/artifacts useful but free from secrets.
- [ ] Configure branch protection to require passing checks where available.

### Part B — Security

- [ ] Minimize `GITHUB_TOKEN` permissions.
- [ ] Pin third-party actions to reviewed commit SHAs.
- [ ] Protect secrets from workflows triggered by untrusted pull requests.
- [ ] Separate staging and production secrets/environments.
- [ ] Prefer short-lived cloud credentials/OIDC when supported.

### Part C — Deployment

- [ ] Build a versioned artifact or container image.
- [ ] Deploy it to staging first.
- [ ] Run smoke tests: auth, project/task APIs, Socket.IO, password reset; add GitHub integration and worker health as they arrive.
- [ ] Add explicit production approval/branch restrictions.
- [ ] Deploy only an approved build.
- [ ] Create a documented rollback procedure to a previous version.
- [ ] Practice rollback in staging.

## Tests to write/perform

- [ ] An intentionally failing test causes CI failure.
- [ ] An untrusted pull request cannot read production secrets.
- [ ] Passing code produces a reusable artifact/image.
- [ ] Staging smoke tests detect a broken deployment.
- [ ] Rollback restores the previously working version.

## Interview questions

1. What is CI/CD?
2. Why do we test pull requests before merging?
3. What is an artifact?
4. Why should production require an approval gate?
5. What is a rollback strategy?
6. Why pin GitHub Actions and restrict token permissions?

**Done when:** every pull request runs trusted checks, staging deployment is repeatable, and an approved release can be deployed and rolled back without manual guesswork.

---

# M31 — Monitoring, Security Review, and Production Release (D4/D5, D7, final review)

D4/D5/D7 establish first-release operation; the following integration-, webhook- and worker-specific tasks apply after M24–M26. Final completion requires the full acceptance matrix after M28; reuse existing monitoring, backups and runbooks.

## Objective

Deploy DevFlow for intended real users and be able to detect, diagnose, and recover from common failures.

## Prerequisites

- D3 for manual deployment; D6 for first release; M28 for final Stage 3 checks.
- AWS EC2, Caddy, Node API, WebSockets and Atlas; worker/Redis only after M26.

## Learn first

- Structured logging, metrics, traces, and observability.
- Liveness vs. readiness and service-level objectives.
- Secret management and rotation.
- Backup and restore.
- Incident response and rollback.
- Basic production security hardening.

## Coding tasks

### Part A — Monitoring

- [ ] Add safe structured logs to API and workers.
- [ ] Add request/correlation IDs and webhook delivery/job IDs to diagnostics.
- [ ] Expose liveness and readiness checks as appropriate.
- [ ] Collect API latency/errors, queue backlog/failures, and integration health.
- [ ] Monitor Socket.IO connection behavior and database/Redis availability.
- [ ] Create alerts for sustained error rate, failed workers, webhook backlog, and unavailable services.
- [ ] Ensure logs do not contain session tokens, passwords, secrets, or private raw payloads.

### Part B — Security and recovery

- [ ] Re-run Stage 1/2 permission and CSRF regression tests.
- [ ] Verify GitHub App permission scope and webhook signature handling.
- [ ] Check HTTPS/TLS, secure cookies, CORS/origin rules, and reverse-proxy settings.
- [ ] Verify database/Redis access controls and secret management.
- [ ] Review dependency vulnerabilities and container image updates.
- [ ] Configure database backups and test a restore in a safe environment.
- [ ] Test rollback after a deliberately broken staging deployment.

### Part C — Release

- [ ] Run the full automated test suite.
- [ ] Run production-like smoke tests and selected load tests.
- [ ] Verify all Stage 3 acceptance scenarios and all earlier core workflows.
- [ ] Deploy a tagged release.
- [ ] Confirm monitoring shows expected normal traffic and healthy workers.
- [ ] Write deployment, operations, incident-response, and rollback instructions.
- [ ] Update README, API docs, data diagrams, engineering notes, and release notes.
- [ ] Prepare a portfolio summary with real measurements and design trade-offs.

## Tests to write/perform

- [ ] Intentionally fail a noncritical worker in staging: failure is visible and recoverable.
- [ ] Invalid webhook signature is rejected and logged safely.
- [ ] MongoDB/Redis temporary unavailability is detectable.
- [ ] Backup restore works on test data.
- [ ] A released user can log in, use boards/sprints, receive updates, and view integration/analytics.
- [ ] Production release is reversible using documented steps.

## Interview questions

1. What is observability?
2. What is the difference between logs, metrics, and traces?
3. What is a health check?
4. What happens if MongoDB or Redis goes down?
5. How do you know your deployment is healthy?
6. What is a backup restoration test?
7. How would you investigate a production incident?
8. How does DevFlow's architecture handle increased load?

**Done when:** DevFlow is securely released for intended use, operational failures can be detected and investigated, backups/rollback are tested, and the deployment is documented.

---

## 3. Stage 3 progress tracker

- [ ] D0 — Stage 2 baseline verified
- [ ] D1 — Linux fundamentals
- [ ] D2 — M29 initial Docker
- [ ] D3 — AWS eligibility, cost and EC2 setup
- [ ] D4 — M31 manual deployment
- [ ] D5 — HTTPS, security and reliability
- [ ] D6 — M30 CI/CD
- [ ] D7 — M31 first stable v1.0.0 release
- [ ] Begin remaining Stage 3 features only after D7
- [ ] M24 — GitHub App integration and PR links
- [ ] M25 — Webhooks and durable event handling
- [ ] M26 — Redis/BullMQ and worker recovery
- [ ] M27 — Performance baseline and improvements
- [ ] M28 — Advanced analytics
- [ ] M29 — Docker environments (D2 initial; M26 extension)
- [ ] M30 — CI/CD and deployment gates (D6 initial; later feature checks)
- [ ] M31 — Final integration operations and Stage 3 acceptance (D4/D5/D7 first release already complete)

## 4. Definition of done for **every** milestone

- [ ] Required features work against the actual approved requirements.
- [ ] No previously working Stage 1/2 feature was broken.
- [ ] Authentication, CSRF, workspace/project RBAC, and data isolation still apply.
- [ ] The UI follows `docs/UI_UX_DESIGN.md` and both approved themes.
- [ ] Validation and failure cases have been handled.
- [ ] Relevant unit/integration/E2E tests pass.
- [ ] Any new external data collection has a clear retention and access policy.
- [ ] Documentation and configuration examples are updated.
- [ ] I can explain the engineering trade-offs in my own words.
- [ ] Changes are committed in understandable Git commits.

## 5. Stage 3 final acceptance checklist

| Area | Must be demonstrated |
|---|---|
| Existing product | Stage 1/2 authentication, projects, boards, sprints, comments, notifications, dependencies, and realtime behavior still work |
| GitHub | Authorized connection and PR linking; revoked access handled |
| Webhooks | Verified signatures, durable receipts, deduplication, retry/reconciliation |
| Jobs | Separate workers, bounded retries, idempotency, restart recovery |
| Performance | Real benchmark reports with methodology and before/after results |
| Analytics | Correct project/sprint trends and permission checks |
| Containers | Fresh environment boots from documented setup |
| CI/CD | PR checks, safe staging deploy, approved production deploy, rollback |
| Operations | Logging, monitoring, alerts, backups, restoration, incident instructions |
| Security | No exposed tokens/secrets; current RBAC/CSRF/tenant isolation verified |
| Documentation | Technical design, new API contracts, architecture decisions, and release notes updated |

**Stage 3 is not complete merely because an application is online.** It is complete when the essential workflows are still correct, new integrations are reliable, and there is evidence the system can be maintained safely.

## 6. Interview preparation method

For every milestone, record a short engineering note with:

1. **Problem:** What was the real technical issue?
2. **Solution:** What did I build?
3. **Theory:** Which computer science/software engineering concept applies?
4. **Trade-offs:** What alternatives did I consider?
5. **Failure:** What happens when this component fails?
6. **Testing:** How did I prove it works?
7. **Evidence:** Measurements, screenshots, relevant PRs, or test results.

Examples of strong project stories include: preventing duplicate GitHub webhook effects, recovering worker jobs after a crash, measuring a slow MongoDB query, and rolling back a failed deployment.

## 7. Suggested documentation files to maintain

```text
docs/
  STAGE3_TECHNICAL_DESIGN.md
  STAGE3_DEVELOPMENT_MILESTONES.md
  stage3/
    GITHUB_INTEGRATION_API.md
    WEBHOOK_EVENT_RULES.md
    PERFORMANCE_REPORT.md
    DEPLOYMENT_GUIDE.md
    RUNBOOK.md
    ADRs/
```

These are development/operations records, not new product features. Keep the existing Stage 1/2 documents unchanged unless a future change is separately approved.

## 8. Recommended starting action

**Begin with D0, then D1–D7.** Only after DevFlow v1.0.0 is healthy and documented begin M24. Do not provision AWS before D3 eligibility/cost gate or install Redis until M26.

**Document status:** Deployment-first revision; all tasks remain planned, not executed. The original Stage 3 feature scope and milestone identifiers are preserved.

# Publishing, User Allocations, GDPR & Licensing — Implementation Plan (Iteration 2)

> [!NOTE]
> **Iteration 2** incorporates all of your review comments and questions from Iteration 1.
> - **Priority #1** is now **Phase 1: Firebase Hosting + Cloud Run (`REACTCLOUD` & `ANALYSISCLOUD`) Split & Permissions**.
> - No in-app payments (contracts handled offline; Admin increases limits via the User Administration page).
> - Facebook OAuth will be removed; Privacy Policy and Terms & Conditions will be authored fresh inside `REACTInterface`.
> - Licensing confirmed: **AGPL-3.0** (code) + **CC BY-NC-SA 4.0** (databases/mechanisms) + **`CITATION.cff`**.

---

## 1. Confirmed Decisions Summary

| Area | Decision (Locked In) |
|---|---|
| **Priority #1** | Host `REACTInterface` + `ketcher` on **Firebase Hosting**; keep `REACTCLOUD` & `ANALYSISCLOUD` APIs on **Cloud Run (`europe-west1`)** with locked-down hosting-only communication. |
| **Access & Onboarding** | **Verified-email Self-Service Free Tier** (plus an Admin toggle to switch to Approval-Only anytime) + **"Research / Higher Allocation Request"** form (Affiliation + Purpose) + full **User Administration Page**. |
| **Authentication** | Keep **Google**, **GitHub**, and **Email/Password** (enforcing `emailVerified: true` on compute jobs). **Remove Facebook OAuth**. |
| **Payments / Contracts** | **No in-app payments.** Contracts handled outside the app; Admin updates user tier, compute/RAM/storage limits, and contract expiration directly in the User Administration page. |
| **Budgets & Alerts** | Monthly GCP budget of **€20** with multi-threshold email alerts at **€5 (25% — "left free tier")**, **€10 (50%)**, **€15 (75%)**, and **€20 (100% — graceful read-only safety pause)**. |
| **Legal & GDPR** | Author fresh `/privacy` and `/terms` routes inside `REACTInterface`, first-login consent + optional profile (Affiliation/Purpose), self-service **Export My Data** and **Delete My Account**. |
| **Licensing** | **AGPL-3.0** (software) + **CC BY-NC-SA 4.0** (chemical databases/mechanisms/docs) + **`CITATION.cff`** & UI **"How to Cite"** dialog. |

---

## 2. Direct Answers to Your Iteration 1 Questions

### Q1. If a user starts a large job and leaves the page (or wants to stop it), does leaving stop the job?
- **Currently: No.** Closing or navigating away from the browser tab drops the HTTP response socket, **but does not kill the spawned `chemdb` or `Reaction.exe` child process** — it keeps running until completion (or the 60-minute timeout) and keeps billing Cloud Run CPU.
- **How we fix it**:
  1. Track every running subprocess in an in-memory `activeJobs` registry (`jobId -> { pid, uid, startedAt, lastOutputAt, maxRssKB, extendCount }`) in both `REACTCLOUD` and `ANALYSISCLOUD`.
  2. Add a **"Stop Job"** button in the UI calling `POST /api/jobs/:jobId/cancel`, which kills the entire process group (`process.kill(-child.pid, 'SIGTERM')`, escalating to `SIGKILL` after 3s) and cleans up its `/tmp` workspace.
  3. Add **disconnect / heartbeat protection**: if the client closes the page or stops sending heartbeats for > 45 seconds (unless the user explicitly opted into a background job on Academic/Contract tier), the server automatically cancels the job.

### Q2. How do we distinguish a runaway job from a legitimately huge job (e.g., decane/hexadecane with 2,176 species & 7,269 reactions), and can we show a "Continue?" popup?
- **Yes — we combine 3 objective signals + an interactive "Continue?" checkpoint!**
  1. **True Runaway Signals (Auto-Kill — never legitimate)**:
     - **Output Stall**: `0` bytes of stdout/stderr progress for **90 seconds** (deadlock/hang).
     - **Infinite Log Flood**: stdout exceeds **50 MB** (infinite print loop).
     - **Memory Spike Watchdog**: polling `/proc/<pid>/status` (`VmRSS`) every 2s detects the child process crossing **80% of container RAM** (e.g., > 1.6 GiB on a 2 GiB instance), cleanly aborting *that job* with a helpful message instead of OOM-crashing the container for all users.
  2. **Legitimately Long Job + Interactive `"Continue?"` Popup**:
     - When a job is **still actively making progress** and hits its soft checkpoint (e.g., **2 min** for Free tier, **5 min** for Academic/Contract), the frontend displays a modal with a 30-second countdown:
       > *"This job has been running for 2m 00s (Active output · Peak RAM: 410 MB). Do you want to continue for another 2 minutes, or stop now?"*
     - Clicking **Continue** sends `POST /api/jobs/:jobId/extend` (allowed as long as the user has remaining monthly compute quota and hasn't hit their tier's hard ceiling).
     - Clicking **Stop** — or **ignoring the popup / leaving the page** — cancels the job cleanly!
  3. **Heavy Mechanism Scaling (Decane / Hexadecane — 2,176 species, 7,269 reactions)**:
     - Interactive jobs up to **15–30 minutes** work cleanly on **Academic / Contract / Admin** tiers once we move long-running endpoints to the **Async Job Pattern** (see Section 3 below — also solves Firebase Hosting's 60-second proxy timeout!).
     - If hexadecane jobs need > 2 GiB RAM, we can later configure `analysiscloud` or a dedicated heavy Cloud Run revision at **4 GiB / 2 vCPU** (only billed while running).

### Q3. What does "€20 Hard Safety Pause" mean, and can I have multiple alerts (€5, €10, €20)?
- **Multiple alerts: Yes!** A single GCP Budget supports multiple thresholds — we will configure **25% (€5)**, **50% (€10)**, **75% (€15)**, and **100% (€20)** (both actual and forecasted spend).
- **What "Graceful Safety Pause" means**:
  - By default, GCP Budget Alerts **only send an email** — they never stop charges if a bug or surge happens overnight.
  - With a **Graceful Safety Pause**, the 100% (€20) Budget Alert publishes a Pub/Sub message to a tiny Cloud Function that sets `system_config/billing.readOnlyMode = true` in Firestore.
  - Both `REACTCLOUD` and `ANALYSISCLOUD` check that flag: non-admin users still browse mechanisms, view data, and download artifacts normally, while new compute jobs display *"Compute jobs are temporarily paused due to monthly budget limits"* until **you** unpause from the Admin Panel (Admins can still run jobs). It never breaks or disables your GCP project.

### Q4. Aren't all current authentications already verified emails?
- **Google** and **GitHub** sign-ins are automatically `email_verified: true`.
- **Email/Password** sign-up (`createUserWithEmailAndPassword` in [auth.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/auth.service.ts#L12)) starts with `email_verified: false` until the user clicks the verification link. Checking `emailVerified === true` on compute routes is seamless for Google/GitHub users and closes the unverified Email/Password spam loophole.

### Q5. If a job crashes, can files be left over in `/tmp`?
- **Yes** — if a request returns early, throws an uncaught error, or hits a timeout outside `finally`, AND the persistent `/tmp/reactcloud/users/<uid>/cache/` folder is never cleaned by `finally`.
- Since Cloud Run `/tmp` is **in-memory RAM (`tmpfs`)**, we will:
  1. Ensure **every** job route cleans up `workspaceDir` in a guaranteed `try / finally` block (including on cancel/timeout/crash).
  2. Disable or strictly cap `/tmp/.../cache/` (since caching caused issues before and eats Cloud Run RAM) + run a 5-minute background sweeper removing any orphaned `job_*` directory older than max job timeout.

### Q6. What is Firebase App Check, and how do we restrict Cloud Run to our Hosting calls?
- **Plain-English explanation**:
  - **Firebase Auth** proves *which user* is calling.
  - **CORS** tells browsers *which domain* is allowed to read responses (but a Python/curl script ignores CORS).
  - **Firebase App Check** (backed by invisible Google reCAPTCHA v3) attaches a short-lived cryptographic attestation header (`X-Firebase-AppCheck`) proving the request genuinely came from **your real hosted Angular app in a real browser**, blocking bots and scripts.
- Combined with **Firebase Hosting Rewrites + strict CORS + Firebase Auth + App Check**, Cloud Run compute endpoints are effectively restricted exclusively to your hosted app.

---

## 3. Priority #1 Architecture: Firebase Hosting + Cloud Run Split & Permissions

> [!IMPORTANT]
> **Critical Cloud Run / Firebase Hosting Technical Constraint (60-Second Rewrite Limit!)**
> Firebase Hosting rewrites (`firebase.json` → `"run": { "serviceId": "reactcloud" }`) enforce a **hard 60-second HTTP timeout**. Any synchronous POST that runs longer than 60s (like a decane/hexadecane submechanism or deep `FindMechanismPaths` run) will receive **HTTP 504 Gateway Timeout** if proxied synchronously through Firebase Hosting!

### Clean Solution: Hybrid Hosting Rewrite + Async Job Execution

```mermaid
flowchart LR
  User["User Browser\n(https://blurock-database.web.app)"] --> FH["Firebase Hosting (FREE CDN)\nAngular SPA + /ketcher/*"]
  FH -- "/api/** (<60s & async submit/poll)" --> RC["Cloud Run: reactcloud\n(europe-west1, 2 vCPU / 2 GiB)"]
  FH -- "/api/analysis/** (<60s & async submit/poll)" --> AC["Cloud Run: analysiscloud\n(europe-west1, 2 vCPU / 2 GiB)"]
  RC --> FS["Firestore + GCS\n(eu / blurock-database)"]
  AC --> FS
```

1. **Static Assets on Firebase Hosting (`REACTInterface/firebase.json`)**:
   - Build Angular production bundle + copy `ketcher/example/dist/standalone` into the Hosting `public/` output (`public/ketcher/`).
   - Static files (`/` and `/ketcher/**`) are served at **$0** directly from Firebase CDN — **never waking Cloud Run**!
   - Slim down [REACTCLOUD/Dockerfile](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/Dockerfile) to drop Stage 2 (Angular build) and Ketcher — smaller image, faster deploys, lower Artifact Registry footprint!
2. **Permissions Between Firebase Hosting & Cloud Run (Locked Down)**:
   - Configure `firebase.json` rewrites:
     - `/api/analysis/**` → Cloud Run service `analysiscloud` (`region: europe-west1`)
     - `/api/**` → Cloud Run service `reactcloud` (`region: europe-west1`)
     - `**` → `/index.html` (Angular SPA routing, including `/privacy` and `/terms`)
   - **Service-to-Service IAM & Access Control**:
     - Grant `roles/run.invoker` to Firebase Hosting (or keep Cloud Run HTTPS restricted via strict CORS allow-list `https://blurock-database.web.app`, `https://blurock-database.firebaseapp.com`, custom domain + `authenticateUser` Firebase ID Token + Firebase App Check).
     - Note: Firebase Hosting strips unknown cookies and forwards `Authorization: Bearer <token>` and `X-Firebase-AppCheck` headers automatically to Cloud Run!
     - Lock down CORS in both `REACTCLOUD/orchestrator/server.js` and `ANALYSISCLOUD/orchestrator/server.js` via env var `ALLOWED_ORIGINS` (allowing `http://localhost:4200` only in local dev, and strictly your Hosting origin in production).
3. **Solving the 60-Second Timeout + Enabling "Stop" & "Continue?" Popup**:
   - **Fast routes (< 60s)** (catalog reads, existence checks, saving pathways, profile, admin lists) work directly through Firebase Hosting rewrites with zero changes!
   - **Long compute routes** (`run-submechanism`, `run-combine-submechanisms`, `analysis/transfer`, `analysis/find-paths`, `run-commands` when long):
     - Support an **Async Job mode** (`?async=1` or default for heavy jobs):
       1. `POST /api/run-submechanism` validates auth/quotas and returns **`202 Accepted` `{ jobId, status: 'running' }`** in < 500 ms (never hits 60s timeout!).
       2. Frontend polls `GET /api/jobs/:jobId/status` every 2–3s (which returns live status, elapsed time, peak RSS MB, tail of stdout, and whether a `"Continue?"` prompt is due).
       3. Frontend can call `POST /api/jobs/:jobId/extend` (Continue) or `POST /api/jobs/:jobId/cancel` (Stop) at any time!
       4. On Cloud Run, enable `--no-cpu-throttling` *only if* backgrounding after response — **OR better (cheaper!)**: keep Cloud Run's **request-based billing** (CPU billed only while HTTP requests are active) by using **Server-Sent Events (`text/event-stream`) or long-poll chunks**? Wait: SSE through Firebase Hosting *also* closes at 60s!
       - **Important Cloud Run nuance**: If a background child process runs *between* poll requests under request-based CPU throttling, Cloud Run throttles CPU to near-zero when no HTTP request is open!
       - **Two clean ways to handle >60s jobs cleanly on Cloud Run**:
         - **Way A (Simplest & Zero Cost When Idle)**: Keep **Firebase Hosting** for Angular + Ketcher + fast `/api/*`, and allow the frontend to hit the **Cloud Run direct HTTPS URL** for long compute jobs (up to 15 min per request, request-based CPU billing = **$0 when idle**, no 60s Hosting cap!), still protected by strict CORS (`ALLOWED_ORIGINS`), Firebase Auth ID Token, and App Check — AND add an SSE/polling side-channel (`POST /api/jobs/:jobId/cancel` & `/extend`) using a client-generated `clientJobId`!
         - **Way B (Cloud Run Jobs for massive decane/hexadecane runs)**: Trigger a dedicated **Cloud Run Job** for >5-minute batch runs (runs to completion with full CPU independently of HTTP timeouts).
       - **Recommendation**: Use **Way A** right now in Phase 1–2 (takes minutes to wire up, keeps Cloud Run 100% **$0 when idle**, supports 15–30 min hexadecane runs, AND supports instant Stop + `"Continue?"` popup via `clientJobId`!).

---

## 4. Per-User Metering, Quotas & User Administration Page

### A. User Profile Model (`users/{uid}`)
- Core identity: `uid`, `email`, `displayName`, `photoURL`, `providerId`, `emailVerified`, `createdAt`, `lastLoginAt`
- Access & Tier: `role` (`admin` | `researcher` | `viewer`), `tier` (`free` | `academic` | `contract` | `admin`), `authorized`, `blocked`, `approvalStatus`
- Academic / Contract Metadata: `affiliation`, `usagePurpose`, `upgradeRequest` (`{ status: 'pending'|'approved'|'denied', requestedTier, affiliation, reason, requestedAt }`), `contractNotes`, `contractExpiresAt`
- GDPR Consent: `termsAcceptedVersion`, `termsAcceptedAt`, `privacyAcceptedVersion`, `privacyAcceptedAt`
- Quotas (overrideable per user by Admin):
  - `monthlyComputeSec`, `dailyComputeSec`, `softCheckpointSec` (triggers `"Continue?"` popup), `hardJobTimeoutSec`, `maxStorageMB`, `maxConcurrentJobs`, `maxAnalysisWorkspaces`

### B. Compute & Memory Ledger (`users/{uid}/usage_monthly/{YYYY-MM}` & `usage_daily/{YYYY-MM-DD}`)
Shared by **both** `REACTCLOUD` and `ANALYSISCLOUD`:
- Captures per job via Linux `/usr/bin/time` or `/proc/<pid>/status`:
  - `computeWallSec` (direct proxy for Cloud Run billing)
  - `computeCpuSec` (user + sys CPU)
  - `peakMemoryMB` (max RSS across the month)
  - `jobCount`, `cancelledJobCount`, `timeoutJobCount`, `storageUsedBytes`

### C. Starting Tier Allocations (All Editable in Admin UI)

| Dimension | **Free (Verified Self-Service)** | **Academic (Research Request)** | **Contract (Admin Custom)** | **Admin** |
|---|---|---|---|---|
| **Monthly Compute Wall-Time** | **45–60 min / mo** | **5 hrs / mo** | Custom per contract | Unlimited |
| **Daily Compute Wall-Time** | **15 min / day** | **60 min / day** | Custom | Unlimited |
| **Soft `"Continue?"` Checkpoint** | **2 min** | **5 min** | **10 min** | **15 min** |
| **Hard Single-Job Timeout** | **4 min** | **15 min** | **30 min** (hexadecane!) | **30 min** |
| **Max Concurrent Heavy Jobs** | **1** | **2** | **3** | **4** |
| **Personal Storage Quota** | **100 MB** | **500 MB** | Custom (2+ GB) | Unlimited |
| **Read-Only Log Retention** | **2 days** (prune prompt) | **3 days** (prune prompt) | **7 days** | **7 days** |

### D. Dedicated **User Administration Page** (in Admin Panel)
- **Users Table**: Email, Name, Affiliation, Tier badge, Verified/Blocked status, **This Month Compute Time (wall + CPU)**, **Peak RAM (MB)**, **Storage Used**, **Pending Upgrade Request badge**, Last Login.
- **Per-User Drawer / Editor**:
  - Switch Tier (`Free` / `Academic` / `Contract` / `Admin`), edit custom quotas (`monthlyComputeSec`, `hardJobTimeoutSec`, `maxStorageMB`, `contractNotes`, `contractExpiresAt`), Block/Unblock, view user's recent jobs & security flags.
- **Pending "Research / Higher Allocation Requests" Queue**: View Affiliation + Reason submitted by the user and Approve (assigning tier) or Deny with 1 click.
- **Global Cost & Access Controls**:
  - Global monthly compute safety ceiling (`globalMonthlyComputeSec`), `readOnlyMode` toggle (linked to €20 budget pause), and `requireAdminApprovalForNewUsers` toggle.

---

## 5. System Catalog Caching, `/tmp` Cleanup & Log Pruning

1. **Long-Lived System Baseline Catalog Cache + Smart Invalidation**:
   - Cache System-scope `listSummary` results (`Molecules`, `Substructures`, `ReactionPatterns`, `BensonTables`, `MechanismPathway`, `MechanismPathSet`) in server memory with a **long TTL (e.g., 4 hours)**.
   - Automatically **invalidate / update** that specific collection's cache whenever any Admin System-scope create/store/delete/promote endpoint runs.
   - Honor `?forceRefresh=true` from the UI's existing **Refresh** button to bypass and rebuild the cache on demand.
2. **Guaranteed `/tmp` Cleanup & No Unbounded Disk Cache**:
   - Wrap all job workspaces in `try / finally` (including cancel/timeout paths).
   - Run a 5-minute background sweeper removing any orphaned `/tmp/.../job_*` directories.
   - Enforce a strict cap (or disable) `/tmp/reactcloud/users/<uid>/cache/` on Cloud Run so `/tmp` cannot exhaust container RAM.
3. **Short Log Retention + Interactive Prune Prompt**:
   - Set GCS Lifecycle Rules: auto-delete `read-only` logs after **2–3 days** and `db-modifying` logs after **14–30 days** (saved mechanisms and AnalysisSuite workspaces are **never** touched by log lifecycle rules).
   - Add an in-app **Log Pruning Prompt** when a user has logs older than 2–3 days asking *"Prune X old execution logs (Y MB)?"* with 1-click cleanup.

---

## 6. GDPR, Fresh Terms/Privacy Pages & Licensing

1. **Authentication Cleanup**:
   - Remove `FacebookAuthProvider` from [auth.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/auth.service.ts) and the Login component.
2. **Fresh Public `/privacy` & `/terms` Routes in `REACTInterface`** (accessible before login + linked in footer & signup):
   - **Privacy Policy**: Data Controller identity & contact email; minimal data inventory; lawful basis (Art. 6(1)(b) service delivery & Art. 6(1)(f) security); sub-processors (Google Cloud/Firebase in `europe-west1`/`eur3`, Google & GitHub OAuth, EU-US DPF/SCC disclosure); retention schedules (2–3 day read-only logs, 14–30 day job logs, account deletion); user rights (Art. 15–20); strictly necessary auth storage (no analytics/ad cookies).
   - **Terms & Conditions**: Acceptable use, scientific *"AS IS"* no-warranty disclaimer for generated combustion mechanisms, resource quotas & budget pause rights, citation requirement.
3. **First-Login / Profile Modal + Self-Service GDPR Controls**:
   - First-login modal: explicit Terms & Privacy Policy consent checkbox (records version + timestamp in `users/{uid}`) + optional **Affiliation** and **Purpose of Usage**.
   - Profile drawer: edit Affiliation/Purpose, click **"Request Higher Allocation (Research / Contract)"**, **"Export My Data"** (Art. 15 & 20 JSON/ZIP download), and **"Delete My Account"** (Art. 17 full wipe of Firebase Auth + Firestore `users/{uid}` & `_personal` + GCS `users/{uid}/`).
4. **Licensing & Academic Attribution**:
   - Root `LICENSE` (**AGPL-3.0**) for code, `DATA_LICENSE` (**CC BY-NC-SA 4.0**) for chemical databases/mechanisms/docs, `CITATION.cff` for Zenodo/GitHub citation, and a **"How to Cite"** modal in `REACTInterface`.

---

## 7. Reordered Implementation Roadmap (Priority-Driven)

```mermaid
flowchart TD
  P1["Phase 1 (PRIORITY #1): Firebase Hosting + Cloud Run Split, Permissions & Cost Guardrails"] --> P2["Phase 2: Job Control (Stop + Continue? Popup), /tmp Hygiene & Smart Catalog Cache"]
  P2 --> P3["Phase 3: Compute/RAM Metering, Tier Quotas, Research Request & User Admin Page"]
  P3 --> P4["Phase 4: GDPR (Fresh /privacy & /terms, Export/Delete Account, Remove Facebook Auth)"]
  P4 --> P5["Phase 5: Licensing (AGPL-3.0, CC BY-NC-SA 4.0, CITATION.cff) & Security Rules Audit"]
  P5 --> P6["Phase 6: Staged Public Rollout (Beta -> Open Verified Free Tier)"]
```

### Phase 1 — **Priority #1**: Firebase Hosting + Cloud Run (`REACTCLOUD` & `ANALYSISCLOUD`) Split & Cost Guardrails
- Configure Firebase Hosting (`firebase.json`) to serve Angular SPA (`REACTInterface`) + `/ketcher/**` statically from CDN.
- Deploy `reactcloud` and `analysiscloud` to Cloud Run (`europe-west1`, `--min-instances 0`, `--max-instances 2`, `--memory 2Gi`, `--cpu 2`), with strict `ALLOWED_ORIGINS` CORS + Firebase Auth + Firebase App Check.
- Wire `environment.prod.ts` cleanly for Hosting → Cloud Run communication (handling both fast Hosting rewrites and >60s Cloud Run compute calls cleanly!).
- Slim `REACTCLOUD/Dockerfile` (remove Angular/Ketcher from Docker image), switch `cloudbuild.yaml` off paid `E2_HIGHCPU_8`, add Artifact Registry 2-image cleanup policy, add GCS log lifecycle rule (2–3 day read-only logs), and configure the **€5 / €10 / €15 / €20** GCP Budget + €20 read-only safety pause webhook.

### Phase 2 — Job Lifecycle Control, `/tmp` Hygiene & Smart Catalog Cache
- Implement `activeJobs` registry + **Stop Job** button (`POST /api/jobs/:jobId/cancel`) + disconnect cleanup.
- Implement runaway watchdog (90s stdout stall, 50 MB log cap, 80% RAM cap) + interactive **"Continue?" checkpoint popup** (`POST /api/jobs/:jobId/extend`) so legitimate long decane/hexadecane jobs run cleanly while abandoned/stuck jobs terminate fast.
- Guarantee `try / finally` workspace cleanup + 5-minute `/tmp` orphan sweeper + disable/cap `/tmp` cache on Cloud Run.
- Add long-TTL in-memory System catalog cache with automatic invalidation on Admin create/store/delete + `?forceRefresh=true` support.

### Phase 3 — Per-User Compute/RAM Metering, Tiers & User Administration Page
- Add wall-time, CPU-time, and peak RSS (`maxRssKB`) metering in both `REACTCLOUD` and `ANALYSISCLOUD`, persisted to `users/{uid}/usage_monthly/{YYYY-MM}` & `usage_daily/{YYYY-MM-DD}`.
- Enforce `emailVerified: true`, per-tier quotas (daily/monthly compute, concurrency, storage), global safety ceiling, and log pruning prompt.
- Build the **User Administration Page** (view all users' compute time, peak RAM, storage, tier, security flags; approve/deny **Research Requests**; edit contract quotas & expiration dates).
- Add User Quota bar + **"Request Higher Allocation"** dialog in `REACTInterface`.

### Phase 4 — GDPR Compliance & Auth Cleanup
- Remove Facebook OAuth (`FacebookAuthProvider`).
- Create fresh `/privacy` and `/terms` routes in `REACTInterface` + first-login consent/profile modal (Affiliation + Purpose).
- Implement self-service **"Export My Data"** and **"Delete My Account"** endpoints + UI.

### Phase 5 — Licensing, Citation & Security Audit
- Add `LICENSE` (AGPL-3.0), `DATA_LICENSE` (CC BY-NC-SA 4.0), `CITATION.cff`, and UI **"How to Cite"** modal.
- Run `firestore-security-rules-auditor` on `firestore.rules` & `storage.rules` (locking down `users/{uid}.role`, `.quotas`, `.tier`, and `system_config/billing` from client tampering).

### Phase 6 — Staged Rollout
- Accept Google Cloud DPA in Console; run 1–2 week beta with 3–5 colleagues to verify real vCPU-sec consumption and confirm €0–€5 billing behavior, then open public verified-email Free Tier.

---

## 8. Quick Final Confirmation Before Phase 1 Implementation

Just 2 tiny items to confirm before we begin **Phase 1 (Firebase Hosting + Cloud Run Split)**:

1. **Custom Domain vs. Default Firebase Domain**: Will you start on the default `https://blurock-database.web.app` domain (instant HTTPS, free), or do you already own a custom domain (e.g., `react.yourdomain.org`) that you want wired into Hosting + CORS + Privacy Policy?
2. **Data Controller Contact Details (for Phase 4 `/privacy` & `/terms`)**: When we reach Phase 4, what name/affiliation and contact email would you like listed as the Data Controller (and citation author for `CITATION.cff`)?

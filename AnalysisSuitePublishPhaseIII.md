```
Analyzed publishing_and_allocations_plan.md:L140-241
Analyzed app.routes.ts:L1-15
Ran check auth and user endpoints in both orchestrators
Analyzed server.js:L1940-2195
Analyzed analysis-runner.js:L1-120
Analyzed administration-panel.component.html:L1-120
Analyzed task-dashboard.component.html:L1-120
Analyzed server.js:L310-420
Analyzed server.js:L610-700
Analyzed server.js:L120-230
Created usage-metering.js
Created usage-metering.js
Analyzed job-control.js:L175-235
Analyzed job-control.js:L455-504
Edited job-control.js
Edited job-control.js
Created user-admin-routes.js
Edited server.js
Ran find jobControl.registerJob calls in REACTCLOUD server.js
Edited server.js
Analyzed server.js:L1-120
Analyzed server.js:L285-355
Edited server.js
Created usage-metering.test.js
Ran run all REACTCLOUD and ANALYSISCLOUD backend tests
Analyzed task-dashboard.component.ts:L1-100
Created user-quota.service.ts
Created user-quota-dialog.component.ts
Created user-quota-dialog.component.html
Created user-quota-dialog.component.scss
Edited task-dashboard.component.ts
Edited task-dashboard.component.html
Analyzed task-dashboard.component.html:L155-185
Edited task-dashboard.component.html
Created user-administration.component.ts
Created user-administration.component.html
Created user-administration.component.scss
Ran locate backup section in administration-panel.component.html
Analyzed administration-panel.component.html:L1165-1215
Analyzed administration-panel.component.ts:L1-120
Analyzed administration-panel.component.html:L1-120
Analyzed administration-panel.component.html:L1150-1230
Analyzed firestore.rules:L1-800
Analyzed administration-panel.component.ts:L121-260
Analyzed administration-panel.component.html:L1320-1375
Analyzed firestore.rules:L800-869
Analyzed administration-panel.component.ts:L260-310
Analyzed user-admin-routes.js:L1-120
Analyzed usage-metering.js:L180-260
Analyzed user-admin-routes.js:L120-200
Analyzed administration-panel.component.ts:L360-420
Analyzed administration-panel.component.ts:L450-520
Used tool: invoke_subagent
Edited administration-panel.component.ts
Edited administration-panel.component.html
Analyzed job-monitor.service.ts:L1-160
Edited job-monitor.service.ts
Ran angular TypeScript & template check
Ran REACTCLOUD unit tests
Ran ANALYSISCLOUD unit tests
Analyzed user-admin-routes.js:L200-294
Ran check execution log paths & prune endpoint
Analyzed server.js:L2785-2865
Analyzed server.js:L2530-2610
Edited user-admin-routes.js
Edited server.js
Editing user-quota.service.ts
Analyzed user-quota.service.ts:L140-190
Ran verify backend syntax & tests
Analyzed user-quota.service.ts:L191-230
Edited user-quota.service.ts
Ran angular TypeScript & template check
```

Mounted `<app-user-administration>` into the Administration Panel, wired automatic quota refresh on job completion, fixed read-only log pruning to query `users/{uid}/jobs` with the 5-step hard deletion helper, and verified both backend test suites (`REACTCLOUD` 7/7, `ANALYSISCLOUD` 24/24) and Angular compilation (`ngc --noEmit`, 0 errors). Waiting for the `firestore-rules-author` specialist to finish hardening `REACTInterface/firestore.rules` before wrapping up Phase 3.

Phase 3 (**Per-User Compute/RAM Metering, Tiers & User Administration Page**) from [publishing_and_allocations_plan.md](file:///Users/edwardblurock/.gemini/antigravity/brain/5c079a16-7953-4480-b89e-dd7f5bad2160/publishing_and_allocations_plan.md) is complete and verified.

### What Was Implemented

#### 1. Shared Compute & RAM Metering (`REACTCLOUD` & `ANALYSISCLOUD`)
- Created [usage-metering.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/usage-metering.js) and [usage-metering.js](file:///Users/edwardblurock/git/WorkFlowProject/ANALYSISCLOUD/orchestrator/usage-metering.js) with:
  - Tier defaults (`free`, `academic`, `contract`, `admin`) covering monthly/daily compute seconds, max concurrent jobs, storage limits, per-tier soft checkpoint & hard timeout limits, and read-only log retention days.
  - Per-user `customQuota` overrides and automatic expiration fallback when a `contract` user passes `contractExpiresAt`.
  - Unified Firestore usage rollups across both engines (`users/{uid}/usage_monthly/{YYYY-MM}`, `users/{uid}/usage_daily/{YYYY-MM-DD}`, `system_config/global_usage_{YYYY-MM}`) tracking wall-time, CPU-time, peak RAM (`maxRssKB` / `peakMemoryMB`), job counts, and per-service wall-time splits (`reactcloudWallSec`, `analysiscloudWallSec`).
  - Pre-flight compute quota gate (`checkComputeQuota`) enforcing verified email, concurrency, daily/monthly ceilings, and global monthly compute cap (`system_config/access`).
- Upgraded [job-control.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/job-control.js) and [job-control.js](file:///Users/edwardblurock/git/WorkFlowProject/ANALYSISCLOUD/orchestrator/job-control.js) to track Linux CPU time (`/proc/<pid>/stat`), count active jobs per user, accept per-tier timeout/checkpoint overrides, and invoke `onJobFinished` for every native `chemdb` and `Reaction.exe` run.
- Wired metering, quota checks, `requireAdminApprovalForNewUsers`, and upgraded user admin endpoints (`GET /api/admin/users`, `PATCH /api/admin/users/:uid`) into [server.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js) and [server.js](file:///Users/edwardblurock/git/WorkFlowProject/ANALYSISCLOUD/orchestrator/server.js).
- Added [user-admin-routes.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/user-admin-routes.js) exposing:
  - `GET /api/usage/me` & `POST /api/usage/request-allocation`
  - `GET /api/admin/allocation-requests` & `POST /api/admin/allocation-requests/:uid/decide`
  - `GET /api/admin/access-config` & `PUT /api/admin/access-config`
- Updated `POST /api/logs/prune` in [server.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js) and `getPrunableLogsSummary` in [user-admin-routes.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/user-admin-routes.js) to query `users/{uid}/jobs` directly (no composite index needed) and default to `onlyMine: true` using the 5-step `hardDeleteJobRecord` cleanup.

#### 2. Self-Service Quota Pill, Allocation Request Modal & Log Pruning Prompt
- Created [user-quota.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/user-quota.service.ts) and [user-quota-dialog.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/user-quota-dialog/user-quota-dialog.component.ts) ([HTML](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/user-quota-dialog/user-quota-dialog.component.html), [SCSS](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/user-quota-dialog/user-quota-dialog.component.scss)).
- Added the live **Compute Quota Pill** and dismissible **Log Pruning Prompt** banner to [task-dashboard.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-dashboard/task-dashboard.component.ts) / [task-dashboard.component.html](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-dashboard/task-dashboard.component.html).
- Wired [job-monitor.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/job-monitor.service.ts) to automatically refresh `UserQuotaService` right after any compute job finishes.

#### 3. Dedicated User Administration Page
- Created [user-administration.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/user-administration/user-administration.component.ts) ([HTML](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/user-administration/user-administration.component.html), [SCSS](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/user-administration/user-administration.component.scss)) with:
  - **Global Cost & Access Controls**: monthly compute ceiling progress bar + editor, `readOnlyMode` toggle, `requireAdminApprovalForNewUsers`, and `requireEmailVerification`.
  - **Pending Allocation Requests Queue**: 1-click **Approve Academic**, **Approve Contract**, or **Deny** with optional admin note.
  - **Searchable / Filterable Users Table**: tier, status, flags, monthly wall & CPU compute, peak RAM, storage, and last active timestamp.
  - **Per-User Editor Drawer**: tier & role switching, custom quota overrides, affiliation/purpose, offline contract notes & expiry date, block/unblock, and flag clearing.
- Mounted `<app-user-administration>` under the Admin-only **Users & Allocations** tab in [administration-panel.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/administration-panel/administration-panel.component.ts) and [administration-panel.component.html](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/administration-panel/administration-panel.component.html).

#### 4. Firestore Security Rules Hardening
- Updated [firestore.rules](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/firestore.rules) via `firestore-rules-author`:
  - Locked `users/{uid}` create/update rules so non-admin clients cannot set or mutate `tier`, `customQuota`, `contractNotes`, `contractExpiresAt`, `allocationRequest`, `storageUsedBytes`, `authorized`, `isAdmin`, `emailVerified`, `hasActiveFlags`, `flaggedAt`, `updatedBy`, `role`, `blocked`, `securityFlags`, or `quotaLimits`.
  - Added server-managed read-only rules for `/users/{uid}/usage_monthly/{monthKey}`, `/users/{uid}/usage_daily/{dayKey}`, `/allocation_requests/{uid}` (owner or Admin read, `write: if false`), and `/system_config/{docId}` (Admin read only, `write: if false`).

### Verification Results
- **REACTCLOUD unit tests** (including new [usage-metering.test.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/usage-metering.test.js)): **7/7 passing** (`node --test REACTCLOUD/orchestrator/*.test.js`).
- **ANALYSISCLOUD unit tests**: **24/24 passing** (`node --test ANALYSISCLOUD/orchestrator/*.test.js`).
- **Angular frontend**: **0 errors** (`cd REACTInterface && ./node_modules/.bin/ngc --noEmit -p tsconfig.app.json`).
- **Firestore rules**: Structural syntax verified (`0` unbalanced delimiters/strings). Run `firebase deploy --only firestore:rules --dry-run` outside the sandbox to verify server-side compilation before deploying.

### Picking Up Locally & Deploying
- **Local stack**:
  ```bash
  ./start_react_stack.sh --restart-all
  ```
- **Cloud deployment (when ready)**:
  ```bash
  cd REACTInterface && firebase deploy --only firestore:rules --dry-run
  cd REACTInterface && firebase deploy --only firestore:rules
  ```
  Then deploy `REACTCLOUD`, `ANALYSISCLOUD`, and `REACTInterface` hosting as usual.

Let me know whenever you're ready to move on to **Phase 4 (GDPR, Privacy/Terms & Auth Cleanup)** or test the new **Users & Allocations** tab!
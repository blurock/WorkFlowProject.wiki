```
Analyzed scoped-db-resolver.js:L815-875
Analyzed scoped-db-resolver.js:L1290-1355
Analyzed server.js:L3860-4010
Analyzed server.js:L4985-5065
Ran find activeJobScope and sweeper call sites in server.js
Analyzed server.js:L4015-4100
Analyzed server.js:L725-765
Analyzed server.js:L4095-4135
Analyzed scoped-db-resolver.js:L24-65
Analyzed scoped-db-resolver.js:L1245-1295
Edited scoped-db-resolver.js
Created temp-molecule-store.js
Created session-housekeeping.js
Analyzed server.js:L80-165
Analyzed server.js:L5380-5460
Analyzed server.js:L5490-5577
Analyzed admin-integrity.js:L375-420
Analyzed server.js:L1-82
Ran locate scopedResolver instantiation in server.js
Analyzed server.js:L4605-4635
Created temp-molecule-routes.js
Edited server.js
Analyzed admin-integrity.js:L1340-1475
Analyzed admin-integrity.js:L515-575
Analyzed admin-integrity.js:L1320-1345
Edited admin-integrity.js
Created temp-molecule-store.test.js
Ran syntax-check and run temp molecule backend tests · Exited with code 1
Edited session-housekeeping.js
Ran re-run temp molecule backend tests
Ran locate methods in react-cloud-api.service.ts
Analyzed mechanism-pathway-creator.component.html:L420-620
Analyzed react-cloud-api.service.ts:L450-505
Analyzed react-cloud-api.service.ts:L655-710
Edited react-cloud-api.service.ts
Edited target-molecule.service.ts
Analyzed mechanism-pathway-creator.component.ts:L1050-1178
Ran check AuthService token helper
Ran check AuthService.getToken method
Analyzed mechanism-pathway-creator.component.scss:L800-999
Analyzed mechanism-pathway-creator.component.scss:L1545-1583
Edited mechanism-pathway-creator.component.ts
Edited mechanism-pathway-creator.component.html
Edited mechanism-pathway-creator.component.scss
Analyzed test-reaction-pattern.component.ts:L1-120
Analyzed administration-panel.component.ts:L565-625
Analyzed administration-panel.component.html:L275-325
Analyzed test-reaction-pattern.component.ts:L118-150
Analyzed administration-panel.component.ts:L1-100
Analyzed administration-panel.component.ts:L235-305
Analyzed administration-panel.component.ts:L185-235
Analyzed administration-panel.component.ts:L495-540
Edited test-reaction-pattern.component.ts
Edited administration-panel.component.ts
Edited administration-panel.component.html
Ran locate firestore.rules file
Used tool: invoke_subagent
Ran run REACTCLOUD syntax checks and unit tests
Ran type-check Angular frontend · Exited with code 1
Analyzed react-cloud-api.service.ts:L1-10
Edited react-cloud-api.service.ts
Ran re-run Angular frontend type-check
Ran run all REACTCLOUD orchestrator unit tests
```
Backend and frontend changes are implemented and verified (5/5 REACTCLOUD unit tests passing and Angular `ngc --noEmit` passing with 0 errors); waiting for the Firestore Security Rules specialist to finish updating `REACTInterface/firestore.rules`.

Implemented the unified **Session-Scoped Temporary Molecule Management & Broken-Session Housekeeping** system across REACTCLOUD, REACTInterface, and Firestore Security Rules.

### What Was Built

#### 1. Isolated Session-Scoped Storage & Zero-C-Change Resolver Overlay (`REACTCLOUD/orchestrator`)
- **[scoped-db-resolver.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/scoped-db-resolver.js)**:
  - Added `TEMP_ID_START = 9_000_000`, `tempSessionId`, and internal-only `tempWrite` routing in `activeJobScopes` / `resolveScopeContext`.
  - When `tempWrite === true`, `generateNextID`, `storeRecord`, and `storeSearchKeys` write **exclusively** into `users/{personalUid}/temp_sessions/{tempSessionId}/...` (never touching System DB, permanent Personal `Molecules`, or `DB-Index-MoleculeIDs`, even when an Admin is in `writeScope='system'`).
  - When `tempSessionId` is active on reads (`fetchRecord`, `fetchSearchKeys`), the resolver transparently overlays `TempSession > Personal > System` so `chemdb`'s `DBFindMolSubFromString` finds staged intermediates with zero C changes.
  - Added fast batch `checkNamesExist()` and reusable `pruneSearchKeysDoc()`.
- **[temp-molecule-store.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/temp-molecule-store.js)** & **[temp-molecule-routes.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/temp-molecule-routes.js)**:
  - Multi-molecule batch SDF normalizer (`buildBatchSdfPayload`) + REST endpoints: `POST /api/db/checkNamesExist`, `POST /api/temp-molecules/stage` (1 single `chemdb` store call per step), `GET /api/temp-molecules/session/:id`, `DELETE` / `POST .../delete` (supports `?fromStep=k` and `keepalive` tab-close), `DELETE .../session/:id/:moleculeName`, and `POST /api/temp-molecules/promote`.
- **[session-housekeeping.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/session-housekeeping.js)**:
  - Unified broken-session cleanup job (`runHousekeepingSweep`) that sweeps **both** expired `temp_sessions` (24h inactivity TTL) and orphaned `/tmp` job workspaces in one place.
  - Triggered 3 ways: periodic 30-min in-process timer, opportunistic throttled background check on `/api/temp-molecules/stage` (handles Cloud Run cold starts), and explicit `POST /api/admin/housekeeping/sweep` (Admin JWT or `X-Housekeeping-Secret` header for Cloud Scheduler).
- **[server.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js)** & **[admin-integrity.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/admin-integrity.js)**:
  - Wired all routes, CORS headers (`X-React-Temp-Session`, `X-Housekeeping-Secret`), and session TTL touch on `/api/run-submechanism`.
  - Fixed the pre-existing `SearchKeys` leak so both `executeRecordDeletion` and `purge_all_temporary_records` also prune deleted entries from `users/{uid}/searchkeys/{dbName}`.

#### 2. Frontend Services, Pathway Editor, Test Reaction Pattern & Admin Panel (`REACTInterface`)
- **[react-cloud-api.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/react-cloud-api.service.ts)** & **[target-molecule.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/target-molecule.service.ts)**:
  - Added `tempSessionId` support to `runSubmechanismFromPath` and naming/staging/cleanup/promote helpers (`Tmp_<PathwayShort>_S<step>_<mol>`, e.g. `Tmp_OlefinDecompToRadicalV3_S1_PP2`, and `Tmp_<alias>` / `Tmp_Target`).
- **[mechanism-pathway-creator.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/mechanism-pathway-creator/mechanism-pathway-creator.component.ts)**, **[.html](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/mechanism-pathway-creator/mechanism-pathway-creator.component.html)**, **[.scss](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/mechanism-pathway-creator/mechanism-pathway-creator.component.scss)**:
  - After each step completes, runs `checkNamesExist` to detect uncataloged intermediates (`PP2`, `PP4`, `PP5`), badges them as `TEMP -> Tmp_<PathwayShort>_S1_PP2`, and cascades the temporary names to Step 2.
  - **Just-in-time batch staging**: Right before Step 2 executes, stages all missing intermediates from Step 1 in a single `chemdb` call, cached for instant Step 2 re-runs.
  - Added a collapsible **Temp Molecules (N)** drawer in the header with **2D Ketcher View**, **Rename**, **Save to Catalog (Promote)**, **Delete**, and **Clear All Temp**.
  - Automatic cleanup on `rejectStep`, step re-run (`fromStep`), `createNewPathway`, `loadSelectedPathway`, `ngOnDestroy`, and `window:beforeunload` (`keepalive`).
- **[test-reaction-pattern.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/test-reaction-pattern/test-reaction-pattern.component.ts)**:
  - Migrated off writing `Temp_<timestamp>` into permanent `Molecules` to the isolated `temp_sessions` overlay (`Tmp_<alias>` / `Tmp_Target`) with `beforeunload` + `ngOnDestroy` cleanup and `promoteFromTempSession`.
- **[administration-panel.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/administration-panel/administration-panel.component.ts)** & **[.html](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/administration-panel/administration-panel.component.html)**:
  - Added the **Broken-Session Housekeeping & Temporary Sessions** card with **Sweep Expired & Orphans** and **Purge All Temp Sessions** buttons.

#### 3. Firestore Security Rules
- **[firestore.rules](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/firestore.rules)** (updated via `firestore-rules-author`): Added `canReadTempSession(uid)` and explicit owner/Admin-read, client-write-denied (`allow write: if false`) rules for `users/{uid}/temp_sessions/{sessionId}` and its nested `molecules`, `searchkeys`, and `meta` subcollections.

### Verification
- `node --check` on all 6 modified/new backend files: **passed**
- `node --test REACTCLOUD/orchestrator/*.test.js` ([scoped-db-resolver.test.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/scoped-db-resolver.test.js) + [temp-molecule-store.test.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/temp-molecule-store.test.js)): **5/5 passing**
- `cd REACTInterface && ./node_modules/.bin/ngc --noEmit -p tsconfig.app.json`: **0 errors**

### To Pick Up & Deploy
- **Local**: Restart the REACT orchestrator with `./start_react_stack.sh --restart` (Angular dev server reloads automatically).
- **Cloud**: When ready, validate & deploy rules (`cd REACTInterface && firebase deploy --only firestore:rules`), then deploy backend and frontend (`./deploy_reactcloud.sh` and `./deploy_hosting.sh`).
# Implementation Plan: Unified Temporary Molecule Management

## 1. Problem Statement & Root Cause

When testing multi-step mechanisms interactively in the **Mechanism Pathway Editor** (`MechanismPathwayCreatorComponent`), each step executes as an independent `chemdb` process:

1. **Step 1** (`job_1796640260467_gbxjz`) runs `CallChain` and generates intermediate products that do not yet exist in the database. Inside the C engine ([molgrph2.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/molecules/molgrph2.c#L46-L52)), `chemdb` auto-names them `PP2`, `PP4`, `PP5` and writes their full V2000 structures to Step 1's output `.sdf` file.
2. When Step 1 is accepted, `MechanismPathwayCreatorComponent` cascades `['PP2', 'PP4', 'PP5']` into Step 2's `inputMolecules`.
3. **Step 2** (`job_1796640317262_6frz7`) spawns a new `chemdb` process with `InitialMolecules = PP2,PP4,PP5`. Inside [genrxn.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/genrxn.c#L448-L453), `DBFindMolSubFromString` queries `/api/db/fetchSearchKeys` and `/api/db/fetch` for `Molecules` — and fails with:
   ```text
   Molecule not found: 'PP5'
   Molecule not found: 'PP2'
   Molecule not found: 'PP4'
   ```

The exact same fundamental requirement appears in **Test Reaction Pattern** (`TestReactionPatternComponent`) whenever a user draws an uncataloged molecule in Ketcher: `chemdb` requires every initial reactant to exist in the database with pre-computed semi-empirical properties, atom classifications, and molecular graphs (produced by `storeMoleculesInDatabase`).

### Why Simply Writing `PP2`/`Temp_*` into `Molecules` Is Dangerous
Today's ad-hoc `Temp_<timestamp>` approach in `TargetMoleculeService` has five structural weaknesses:
- **Catalog & System DB Pollution**: Writes directly into `databases/Molecules/records` (and if an Admin's active `writeScope` is `'system'`, temporary molecules can leak into the shared **System** database).
- **Name Collisions**: `chemdb` restarts `PP<count>` numbering on every step and every pathway. Storing raw `PP2` collides across steps (`Step 1 PP2` vs `Step 2 PP2`), across pathways, and across concurrent tabs.
- **False Positive Existence Matches**: Writing into `DB-Index-MoleculeIDs` causes future `ExistenceCheck` and `CallChain` runs to falsely match temporary records as permanent catalog species.
- **Leaked `SearchKeys` on Delete**: Currently, both `executeRecordDeletion` ([server.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L5050-L5111)) and `purge_all_temporary_records` ([admin-integrity.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/admin-integrity.js#L666-L710)) delete the record and prune `DB-Index-MoleculeIDs`, **but do not prune `users/{uid}/searchkeys/Molecules`**, leaving ghost search keys behind.
- **Orphaned Records on Tab Close / Crash**: Client-only `ngOnDestroy` cleanup never runs if a user closes the browser tab, refreshes, or loses connectivity.

---

## 2. Proposed Architecture: Session-Scoped Temporary Overlay (Zero C Engine Changes)

Because `DBFindMolSubFromString` ([dbmolsearch.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/dbmolsearch.c#L760-L785)) resolves reactant names strictly through `SearchKeyElement` (`/api/db/fetchSearchKeys` + `/api/db/fetch`), while `ExistenceCheck` and catalog identification use `DB-Index-MoleculeIDs`, we can isolate temporary molecules completely inside `REACTCLOUD/orchestrator/scoped-db-resolver.js` **without modifying a single line of C code**.

```mermaid
flowchart TD
    UI["Angular UI (Pathway Editor / Test Pattern)"]
    UI -- "1. POST /api/temp-molecules/stage (tempSessionId, batch SDF)" --> Orch["REACTCLOUD Orchestrator"]
    Orch -- "2. Run 1x chemdb storeMoleculesInDatabase (tempWrite=true)" --> ChemDB1["chemdb (Store)"]
    ChemDB1 -- "IPC: generateNextID (9,000,000+), store, storeSearchKeys" --> Resolver["ScopedDatabaseResolver"]
    Resolver -- "Routes ONLY to Personal temp_sessions" --> TempFS["Firestore: users/{personalUid}/temp_sessions/{sessionId}"]
    Resolver -. "Skips permanent DB-Index-MoleculeIDs" .-> PermIdx["Permanent Catalog & System DB (Untouched)"]

    UI -- "3. POST /api/run-submechanism (tempSessionId, inputs)" --> Orch2["REACTCLOUD Orchestrator"]
    Orch2 -- "4. Run chemdb CallChain (tempSessionId active)" --> ChemDB2["chemdb (CallChain)"]
    ChemDB2 -- "IPC: fetchSearchKeys & fetch" --> Resolver2["ScopedDatabaseResolver"]
    Resolver2 -- "Merges TempSession > Personal > System" --> ChemDB2
```

### 2.1 Firestore Data Model
Every temporary session lives **exclusively under the caller's Personal namespace** (`users/{personalUid}`), regardless of whether the user is an Admin or has `writeScope='system'`:

```text
users/{personalUid}/temp_sessions/{sessionId}
  ├── sessionId:     "pw_AldehydeDecomp_k8x3m2"   // or "rxnpat_a9f4c1"
  ├── source:        "pathway_step" | "reaction_pattern_test"
  ├── label:         "AldehydeDecomposition"
  ├── moleculeCount: 3
  ├── createdAt:     Timestamp / ISO string
  ├── lastUsedAt:    Timestamp / ISO string
  ├── expiresAt:     Timestamp (lastUsedAt + 24h TTL)
  │
  ├── molecules/{id}                              // ID range: 9,000,000+ (TEMP_ID_START)
  │     ├── ID, Name, ... (full chemdb MoleculeInfo JSON)
  │     ├── isTemporary: true
  │     ├── tempSessionId: "pw_AldehydeDecomp_k8x3m2"
  │     ├── displayAlias:  "PP2"                  // Original chemdb label or user label
  │     ├── stepIndex:     1                      // Step that created it (0 for target)
  │     ├── sdfContent:    "..."                  // Stored for instant 2D preview & 1-click Promote
  │     └── createdAt / updatedAt
  │
  └── searchkeys/Molecules                        // Session-only SearchKeys delta (never touches permanent searchkeys!)
```

### 2.2 ID Range Partitioning
| Scope | ID Range | Visibility |
| :--- | :--- | :--- |
| **System Baseline** | `10,000 – 999,999` | All users (read-only) |
| **Personal Catalog** | `1,000,000 – 8,999,999` | Owning user across all workflows |
| **Temporary Session** | `9,000,000+` (`TEMP_ID_START`) | **Only** jobs explicitly passing `tempSessionId` |

### 2.3 Exact Resolver Routing Rules (`scoped-db-resolver.js`)
Extend `activeJobScopes` to carry `{ viewScope, writeScope, isAdmin, tempSessionId, tempWrite }`:
- **`tempWrite === true`** (active only during `/api/temp-molecules/stage`):
  - `generateNextID('Molecules')`: allocates sequentially from `9,000,000+` within `temp_sessions/{tempSessionId}/molecules`.
  - `storeRecord('Molecules', ...)`: writes to `users/{personalUid}/temp_sessions/{tempSessionId}/molecules/{id}` with `isTemporary: true`, `tempSessionId`, and touches `lastUsedAt` / `expiresAt`.
  - `storeSearchKeys('Molecules', ...)`: strips both System and Personal permanent keys, saving **only** the session's temporary SearchKeys into `users/{personalUid}/temp_sessions/{tempSessionId}/searchkeys/Molecules`.
  - `storeObjectIDClass('DB-Index-MoleculeIDs', ...)`: **no-op** (returns `status: 'OK'` without writing to permanent `DB-Index-MoleculeIDs`), guaranteeing temporary molecules never appear in `ExistenceCheck` or catalog structure matching.
- **`tempSessionId` present on read** (active during Step $k$ `run-submechanism` or `TestReactionPattern`):
  - `fetchSearchKeys('Molecules')`: merges `System -> Personal -> temp_sessions/{tempSessionId}/searchkeys/Molecules`.
  - `fetchRecord('Molecules', key)`: checks `temp_sessions/{tempSessionId}/molecules` first, then Personal, then System.
  - Refreshes `lastUsedAt` and `expiresAt` (`now + 24h`) on the session document.
- **All other calls** (`listSummary`, `ExistenceCheck`, other tabs, other pathways):
  - Never see `temp_sessions/*`. Catalog browsers, autocomplete selectors, and other tabs stay 100% clean.

---

## 3. Naming Convention & Aliasing Strategy

To prevent collisions across multi-step pathways while keeping generated `.mech` equations readable and safe for `chemdb`'s C string buffers (and CHEMKIN's compact species-name conventions):

| Workflow | Raw Input | Stored Temporary Name | Length / Collision Safety |
| :--- | :--- | :--- | :--- |
| **Pathway Step $k$ Intermediate** | `PP2`, `PP4`, `PP5` from Step 1 | `Tmp_S1_PP2`, `Tmp_S1_PP4`, `Tmp_S1_PP5` | Short (10 chars); Step 2's `PP2` becomes `Tmp_S2_PP2` — zero cross-step collision |
| **Pathway Step Intermediate (User Renamed)** | User renames `PP2` → `2-pentenyl` | `Tmp_S1_2-pentenyl` | Clean chemical readability in Step 2+ reaction equations |
| **Test Reaction Pattern (Named)** | User enters `my-alkene` | `Tmp_my-alkene` | Sanitized `[A-Za-z0-9_-]`, max 32 chars; session-isolated so no timestamp clutter needed |
| **Test Reaction Pattern (Unnamed)** | Blank / `Target_Molecule` | `Tmp_Target` | Clean equation display (`Tmp_Target + OH = ...`) instead of `Temp_1796640260467` |

### Naming Rules & Normalization
1. **Canonical Temporary Prefix**: All new temporary molecules start with `Tmp_`.
2. **Unified Detection Regex** (shared by `TargetMoleculeService`, `scoped-db-resolver.js`, and `admin-integrity.js`):
   ```js
   const TEMP_MOLECULE_NAME_RE = /^(_?tmp_|_?temp_|temporary$|target_molecule$)/i;
   ```
3. **SDF Header Normalization**: Whenever molecules are staged into `chemdb`, each SDF block has Line 1 forced to a sequential integer (`1`, `2`, `3`, …) and Line 3 (`lines[2]`) set to the exact staged name (`Tmp_S1_PP2`) to match `REACTCLOUD/molprops/molread.c`.
4. **Transparent Display Mapping in UI**:
   - In Step 1's output chip list, `PP2` displays with a subtle amber `TEMP` badge (tooltip: *"Not in database — will be staged as `Tmp_S1_PP2` for Step 2"*).
   - When Step 1 is accepted, Step 2's input chips show `Tmp_S1_PP2`, `Tmp_S1_PP4`, `Tmp_S1_PP5` (or display alias `PP2` mapped cleanly to `Tmp_S1_PP2` when calling `chemdb`).
   - Any temporary molecule can be **renamed** inline before Step 2 runs, or **promoted to the permanent Personal/System catalog** with 1 click (re-storing it in the permanent `Molecules` DB under a permanent name and replacing the chip in Step 2).

---

## 4. End-to-End Multi-Step Execution Flow (Just-In-Time Batch Staging)

```mermaid
sequenceDiagram
    participant User
    participant UI as MechanismPathwayCreator
    participant API as REACTCLOUD Orchestrator
    participant DB as Firestore (temp_sessions)

    User->>UI: Click "Test Step 1" (target: butane)
    UI->>API: POST /api/run-submechanism (tempSessionId)
    API-->>UI: Reactions + .sdf containing PP2, PP4, PP5
    UI->>API: POST /api/db/checkNamesExist (["PP2","PP4","PP5"], tempSessionId)
    API-->>UI: { missing: ["PP2","PP4","PP5"] }
    Note over UI: Marks PP2, PP4, PP5 as uncataloged (TEMP badge)

    User->>UI: Accept Step 1 & click "Test Step 2"
    UI->>API: POST /api/temp-molecules/stage (tempSessionId, [Tmp_S1_PP2, Tmp_S1_PP4, Tmp_S1_PP5] + SDFs)
    Note over API: Concatenates all 3 SDFs -> 1x chemdb storeMoleculesInDatabase (tempWrite=true)
    API->>DB: Write 3 molecules (IDs 9000001..3) + session searchkeys
    API-->>UI: { staged: ["Tmp_S1_PP2", "Tmp_S1_PP4", "Tmp_S1_PP5"] }

    UI->>API: POST /api/run-submechanism (tempSessionId, inputs: "Tmp_S1_PP2,Tmp_S1_PP4,Tmp_S1_PP5")
    Note over API: Resolver overlays temp_sessions/{sessionId} onto Personal + System
    API-->>UI: Step 2 succeeds! (Zero "Molecule not found" errors)
```

### Why Just-In-Time Batch Staging?
- **No wasted runs on rejected drafts**: If a user runs Step 1 and clicks *Reject*, nothing was written to Firestore.
- **Single `chemdb` invocation per step**: Combining `PP2`, `PP4`, `PP5` into one multi-record `.sdf` file (separated by `$$$$`) stores all 3 molecules in **1** `chemdb` call instead of 3 sequential calls (~3× faster).
- **Idempotent on Step 2 re-runs**: If the user tweaks Step 2's reaction patterns and re-runs Step 2, `Tmp_S1_PP2`, `Tmp_S1_PP4`, `Tmp_S1_PP5` are already cached in `tempSessionId` — Step 2 executes immediately with zero re-staging.
- **Pathway Saving stays 100% clean**: `buildReadChainSet()` ([mechanism-pathway-creator.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/mechanism-pathway-creator/mechanism-pathway-creator.component.ts#L984-L996)) already saves only `auxMolecules` and `reactionPatterns` into `MechanismPathway` (never step test `inputMolecules`), so `Tmp_S1_*` names never leak into saved reusable pathways.

---

## 5. Multi-Layer Deletion & Lifecycle Cleanup Strategy

Because browser sessions can terminate unexpectedly, temporary molecules are cleaned up by **four redundant layers**:

| Layer | Trigger | Action |
| :--- | :--- | :--- |
| **1. Step & UI Lifecycle** | • Step $k$ is **Rejected** or **Re-run**<br/>• User clicks **Create New**, **Load Pathway**, or **Reset**<br/>• User clicks **Discard** in Test Reaction Pattern | • Deletes temp molecules with `stepIndex >= k` (and rebuilds session `searchkeys`)<br/>• Deletes entire `temp_sessions/{sessionId}` immediately |
| **2. View Leave / Tab Close** | • Angular `ngOnDestroy()`<br/>• `window:beforeunload` event | • `DELETE /api/temp-molecules/session/:sessionId`<br/>• `fetch(..., { method: 'DELETE', keepalive: true })` so closing the tab still cleans up on the server |
| **3. Server-Side TTL Sweeper** | • Periodic background timer in `REACTCLOUD/orchestrator` (every 30 min, alongside existing `/tmp` orphan sweeper)<br/>• Optional Firestore native TTL policy on `expiresAt` | • Queries `collectionGroup('temp_sessions').where('expiresAt', '<=', now)`<br/>• Recursively deletes expired `molecules/*`, `searchkeys/*`, and session docs (default **24h** inactivity TTL) |
| **4. User & Admin Controls** | • Toolbar chip **"Temp Molecules (N)"** in Pathway Editor / Test Pattern<br/>• **Admin Panel** Integrity tab | • Inspect staged temp molecules, **Promote to Permanent Catalog**, or **Clear Session Now**<br/>• Admin Panel shows both legacy `Temp_*` records in permanent `Molecules` AND active/expired `temp_sessions`, with one-click **Purge** |

### Bonus Bugfix Included (SearchKeys Leak on Delete)
- Fix `executeRecordDeletion` ([server.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L5050-L5130)) and `purge_all_temporary_records` ([admin-integrity.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/admin-integrity.js#L666-L710)) to also remove deleted record entries (by `DBKey.ID` and `Search.Name`) from `users/{uid}/searchkeys/{dbName}`.

---

## 6. Phased Implementation Roadmap & Files Affected

### Phase 1: Backend Session Overlay & REST API (`REACTCLOUD/orchestrator`)
1. **[scoped-db-resolver.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/scoped-db-resolver.js)**:
   - Add `TEMP_ID_START = 9000000` and extend `setActiveJobScope` / `resolveScopeContext` with `tempSessionId` and `tempWrite`.
   - Route `generateNextID`, `storeRecord`, `storeSearchKeys`, `storeObjectIDClass` when `ctx.tempWrite === true` to `users/{personalUid}/temp_sessions/{tempSessionId}/...`.
   - Overlay `temp_sessions/{tempSessionId}` in `fetchRecord` and `fetchSearchKeys` when `ctx.tempSessionId` is active.
   - Add `checkNamesExist(ctx, { dbName, names })` helper for fast batch existence checks without spawning `chemdb`.
2. **New module `REACTCLOUD/orchestrator/temp-molecule-store.js`**:
   - Encapsulates session CRUD (`ensureSession`, `listSessionMolecules`, `deleteSession`, `deleteSessionStepMolecules`, `pruneSearchKeysForRecords`, `sweepExpiredSessions`).
   - Runs periodic 30-min TTL sweep (24h inactivity expiry).
3. **[server.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js)**:
   - Add endpoints:
     - `POST /api/db/checkNamesExist` — fast batch check against Personal + System + optional `tempSessionId`.
     - `POST /api/temp-molecules/stage` — accepts `{ tempSessionId, source, label, stepIndex, molecules: [{ name, displayAlias, sdfContent }] }`, normalizes SDF headers, builds one combined `.sdf`, runs `chemdb` `storeMoleculesInDatabase` with `tempWrite: true`, persists metadata + `sdfContent`.
     - `GET /api/temp-molecules/session/:sessionId` — lists active temp molecules in the session.
     - `DELETE /api/temp-molecules/session/:sessionId` — deletes entire session (or `?fromStep=k` to invalidate downstream steps).
     - `DELETE /api/temp-molecules/session/:sessionId/:moleculeName` — deletes a single temp molecule and prunes session `searchkeys`.
     - `POST /api/temp-molecules/promote` — promotes a temp molecule into permanent Personal (or System for Admin) `Molecules` DB under a user-chosen name and removes it from the temp session.
   - Pass `tempSessionId` from `POST /api/run-submechanism` (and `POST /api/run-commands`) into `setActiveJobScope`.
   - Fix `executeRecordDeletion` to prune `users/{uid}/searchkeys/{dbName}`.
4. **[admin-integrity.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/admin-integrity.js)**:
   - Unify temporary-name regex (`Tmp_*`, `Temp_*`, `Temporary`, `Target_Molecule`, `isTemporary: true`).
   - Fix `purge_all_temporary_records` to also prune `searchkeys/{dbName}`.
   - Add audit visibility + remediation action `purge_expired_temp_sessions` / `purge_all_temp_sessions`.
5. **Unit tests**: Add `REACTCLOUD/orchestrator/temp-molecule-store.test.js` covering ID range isolation (`9,000,000+`), System DB write protection for Admins, `SearchKeys` overlay/isolation, step-index invalidation, TTL expiry sweep, and permanent `SearchKeys` pruning on delete.

### Phase 2: Shared Frontend Service (`REACTInterface`)
1. **New/Enhanced Service ([target-molecule.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/target-molecule.service.ts) + [react-cloud-api.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/react-cloud-api.service.ts))**:
   - Add `TempMoleculeSessionService` (or extend `TargetMoleculeService`) with:
     - `createSessionId(prefix)`
     - `checkNamesExist(names, tempSessionId)`
     - `stageMolecules(tempSessionId, molecules, meta)`
     - `clearSession(tempSessionId, { keepalive?: boolean })`
     - `clearFromStep(tempSessionId, fromStepIndex)`
     - `promoteMolecule(tempSessionId, tempName, permanentName)`
   - Update `ReactCloudApiService.runSubmechanismFromPath(...)` to accept optional `tempSessionId`.

### Phase 3: Mechanism Pathway Editor Integration (`MechanismPathwayCreatorComponent`)
1. **[mechanism-pathway-creator.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/mechanism-pathway-creator/mechanism-pathway-creator.component.ts)** & **[.html](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/mechanism-pathway-creator/mechanism-pathway-creator.component.html)**:
   - Manage `tempSessionId` lifecycle (`ngOnInit`, `createNewPathway`, `loadSelectedPathway`, `resetAll`, `ngOnDestroy`, and `@HostListener('window:beforeunload')`).
   - After Step $k$ completes: run `checkNamesExist` on `step.generatedMolecules` and tag uncataloged intermediates (`isTemp = true`, `stagedName = Tmp_S{k}_{name}`, retaining `sdfContent`).
   - On `rejectStep(k)` or re-running Step $k$: call `clearFromStep(tempSessionId, k + 1)` to remove invalidated intermediates.
   - Right before Step $k$ executes (`runStepTest`): collect any `finalInputs` that are uncataloged and not yet staged in `tempSessionId`, call **one batch `stageMolecules(...)`**, and pass `tempSessionId` to `runSubmechanismFromPath`.
   - Add a compact **"Temporary Molecules (N)"** badge/panel in the Pathway Editor header showing staged intermediates with **2D Preview**, **Rename**, **Promote to Permanent Catalog**, and **Clear All** actions.

### Phase 4: Migrate `TestReactionPatternComponent` & Update Admin Panel
1. **[test-reaction-pattern.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/test-reaction-pattern/test-reaction-pattern.component.ts)**:
   - Switch from writing `Temp_<timestamp>` into permanent `Molecules` to staging `Tmp_<alias>` / `Tmp_Target` into a `tempSessionId` via `POST /api/temp-molecules/stage`.
   - Wire "Save to Catalog" button to `POST /api/temp-molecules/promote` and "Discard" / `ngOnDestroy` / `beforeunload` to `DELETE /api/temp-molecules/session/:id`.
2. **[administration-panel.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/administration-panel/administration-panel.component.ts)** & **[.html](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/administration-panel/administration-panel.component.html)**:
   - Surface active/expired `temp_sessions` alongside legacy `Temp_*` records with a one-click cleanup button.
3. **Firestore Security Rules** (if client-side rules need explicit coverage):
   - Delegate `firestore.rules` update to `firestore-rules-author` subagent so `users/{uid}/temp_sessions/{sessionId}/**` has explicit owner-only rules (Admin SDK on the orchestrator already has access).

---

## 7. Verification Plan
1. **Backend Unit Tests**: `node --test REACTCLOUD/orchestrator/temp-molecule-store.test.js` verifying session isolation, `9,000,000+` IDs, Admin System-DB protection, `DB-Index-MoleculeIDs` exclusion, TTL sweep, and `SearchKeys` cleanup on delete.
2. **Frontend Type-Check & Specs**: `cd REACTInterface && ./node_modules/.bin/ngc --noEmit -p tsconfig.app.json`.
3. **End-to-End Mechanism Pathway Test** (reproducing the exact reported scenario):
   - Run Step 1 producing uncataloged `PP2`, `PP4`, `PP5`.
   - Verify `PP2`, `PP4`, `PP5` show `TEMP` badges and do **not** appear in the Molecules catalog or `DB-Index-MoleculeIDs`.
   - Accept Step 1 and run Step 2 → verify all 3 are batch-staged as `Tmp_S1_PP2`, `Tmp_S1_PP4`, `Tmp_S1_PP5` in one `chemdb` store call and Step 2 executes with **zero** `Molecule not found` errors.
   - Verify re-running Step 2 skips re-staging, promoting one molecule moves it cleanly to Personal catalog, and resetting/leaving the page deletes the entire `temp_sessions/{sessionId}` document tree.

---

## 8. Design Decisions to Confirm Before Implementing

1. **Naming format for cascaded intermediates**: Is `Tmp_S1_PP2` (Step-numbered prefix, e.g. `Tmp_S1_PP2`, `Tmp_S1_PP4`, `Tmp_S1_PP5`, with optional inline rename) your preferred convention, or would you prefer another prefix (e.g., `<PathwayShort>_S1_PP2` or keeping raw `PP2` inside the isolated session)?
   - *Note*: Even inside an isolated session, `Tmp_S1_PP2` prevents Step 1's `PP2` and Step 2's `PP2` from colliding in Step 3, and makes it unmistakable in `.mech` files which species are temporary.
2. **Default TTL for abandoned sessions**: Is **24 hours** of inactivity a good default before the server sweeper automatically deletes forgotten sessions (in addition to immediate cleanup on tab close / reset / reject)?
3. **Staging timing**: Should Step 1 intermediates be staged **just-in-time when Step 2 runs** (avoids wasting `chemdb` calls on rejected Step 1 drafts, recommended) or immediately upon clicking **Accept Step 1**?

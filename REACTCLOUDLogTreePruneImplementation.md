# Implementation Plan: Hierarchical Execution Log Tree, Category Subdivision Table & Job Deduplication

## 1. Goal & Current State Analysis

Currently, [`LoggingAdminComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/logging-admin/logging-admin.component.html) displays execution logs in **Job View** as a flat, chronological linear list of `jobId` cards, filtered mainly by **Access Mode** (`read-only` / `db-modifying`), **Status**, and free-text search.

Meanwhile, the Orchestrator ([`server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L1034-L1146)) already classifies every execution into one of **12 `jobCategory` values** in `TASK_OUTPUT_CATALOG`, and for mechanism jobs it already persists `mechName`, `molecule`, and `rootName`. However:
- `run-commands` and `run-input` endpoints pass `null` for metadata, so entity type (e.g., `Molecule`, `Substructure`, `ReactionPattern`) and target name (e.g., `butane`, `PrintRxnPatternsList`) are not stored as structured fields on `LogJobDocument`.
- The existing `Storage View` tree (`buildLogTree`) groups strictly by `User → Access Mode → Date → Job`, ignoring `jobCategory` and target names.
- Repeated runs of the same job (e.g., retrying `submechanism_generation` for `butane` + `BasicLowTemperatureV3` while fixing errors) clutter the list with multiple nearly identical entries.

This plan introduces:
1. A **Tree-Based Job Explorer** in `Job View` (replacing the linear list).
2. A **Declarative Category Subdivision Table** defining how each `jobCategory` is broken down into subcategories and unique job signatures.
3. **Same-Job Deduplication / Retention** so repeated runs of the same job don't clutter the view (or storage).

---

## 2. Proposed Category Subdivision Table

Every `jobCategory` from `TASK_OUTPUT_CATALOG` maps to a structured 2- or 3-level hierarchy and a canonical `jobSignature` (used to identify when two executions are the **"same" job**):

| `jobCategory` | Display Label | Access Mode | Level 2 (Subcategory / Group) | Level 3 (Target / Leaf Label) | Canonical `jobSignature` (Same-Job Key) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `submechanism_generation` | Submechanism Generation | `db-modifying` | `molecule` (e.g. `butane`) | `rootName` / `mechName` (e.g. `BasicLowTemperatureV3`) | `submechanism_generation::<molecule>::<rootName>` |
| `mechanism_combine` | Combine Submechanisms | `db-modifying` | `mechName` (e.g. `butane-combined`) | `rootName` or submech count | `mechanism_combine::<mechName>` |
| `format_check` | Catalog Format Check | `read-only` | `entityType` (`Molecule` / `Substructure` / `RxnPattern` / `Other`) | `targetName` / `inputFile` | `format_check::<entityType>::<targetName>` |
| `catalog_print` | Catalog Print / Query | `read-only` | `entityType` (`Molecules` / `Substructures` / `RxnPatterns` / `Reactions` / `Mechanisms`) | `targetName` or `List All` | `catalog_print::<entityType>::<targetName>` |
| `catalog_store` | Catalog Storage | `db-modifying` | `entityType` (`Molecules` / `Substructures` / `RxnPatterns` / `Reactions`) | `targetName` / `inputFile` | `catalog_store::<entityType>::<targetName>` |
| `thermo_calc` | Thermodynamics Calculation | `read-only` | `thermoType` (`Benson` / `NASA` / `General`) | `targetName` (molecule/table) | `thermo_calc::<thermoType>::<targetName>` |
| `thermo_store` | Thermodynamics Storage | `db-modifying` | `thermoType` (`Benson` / `NASA` / `General`) | `targetName` | `thermo_store::<thermoType>::<targetName>` |
| `mechanism_query` | Mechanism Query | `read-only` | `targetName` (mechanism/pathway) | `inputFile` / operation | `mechanism_query::<targetName>` |
| `mechanism_store` | Mechanism Storage | `db-modifying` | `targetName` (mechanism/pathway) | `inputFile` / operation | `mechanism_store::<targetName>` |
| `script_runner` | Generic Script Runner | `read-only` | `inputFile` (or `Ad-hoc Script`) | `root` / script name | `script_runner::<inputFile>::<root>` |
| `db_mutation` | Database Mutation | `db-modifying` | `entityType` / `operation` | `targetName` | `db_mutation::<entityType>::<targetName>` |
| `read_query` | Database Read Query | `read-only` | `entityType` / `operation` | `targetName` | `read_query::<entityType>::<targetName>` |

> [!NOTE]
> **Backwards Compatibility for Existing Logs**: For historical Firestore job documents created before this change (which don't yet have `subCategory`, `targetName`, or `jobSignature` fields), the frontend/backend will infer them automatically from existing fields (`molecule`, `rootName`, `mechName`, `files[].filename`, and `inputFiles`).

---

## 3. Design Questions & Options (Please Review & Comment)

### Question 1: What should the Tree Hierarchy look like in Job View?

* **Option 1A (Recommended — Category-First Tree, Collapsed by Default)**:
  ```text
  📁 Submechanism Generation (4)
    └─ 📁 butane (2)
         ├─ ✅ BasicLowTemperatureV3  (latest • 14:22)  [+2 older]
         └─ ❌ HighTempV1             (latest • 11:05)
  📁 Catalog Format Check (6)
    └─ 📁 Molecules (4)
         ├─ ✅ propane                (latest • 10:15)
         └─ ✅ butane                 (latest • 09:50)
  ```
  * **Why**: Puts what you actually did (`Category → Subcategory → Target`) at the top level instead of forcing an extra click through `read-only` / `db-modifying`. Access Mode remains a filter dropdown and a compact pill badge on each node.

* **Option 1B (Access Mode at Root)**:
  `Access Mode (DB Modifying / Read Only)` → `Category` → `Subcategory` → `Target / Job`
  * **Why**: Mirrors the Firestore/GCS partition path directly, keeping read-only queries visually separated from DB-modifying runs.

* **Option 1C (Category-First Default + "Group By" Switcher)**:
  Default to **Option 1A**, and provide a compact `Group By:` dropdown (`Category`, `Access Mode → Category`, `Date → Category`).
  * **Why**: Best of both worlds with minimal extra UI complexity.

---

### Question 2: How should Repeated Runs of the "Same" Job be handled?

* **Option 2A (Recommended — Collapse Older Runs in UI + Optional 1-Click "Prune Superseded" Action)**:
  - **Default display**: Each `(jobCategory, jobSignature)` leaf shows **only the most recent run**. If older runs exist, a small pill like `(+3 earlier)` lets you expand them on demand (for debugging/comparing error logs).
  - **Cleanup**: A **"Prune Superseded Runs"** button in the toolbar (and per-group trash icon) permanently deletes all non-latest runs from all 3 Firestore paths + GCS (following the `REACTCloudLoggingStrategy` 5-step deletion rules).
  - **Safety**: Never accidentally deletes a previous `SUCCESS` run just because a new experimental run failed.

* **Option 2B (Automatic Backend Replacement on Every New Run)**:
  - When a new job finishes in `persistUserWorkspace()` ([`server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L1154)), the Orchestrator automatically looks up previous jobs with the same `(userId, jobCategory, jobSignature)` and deletes them (all 3 Firestore locations + GCS prefix), keeping **strictly 1 stored log** per signature.
  - *If you prefer Option 2B, please specify*:
    - **2B-i**: Always replace previous runs (even if the new run `FAILED` and the old run `SUCCEEDED`).
    - **2B-ii**: Only auto-delete previous runs if the previous run `FAILED` **or** the new run `SUCCEEDED` (protects the last known good run).

* **Option 2C (Per-Category Retention Policy in the Table)**:
  - Combine 2A and 2B by adding a `retentionMode` column to the Category Subdivision Table (e.g., `replace_previous` for `submechanism_generation`, `format_check`, `catalog_print`; `keep_history` for `catalog_store`, `mechanism_combine`).

---

### Question 3: How should the Category Subdivision Table be managed?

* **Option 3A (Recommended — Shared Declarative Config Table in Code + Read-Only Reference View)**:
  - Define a single, clean declarative table (`JOB_CATEGORY_TAXONOMY`) in the backend (exposed via `GET /api/logs/taxonomy` or `/api/task-catalog`) and consumed by the frontend tree builder.
  - Optionally show a collapsible **"Category Rules"** info modal/table in the Logging UI so you can inspect how categories map to subcategories and signatures.
  - **Why**: Zero sync drift between backend metadata extraction and frontend tree rendering; easy to extend whenever a new task is added.

* **Option 3B (Admin-Editable Subdivision Table Stored in Firestore)**:
  - Store the category subdivision & retention rules in Firestore (`config/logTaxonomy`) and add an editable table tab inside Logging Administration so an admin can change grouping fields or retention policies live without redeploying.
  - **Why**: Maximum flexibility, though slightly more backend/UI code to build and validate.

---

### Question 4: What should define the "Same" Job for `submechanism_generation`?

* **Option 4A (Recommended — `molecule` + `rootName`)**:
  - E.g., `butane` + `BasicLowTemperatureV3` is one job group, while `propane` + `BasicLowTemperatureV3` is a separate job group.
* **Option 4B (`mechName` only)**:
  - Uses the output mechanism name (`butane-BasicLowTemperatureV3`), which usually combines both anyway, unless the user overrides `mechName`.
* **Option 4C (`rootName` only)**:
  - Groups all runs of `BasicLowTemperatureV3` together regardless of molecule.

---

### Question 5: Tree Expansion State & Super-Admin User Grouping

* **Default Expansion**: Should all top-level category groups start **collapsed** by default (matching your Browse Pathway Tree preference), and automatically expand matching branches when you type in the search box?
* **Super-Admin Multi-User View**: When logged in as Super Admin viewing all users' logs, should `User` be a filter dropdown (defaulting to "My Logs" or "All Users") rather than an extra root tree level, or should `User` be the top level of the tree?

---

## 4. Technical Architecture (Post-Decision Implementation Blueprint)

### Phase 1: Backend Metadata Enrichment (`REACTCLOUD/orchestrator/server.js`)
1. **Extend `TASK_OUTPUT_CATALOG` → Category Subdivision Table**:
   - Add `subCategoryExtractor(reqBody, commandText, inputFile, meta)`, `targetExtractor(...)`, and `signatureBuilder(...)` to each category entry in [`TASK_OUTPUT_CATALOG`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L1034-L1142).
   - Expose the table metadata in the existing `GET /api/task-catalog` endpoint so the frontend uses the exact same labels and subdivision rules.
2. **Persist Normalized Fields on `LogJobDocument`** in `persistUserWorkspace()`:
   - Add `subCategory` (e.g., `butane`, `Molecules`, `Benson`), `targetName` (e.g., `BasicLowTemperatureV3`, `propane`), and `jobSignature` (e.g., `submechanism_generation::butane::BasicLowTemperatureV3`).
   - Pass request metadata (`inputFile`, `root`, `targetItem`, `dataType`) from `/api/run-input` and `/api/run-commands` (currently passing `null`).
3. **Deduplication / Prune Endpoint** (exact behavior per Question 2):
   - Extract a reusable `hardDeleteJob(jobDoc)` helper following all 5 mandatory deletion steps from `REACTCloudLoggingStrategy` (GCS prefix + mirrored doc + flat user doc + `collectionGroup` sweep + session subcollection sweep).
   - Add `POST /api/logs/prune-superseded` (deletes all non-latest jobs sharing a `jobSignature`, optionally scoped to a single `jobCategory` or `jobSignature`), and/or invoke it automatically in `persistUserWorkspace()` if Option 2B/2C is chosen.

### Phase 2: Frontend Models & Service (`REACTInterface`)
1. **Update [`logging-admin.models.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/models/logging-admin.models.ts)**:
   - Add `subCategory?: string`, `targetName?: string`, `jobSignature?: string`, `catalogLabel?: string`, `molecule?: string`, `rootName?: string`, `mechName?: string` to `LogJobDocument`.
   - Extend `LogTreeNode` with `type: ... | 'subCategory' | 'jobGroup'`, `count?: number`, `supersededJobs?: LogJobDocument[]`, `latestStatus?: 'SUCCESS' | 'FAILED'`, and `accessMode?: string`.
   - Add `jobCategory?: string` and `latestOnly?: boolean` to `LogFilterQuery`.
2. **Update [`logging-admin.service.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/logging-admin.service.ts)**:
   - Add `deriveJobTaxonomy(job)` fallback for legacy logs missing `subCategory` / `jobSignature`.
   - Add `buildCategorizedLogTree(jobs, options)` supporting collapsed-by-default nodes, superseded-run grouping (`latestOnly`), and optional grouping mode.
   - Add `pruneSupersededLogs(scope?)` calling `POST /api/logs/prune-superseded` and updating `sessionStorage` cache.

### Phase 3: Frontend UI (`LoggingAdminComponent`)
1. **Enhanced Filter Bar** ([`logging-admin.component.html`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/logging-admin/logging-admin.component.html)):
   - Add **Category** dropdown (populated from active categories with counts).
   - Add **"Latest Run Only"** toggle (ON by default) and **"Prune Superseded"** button (showing how many superseded runs exist).
   - Keep **Access Mode**, **Status**, and **Search** (extended to search `subCategory`, `targetName`, `molecule`, `rootName`, `mechName`).
2. **Tree-Based Job Explorer in Job View**:
   - Replace the flat linear card list in `.job-doc-list-sidebar` with the interactive collapsible tree (`Category → Subcategory → Target`).
   - Show status dot, human-friendly target name (instead of raw `job_1795...` ID), timestamp, and `(+N older)` expandable badge on each leaf.
   - Add **Expand All / Collapse All** mini-buttons in the sidebar header.
   - Clicking a leaf selects the job in the right-hand Inspector panel immediately.
3. **Grid View Enhancement**:
   - Add `Subcategory / Target` column and honor the `Latest Run Only` toggle.

---

## 5. Verification Plan

1. **Backend Unit/Syntax Checks**:
   - `node --check REACTCLOUD/orchestrator/server.js`
   - Unit test `deriveJobTaxonomy` / `jobSignature` generation across all 12 categories (including legacy logs without `jobSignature`).
   - Verify `hardDeleteJob` / `prune-superseded` cleans up all 3 Firestore paths + GCS prefix without leaving orphan session jobs.
2. **Frontend Verification**:
   - `tsc --noEmit -p tsconfig.app.json` and Angular production build.
   - Verify tree starts collapsed, auto-expands on search, groups repeated `submechanism_generation` runs (`butane` + `BasicLowTemperatureV3`) under one leaf showing the latest run, and allows inspecting or pruning older runs.

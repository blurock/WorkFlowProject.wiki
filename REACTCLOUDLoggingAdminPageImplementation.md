# Logging Administration Page & GCS-Mirrored Firestore System Implementation Plan

This implementation plan outlines the end-to-end steps to structure Firestore log documents matching Cloud Storage paths, create atomic deletion backend endpoints, configure security rules, and construct a state-of-the-art Logging Administration Page in `REACTInterface`.

---

## Architecture Overview

```mermaid
flowchart TD
    subgraph REACTCLOUD Orchestrator
        A[Execution Completion] --> B[Upload Artifacts to GCS]
        B --> C[Write GCS-Mirrored Firestore Doc]
        C -->|users/uid/logs/accessMode/years/YYYY/.../jobs/jobId| D[(Cloud Firestore)]
        B -->|users/uid/logs/accessMode/YYYY/MM/DD/...| E[(Cloud Storage)]
    end

    subgraph REACTInterface Admin UI
        F[Logging Admin Page] -->|Query User Tree| D
        F -->|Super-Admin Collection Group Query| D
        F -->|Request Log Preview| G[Orchestrator Signed URL / Proxy]
        F -->|Delete Log Request| H[DELETE /api/logs/job]
    end

    H -->|1. Purge GCS Objects under gcsPrefix| E
    H -->|2. Delete Document| D
```

---

## Phase 1: Backend Orchestrator Updates (`REACTCLOUD/orchestrator/server.js`)

### 1.1 Update `persistUserWorkspace()`
* **Target File:** [`REACTCLOUD/orchestrator/server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L220-L314)
* **Tasks:**
  * Update the Firestore write target from flat `users/{uid}/jobs/{jobId}` to the deep GCS-mirrored path:
    ```javascript
    const gcsMirroredDoc = firestore
      .collection('users').doc(uid)
      .collection('logs').doc(accessMode)
      .collection('years').doc(year)
      .collection('months').doc(month)
      .collection('days').doc(day)
      .collection('categories').doc(jobCategory)
      .collection('jobs').doc(jobId);
    ```
  * Enrich `jobData` document fields: `gcsPrefix`, `datePartition`, `totalSizeBytes`, `status`, `userEmail`, `executionLog` snippet, and `files` manifest.

### 1.2 Implement Atomic Delete & Cleanup API Endpoints
* **Target File:** [`REACTCLOUD/orchestrator/server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js)
* **Endpoints to Add:**
  1. `DELETE /api/logs/job`:
     * Accepts `{ jobId, gcsPrefix, docPath }`.
     * Validates user permissions (Admin can delete any `jobId`; regular users can only delete their own).
     * Deletes all objects in Cloud Storage under `gcsPrefix` using `bucket.deleteFiles({ prefix: gcsPrefix })`.
     * Deletes the target Firestore document.
  2. `POST /api/logs/prune`:
     * Accepts `{ accessMode, olderThanDays }`.
     * Queries and hard-deletes batch logs older than specified days.

---

## Phase 2: Firestore Security Rules (`firestore.rules`)

### 2.1 Update Rules for Subcollection & Collection Group Access
* **Target File:** `firestore.rules` (or Firebase console configuration)
* **Rules Specification:**
  ```javascript
  rules_version = '2';
  service cloud.firestore {
    match /databases/{database}/documents {
      function isAuthenticated() { return request.auth != null; }
      function isSuperAdmin() {
        return isAuthenticated() && (
          request.auth.uid == 'UOqk0KtFtaXma5TGsi8Seh9RMbx1' || 
          request.auth.token.email == 'edward.blurock@gmail.com'
        );
      }
      function isOwner(userId) { return isAuthenticated() && request.auth.uid == userId; }

      // GCS-mirrored user log subcollection path
      match /users/{userId}/logs/{accessMode}/years/{year}/months/{month}/days/{day}/categories/{category}/jobs/{jobId} {
        allow read, write, delete: if isOwner(userId) || isSuperAdmin();
      }

      // Collection Group rule for system-wide admin search
      match /{path=**}/jobs/{jobId} {
        allow read: if isSuperAdmin() || resource.data.userId == request.auth.uid;
      }
    }
  }
  ```

---

## Phase 3: Angular Data Services & Models (`REACTInterface`)

### 3.1 Define TypeScript Interfaces & Models
* **Location:** `REACTInterface/src/app/models/logging-admin.model.ts`
* **Interfaces:**
  * `LogJobDocument`: Identifiers, dates, GCS prefix, sizes, status, log snippet, and file list.
  * `LogTreeNode`: Structure for expanding directory tree (`years`, `months`, `days`, `categories`).
  * `LogFilterQuery`: Date ranges, access modes, job categories, user emails, search term.

### 3.2 Create `LoggingAdminService`
* **Location:** `REACTInterface/src/app/services/logging-admin.service.ts`
* **Methods:**
  * `getUserLogTree(uid: string)`: Fetches subcollections for tree view.
  * `getAllJobsAdmin(filter: LogFilterQuery)`: Executes Firestore collection group queries for Super-Admin mode.
  * `fetchLogPreview(signedUrl: string)`: Retrieves log text content for the in-app previewer.
  * `deleteJobLog(job: LogJobDocument)`: Calls `/api/logs/job` to perform atomic GCS + Firestore deletion.
  * `pruneUserLogs(options)`: Calls `/api/logs/prune`.

---

## Phase 4: UI Component Development (`REACTInterface`)

### 4.1 Create `LoggingAdminComponent`
* **Location:** `REACTInterface/src/app/components/logging-admin/`
* **Key Modules:**
  * **Header & Storage Widget:** Shows total logs count, total storage used (MB/GB), and Super-Admin badge.
  * **Dual-View Switcher:**
    * **Tree View:** Angular Tree component displaying `users -> logs -> read-only -> 2026 -> 09 -> 27 -> job_123`.
    * **Data Grid View:** Table with column sorting, status badges (`SUCCESS` green, `FAILED` red), and search bar.
  * **In-App Log Inspector Drawer:** Slide-over modal with syntax-highlighted log preview, line numbers, and download links.
  * **Confirmation Modals:** Warning prompt before executing atomic hard-delete on log files.

### 4.2 Super-Admin Route Guard & Navigation Integration
* **Location:** `REACTInterface/src/app/app.routes.ts` & Navigation sidebar
* **Details:**
  * Expose **Logging Administration** in the main user menu for all users (filtered to their own logs).
  * Enable **System-Wide Super-Admin Mode** toggle when `uid === 'UOqk0KtFtaXma5TGsi8Seh9RMbx1'`.

---

## Phase 5: Verification & Integration Testing

1. **Log Document Creation Test:**
   * Run a test calculation/query in `REACTCLOUD`.
   * Verify Firestore creates the exact path: `users/{uid}/logs/db-modifying/years/2026/months/09/days/27/categories/db_mutation/jobs/{jobId}`.
2. **UI Browsing & Preview Test:**
   * Open the Logging Administration page in `REACTInterface`.
   * Test expanding tree nodes and opening log previews in the drawer.
3. **Super-Admin Query Test:**
   * Log in as `UOqk0KtFtaXma5TGsi8Seh9RMbx1`.
   * Verify Collection Group Query pulls logs across multiple user accounts.
4. **Atomic Delete Test:**
   * Delete a test log from the UI.
   * Verify both the GCS files (`gs://.../gcsPrefix/*`) and the Firestore document are permanently removed.

Searched for "function resolveAndCacheInputFile"
Viewed server.js:230-350
Searched for "getGcsTaxonomyInfo"
Viewed server.js:170-320
Searched for "resolveAndCacheInputFile"
Viewed server.js:950-1120
Viewed server.js:930-955
Searched for "hydrateUserWorkspace"
Viewed server.js:90-170
Viewed server.js:1220-1270
Searched for "upload"
Viewed react-cloud-api.service.ts:100-220
Searched for "uploadUserDataFiles"
Searched for "uploadFileDirectToGcs"
Viewed read-check-store.component.ts:380-450
Viewed read-check-store.component.ts:660-710
Viewed generic-file-input.component.ts:410-470
Viewed server.js:235-370
Searched for "incomingFileUrl"
Searched for "app.post"
Searched for "fileContent"
Viewed read-check-store.component.ts:475-505
Viewed existence-check.service.ts:40-85
Searched for "runTaskWithRegistry"
Viewed react-cloud-api.service.ts:240-265
Viewed server.js:1226-1340
Viewed react-cloud-api.service.ts:1-30
Viewed target-molecule.service.ts:90-118
Viewed general-rxn-pat-generator.component.ts:1125-1195
Viewed server.js:1080-1105
Viewed server.js:940-985
Viewed server.js:235-275
Viewed server.js:270-365
Edited server.js
Viewed server.js:960-1005
Viewed server.js:1005-1025
Edited server.js
Viewed server.js:1100-1135
Viewed server.js:1130-1150
Viewed server.js:1270-1300
Edited server.js
Viewed react-cloud-api.service.ts:1-40
Viewed react-cloud-api.service.ts:105-145
Edited react-cloud-api.service.ts
Viewed react-cloud-api.service.ts:105-145
Edited react-cloud-api.service.ts
Viewed existence-check.service.ts:35-80
Edited existence-check.service.ts
Viewed read-check-store.component.ts:60-90
Viewed read-check-store.component.ts:385-425
Viewed read-check-store.component.ts:475-500
Viewed read-check-store.component.ts:680-705
Viewed read-check-store.component.ts:305-345
Edited read-check-store.component.ts
Viewed generic-file-input.component.ts:415-460
Viewed generic-file-input.component.ts:1-25
Edited generic-file-input.component.ts
Viewed target-molecule.service.ts:95-118
Edited target-molecule.service.ts
Viewed general-rxn-pat-generator.component.ts:1130-1145
Viewed general-rxn-pat-generator.component.ts:1180-1205
Edited general-rxn-pat-generator.component.ts
Ran command: `npm run build`
Used tool: manage_task
Created test_upload_architecture.js
Ran command: `node scripts/test_upload_architecture.js`
Ran command: `git status -s`

The recommendations for modern, efficient, multi-user isolated Cloud Storage ingestion have been implemented across the backend Orchestrator and Angular frontend.

---

### Key Architectural Improvements Implemented

#### 1. Zero Large POST Payloads & Direct Cloud Storage Streaming
* **Pre-signed Upload URLs**: Registered [`POST /api/storage/upload-url`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L972-L1015) (and aligned `/api/upload/get-signed-url`) to generate Google Cloud Storage V4 signed PUT URLs.
* **Direct Streaming (`uploadFileToStorage`)**: In [`react-cloud-api.service.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/react-cloud-api.service.ts#L125-L200), added `uploadFileToStorage()` which streams both `File` objects and generated text content directly to Cloud Storage via HTTP PUT.
* **Lightweight Execution Pointers**: The execution endpoints ([`/api/run-commands`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L1270-L1310) and [`/api/run-input`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L1120-L1160)) now receive lightweight GCS references (`fileUrl: 'gs://...'` and `fileName: '...'`) rather than megabytes of raw text payload inside JSON bodies.

#### 2. Cloud Storage Taxonomy Mimicking Local Filesystem
* Standardized user file taxonomy in Cloud Storage:
  $$\text{gs://blurock-database.appspot.com/users/}\{\text{UID}\}\text{/data/}\{\text{category}\}\text{/}\{\text{subcategory}\}\text{/}\{\text{filename}\}$$
  * Substructures: `users/{UID}/data/mols/subs/{filename}`
  * Molecule Graphs: `users/{UID}/data/mols/structures/{filename}`
  * Benson Thermochemistry: `users/{UID}/data/thermo/benson/{filename}`
  * NASA Thermochemistry: `users/{UID}/data/thermo/nasa/{filename}`
  * Reaction Mechanisms & Patterns: `users/{UID}/data/kinetics/mechanisms/{filename}`
  * General Datasets: `users/{UID}/data/datasets/general/{filename}`

#### 3. Strict Multi-User & Multi-Job Ephemeral Isolation
* **Ephemeral Sandboxes**: Each job executes in a dedicated unique directory:
  `/tmp/reactcloud/users/{UID}/{jobId}/`
* **Direct Workspace Hydration**: In [`resolveAndCacheInputFile`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L233-L370), incoming Cloud Storage files and companion files (`.mol`, `.sdf` for `.lst` lists) are copied directly into the private `workspaceDir`.
* **Zero Cross-Job or Multi-User Collisions**: Two different users (or two simultaneous executions by the same user) operate in strictly isolated directories.

#### 4. Component Modernization
* **[`ReadCheckStoreComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/read-check-store/read-check-store.component.ts)**:
  * **Step 1 (Read)**: Streams file to Cloud Storage via `uploadFileToStorage` and passes `gcsPath` pointer to `runCommands`.
  * **Step 2 (Check)**: Reuses `this.uploadedGcsUrl` without re-uploading file text over POST.
  * **Step 3 (Store)**: Reuses `this.uploadedGcsUrl` and passes the reference to `runCommands`.
* **[`GenericFileInputComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/generic-file-input/generic-file-input.component.ts)**: Uses `uploadFileToStorage` to stream files to Cloud Storage and passes `resolvedFileUrl` to `runTaskWithRegistry`.
* **[`ExistenceCheckService`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/existence-check.service.ts)**, **[`TargetMoleculeService`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/target-molecule.service.ts)**, and **[`GeneralRxnPatGeneratorComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/general-rxn-pat-generator/general-rxn-pat-generator.component.ts)**: Updated to use `uploadFileToStorage` and forward GCS pointers to `runCommands`.
* **Offline / Dev Fallback**: If Cloud Storage signing credentials are not configured, `uploadFileToStorage` automatically falls back to local staging without interrupting execution.

---

### Verification
* Ran `npm run build` in `REACTInterface`: compiled with **0 errors**.
* Executed [`REACTCLOUD/scripts/test_upload_architecture.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/scripts/test_upload_architecture.js): verified taxonomy mapping across file categories and confirmed complete sandbox isolation between concurrent jobs.
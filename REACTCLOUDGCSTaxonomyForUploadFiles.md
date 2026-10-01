Viewed gcs_direct_upload_plan.md:1-120
Searched for "get-signed-url"
Searched for "targetDirectory"
Viewed generic-file-input.component.ts:65-110
Searched for "uploadUserDataFiles"
Viewed read-check-store.component.ts:120-180
Viewed read-check-store.component.ts:181-240
Viewed server.js:730-790
Viewed server.js:820-890
Viewed server.js:165-195
Viewed server.js:160-170
Edited server.js
Viewed server.js:910-940
Viewed server.js:928-975
Edited server.js
Viewed server.js:180-250
Viewed server.js:251-310
Viewed server.js:310-345
Edited server.js
Viewed react-cloud-api.service.ts:120-160
Viewed react-cloud-api.service.ts:1-10
Edited react-cloud-api.service.ts
Ran command: `node -c server.js`
Ran command: `npx ng build --configuration development`

The **Target GCS Path Taxonomy** from the plan has been implemented across the Orchestrator backend and Angular frontend.

---

### Target GCS Taxonomy Implementation Summary

#### 1. Taxonomy Directory Resolver (`getGcsTaxonomyInfo`)
Files are stored under the standardized user root namespace structure:
```text
gs://blurock-database.appspot.com/users/{UID}/data/{category}/{subcategory}/{filename}
```

| Category | Subcategory | Target GCS Path Format | File Extensions / Match Criteria | Description |
| :--- | :--- | :--- | :--- | :--- |
| `mols` | `subs` | `users/{UID}/data/mols/subs/<file>` | Substructures (`.sdf`, `.mol`, `.lst`, `substructure`) | Substructure molecular graphs & listings |
| `mols` | `structures` | `users/{UID}/data/mols/structures/<file>` | Molecular Graphs (`.sdf`, `.mol`, `.xyz`) | 3D/2D Molecular coordinate files |
| `thermo` | `benson` | `users/{UID}/data/thermo/benson/<file>` | Benson Thermo (`.dat`, `.csv`, `.json`, `.thm`) | Benson group additivity datasets |
| `thermo` | `nasa` | `users/{UID}/data/thermo/nasa/<file>` | NASA Thermo (`.inp`, `.dat`, `.txt`) | NASA 7/9 polynomial thermo data |
| `kinetics` | `mechanisms` | `users/{UID}/data/kinetics/mechanisms/<file>` | Mechanisms & Patterns (`.inp`, `.mech`, `.yaml`, `.rxn`) | Reaction mechanism definition files |
| `datasets` | `general` | `users/{UID}/data/datasets/general/<file>` | General Data (`.dat`, `.csv`, `.raw`) | General tabular datasets |

---

#### 2. Backend Orchestrator Enhancements ([`server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js))
* **`getGcsTaxonomyInfo(uid, filename, targetDir)`**: Automatically computes `category`, `subcategory`, `categoryPath`, and full `gcsPath` based on directory tags or file extensions.
* **`POST /api/upload/get-signed-url`**: New endpoint that generates GCS V4 Signed Upload URLs for direct frontend client file uploads directly into the Target GCS Taxonomy Path (`users/{uid}/data/{category}/{subcategory}/{filename}`).
* **Updated `POST /api/upload-data-files`**: Saves server-side uploads directly under the user's GCS taxonomy path and mirrors files locally into `/tmp/reactcloud/users/{uid}/cache/data/{category}/{subcategory}/` and `/tmp/reactcloud/users/{uid}/cache/data/`.
* **Updated `resolveAndCacheInputFile`**: Attaches taxonomy metadata (`category`, `subcategory`, `categoryPath`, `gcsPath`) to all resolved file manifests recorded in Firestore `LogJobDocument` records.

---

#### 3. Frontend Service Extensions ([`react-cloud-api.service.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/react-cloud-api.service.ts))
* **`getSignedUploadUrl(filename, targetDir, contentType)`**: Requests V4 signed upload URLs from the orchestrator.
* **`uploadFileDirectToGcs(file, targetDir)`**: Streams local files directly to GCS via HTTP `PUT` requests to the signed upload URL, bypassing POST size limits.

---

### Verification
* Backend syntax (`node -c server.js`) and Angular build (`npx ng build`) were executed and completed with 0 errors.
# REACTCLOUD Backend Job Logging Organization Plan

## 1. Executive Summary

This plan outlines the architecture for reorganizing backend job execution logs and output artifacts in **REACTCLOUD**. 

Currently, backend jobs upload generic log files (e.g. `execution.log`, `run.inp`) into flat session paths (`users/<uid>/sessions/<sessionId>/jobs/<jobId>/execution.log`). This makes locating specific logs difficult, lacks date-based retention filtering, and fails to distinguish between database-modifying transactions and read-only query jobs.

The proposed system introduces:
1. **User-Centric & Date-Partitioned GCS Directory Structure**: Organizes logs by access mode (`db-modifying` vs `read-only`), date (`YYYY/MM/DD`), job category, and job instance.
2. **Access Mode Differentiation**: Clear separation between operations that mutate Firestore/chemdb data and read-only queries/checks.
3. **Verbose Timestamped Filenames**: Eliminates generic filenames by embedding timestamps, job categories, and job IDs into every file name.
4. **Firestore Metadata Alignment**: Indexes log categories, access types, and GCS paths in user job documents for fast search and UI log filtering.

---

## 2. GCS Cloud Storage Directory Architecture

### 2.1 Storage Hierarchy Layout

All job execution logs and artifacts will be persisted in Cloud Storage using the following path template:

```text
gs://<BUCKET_NAME>/users/<uid>/logs/<access-mode>/<YYYY>/<MM>/<DD>/<job-category>/<job-id>/
```

### 2.2 Path Components Specification

| Path Component | Description | Example Values |
| :--- | :--- | :--- |
| `users/<uid>` | Scopes logs strictly to the authenticated user ID | `users/usr_abc123` |
| `<access-mode>` | High-level transaction type | `db-modifying` \| `read-only` |
| `<YYYY>/<MM>/<DD>` | Date partition hierarchy (UTC) | `2026/09/27` |
| `<job-category>` | Functional classification of the backend job | `thermo_calc`, `mechanism_gen`, `format_check`, `catalog_store`, `script_runner` |
| `<job-id>` | Unique timestamped job execution ID | `job_20260927_111449_a8f2c` |

---

## 3. Log & Artifact Naming Conventions

### 3.1 Filename Specification

Rather than saving files under generic names like `execution.log` or `run.inp`, every log file and script copy uploaded to GCS will follow a standardized verbose timestamped format:

* **Execution Log File**:
  `<YYYYMMDD>_<HHMMSS>_<jobCategory>_<jobId>_execution.log`
  *Example:* `20260927_111449_thermo_calc_job_20260927_111449_a8f2c_execution.log`

* **Job Input Script**:
  `<YYYYMMDD>_<HHMMSS>_<jobCategory>_<jobId>_run.inp`
  *Example:* `20260927_111449_thermo_calc_job_20260927_111449_a8f2c_run.inp`

* **Output Artifact Files**:
  `artifacts/<YYYYMMDD>_<HHMMSS>_<originalFilename>`
  *Example:* `artifacts/20260927_111449_molecule.ans`

---

## 4. Job Classification Matrix (Access Mode & Category Criteria)

The REACTCLOUD orchestrator (`REACTCLOUD/orchestrator/server.js`) will inspect incoming requests and job commands to automatically assign the **Access Mode** (`db-modifying` vs `read-only`) and **Job Category**.

```mermaid
flowchart TD
    A[Incoming Backend Job Request] --> B{Contains DB Writes?}
    B -- Yes: Store, Write, Fill, Import, Delete -- C[Access Mode: db-modifying]
    B -- No: Print, List, Query, Check, Read -- D[Access Mode: read-only]

    C --> E{Command/Input Type}
    E -- Thermo/Transport Fill -- F[jobCategory: thermo_store]
    E -- Mechanism Import/Store -- G[jobCategory: mechanism_store]
    E -- Catalog Object Store -- H[jobCategory: catalog_store]
    E -- Other Writes -- I[jobCategory: db_mutation]

    D --> J{Command/Input Type}
    J -- Format Check / Validation -- K[jobCategory: format_check]
    J -- Thermo Calculation / Query -- L[jobCategory: thermo_calc]
    J -- Mechanism Query -- M[jobCategory: mechanism_query]
    J -- Print Catalog Instance -- N[jobCategory: catalog_print]
    J -- General Query -- O[jobCategory: read_query]
```

### 4.1 Classification Rules Table

| Endpoint / Command Keyword | Access Mode | Job Category | Description |
| :--- | :--- | :--- | :--- |
| `FormatCheck`, `.Format.out` | `read-only` | `format_check` | Validating input format integrity |
| `PrintInstance`, `Print` | `read-only` | `catalog_print` | Reading catalog object details |
| `Thermodynamics`, `JThermodynamics` | `read-only` | `thermo_calc` | Calculating thermodynamic properties |
| `Mechanism`, `ReactionQuery` | `read-only` | `mechanism_query` | Querying reaction network/mechanisms |
| `Store`, `Write`, `Fill`, `Import` | `db-modifying` | `catalog_store` / `db_mutation` | Writing new instances into Firestore / chemdb |
| `UploadData` (files) | `db-modifying` | `data_upload` | Uploading `.mol`, `.sdf`, `.lst` dataset files |
| Generic input runner | Dynamic | `script_runner` | Fallback category based on script content |

---

## 5. Firestore Metadata Integration Schema

When a job completes, its record in Firestore under `users/{uid}/jobs/{jobId}` will be enriched with the structured path metadata:

```json
{
  "jobId": "job_20260927_111449_a8f2c",
  "userId": "usr_abc123",
  "sessionId": "session_xyz789",
  "timestamp": "2026-09-27T11:14:49.123Z",
  "datePartition": "2026/09/27",
  "accessMode": "db-modifying",
  "jobCategory": "thermo_store",
  "isReadOnly": false,
  "gcsPrefix": "users/usr_abc123/logs/db-modifying/2026/09/27/thermo_store/job_20260927_111449_a8f2c",
  "executionLog": {
    "filename": "20260927_111449_thermo_store_job_20260927_111449_a8f2c_execution.log",
    "gcsPath": "gs://bucket-name/users/usr_abc123/logs/db-modifying/2026/09/27/thermo_store/job_20260927_111449_a8f2c/20260927_111449_thermo_store_job_20260927_111449_a8f2c_execution.log",
    "downloadUrl": "https://storage.googleapis.com/..."
  },
  "files": [
    {
      "filename": "20260927_111449_thermo_store_job_20260927_111449_a8f2c_run.inp",
      "fileType": "script",
      "gcsPath": "gs://bucket-name/users/usr_abc123/logs/db-modifying/2026/09/27/thermo_store/job_20260927_111449_a8f2c/20260927_111449_thermo_store_job_20260927_111449_a8f2c_run.inp"
    }
  ]
}
```

---

## 6. Implementation Blueprint in Orchestrator (`server.js`)

To realize this plan, the following modifications will be made in [`server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js):

### 6.1 Job Classifier Helper Function

Add a helper function to inspect incoming requests and categorize them:

```javascript
function classifyJob(reqBody, commandText = '', inputFile = '') {
  const text = (commandText + ' ' + inputFile).toLowerCase();
  
  // 1. Determine Access Mode (db-modifying vs read-only)
  const isDbModifying = text.includes('store') || 
                        text.includes('write') || 
                        text.includes('fill') || 
                        text.includes('import') || 
                        reqBody.isReadOnly === false;
                        
  const accessMode = isDbModifying ? 'db-modifying' : 'read-only';

  // 2. Determine Job Category
  let jobCategory = 'read_query';
  if (inputFile.includes('FormatCheck') || text.includes('format')) {
    jobCategory = 'format_check';
  } else if (text.includes('thermo') || text.includes('jthermo')) {
    jobCategory = isDbModifying ? 'thermo_store' : 'thermo_calc';
  } else if (text.includes('mech') || text.includes('reaction')) {
    jobCategory = isDbModifying ? 'mechanism_store' : 'mechanism_query';
  } else if (inputFile.startsWith('Print') || text.includes('print')) {
    jobCategory = 'catalog_print';
  } else if (isDbModifying) {
    jobCategory = 'catalog_store';
  }

  return { accessMode, jobCategory, isReadOnly: !isDbModifying };
}
```

### 6.2 Updated Workspace Persistence (`persistUserWorkspace`)

Update `persistUserWorkspace` to compute date paths and construct verbose filenames:

```javascript
async function persistUserWorkspace(uid, sessionId, workspaceDir, jobId, classification) {
  const { accessMode, jobCategory, isReadOnly } = classification;
  const now = new Date();
  
  // Date Partitioning: YYYY/MM/DD
  const year = now.getUTCFullYear();
  const month = String(now.getUTCMonth() + 1).padStart(2, '0');
  const day = String(now.getUTCDate()).padStart(2, '0');
  const datePath = `${year}/${month}/${day}`;

  // Timestamp string for filenames: YYYYMMDD_HHMMSS
  const timeStr = now.toISOString().replace(/[-:T]/g, '').slice(0, 14);

  // New Structured GCS Prefix
  const gcsPrefix = `users/${uid}/logs/${accessMode}/${datePath}/${jobCategory}/${jobId}`;
  
  // Standardized file upload loop with verbose timestamped filenames...
}
```

---

## 7. Benefits of the New Logging Architecture

1. **Effortless Log Retrieval**: Developers and users can locate logs by date range (`YYYY/MM/DD`), action (`db-modifying` vs `read-only`), or specific job type (`thermo_calc`, `format_check`).
2. **Auditability of DB Mutations**: Clear isolation of all `db-modifying` execution logs under `users/<uid>/logs/db-modifying/`, simplifying database auditing.
3. **Automated Log Retention Policies**: Lifecycle rules in GCP Cloud Storage can be targeted specifically (e.g. retain `read-only` logs for 30 days, but keep `db-modifying` logs for 365 days).
4. **Unique, Self-Describing Files**: Downloading a file named `20260927_111449_thermo_calc_job_a8f2c_execution.log` eliminates confusion compared to generic `execution.log` files.

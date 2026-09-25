# Cloud Deployment Architecture: Log Redirection, GCS Session Storage & Firestore Manifest

## Executive Summary

This implementation plan outlines the architecture for deploying **REACTCLOUD** to Google Cloud Run via Docker. It addresses stdout log redirection, session-scoped cloud storage hierarchy in Google Cloud Storage (GCS), secure file access via GCS Signed URLs, and enriched job tracking in Cloud Firestore.

---

## 1. High-Level Architecture & Workflow

```mermaid
sequenceDiagram
    autonumber
    participant UI as REACTInterface (Angular UI)
    participant Orch as Orchestrator (Node.js / Docker)
    participant CBin as chemdb (C Backend Binary)
    participant GCS as Google Cloud Storage
    participant FS as Cloud Firestore

    UI->>Orch: POST /api/run-input (Header: Bearer Token, X-Session-ID)
    Orch->>Orch: Hydrate user DB cache & create ephemeral workspace
    Orch->>CBin: Spawn chemdb process
    CBin-->>Orch: Write stdout & stderr -> execution.log
    CBin-->>Orch: Generate *.Format.out & *.out artifacts
    CBin->>Orch: Process Exit (ExitCode = 0)
    Orch->>Cloud Run Logs: Log 1-line summary: "[Job Complete] jobId in 140ms"
    Orch->>GCS: Upload execution.log & artifacts to users/{uid}/sessions/{sessionId}/jobs/{jobId}/
    Orch->>GCS: Generate GCS Signed Download URLs (7-day TTL)
    Orch->>FS: Save Job Manifest & Metadata to users/{uid}/jobs/{jobId}
    Orch-->>UI: HTTP 200 (jobId, elapsedMs, signedUrls, fileManifest)
```

---

## 2. Component Specifications

### 2.1. Container Log Cleanliness & stdout Redirection
- **Problem**: Verbose interactive terminal output from `chemdb` (`main>>`, `Command:`, `yywrap`, `[ReadInASCIIReactions] ...`) fills Google Cloud Run logs.
- **Solution**:
  - `chemdb` process output (`stdout` and `stderr`) is streamed directly into a file named `execution.log` in the ephemeral workspace directory (`/tmp/reactcloud/users/{uid}/{jobId}/execution.log`).
  - Google Cloud Run container logs only record clean 1-line orchestrator lifecycle notifications:
    ```text
    [Job Start] uid=user_alice sessionId=sess_98765 jobId=job_1727271234
    [Job Complete] uid=user_alice sessionId=sess_98765 jobId=job_1727271234 status=SUCCESS elapsed=142ms
    ```

---

### 2.2. Google Cloud Storage (GCS) Session Hierarchy
All session output files, input scripts, and execution logs are uploaded in parallel to GCS under the session-scoped path:

```text
gs://blurock-database.appspot.com/users/{uid}/sessions/{sessionId}/jobs/{jobId}/
├── execution.log                  # Combined stdout & stderr
├── run.inp                        # Exact input script executed
└── artifacts/
    ├── TestRxnList.Format.out     # ASCII format check report
    ├── TestRxnList.out            # Reaction set output
    └── ...                        # Result files (.ans, .sdf, .thm, .corrs)
```

---

### 2.3. Signed Download URLs
- Orchestrator uses the `@google-cloud/storage` SDK `getSignedUrl()` method to produce HTTPS download URLs for each uploaded artifact.
- **TTL**: Configured for 7 days (or customizable via environment variable `SIGNED_URL_TTL_HOURS`).
- Direct download URLs are returned to `REACTInterface` in the API response and stored in Firestore, enabling direct file viewing and downloads without proxying through the API server.

---

### 2.4. Subtask & Internal Script Execution Policy
- **Scope**: Internal helper shell scripts (e.g., `readpats.sh`, `readcheckreactionsascii.sh`, `runchemprg.sh`) and internal backend subroutines (such as Firestore lookups) operate within the boundary of the active parent job.
- **Unified Log Stream**:
  - Subtasks do **NOT** create separate Firestore job documents or individual GCS job directories.
  - All standard output (`stdout`) and error output (`stderr`) produced by sub-scripts or helper tasks stream directly into the parent job's single `execution.log`.
  - Generated output files from sub-scripts (e.g., `read.out`, `TestRxnList.out`) are collected and uploaded as job artifacts under `users/{uid}/sessions/{sessionId}/jobs/{jobId}/artifacts/`.
- **Benefit**: Prevents job log fragmentation in Cloud Storage, avoids cluttering Firestore with micro-job documents, and preserves full continuous trace logs for debugging.

---

### 2.5. Firestore Job Document & File Manifest Schema
Firestore document at `users/{uid}/jobs/{jobId}` is saved with a complete file manifest:

```json
{
  "jobId": "job_1727271234_abc",
  "sessionId": "sess_98765_def",
  "userId": "user_alice",
  "inputFile": "ReadCheckReactionsASCII.inp",
  "root": "TestRxnList",
  "timestamp": "2026-09-25T16:05:00.000Z",
  "status": "COMPLETED",
  "exitCode": 0,
  "elapsedMs": 142,
  "executionLog": {
    "filename": "execution.log",
    "gcsPath": "users/user_alice/sessions/sess_98765_def/jobs/job_1727271234_abc/execution.log",
    "downloadUrl": "https://storage.googleapis.com/blurock-database.appspot.com/users/user_alice/sessions/sess_98765_def/jobs/job_1727271234_abc/execution.log?GoogleAccessId=...&Signature=..."
  },
  "files": [
    {
      "filename": "TestRxnList.Format.out",
      "fileType": "format_check_report",
      "sizeBytes": 791,
      "gcsPath": "users/user_alice/sessions/sess_98765_def/jobs/job_1727271234_abc/artifacts/TestRxnList.Format.out",
      "downloadUrl": "https://storage.googleapis.com/blurock-database.appspot.com/users/user_alice/sessions/sess_98765_def/jobs/job_1727271234_abc/artifacts/TestRxnList.Format.out?GoogleAccessId=...&Signature=..."
    }
  ]
}
```

---

## 3. Implementation Code Blueprint (`orchestrator/server.js`)

Below is the code implementation to update `orchestrator/server.js`:

```javascript
// Function to generate signed URLs for GCS objects
async function getSignedDownloadUrl(bucketName, gcsPath, expiresInHours = 168) {
  try {
    const file = storage.bucket(bucketName).file(gcsPath);
    const [url] = await file.getSignedUrl({
      action: 'read',
      expires: Date.now() + expiresInHours * 60 * 60 * 1000
    });
    return url;
  } catch (err) {
    console.warn(`[Signed URL Warning] ${gcsPath}: ${err.message}`);
    return null;
  }
}

// Updated Workspace Persistence Function with Session Scope & Signed URLs
async function persistUserWorkspace(uid, sessionId, workspaceDir, jobId, isReadOnly = true) {
  const userCacheDir = path.join('/tmp', 'reactcloud', 'users', uid, 'cache');
  const bucket = storage.bucket(BUCKET_NAME);
  const sessionPath = `users/${uid}/sessions/${sessionId}/jobs/${jobId}`;

  // 1. Upload DB files if write job
  if (!isReadOnly) {
    await Promise.all(DB_FILES.map(async (dbFile) => {
      const localPath = path.join(workspaceDir, dbFile);
      if (fs.existsSync(localPath)) {
        fs.copyFileSync(localPath, path.join(userCacheDir, dbFile));
        const gcsPath = `users/${uid}/databases/${dbFile}`;
        await bucket.upload(localPath, { destination: gcsPath }).catch(() => {});
      }
    }));
  }

  // 2. Upload log and output artifacts in parallel
  const fileManifest = [];
  const outputFiles = fs.readdirSync(workspaceDir).filter(f => 
    !DB_FILES.includes(f) && !['elements.xml', 'command', 'data', 'basis', 'ffield'].includes(f)
  );

  await Promise.all(outputFiles.map(async (file) => {
    const filePath = path.join(workspaceDir, file);
    if (fs.existsSync(filePath) && fs.statSync(filePath).isFile()) {
      const isLog = file === 'execution.log' || file === 'run.inp';
      const gcsPath = isLog ? `${sessionPath}/${file}` : `${sessionPath}/artifacts/${file}`;

      await bucket.upload(filePath, { destination: gcsPath }).catch(() => {});
      const downloadUrl = await getSignedDownloadUrl(BUCKET_NAME, gcsPath);

      fileManifest.push({
        filename: file,
        fileType: file.endsWith('.Format.out') ? 'format_check_report' : (file.endsWith('.log') ? 'log' : 'artifact'),
        sizeBytes: fs.statSync(filePath).size,
        gcsPath: `gs://${BUCKET_NAME}/${gcsPath}`,
        downloadUrl
      });
    }
  }));

  // 3. Record Firestore Document
  const execLogFile = fileManifest.find(f => f.filename === 'execution.log');
  try {
    const jobDoc = firestore.collection('users').doc(uid).collection('jobs').doc(jobId);
    await jobDoc.set({
      jobId,
      sessionId,
      userId: uid,
      timestamp: new Date().toISOString(),
      executionLog: execLogFile || null,
      files: fileManifest
    }, { merge: true });
  } catch (err) {
    console.warn(`[Firestore Job Doc Error] ${err.message}`);
  }

  return fileManifest;
}
```

---

## 4. Summary Checklist for Implementation

| Feature | Details | Status |
| :--- | :--- | :--- |
| **stdout Log Redirection** | Stream stdout & stderr into `execution.log` in workspace | Ready to apply |
| **Clean Container Logs** | Log only 1-line job lifecycle events to Cloud Run console | Ready to apply |
| **Session-Scoped GCS Path** | Store under `users/{uid}/sessions/{sessionId}/jobs/{jobId}/` | Ready to apply |
| **Signed Download URLs** | Generate HTTPS signed URLs (7 days) for all files | Ready to apply |
| **Firestore Job Manifest** | Save job record with file manifest array and signed URLs | Ready to apply |
| **Standard `.inp` Cleanup** | Removed redundant `Output Reactions Print` from `.inp` files | Completed |

---

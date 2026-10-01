# Implementation Plan: Cloud Storage & Link-Based File Ingestion for REACTCLOUD

## 1. Overview & Agreed Architecture

To avoid sending massive file payloads in `POST` API request bodies to the Orchestrator, file uploads will be decoupled from task execution:

1. **Dual Input Methods in Frontend (`REACTInterface`)**:
   * **Local File Selection**: Uploaded directly to Google Cloud Storage (GCS) via Firebase Storage SDK (`uploadBytesResumable`) under `users/{uid}/uploads/`. Returns a GCS link (`gs://...`) and signed download URL.
   * **Link Source**: Users can directly paste a GCS URI (`gs://...`) or HTTPS URL (`https://...`).
2. **Unified Execution Payload**:
   In both cases, `REACTInterface` sends only lightweight link metadata to the Orchestrator `POST /api/execute`:
   ```json
   {
     "taskName": "ReadCheckStoreDatabaseFileInput",
     "fileSource": "gcs",
     "fileUrl": "gs://blurock-database.firebasestorage.app/users/uid_123/uploads/20261001_molecules.sdf",
     "fileName": "molecules.sdf"
   }
   ```
3. **Backend File Ingestion & Local Session Caching**:
   * Standard C backend routines ([`fileio.c:44-62`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/basis/fileio.c#L44-L62)) use POSIX `fopen(filepath, "r")`, which requires a local filesystem path.
   * The Node.js Orchestrator ([`server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js)) acts as the intelligent caching gateway:
     * It checks if the file exists in the user's session disk cache (`/tmp/reactcloud/users/{uid}/cache/data/{fileName}`) with matching MD5/ETag.
     * If absent/outdated, it streams the file from GCS / HTTPS to the cache directory.
     * Cached files are re-used seamlessly across multi-step execution workflows (**Read $\rightarrow$ Check $\rightarrow$ Store**) without redundant downloads.
4. **Firestore Job Audit**:
   * The GCS link, signed download URL, file size, and MD5 hash are saved in the `LogJobDocument` in Firestore (`users/{uid}/logs/...`, `users/{uid}/jobs/...`, `users/{uid}/sessions/...`).

---

## 2. Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor User as User / UI
    participant Interface as REACTInterface
    participant GCS as Cloud Storage Bucket
    participant Orch as REACTCLOUD Orchestrator
    participant Cache as User Session Cache (/tmp/reactcloud/users/{uid}/cache)
    participant CBin as C Executable (chemdb)
    participant FS as Firestore DB

    alt Local File Chosen
        User->>Interface: Select local file (e.g. molecules.sdf)
        Interface->>GCS: Direct upload via Firebase Storage SDK
        GCS-->>Interface: Return gs:// URI & Signed Download URL
    else Direct Link Entered
        User->>Interface: Input gs:// URI or https:// URL
    end

    Interface->>Orch: POST /api/execute { taskName, fileSource, fileUrl, fileName }
    
    Orch->>Cache: Check if /tmp/reactcloud/users/{uid}/cache/data/{fileName} exists
    alt Missing or ETag Changed
        Orch->>GCS: Download file stream (or fetch via HTTPS)
        GCS-->>Cache: Save to /tmp/reactcloud/users/{uid}/cache/data/{fileName}
    else Already Cached
        Note over Orch,Cache: Reuse cached local file (Skip download)
    end

    Orch->>Cache: Symlink / overlay cache data into job workspace
    Orch->>CBin: Spawn chemdb (passes local workspace path)
    CBin->>CBin: fopen(filepath, "r") via fileio.c
    CBin-->>Orch: Return stdout / execution results
    Orch->>FS: Save LogJobDocument with input file GCS links
    Orch-->>Interface: StandardResponse (Job status, parsed output, GCS links)
```

---

## 3. Backend Technical Details ([`server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js))

### C Backend Compatibility
In `REACTCLOUD/basis/fileio.c`:
```c
FILE *OpenReadFile(CHAR *name, CHAR *directory, FLAG flag) {
    sprintf(string, "%s%s", directory, name);
    file = fopen(string, "r");
    ...
}
```
Because `fopen` requires a local OS path, the Orchestrator downloading/caching step to `/tmp/reactcloud/users/{uid}/cache/data/` guarantees complete backward compatibility with all C executable routines without changing C code.

### Orchestrator File Ingestion Routine
```javascript
async function resolveAndCacheInputFile(uid, fileUrl, fileName) {
  const userCacheDataDir = path.join('/tmp', 'reactcloud', 'users', uid, 'cache', 'data');
  fs.mkdirSync(userCacheDataDir, { recursive: true });
  const localFilePath = path.join(userCacheDataDir, fileName);

  if (fileUrl.startsWith('gs://')) {
    // Extract bucket & object path
    const rawPath = fileUrl.replace('gs://', '');
    const bucketName = rawPath.substring(0, rawPath.indexOf('/'));
    const objectPath = rawPath.substring(rawPath.indexOf('/') + 1);

    const file = storage.bucket(bucketName).file(objectPath);
    const [metadata] = await file.getMetadata();

    // Skip re-download if local file exists and matches md5Hash
    if (fs.existsSync(localFilePath)) {
      const existingMd5 = crypto.createHash('md5').update(fs.readFileSync(localFilePath)).digest('base64');
      if (existingMd5 === metadata.md5Hash) {
        console.log(`[Cache Hit] Using local session cached file: ${localFilePath}`);
        return { localFilePath, gcsUri: fileUrl, md5Hash: metadata.md5Hash, fileSize: metadata.size };
      }
    }

    // Download file from GCS
    await file.download({ destination: localFilePath });
    return { localFilePath, gcsUri: fileUrl, md5Hash: metadata.md5Hash, fileSize: metadata.size };
  } else if (fileUrl.startsWith('http://') || fileUrl.startsWith('https://')) {
    // Download via HTTPS stream
    const response = await axios({ url: fileUrl, method: 'GET', responseType: 'stream' });
    const writer = fs.createWriteStream(localFilePath);
    response.data.pipe(writer);
    await new Promise((resolve, reject) => {
      writer.on('finish', resolve);
      writer.on('error', reject);
    });
    return { localFilePath, gcsUri: fileUrl, fileSize: fs.statSync(localFilePath).size };
  }
}
```

---

## 4. Firestore Logging Integration

As specified in [REACTCloudLoggingStrategy](file:///Users/edwardblurock/git/WorkFlowProject/.agents/skills/REACTCloudLoggingStrategy/SKILL.md), each execution job updates the `LogJobDocument` in Firestore across all 3 subcollections (`users/{uid}/logs/...`, `users/{uid}/jobs/...`, `users/{uid}/sessions/...`):

```json
{
  "jobId": "job_1727800000000",
  "userId": "uid_12345",
  "taskName": "ReadCheckStoreDatabaseFileInput",
  "status": "COMPLETED",
  "inputFiles": [
    {
      "fileName": "molecules.sdf",
      "sourceType": "gcs",
      "gcsUri": "gs://blurock-database.firebasestorage.app/users/uid_12345/uploads/molecules.sdf",
      "downloadUrl": "https://firebasestorage.googleapis.com/v0/b/blurock-database.firebasestorage.app/o/...",
      "fileSize": 245890,
      "md5Hash": "d41d8cd98f00b204e9800998ecf8427e"
    }
  ],
  "gcsPrefix": "gs://blurock-database.firebasestorage.app/users/uid_12345/logs/db-modifying/years/2026/months/10/days/01/categories/database/jobs/job_1727800000000/",
  "createdAt": "2026-10-01T17:55:00.000Z"
}
```

---

## 5. Summary of Key Implementation Steps

1. **REACTInterface**:
   * Add Firebase Storage upload service (`StorageService`).
   * Update file input components to handle local file upload $\rightarrow$ `gs://` URI resolution or direct URL entry.
   * Send `{ fileSource, fileUrl, fileName }` payload to Orchestrator execution API.
2. **REACTCLOUD Orchestrator**:
   * Add GCS / HTTPS link resolver with local session disk caching (`/tmp/reactcloud/users/{uid}/cache/data/`).
   * Include `inputFiles` GCS link manifest in `LogJobDocument` in Firestore.
3. **C Backend**:
   * **No code changes required** in [`fileio.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/basis/fileio.c) or `chemdb` executable, as local file path is seamlessly hydrated into workspace.

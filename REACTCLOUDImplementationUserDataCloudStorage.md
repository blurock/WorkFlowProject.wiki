# Implementation Plan - User Data Cloud Storage Synchronization & FClose Tracking

This document outlines the architecture and implementation plan for synchronizing user-specific data files with Google Cloud Storage (`gs://<bucket>/users/<uid>/data/...`), integrating user data read fallback and automatic write synchronization via `OpenFileFromCurrent` and `FClose` in [`comlib/files.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/comlib/files.c).

---

## Architecture & Design Overview

```mermaid
flowchart TD
    A["OpenFileFromCurrent(dir, name, suffix, mode)"] --> B{"Mode?"}
    
    %% Read Flow
    B -- "Read ('r')" --> C{"Local File Exists?"}
    C -- "Yes" --> D["Open Local File (fopen)"]
    C -- "No" --> E["Fetch from GCS: users/{uid}/data/{filename}"]
    E -- "Download Success" --> D
    E -- "Not Found" --> F["Return Error (fopen failed)"]
    
    %% Write Flow
    B -- "Write ('w' / 'a')" --> G["Open Local File (fopen)"]
    G --> H["Register in Global Write Tracking Registry"]
    H --> I["Set Global Write Flag (Non-Null)"]
    
    %% Close Flow
    J["FClose(FILE *file)"] --> K["Close Local File (fclose)"]
    K --> L{"Is File in Write Registry?"}
    L -- "Yes (Write Flag Set)" --> M["Upload Local File to GCS: users/{uid}/data/{filename}"]
    M --> N["Clear Entry & Reset Write Flag to NULL"]
    L -- "No" --> O["Complete Close"]
```

---

## Key Requirements & Workflow

1. **User Cloud Storage Data Directory**:
   - Cloud Storage Path: `gs://<bucket>/users/<uid>/data/<relativePath>`
   - Mimics the `data/` directory structure in `REACTCLOUD`.
   - Environment variables passed from Node.js Orchestrator (`server.js`) to `chemdb` child processes:
     - `REACT_USER_ID`: Current authenticated user's ID (`uid`).
     - `GCS_BUCKET`: Target Cloud Storage bucket name (`blurock-database.appspot.com`).

2. **Read File Flow (`OpenFileFromCurrent` with mode `"r"`)**:
   - Resolve `filename` via `ProduceFileName(directory, name, suffix)`.
   - **Local Check**: Check if `filename` exists in the local user directory (`access(filename, F_OK)`).
   - **GCS Fallback**: If `filename` does NOT exist locally, invoke GCS download hook (`gcs-sync-user-data.sh download <filename> users/<uid>/data/<filename>`).
   - Open and return the local file handle.

3. **Write File Flow (`OpenFileFromCurrent` with mode `"w"`)**:
   - Open local file handle via `fopen(filename, "w")`.
   - If successful, record `file` handle, `local_filename`, and target `gcs_path` (`users/<uid>/data/<filename>`) into a global write registry in `comlib/files.c`.
   - Set global write flag `g_active_write_flag` to non-null.

4. **Global `FClose(FILE *file)` Routine**:
   - Routine defined in [`comlib/files.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/comlib/files.c) and prototyped in [`standard/comlib.h`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/standard/comlib.h).
   - Closes local file stream via `fclose(file)`.
   - Checks if `file` is registered in the global write tracking table.
   - If registered for **write** (non-null write flag):
     - Uploads the updated local file back to Cloud Storage at `users/<uid>/data/<filename>`.
     - Clears the registry entry and resets the global write flag to `NULL`.
   - Replaces all occurrences of `fclose` across the `REACTCLOUD` C codebase with `FClose`.

---

## User Review Required

> [!IMPORTANT]
> **Environment Variables & Execution Context**:
> The C binaries (`chemdb`) rely on `server.js` passing `REACT_USER_ID` and `GCS_BUCKET` in the process environment (`process.env`). In local CLI standalone runs without `server.js`, `REACT_USER_ID` defaults to `user_default_local`.

> [!NOTE]
> **Cloud Storage Sync Mechanism**:
> To perform lightweight GCS downloads/uploads cleanly from C without heavy libcurl GCS protocol code, `comlib/files.c` will invoke a dedicated shell helper script ([`gcs-sync-user-data.sh`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/bin/gcs-sync-user-data.sh)) using `gcloud storage` or `curl`/`gsutil` which operates synchronously during `OpenFileFromCurrent` (download) and `FClose` (upload).

---

## Proposed Changes

### Component 1: C Core Base & File Operations

#### [MODIFY] [`comlib/files.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/comlib/files.c)
- Add global write file registry table and active write flag:
  ```c
  #define MAX_OPEN_WRITE_FILES 32
  typedef struct {
      FILE *fp;
      char local_path[512];
      char gcs_path[512];
      int active;
  } WriteFileTracker;

  static WriteFileTracker g_write_file_table[MAX_OPEN_WRITE_FILES];
  static WriteFileTracker *g_active_write_flag = NULL;
  ```
- Implement helper functions: `RegisterWriteFile`, `UnregisterWriteFile`, `FindWriteFile`.
- Update `MasterOpenFile` / `OpenFileFromCurrent`:
  - **Read Mode (`"r"`)**: Check local file existence. If missing, invoke download helper for `users/{uid}/data/...`.
  - **Write Mode (`"w"`)**: Upon successful `fopen`, register `file` handle and target `gcs_path`, setting `g_active_write_flag`.
- Implement `extern int FClose(FILE *file)`:
  - Perform `fclose(file)`.
  - Check if `file` is registered in `g_write_file_table`.
  - If write entry exists (non-null flag), execute upload helper to sync local file to `users/{uid}/data/...` in Cloud Storage.
  - Reset `g_active_write_flag = NULL` and unregister entry.

#### [MODIFY] [`standard/comlib.h`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/standard/comlib.h) & [`standard/basic.h`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/standard/basic.h)
- Declare `extern int FClose(FILE *file);`.
- Add `#define fclose(f) FClose(f)` macro mapping or replace explicit `fclose` calls across modules.

#### [NEW] [`bin/gcs-sync-user-data.sh`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/bin/gcs-sync-user-data.sh)
- Shell script helper executable called by `files.c`:
  - Action `download <local_file> <gcs_path>`: Downloads file from `gs://<bucket>/<gcs_path>` to `<local_file>`.
  - Action `upload <local_file> <gcs_path>`: Uploads `<local_file>` to `gs://<bucket>/<gcs_path>`.

---

### Component 2: Codebase-wide `fclose` Substitution

#### [MODIFY] Replace `fclose` with `FClose` across all `REACTCLOUD` C modules:
- [`basis/fileio.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/basis/fileio.c)
- [`chemdb/mechanism.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/mechanism.c)
- [`chemdb/bensontables.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/bensontables.c)
- [`chemdb/dbmolsearch.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/dbmolsearch.c)
- [`chemdb/dbrxnsearch.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/dbrxnsearch.c)
- [`chemdb/asciiprp.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/asciiprp.c)
- [`chemdb/moldb.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/moldb.c)
- [`datmat/dtard0.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/datmat/dtard0.c)
- [`datmat/dtard1.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/datmat/dtard1.c)
- [`datmat/varlst1.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/datmat/varlst1.c)
- [`ffield/ffield1.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/ffield/ffield1.c)
- [`gentrans/readchain.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/gentrans/readchain.c)
- [`rxn/rxn1.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/rxn/rxn1.c)
- [`spectrum/bind.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/spectrum/bind.c)
- [`spectrum/specms.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/spectrum/specms.c)
- [`spectrum/specprt.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/spectrum/specprt.c)
- [`structgen/structgen.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/structgen/structgen.c)

---

### Component 3: Node.js Orchestrator Environment Contract

#### [MODIFY] [`orchestrator/server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js)
- Inject `REACT_USER_ID` and `GCS_BUCKET` into the environment when spawning `chemdb`:
  ```javascript
  env: {
    ...process.env,
    REACTROOT,
    CCROOT: REACTROOT,
    REACT_USER_ID: uid,
    GCS_BUCKET: BUCKET_NAME
  }
  ```

---

## Verification Plan

### Automated Tests
1. **Compilation Check**:
   - Recompile REACT libraries and `chemdb` binary:
     `make clean && make all && make runsetup`
2. **Local Execution Verification**:
   - Run sample input scripts (`PrintMoleculeList.inp`) to verify clean file opening and closing without regression.

### Manual Verification & Cloud Test
1. **Read Fallback Verification**:
   - Delete a data file from local workspace while ensuring it exists in Cloud Storage `users/<uid>/data/`.
   - Run `chemdb` command requiring the file and verify `OpenFileFromCurrent` automatically downloads it from Cloud Storage into local directory.
2. **Write Sync Verification**:
   - Run a command that generates/writes a user data file (`OpenWriteFileFromCurrent`).
   - Verify `FClose` detects the write flag, closes the file, and automatically uploads the file to `gs://blurock-database.appspot.com/users/<uid>/data/<filename>`.

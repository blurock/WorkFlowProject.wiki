# Implementation Plan: Efficient Mechanism Generation & Storage-Based Artifact Streaming

## 1. Executive Summary & Problem Analysis

### Current Architecture & Bottlenecks
* **Payload Bloat**: During mechanism generation (`/api/run-submechanism` and `/api/run-combine-submechanisms`), the Node.js Orchestrator reads all output files (`.mech`, `.sdf`, `.thm`, `.corrs`) and stdout (`execution.log`), concatenates them into a single string (`combinedOutput`), and sends the entire bundle in the HTTP POST response.
* **Network & Memory Overhead**: A typical mechanism output can range from 1 MB to 20+ MB. When running a **Submechanism Path Set** (a batch of 9 to 15 submechanisms in sequence), hundreds of megabytes of redundant text traverse the HTTP connection, leading to browser memory bloat, high latency, and occasional buffer truncation.
* **Tight Coupling**: Raw execution outputs and log files are trapped inside HTTP response strings rather than being addressable, downloadable cloud assets.

### Desired Architecture
* **Minimal HTTP Response**: The HTTP POST response returns only lightweight metadata (~1 KB) containing the mechanism identifiers, exit status, and the Firebase Storage directory location with a file manifest.
* **Firebase Storage Repository**: The backend uploads all generated artifacts (`.mech`, `.sdf`, `.thm`, `.corrs`, `execution.log`, etc.) into a dedicated directory under `users/{uid}/mechanisms/{mechName}/`.
* **Zero-Download Lazy Viewing**: The frontend only downloads an ASCII file when the user clicks on its respective tab.
* **Fixed-Width ASCII Panel**: A dedicated, read-only UI viewer displays raw ASCII files with monospace typography, line numbers, and a download action.

---

## 2. Technical Clarification: Data Structure for Full Catalog Details

> [!IMPORTANT]
> **Question Answered**: *"what data structure is used for 'When viewing full catalog details, ' is it the Firestore (JSON) object?"*

**No, it is NOT a Firestore JSON object.**

1. **The Backend C Data Structure**:
   When viewing full catalog details for a mechanism (`mechanismsService.getItemDetails(mechName)`), the frontend executes:
   ```text
   CreateOpenClose Start Quit 
   DbaseOps Mechanisms Parameters MechDirectory Input . Quit RootMechName Input <mechName> Quit Quit 
   Retrieve Print Quit Quit Quit
   ```
   Inside the `chemdb` C backend, this loads the compiled binary representation into the **`DetailedMechanism`** C structure (defined in [`REACTCLOUD/struct/chemdb/mech.def`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/struct/chemdb/mech.def#L56-L67)):
   ```text
   DetailedMechanism 02 detailedmechanism
      0 RxnSet: MechanismReactionSet
      1 MolSet: MechanismMoleculeSet
      2 Molecules: MoleculeSet (unregistered species)
      3 Reactions: ReactionSet (unregistered reactions)
      4 Values: SetOfPropertyValues
   ```
   The `Print` command prints this C structure as ASCII formatted text directly to stdout.

2. **What IS Stored in Firestore?**:
   Firestore only stores the **`MechanismPathway`** document (under `users/{uid}/databases/MechanismPathway/records/{pathwayName}`), which represents the **`ReadChainSet`** (the sequence of reaction patterns and auxiliary molecules that defines how to *build* the mechanism). The compiled mechanism itself is not stored as a Firestore JSON document.

---

## 3. Architecture & Message Passing Design

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Browser
    participant UI as Angular REACTInterface
    participant Orch as Node.js Orchestrator (/api/run-submechanism)
    participant Chem as chemdb (C Backend)
    participant GCS as Firebase Storage (GCS Bucket)
    participant FS as Firestore (Job Logs)

    User->>UI: Click "Execute Path Set" or "Generate"
    UI->>Orch: POST /api/run-submechanism { molecule, rootName, mechName }
    Orch->>Chem: Spawn chemdb with CallChain.inp
    Chem-->>Orch: Generates .mech, .sdf, .thm, .corrs, execution.log on disk
    
    rect rgb(235, 248, 255)
        Note over Orch,GCS: Artifact Persistence (users/{uid}/mechanisms/{mechName}/)
        Orch->>GCS: Upload .mech, .sdf, .thm, .corrs, execution.log
        Orch->>GCS: Generate Signed Download URLs (7-day TTL)
        Orch->>FS: Record Job Document with Mechanism Storage Manifest
    end

    Orch-->>UI: Minimal HTTP Response (~1 KB JSON) with storageDirectory & fileManifest
    UI->>User: Display Status, File List & Mechanism Summary

    opt User Clicks File Tab (e.g., .mech or execution.log)
        rect rgb(240, 255, 240)
            Note over UI,GCS: On-Demand Lazy Stream (Zero extra Orch load)
            UI->>GCS: HTTP GET Signed Download URL
            GCS-->>UI: Raw ASCII Stream (text/plain)
            UI->>UI: Cache in Memory & Display in Monospace Panel
        end
    end
```

---

## 4. Phase-by-Phase Implementation Plan

### Phase 1: Orchestrator Mechanism Artifact Storage (`server.js`)
* **Endpoint Updates**: Modify `/api/run-submechanism` and `/api/run-combine-submechanisms` in [`REACTCLOUD/orchestrator/server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L1604).
* **Target Storage Directory**:
  ```text
  users/{uid}/mechanisms/{mechName}/
  ```
* **Files Uploaded**:
  - `${mechName}.mech` (Mechanism Reactions)
  - `${mechName}.sdf` (Molecule Structures)
  - `${mechName}.thm` (Molecule Thermodynamics)
  - `${mechName}.corrs` (Name Correspondences)
  - `execution.log` (Execution console log)
  - `${actualRunRoot}.inp` / `${cleanRootName}.lsr` (Optional input audit scripts)
* **New Minimal Response Schema**:
  ```json
  {
    "molecule": "propane",
    "rootName": "BasicLowTemp",
    "mechName": "propane-BasicLowTemp",
    "exitCode": 0,
    "error": "",
    "storageDirectory": "users/user_123/mechanisms/propane-BasicLowTemp",
    "gcsPrefix": "gs://blurock-database.firebasestorage.app/users/user_123/mechanisms/propane-BasicLowTemp/",
    "files": [
      {
        "filename": "propane-BasicLowTemp.mech",
        "label": "Mechanism Reactions (.mech)",
        "fileType": "mech",
        "sizeBytes": 14205,
        "downloadUrl": "https://storage.googleapis.com/..."
      },
      {
        "filename": "propane-BasicLowTemp.sdf",
        "label": "Molecule Structures (.sdf)",
        "fileType": "sdf",
        "sizeBytes": 38100,
        "downloadUrl": "https://storage.googleapis.com/..."
      },
      {
        "filename": "propane-BasicLowTemp.thm",
        "label": "Thermodynamics (.thm)",
        "fileType": "thm",
        "sizeBytes": 12400,
        "downloadUrl": "https://storage.googleapis.com/..."
      },
      {
        "filename": "propane-BasicLowTemp.corrs",
        "label": "Name Correspondences (.corrs)",
        "fileType": "corrs",
        "sizeBytes": 3200,
        "downloadUrl": "https://storage.googleapis.com/..."
      },
      {
        "filename": "execution.log",
        "label": "Execution Log",
        "fileType": "log",
        "sizeBytes": 85400,
        "downloadUrl": "https://storage.googleapis.com/..."
      }
    ]
  }
  ```

---

### Phase 2: Archive & Logging Integration
* **Update `persistUserWorkspace`** in [`server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L474):
  - When saving the `LogJobDocument` in Firestore (`users/{uid}/logs/...` and `users/{uid}/jobs/{jobId}`), include a `mechanismMetadata` block:
    ```javascript
    mechanismMetadata: {
      mechName,
      molecule,
      rootName,
      storageDirectory: `users/${uid}/mechanisms/${mechName}`,
      files: fileManifest
    }
    ```
  - This allows the **Archive Log** viewer ([`LoggingAdminComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/logging-admin/logging-admin.component.ts)) to link directly to the mechanism storage directory and its files.

---

### Phase 3: Frontend Data Models & Service Updates
* **Models**: Update `ApiRunSubmechanismResponse` in [`react-cloud-api.service.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/react-cloud-api.service.ts):
  ```typescript
  export interface MechanismStorageFile {
    filename: string;
    label: string;
    fileType: 'mech' | 'sdf' | 'thm' | 'corrs' | 'log' | 'inp';
    sizeBytes: number;
    downloadUrl: string;
    content?: string; // Lazily loaded in-memory
  }

  export interface ApiRunSubmechanismResponse {
    molecule: string;
    rootName: string;
    mechName: string;
    exitCode: number;
    error?: string;
    storageDirectory: string;
    gcsPrefix: string;
    files: MechanismStorageFile[];
    output?: string; // Optional backwards-compatibility fallback
  }
  ```
* **Text Fetching Utility**: Add a lightweight retrieval method to [`ReactCloudApiService`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/react-cloud-api.service.ts) using `HttpClient.get(url, { responseType: 'text' })` with an in-memory `Map<string, string>` cache to avoid re-fetching previously viewed tabs.

---

### Phase 4: Monospace ASCII Artifact Viewer Component
Create a reusable standalone Angular component:
`MechanismArtifactViewerComponent` (`src/app/components/mechanism-artifact-viewer/`)

#### Key Features:
1. **Vertical / Horizontal File Navigation**:
   - Tab bar or side list displaying the files (`.mech`, `.sdf`, `.thm`, `.corrs`, `execution.log`) with file size badges.
2. **Scrollable Fixed-Space Text Panel**:
   - Monospace font family (`font-family: 'JetBrains Mono', 'Fira Code', 'Roboto Mono', Menlo, monospace; font-size: 13px; line-height: 1.5;`).
   - Sticky header with quick actions:
     - **Copy to Clipboard** button.
     - **Download File** button (downloads the raw ASCII file using a browser anchor tag).
     - **Toggle Line Wrap** button.
     - **Line Count / Size indicator**.
3. **Lazy Fetching on Tab Click**:
   - When a tab is selected, if `file.content` is not yet populated, a progress spinner shows while the text is fetched from `file.downloadUrl`. Once fetched, it is cached in memory.
4. **Read-Only / Non-Editable**:
   - Pure HTML `<pre><code>` container with custom scrollbars, preventing accidental edits while maintaining full text selection and copyability.

---

### Phase 5: Integration into Submechanism and Batch Interfaces
1. **[SubmechanismPathSetComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/submechanism-path-set/submechanism-path-set.component.ts)**:
   - In batch mode, each step stores the `files` array and `storageDirectory`.
   - The results view embeds the new `MechanismArtifactViewerComponent`.
   - Switching between generated submechanisms from the pull-down instantly updates the active directory and file list.
2. **[SubmechanismCreatorComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/submechanism-creator/submechanism-creator.component.ts)**:
   - Replace the heavy parsed tab view with the lightweight file tabs, or provide a toggle between "Raw ASCII Artifacts" and "2D Chemical Structure Viewer" (which parses only the `.sdf` file on demand).

---

## 5. Architectural Recommendations & Best Practices

### Recommendation 1: On-Demand Chemical Structure Parsing
* Currently, both `SubmechanismPathSetComponent` and `SubmechanismCreatorComponent` immediately parse molecule sections and 2D Ketcher blocks for the entire output.
* **Recommendation**: If the user desires 2D molecular structures, the UI should only fetch and parse the `${mechName}.sdf` file (which is specifically the molecule structures), completely ignoring the `.mech`, `.thm`, and `execution.log` files. This cuts parsing time by >80%.

### Recommendation 2: GZIP Content Encoding on Cloud Storage
* When uploading files in `server.js` using `@google-cloud/storage`, set:
  ```javascript
  await bucket.upload(filePath, {
    destination: gcsPath,
    metadata: {
      contentType: 'text/plain; charset=utf-8',
      contentEncoding: 'gzip' // For compressed transfers
    },
    gzip: true
  });
  ```
* Google Cloud Storage will automatically gzip-compress ASCII files on upload. When downloaded by the browser via the signed URL, Cloud Storage serves them with `Content-Encoding: gzip`, reducing transfer payload by 85–92%.

### Recommendation 3: Zip Bundle Export
* Provide a single "Download All Artifacts (.zip)" button. The Orchestrator can create an archive file `${mechName}_artifacts.zip` in the same Storage directory so users can download everything in one click for Chemkin or external modeling tools.

### Recommendation 4: Predictable Storage Cleanup / Prune Policy
* Storing artifacts under `users/{uid}/mechanisms/{mechName}/` makes deletion straightforward:
  ```javascript
  await bucket.deleteFiles({ prefix: `users/${uid}/mechanisms/${mechName}/` });
  ```
* When a user deletes a mechanism or triggers a log cleanup, the entire mechanism folder is swept without impacting other data.

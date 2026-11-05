Here is a complete explanation of why cached files exist, how and when they are used, and an implementation plan for a declarative **Task Output Catalog** so tasks only ever collect and log their legitimate outputs.

---

### 1. Why Are Cached Files Necessary?

The REACT stack has a unique architectural split:
- **Modern Web / Cloud Layer** (Angular Frontend, Node.js Orchestrator, Cloud Firestore, Google Cloud Storage).
- **High-Performance C Computational Backend** (`chemdb`, `pstore`, `genrxn`, `linint`).

The C backend **does not speak HTTP, Firestore, or Cloud Storage**:
1. **Local Filesystem Requirement**:
   `chemdb` was written to read directly from POSIX directory paths using standard C `fopen()` (e.g. `./data/mol/`, `./data/rxn/`, `./elements.xml`, or `.`). Whenever a molecule, substructure, or reaction pattern is requested, `chemdb` expects a physical file on the local filesystem.
2. **Sub-second Performance & GCS Latency**:
   If the orchestrator had to re-download `butane.sdf`, `subsAldPeroxy.sdf`, `RO2Isomerization.lst`, and all reaction tables from Cloud Storage on *every single* click or API call, each submechanism step or reaction pattern test would incur hundreds of milliseconds of network latency and GCS API costs. The local user disk cache (`/tmp/reactcloud/users/<uid>/cache/data/`) makes repeated submechanism runs and interactive tests sub-second.
3. **Multi-File Companion Dependencies**:
   In `chemdb`, a reaction pattern list (`.lst`) often depends on companion files (e.g. a `.mol` file and a `.sdf` substructure file). The cache holds these companion files together so `chemdb`'s pattern parser doesn't crash with `RECOVER` missing-file errors.

---

### 2. When Would a Cached File Be Used?

Cached files are **inputs**, specifically:

| Cached File Type | Example | When It Is Used |
| :--- | :--- | :--- |
| **User-Added Molecules** | `1-butyl-radical.sdf`, `butane.sdf` | When a user draws or stores a new molecule in the database and runs submechanisms or thermochemistry on it. |
| **Custom Substructures** | `subsAldPeroxy.sdf` | When reaction patterns require matching specific functional groups or radical centers. |
| **Reaction Pattern Lists** | `RO2Isomerization.lst`, `RO2Isomerization.mol` | When generating reactions from a specific pathway that references that pattern list. |
| **Pathway Definitions** | `BasicLowTemperatureV2.5.1.lsr` | When executing a submechanism from path without fetching from Firestore every time. |

**The fundamental problem was not that cache files exist, but how they were handled during job execution:**
- `hydrateUserWorkspace` dumped *every cached file the user ever touched* into the root of the ephemeral job directory.
- `persistUserWorkspace` had no concept of what the job was *supposed* to produce; it simply scanned the directory and uploaded *every file it found* as an output artifact of that job.

---

### 3. Implementation Plan: Task Output Catalog

To permanently separate **inputs** from **job outputs**, we should implement a declarative **Task Output Catalog** in the orchestrator.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Task Descriptor Registry                        │
│                                                                        │
│  Task Type: 'submechanism_generation'                                  │
│   ├── Inputs:  [ <actualRunRoot>.lsr, <actualRunRoot>.api.inp ]        │
│   ├── Outputs: [ <mechName>.mech, <mechName>.sdf, <mechName>.thm,     │
│   │              <mechName>.corrs, <mechName>_artifacts.zip ]          │
│   └── Logs:    [ execution.log, <actualRunRoot>.api.inp ]              │
│                                                                        │
│  Task Type: 'format_check'                                             │
│   ├── Inputs:  [ <inputFilename> ]                                     │
│   ├── Outputs: [ <base>.Format.out ]                                   │
│   └── Logs:    [ execution.log ]                                       │
│                                                                        │
│  Task Type: 'catalog_print'                                            │
│   ├── Inputs:  [ run.inp ]                                             │
│   ├── Outputs: [ <base>.ans, <base>.out ]                              │
│   └── Logs:    [ execution.log, run.inp ]                              │
└────────────────────────────────────────────────────────────────────────┘
```

#### Step 1: Define `TASK_OUTPUT_CATALOG` in `server.js`
Create a centralized catalog of task specifications defining the exact output files and log artifacts for each task category:

```javascript
const TASK_OUTPUT_CATALOG = {
  submechanism_generation: {
    category: 'mechanisms',
    getArtifactPatterns: (meta) => [
      `${meta.mechName}.mech`,
      `${meta.mechName}.sdf`,
      `${meta.mechName}.thm`,
      `${meta.mechName}.corrs`,
      `${meta.mechName}_artifacts.zip`,
      'read.lsr'
    ],
    getLogPatterns: (meta) => ['execution.log', '*.api.inp', 'run.inp']
  },
  combine_submechanisms: {
    category: 'mechanisms',
    getArtifactPatterns: (meta) => [
      `${meta.mechName}.mech`,
      `${meta.mechName}.sdf`,
      `${meta.mechName}.thm`,
      `${meta.mechName}.corrs`,
      `${meta.mechName}_artifacts.zip`
    ],
    getLogPatterns: (meta) => ['execution.log', 'combine.api.inp', 'run.inp']
  },
  reaction_pattern_test: {
    category: 'rxnpattests',
    getArtifactPatterns: (meta) => [
      `${meta.mechName}.mech`,
      `${meta.mechName}.sdf`,
      `${meta.mechName}.thm`,
      `${meta.mechName}.corrs`,
      `${meta.mechName}_artifacts.zip`
    ],
    getLogPatterns: (meta) => ['execution.log', '*.api.inp', 'run.inp']
  },
  format_check: {
    category: 'format_check',
    getArtifactPatterns: (meta) => ['*.Format.out'],
    getLogPatterns: (meta) => ['execution.log', 'run.inp']
  },
  catalog_print: {
    category: 'catalog_print',
    getArtifactPatterns: (meta) => ['*.ans', '*.out'],
    getLogPatterns: (meta) => ['execution.log', 'run.inp']
  },
  generic_script: {
    category: 'script_runner',
    getArtifactPatterns: (meta) => ['*.ans', '*.out', '*.dat'],
    getLogPatterns: (meta) => ['execution.log', 'run.inp']
  }
};
```

#### Step 2: Input Directory Isolation (`data/` vs `.`)
- **Keep workspace root (`.`) clean**:
  Instead of linking all cached molecules directly into `.`, mount or link them under `data/mol/` or `data/` where `chemdb` normally searches.
- If legacy scripts require `MolDirectory="."`, keep them as symlinks.
- Any file present in `workspaceDir` *before* the job spawns (`initialWorkspaceFiles = new Set(fs.readdirSync(workspaceDir))`) is marked as an **input**, never an output.

#### Step 3: Catalog-Driven Artifact Collection in `persistUserWorkspace`
- When `persistUserWorkspace()` runs, it looks up the job's `jobCategory` in `TASK_OUTPUT_CATALOG`.
- It matches candidate output files against `getArtifactPatterns(meta)` and `getLogPatterns(meta)`.
- **Any file that does not match the catalog for that task is discarded as an unrequested temporary file**.
- This completely guarantees that an `OlefinDecomp...` submechanism run will *never* upload `RO2Isomerization.*`, `1-butyl-radical.sdf`, or other unrelated files to the log artifacts or Firestore.

#### Step 4: Add Metadata to the Firestore Document
Include the matched catalog profile in the Firestore document:
```json
{
  "jobCategory": "submechanism_generation",
  "taskCatalog": "submechanism_generation",
  "expectedArtifacts": ["butane-OlefinDecompThroughAlphaRadicalV2.mech", ...],
  "files": [ ... only catalog-matched files ... ]
}
```

---

### Next Action

Would you like me to proceed with implementing this **Task Output Catalog** in [`REACTCLOUD/orchestrator/server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js)?
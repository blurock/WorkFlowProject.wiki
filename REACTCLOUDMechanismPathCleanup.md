Searched for "Submechanism from Path"
Searched for "path set"
Searched for "MechanismPathway"
Viewed ReadChainSetInFirestore.md:1-53
Searched for "submechanism"
Viewed server.js:1410-1550
Viewed CallChain.inp:1-73
Searched for "GenerateChainMechanism"
Viewed genrxn.c:50-180
Viewed genrxn.c:590-700
Viewed genrxn.c:700-760
Searched for "ReadInChainDefinition"
Viewed genrxn.c:910-960
Viewed readchain.c:330-370
Viewed dboperations.cmd:460-488
Searched for "TransformRxn"
Viewed chain.c:70-110
Viewed command-templates.registry.ts:390-480
Listed directory submechanism-creator
Viewed submechanism-creator.component.ts:1-250
Viewed react-cloud-api.service.ts:240-300
Searched for "Submechanism"
Viewed submechanism-path-set.component.ts:1-180
Viewed submechanism-path-set.component.ts:220-280
Viewed submechanism-path-set.component.ts:280-320
Viewed mechanism-pathways.service.ts:1-140
Viewed mechanism-pathways.service.ts:180-240
Viewed mechanism-pathway-creator.component.ts:840-950
Viewed combine-submechanisms.component.ts:1-100
Viewed combine-submechanisms.component.ts:130-170
Viewed test-reaction-pattern.component.ts:240-295
Searched for "pathway"
Searched for "CallChain"
Viewed runchain.sh:1-117
Viewed runchemprg.sh:1-26
Searched for "TransformRxn"
Searched for "main("
Viewed main.c:50-110
Listed directory submechanisms
Searched for "/api/db/listSummary"
Viewed server.js:1915-2000
Viewed mechanism-pathway-creator.component.ts:145-180
Listed directory catalog
Viewed mechanisms.service.ts:1-23
Viewed base-catalog.service.ts:1-70
Viewed task-category-registry.service.ts:90-140
Searched for "mechanism-pathway-creator"
Viewed task-category-registry.service.ts:140-165
Viewed read-check-store.component.ts:260-310
Searched for "MechanismPathway"
Searched for "ReadJSONReadChainSetFromString"
Searched for "ReadJSONReadChainSet"
Searched for "ReadJSONReadChainSetFromString"
Searched for "WriteJSONReadChainSetToString"
Viewed genrxn.c:500-590
Searched for "ReadJSONReadChainSet"
Viewed genrxn.c:1-50
Viewed gentrans.h:1-100
Viewed gentrans.h:101-150
Searched for "ReadChainSet"
Searched for ".lsr"

# Mechanism Pathway: Architecture Audit, Transfer Analysis & Modernization Plan

---

## 1. Executive Summary

A **Mechanism Pathway** (represented in the C core engine as `ReadChainSet` and historically stored as `.lsr` files) specifies an ordered sequence of reaction steps, associated reaction patterns, and auxiliary molecules used to generate elementary kinetic mechanisms.

Currently, the system is in an **inconsistent, hybrid state**:
- **Firestore storage exists**: The collection path `users/{uid}/databases/MechanismPathway/records/{pathwayName}` is fully supported in the Orchestrator, with C functions ([FetchReadChainSetFromFirestore](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/genrxn.c#L602) and [StoreReadChainSetToFirestore](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/genrxn.c#L668)), and Angular's [MechanismPathwaysService](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/mechanism-pathways.service.ts).
- **Generation pipelines still rely on files**: The submechanism generation tasks (*Submechanism from Path*, *Submechanism Path Set*, and *Test Reaction Pattern*), as well as the path listing endpoint (`/api/submechanisms`), still scan and copy static `.lsr` files on disk (`REACTROOT/data/mechs/submechanisms/`).
- **Disconnected workflows**: Pathways created or edited in Firestore using [MechanismPathwayCreatorComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/mechanism-pathway-creator/mechanism-pathway-creator.component.ts) or stored via [ReadCheckStoreComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/read-check-store/read-check-store.component.ts) **cannot** be executed by *Submechanism from Path* because the Orchestrator fails with `404` when it cannot find a matching `.lsr` file on the local server disk.

Below is an exhaustive outline of where mechanism pathways are used, their current sources, how pathways are transferred, and a comprehensive modernization plan to make **Firestore the single source of truth (SSOT)**.

---

## 2. Comprehensive Outline of Mechanism Pathway Usages

The table below catalogs every component, endpoint, service, and backend routine that interacts with Mechanism Pathways:

| Layer / Component | Location | Role / Action | Current Source | Status & Analysis |
| :--- | :--- | :--- | :--- | :--- |
| **Pathway Creator & Editor** | [mechanism-pathway-creator.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/mechanism-pathway-creator/mechanism-pathway-creator.component.ts) | Visual creation, step editing, saving, loading, and deleting pathways | **Firestore** (`/api/db/*`) *(Optional .lsr file import/export)* | **Modernized.** Interacts directly with Firestore `MechanismPathway`. Can import/export `.lsr` text. |
| **Submechanism from Path** | [submechanism-creator.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/submechanism-creator/submechanism-creator.component.ts) | Generates submechanism from a molecule and a selected pathway | **File System** (`/api/submechanisms` & local `.lsr`) | **Legacy.** Pathway list is loaded from disk files; execution fails if `.lsr` is not on the server disk. |
| **Submechanism Path Set** | [submechanism-path-set.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/submechanism-path-set/submechanism-path-set.component.ts) | Batch generates submechanisms across a list of pathway roots | **File System** (Hardcoded list + `/api/submechanisms`) | **Legacy.** Contains 9 hardcoded default string names (`BetaHPeroxyToOlefin`, etc.); passes names to file-bound backend. |
| **Combine Submechanisms** | [combine-submechanisms.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/combine-submechanisms/combine-submechanisms.component.ts) | Cartesian product of molecules × paths to build combine list | **File System** (`/api/submechanisms`) | **Legacy.** `loadSubmechanismPaths()` populates autocomplete exclusively from disk `.lsr` files. |
| **Read, Check & Store Database** | [read-check-store.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/read-check-store/read-check-store.component.ts) | 3-step file ingestion: Read `.lsr`, check against chemdb, store to Firestore | **File $\rightarrow$ Firestore** | **Functional Bridge.** Reads an uploaded `.lsr` file, checks via `DBReadCheckChain`, and saves to Firestore via `DBReadStoreChain`. |
| **Test Reaction Pattern** | [test-reaction-pattern.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/test-reaction-pattern/test-reaction-pattern.component.ts) | Tests drawn pattern with auxiliary radicals | **File System** (`/api/save-lsr`) | **Legacy workaround.** Generates temporary `.lsr` text and writes it to disk before calling `runSubmechanismFromPath`. |
| **Mechanism Pathways Service** | [mechanism-pathways.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/mechanism-pathways.service.ts) | Service for CRUD on Firestore `MechanismPathway` + `.lsr` parser | **Firestore** (`/api/db/listSummary`, `/api/db/fetch`, etc.) | **Modernized.** Ready to serve as the unified service for all pathway operations. |
| **Cloud API Service** | [react-cloud-api.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/react-cloud-api.service.ts#L250-L295) | HTTP client methods: `saveLsrFile()`, `getSubmechanismPaths()`, `runSubmechanismFromPath()` | **File System** | Hits file-based endpoints `/api/submechanisms`, `/api/save-lsr`, and `/api/run-submechanism`. |
| **Command Templates Registry** | [command-templates.registry.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/templates/command-templates.registry.ts#L393-L425) | Generates `chemdb` command streams for `ReadCheck` and `ReadStore` | **File System** | Dispatches `DbaseOps Chain Parameters TransformRxn <rootName> ... ReadCheck/ReadStore`. |
| **Output Parser Service** | [execution-output-parser.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/execution-output-parser.service.ts#L142-L215) | Parses `MechanismPathwayReport` from chemdb stdout | Output Stream | Parses check reports emitted by `DBReadCheckChain`. |
| **Orchestrator: List Paths** | [server.js: /api/submechanisms](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L1463-L1477) | Returns list of available pathway root names | **File System** | `fs.readdirSync(path.join(REACTROOT, 'data/mechs/submechanisms'))` filtering for `.lsr`. Does **not** read Firestore. |
| **Orchestrator: Run Submechanism** | [server.js: /api/run-submechanism](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L1482-L1555) | Executes submechanism generation | **File System** | Scans 7 filesystem search dirs for `<rootName>.lsr`. If not on disk, throws `404`. Copies file to workspace as `read.lsr`. |
| **Orchestrator: Save LSR** | [server.js: /api/save-lsr](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js#L1416-L1458) | Saves `.lsr` content to local disk | **File System** | Writes directly to `data/mechs/submechanisms/${cleanRootName}.lsr`. |
| **C HTTP Server Daemon** | [http-server.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/src/http-server.c#L1636-L1788) | Embedded HTTP server endpoints | **File System** | Mirrors legacy behavior: reads directories and runs jobs via `CallChain.inp`. |
| **C Core: Generate Mechanism** | [genrxn.c: GenerateChainMechanism](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/genrxn.c#L63-L103) | Core chemdb generator for chain mechanisms | **Hybrid (Faulty)** | Checks Firestore for `TransformRxn`, but because `CallChain.inp` lacks `TransformRxn`, it defaults to `"read"`. Firestore check for `"read"` fails, falling back to reading `read.lsr` from disk. |
| **C Core: ReadCheck / ReadStore** | [genrxn.c: DBReadCheckChain / DBReadStoreChain](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/genrxn.c#L723-L1034) | Validates `.lsr` against databases and commits to Firestore | **File $\rightarrow$ Firestore** | Reads `TransformDir/TransformRxn.lsr` using `ReadInChainDefinition`, validates molecules and patterns, stores JSON to Firestore via `StoreReadChainSetToFirestore`. |
| **C Core: File Reader** | [readchain.c: ReadInChainDefinition](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/gentrans/readchain.c#L339-L490) | Parses `.lsr` file syntax into C `ReadChainSet` | **File System** | Reads lines, parses step blocks (`:\`), reactions, and auxiliary molecules. |
| **Job Template & Shell Script** | [CallChain.inp](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/inputs/CallChain.inp) & [runchain.sh](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/scripts/runchain.sh) | Execution harness for running submechanism chain | **File System** | `runchain.sh` does `cp $ROOTNAME.lsr $REACTROOT/data/read.lsr` and invokes `chemdb read 1 ...`. |

---

## 3. How the Mechanism Pathway is Currently Transferred

### A. "Submechanism from Path" Flow
When a user selects a molecule (e.g. `propane`) and a path (e.g. `BasicLowTemp`) in [SubmechanismCreatorComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/submechanism-creator/submechanism-creator.component.ts) and clicks **Execute**:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as SubmechanismCreatorComponent
    participant Orch as Orchestrator (/api/run-submechanism)
    participant Disk as Local FileSystem (data/mechs/submechanisms)
    participant CChem as chemdb (GenerateChainMechanism)
    participant FS as Firestore (users/.../MechanismPathway)

    User->>UI: Selects molecule="propane", rootName="BasicLowTemp"
    UI->>Orch: POST { molecule, rootName, supplement }
    Note over UI,Orch: Only the string name "BasicLowTemp" is sent!
    
    Orch->>Disk: Search for BasicLowTemp.lsr across 7 directories
    alt File Not Found on Disk
        Orch-->>UI: 404 Error: "Could not find path chain definition (.lsr) file"
    else File Found
        Disk-->>Orch: Read BasicLowTemp.lsr content
        Orch->>Disk: Write content to workspaceDir/read.lsr and REACTROOT/data/read.lsr
        Orch->>CChem: Execute chemdb with CallChain.inp (runRoot="read")
        
        CChem->>CChem: Check argument "TransformRxn" (defaults to "read")
        CChem->>FS: FetchReadChainSetFromFirestore("read")
        FS-->>CChem: Not Found (key "read" does not exist)
        CChem->>Disk: Fallback: ReadInChainDefinition("read.lsr")
        Disk-->>CChem: Parsed ReadChainSet
        CChem->>CChem: Generate mechanism reactions & thermo
        CChem-->>Orch: Job output & generated files (.mech, .sdf, .thm)
        Orch-->>UI: Return result & execution log
    end
```

#### Key Flaws Identified:
1. **The pathway definition is never transferred from Firestore**: The API expects the file to pre-exist on the server disk. If a user defines a pathway in Firestore, it is inaccessible to this generator.
2. **Chemdb argument decoupling**: In [CallChain.inp](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/inputs/CallChain.inp#L35-L53), the parameter `TransformRxn` is never set. Because `dboperations.cmd` defines its default as `DEFAULT_STRING MASTER`, it evaluates to `bind->Name`, which is `"read"`. Thus, `GenerateChainMechanism` queries Firestore for `"read"` instead of `"BasicLowTemp"`, always forcing a fallback to `read.lsr` on disk.

### B. "Submechanism from Path Set" Flow
In [SubmechanismPathSetComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/submechanism-path-set/submechanism-path-set.component.ts):
1. The UI has a hardcoded array `INITIAL_PATHS` containing 9 path names:
   ```typescript
   ['BetaHPeroxyToOlefin', 'AlkoxyFromPeroxy', 'BasicLowTemperatureV3', ...]
   ```
2. For each path in the set, the component sequentially calls `apiService.runSubmechanismFromPath(molecule, path, supplement)`.
3. Every single call repeats the exact same file-based flow described above, expecting 9 separate `.lsr` files to exist on disk.

---

## 4. Consistent Plan for Mechanism Pathway Transfer and Source

To make Firestore the single source of truth (SSOT) while maintaining backward compatibility with legacy scripts and external `.lsr` files, implement the following four-phase plan:

```mermaid
graph TD
    subgraph UI ["REACTInterface (Frontend)"]
        MPC["Mechanism Pathway Creator (Visual Editor)"]
        RCS["Read-Check-Store DB (File Uploader)"]
        SMC["Submechanism from Path"]
        SPS["Submechanism Path Set"]
        CSM["Combine Submechanisms"]
        MPS["MechanismPathwaysService (Unified Service)"]
    end

    subgraph FS ["Firestore Database (Single Source of Truth)"]
        Coll[("users/{uid}/databases/MechanismPathway/records/{Name}")]
    end

    subgraph BE ["REACTCLOUD / Orchestrator (Backend)"]
        APISub["/api/submechanisms (Firestore Summary Query)"]
        APIRun["/api/run-submechanism (Hydrate from Firestore)"]
        ChemDB["chemdb: GenerateChainMechanism"]
    end

    MPC -->|Save/Load JSON| Coll
    RCS -->|Store Validated JSON| Coll
    Coll -->|List Summary| APISub
    APISub -->|Path Names & Meta| MPS
    MPS --> SMC
    MPS --> SPS
    MPS --> CSM
    SMC -->|POST molecule, rootName| APIRun
    SPS -->|POST molecule, rootName| APIRun
    APIRun -->|Fetch JSON| Coll
    APIRun -->|Write workspace/{rootName}.lsr| ChemDB
    ChemDB -->|Direct Firestore Fetch (TransformRxn)| Coll
```

### Phase 1: Database Seeding & Migration
1. **Seed Existing Files into Firestore**:
   - Write a migration script (e.g. `scripts/migrate-lsr-to-firestore.js` or an Orchestrator endpoint `/api/admin/seed-pathways`).
   - Iterate through the ~100 `.lsr` files in [REACTCLOUD/data/mechs/submechanisms/](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/mechs/submechanisms/).
   - Parse each using the standard parser logic from `MechanismPathwaysService.parseLsr()` and store as JSON documents in Firestore under `users/{uid}/databases/MechanismPathway/records/{pathwayName}`.
   - Result: All legacy pathways are immediately available in Firestore without losing historical work.

### Phase 2: Unify Pathway Listing via Firestore
1. **Update Orchestrator Endpoint `GET /api/submechanisms`**:
   - Change `server.js` `/api/submechanisms` to query Firestore:
     ```javascript
     const snap = await firestore.collection(`users/${uid}/databases/MechanismPathway/records`).select('Name').get();
     const names = snap.docs.map(doc => doc.id).sort();
     ```
   - Fallback: If Firestore returns 0 records, fall back to directory listing so an empty database still works.
2. **Update Frontend Components**:
   - In [SubmechanismCreatorComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/submechanism-creator/submechanism-creator.component.ts), [SubmechanismPathSetComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/submechanism-path-set/submechanism-path-set.component.ts), and [CombineSubmechanismsComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/combine-submechanisms/combine-submechanisms.component.ts):
     - Replace `apiService.getSubmechanismPaths()` with `pathwayService.listPathways()`.
     - In `SubmechanismPathSetComponent`, replace hardcoded `INITIAL_PATHS` with dynamic Firestore query results, falling back to defaults only if the database is uninitialized.

### Phase 3: Consistent Transfer During Submechanism Execution
1. **Hydrate Execution Workspace from Firestore in `/api/run-submechanism`**:
   - When `/api/run-submechanism` receives `rootName`:
     ```javascript
     // 1. Check Firestore first (SSOT)
     const docSnap = await firestore.doc(`users/${uid}/databases/MechanismPathway/records/${rootName}`).get();
     let lsrContent = '';
     if (docSnap.exists) {
       const pathwayData = docSnap.data();
       lsrContent = generateLsrFromReadChainSet(pathwayData);
     } else {
       // 2. Fallback to legacy file system if not yet migrated
       lsrContent = findLegacyLsrOnDisk(rootName);
     }
     // 3. Write to job execution workspace
     fs.writeFileSync(path.join(workspaceDir, `${rootName}.lsr`), lsrContent);
     fs.writeFileSync(path.join(workspaceDir, 'read.lsr'), lsrContent);
     ```
2. **Set `TransformRxn` in chemdb Command Generation**:
   - Update `CallChain.inp` / chemdb command generation to explicitly set:
     ```
     DbaseOps Chain Parameters TransformRxn Input <rootName> Quit Quit
     ```
   - This ensures `GenerateChainMechanism` in `chemdb/genrxn.c` receives `transformName = rootName`, allowing `FetchReadChainSetFromFirestore(rootName, bind)` to fetch directly from Firestore if networked, or cleanly fallback to the hydrated `<rootName>.lsr` in the workspace.

### Phase 4: Standardize Test & Ingestion Pathways
1. **Ingestion via Read-Check-Store**:
   - [ReadCheckStoreComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/read-check-store/read-check-store.component.ts) remains the gateway for uploading external `.lsr` files. Once stored, it commits directly to Firestore.
2. **Pattern Testing via Temporary Pathway**:
   - In [TestReactionPatternComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/test-reaction-pattern/test-reaction-pattern.component.ts):
     - Replace `/api/save-lsr` by staging the test pathway into Firestore (e.g. as `TestPattern_<timestamp>` or by passing the inline pathway definition payload directly to `/api/run-submechanism`).

---

## 5. Modern Design Recommendations

1. **Adopt `BaseCatalogService` Pattern for Pathways**:
   - Align [MechanismPathwaysService](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/mechanism-pathways.service.ts) with `BaseCatalogService` (similar to [MoleculesService](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/catalog/molecules.service.ts) and [MechanismsService](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/catalog/mechanisms.service.ts)).
   - Benefit: Automatic session caching (`sessionStorage`), zero-network re-renders, and consistent pull-down behavior across the app.

2. **In-Line Pathway Inspection in Generators**:
   - In *Submechanism from Path* and *Submechanism Path Set*, when a user selects a pathway, display an expandable **One-Line Summary preview** (using the principles in [.agents/skills/OneLineSummary/SKILL.md](file:///Users/edwardblurock/git/WorkFlowProject/.agents/skills/OneLineSummary/SKILL.md)) showing:
     - Number of steps
     - Auxiliary molecules (e.g. `O2`, `HO2`)
     - Reaction pattern tags
   - This eliminates blind execution where the user has to guess what reactions the path contains.

3. **Stateless Workspace Hydration**:
   - Backend execution should never assume permanent files in `REACTROOT/data/mechs/submechanisms`.
   - Every job creates an isolated workspace directory (`/tmp/reactcloud/users/<uid>/<jobId>`), hydrates required pathway and molecule artifacts from Firestore, executes `chemdb`, captures outputs, and cleans up.

4. **Strict JSON Schema with Bidirectional Compatibility**:
   - Maintain the standard `ReadChainSet` schema in Firestore:
     ```json
     {
       "Name": "BasicLowTemp",
       "NumberOfSteps": 3,
       "ExtraMolecules": { "NumberOfMolecules": 1, "Molecules": [{ "ID": 1, "Name": "oxygen" }] },
       "Steps": [
         {
           "Name": "Step 1",
           "Reactions": { "NumberOfReactions": 1, "Reactions": [{ "ID": 1, "Name": "HAbstractionByOxygen" }] },
           "Molecules": { "NumberOfMolecules": 0, "Molecules": [] }
         }
       ]
     }
     ```
   - Keep `.lsr` serialization solely as a transport format for legacy C compatibility and user import/export.
Ran search mechanisms in REACTInterface
Analyzed mechanisms.service.ts:L1-22
Analyzed base-catalog.service.ts:L1-50
Analyzed base-catalog.service.ts:L51-100
Ran find runCatalogTaskWithRegistry in react-cloud-api.service.ts
Ran find mechanismsCatalog in command-templates.registry.ts
Ran search Mechanisms in chemdb C code
Ran search Mechanisms in server.js
Analyzed CombineMechanisms.inp:L1-50
Analyzed CallChain.inp:L1-50
Analyzed CallChain.inp:L51-80
Analyzed mechanism.c:L1520-1580
Ran find /api/db/ in server.js
Ran check Mechanisms records in Firestore
Ran check GCS subdirectories
Ran check mechanisms in GCS
Ran find mechanism components in REACTInterface
Analyzed task-list-view.component.ts:L190-260
Analyzed mechanism.c:L1589-1660
Analyzed combine-submechanisms.component.ts:L150-180

Here is an architectural analysis, recommendations, and an implementation plan for separating test mechanisms from production submechanisms and combined mechanisms, organizing them in Firestore and Cloud Storage, and presenting them in the interface grouped by target molecule.

---

### 1. Recommendations on Key Questions

#### Q1: Should 'test' mechanisms be visible in the Mechanism List Menu or only in the Logs?
> **Recommendation**: **Separate them by default; show tests in Logs & inline test runners, with an optional toggle in the main menu.**
> 
> * **Why**: Tests (from *Reaction Pattern Test* and *Pathway Creator Step Test*) are iterative scratch runs executed repeatedly during pattern debugging (often reusing names like `TestMechanism` or `TestRO2`). If they are mixed into the primary Mechanism List:
>   1. They clutter the catalog with temporary single-reaction mechanisms.
>   2. They pollute the *Combine Submechanisms* selection list, where users need genuine submechanisms to merge into a final mechanism.
> * **Where Tests Should Live**:
>   1. **Primary**: In **REACTCLOUD Logging Administration** under `category: 'rxnpattests'` or `category: 'mechpathtest'`.
>   2. **Inline**: In the test components themselves (`TestReactionPatternComponent` and `MechanismPathwayCreatorComponent`), which already have the embedded artifact viewer.
>   3. **Mechanism Catalog View**: The Mechanism List Menu should default to **Submechanisms (from Path)** and **Combined Mechanisms**. We can provide a filter toggle: `[x] Show scratch test runs` or a 3rd tab `[Test Runs]` for users who explicitly want to inspect them without navigating to Logs.

---

### 2. Firebase & Cloud Storage Architecture

```
Google Cloud Storage (GCS)
 users/{uid}/
   ├── mechanisms/
   │     ├── submechanisms/{molecule}/{mechName}/    <-- Canonical submechanisms from path
   │     │     ├── {mechName}.mech
   │     │     ├── {mechName}.sdf
   │     │     ├── {mechName}.thm
   │     │     ├── {mechName}.corrs
   │     │     ├── execution.log
   │     │     └── {mechName}_artifacts.zip
   │     └── combined/{mechName}/                    <-- Merged full mechanisms
   │           ├── {mechName}.mech
   │           └── ...
   └── tests/                                        <-- Isolated scratch tests
         ├── rxnpattests/{mechName}/
         └── mechpathtest/{mechName}/
```

#### Firestore Data Model
Create a dedicated mechanism registry collection: `users/{uid}/mechanisms/{mechName}`:

```typescript
interface StoredMechanismDocument {
  mechName: string;                     // e.g. "butane-OlefinDecompThroughAlphaRadicalV2"
  mechanismType: 'submechanism' | 'combined' | 'test';
  source: 'submechanism_from_path' | 'combine_submechanisms' | 'reaction_pattern_test' | 'pathway_step_test';
  targetMolecule: string;               // e.g. "butane", "propane", "3-methylheptane"
  pathwayName?: string;                 // e.g. "OlefinDecompThroughAlphaRadicalV2"
  supplement?: string;                  // e.g. auxiliary molecules
  submechanisms?: string[];             // If combined: list of component submechanisms
  storageDirectory: string;             // GCS directory path
  gcsPrefix: string;                    // gs://bucket/...
  files: MechanismStorageFile[];        // .mech, .sdf, .thm, .corrs, .zip, .log
  reactionCount?: number;               // Number of reactions
  moleculeCount?: number;               // Number of species
  createdAt: string;                    // ISO timestamp
  updatedAt: string;                    // ISO timestamp
  jobId: string;                        // Reference to execution job doc
}
```

---

### 3. Hierarchical UI Design for the Mechanism List Menu

In [`task-list-view.component`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/task-list-view.component.ts) (or dedicated Mechanism Catalog component):

```
┌────────────────────────────────────────────────────────────────────────┐
│  Mechanism Catalog                                                     │
│                                                                        │
│  [ Submechanisms from Path (12) ]   [ Combined Mechanisms (2) ]        │
│                                                                        │
│  Filter: [ Filter by molecule or mechanism name... ]    [x] Group by Molecule
│                                                                        │
│  ▼ Butane (4 Submechanisms)                                            │
│    ├── butane-BasicLowTemperatureV2.5.1   (48 rxns, 22 mols)  [View] [⬇]│
│    ├── butane-OlefinDecompThroughAlphaRadicalV2 (12 rxns, 8 mols) [View] [⬇]│
│    ├── butane-AldehydeDecompositionV5    (18 rxns, 11 mols)  [View] [⬇]│
│    └── butane-BasicLowTempSideRxnsRO2V4  (26 rxns, 14 mols)  [View] [⬇]│
│                                                                        │
│  ▶ Propane (2 Submechanisms)                                           │
│  ▶ 3-Methylheptane (1 Submechanism)                                    │
│  ▶ Isobutane (1 Submechanism)                                          │
└────────────────────────────────────────────────────────────────────────┘
```

---

### 4. Implementation Plan

```mermaid
flowchart TD
    subgraph Storage ["Phase 1: Storage & Orchestrator Partitioning"]
        GCS["GCS Taxonomy Separation<br/>(submechanisms vs combined vs tests)"]
        FStore["Firestore Mechanism Registry<br/>(users/{uid}/mechanisms/{mechName})"]
        API["Orchestrator APIs<br/>(/api/mechanisms/list, /api/mechanisms/details)"]
    end

    subgraph Service ["Phase 2: Frontend Data Services"]
        MechService["MechanismsService Update<br/>(fetch from /api/mechanisms/list with grouping)"]
        Grouping["Molecule Grouping Utility<br/>(group by targetMolecule & mechanismType)"]
    end

    subgraph UI ["Phase 3: Hierarchical UI"]
        Tabs["Source Tabs:<br/>[Submechanisms from Path] vs [Combined Mechanisms]"]
        Tree["Accordion Grouping:<br/>Target Molecule Groups (Butane, Propane...)"]
        Viewer["Mechanism Artifact Viewer<br/>(Integration for .mech, .sdf, .thm preview)"]
    end

    Storage --> Service --> UI
```

#### Phase 1: Orchestrator & Backend GCS/Firestore Updates ([`server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js))
1. **Target Category Routing in `uploadMechanismArtifacts`**:
   - `submechanisms`: Store in `users/${uid}/mechanisms/submechanisms/${molecule}/${mechName}`.
   - `combined`: Store in `users/${uid}/mechanisms/combined/${mechName}`.
   - `rxnpattests`: Store in `users/${uid}/tests/rxnpattests/${mechName}`.
   - `mechpathtest`: Store in `users/${uid}/tests/mechpathtest/${mechName}`.
2. **Register Mechanism Document in Firestore**:
   - Whenever `/api/run-submechanism` or `/api/run-combine-submechanisms` succeeds, write a `StoredMechanismDocument` to `users/${uid}/mechanisms/${mechName}`.
   - Parse quick stats (`reactionCount`, `moleculeCount`) from `.mech` / `.sdf` text.
3. **Dedicated Endpoints**:
   - `GET /api/mechanisms/list`: Returns registered mechanisms with filters (`?type=submechanism|combined|all`, `?targetMolecule=...`).
   - `DELETE /api/mechanisms`: Deletes a registered mechanism and its GCS directory.

#### Phase 2: Frontend Service Updates ([`mechanisms.service.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/catalog/mechanisms.service.ts))
1. Update `MechanismsService` to query `GET /api/mechanisms/list` instead of relying exclusively on stateless C binary printing (`DbaseOps Mechanisms List`).
2. Implement client-side grouping helper:
   ```typescript
   groupMechanismsByMolecule(mechs: StoredMechanismDocument[]): MoleculeMechanismGroup[]
   ```

#### Phase 3: UI Enhancement in `REACTInterface`
1. **Mechanism List Menu** ([`task-list-view.component`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/task-list-view.component.html)):
   - Add two top-level source pills/tabs: **Submechanisms (from Path)** and **Combined Mechanisms**.
   - Render mechanisms grouped by target molecule with collapsibles (`mat-accordion`).
   - Each mechanism displays a clean summary card with badge counts (Reactions, Molecules), creation date, and one-click actions:
     - **View Details / Reactions**: Opens preview tabs (`.mech`, `.sdf`, `.thm`).
     - **Download ZIP**: Direct download of the packaged bundle.
2. **Combine Submechanisms Selector Integration** ([`combine-submechanisms.component.html`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/combine-submechanisms/combine-submechanisms.component.html)):
   - Restrict the submechanisms picker to only genuine `submechanism_from_path` records (grouped by molecule), automatically filtering out scratch test runs.

---

### Questions & Decision Points

Before we begin code edits:

1. **Storage Path for Submechanisms**:
   Do you prefer:
   - **Option A**: `users/${uid}/mechanisms/submechanisms/${molecule}/${mechName}/` (molecule-nested folders in GCS)
   - **Option B**: `users/${uid}/mechanisms/submechanisms/${mechName}/` (flat under submechanisms, with molecule tracked in Firestore metadata)
   *(Option B keeps paths slightly shorter and avoids URL-encoding issues with complex radical names like `propan-2-methyl-1-peroxy-radical`).*

2. **Existing Mechanisms in GCS**:
   There are existing mechanisms currently sitting in `users/${uid}/mechanisms/` (e.g. `butane-BasicLowTemperatureV2.5.1`, `butane-OlefinDecompThroughAlphaRadicalV2`, `BasicLowTemperatureV2.5.1_M1`). Should we run a quick migration script to classify and register these into Firestore?

3. **Confirmation on Test Visibility**:
   Shall we keep test mechanisms strictly in **Logging Administration** and inline test runners, or would you like a toggle switch `[Show Tests]` in the main Mechanism Catalog?
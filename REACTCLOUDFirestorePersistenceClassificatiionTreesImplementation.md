# Implementation Plan: Firestore Persistence for Classification Trees (Replacing DBF Storage)

This plan details the technical steps to replace GNU Database Manager (`.dbf`) file storage of `ObjectIDTreeNode` classifications with Cloud Firestore persistent JSON documents, as outlined in [`PersistentObjectIDTreeNode.md`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/PersistentObjectIDTreeNode.md). 

The goal is to maintain the original C logic while converting tree traversal and class indexing to read/write structured JSON documents directly in Cloud Firestore via HTTP IPC calls to the Node.js Orchestrator.

---

## Approved Design Decisions & Architecture

> [!NOTE]
> **Confirmed Architecture Principles**
> 1. **Single Read/Write Document Key Lookup**:
>    - `ObjectIDInfo` provides the full array of level IDs (e.g. `[1, 3, 5]`).
>    - The composite document key `doc_{levelID_0}_{levelID_1}_..._{levelID_N}` (e.g., `doc_1_3_5`) allows finding an `ObjectIDClass` in Firestore with **a single read operation**.
>    - No individual traversal of nested subcollections is needed. If the document exists, Orchestrator returns it. If it does not exist, Orchestrator creates and writes the new `ObjectIDClass` in **a single write operation**.
> 2. **Environment-Based Context**:
>    - `userUID`: Fetched from `getenv("REACT_USER_UID")` (defaulting to `"user_default_local"`).
>    - `sessionId`: Fetched from `getenv("REACT_SESSION_ID")` (defaulting to `"default_session"`).
> 3. **Firestore Hierarchy**:
>    - Database classification path: `users/{uid}/classifications/database/{classificationName}/classes/doc_{objectIDs}`
>    - Local classification path: `users/{uid}/classifications/{sessionId}/{classificationName}/classes/doc_{objectIDs}`
> 4. **Key Addition Lifecycle in `AddObjectToIDClass`**:
>    - `FindOrCreateObjectIDClass` retrieves (or creates) the `ObjectIDClass` document for the category.
>    - `AddIDKeyToClass(key, class)` appends a new object key to `class->Keys` in memory.
>    - When a new key is added, the updated `ObjectIDClass` (with its newly added key) is written back to Firestore to persist the updated key set.

---

## Proposed Changes

---

### Component 1: Node.js Orchestrator Service

#### [MODIFY] [`server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js)
Add API endpoints for classification tree management in Cloud Firestore:
- `POST /api/db/findOrCreateObjectIDClass`:
  - **Parameters**: `{ uid, sessionId, source, classificationName, objectIDs, defaultClassData }`
  - **Path**: `users/${uid}/classifications/${source === 'DATABASE' ? 'database' : sessionId}/${classificationName}/classes/doc_${objectIDs.join('_')}`
  - **Logic**: 
    - Checks if the document exists in Firestore.
    - If found: returns `{ found: true, classData: doc.data() }`.
    - If missing: writes `defaultClassData` to Firestore and returns `{ found: false, created: true, classData: defaultClassData }`.
- `POST /api/db/storeObjectIDClass`:
  - **Parameters**: `{ uid, sessionId, source, classificationName, objectIDs, jsonStr }`
  - **Logic**: Saves/updates the updated `ObjectIDClass` JSON string to Firestore when new keys are added by `AddIDKeyToClass`.

---

### Component 2: REACT C Backend (`chemdb`)

#### [MODIFY] [`chemdb.h`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/standard/chemdb.h)
Add function prototypes for Firestore classification tree helper functions:
- `FetchOrCreateObjectIDClassFromFirestore(...)`
- `StoreObjectIDClassToFirestore(...)`

#### [MODIFY] [`objfind.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/objfind.c)
Refactor classification routines to use Firestore IPC:
1. **`FindClassification`**:
   - Sets `done->TreeOfObjects->Name` to the classification name (e.g. `DB-Index-MoleculeIDs` or `DB-Index-SubStructureIDs`).
2. **`FindObjectIDClass` / `FindObjectIDClassLoop`**:
   - Replaces local tree pointer recursion with `FetchOrCreateObjectIDClassFromFirestore(source, classificationName, info)` via `/api/db/findOrCreateObjectIDClass`.
   - Uses `ReadJSONObjectIDClassFromString` to populate `ObjectIDClass *class` in memory.
3. **`AddIDKeyToClass` / `AddObjectToIDClass`**:
   - After adding a new key to `class->Keys`, calls `StoreObjectIDClassToFirestore(...)` using `WriteJSONObjectIDClassToString` to persist the updated `ObjectIDClass` (with the new key) back to Cloud Firestore.
4. **Deprecate GDBM File Routines**:
   - Stub out legacy GDBM file routines (`ReadInClassification`, `WriteOutClassification`, `ReadInTreeOfObjects`, `WriteTreeOfObjects`).

---

## Verification Plan

### Automated Tests
1. Recompile backend C libraries and `chemdb` binary:
   ```bash
   cd /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD
   export REACTROOT=$PWD
   export CCROOT=$PWD
   make library chemdb
   ```
2. Verify Orchestrator server & input execution:
   ```bash
   cd /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator
   node server.js
   
   # Run molecule input test
   curl -X POST http://localhost:8085/api/run-input \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer reactcloud-bearer-token-default" \
     -d '{"inputFile":"PrintMoleculeList.inp","root":"ROOT"}'
   ```

### Manual Verification
1. Store molecules / substructures using `chemdb` commands.
2. Confirm `ObjectIDClass` documents are created and updated in Firestore under `users/user_default_local/classifications/database/DB-Index-MoleculeIDs/classes/doc_*`.

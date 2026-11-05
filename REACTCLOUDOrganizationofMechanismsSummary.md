```
Analyzed server.js:L2560-2640
Analyzed server.js:L2670-2750
Analyzed server.js:L2750-2820
Ran scan mechanism folders in GCS
Analyzed server.js:L2700-2725
Analyzed server.js:L2840-2910
Analyzed server.js:L3120-3170
Analyzed task-list-view.component.html:L365-410
Analyzed task-list-view.component.html:L30-120
Ran find MechanismStorageFile in react-cloud-api.service.ts
Ran inspect past mechanism jobs in Firestore
Analyzed server.js:L2700-2730
Analyzed server.js:L2820-2845
Edited server.js
Analyzed server.js:L2835-2870
Edited server.js
Analyzed server.js:L3015-3045
Analyzed server.js:L3290-3360
Analyzed server.js:L3360-3380
Analyzed server.js:L3430-3510
Analyzed server.js:L1550-1650
Ran find submechanism endpoints in server.js
Analyzed server.js:L3020-3200
Analyzed server.js:L3201-3430
Analyzed server.js:L3431-3510
Ran find uploadMechanismArtifacts and registerStoredMechanism
Analyzed server.js:L2709-2950
Edited server.js
Edited server.js
Ran verify server.js syntax
Created inspect_gcs_mechs.js
Ran inspect GCS mechanism folders · Exited with code 1
Ran inspect GCS mechanism folders · Exited with code 1
Ran find Firebase service account JSON
Ran check Firebase admin init in server.js
Analyzed server.js:L15-45
Writing inspect_gcs_mechs.js
Edited inspect_gcs_mechs.js
Ran inspect GCS mechanism folders
Created inspect_folder_files.js
Ran inspect mechanism files in GCS
Created migrate_and_clean_mechs.js
Ran run GCS cleanup and migration script
Checked task Run GCS cleanup and migration script
Ran search mechanisms in react-cloud-api.service.ts
Analyzed mechanisms.service.ts:L1-22
Ran find usages of MechanismsService
Analyzed catalog-service-registry.service.ts:L1-38
Checked task Run GCS cleanup and migration script
Analyzed task-list-view.component.ts:L1-120
Analyzed task-list-view.component.ts:L121-240
Analyzed task-list-view.component.ts:L241-320
Checked task Run GCS cleanup and migration script
Checked task Run GCS cleanup and migration script
Ran check stack status
Ran restart REACT development stack
Ran stop and start REACT stack
Ran test GET /api/mechanisms/list · Exited with code 7
Ran check orchestrator log
Ran check port 8085 · Exited with code 1
Ran check port 8085 · Exited with code 1
Ran view full orchestrator log
Ran check running node processes
Canceled run orchestrator server directly to test startup
Ran check orchestrator health endpoint
Ran test GET mechanisms list
Analyzed start_react_stack.sh:L1-100
Analyzed start_react_stack.sh:L140-180
Analyzed base-catalog.service.ts:L1-100
Analyzed task-list-view.component.html:L1-150
Analyzed task-list-view.component.html:L151-230
Analyzed task-list-view.component.html:L231-300
Analyzed task-list-view.component.html:L340-410
Ran find usages of MechanismArtifactViewerComponent
Analyzed mechanism-artifact-viewer.component.ts:L1-65
Analyzed combine-submechanisms.component.ts:L80-140
Analyzed combine-submechanisms.component.ts:L150-180
Analyzed react-cloud-api.service.ts:L40-75
Analyzed react-cloud-api.service.ts:L405-440
Edited react-cloud-api.service.ts
Edited react-cloud-api.service.ts
Edited mechanisms.service.ts
Ran check MatExpansionModule usage
Analyzed task-list-view.component.ts:L110-160
Edited combine-submechanisms.component.ts
Analyzed task-list-view.component.ts:L140-250
Analyzed task-list-view.component.ts:L320-391
Edited task-list-view.component.ts
Edited task-list-view.component.ts
Analyzed task-list-view.component.ts:L170-270
Edited task-list-view.component.ts
Edited task-list-view.component.ts
Analyzed task-list-view.component.html:L45-85
Analyzed task-list-view.component.html:L225-270
Edited task-list-view.component.html
Analyzed task-list-view.component.html:L265-320
Edited task-list-view.component.html
Analyzed task-list-view.component.html:L380-470
Analyzed task-list-view.component.html:L471-520
Edited task-list-view.component.html
Analyzed task-list-view.component.scss:L380-450
Analyzed task-list-view.component.scss:L950-987
Edited task-list-view.component.scss
Ran typecheck REACTInterface frontend · Exited with code 2
Analyzed react-cloud-api.service.ts:L1-25
Edited react-cloud-api.service.ts
Edited mechanisms.service.ts
Edited combine-submechanisms.component.ts
Edited task-list-view.component.ts
Edited task-list-view.component.ts
Ran re-run frontend typecheck
Listed 1 task
Killed task Run orchestrator server directly to test startup
Ran restart all REACT services cleanly
Ran check stack status
Ran check orchestrator log
Analyzed start_react_stack.sh:L180-235
Ran check frontend log
Ran check ketcher log
Ran check ketcher port 4002 · Exited with code 1
Analyzed package.json:L1-40
Ran check Ketcher standalone server
Ran check Orchestrator health on 8085 · Exited with code 7
Canceled start Orchestrator server daemon
Ran verify Orchestrator health on 8085
Ran verify Ketcher on 4002
Ran verify Frontend on 4200
Analyzed task-list-view.component.html:L330-345
Edited task-list-view.component.html
Ran check frontend hot reload status
Ran check frontend rebuild result
Ran check git status
```
The separation and hierarchical organization of mechanisms has been implemented at both the Firebase level (Google Cloud Storage & Firestore) and the REACTInterface frontend.

---

### Summary of Changes

#### 1. Firebase Storage Architecture (Option A) & Firestore Registry
* **GCS Path Separation**:
  * **Production Submechanisms**: `users/${uid}/mechanisms/submechanisms/${molecule}/${mechName}/`
  * **Combined Mechanisms**: `users/${uid}/mechanisms/combined/${mechName}/`
  * **Test Runs**: `users/${uid}/tests/rxnpattests/${mechName}/` and `users/${uid}/tests/mechpathtest/${mechName}/`
* **Firestore Mechanism Catalog**:
  * Genuine production runs register at `users/${uid}/mechanisms/${mechName}` with metadata: `targetMolecule`, `mechanismType` (`'submechanism' | 'combined'`), `source`, `reactionCount`, `moleculeCount`, `pathwayName`, and artifact file manifests.
  * Test runs (`rxnpattests`, `mechpathtest`) are strictly excluded from the mechanism catalog.
* **Backend API Endpoints in [server.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js)**:
  * `GET /api/mechanisms/list` — Supports filtering by `?type=` and `?targetMolecule=`.
  * `GET /api/mechanisms/details` — Returns detailed metadata for a mechanism.
  * `DELETE /api/mechanisms` — Deletes Firestore metadata and purges GCS artifacts.

#### 2. GCS Cleanup and Existing Mechanisms Migration
* Deleted scratch/test/failed folders from GCS:
  * `TestRO2`, `TestRO2Isomerization`
  * `BasicLowTemperatureV2.5.1_M1`, `_M2`, `_M3`, `_M4`
  * `3-methylheptane-BasicLowTemperatureV2.5.1`
* Migrated and registered all genuine submechanisms into the new Option A paths:
  * **butane**: `butane-AldehydeDecompositionV5`, `butane-BasicLowTemp`, `butane-BasicLowTemperatureSideRxnsQOOHV3.0`, `butane-BasicLowTemperatureSideRxnsQOOHV3.1`, `butane-BasicLowTemperatureSideRxnsRO2V4`, `butane-BasicLowTemperatureV2.5.1`, `butane-OlefinDecompThroughAlphaRadicalV2`
  * **isobutane**: `isobutane-BasicLowTemperatureV2.5.1`
  * **propane**: `propane-AldehydeDecompositionV5`, `propane-BasicLowTemperatureV2.5.1`

#### 3. Frontend Hierarchical Mechanism Catalog
* **Two-Level Selection in [task-list-view.component.html](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/task-list-view.component.html) & [task-list-view.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/task-list-view.component.ts)**:
  1. **Source Type Filter**: `Submechanisms (from Path)` vs. `Combined Mechanisms` vs. `All`.
  2. **Target Molecule Accordions**: Expandable panels for each target molecule (`butane`, `isobutane`, `propane`) with mechanism count badges and "Expand All / Collapse All" controls.
  3. **Mechanism Cards**: Displays pathway name, reaction count, molecule count, artifact count, and date with direct actions to **Download ZIP**, **Delete**, or **View Details**.
* **Detail Inspection View**:
  * Selecting any mechanism embeds [MechanismArtifactViewerComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/mechanism-artifact-viewer/mechanism-artifact-viewer.component.ts) with full tabs for `.mech` reactions, `.sdf` molecules with Ketcher 2D visualization, `.thm` thermodynamics, `.corrs` correspondences, and console logs.
* **Submechanism Combining Integration in [combine-submechanisms.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/combine-submechanisms/combine-submechanisms.component.ts)**:
  * `loadDatabaseMechanisms()` now queries `type=submechanism` directly, ensuring only valid production submechanisms are selectable for combination.

---

### Verification
* Frontend TypeScript check (`npx tsc --noEmit`) compiled with **zero errors**.
* Full stack running:
  * **Frontend**: http://localhost:4200
  * **Orchestrator Backend**: http://localhost:8085
  * **Ketcher Standalone**: http://localhost:4002

Ran check stack status
Ran verify health of all services

All REACT services are active, healthy, and verified:

* **Orchestrator Service (Port 8085, PID: 77775)**: `{"status":"UP","backend":"REACTCLOUD Orchestrator"}`
* **Ketcher Standalone (Port 4002, PID: 77879)**: `HTTP 200 OK`
* **REACTInterface Frontend (Port 4200, PID: 77861)**: `HTTP 200 OK`

The mechanism separation and hierarchical catalog are live at http://localhost:4200.
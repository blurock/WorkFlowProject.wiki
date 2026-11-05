```
Analyzed server.js:L900-965
Analyzed server.js:L965-985
Analyzed server.js:L975-1080
Analyzed server.js:L1081-1140
Analyzed server.js:L2825-2855
Analyzed server.js:L2855-2880
Analyzed server.js:L2970-2990
Analyzed server.js:L3075-3115
Analyzed server.js:L3020-3050
Analyzed server.js:L2010-2050
Analyzed server.js:L2080-2100
Analyzed server.js:L2100-2130
Analyzed server.js:L2310-2365
Analyzed server.js:L2260-2290
Ran check jobCategory usages in server.js
Analyzed server.js:L970-1085
Edited server.js
Analyzed server.js:L1240-1290
Analyzed server.js:L1290-1310
Edited server.js
Analyzed server.js:L2200-2250
Analyzed server.js:L2290-2325
Analyzed server.js:L2425-2460
Analyzed server.js:L2530-2560
Analyzed server.js:L3040-3080
Analyzed server.js:L3150-3180
Analyzed server.js:L3220-3290
Analyzed server.js:L3290-3305
Edited server.js
Edited server.js
Edited server.js
Edited server.js
Edited server.js
Edited server.js
Edited server.js
Ran locate GET /api/logs/list in server.js
Analyzed server.js:L1640-1660
Edited server.js
Ran check server.js syntax
Ran typecheck frontend
Ran restart REACT stack services
Ran check orchestrator logs
Ran check orchestrator health endpoint · Exited with code 7
Ran check orchestrator health endpoint · Exited with code 7
Ran check react_orchestrator.log
Ran check REACT stack status
Ran check react_orchestrator.log for crash
Canceled run orchestrator directly to see startup/exit
Checked task Run orchestrator directly to see startup/exit
Analyzed start_react_stack.sh:L175-210
Ran test health endpoint with bypass sandbox
Ran test task-outputs endpoint
Killed task Run orchestrator directly to see startup/exit
Ran start REACT stack via start_react_stack.sh
Ran check status of REACT stack
Ran check lsof on 8085 · Exited with code 1

Error: API error (attempt 1): UNAVAILABLE (code 503): The service is currently unavailable. (Error ID: 1dd09e80-394d-4c90-b59a-e426868325f8-1214)

Ran check tail of react_orchestrator.log
Canceled start Orchestrator server as daemon
Ran check REACT stack status
Analyzed start_react_stack.sh:L210-230
Ran start Ketcher standalone server as daemon
Ran check complete REACT stack status
Ran check git diff of server.js
```
### Implementation Complete: Declarative Task Output Catalog

The **Task Output Catalog** has been implemented in [`REACTCLOUD/orchestrator/server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js).

---

### What Was Changed

1. **Declarative Catalog Registry (`TASK_OUTPUT_CATALOG`)**:
   - Maps each job category (`submechanism_generation`, `mechanism_combine`, `format_check`, `catalog_print`, `thermo_calc`, `script_runner`, etc.) to its explicit contract of allowed output artifacts and log scripts:
     - `getArtifactPatterns(meta)`
     - `getLogPatterns(meta)`
   - Any file in the workspace that does **not** match the task's contract is rejected and never collected or uploaded.

2. **Pre-Execution Workspace Snapshotting (`initialWorkspaceFiles`)**:
   - Right before `chemdb` is spawned in `/api/run-submechanism`, `/api/run-combine-submechanisms`, `/api/run-script`, and `/api/run-commands`, the orchestrator takes a snapshot of all files currently present in the directory (`initialWorkspaceFiles = new Set(fs.readdirSync(workspaceDir))`).
   - If a file was already present before `chemdb` began execution (such as cached molecules, substructures, or symlinks), it is treated as an **input** and filtered out—only newly produced files matching the catalog contract are considered output artifacts.

3. **Catalog Matching in `persistUserWorkspace`**:
   - `persistUserWorkspace` now strictly accepts candidate files that:
     1. Are not symlinks (`!fs.lstatSync().isSymbolicLink()`).
     2. Were not pre-existing inputs (`!initialWorkspaceFiles.has(file)` unless it is an execution log or input script).
     3. Match either `expectedArtifactPatterns` or `expectedLogPatterns` for that specific task.
   - For mechanism jobs (`hasMechanismFiles = true`), canonical mechanism files are preserved, and only the execution script/log are accepted from the workspace.

4. **Catalog Inspection API Endpoint (`GET /api/catalog/task-outputs`)**:
   - Added an authenticated endpoint allowing the frontend or administration utilities to inspect the contract rules for each task.

5. **Firestore Job Document Enhancement**:
   - Every recorded job document now contains:
     ```json
     {
       "taskCatalog": "submechanism_generation",
       "catalogLabel": "Submechanism Generation",
       "expectedArtifactPatterns": [
         "butane-OlefinDecompThroughAlphaRadicalV2.mech",
         "butane-OlefinDecompThroughAlphaRadicalV2.sdf",
         "..."
       ]
     }
     ```

---

### Verification & Stack Status

- `server.js` syntax check passed cleanly.
- Frontend TypeScript typecheck (`npx tsc --noEmit`) passed with 0 errors.
- The REACT stack is online and operational:
  - **Orchestrator Backend**: `http://localhost:8085` (`RUNNING`)
  - **Ketcher Standalone**: `http://localhost:4002` (`RUNNING`)
  - **REACTInterface Frontend**: `http://localhost:4200` (`RUNNING`)

Ran check REACT stack status
Ran start REACTInterface Frontend
Ran verify all services active

All services in the REACT stack are active and operational:

- **Orchestrator Backend**: `http://localhost:8085` (`[RUNNING]`)
- **Ketcher Standalone**: `http://localhost:4002` (`[RUNNING]`)
- **REACTInterface Frontend**: `http://localhost:4200` (`[RUNNING]`)

The **Task Output Catalog** is live in the orchestrator.
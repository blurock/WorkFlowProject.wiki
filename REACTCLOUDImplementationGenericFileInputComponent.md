# Implementation Plan - Generic Browser File Input Component & "Read Molecule Properties from File" Task

This document outlines the architecture and implementation plan for a **generic, reusable Angular File Input Component** in `REACTInterface`. The component allows users to specify a `ROOTNAME`, select multiple local dataset files matching required extensions (e.g. `ROOTNAME-names.lst`, `ROOTNAME.mol`, `ROOTNAME.sdf`), preview file contents in the browser, **approve & write them directly into Cloud Storage under the user's data directory (`users/{uid}/data/<targetDir>/...`)**, and execute prerequisite tasks such as **Read Molecule Properties from File**.

---

## Architecture & Data Flow

```mermaid
sequenceDiagram
    autonumber
    actor User as User (Browser)
    participant UI as Generic File Input Component
    participant API as ReactCloudApiService
    participant Backend as Cloud Run Node.js Orchestrator
    participant Storage as Google Cloud Storage (GCS)
    participant CBin as chemdb C Engine

    User->>UI: Enter ROOTNAME (e.g. "C3HO")
    UI->>UI: Generate required file slots (C3HO-names.lst, C3HO.mol, C3HO.sdf)
    User->>UI: Select local files from Host OS
    User->>UI: (Optional) Click "Eye" icon to preview file contents
    User->>UI: Click "Approve & Save to Cloud Storage"
    UI->>API: uploadUserDataFiles(files, targetDirectory="mol/molsdf")
    API->>Backend: POST /api/upload-data-files
    Backend->>Storage: Save to gs://<bucket>/users/{uid}/data/mol/molsdf/
    Backend->>Backend: Cache in /tmp/reactcloud/users/{uid}/cache/data/mol/molsdf/
    Backend-->>API: Cloud Storage Write Confirmed
    API-->>UI: Files Persisted in User Cloud Storage
    User->>UI: Click "Execute Read Molecule Properties Task"
    UI->>API: runInputTask("ReadInMoleculeProperties.inp", ROOTNAME, { XXXXX: ROOTNAME })
    API->>Backend: POST /api/run-input
    Backend->>CBin: Spawn chemdb with ReadInMoleculeProperties.inp
    CBin->>CBin: OpenFileFromCurrent reads from user data directory
    CBin-->>Backend: Output stream & DB update
    Backend-->>API: Task Execution Response
    API-->>UI: Display Results & Molecule Properties Summary
```

---

## Component Configuration Contract

The generic component can be instantiated with any dataset task configuration:

```typescript
export interface GenericFileInputConfig {
  taskId: string;
  taskTitle: string;
  description: string;
  targetDirectory: string;          // e.g., 'mol/molsdf'
  rootNameLabel: string;            // e.g., 'Molecule Dataset Root Name (e.g. C3HO)'
  defaultRootName?: string;
  fileSlots: {
    extension: string;              // e.g., '-names.lst', '.mol', '.sdf'
    label: string;                  // e.g., 'Species List File (-names.lst)'
    required: boolean;
    description?: string;
  }[];
  inputTemplateFile: string;         // e.g., 'ReadInMoleculeProperties.inp'
  placeholderReplacements?: { [key: string]: string }; // e.g., { 'XXXXX': '$ROOTNAME' }
}
```

---

## Key Features & UI Workflow

1. **ROOTNAME Field**:
   - Dynamic text field where user inputs the root identifier (`ROOTNAME`).
   - Automatically updates expected file names in the selection slots (e.g. typing `C3HO` updates slots to `C3HO-names.lst`, `C3HO.mol`, `C3HO.sdf`).

2. **File Slot Selector & Drag-and-Drop Dropzones**:
   - Dedicated dropzone/picker button for each file extension.
   - Status indicators (Missing / Selected / Validated).

3. **File Contents Preview Modal ("Eye" Button)**:
   - Next to each selected file, an eye icon allows opening a modal/tab to inspect text/molecule content directly in the browser before submitting.

4. **Approval & Cloud Storage Data Directory Persistence**:
   - Upon user approval, the files are written directly into Cloud Storage under the user's data path (`gs://blurock-database.appspot.com/users/{uid}/data/mol/molsdf/...`).
   - Also cached in the user's session directory (`/tmp/reactcloud/users/{uid}/cache/data/mol/molsdf/...`).

5. **Prerequisite Task Execution**:
   - After Cloud Storage writing is confirmed, the execution step triggers `ReadInMoleculeProperties.inp` replacing `XXXXX` with `ROOTNAME`.
   - `OpenFileFromCurrent` accesses the newly saved files from the user's data directory.

---

## User Review Required

> [!IMPORTANT]
> **Cloud Storage Data Directory Path**:
> Files approved in this component are saved permanently to `gs://blurock-database.appspot.com/users/{uid}/data/mol/molsdf/<ROOTNAME>.<ext>` so they remain available for all future processing runs.

---

## Proposed Changes

### Component 1: Frontend Angular Generic File Input Component

#### [NEW] [`REACTInterface/src/app/components/generic-file-input/generic-file-input.component.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/generic-file-input/generic-file-input.component.ts)
- Angular standalone component / Material dialog:
  - Form controls for `ROOTNAME`.
  - Dynamic file slots based on `fileSlots` config.
  - Preview modal for inspecting file contents (using FileReader).
  - Multi-file upload dispatcher and `ReadInMoleculeProperties.inp` runner.

#### [NEW] [`REACTInterface/src/app/components/generic-file-input/generic-file-input.component.html`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/generic-file-input/generic-file-input.component.html)
- Rich UI with glassmorphism styling, file drag/drop dropzones, file preview drawer/dialog, status chips, and action buttons ("Approve & Save to Cloud Storage").

#### [NEW] [`REACTInterface/src/app/components/generic-file-input/generic-file-input.component.scss`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/generic-file-input/generic-file-input.component.scss)
- Styles for dropzone states, eye preview buttons, code viewer syntax styling.

#### [MODIFY] [`REACTInterface/src/app/services/react-cloud-api.service.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/react-cloud-api.service.ts)
- Add `uploadUserDataFiles(files, targetDir)` method calling `POST /api/upload-data-files`.
- Enhance `runInputTask` to accept string replacements map (`{ 'XXXXX': rootName }`).

#### [MODIFY] [`REACTInterface/src/app/services/task-category-registry.service.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/task-category-registry.service.ts)
- Register new task: `"Read Molecule Properties from File"` under Chemical Data Management category.

#### [MODIFY] [`REACTInterface/src/app/components/landing-page/landing-page.component.ts`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/landing-page/landing-page.component.ts)
- Connect click handler for `"Read Molecule Properties from File"` to launch the `GenericFileInputComponent` dialog.

---

### Component 2: Backend Orchestrator Endpoints

#### [MODIFY] [`REACTCLOUD/orchestrator/server.js`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/orchestrator/server.js)
- Add `POST /api/upload-data-files`:
  - Receives uploaded files array `{ relativePath, content }`.
  - Saves files directly to Google Cloud Storage at `gs://<bucket>/users/{uid}/data/{relativePath}` (e.g. `users/{uid}/data/mol/molsdf/C3HO.sdf`).
  - Writes files to `/tmp/reactcloud/users/{uid}/cache/data/{relativePath}`.

---

## Verification Plan

### Automated & Unit Tests
1. **Angular Build Check**:
   - Run `npm run build` in `REACTInterface` to ensure clean compilation without TypeScript errors.

### E2E / Manual Task Verification
1. **Generic File Input UI Test**:
   - Open `"Read Molecule Properties from File"` task in the browser.
   - Type `C3HO` into ROOTNAME field.
   - Verify slots update to `C3HO-names.lst`, `C3HO.mol`, `C3HO.sdf`.
2. **File Contents Preview Test**:
   - Select a local file (e.g. `C3HO.sdf`).
   - Click the "Eye" preview icon and verify content renders in preview dialog.
3. **Cloud Storage Write Test**:
   - Click "Approve & Save to Cloud Storage".
   - Verify files are saved to `gs://blurock-database.appspot.com/users/{uid}/data/mol/molsdf/`.
4. **Task Execution Test**:
   - Click "Execute Read Molecule Properties Task".
   - Verify `chemdb` executes `ReadInMoleculeProperties.inp` with `C3HO` and returns output.

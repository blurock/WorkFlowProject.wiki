```
Viewed ExecuteReactionPattern.md:1-58
Viewed Decomposition.lsr:1-16
Listed directory submechanisms
Viewed HAbstractionBySimpleRadical1.lsr:1-27
Viewed runchain.sh:1-100
Viewed runchain.sh:101-117
Viewed CallChain.inp:1-73
Searched for "runSubmechanismFromPath"
Viewed react-cloud-api.service.ts:245-285
Searched for "run-submechanism"
Viewed http-server.c:2230-2290
Viewed http-server.c:1740-1820
Viewed http-server.c:1700-1740
Viewed http-server.c:1670-1700
Searched for "lsr"
Viewed SKILL.md:1-100
Viewed graphical-molecule-input.component.ts:1-120
Viewed graphical-molecule-input.component.ts:200-280
Viewed graphical-molecule-input.component.ts:330-380
Viewed submechanism-creator.component.ts:1-100
Viewed submechanism-creator.component.ts:101-230
Viewed submechanism-creator.component.ts:255-308
Viewed butane-HAbstractionBySimpleRadical1.mech:1-45
Viewed butane-HAbstractionBySimpleRadical1.sdf:1-60
Viewed mech-reactions-card.component.ts:1-100
Viewed mech-reactions-card.component.ts:100-180
Viewed submechanism-creator.component.html:1-120
Viewed submechanism-creator.component.html:121-292
Viewed app.component.html:1-2
Viewed app.routes.ts:1-14
Viewed task-dashboard.component.ts:1-78
Viewed task-dashboard.component.html:1-100
Viewed task-dashboard.component.html:101-140
Viewed task-category-registry.service.ts:1-100
Viewed task-category-registry.service.ts:101-140
```

Here is the comprehensive implementation plan for the **Test Reaction Pattern** panel based on [ExecuteReactionPattern.md](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/ExecuteReactionPattern.md), existing components like [`SubmechanismCreatorComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/submechanism-creator/submechanism-creator.component.ts), and the newly created [`RxnPatternTreeService`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/rxn-pattern-tree.service.ts).

---

# Architecture & Shared Component Design

```mermaid
graph TD
    subgraph Shared Services & Components
        RPTS[RxnPatternTreeService] --> RPSD[RxnPatternSelectionDialogComponent]
        ECS[ExistenceCheckService] --> TMS[TargetMoleculeService]
        KVC[KetcherViewerComponent] --> TMS
        MRC[MechReactionsCardComponent] --> MRV[MechanismResultsViewerComponent]
        MSC[MechStructuresCardComponent] --> MRV
        LSRS[ReactionPatternLsrService]
        SMES[SubmechanismExecutionService]
    end

    subgraph Existing Panels
        SCC[SubmechanismCreatorComponent] --> SMES
        SCC --> MRV
    end

    subgraph New Panel
        TRPC[TestReactionPatternComponent] --> RPSD
        TRPC --> TMS
        TRPC --> LSRS
        TRPC --> SMES
        TRPC --> MRV
    end
```

---

# Detailed Implementation Plan

## Phase 1: Shared Services & Abstraction Layer

1. **[`ReactionPatternLsrService`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/reaction-pattern-lsr.service.ts) (New Service)**:
   * **Purpose**: Generates valid `.lsr` pathway definition content according to the REACT specification ([`Decomposition.lsr`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/mechs/submechanisms/Decomposition.lsr)):
     ```text
     ReactionPatternTest: <TargetMolecule>
     <auxiliary-molecules separated by commas, or NONE>
     %%% -----------------------------------------------------
     <reaction-pattern-1>,\
     <reaction-pattern-2>,\
     ...
     <reaction-pattern-N>
     : <auxiliary-molecules>
     ```
   * Provides methods to serialize the `.lsr` file, format line continuations with `,\\`, and append the auxiliary molecule line.

2. **Backend `.lsr` Support in [`http-server.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/src/http-server.c)**:
   * Extend `/api/run-submechanism` to accept an optional `lsrContent` string field in the JSON payload.
   * If `lsrContent` is present, it directly writes it to `$REACTROOT/data/mechs/submechanisms/<rootName>.lsr` before running `CallChain.inp`.
   * **Benefit**: Atomic, eliminates race conditions, and requires no temporary file upload choreography.

3. **[`SubmechanismExecutionService`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/submechanism-execution.service.ts) (New Shared Service)**:
   * Encapsulates the execution logic shared between [`SubmechanismCreatorComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/submechanism-creator/submechanism-creator.component.ts), [`SubmechanismPathSetComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/submechanism-path-set/submechanism-path-set.component.ts), and the new panel:
     * Dispatches `/api/run-submechanism` via [`ReactCloudApiService`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/react-cloud-api.service.ts).
     * Automatically fetches the resulting generated `.mech` and `.sdf` files.
     * Parses the output into structured sections ([`MoleculeSection`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/models/task-list.models.ts#L46-L58)) using [`TaskOutputParserService`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/task-output-parser.service.ts) and [`ChemStructureParserService`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/chem-structure-parser.service.ts).

4. **[`TargetMoleculeService`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/target-molecule.service.ts) (New Service)**:
   * Handles the target molecule lifecycle:
     * Exports the drawn molfile from Ketcher.
     * Translates to canonical REACT SDF via [`ChemStructureParserService.translateKetcherToSdf`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/chem-structure-parser.service.ts).
     * Runs existence check using [`ExistenceCheckService`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/existence-check.service.ts).
     * If molecule exists in the database $\rightarrow$ returns the matched database name.
     * If molecule does NOT exist $\rightarrow$ stores it in the database under the name `'Temporary'` (or user-chosen name) via [`CommandTemplatesRegistry.storeMoleculesInDatabase`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/templates/command-templates.registry.ts), and returns `'Temporary'`.

---

## Phase 2: Shared UI Components

1. **[`RxnPatternSelectionDialogComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/rxn-pattern-selection-dialog/rxn-pattern-selection-dialog.component.ts)** (Modal Pop-Up):
   * Reusable Angular Material modal dialog (`MatDialog`).
   * Fetches reaction patterns via [`RxnPatternTreeService`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/rxn-pattern-tree.service.ts) to display the 3-level tree:
     * **Level 1**: Prefix Category Group (with parent checkbox).
     * **Level 2**: Generalized Class Node (with class checkbox).
     * **Level 3**: Specific Reaction Pattern (with pattern checkbox).
   * **Checkbox Cascading Behavior**:
     * Checking a class checks all patterns in that class.
     * Checking a category checks all classes and patterns in that category.
     * Unchecking an individual item sets the parent class/category to indeterminate state.
   * Search field for instant filtering of categories, classes, or patterns.
   * Toolbar actions: **Select All**, **Clear All**, **Expand All**, **Collapse All**.
   * Returns `selectedPatternNames: string[]` to the caller upon confirmation.

2. **[`AuxiliaryMoleculesSelectorComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/auxiliary-molecules-selector/auxiliary-molecules-selector.component.ts)**:
   * Scrollable list of small/auxiliary database molecules retrieved via [`MoleculesService.getCatalogList()`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/catalog/molecules.service.ts).
   * Checkbox next to each molecule with real-time selection badge.
   * Search input to filter molecules quickly (e.g. `radical`, `oxygen`, `hydroxyl`).
   * One-click preset chips for standard radicals: `hydroxyl-radical`, `oxygen-radical`, `oxygen`, `hydrogen-radical`, `peroxyl-radical`, `water`.

3. **Enhance [`MechReactionsCardComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/cards/mech-reactions-card.component.ts)**:
   * Ensure `REACTIONCLASS` boxes start collapsed and open with an eye icon (`visibility` / `visibility_off`), as requested in [ExecuteReactionPattern.md](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/ExecuteReactionPattern.md#L51).
   * Ensure `CLASSCOEFFICIENTS` and `CLASSEQUIVALENT` tables are cleanly formatted.

---

## Phase 3: The New Panel — `TestReactionPatternComponent`

Create [`TestReactionPatternComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/test-reaction-pattern/test-reaction-pattern.component.ts):

* **Tab 1: Inputs & Configuration**:
  * **Section A — Reaction Pattern Selection**:
    * Button: *Select Reaction Patterns...* (opens [`RxnPatternSelectionDialogComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/rxn-pattern-selection-dialog/rxn-pattern-selection-dialog.component.ts)).
    * Selected patterns chip summary and badge showing count of selected patterns and classes.
  * **Section B — Main Target Molecule (Ketcher Window)**:
    * Embedded [`KetcherViewerComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/ketcher-viewer/ketcher-viewer.component.ts) for drawing the reactant molecule.
    * Status indicator showing database existence:
      * If existing: "Found in DB: `[moleculeName]`"
      * If new: "Will be registered as `Temporary`"
  * **Section C — Auxiliary Molecules**:
    * Embedded checklist selector with search and chips.
  * **Section D — Execution Control Bar**:
    * Displays parameters: `ROOTNAME: 'ReactionPatternTest'`, `MOLECULE: [target,aux1,aux2]`, `MECHNAME: 'TestMechanism'`.
    * Button: **Test Reaction Pattern** (with spinner and progress bar).
* **Tab 2: Output Tables & Mechanism Details**:
  * **Table 1: CLASSCOEFFICIENTS**: Forward & Reverse Arrhenius parameters ($A, n, E_a$).
  * **Table 2: CLASSEQUIVALENT**: Equivalent pattern mappings.
  * **Table 3: REACTIONCLASS Boxes**: Individual card per class with eye icon toggle, showing multiplicity and reaction equations.
  * **Section 4: Generated Structures**: 2D structure viewer for all generated molecules from the `.sdf` file.
* **Tab 3: Raw Execution Log**:
  * Full stdout/stderr from `chemdb` / `runchain.sh`.

---

## Phase 4: Dashboard Integration & Registration

1. Update [`TaskCategoryRegistry`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/task-category-registry.service.ts):
   * Add task `{ id: 'test-reaction-pattern', title: 'Test Reaction Pattern', type: 'test-reaction-pattern', icon: 'biotech' }` under the **Create & Generate** category.
2. Update [`TaskDashboardComponent`](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-dashboard/task-dashboard.component.ts):
   * Import `TestReactionPatternComponent` and bind in template when `selectedTask.type === 'test-reaction-pattern'`.

---

# Key Decisions & Clarifications

Please review the following design decisions and let me know your preferences:

1. **Backend `.lsr` File Generation**:
   Should we extend `/api/run-submechanism` in [`http-server.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/src/http-server.c) to accept `lsrContent` directly in the POST body and write it automatically, or would you prefer a separate endpoint (e.g. `/api/save-lsr`)?
2. **Mechanism Name**:
   Should `MECHNAME` be fixed as `'TestMechanism'`, or default to `'TestMechanism'` with an option for the user to edit it (e.g., `[Molecule]-ReactionPatternTest`)?
3. **Target Molecule Naming**:
   When a drawn molecule is not found in the database, it will be automatically registered as `'Temporary'`. Would you like an input field allowing the user to optionally give it a specific name before saving (falling back to `'Temporary'` if left empty)?
4. **Popup Selection Dialog**:
   Does having the reaction patterns selected via a modal popup dialog (with the full 3-level tree, search bar, and cascading checkboxes) meet your requirements?
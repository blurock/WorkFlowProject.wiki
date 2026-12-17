# Implementation Plan: REACT Workflows Sidebar Rework & Tooltips

This plan reorganizes the left-hand **REACT Workflows** sidebar in `REACTInterface` to match the 5-category workflow structure published at `https://esblurock.info/another/navigate-the-react-workflows-sidebar/`, removes redundant/obsolete placeholder tasks, and adds concise hover tooltips summarizing the explanations on that page.

---

## 1. Tasks & Categories to Remove

| Removed Item | Previous Location | Reason |
|---|---|---|
| **Mechanism Generator** (`generate-mechanism`) | Create & Generate | Superseded by pathway-driven submechanism & combination tools |
| **Read Molecule Properties from File** (`read-mol-properties`) | Create & Generate | Handled via *Read, Check and Store* |
| **Read SDF Molecules** (`read-sdf-molecules`) | Create & Generate | Handled via *Read, Check and Store* |
| Duplicate **Read, Check & Store Database Input** | Create & Generate | Consolidated to appear once under **Database Management** |
| **Simulation & Kinetics** category (`FUTURE`: *Ignition Delay Simulator*, *Laminar Flame Speed*) | Bottom of sidebar | Removed for now; will later be introduced under **Analysis Suite** |

> [!NOTE]
> Underlying components (e.g., `GenericFileInputComponent`) will not be deleted right away unless you want them purged—removing their sidebar entries keeps the UI clean with zero risk to existing routes or templates.

---

## 2. New 5-Category Sidebar Organization & Summarized Tooltips

All existing task `id` values are preserved so internal navigation shortcuts (`selectTaskById('create-molecule')`, `selectTaskById('analysis-workspace')`, `selectTaskById('analysis-transfer')`) continue working seamlessly.

### Category 1: **Database Examine** (`EXAMINE` · `manage_search`)
- **Category Tooltip:** *"Examine fundamental REACT database objects in read-only mode: molecules, substructures, Benson rules, reaction patterns, pathways, path sets, and mechanisms."*

| # | Sidebar Title | Task ID (preserved) | Summarized Hover Tooltip |
|---|---|---|---|
| 1 | **Molecules** | `molecules` | Inspect standard molecules in the database, typically forming the base mechanism hierarchy. |
| 2 | **Substructures** | `substructures` | Inspect chemical substructures matched against species during reaction-pattern recognition. |
| 3 | **Benson Groups** | `benson-groups` | View Benson group additivity rules used by REACT to estimate thermodynamic properties. |
| 4 | **Reaction Patterns** | `rxn-patterns` | Inspect reaction patterns defining reactant substructure matching and structural transformations within a reaction class. |
| 5 | **Mechanism Pathways** | `examine-mechanism-path` | Examine stored sequential sets of reaction classes applied to a seed molecule to generate submechanisms (read-only). |
| 6 | **Mechanism Pathway Sets** | `examine-mechanism-path-sets` | Examine standard sets of pathways grouped together to build consistent seed-molecule submechanisms (read-only). |
| 7 | **Mechanisms** | `mechanisms` | Browse generated mechanisms stored in the database, including individual, intermediate combined, and final mechanisms. |

---

### Category 2: **Database Management** (`MANAGE` · `dns`)
- **Category Tooltip:** *"Create and manage REACT database objects from standard input files or interactive visual editors."*

| # | Sidebar Title | Task ID (preserved) | Summarized Hover Tooltip |
|---|---|---|---|
| 1 | **Read, Check and Store** | `read-check-store-db` | Upload standard input files to validate format, check for existing entries, and store new database objects. |
| 2 | **Molecule Creator and Editor** | `create-molecule` | Draw molecules or species in Ketcher and define names, alternate names, and thermodynamic properties. |
| 3 | **Reaction Pattern Generator** | `build-rxn-pattern` | Define a reaction class using generic atoms (e.g., R), generate required substructures and rate rules, and verify atom correspondences. |

*(See Question 1 below regarding **Administration Panel**.)*

---

### Category 3: **Database Testing** (`TEST` · `biotech`)
- **Category Tooltip:** *"Test individual database structures, reaction patterns, and pathways against seed molecules to verify expected behavior."*

| # | Sidebar Title | Task ID (preserved) | Summarized Hover Tooltip |
|---|---|---|---|
| 1 | **Search Structure** | `search-structure-db` | Draw a molecule or substructure in Ketcher to check whether it already exists in the database before creating it. |
| 2 | **Test Reaction Pattern** | `test-reaction-pattern` | Apply one or more reaction patterns to a seed molecule to verify that the expected reactions are generated. |
| 3 | **Mechanism Pathway Creator** | `mechanism-pathway-creator` | Create, modify, and test a mechanism pathway step-by-step against a seed molecule. |

---

### Category 4: **Mechanism Creation** (`CREATE` · `auto_awesome`)
- **Category Tooltip:** *"Generate submechanisms from pathways or standard path sets and combine them into unified mechanisms."*

| # | Sidebar Title | Task ID (preserved) | Summarized Hover Tooltip |
|---|---|---|---|
| 1 | **Submechanism From a Path** | `submechanism-from-path` | Apply a single mechanism pathway to a seed molecule to generate and verify a full submechanism. |
| 2 | **Manage Path Sets** | `manage-path-sets` | Create and maintain standard sets of pathways (e.g., low- and high-temperature) used consistently across seed molecules. |
| 3 | **Submechanism from Path Set** | `submechanism-path-set` | Apply an entire standard path set to a seed molecule to generate its full suite of submechanisms. |
| 4 | **Combine Submechanisms** | `combine-submechanisms` | Merge selected submechanisms into a single consistent seed mechanism or final combined mechanism. |

---

### Category 5: **Analysis Suite** (`ANALYSIS` · `analytics`)
- **Category Tooltip:** *"Analyze generated mechanisms inside sequential versioned workspaces (.save) rather than the persistent REACT database."*

| # | Sidebar Title | Task ID (preserved) | Summarized Hover Tooltip |
|---|---|---|---|
| 1 | **Workspace Pipeline Initialization** | `analysis-setup` | Initialize the base AnalysisSuite workspace (typically run once) with the data structures needed for mechanism analysis. |
| 2 | **Transfer to Analysis Suite** | `analysis-transfer` | Load a generated mechanism or REACT database objects into a new versioned workspace in a project pipeline. |
| 3 | **Import Native AnalysisSuite Files** *(see Q2)* | `analysis-native-import` | Load native `.sdf`, `InstanceSet .inp` (e.g., C1CO, barbieri), `.rxn`, `.mech`, and `.prg` files directly into a workspace. |
| 4 | **Find Mechanism Paths** | `analysis-mechanism-paths` | Trace forward reaction paths from a seed molecule to unreacted end products to check mechanism completeness before combining. |
| 5 | **AnalysisSuite Workspace & Projects** | `analysis-workspace` | Inspect versioned workspaces and projects, and execute custom AnalysisSuite `.prg` commands. |

---

## 3. Code & Tooltip Implementation Details

1. **[task-category.models.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/models/task-category.models.ts)**:
   - Add optional `tooltip?: string` on both `TaskCategory` and `CatalogTask` (keeping `description` intact for any views/cards that display it).
   - Add optional `adminOnly?: boolean` on `CatalogTask` if you want admin-only tasks filtered cleanly in the sidebar.
2. **[task-category-registry.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/task-category-registry.service.ts)**:
   - Replace `CATEGORIES` with the 5 categories, exact titles, ordering, and concise `tooltip` texts listed above.
   - Remove `generate-mechanism`, `read-mol-properties`, `read-sdf-molecules`, the duplicate `read-check-store-db`, and the `simulation` category.
3. **[task-dashboard.component.html](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-dashboard/task-dashboard.component.html)** & **[task-dashboard.component.scss](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-dashboard/task-dashboard.component.scss)**:
   - Attach `[matTooltip]="category.tooltip || category.description"` with `matTooltipPosition="right"`, `matTooltipShowDelay="350"`, and `matTooltipClass="sidebar-workflow-tooltip"` to each `<mat-expansion-panel-header>`.
   - Attach `[matTooltip]="task.tooltip || task.description"` with `matTooltipPosition="right"`, `matTooltipShowDelay="250"`, and `matTooltipClass="sidebar-workflow-tooltip"` to each `<a mat-list-item>`.
   - Style `.sidebar-workflow-tooltip` in [styles.scss](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/styles.scss) (`max-width: 300px`, clean readable font size & line height) so right-positioned tooltips wrap neatly over the main workspace without overlapping adjacent sidebar items.
   - Clean up the unused `interactive-creator` fallback if needed, while preserving all active task dispatchers.
4. **Verification**:
   - Run `cd REACTInterface && ./node_modules/.bin/ngc --noEmit -p tsconfig.app.json` (0 errors).

---

## 4. Three Quick Decisions Before Implementing

1. **Administration Panel (`admin-panel`)**: Admins already have the **Admin Panel** button in the top navigation bar. Should `Administration Panel` be **removed from the sidebar** (matching your WordPress guide) or **kept inside Database Management for admins only**?
2. **Import Native AnalysisSuite Files (`analysis-native-import`)**: Should we **keep it under Analysis Suite** (right after *Transfer to Analysis Suite*) so native `.sdf`/`.inp`/`.rxn` imports remain accessible?
3. **Default Accordion State**: With 5 categories (22 tasks total), would you like **all 5 categories expanded by default**, or **only `Database Examine` expanded initially** (or `Database Examine` + `Mechanism Creation`) so the sidebar fits on screen without scrolling?

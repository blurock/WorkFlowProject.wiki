# Reaction Pattern Generator Implementation Plan

This plan outlines the architecture, data models, UI components, and step-by-step implementation details for building the **Reaction Pattern Generator** (`GeneralRxnPatGenerator`) in `REACTInterface`.

---

## 1. Architectural Overview & Component Structure

The Reaction Pattern Generator will be implemented as a specialized Angular Material dialog/modal component (`GeneralRxnPatGeneratorComponent`), composed of a split two-column layout:
- **Left Column**: Ketcher Drawing Panel for interactive reaction template creation.
- **Right Column**: Reaction Class Configuration & Generation Translator with 7 functional sub-panels.

```
+---------------------------------------------------------------------------------------------------+
| Reaction Pattern Generator Dialog Header                                                          |
+---------------------------------------------------+-----------------------------------------------+
| Left Panel: Ketcher 2D Editor                     | Right Panel: Reaction Class Translator        |
|                                                   |                                               |
|  +---------------------------------------------+  |  [1. Button Control Header Toolbar]           |
|  |                                             |  |  (Validate) (Assign) (Generate) (Check) (Store)|
|  |  Ketcher Iframe Drawing Canvas               |  +-----------------------------------------------+
|  |  - Atoms with atom numbers                  |  |  [2. Class Name Panel]                        |
|  |  - R1, R2, R3 generic atoms                 |  |  Root Name: [ AlkOHOODecomposition          ] |
|  |  - Specific C, H, O atoms                   |  |  Generated Class: AlkOHOODecomposition-(XXX)  |
|  |  - Reaction arrow                           |  +-----------------------------------------------+
|  |                                             |  |  [3. Reaction Constants (Forward & Reverse)]  |
|  +---------------------------------------------+  |  Aconstant | Energy | TempExp | Symmetry | Ref  |
|  | Toolbar: Auto-Layout | Reload | Clear        |  +-----------------------------------------------+
|                                                   |  [4. Correspondence & Bond Changes Tables]    |
|                                                   |  Reactant Atom -> Product Atom Dropdowns      |
|                                                   |  Bond Breaking / Formation Rows               |
|                                                   |  +-----------------------------------------------+
|                                                   |  [5. Table of R Groupings]                     |
|                                                   |  R1,R2,R3 -> Assignments [ R, H ]             |
|                                                   |  +-----------------------------------------------+
|                                                   |  [6. Substructure Panel]                      |
|                                                   |  Substructure List + Eye Icon Molfile Previews |
|                                                   |  +-----------------------------------------------+
|                                                   |  [7. Reaction Pattern List Panel]             |
|                                                   |  Generated Patterns List + Rate Overrides    |
+---------------------------------------------------+-----------------------------------------------+
```

---

## 2. Detailed Panel Implementation Specifications

### Panel 1: Ketcher Drawing Panel (Left Panel)
- **Component**: `app-ketcher-viewer` / extended `app-ketcher-editor` iframe wrapper.
- **Functionality**:
  - Embedded Ketcher iframe loaded with full drawing capabilities (atoms, bonds, generic labels `R1`, `R2`, `R3`, atom numbers, reaction arrows).
  - Bidirectional communication via `window.postMessage`:
    - Dispatch `GET_STRUCTURE` to retrieve MDL `$RXN` / MOL block.
    - Receive `SET_STRUCTURE` / `LAYOUT_STRUCTURE` commands.
- **Validation Rules (Left Panel)**:
  1. All atoms must have assigned atom numbers.
  2. Valence rules must be satisfied.
  3. Generic atoms must follow `R1`, `R2`, `R3` naming convention.
  4. Specific atoms must be valid periodic table symbols (`C`, `H`, `O`, etc.).
  5. A valid reaction arrow separating reactant molecules from product molecules must be present.

---

### Panel 2: Button Panel (Control Header)
Located at the top of the right panel, providing a sequential 5-step workflow:

| Button | Handler Routine | Enabled Condition | Action Details |
|---|---|---|---|
| **Validate Template** | `ValidateRxnPatternDialogTemplate()` | Ketcher structure drawn | Retrieves `$RXN` from Ketcher. Validates atom numbers, atom conservation (reactants count == product count per element/R-type), and reaction arrow. |
| **Assign Atoms** | `FillInCorrespondences()` | Step 1 validated | Extracts atoms/bonds. Auto-populates Correspondence Table, Bond Changes Table, and Table of R Groupings. |
| **Generate Class** | `GenerateRxnClassFromTemplate()` | Step 2 assigned | Calls `DefineSubstructuresFromTemplate()`. Evaluates R-group permutations. Builds substructure list and full reaction pattern list with default rate constants. |
| **Check Database** | `CheckRxnClass()` | Step 3 generated | Sends generated reaction class payload to backend database check routine (checks existence in Cloud Firestore / C++ backend). |
| **Store Class** | `StoreRxnClassFromTemplate()` | Step 4 checked & valid | Saves reaction class, substructures, and reaction pattern list to database. |

---

### Panel 3: Class Name Panel
- **Form Controls**:
  - `Root Name` (`Root`): Text input field (e.g. `AlkOHOODecomposition` or `OOQOOH-Isomerization-Ring`).
- **Dynamic Preview**:
  - `Generated Class Pattern`: Auto-computed read-only display.
  - Formula: `${Root}-${Groups.map(g => '(X'.repeat(g.count) + ')').join('')}`.
  - Example: `AlkOHOODecomposition-(XXX)(XX)(XX)`.
  - Preview displays total pattern permutation count (e.g. "Generates 24 reaction patterns").

---

### Panel 4: Default Reaction Rate Constants Panel
Binds to the `ReactionData` / `ArrheniusFormValue` C++ catalog structure:

- **Forward Rate Constant (`ForwardRxn`)**:
  - `Aconstant` (FLOAT): Pre-exponential factor $A$.
  - `Energy` (FLOAT): Activation energy $E_a$.
  - `TempExp` (FLOAT): Temperature exponent $n$.
  - `SymmetryFactor` (FLOAT/INT): Reaction symmetry multiplier.
  - `ForwardReference` (STRING): Reference description / comment.
- **Reverse Rate Constant (`ReverseRxn`)**:
  - `Aconstant`, `Energy`, `TempExp`, `SymmetryFactor`, `ReverseReference`.

*Note*: These values serve as the default parameters for all generated reaction patterns. Individual patterns can override them in Panel 8.

---

### Panel 5: Correspondence Table & Bond Changes Panel

#### Sub-Panel 5A: Atom Correspondences Table
- **UI Element**: `mat-table` mapping reactant atoms to product atoms.
- **Columns**:
  1. `Reactant Atom #`: Number assigned in Ketcher.
  2. `Atom Type`: Element symbol or generic R-label (`C`, `O`, `H`, `R1`, `R2`, etc.).
  3. `Product Atom Dropdown`: `mat-select` listing candidate product atoms with matching atom type.
- **Data Binding**: Maps to `RxnAtomCorrespondence` (`rxnatomcorr` struct: `ReactantPosition`, `ProductPosition`, `ReactantAtom`, `ProductAtom`).

#### Sub-Panel 5B: Bond Changes Table
- **UI Element**: Table specifying broken and formed bonds.
- **Columns**:
  1. `Molecule Number (Z)`: Index of molecule in substructure sequence (reactants first, products last).
  2. `Atom X #`: Ketcher atom number X.
  3. `Atom Y #`: Ketcher atom number Y.
  4. `Change Type`: Dropdown selection (Type `4` = Reactant bond breaking; Type `104` = Product bond forming).
- **Validation Constraint**: Binds to `RxnCorrespondenceSet`. System verifies `RxnUnMatchedSet` contains 0 unmatched atoms; otherwise displays an error badge.

---

### Panel 6: Table of R Groupings Panel
- **Auto-Population**: Populated by `FillInCorrespondences()` upon grouping R-atoms connected to the same specific central atom.
- **Example Grouping**:
  - Template: `C(R1)(R2)(R3)-C(R4)(R4)=C(R5)(R6)`
  - Group 1: `R1, R2, R3` (Count = 3)
  - Group 2: `R4, R4` (Count = 2)
  - Group 3: `R5, R6` (Count = 2)
- **Table Structure**:
  - Column 1: `R Atom Group` (comma-separated list of R atom numbers).
  - Column 2: `Group Assignments` (editable text field, default: `R, H`).
- **Permutation Logic**:
  - Generates unique tuples for each group based on length $K$ and choices $\{R, H\}$.
  - Group 1 (3 R's, choices R,H): `(hhh)`, `(rhh)`, `(hrh)`, `(hhr)`, `(rrh)`, `(rrr)` (6 combinations).
  - Overall class pattern count = $\prod \text{combinations}(Group_i)$.

---

### Panel 7: Substructure Panel
- **Populated by**: `DefineSubstructuresFromTemplate()` during Step 3 ('Generate Class').
- **UI Element**: `mat-list` / table of required substructures.
- **Row Content**:
  - Substructure Name (e.g. `c(rhh)c(hh)=c(hh)`).
  - **Eye Icon Button** (`mat-icon-button`): Opens a popover / modal containing the Ketcher Molfile preview for that substructure.

---

### Panel 8: Reaction Pattern List Panel
- **Populated by**: `GenerateRxnClassFromTemplate()` during Step 3 ('Generate Class').
- **UI Element**: `mat-accordion` containing all generated reaction patterns.
- **Each Pattern Item Includes**:
  - Pattern Name: Combines Root Name + Group Permutations (e.g., `AlkOHOODecomposition-(rh)(hh)`).
  - **Eye Icon Button**: Displays reaction Molfile ($RXN) preview.
  - **Pattern Rate Constants Card**: Inline form pre-filled with global default rate constants (Panel 4), allowing pattern-specific overrides for $A$, $E_a$, $n$, symmetry factor, and reference text.
- **Export Format**: Serializes to `.lst` reaction pattern format matching backend `ReactionSet` schema.

---

## 3. Data Structures & C++ / Firestore Schema Mapping

| Interface Component | C++ Definition (`.def`) | Schema Field |
|---|---|---|
| Atom Correspondence | `rxninfo.def` | `RxnAtomCorrespondence` (`rxnatomcorr` 61) |
| Bond Changes | `rxninfo.def` | `RxnBond` (`rxnbond` 62), `RxnBondChanges` |
| Correspondence Set | `rxninfo.def` | `RxnCorrespondenceSet` (`rxncorrset` 62) |
| Rate Constants | `prptypes.def` / `mech.def` | `ArrheniusFormValue` (Aconstant, Energy, TempExp, SymmetryFactor) |
| Reaction Info | `rxninfo.def` | `ReactionInfo` (Reactants, Products, TotalCorr, RxnPatCorr, Data) |
| Reaction Set | `rxninfo.def` | `ReactionSet` (Array of `ReactionInfo`) |

---

## 4. Confirmed Technical Decisions

1. **Reaction Arrow Direction & Geometry**:
   - Standard convention: Molecules positioned **to the left of the arrow** are Reactants; molecules **to the right of the arrow** are Products.
   - Ketcher `$RXN` parser uses geometric position relative to arrow coordinates to categorize atoms/molecules.

2. **Execution Model (Hybrid Architecture)**:
   - **Client-Side (Angular / TypeScript)**:
     - Real-time template parsing & validation (`ValidateRxnPatternDialogTemplate`).
     - Interactive atom correspondence mapping & bond changes calculation (`FillInCorrespondences`).
     - Permutation engine for R-group assignment combinations (`GenerateRxnClassFromTemplate`).
     - Substructure molfile extraction and dynamic preview rendering.
   - **Backend (REACTCLOUD C++ / Orchestrator API)**:
     - Database existence check (`CheckRxnClass`) via `ReactCloudApiService.runCommands`.
     - Final database store & catalog registration (`StoreRxnClassFromTemplate`).

3. **Ketcher Integration**:
   - Extend `KetcherViewerComponent` with `GET_STRUCTURE` listener via `postMessage` window messaging.
   - Enables seamless extraction of drawn MDL `$RXN` / MOL structure directly into Angular component state.


# Analysis & Implementation Plan: 1-Based Atom Numbering in Ketcher (Reactants & Products)

## 1. Executive Summary

**Yes — this is completely feasible and safe**, provided we change **only Ketcher's visual display labels** (`showAtomIds` rendering) and **do not change Ketcher's internal 0-based `Pool<Atom>` keys (`aid`)**.

However, auditing `ketcher-core` and `REACTInterface` revealed **two critical subtleties** that must be handled properly:

1. **A simple `aid + 1` is NOT enough for reactions.**
   - In Ketcher (`reatom.ts:564`), all atoms on the canvas share a **single continuous 0-based sequence** (`0, 1, ..., N_R - 1, N_R, ..., N_R + N_P - 1`), and deleting/re-adding atoms can even leave numeric gaps (`0, 1, 3, ...`).
   - In REACTCLOUD (`.lst`, `.lsr`, and the Correspondence Table), **Reactants are numbered `1 .. N_R`** and **Products restart at `1 .. N_P`** (e.g., in `HAbstraction.lst`: Reactants `1..5` + `6..7`, Products `1, 3, 4, 5` + `7, 6, 2`).
   - If we only changed `aid` → `aid + 1`, reactants would show `1..7`, but **products would show `8..14`** instead of `1..7`!
   - **Solution:** Compute the display label using Ketcher's own reaction-export order (`molecule.getComponents()`, the exact same method used by `molfile.ts:148` when writing `$RXN`):
     - **When a reaction arrow is present:** Reactants display **`1 .. N_R`** and Products display **`1 .. N_P`**.
     - **When no reaction arrow is present (Molecule / Substructure):** Atoms display **`1 .. N`**.
     - **Gap-free:** Even after deleting and redrawing atoms, labels always match the exact V2000 `$MOL` / `$RXN` atom indices that will be exported.
2. **Molecule/Substructure property tables currently display `#0`-based atom indices.**
   - [electronic-properties-card.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/cards/electronic-properties-card.component.ts#L94) and [atomic-radii-card.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/cards/atomic-radii-card.component.ts#L92) currently initialize `let atomIdx = 0` and display `#0, #1, #2...`. If all Ketcher windows switch to `1, 2, 3...`, those two tables will be off by 1 relative to Ketcher unless we align them to `#1, #2, #3...` as well.

---

## 2. How Ketcher Currently Renders Atom Numbers (Root Cause)

In [reatom.ts](file:///Users/edwardblurock/git/WorkFlowProject/ketcher/packages/ketcher-core/src/application/render/restruct/reatom.ts#L562-L579):

```ts
if (options.showAtomIds) {
  index = {};
  index.text = aid.toString(); // <-- Raw 0-based internal Pool key across the entire canvas
  ...
  index.path = render.paper.text(idPos.x, idPos.y, index.text).attr({
    font: options.font,
    'font-size': options.fontszsubInPx,
    fill: '#070',
  });
```

Meanwhile, when Ketcher exports a reaction to V2000 `$RXN` in [molfile.ts](file:///Users/edwardblurock/git/WorkFlowProject/ketcher/packages/ketcher-core/src/domain/serializers/mol/molfile.ts#L148-L167):

```ts
const components = molecule.getComponents(); // left-to-right across '+' and '->' barriers
const reactants = components.reactants;      // exported as $MOL blocks 1..R
const products = components.products;        // exported as $MOL blocks 1..P
```

Each exported `$MOL` block is already **1-based** internally (`1..nAtoms`), and [atom-correspondence.service.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/atom-correspondence.service.ts#L8) numbers all reactant atoms globally `1..N_R` and all product atoms globally `1..N_P` in that exact order.

---

## 3. Consequence & Impact Analysis Across the Entire System

### A. What Is **Completely Unaffected** (Zero Breaking Changes)

Because we keep Ketcher's internal `Struct.atoms` (`aid`) 0-based and change **only** the SVG text drawn when `options.showAtomIds` is true:

| Subsystem / File | Impact | Why It Remains 100% Safe |
|---|---|---|
| **Ketcher V2000 `.mol` / `.sdf` / `$RXN` / SMILES export** | None | `molfile.ts`, bond endpoints (`begin`/`end`), Indigo WASM layout, and undo/redo actions still use 0-based `aid` unchanged. |
| **[AtomCorrespondenceService](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/atom-correspondence.service.ts)** | Positive (now aligns 1:1) | Already parses V2000 `$RXN` into 1-based `reactantAtoms` (`1..N_R`) and 1-based `productAtoms` (`1..N_P`), and converts to 0-based `ID` when storing Firestore `TotalCorr`. |
| **[AtomCorrespondencesCardComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/cards/atom-correspondences-card.component.ts)** | Positive (now aligns 1:1) | Displays 1-based reactant/product numbers in the correspondence & bond-change tables. Storing changes back to Firestore is unaffected. |
| **[GeneralRxnPatGeneratorComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/general-rxn-pat-generator/general-rxn-pat-generator.component.ts)** | Positive (now aligns 1:1) | Parses `$RXN` via `parseRxnStructure`, builds `.lst`/`.lsr` with 1-based correspondences, and formats V2000 atom lines independently of `showAtomIds`. |
| **ReactionPatternAlignmentService & ReactiveCenterService** | None | Operate strictly on V2000 SDF/RXN structures and Firestore records; never read Ketcher's rendered SVG labels. |
| **REACTCLOUD C backend (`chemdb`) & AnalysisSuite (`Reaction.exe`)** | None | Backend files (`.sdf`, `.lst`, `.lsr`, Firestore `TotalCorr`) do not change at all. |

### B. Real Consequences & Edge Cases to Account For

| Area | Consequence | Mitigation |
|---|---|---|
| **1. Molecule & Substructure Property Tables** ([ElectronicPropertiesCard](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/cards/electronic-properties-card.component.ts#L94), [AtomicRadiiCard](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/cards/atomic-radii-card.component.ts#L92), [GenericFileInput](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/generic-file-input/generic-file-input.component.ts#L377)) | Currently display `#0, #1, #2...` while Ketcher would show `1, 2, 3...` for the same molecule. | Update their display column to `#1, #2, #3...` (purely visual `+1` in the UI badge) so every table across REACTInterface matches Ketcher 1-for-1. |
| **2. Live Drawing Without `+` Signs Between Two Reactants/Products** | In Ketcher `getComponents()`, fragments separated by a `+` (`rxnPluses`) are sorted left-to-right by X-coordinate; fragments without a `+` are unioned in `aid` insertion order. | Using `struct.getComponents()` in our labeler guarantees the displayed numbers **always match the exact `$RXN` export order** even before exporting. Note: if a user draws Reactant 2 to the *left* of Reactant 1 with a `+` between them, `getComponents()` orders left-to-right, and the displayed numbers update live to show that exact export order! |
| **3. Reactants & Products Both Show `1, 2, 3...`** | On a reaction canvas, both sides start at `1` (e.g., Reactant `1..7` on the left of `→`, Product `1..7` on the right of `→`). | This is **desired** — it directly mirrors the Correspondence Table (`Reactant Atom 1..N_R` vs. `Product Atom 1..N_P`) and `.lst` format. Optional enhancement: tint Reactant IDs green (`#070`) and Product IDs blue (`#1d4ed8`) (or prefix `R1`/`P1`? No — clean numbers `1, 2, 3...` match the table best, and subtle color distinction makes left vs. right effortless to scan!). |
| **4. Rebuilding & Redeploying Ketcher Standalone** | Modifying `ketcher-core` requires rebuilding `ketcher-core` and `ketcher/example` standalone (`dist/standalone`) and restarting the local Ketcher server (port 4002). | Standard build commands exist in `ketcher/package.json` (`npm run build:core && npm run build:example:standalone`), and `REACTInterface` `npm run build:hosting` automatically bundles `../ketcher/example/dist/standalone`. |
| **5. `showAtomIds` Default Visibility** | Currently `showAtomIds` defaults to `false` in `ketcher-core/src/application/render/options.ts:40`, requiring users to open Ketcher Settings → Options for Debugging to turn numbers on. | We can add a `SET_OPTIONS` postMessage handler (or URL query param `?showAtomIds=true`) in `ketcher/example/src/App.tsx` so Reaction Pattern windows turn atom numbers on automatically while keeping regular molecule viewers clean (or enable it globally if preferred). |
| **6. Upstream Ketcher Upgrades** | Local patch inside `ketcher-core`. | Keep the change isolated to a single ~30-line helper function in `ketcher-core` so future rebases are trivial. |

### C. Why NOT Overload V2000 `aam` (Atom-Atom Mapping) Instead?

As an alternative, one could avoid touching `ketcher-core` by injecting `1..N_R` / `1..N_P` into the V2000 `aam` column (cols 61–63). **This is strongly discouraged** because:
- `aam` semantically represents **matched reactant-to-product pairs** (two corresponding atoms share the same `aam`), and `AtomCorrespondenceService` / `GeneralRxnPatGenerator` read `aam` for correspondence matching. Overloading it would corrupt auto-correspondence detection and conflict with Ketcher's Reaction Mapping Tool.
- It would not show numbers while a user is interactively drawing a new reaction before export.

---

## 4. Proposed Implementation Plan

### Step 1 — Add Per-Side 1-Based Display Index Resolver in `ketcher-core`
- **File:** [reatom.ts](file:///Users/edwardblurock/git/WorkFlowProject/ketcher/packages/ketcher-core/src/application/render/restruct/reatom.ts#L562-L579) (plus a small helper in `restruct` or `reatom.ts`):
  - Compute a per-render `Map<number, { label: string; side: 'reactant' | 'product' | 'molecule' }>` (cached on `restruct` for the current render pass so rendering $N$ atoms is $O(N)$, not $O(N^2)$!):
    - If `struct.hasRxnArrow()`:
      - Call `const { reactants, products } = struct.getComponents();`
      - Number all atoms across `reactants` sequentially **`1 .. N_R`** (iterating each component in `struct.atoms` order, matching `molfile.ts`).
      - Number all atoms across `products` sequentially **`1 .. N_P`** (same order).
      - Any stray atom not in either list falls back to `aid + 1`.
    - Else (standalone molecule / substructure):
      - Number all atoms in `struct.atoms.keys()` sequentially **`1 .. N`**.
  - Render `index.text = entry.label` in `ReAtom.show()` when `options.showAtomIds` is true.
  - *(Optional)* Style reactant IDs in `#070` (green) and product IDs in `#1d4ed8` (blue) for instant visual clarity across the reaction arrow.

### Step 2 — Optional Auto-Enable `showAtomIds` Bridge in Ketcher Standalone
- **File:** [ketcher/example/src/App.tsx](file:///Users/edwardblurock/git/WorkFlowProject/ketcher/example/src/App.tsx)
  - Support `?showAtomIds=true` query param and/or `{ eventType: 'SET_OPTIONS', options: { showAtomIds: true } }` postMessage calling `ketcher.editor.setOptions(...)` (or `options.ts` default if you want atom IDs shown in all Ketcher windows by default).
- **File:** [ketcher-viewer.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/ketcher-viewer/ketcher-viewer.component.ts)
  - Add optional `@Input() showAtomIds?: boolean` (default `true` on reaction pattern views, or toggleable with a toolbar button right in `<app-ketcher-viewer>`!).

### Step 3 — Align Molecule Property Tables (Optional Consistency Fix)
- **Files:** [electronic-properties-card.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/cards/electronic-properties-card.component.ts#L94), [atomic-radii-card.component.ts](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/cards/atomic-radii-card.component.ts#L92)
  - Change initial counter `let atomIdx = 1` so `#1, #2, #3...` matches 1-based Ketcher atom numbering on Molecule/Substructure pages.

### Step 4 — Rebuild Ketcher Standalone & Verify
1. Build `ketcher-core` and `ketcher/example` standalone (`cd ketcher && npm run build:core && npm run build:example:standalone`).
2. Restart local Ketcher standalone server (`./start_react_stack.sh`).
3. Verify:
   - **Reaction Patterns Detail View** (e.g., `H-Abstraction-Hydroxyl-Radical-Primary`): Reactants show `1..5` & `6..7`, Products show `1..4` & `5..7` (matching Section 5 Correspondence Table and `HAbstraction.lst`).
   - **Reaction Pattern Generator**: Live drawing, deleting/re-adding an atom, and exporting `$RXN` produce identical `1..N_R` and `1..N_P` numbers between Ketcher canvas, Correspondence Table, and generated `.lst`/`.lsr`.
   - **Molecules & Substructures**: Show `1..N` matching Electronic Properties & Atomic Radii tables, with zero regressions in SDF/Molfile saving or substructure search.

---

## 5. Three Quick Decisions Before Implementing

1. **Default visibility of atom IDs**: Should `showAtomIds` be turned **ON by default** on **Reaction Pattern windows only** (with a toolbar toggle button available on all Ketcher viewers), or **ON by default in ALL Ketcher windows** (including Molecule & Substructure viewers)?
2. **Color-coding Reactants vs. Products**: Keep all atom IDs in Ketcher's standard green (`#070`), or tint **Reactant IDs green (`#070`)** and **Product IDs blue (`#1d4ed8`)** so the two `1..N` sequences are immediately distinguishable?
3. **Molecule property tables (`ElectronicPropertiesCard` & `AtomicRadiiCard`)**: Should we also update their `#` column from `#0, #1, ...` to `#1, #2, ...` so Molecule/Substructure pages stay consistent with 1-based Ketcher numbering?

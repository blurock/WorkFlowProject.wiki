# Walkthrough: Reactions & Reaction Patterns Workflow (FormatCheck, ExistenceCheck, Store)

We have implemented independent `FormatCheck`, `ExistenceCheck`, and `Store` commands for both **Reactions** and **Reaction Patterns** in REACT, adhering to [`chemdb/ReactionsReadAndCehck.md`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/ReactionsReadAndCehck.md) and user feedback.

---

## 1. Architecture Overview

### Independent Command Structure
Commands were added to command files [`command/rxn/rxn.cmd`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/command/rxn/rxn.cmd) and [`command/chemdb/dboperations.cmd`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/command/chemdb/dboperations.cmd):

| Command Node | Sub-Command | Function | Description |
|---|---|---|---|
| `RxnPatterns` / `PatternDB` | `FormatCheck` | `FormatCheckRxnPatterns` | Checks file syntax/structure without DB lookups |
| `RxnPatterns` / `PatternDB` | `ExistenceCheck` | `ExistenceCheckRxnPatterns` | Performs Level 1 (substructures match) and Level 2 (7-level classification search + exact structural `CompareReactionInfo` match) equivalence checks |
| `RxnPatterns` / `PatternDB` | `Store` | `StoreRxnPatterns` | Stores patterns and updates classification nodes in Firestore/DB |
| `Reactions` / `ReactionDB` | `FormatCheck` | `FormatCheckReactions` | Validates file syntax without DB lookups |
| `Reactions` / `ReactionDB` | `ExistenceCheck` | `ExistenceCheckReactions` | Validates reactant/product molecule existence in `MOLECULE_DATABASE` (reporting missing molecules) and checks reaction duplicate in `REACTION_DATABASE` |
| `Reactions` / `ReactionDB` | `Store` | `StoreReactions` | Stores checked reactions to `REACTION_DATABASE` |

---

## 2. Implementation Summary

### `chemdb/rxncheck.c`
- **`FormatCheckRxnPatterns` & `FormatCheckReactions`**:
  - Perform 0 database lookups.
  - Parse input files line-by-line and write summary tables to `<RxnOutDir>/<RxnOutName>.Format.out`.
- **`ExistenceCheckRxnPatterns`**:
  - Leverages 7-level classification tree (`PATTERN_DATABASE` / `DB-Index-PatternIDs`).
  - Queries Firestore classification nodes (e.g. `doc_2_2_4_9_3_4_2`).
  - Calls `CompareReactionInfo` (running all 8 structural checks).
  - Writes a 3-column table (`Reaction_Pattern_Name`, `Substructure_Matches_In_DB`, `Exact_Match_Name`) to `<RxnOutDir>/<RxnOutName>.Existence.out`.
- **`ExistenceCheckReactions`**:
  - Queries `MOLECULE_DATABASE` for reactant and product existence. If any molecules are missing, reports all missing molecule names in the `Molecule_Status` column.
  - Queries `REACTION_DATABASE` to check for existing duplicate reactions.
  - Writes a 3-column table (`Reaction_Name`, `Molecule_Status`, `Reaction_Match_Status`) to `<RxnOutDir>/<RxnOutName>.Existence.out`.
- **`StoreRxnPatterns` & `StoreReactions`**:
  - Reads input files (trying MolFile list format first, falling back to ASCII list format if needed).
  - Stores reactions/patterns into `PATTERN_DATABASE` or `REACTION_DATABASE`.
  - Automatically updates and persists Firestore classification tree nodes.

---

## 3. Verification Results

### A. Reaction Patterns Workflow (`TestRxnPatternsWorkflow.inp`)
Command input file: [`programs/inputs/TestRxnPatternsWorkflow.inp`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/inputs/TestRxnPatternsWorkflow.inp)

1. **Format Check Report** ([`tmp/TestRxnPatOut.Format.out`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/tmp/TestRxnPatOut.Format.out)):
```text
================================================================================
Reaction Pattern Format Check Report
================================================================================
Pattern_Name                        Format_Status   Details                       
----------------------------------- --------------- ------------------------------
KeteneDecompOToCO2-(hhh)(h)         VALID           Reactants & Products format OK
...
----------------------------------- --------------- ------------------------------
Summary: Total Checked = 11, Valid = 11, Format Errors = 0
================================================================================
```

2. **Existence Check Report** ([`tmp/TestRxnPatOut.Existence.out`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/tmp/TestRxnPatOut.Existence.out)):
```text
================================================================================
Reaction Patterns Existence Check Report
================================================================================
Reaction_Pattern_Name               Substructure_Matches_In_DB          Exact_Match_Name                   
----------------------------------- ----------------------------------- -----------------------------------
KeteneDecompOToCO2-(hhh)(h)         KeteneDecompOToCO2-(hhh)(h)         KeteneDecompOToCO2-(hhh)(h)        
================================================================================
```

---

### B. Reactions Workflow (`TestReactionsWorkflow.inp`)
Command input file: [`programs/inputs/TestReactionsWorkflow.inp`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/inputs/TestReactionsWorkflow.inp)

1. **Format Check Report** ([`tmp/TestRxnOut.Format.out`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/tmp/TestRxnOut.Format.out)):
```text
================================================================================
Reactions Format Check Report
================================================================================
Reaction_Name                       Format_Status   Details                       
----------------------------------- --------------- ------------------------------
-                                   VALID           Reactants & Products syntax OK
...
$$$$                                FORMAT_ERROR    Invalid reaction line syntax
----------------------------------- --------------- ------------------------------
Summary: Total Checked = 11, Valid = 10, Format Errors = 1
================================================================================
```

2. **Existence Check Report** ([`tmp/TestRxnOut.Existence.out`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/tmp/TestRxnOut.Existence.out)):
```text
================================================================================
Reactions Database Existence Check Report
================================================================================
Reaction_Name                       Molecule_Status                     Reaction_Match_Status              
----------------------------------- ----------------------------------- -----------------------------------
-                                   MISSING (UNKNOWN_REACTANT)          NOT_CHECKED                        
...
9                                   ALL_MOLECULES_IN_DB                 NEW_REACTION                       
================================================================================
```

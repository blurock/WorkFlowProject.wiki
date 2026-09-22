# Implementation Plan: Reactions & Reaction Patterns FormatCheck, ExistenceCheck, and Store Commands

This implementation plan outlines the creation of dedicated command workflows for **FormatCheck**, **ExistenceCheck**, and **Store** operations for both **Reactions** and **Reaction Patterns** in REACT, adhering strictly to the specification in [`chemdb/ReactionsReadAndCehck.md`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/ReactionsReadAndCehck.md).

---

## Approved User Decisions & Architecture

> [!NOTE]
> **Workflow Architecture**:
> Reactions and Reaction Patterns will each feature three distinct, independent commands:
> 1. **`FormatCheck`**: Pure file syntax and structural format check (utilizing existing `Read` command logic). **Zero database access**. Does not check existence of molecules or substructures in DB.
> 2. **`ExistenceCheck`**: Checks database for existing molecules/substructures and duplicate reactions/patterns. Writes detailed results to report output files using `RxnOutName`/`RxnOutDir` to minimize console logging.
>    - **Reaction Patterns**: Checks substructure existence in DB, evaluates Level 1 (substructure match name list) & Level 2 (7-level classification search + exact structural `CompareReactionInfo` match).
>    - **Reactions (ASCII `*.lst`)**: Checks reactant/product molecule existence by name. **Reports all missing molecule names in the output report file**. Checks for duplicate reaction in DB.
>    - **Reactions (SDF `$RXN`)**: Checks reactant/product molecule structures against `Molecules` DB, flags new molecules vs existing, and checks for duplicate reaction in DB.
> 3. **`Store`**: Reads and persists the validated items into the database.

---

## Proposed Changes

### 1. Command Tree Registrations

#### `command/chemdb/dboperations.cmd` & `command/rxn/rxn.cmd`
Add `FormatCheck`, `ExistenceCheck`, and `Store` command trees under both `Reactions` and `RxnPatterns`:

```text
DbaseOps / Rxn
 ├── Reactions
 │    ├── FormatCheck       (FUNCTION FormatCheckReactions)
 │    ├── ExistenceCheck    (FUNCTION ExistenceCheckReactions)
 │    └── Store             (FUNCTION StoreReactions)
 └── RxnPatterns
      ├── FormatCheck       (FUNCTION FormatCheckRxnPatterns)
      ├── ExistenceCheck    (FUNCTION ExistenceCheckRxnPatterns)
      └── Store             (FUNCTION StoreRxnPatterns)
```

#### Function Registrations (`rxn/rxnfunc.c` & `chemdb/dbfunc.c`)
- Register the 6 new function strings and pointers in command dispatch tables.

---

### 2. Routine Implementation Details

#### [NEW] [`chemdb/rxncheck.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/rxncheck.c) / [`chemdb.h`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/standard/chemdb.h)

#### `FormatCheckRxnPatterns(BindStructure *bind)`
- Reads input file (`RootRxnName.lst` / `RxnPatName.lst`).
- Validates header syntax, substructure graph definitions, bond changes, and atom correspondences in memory.
- **No database queries**.
- Writes format validation report to output file (`<RxnOutDir>/<RxnOutName>_Format.out`).

#### `FormatCheckReactions(BindStructure *bind)`
- Detects input format (SDF `$RXN` molfile form vs ASCII `*.lst` form).
- Validates reaction file syntax and atom/bond string structures into memory without database access.
- Writes format validation report to output file (`<RxnOutDir>/<RxnOutName>_Format.out`).

#### `ExistenceCheckRxnPatterns(BindStructure *bind)`
- Reads reaction patterns from file.
- Checks database for referenced reactant and product substructures.
- Evaluates 2 levels of database equivalence:
  - **Level 1 Match**: List of matching database patterns sharing identical substructure names.
  - **Level 2 Match**: Exact structural match via 7-level classification search (`doc_2_2_4_9_3_4_2`) and `CompareReactionInfo`.
- Writes 3-Column Report Table to output file (`<RxnOutDir>/<RxnOutName>_Existence.out`):
  ```text
  Reaction_Pattern_Name               Substructure_Matches_In_DB          Exact_Match_Name                   
  ----------------------------------- ----------------------------------- -----------------------------------
  KeteneDecompOToCO2-(hhh)(h)         KeteneDecompOToCO2-(hhh)(h)         KeteneDecompOToCO2-(hhh)(h)        
  ```

#### `ExistenceCheckReactions(BindStructure *bind)`
- Reads reactions from file (SDF `$RXN` or ASCII `*.lst`).
- **For ASCII `*.lst` form**:
  - Checks if reactant and product molecule names exist in `MOLECULE_DATABASE`.
  - **If missing molecules found**: Reports **ALL missing molecule names** explicitly in the output file.
  - If all molecules exist, searches `Reactions` database for duplicate reaction.
- **For SDF `$RXN` form**:
  - Checks each reactant/product molecule structure against `MOLECULE_DATABASE`.
  - If all molecules exist in database, queries `Reactions` database for matching reaction.
  - If any molecule is missing, flags reaction as `NEW_MOLECULES_FOUND`.
- Writes 3-Column Report Table to output file (`<RxnOutDir>/<RxnOutName>_Existence.out`).

#### `StoreRxnPatterns(BindStructure *bind)`
- Stores pattern objects to `ReactionPatterns` database and updates `DB-Index-PatternIDs` classification nodes via `PutReactionInDatabaseClass`.

#### `StoreReactions(BindStructure *bind)`
- Stores new molecules if needed, stores reaction objects to `Reactions` database, and updates search keys / classifications.

---

## Verification Plan

### Automated Tests
1. Recompile backend libraries and executable:
   ```bash
   cd /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb && make chemdb
   ```

2. Test Reaction Pattern Commands (`RxnPatTest`):
   ```bash
   export REACTROOT=/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD
   export CCROOT=/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD
   export REACT_USER_UID=UOqk0KtFtaXma5TGsi8Seh9RMbx1
   
   # 1. FormatCheck
   $REACTROOT/bin/chemdb < FormatCheckRxnPat.inp
   
   # 2. ExistenceCheck
   $REACTROOT/bin/chemdb < ExistenceCheckRxnPat.inp
   
   # 3. Store
   $REACTROOT/bin/chemdb < StoreRxnPat.inp
   ```

3. Test Reaction Commands (SDF `$RXN` and ASCII `.lst`):
   ```bash
   $REACTROOT/bin/chemdb < TestReactionsWorkflow.inp
   ```


# Implementation Plan: Reaction & Reaction Pattern ReadCheck Cleanup & Script Setup

## Overview
This plan cleans up redundant format checking routines (`FormatCheckReactions` and `FormatCheckRxnPatterns`) and replaces them with 4 standardized read & check workflows (both for Reactions and Reaction Patterns, in ASCII and MolFile formats).

---

## 1. Code Cleanup: Remove Obsolete Format Check Routines

### Routines to Remove
- `FormatCheckReactions` (in [chemdb/rxncheck.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/rxncheck.c#L103-L125))
- `FormatCheckRxnPatterns` (in [chemdb/rxncheck.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/rxncheck.c#L37-L101))

### References to Remove/Update
1. **[command/rxn/rxn.cmd](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/command/rxn/rxn.cmd)**:
   - Remove `FormatCheck` commands under `Reactions` and `RxnPatterns`.
2. **[command/chemdb/dboperations.cmd](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/command/chemdb/dboperations.cmd)**:
   - Remove `FormatCheck` command mappings.
3. **[rxn/rxnfunc.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/rxn/rxnfunc.c)**:
   - Remove function table entries for `FormatCheckReactions` and `FormatCheckRxnPatterns`.
4. **[chemdb/dbfunc.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/dbfunc.c)**:
   - Remove function table entries for `FormatCheckReactions` and `FormatCheckRxnPatterns`.
5. **[standard/chemdb.h](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/standard/chemdb.h)**:
   - Remove `extern INT FormatCheckReactions(BindStructure *bind);` and `extern INT FormatCheckRxnPatterns(BindStructure *bind);`.
6. **Obsolete Files**:
   - Delete [programs/inputs/FormatCheckReaction.inp](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/inputs/FormatCheckReaction.inp)
   - Delete [programs/scripts/formatcheckrxn.sh](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/scripts/formatcheckrxn.sh)

---

## 2. New Input (.inp) Files in `programs/inputs/`

We will create 4 new `.inp` files:

### 1) `ReadCheckReactionsASCII.inp`
- Reads ASCII reactions via `Rxn -> Read -> Reactions -> ASCII`.
- Outputs/prints the read reaction set via `Rxn -> Output -> Reactions -> Print`.

### 2) `ReadCheckReactionPatternsASCII.inp`
- Reads ASCII reaction patterns via `Rxn -> Read -> RxnPatterns -> ASCII`.
- Outputs/prints the read pattern set via `Rxn -> Output -> RxnPatterns -> Print`.

### 3) `ReadCheckReactionsMolFile.inp`
- Reads MolFile reactions list via `Rxn -> Read -> Reactions -> MolFiles`.
- Outputs/prints the read reaction set via `Rxn -> Output -> Reactions -> Print`.

### 4) `ReadCheckReactionPatternsMolFile.inp`
- Reads MolFile reaction patterns list via `Rxn -> Read -> RxnPatterns -> MolFiles`.
- Outputs/prints the read pattern set via `Rxn -> Output -> RxnPatterns -> Print`.

---

## 3. New Shell Scripts in `programs/scripts/`

We will create 4 corresponding CSH shell scripts:
1. `readcheckreactionsascii.sh`
2. `readcheckreactionpatternsascii.sh`
3. `readcheckreactionsmolfile.sh`
4. `readcheckreactionpatternsmolfile.sh`

Each script accepts `$1` (`FileRoot`), replaces `XXXXX` in the corresponding `.inp` file, executes `$CHEMPROG read < read.prg`, and displays output.

---

## Verification Plan

### Build Verification
Recompile backend libraries and executable:
```bash
(cd rxn && make) && (cd chemdb && rm -f chemdb && make chemdb)
```

### Execution Verification
Run all 4 scripts with test datasets:
```bash
./programs/scripts/readcheckreactionsascii.sh TestRxnList
./programs/scripts/readcheckreactionpatternsascii.sh TestRxnPatList
./programs/scripts/readcheckreactionsmolfile.sh TestRxnList
./programs/scripts/readcheckreactionpatternsmolfile.sh TestRxnPatList
```

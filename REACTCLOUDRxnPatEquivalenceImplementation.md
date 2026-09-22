# Implementation Plan: Reaction Pattern Classifications

Implement classification generation, multi-level classification indexing, and persistence for Reaction Patterns (`PATTERN_DATABASE` / `DB-Index-PatternIDs`) in the REACT C backend and Firestore database.

## Problem Context
When reaction patterns are stored into the database (e.g. via `readpats.sh` / `StoreReactionSetToDatabase` in `chemdb/rxndb.c`), only the raw reaction pattern objects are written to the database (`ReactionPatterns` collection).
Unlike molecules—which call `PutMoleculeInDatabaseClass` to index molecules into `DB-Index-MoleculeIDs` nodes in Firestore—reaction patterns currently have no indexing routine. Consequently, classification tree nodes like `doc_2_2_4_9_3_4_2` in `DB-Index-PatternIDs` have `NumberOfKeys = 0`, causing structural lookups (`CheckDatabase` / `readpatscheckdb.sh`) to fail.

## Classification Tree Hierarchy (7 Levels)
The classification tree for Reaction Patterns will be defined in `chemdb/objfindrxn.c` with the following 7 levels:

1. **Level 0**: Number of Reactants
2. **Level 1**: Number of Products
3. **Level 2**: Number of Bond Changes
4. **Level 3**: Number of Total Atoms in Reactants
5. **Level 4**: Number of Carbon Atoms in Reactants
6. **Level 5**: Number of Hydrogen (H) and R-Group Atoms in Reactants
7. **Level 6**: Number of Heteroatoms in Reactants (atoms other than C, H, and R, e.g., O, N, S, P, F, Cl)

---

## User Review Required

> [!IMPORTANT]
> **New Classification Levels**:
> Reaction patterns will now be indexed by a 7-level hierarchy including Reactant Atom Counts (Total Atoms, Carbons, H & R, and Heteroatoms). For `KeteneDecompOToCO2-(hhh)(h)`, the classification node key will be `doc_2_2_4_9_3_4_2`.

---

## Proposed Changes

### `standard/chemdb.h`
- Declare prototype for `PutRxnPatternInDatabaseClass(ReactionInfo *reaction, INT classid, BindStructure *bind)`.

### `chemdb/objfindrxn.c`
- Update `InitializeReactionTreeDescription` to register all 7 levels:
  - Level 0: Reactants
  - Level 1: Products
  - Level 2: Bond Changes
  - Level 3: Total Reactant Atoms
  - Level 4: Reactant Carbons (`AtomicNumber == 6`)
  - Level 5: Reactant H & R Atoms (`AtomicNumber == 1` or `AtomicNumber > 100` / MetaAtoms)
  - Level 6: Reactant Heteroatoms (non-C, non-H, non-R atoms like O, N, etc.)
- Implement helper routines `DetermineRxnPatternNumReactantAtoms`, `DetermineRxnPatternNumReactantCarbons`, `DetermineRxnPatternNumReactantHandR`, `DetermineRxnPatternNumReactantHetero`.
- Implement `PutRxnPatternInDatabaseClass`:
  - Fetch `PATTERN_DATABASE` classification and database information.
  - Determine classification tree node using `DetermineObjectIDInfo`.
  - Find or create the `ObjectIDClass` node for the pattern's 7-level profile.
  - Generate key (`ProduceRxnIDKey` / `ProduceRxnNameKey`) and add key to `ObjectIDClass` (`AddIDKeyToClass`).
  - Persist updated classification tree node to Firestore using `StoreObjectIDClassToFirestore`.

### `chemdb/rxndb.c`
- Update `StoreReactionSetToDatabase`:
  - When `dbflag == PATTERN_DATABASE` (or `REACTION_DATABASE`), call `PutRxnPatternInDatabaseClass` for each reaction pattern being saved to populate and persist its classification tree node.

---

## Verification Plan

### Automated / Script Verification
1. Recompile backend libraries and executable:
   ```bash
   cd /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb && make chemdb
   ```
2. Store reaction pattern into database to populate classification tree node:
   ```bash
   export REACTROOT=/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD
   export CCROOT=/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD
   export REACT_USER_UID=UOqk0KtFtaXma5TGsi8Seh9RMbx1
   $REACTROOT/programs/scripts/readpats.sh RxnPatTest
   ```
3. Run test script to verify classification lookup and structural checks:
   ```bash
   export REACTROOT=/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD
   export CCROOT=/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD
   export REACT_USER_UID=UOqk0KtFtaXma5TGsi8Seh9RMbx1
   $REACTROOT/programs/scripts/readpatscheckdb.sh RxnPatTest
   ```
4. Verify stdout shows classification node `doc_2_2_4_9_3_4_2` loaded with `NumberOfKeys > 0`, running all 8 comparison checks between input and database patterns, and outputting `KeteneDecompOToCO2-(hhh)(h)` in `RxnPatTest.out`.

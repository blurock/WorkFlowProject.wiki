# Walkthrough: Reaction Pattern Classifications & Equivalence Verification

We have implemented multi-level classification tree indexing for Reaction Patterns (`PATTERN_DATABASE` / `DB-Index-PatternIDs`) and verified structural equivalence lookups with diagnostic printouts for all 8 structural checks in `CompareReactionInfo`.

## Changes Made

### `chemdb/objfindrxn.c`
- **7-Level Classification Tree**:
  - Level 0: Number of Reactants
  - Level 1: Number of Products
  - Level 2: Number of Bond Changes
  - Level 3: Total Reactant Atoms
  - Level 4: Reactant Carbons (`AtomicNumber == 6`)
  - Level 5: Reactant H & R Atoms (`AtomicNumber == 1` or `AtomicNumber > 100` / MetaAtoms)
  - Level 6: Reactant Heteroatoms (O, N, S, etc.)
- **Implemented `PutReactionInDatabaseClass`**: Calculates classification node key (e.g., `doc_2_2_4_9_3_4_2`), registers key in classification node, and persists node to Firestore using `StoreObjectIDClassToFirestore`.

### `chemdb/rxndb.c`
- Updated `StoreReactionSetToDatabase` to call `PutReactionInDatabaseClass` when storing reaction patterns.

### `rxn/rxntype.c`
- Added explicit diagnostic printouts for all 8 structural comparison checks in `CompareReactionInfo`:
  1. `NumberBondChanges`
  2. `CompareRxnBond` (for each bond change index)
  3. `NumberUnMatchedAtoms`
  4. `CompareRxnUnMatchedSet`
  5. `NumberOfCorrs`
  6. `CompareRxnAtomCorrespondence` (for each correspondence index)
  7. `NumberOfReactants`
  8. `NumberOfProducts`

### `rxn/rxnprt.c`
- Updated `DetermineRxnPatternInDatabase` to perform lookup and produce formatted two-column output (`Name_in_File` vs `Name_in_Database`).

---

## Verification Results

### 1. Database Storage with Classification Indexing
Executing `readpats.sh RxnPatTest` stored `KeteneDecompOToCO2-(hhh)(h)` and created Firestore classification node `doc_2_2_4_9_3_4_2`:
```text
[Firestore Classification Read] name='DB-Index-PatternIDs', uid='UOqk0KtFtaXma5TGsi8Seh9RMbx1', source='DATABASE', docKey='doc_2_2_4_9_3_4_2'
[SearchForObjectInDatabase] Searching in class 'DB-Index-PatternIDs': NumberOfKeys = 0
[Firestore Classification Store] name='DB-Index-PatternIDs', uid='UOqk0KtFtaXma5TGsi8Seh9RMbx1', source='DATABASE', docKey='doc_2_2_4_9_3_4_2'
```

### 2. Classification Lookup & All 8 Structural Checks
Executing `readpatscheckdb.sh RxnPatTest` retrieved classification node `doc_2_2_4_9_3_4_2` (`NumberOfKeys = 1`) and ran all 8 structural checks:

```text
[Firestore Classification Read] name='DB-Index-PatternIDs', uid='UOqk0KtFtaXma5TGsi8Seh9RMbx1', source='DATABASE', docKey='doc_2_2_4_9_3_4_2'
[SearchForObjectInDatabase] Searching in class 'DB-Index-PatternIDs': NumberOfKeys = 1
[ReactionPatternEquivalence] Comparing Pattern1 'KeteneDecompOToCO2-(hhh)(h)' (ID 71401, R=2, P=2) with Pattern2 'KeteneDecompOToCO2-(hhh)(h)' (ID 71401, R=2, P=2)
--- Starting CompareReactionInfo for 'KeteneDecompOToCO2-(hhh)(h)' vs 'KeteneDecompOToCO2-(hhh)(h)' ---
  [Check 1] NumberBondChanges: set1=4, set2=4
  [Check 2] CompareRxnBond index 0: res=0
  [Check 2] CompareRxnBond index 1: res=0
  [Check 2] CompareRxnBond index 2: res=0
  [Check 2] CompareRxnBond index 3: res=0
  [Check 3] NumberUnMatchedAtoms: set1=0, set2=0
  [Check 4] CompareRxnUnMatchedSet: res=0
  [Check 5] NumberOfCorrs: set1=9, set2=9
  [Check 6] CompareRxnAtomCorrespondence index 0: res=0
  [Check 6] CompareRxnAtomCorrespondence index 1: res=0
  [Check 6] CompareRxnAtomCorrespondence index 2: res=0
  [Check 6] CompareRxnAtomCorrespondence index 3: res=0
  [Check 6] CompareRxnAtomCorrespondence index 4: res=0
  [Check 6] CompareRxnAtomCorrespondence index 5: res=0
  [Check 6] CompareRxnAtomCorrespondence index 6: res=0
  [Check 6] CompareRxnAtomCorrespondence index 7: res=0
  [Check 6] CompareRxnAtomCorrespondence index 8: res=0
  [Check 7] NumberOfReactants: info1=2, info2=2
  [Check 8] NumberOfProducts: info1=2, info2=2
--- CompareReactionInfo Final Result = 0 ---
[ReactionPatternEquivalence] Comparison result = 0 (0 means MATCH)
```

### 3. Final Output File (`RxnPatTest.out`)
The output file [`RxnPatTest.out`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats/RxnPatTest.out) shows full structural match:

```text
Name_in_File                        Name_in_Database                   
----------------------------------- -----------------------------------
KeteneDecompOToCO2-(hhh)(h)         KeteneDecompOToCO2-(hhh)(h)        
```

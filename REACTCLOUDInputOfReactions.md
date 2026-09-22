Searched for "$RXN"
Viewed rmolfile.c:1-50

### 1. User Requests for AI Documentation

Below is the chronological sequence of requests made during this implementation task:

```markdown
1. Initial Bug Diagnosis & Diagnostic Printout Request:
"The reaction pattern file /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats/RxnPatTest.lst 
has only one element, which is in the database. Run export REACTROOT=/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD; 
export CCROOT=/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD; export REACT_USER_UID=UOqk0KtFtaXma5TGsi8Seh9RMbx1
$REACTROOT/programs/scripts/readpatscheckdb.sh RxnPatTest to test. Before running put printout showing the results 
of each of the 8 checks and see which of these fail."

2. Classification Root Cause & Implementation Plan Directive:
"It is already in the database (ran printrxnpat.sh). ... The root of the problem is that there are 
no classifications for reaction patterns. Please make an implementation plan for implementing classifications 
for reaction patterns. I think the levels are already defined."

3. Classification Tree Hierarchy Refinement:
"Add three more classifications, 1: the number of atoms, 2: the number of carbons, 3: the number of hydrogens and R atoms, 
4: the number of atoms besides carbons, hydrogen and R (meaning like oxygen, nitrogen, etc) in the reactants."

4. Plan Approval:
"ok"
```

---

### 2. Review of Reaction Input Methods in REACT

Reactions and Reaction Patterns in REACT can be inputted using **both** methods:

#### 1. Embedded Structural Format (MDL RXN / SDF `$RXN` Format)
* **How it works**: The reaction is defined in standard MDL `$RXN` format (commonly saved with `.rxn` or `.sdf` extensions). The file embeds full Molfile connection tables (atoms, 3D/2D coordinates, bonds, and charges) for each reactant and product directly within the `$RXN` block.
* **Key Header Structure**:
  ```text
  $RFMT $RIREG <Reaction_ID>
  $RXN
  <Comment Line 1>
  <Comment Line 2>
  <Comment Line 3>
  <Num_Reactants><Num_Products>
  $MOL
  [Reactant 1 Molfile Connection Table]
  $MOL
  [Reactant 2 Molfile Connection Table]
  $MOL
  [Product 1 Molfile Connection Table]
  ...
  ```
* **C Routines**: `ReadRXNMolFile` in [`rxn/rmolfile.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/rxn/rmolfile.c) and `StoreReactionMolFileInfo` in [`rxn/rxn0.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/rxn/rxn0.c).

#### 2. Molecule Reference / ASCII List Format (`.lst` Format)
* **How it works**: Reactions or Reaction Patterns are defined using a symbolic ASCII representation where reactants and products reference existing molecules or substructures already defined in the database or loaded into the active `MoleculeSet` by name/ID.
* **Key File Structure**:
  ```text
  KeteneDecompOToCO2-(hhh)(h)\
       ketene-(hhh)(h) oxygen-atom = olefin-(hh)(hh) carbondioxide
  - ID 71401
  - Correspondences
  1 2 3 4 5 6 7 8         4 2 2 2 4 2 2
  9                       
  5 1 7 8 4 6             2 2 2 2 4 
  2 3 9                   2 4
  >  <ForwardRxn>
  ...
  ```
* **C Routines**: `ReadReactionPatterns` in [`chemdb/rxnpatin.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/rxnpatin.c) and [`rxn/asciiread.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/rxn/asciiread.c).

#### Summary
- **SDF / `$RXN` files**: Used when importing self-contained reaction definitions containing embedded chemical structures.
- **Molecules as Input (`.lst` / ASCII files)**: Used when constructing reactions/patterns from an existing library of stored molecules and substructures.
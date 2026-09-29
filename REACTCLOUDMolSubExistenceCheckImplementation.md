Searched for "DetermineDatabaseCorrespondence"
Viewed objfindmol.c:40-180
Viewed dboperations.cmd:170-220
Viewed dboperations.cmd:1-170
Searched for "StoreCurrentMoleculeSet"
Searched for "StoreCurrentMoleculeSet"
Searched for "dbfunc.c"
Viewed dbfunc.c:1-100
Searched for "ExistenceCheck"
Viewed rxncheck.c:150-200
Viewed objfindmol.c:75-130
Searched for "DetermineObjectID"
Viewed moldb.c:1-100
Searched for "OpenWriteFileFromCurrent"

Here is the detailed implementation plan based on your preferences.

---

### Implementation Plan

#### 1. Implement Routines in [`REACTCLOUD/chemdb/objfindmol.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/objfindmol.c)
Add a core helper function `StructureExistsInDatabase` and the two command entry points:
- **`StructureExistsInDatabase(BindStructure *bind, INT classid)`**:
  - Determines bound structure set: `BIND_CURRENT_MOLECULES` when `classid == MOLECULE_DATABASE`, or `BIND_CURRENT_SUBSTRUCTURES` when `classid == SUBSTRUCTURE_DATABASE`.
  - Executes `corrset = DetermineDatabaseCorrespondence(set, classid, bind)`.
  - Opens output file via `OpenWriteFileFromCurrent("MolOutDir", "MolOutName", "Existence.out", ...)` (falling back to `stdout`).
  - Iterates over molecules in `set`, reporting index, name, and database ID (or `NOT FOUND` if ID <= 0 or `-1`) to both `stdout` and the report file.
  - Cleans up `corrset` (`FreeDataSubSet(corrset)`).
- **`MoleculeExistsInDatabase(BindStructure *bind)`**:
  - Wrapper that invokes `StructureExistsInDatabase(bind, MOLECULE_DATABASE)`.
- **`SubstructureExistsInDatabase(BindStructure *bind)`**:
  - Wrapper that invokes `StructureExistsInDatabase(bind, SUBSTRUCTURE_DATABASE)`.

#### 2. Update Header Declarations in [`REACTCLOUD/standard/chemdb.h`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/standard/chemdb.h)
Declare prototypes for the new functions:
```c
extern INT MoleculeExistsInDatabase(BindStructure *bind);
extern INT SubstructureExistsInDatabase(BindStructure *bind);
```

#### 3. Register Functions in Menu Table in [`REACTCLOUD/chemdb/dbfunc.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/dbfunc.c)
- Add entries 21 and 22 to `DBMOLECULE_FUNCTION_LIST`:
  - `{21, "MoleculeExistsInDatabase", (INT (*)(void)) MoleculeExistsInDatabase}`
  - `{22, "SubstructureExistsInDatabase", (INT (*)(void)) SubstructureExistsInDatabase}`
- Update `NUMBER_DBMOLECULE_FUNCTIONS` from `20` to `22`.

#### 4. Add Commands in [`REACTCLOUD/command/chemdb/dboperations.cmd`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/command/chemdb/dboperations.cmd)
Add the `ExistenceCheck` command inside `COMMAND Current` under both `Molecules` and `SubStructures`:
- **Under `Molecules -> Current`**:
  ```text
  COMMAND ExistenceCheck MOLEXISTENCECHECKDB
       TITLE Existence check for molecules in database
       FUNCTION MoleculeExistsInDatabase
  ENDCOMMAND
  ```
- **Under `SubStructures -> Current`**:
  ```text
  COMMAND ExistenceCheck SUBSTRUCTUREEXISTENCECHECKDB
       TITLE Existence check for substructures in database
       FUNCTION SubstructureExistsInDatabase
  ENDCOMMAND
  ```

#### 5. Compilation & Verification
- Compile backend executables (`chemdb`).
- Test existence check execution with sample input files.

---

Would you like me to proceed with implementing these changes now?
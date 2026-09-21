Viewed mechanism.c:150-250
Searched for "MECH_FILE_LIST_SUFFIX"
Searched for "ReadInListOfNamesAndProps"
Viewed aprops.c:150-220
Searched for "TransferReactionSet"
Viewed mechanism.c:300-370
Searched for ".mch"
Searched for "MechDirectory"
Viewed PrintMechanismsToFile.inp:1-17
Viewed dboperations.cmd:355-425

Based on [`ReadInMechanism`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/mechanism.c#L157-L184) in `mechanism.c` and its supporting modules, here are the required input files and their exact format:

---

### 1. Files Needed

`ReadInMechanism` opens a primary file using the configuration parameters defined in [`dboperations.cmd`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/command/chemdb/dboperations.cmd#L364-L373):

* **File Name & Path**: `<MechDirectory>/<RootMechName>.mch`
  * **`MechDirectory`**: Argument specifying the directory (defaults to `DATA` or `.`).
  * **`RootMechName`**: Argument specifying the root filename (defaults to `MASTER`).
  * **File Extension**: `.mch` (defined by macro `MECH_FILE_LIST_SUFFIX` in [`chemdb.h`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/standard/chemdb.h#L37)).
  * *Example default path:* `DATA/MASTER.mch`
* **Max Entries Limit**: Controlled by the integer argument `MechanismMaxNum` (defaults to 30).
* **Database Dependency**: The reactions listed inside the `.mch` file must already exist in the **Reaction Database** (`REACTION_DATABASE`), as `TransferReactionSet` looks up each reaction by name via `DBFindRxnSetFromString`.

---

### 2. Format of the `.mch` File

The file is parsed as a plain text ASCII list delimited by semicolons (`';'`) via [`ReadInListOfNamesAndProps`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/property/aprops.c#L174-L213).

```text
<Mechanism_Name>
<Reaction_Name_1>[; optional information]
<Reaction_Name_2>[; optional information]
...
```

* **Line 1 (First non-blank line)**: The mechanism name (e.g., `DetailedMechanismName`).
* **Subsequent Lines**: One reaction entry per line.
  * **Delimiter**: `;` separates the reaction name from any optional property string.
  * The text before `;` is taken as `prop->Name` and matched against keys in the reaction database.
  * Blank lines are ignored automatically.
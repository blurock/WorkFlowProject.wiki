
---

### What the Script Does

1. **Purges Current Records**:
   Deletes all documents under `users/{uid}/databases/ReactionPatterns/records/`.
2. **Purges Classifications**:
   Deletes all classification tree documents under `users/{uid}/classifications/database/DB-Index-PatternIDs/`.
3. **Clears Search Keys**:
   Removes stale search key index documents at `users/{uid}/searchkeys/ReactionPatterns`.
4. **Initializes Metadata & Atomic Sequence Counter**:
   - `users/{uid}/databases/ReactionPatterns/metadata/counter`:
     ```json
     {
       "nextID": 10000,
       "lastAllocatedID": 0,
       "description": "Monotonically increasing unique integer ID counter for ReactionPatterns database",
       "updatedAt": "<ISO-timestamp>"
     }
     ```
   - `users/{uid}/databases/ReactionPatterns/metadata/databaseInfo`:
     ```json
     {
       "dbName": "ReactionPatterns",
       "classificationName": "DB-Index-PatternIDs",
       "startAt": 10000,
       "description": "REACTCLOUD Reaction Patterns database with unique sequential IDs",
       "status": "INITIALIZED",
       "recordCount": 0,
       "classificationCount": 0,
       "initializedAt": "<ISO-timestamp>",
       "updatedAt": "<ISO-timestamp>"
     }
     ```
5. **Cleans Legacy Artifacts**:
   Removes any local legacy `.dbf` database files (`ReactionPatterns.dbf`).

---

### Usage

Navigate to `REACTCLOUD/programs/setup`:

```bash
cd /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup
```

#### 1. Clean Initialization Only (Wipe & Set Metadata)
```bash
./initialize_reaction_patterns.sh
```

#### 2. Initialize and Immediately Repopulate from `.lst` Files
```bash
./initialize_reaction_patterns.sh --populate
```
*(Wipes the database, resets the counter to 10000, and automatically runs `readpats.sh`)*

#### 3. Optional Flags
- `--dry-run`: View document counts and preview actions without modifying Firestore:
  ```bash
  ./initialize_reaction_patterns.sh --dry-run
  ```
- `--start-at=<id>`: Custom starting ID (default is `10000`):
  ```bash
  ./initialize_reaction_patterns.sh --start-at=10000
  ```
- `--uid=<uid>`: Target a specific user UID (defaults to `$REACT_USER_UID` or `UOqk0KtFtaXma5TGsi8Seh9RMbx1`).

---
# AI Creation of Script
```
Listed directory setup
Viewed readpats.sh:1-35
Viewed server.js:2020-2080
Viewed server.js:15-45
Ran command: `node -e 'const { Firestore } = require("@google-cloud/firestore"); const fs = new Firestore({ projectId: "blurock-database" }); fs.collection("users").limit(1).get().then(s => console.log("Success! Docs count:", s.docs.length)).catch(e => console.error("Error:", e.message));'`
Ran command: `node -e 'const { Firestore } = require("@google-cloud/firestore"); const fs = new Firestore({ projectId: "blurock-database" }); fs.collection("users/UOqk0KtFtaXma5TGsi8Seh9RMbx1/databases/ReactionPatterns/records").limit(5).get().then(s => console.log("ReactionPatterns count sample:", s.docs.length, s.docs.map(d => d.id))).catch(e => console.error(e));'`
Ran command: `node -e 'const { Firestore } = require("@google-cloud/firestore"); const fs = new Firestore({ projectId: "blurock-database" }); fs.collection("users/UOqk0KtFtaXma5TGsi8Seh9RMbx1/databases/ReactionPatterns/records").get().then(s => console.log("Total ReactionPatterns records:", s.docs.length)).catch(e => console.error(e));'`
Ran command: `node -e 'const { Firestore } = require("../../orchestrator/node_modules/@google-cloud/firestore"); console.log("Resolved Firestore successfully!");'`
Viewed server.js:2065-2095
Edited server.js
Created init_reaction_patterns.js
Created initialize_reaction_patterns.sh
Ran command: `chmod +x /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup/initialize_reaction_patterns.sh /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup/init_reaction_patterns.js`
Ran command: `/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup/initialize_reaction_patterns.sh --dry-run`
Ran command: `/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup/initialize_reaction_patterns.sh`
Ran command: `node -e 'const { Firestore } = require("../../orchestrator/node_modules/@google-cloud/firestore"); const fs = new Firestore({ projectId: "blurock-database" }); Promise.all([fs.doc("users/UOqk0KtFtaXma5TGsi8Seh9RMbx1/databases/ReactionPatterns/metadata/counter").get(), fs.doc("users/UOqk0KtFtaXma5TGsi8Seh9RMbx1/databases/ReactionPatterns/metadata/databaseInfo").get()]).then(([c, i]) => console.log("Counter:", c.data(), "\nInfo:", i.data())).catch(e => console.error(e));'`
```
I have created the initialization script to completely reset the **Reaction Patterns** database, purge existing records and classifications, and set up all required metadata.

### Files Created

1. **Master Shell Script**: [initialize_reaction_patterns.sh](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup/initialize_reaction_patterns.sh)
2. **Firestore Reset & Metadata Engine**: [init_reaction_patterns.js](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup/init_reaction_patterns.js)

***


### Verification
The script has been tested and executed against Firestore:
- **Purged**: 103 existing records and 40 classification documents.
- **Initialized**: Metadata documents and counter reset to `10000`.
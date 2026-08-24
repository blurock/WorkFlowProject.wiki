# Implementation Plan: `cJSON`-Based Structure Routines (`WriteJSON` & `ReadJSON`) in `createstructures`

This updated plan details how `createstructures` (specifically [`strout.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/createstructures/strout.c)) will generate `WriteJSON<StructureName>` and `ReadJSON<StructureName>` routines using the standard `cJSON` library to produce valid JSON objects (`{ "ID": 100, "Name": "...", "SubField": { ... }, "ArrayField": [ ... ] }`).

## Architecture & Design Overview

1. **cJSON Library Integration**:
   - Add [`cJSON.h`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/standard/cJSON.h) to `REACTCLOUD/standard/`.
   - Add [`cJSON.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/basis/cJSON.c) to `REACTCLOUD/basis/` and compile it into `libbasis.a`.

2. **Function Signatures**:
   - **`WriteJSON`**: `extern cJSON *WriteJSON<StructureName>(<StructureName> *eleptr);`
     - Returns a `cJSON *` object node (or `cJSON_CreateNull()` if `eleptr == NULL`).
     - Adds `"ID"`, `"Name"`, primitive fields, single nested structs, and array sub-structs (`cJSON_CreateArray()`) as named properties.
   - **`ReadJSON`**: `extern INT ReadJSON<StructureName>(<StructureName> *eleptr, cJSON *json_obj);`
     - Reads named properties from `json_obj` by key name (`cJSON_GetObjectItemCaseSensitive`).
     - Populates struct fields, allocates sub-structures, and iterates array items with `cJSON_ArrayForEach`.

3. **String Helpers**:
   - `extern CHAR *WriteJSON<StructureName>ToString(<StructureName> *eleptr)` helper for converting a structure directly to a formatted/unformatted JSON string.
   - `extern INT ReadJSON<StructureName>FromString(<StructureName> *eleptr, CHAR *json_str)` helper for parsing a structure directly from a JSON string.

---

## Proposed Code Changes

### Component 1: `cJSON` Foundation

#### [NEW] [`cJSON.h`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/standard/cJSON.h)
#### [NEW] [`cJSON.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/basis/cJSON.c)
#### [MODIFY] [`basis/Makefile`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/basis/Makefile)
- Add `cJSON.o` to `ALL_OBJECTS`.

---

### Component 2: `createstructures` Generator (`strout.c`)

#### [MODIFY] [`strout.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/createstructures/strout.c)

- **`OutputStaticDefinitions`**:
  Output prototypes for `cJSON`-based routines:
  ```c
  extern cJSON *WriteJSON%s(%s *eleptr);\n
  extern INT ReadJSON%s(%s *eleptr, cJSON *json_obj);\n
  extern CHAR *WriteJSON%sToString(%s *eleptr);\n
  extern INT ReadJSON%sFromString(%s *eleptr, CHAR *json_str);\n
  ```
- **`OutputWriteJSONRoutine`**:
  Outputs C function generating a `cJSON *` object:
  - `obj = cJSON_CreateObject();`
  - `cJSON_AddNumberToObject(obj, "ID", eleptr->ID);`
  - `cJSON_AddStringToObject(obj, "Name", eleptr->Name);`
  - Single sub-structs: `cJSON_AddItemToObject(obj, "ElementName", WriteJSONTypeName(eleptr->ElementName));`
  - Array sub-structs:
    ```c
    if(eleptr->ElementName != 0) {
        arr = cJSON_CreateArray();
        ptrElementName = eleptr->ElementName;
        LOOPi(eleptr->ArrayName)
            cJSON_AddItemToArray(arr, WriteJSONTypeName(ptrElementName++));
        cJSON_AddItemToObject(obj, "ElementName", arr);
    }
    ```
- **`OutputReadJSONRoutine`**:
  Outputs C function parsing from `cJSON *json_obj`:
  - `item = cJSON_GetObjectItemCaseSensitive(json_obj, "ID");`
  - `item = cJSON_GetObjectItemCaseSensitive(json_obj, "Name");`
  - Single sub-structs: `item = cJSON_GetObjectItemCaseSensitive(json_obj, "ElementName");` -> `ReadJSONTypeName(...)`
  - Array sub-structs: `cJSON_ArrayForEach(arr_item, item)` -> `ReadJSONTypeName(ptrElementName++, arr_item);`

---

## Verification Plan

### Automated Tests
1. Recompile `createstructures` using `make createstructures`.
2. Run `make structs` to generate all `.h` and `.c` files across all modules with `cJSON` structures.
3. Run `make library chemdb` to verify complete, clean compilation.

### Manual Verification
1. Test `WriteJSONMoleculeInfoToString` and `ReadJSONMoleculeInfoFromString` in `moldb.c` to confirm valid JSON output:
   ```json
   {
     "ID": 2,
     "Name": "2,2-dimethylbutane",
     "Molfile": { ... }
   }
   ```

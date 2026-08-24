# Implementation Plan: Add JSON Routines (`WriteJSON` & `ReadJSON`) to `createstructures`

This plan details the changes to `createstructures` (specifically [`strout.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/createstructures/strout.c) and [`strmas.h`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/standard/strmas.h)) to generate `WriteJSON<StructureName>` and `ReadJSON<StructureName>` routines from structure template (`*.def`) files, as specified in [`JSONRoutinesForStructures.md`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/createstructures/JSONRoutinesForStructures.md).

## Agreed Design Decisions

1. **Function Signatures**:
   - **`WriteJSON`**: `extern void WriteJSON<StructureName>(<StructureName> *eleptr, CHAR **json_output);`
     - Uses `CHAR **json_output` (pointer to string buffer pointer) so that as content is appended to the JSON string, the target pointer can advance.
   - **`ReadJSON`**: `extern INT ReadJSON<StructureName>(<StructureName> *eleptr, CHAR **json_input);`
     - Uses `CHAR **json_input` (pointer to input JSON string pointer) so that the scanner/parser advances past read JSON tokens.
2. **Primitive Types JSON Handling**:
   - `OutputTypeDefinitions` in [`strout.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/createstructures/strout.c) will generate `#define WriteJSON<TypeName>` and `#define ReadJSON<TypeName>` macros for simple primitive types (`INT`, `FLOAT`, `CHAR`, `BYTE`, `FILE`, `FUNCTION`).
   - Primitives convert numeric values and values to/from string representation.

---

## Proposed Changes

### `createstructures` Generator Module

#### [MODIFY] [`strout.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/createstructures/strout.c)

- **Declare static helper functions**:
  - `static void OutputWriteJSONRoutine(StructureSet *set, FILE *file);`
  - `static void OutputReadJSONRoutine(StructureSet *set, FILE *file);`
- **Update `OutputStaticDefinitions`**:
  - Add extern function prototype declarations to generated `.h` files:
    ```c
    extern void WriteJSON%s(%s *eleptr, CHAR **json_output);\n
    extern INT ReadJSON%s(%s *eleptr, CHAR **json_input);\n
    ```
- **Update `OutputStructureSetdotC`**:
  - Add calls to `OutputWriteJSONRoutine(set, file);` and `OutputReadJSONRoutine(set, file);`.
- **Implement `OutputWriteJSONRoutine`**:
  - Modeled on `OutputWriteBinRoutine(set, file)`.
  - Output checks for NULL pointer (`if(eleptr == 0)`).
  - Output field serializations for `ID` and `Name` using `WriteJSONINT(&(eleptr->ID), json_output);` and `WriteJSONNAME(&(eleptr->Name), json_output);`.
  - Output primitive field serializations (`WriteJSON<TypeName>(&(eleptr->ElementName), json_output);`).
  - Output recursive struct calls for non-pointer and single-pointer nested structs (`WriteJSON<TypeName>(eleptr->ElementName, json_output);`).
  - Output loop iterations over array pointer struct fields (`LOOPi(eleptr->ArrayName) WriteJSON<TypeName>(ptrElementName++, json_output);`).
- **Implement `OutputReadJSONRoutine`**:
  - Modeled on `OutputReadBinRoutine(set, file)`.
  - Output ID and Name deserialization (`ReadJSONINT(&(eleptr->ID), json_input);`, `ReadJSONNAME(&(eleptr->Name), json_input);`) and `NO_STRUCTURE_CODE` checks.
  - Output allocations and deserialization for non-pointer, single-pointer, and array-pointer nested structures (`ReadJSON<TypeName>(...)`).
- **Update `OutputTypeDefinitions`**:
  - Generate `#define WriteJSON<TypeName>` and `#define ReadJSON<TypeName>` macro definitions for primitive types.

---

## Verification Plan

### Automated Tests
- Build `createstructures` using `make` in `/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/createstructures`.
- Execute `createstructures chemdb Str` in `/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD` to test generation of `.h` and `.c` files in `genh/chemdb/` and `genc/chemdb/`.
- Run `make` to compile `createstructures` and verify clean build with no warnings/errors.

### Manual Verification
- Inspect generated `genc/chemdb/mech.c` and `genh/chemdb/mech.h` to confirm that `WriteJSONDetailedMechanism` and `ReadJSONDetailedMechanism` match the required signature and logic.

# Walkthrough: JSON Routines (`WriteJSON` & `ReadJSON`) in `createstructures`

We have updated the `createstructures` executable to generate `WriteJSON<StructureName>` and `ReadJSON<StructureName>` functions when processing structure template (`*.def`) files, as requested in [`JSONRoutinesForStructures.md`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/createstructures/JSONRoutinesForStructures.md).

## Changes Made

### [`strout.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/createstructures/strout.c)

1. **Declared & Implemented Generator Functions**:
   - `OutputWriteJSONRoutine(StructureSet *set, FILE *file)`: Outputs `WriteJSON<StructureName>(<StructureName> *eleptr, CHAR **json_output)` to `.c` files.
   - `OutputReadJSONRoutine(StructureSet *set, FILE *file)`: Outputs `ReadJSON<StructureName>(<StructureName> *eleptr, CHAR **json_input)` to `.c` files.
2. **Updated Header Prototypes Generator (`OutputStaticDefinitions`)**:
   - Outputs `extern void WriteJSON<StructureName>(<StructureName> *eleptr, CHAR **json_output);`
   - Outputs `extern INT ReadJSON<StructureName>(<StructureName> *eleptr, CHAR **json_input);`
3. **Updated Top-Level C File Generator (`OutputStructureSetdotC`)**:
   - Added calls to `OutputWriteJSONRoutine` and `OutputReadJSONRoutine`.
4. **Updated Simple Type Macro Generator (`OutputTypeDefinitions`)**:
   - Added generation of `#define WriteJSON<TypeName>` and `#define ReadJSON<TypeName>` for simple primitive types (`INT`, `FLOAT`, `CHAR`, `BYTE`, `FILE`, `FUNCTION`).

---

## Verification Results

### 1. Build Verification
Ran `CCROOT=/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD make createstructures` in `/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/createstructures`:
- Successfully compiled `strout.c`.
- Built binary `createstructures` and installed it to `./bin/createstructures`.

### 2. Code Generation Test
Executed `./bin/createstructures chemdb Str` in `/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD`:
- Generated `.h` files in `genh/chemdb/` (e.g. [`mech.h`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/genh/chemdb/mech.h)).
- Generated `.c` files in `genc/chemdb/` (e.g. [`mech.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/genc/chemdb/mech.c)).

### Generated Output Samples

#### Generated Header Prototype ([`genh/chemdb/mech.h`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/genh/chemdb/mech.h#L86-L87))
```c
extern void WriteJSONMechanismReaction(MechanismReaction *eleptr, CHAR **json_output);
extern INT ReadJSONMechanismReaction(MechanismReaction *eleptr, CHAR **json_input);
```

#### Generated Implementation ([`genc/chemdb/mech.c`](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/genc/chemdb/mech.c#L1687-L1735))
```c
extern void WriteJSONDetailedMechanism(DetailedMechanism *eleptr, CHAR **json_output)
{
     if(eleptr == 0)
           {
           WriteJSONINT(&(NoStructureCode),json_output);
           return;
           }
     WriteJSONINT(&(eleptr->ID),json_output);
     WriteJSONNAME(&(eleptr->Name),json_output);

     WriteJSONMechanismReactionSet(eleptr->RxnSet,json_output);
     WriteJSONMechanismMoleculeSet(eleptr->MolSet,json_output);
     WriteJSONMoleculeSet(eleptr->Molecules,json_output);
     WriteJSONReactionSet(eleptr->Reactions,json_output);
     WriteJSONSetOfPropertyValues(eleptr->Values,json_output);
}

extern INT ReadJSONDetailedMechanism(DetailedMechanism *eleptr,CHAR **json_input)
     {
     ReadJSONINT(&(eleptr->ID),json_input);
     if(eleptr->ID == NO_STRUCTURE_CODE)
            {
             return(NO_STRUCTURE_CODE);
            }
     ReadJSONNAME(&(eleptr->Name),json_input);

     eleptr->RxnSet = AllocateMechanismReactionSet;
     if(ReadJSONMechanismReactionSet(eleptr->RxnSet,json_input) == NO_STRUCTURE_CODE)
           {
           Free(eleptr->RxnSet);
           eleptr->RxnSet = 0;
           }
     ...
     return(STRUCTURE_READ);
     }
```

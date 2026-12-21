```
Analyzed molprp.c:L140-280
Ran search Benson commands in REACTCLOUD
Ran find Benson and thermo data files
Ran search Benson support in ANALYSISCLOUD
Canceled find molecule Benson property readers in REACTCLOUD
Ran find Benson table readers in ANALYSISCLOUD
Ran find sample Benson and property input files
Analyzed molprp.c:L1-120
Analyzed Benson0.inp:L1-120
Analyzed Benson1.inp:L1-19
Analyzed MoleculeBensonClass.inp:L1-12
Analyzed MolThermo.inp:L1-36
Analyzed BensonStandard.lst:L1-4
Analyzed TableA.1.ben:L1-48
Canceled locate REACTCLOUD Benson parsers and commands
Ran locate ANALYSISCLOUD BensonThermo class and .prg commands
Analyzed BensonStandard.trn:L1-11
Analyzed Table2.14.ben:L1-35
Analyzed ThermoProps.cc:L4025-4130
Analyzed ThermoProps.cc:L4430-4540
Analyzed Chemkin.cc:L268-345
Analyzed asciiprp.c:L1-160
Ran trace FillInThermoValues and command registrations
Analyzed ben2ndorder.c:L140-315
Analyzed molprp.c:L115-160
Analyzed dbfunc.c:L55-150
Analyzed ThermoTables.cc:L90-230
Ran check chemdb command definitions for Benson input
Ran find chemdb command menu files and .mol files
Canceled check command menu and ASCII molecule parser in REACTCLOUD
Ran check BensonTable and BensonBaseTableObject parser lines
Analyzed PolyClass.inp:L1-87
Analyzed tables.cmd:L1-81
Analyzed dboperations.cmd:L1-120
Analyzed Thermo1.mol:L1-80
Analyzed C1HO.mol:L1-15
Analyzed BensonClass.inp:L1-12
Analyzed dboperations.cmd:L121-260
Analyzed asciiprp.c:L160-290
Analyzed C1HO-names.mol:L1-11
Analyzed ThermoTables.cc:L890-990
Analyzed dboperations.cmd:L340-487
Analyzed ben2ndorder.c:L1-145
Ran locate ReadInASCIIMolecules and property parser
Ran check BensonBaseTableObject stream operator in ANALYSISCLOUD
Analyzed asciimol.c:L1-166
Analyzed ThermoTables.cc:L1290-1375
Analyzed cyclohexanes-ComputedFromBenson.thm
Used tool: read_file
Canceled verify property parser syntax and suffixes
Analyzed bensontables.c:L455-550
Canceled search sample BensonThermodynamics property files
Ran list REACTCLOUD property source files
Used tool: read_file
Analyzed aprops.c:L1-140
Ran check file suffixes in REACTCLOUD headers · Exited with code 2
Checked task Verify property parser syntax and suffixes
Checked task Search sample BensonThermodynamics property files
Killed task Verify property parser syntax and suffixes
Killed task Search sample BensonThermodynamics property files
Killed task Find molecule Benson property readers in REACTCLOUD
Killed task Locate REACTCLOUD Benson parsers and commands
Killed task Check command menu and ASCII molecule parser in REACTCLOUD
Ran read exact suffixes and gap character macros
Analyzed Chemkin.cc:L580-630

Across **REACTCLOUD** (`chemdb`) and **ANALYSISCLOUD** (`Reaction.exe`), there are **two distinct kinds** of Benson table inputs: **per-molecule Benson thermodynamic values** (which you currently have open in [molprp.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/molprops/molprp.c#L133-L176)) and **2nd-order Benson group additivity tables**. Here are the exact entry points, commands, and file formats verified directly from the source.
```
---

### 1. REACTCLOUD (`chemdb`): Per-Molecule Benson Values (`BensonThermodynamics`)

In [molprp.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/molprops/molprp.c#L133-L176), per-molecule Benson thermodynamics are registered as property type **`BensonThermodynamics`** and parsed by `TranslatePropBensonSecondThermoTable` → `FillInThermoValues()` in [ben2ndorder.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/molprops/ben2ndorder.c#L280-L307).

#### Value String Format (parsed by `FillInThermoValues`)
A single whitespace-separated line of **up to 9 floats**:
```text
<HeatOfFormation> <Entropy> <Cp1> <Cp2> <Cp3> <Cp4> <Cp5> <Cp6> <Cp7>
```
- **`HeatOfFormation`**: input in **kcal/mol** (*note:* `FillInThermoValues` multiplies this by `1000.0` internally to store in cal/mol).
- **`Entropy`**: standard entropy at 298 K in **cal/(mol·K)**.
- **`Cp1`..`Cp7`**: up to **7 heat capacity values** in **cal/(mol·K)** (standard Benson temperatures: 300, 400, 500, 600, 800, 1000, 1500 K).

#### Two Ways to Read Per-Molecule Benson Values into `chemdb`

**(A) ASCII Molecule Property File (`<DBDataMolRoot>.lst`)**
- **Commands** ([dboperations.cmd](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/command/chemdb/dboperations.cmd#L102-L119), [asciiprp.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/chemdb/asciiprp.c#L53-L124)):
  ```text
  DbaseOps Molecules Current ASCII     # calls ReadInASCIISetOfMoleculeProps()
  DbaseOps Molecules Current Store     # calls StoreCurrentMoleculeSet()
  ```
  - Arguments: `MolDirectory`, `DBDataMolRoot` (reads `<MolDirectory>/<DBDataMolRoot>.lst` via `MOL_FILE_LIST_SUFFIX = "lst"`), `ASCIIMoleculeMaxNum`.
  - Molecules named in the file are looked up in the Molecules DB first (`MoleculesFromDatabase`), then properties are attached (`FillInMoleculePropertyValues`).
- **Exact `.lst` File Format** ([asciimol.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/molprops/asciimol.c#L94-L133), [aprops.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/property/aprops.c#L99-L134)):
  ```text
  1 MyBensonSet
  ethane
  - BensonThermodynamics -20.23 54.67 12.58 15.68 18.66 21.35 25.83 29.33 35.10
  $$$$
  propane
  - BensonThermodynamics -24.82 64.51 17.57 22.54 27.04 30.88 37.08 41.83 49.60
  $$$$
  ```
  - Line 1: `<integer_id> <set_name>`
  - Each molecule block: `<molecule_name>`, followed by one or more property lines starting with `- <PropertyName> <value>`, terminated by `$$$$` (or the next non-`-` molecule line).

**(B) Embedded Inside an SDF File (`.sdf`)**
- **Commands** ([dboperations.cmd](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/command/chemdb/dboperations.cmd#L44-L47)):
  ```text
  DbaseOps Molecules MolFiles InsertSDF   # calls DBReadSDFMolecules()
  ```
- **Exact SDF Property Tag** ([aprops.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/property/aprops.c#L24-L56) strips the first 4 chars `>  <` and trailing `>`):
  ```text
  >  <BensonThermodynamics>
  -20.23 54.67 12.58 15.68 18.66 21.35 25.83 29.33 35.10

  $$$$
  ```

---

### 2. REACTCLOUD (`chemdb`): 2nd-Order Benson Group Additivity Tables (`.ben` / `.trn` / `.lst`)

If you are loading the **group-contribution lookup tables** used to *calculate* Benson thermodynamics from a molecular graph (e.g., [TableA.1.ben](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/tables/TableA.1.ben), [Table2.14.ben](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/tables/Table2.14.ben), [BensonStandard.trn](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/tables/BensonStandard.trn)):

- **Commands** ([tables.cmd](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/command/molprops/tables.cmd#L30-L78) & [dboperations.cmd](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/command/chemdb/dboperations.cmd#L344-L375)):
  1. Read atom-symbol → valence translation file (`<TranslationDataBensonRoot>.trn`):
     ```text
     Tables Benson AtomTranslation Read      # ReadInBensonTranslationTables
     ```
  2. Read a single 2nd-order table (`<TablesDataBensonRoot>.ben`):
     ```text
     Tables Benson BensonTables Read         # BindReadIn2ndOrdBensonTable
     ```
  3. Store tables into the `BensonTables` DB, or load a list of stored tables from `<TablesDataBensonRoot>.lst` ([BensonStandard.lst](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/tables/BensonStandard.lst)):
     ```text
     DbaseOps BensonTables Store             # StoreCurrentBensonTables
     DbaseOps BensonTables ReadList          # ReadBensonTablesFromList
     Tables Benson BensonTrees Organize      # SetUpSecondOrderTable
     DbaseOps BensonTree Store               # StoreCurrentBensonTree
     ```
- **Exact `.ben` Format** ([ben2ndorder.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/molprops/ben2ndorder.c#L83-L266)):
  - Line 1: Table Title (e.g. `TableA.1`)
  - Line 2: Reference string (e.g. `Thermochemical Kinetics (1976)`)
  - Following non-blank lines (fixed column boundary at **column 25** — `line + 25` is passed to `FillInThermoValues`!):
    - **Cols 1–25**: `<CenterAtom> - <Atom1> <Mult1> <Atom2> <Mult2> ...` (padded to 25 chars)
    - **Cols 26+**: `<Hf (kcal/mol)> <S (cal/mol·K)> <Cp1> ... <Cp7>`
  ```text
  TableA.1
  Thermochemical Kinetics (1976)
  C  - C  1 H  3              -10.20  30.41   6.19   7.84   9.40  10.79  13.02  14.77  17.58
  C  - C  2 H  2               -4.93   9.42   5.50   6.95   8.25   9.35  11.07  12.34  14.20
  ```
- **Exact `.trn` Format** ([BensonStandard.trn](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/tables/BensonStandard.trn)):
  ```text
  Atom Translation Table
  CD  6003012
  C   6003004
  H   1003001
  ```

---

### 3. ANALYSISCLOUD (`Reaction.exe`): Per-Molecule Benson Tables

In `ANALYSISCLOUD/REACTION`, molecule-level Benson tables are read into workspace `.save` Instances in **two ways**:

#### (A) Standard `Read` Command (`RxnDataBensonThermo` / `DataType: BensonThermo`) — Recommended
This is the native `Reaction.exe` instance-attribute mechanism ([ThermoProps.cc](file:///Users/edwardblurock/git/WorkFlowProject/ANALYSISCLOUD/REACTION/ThermoProps/src/ThermoProps/ThermoProps.cc#L4032-L4094), `RxnBensonThermoClass::Read` at lines [4494-4499](file:///Users/edwardblurock/git/WorkFlowProject/ANALYSISCLOUD/REACTION/ThermoProps/src/ThermoProps/ThermoProps.cc#L4494-L4499)).

- **Command** (run in `.prg` script or via `./run_analysis_cli.sh`, see [Test.sh](file:///Users/edwardblurock/git/WorkFlowProject/ANALYSISCLOUD/REACTION/ThermoProps/examples/ThermoProps/Test.sh)):
  ```text
  Read <ClassFile.inp> <InstanceDataFile.inp> 0
  ```
- **1. Class Definition File** (see [MoleculeBensonClass.inp](file:///Users/edwardblurock/git/WorkFlowProject/ANALYSISCLOUD/REACTION/data/mol/inputs/MoleculeBensonClass.inp)):
  Declares the temperature grid (count `N` followed by `N` temperatures in K) and maps the attribute name `Benson` to `StandardBenson`:
  ```text
  ObjectClasses:
  DataType: BensonThermo The standard benson thermo class
  StandardBenson
  6 200 300 400 500 800 1000
  END
  ClassNamePairs:
  END
  ObjectClasses:
  END
  ClassNamePairs:
  Benson StandardBenson
  END
  ```
- **2. Instance Data File** (see [Benson1.inp](file:///Users/edwardblurock/git/WorkFlowProject/ANALYSISCLOUD/REACTION/data/mol/benson/Benson1.inp)):
  For each molecule instance, `RxnDataBensonThermo::Read` reads **in order**:
  `<StandardEnthalpy> <StandardEntropy> <Cp_1> <Cp_2> ... <Cp_N>` (where `N` matches the temperature count in `StandardBenson`; missing $C_p$ entries may be written as `*` (`GAP_FILL_CHAR`) and are automatically interpolated via `FillHeatCapacityGaps`):
  ```text
  BensonThermodynamics  ==== A set of benson thermo constants ====
  Attributes:
  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Instance: 22 ethylperoxy ethylperoxy molecule
   -1.68E+05    0.0
   -2.272E+01  1.542E+02 -1.644E+02  8.578E+01 -2.187E+01  2.177E+00
  %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
  Instance: 26 C2H5OH C2H5OH molecule
   -2.35E+05  282.4
   -2.272E+01  1.542E+02 -1.644E+02  8.578E+01 -2.187E+01  2.177E+00
  END
  ```
  *(Note: [Benson0.inp](file:///Users/edwardblurock/git/WorkFlowProject/ANALYSISCLOUD/REACTION/data/mol/benson/Benson0.inp) has an extra literature reference line + leading `6` because it was written for `PolynomialCp` (`StandardPolynomialCp`), whereas `BensonThermo` (`RxnDataBensonThermo`) uses the exact format shown in `Benson1.inp`.)*

#### (B) Legacy `Chemkin` Module Standalone Benson Table (`BensonBaseTableObject`)
In [Chemkin.cc](file:///Users/edwardblurock/git/WorkFlowProject/ANALYSISCLOUD/REACTION/Chemkin/src/Chemkin/Chemkin.cc#L281-L345) (`ReadInAsBensonThermo`) and [ThermoTables.cc](file:///Users/edwardblurock/git/WorkFlowProject/ANALYSISCLOUD/REACTION/ThermoTables/src/ThermoTables/ThermoTables.cc#L902-L923), `ChemkinSystemBase` can also read a flat Benson table file and convert each row to CHEMKIN polynomials:
- **Command**: `ReadThermo <rootname> Benson` (calls `ReadInAsBensonThermo(rootname)`).
- **Exact Flat Table Format** ([ThermoTables.cc](file:///Users/edwardblurock/git/WorkFlowProject/ANALYSISCLOUD/REACTION/ThermoTables/src/ThermoTables/ThermoTables.cc#L1307-L1367)):
  - **Line 1 (header)**: 3 ignored label tokens (e.g. `Species H298 S298`), followed by the whitespace-separated temperature grid (`300 400 500 600 800 1000 1500`).
  - **Each subsequent non-blank line**: `<FormulaDescriptor> <StandardEnthalpy> <StandardEntropy> <Cp_1> ... <Cp_N>` (using `*` for missing $C_p$ gaps), ending at a blank line.

---

If you want to expose reading per-molecule Benson tables or `.ben` group tables directly through the **REACTInterface** UI (e.g., via *Read, Check and Store* or *Import Native AnalysisSuite Files*), let me know which format you plan to upload and I can wire it up cleanly.
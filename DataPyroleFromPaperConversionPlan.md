# Plan: Converting `ef0c03874_si_002.pdf` (Tables S1 & S2) to REACT `.sdf`, `.corrs`, and Benson Files via Ketcher

## 1. Direct Answers to Your Questions

1. **Can we use a Ketcher call to convert SMILES → REACT-compatible `.sdf`?**
   - **Yes — directly and deterministically.** Ketcher's own cheminformatics engine (`indigo-ketcher` WebAssembly, already installed in this repo at `ketcher/node_modules/indigo-ketcher/indigo-ketcher-norender.js`) can be invoked directly from Node.js without even spinning up a headless browser.
   - Verified live against `C1=CNC=C1` (Pyrrole) and `[CH2]C#N` (Cyano methyl radical):
     - `indigo.layout(smiles, 'molfile', opts)` generates clean 2D V2000 coordinates.
     - `indigo.convert_explicit_hydrogens(mol, 'unfold', 'molfile', opts)` unfolds all **explicit hydrogens** (required by `REACTCLOUD`).
2. **Can we get the molecular formula from Ketcher as well?**
   - **Yes.** `indigo.calculate(mol, opts, new indigo.VectorInt())` returns JSON including `"gross-formula"` (e.g. `"C4 H5 N"` → `C4H5N`) and `"molecular-weight"`.
   - Even better: we will use the Ketcher-computed formula to **cross-check every SMILES against its Model name / Table S1 species** so any SMILES typos in the Supporting Information are caught automatically!

---

## 2. Critical REACTCLOUD Compatibility Post-Processing (Verified in `molread.c`)

Raw V2000 output from Ketcher/Indigo needs **three small deterministic fixups** so `chemdb` (`ReadSDFMol` in [molread.c](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/molprops/molread.c#L594-L693)) parses every molecule and radical cleanly:

| Field | Raw Indigo V2000 Output | Required by REACT `chemdb` (`molread.c`) | Planned Fixup |
|---|---|---|---|
| **Line 1 (ID)** | Blank line | Must be a non-empty integer ID (`if (strlen(line) == 0) return ERROR`) | Write sequential integer ID (`1`, `2`, ..., `33`) |
| **Line 3 (Molecule Name)** | Blank line | Single whitespace-free token (`IsolateNextWord(..., BLANK)`) | Write sanitized `Species Name` (spaces → `-`, e.g. `Pyrrolyl-radical`) |
| **Radicals** | `M  RAD  1   1   2` only (col 37–39 = `0`) | `ReadMFAtom` reads **cols 37–39** (`charge == 4` → `Radical = 1`); ignores `M  RAD` | Mirror every `M  RAD` doublet into **col 37–39 = `4`** while keeping `M  RAD` so both `chemdb` and Ketcher/RDKit read radicals identically |
| **Record Terminator** | `M  END` | `$$$$` between records for multi-molecule `.sdf` | Append `$$$$` after `M  END` |

---

## 3. Planned Output Files (33 Species from Tables S1 & S2)

All generated files can be written to a clean directory such as `REACTCLOUD/data/mol/pyrrole/` (or any output path you prefer) via a reproducible script `REACTCLOUD/orchestrator/scripts/convert-pyrrole-si.js`:

### A. `<root>.sdf` — REACTCLOUD V2000 Structure File
- Contains all 33 species with explicit hydrogens, 2D coordinates from Ketcher/Indigo, sequential integer ID on Line 1, sanitized Species Name on Line 3, `col 37–39 = 4` + `M  RAD` for radicals, and `$$$$` separators.
- Optionally, we can also emit `<root>-enriched.sdf` (including `> <AlternativeNames>` with `CHEMKIN <ModelName>`, `Formula <GrossFormula>`, and `SMILES <smiles>`) for direct single-file upload via **Read, Check and Store**.

### B. `<root>.corrs` (plus `<root>-names.lst`) — Molecule ↔ CHEMKIN Name Correspondence File
- **`<root>.corrs`** matching REACTCLOUD's exact `.corrs` format (e.g., [octane-HighTemperatureRadical.corrs](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/mechanisms/generated/octane-HighTemperatureRadical.corrs)):
  ```text
  Pyrrole   C4H5N
  Pyrrolenine   PYRLNE
  Cis-crotonitrile   C-C3H5CN
  Trans-crotonitrile   T-C3H5CN
  ...
  Isocyanate-radical   NCO
  ```
- **`<root>-names.lst`** (optional bonus for direct `chemdb` `DbaseOps Molecules Current ASCII` import, attaching `CHEMKIN`, `Formula`, and `SMILES` as `AlternativeNames`!):
  ```text
  1 PyrroleSI
  Pyrrole
  - AlternativeNames CHEMKIN C4H5N
  - AlternativeNames Formula C4H5N
  - AlternativeNames SMILES C1=CNC=C1
  $$$$
  ```

### C. Benson Thermodynamics File (from Table S1)
Table S1 reports $\Delta H_f(298\text{ K})$ [kcal/mol], $S(298\text{ K})$ [cal/(mol·K)], and **7 $C_p(T)$ values at 300, 400, 500, 600, 800, 1000, 1500 K** [cal/(mol·K)] — an **exact match** to both REACTCLOUD's `BensonThermodynamics` (`FillInThermoValues`) and ANALYSISCLOUD's `RxnDataBensonThermo`!

We can output whichever format(s) you need (or all three cleanly):
1. **REACTCLOUD ASCII Molecule Property file (`<root>-benson.lst`)** — directly readable by `DbaseOps Molecules Current ASCII`:
   ```text
   1 PyrroleBenson
   Pyrrole
   - BensonThermodynamics 25.3 64.6 17.1 23.1 27.9 31.8 37.5 41.4 47.2
   $$$$
   ```
   *(Note: `FillInThermoValues` reads $\Delta H_f$ in kcal/mol and multiplies by `1000.0` internally, while $S$ and $C_p$ stay in cal/(mol·K).)*
2. **ANALYSISCLOUD `Reaction.exe` Instance + Class files (`<root>-benson-class.inp` & `<root>-benson.inp`)** — directly readable by `Read <class.inp> <data.inp> 0` (`DataType: BensonThermo` with temperature grid `7 300 400 500 600 800 1000 1500`).
3. **Flat Benson Table (`<root>-benson.ben` / `.tbl`)** — compatible with `ChemkinSystemBase::ReadInAsBensonThermo` (`Species H298 S298 300 400 500 600 800 1000 1500` header followed by one species per row).

---

## 4. Data Quality Audit Findings in `ef0c03874_si_002.pdf` (Important!)

While inspecting Tables S1 and S2 page by page, several discrepancies in the published SI jumped out that we should decide how to handle **before** generating the files:

1. **Table S1 vs. Table S2 Name Mapping (3 species)**:
   - Table S1 lists `Pyrrole`, `Pyrrolenine`, `Pyrrolyl` under its Species column, while Table S2 gives their Model names as `C4H5N`, `PYRLNE`, `PYRLYL`. Our script will map these 3 explicitly so all 33 rows join 1:1.
2. **Table S2 Printed SMILES Typos / Duplicates (4 pairs/entries)**:
   - **`Allyloxy cyanide` (`C4H4NO`)**: Table S2 prints SMILES `[CH2]C=CC#N`, which has **no oxygen atom** (formula `C4H4N`, missing `O`!). Should we flag/keep as-is or correct the SMILES?
   - **`Cyano propen-4yl radical` (`C-C3H4CN`)** and **`Cyano allyl radical` (`A-C3H4CN`)**: Both rows print the identical SMILES `[CH]=CCC#N` (likely one of them should be `[CH2]C=CC#N` or `C=C[CH]C#N` — notice `[CH2]C=CC#N` accidentally shifted down one row into `Allyloxy cyanide`!).
   - **`Cis-crotonitrile` (`C-C3H5CN`)** and **`Trans-crotonitrile` (`T-C3H5CN`)**: Both print `CC=CC#N` without E/Z stereochemistry (`C/C=C\C#N` vs. `C/C=C/C#N`). Note that REACT's graph isomorphism is connectivity-based (ignores cis/trans), so storing both in the same Molecules DB will flag them as graph isomers unless handled carefully.
   - **Multi-radical / unusual valence species** (`HCCN` = `[CH]=C=[N]`, `C2N` = `[C]#C[N]`, `NCCO` = `O=C=C=[N]`): We will verify how Indigo assigns `M  RAD` / multiplicity for each and report any non-doublet radicals (triplet/carbene) clearly in the conversion summary table.
3. **Table S1 Parenthetical Enthalpies (ATcT values)**:
   - Some species in Table S1 list two enthalpies, e.g., `CH2CN: 62.9 (62.3)` and `C2N: 173.4 (164.9)` (the top number is the model's NASA value; the number in parentheses is the ATcT 1.122o reference). Default plan: use the **primary (top) model value** unless you prefer ATcT values.
4. **Sanitizing Species Names**:
   - Table S2 Species Names contain spaces (e.g., `Pyrrolyl radical`, `Cyano propen-2yl radical`, `Acrilonitrile`). Since `chemdb` tokenizes names on whitespace, we should replace spaces with hyphens (`-`) — e.g. `Pyrrolyl-radical`, `Cyano-propen-2yl-radical` (and optionally lowercase or preserve capitalization, plus keep or fix `Acrilonitrile` → `Acrylonitrile`).

---

## 5. Questions to Confirm Before Running the Conversion

1. **Output location & root name**: Should we write the generated files to `REACTCLOUD/data/mol/pyrrole/` with root name `pyrrole` (`pyrrole.sdf`, `pyrrole.corrs`, `pyrrole-names.lst`, `pyrrole-benson.lst`, and AnalysisSuite `pyrrole-benson.inp` + `pyrrole-benson-class.inp`)?
2. **SI SMILES typos (`Allyloxy cyanide` / `C-C3H4CN` / `A-C3H4CN` / cis-trans)**: Should we generate directly from the printed SMILES first (logging the formula mismatch warnings) OR fix the obvious shifted-row SMILES for `Cyano allyl radical` (`[CH2]C=CC#N` or `C=C[CH]C#N`) and ask you for the exact intended structure of `C4H4NO`?
3. **Species naming convention**: Spaces → hyphens with lowercase (e.g., `pyrrolyl-radical`, matching REACTCLOUD's existing molecules like `methyl-radical`, `ethyl-radical`) or preserve Title Case (`Pyrrolyl-radical`)?
4. **Benson file formats**: Generate **both** the REACTCLOUD `<root>-benson.lst` AND the AnalysisSuite `<root>-benson.inp` + `<root>-benson-class.inp` (using the primary top-line $\Delta H_f$ values from Table S1)?

```
# Pyrrole SI Conversion Report (Tables S1 & S2 → REACTCLOUD & AnalysisSuite)

- **Source PDF:** `ef0c03874_si_002.pdf` (Pelucchi et al., Pyrolysis and combustion chemistry of pyrrole)
- **Engine:** Ketcher Indigo WASM (`indigo-ketcher-norender.js`) with explicit hydrogens + `chemdb` V2000 radical patching (`cols 37–39 = 4` + `M  RAD`)
- **Total Species Converted:** 33

## Generated Files (`REACTCLOUD/data/mol/pyrrole/`)

| File | Purpose |
|---|---|
| `pyrrole.sdf` | Clean REACTCLOUD `chemdb` V2000 SDF (explicit H, integer ID on line 1, lowercase-dash name on line 3, col 37–39 = `4` + `M  RAD`) |
| `pyrrole-enriched.sdf` | V2000 SDF with `> <AlternativeNames>` (`CHEMKIN`, `Formula`, `SMILES`) and `> <BensonThermodynamics>` blocks |
| `pyrrole.corrs` | Molecule-name ↔ CHEMKIN model-name correspondence file |
| `pyrrole-names.lst` / `.mol` | REACTCLOUD `DbaseOps Molecules Current ASCII` alternative names (`CHEMKIN`, `Formula`, `SMILES`) |
| `pyrrole-benson.lst` / `.mol` | REACTCLOUD `DbaseOps Molecules Current ASCII` per-molecule `BensonThermodynamics` (`Hf[kcal/mol] S[cal/mol/K] Cp[300..1500K]`) |
| `pyrrole-benson-class.inp` | AnalysisSuite `Reaction.exe` `BensonThermo` class file (`7 300 400 500 600 800 1000 1500`) |
| `pyrrole-benson.inp` | AnalysisSuite `Reaction.exe` `BensonThermo` instance data file (`Read pyrrole-benson-class.inp pyrrole-benson.inp 0`) |

## Audit Warnings & Chemistry Notes

- ⚠️ ID 25 (cyanomethylidyne / C2N): Non-doublet radical multiplicity detected from SMILES '[C]#C[N]' (#1:doublet, #3:singlet).

## Complete 33-Species Verification Table

| ID | Molecule Name | CHEMKIN | SMILES | Indigo Formula | MW | Atoms/Bonds | Radical State | ΔHf (298K) | S (298K) | Notes |
|---:|---|---|---|---|---:|---|---|---:|---:|---|
| 1 | `pyrrole` | `C4H5N` | `C1=CNC=C1` | **C4H5N** | 67.091 | 10/10 | closed-shell | 25.3 | 64.6 | CBS-QB3 (Table S1: Pyrrole) |
| 2 | `pyrrolenine` | `PYRLNE` | `C1=CC=NC1` | **C4H5N** | 67.091 | 10/10 | closed-shell | 40.6 | 66.1 | CBS-QB3 (Table S1: Pyrrolenine; fixed from SI typo C1CNC=C1 [C4H7N] to 2H-pyrrolenine C1=CC=NC1 [C4H5N] matching Table S3 bold 170.0 kJ/mol geometry) |
| 3 | `cis-crotonitrile` | `C-C3H5CN` | `CC=CC#N` | **C4H5N** | 67.091 | 10/9 | closed-shell | 32 | 71.6 | Same connectivity as trans-crotonitrile |
| 4 | `trans-crotonitrile` | `T-C3H5CN` | `CC=CC#N` | **C4H5N** | 67.091 | 10/9 | closed-shell | 33.6 | 71.6 | Same connectivity as cis-crotonitrile |
| 5 | `allyl-cyanide` | `A-C3H5CN` | `C=CCC#N` | **C4H5N** | 67.091 | 10/9 | closed-shell | 38 | 74.4 |  |
| 6 | `allenic-imine` | `HNCPROP` | `C=C=CC=N` | **C4H5N** | 67.091 | 10/9 | closed-shell | 68.7 | 74.6 |  |
| 7 | `pyrrolyl-radical` | `PYRLYL` | `C1=C[CH]N=C1` | **C4H4N** | 66.083 | 9/9 | #3:doublet | 69.3 | 65.7 | CBS-QB3 (Table S1: Pyrrolyl) |
| 8 | `cyano-propen-2yl-radical` | `C3H4CN` | `CC=[C]C#N` | **C4H4N** | 66.083 | 9/8 | #3:doublet | 84.9 | 72.1 |  |
| 9 | `cyano-propen-4yl-radical` | `C-C3H4CN` | `[CH]=CCC#N` | **C4H4N** | 66.083 | 9/8 | #1:doublet | 91.5 | 80.1 | Vinylic radical (higher dHf = 91.5 kcal/mol) |
| 10 | `cyano-allyl-radical` | `A-C3H4CN` | `[CH2]C=CC#N` | **C4H4N** | 66.083 | 9/8 | #1:doublet | 68.2 | 73.6 | Corrected from shifted SI row (resonance-stabilized allyl radical, dHf = 68.2 kcal/mol) |
| 11 | `allyloxy-cyanide` | `C4H4NO` | `[O]CC=CC#N` | **C4H4NO** | 82.082 | 10/9 | #1:doublet | 74.4 | 80.6 | Corrected per user spec: NCCHCCH2O (oxy radical on CH2 group) |
| 12 | `acetonitrile` | `CH3CN` | `CC#N` | **C2H3N** | 41.053 | 6/5 | closed-shell | 17.7 | 58.1 |  |
| 13 | `cyano-methyl-radical` | `CH2CN` | `[CH2]C#N` | **C2H2N** | 40.045 | 5/4 | #1:doublet | 62.9 | 59.9 |  |
| 14 | `acrylonitrile` | `CH2CHCN` | `C=CC#N` | **C3H3N** | 53.064 | 7/6 | closed-shell | 44 | 62.9 | SI spelling: Acrilonitrile |
| 15 | `acrylonitrile-radical` | `CHCHCN` | `[CH]=CC#N` | **C3H2N** | 52.056 | 6/5 | #1:doublet | 105.8 | 65 | SI spelling: Acrilonitrile radical |
| 16 | `cyanoacetylene` | `C3HN` | `C#CC#N` | **C3HN** | 51.048 | 5/4 | closed-shell | 88 | 59.3 |  |
| 17 | `butanedinitrile` | `C4H4N2` | `C(CC#N)C#N` | **C4H4N2** | 80.090 | 10/9 | closed-shell | 50.1 | 77.7 |  |
| 18 | `butanedinitrile-radical` | `C4H3N2` | `[CH](CC#N)C#N` | **C4H3N2** | 79.082 | 9/8 | #1:doublet | 91.2 | 80.5 |  |
| 19 | `fumaronitrile` | `C4H2N2` | `C(=CC#N)C#N` | **C4H2N2** | 78.074 | 8/7 | closed-shell | 80.9 | 71.6 |  |
| 20 | `propionitrile` | `C2H5CN` | `CCC#N` | **C3H5N** | 55.080 | 9/8 | closed-shell | 12.7 | 68.1 |  |
| 21 | `propionitrile-primary-radical` | `CH2CH2CN` | `[CH2]CC#N` | **C3H4N** | 54.072 | 8/7 | #1:doublet | 58.2 | 68.5 |  |
| 22 | `propionitrile-secondary-radical` | `CH3CHCN` | `C[CH]C#N` | **C3H4N** | 54.072 | 8/7 | #2:doublet | 54.2 | 69.5 |  |
| 23 | `formimidoyl` | `CH2N` | `[CH]=N` | **CH2N** | 28.034 | 4/3 | #1:doublet | 57 | 53.6 |  |
| 24 | `cyanomethylene-radical` | `HCCN` | `[CH]=C=[N]` | **C2HN** | 39.037 | 4/3 | #1:doublet, #3:doublet | 113.9 | 59.2 |  |
| 25 | `cyanomethylidyne` | `C2N` | `[C]#C[N]` | **C2N** | 38.029 | 3/2 | #1:doublet, #3:singlet | 173.4 | 57.1 |  |
| 26 | `2-butynedinitrile` | `C4N2` | `C(#CC#N)C#N` | **C4N2** | 76.058 | 6/5 | closed-shell | 126.5 | 69.4 |  |
| 27 | `carbonyl-cyanide` | `NCCO` | `O=C=C=[N]` | **C2NO** | 54.028 | 4/3 | #4:doublet | 50.4 | 63.2 | CBS-QB3 |
| 28 | `formyl-cyanide` | `OCHCN` | `C(=O)C#N` | **C2HNO** | 55.036 | 5/4 | closed-shell | 11.5 | 64.8 | CBS-QB3 |
| 29 | `hydroxy-acetonitrile-radical` | `OCH2CN` | `C(#N)C[O]` | **C2H2NO** | 56.044 | 6/5 | #4:doublet | 43.9 | 67.2 | CBS-QB3 |
| 30 | `cyano-radical` | `CN` | `[C]#N` | **CN** | 26.018 | 2/1 | #1:doublet | 104.8 | 48.4 |  |
| 31 | `hydrogen-cyanide` | `HCN` | `C#N` | **CHN** | 27.026 | 3/2 | closed-shell | 31 | 48.2 |  |
| 32 | `isocyanic-acid` | `HNCO` | `C(=N)=O` | **CHNO** | 43.025 | 4/3 | closed-shell | -28.3 | 56.9 |  |
| 33 | `isocyanate-radical` | `NCO` | `C(#N)[O]` | **CNO** | 42.017 | 3/2 | #3:doublet | 30.6 | 55.5 |  |

```

# Pyrrole SI Conversion Report (Tables S1 & S2 → REACTCLOUD & AnalysisSuite)

- **Source PDF:** `ef0c03874_si_002.pdf` (Pelucchi et al., Pyrolysis and combustion chemistry of pyrrole)
- **Engine:** Ketcher Indigo WASM (`indigo-ketcher-norender.js`) with explicit hydrogens + `chemdb` V2000 radical patching (`cols 37–39 = 4` + `M  RAD`)
- **Total Species Converted:** 33

## Generated Files (`REACTCLOUD/data/mol/pyrrole/`)

| File | Purpose |
|---|---|
| `pyrrole.sdf` | Clean REACTCLOUD `chemdb` V2000 SDF (explicit H, integer ID on line 1, lowercase-dash name on line 3, col 37–39 = `4` + `M  RAD`) |
| `pyrrole-enriched.sdf` | V2000 SDF with `> <AlternativeNames>` (`CHEMKIN`, `Formula`, `SMILES`) and `> <BensonThermodynamics>` blocks |
| `pyrrole.corrs` | Molecule-name ↔ CHEMKIN model-name correspondence file |
| `pyrrole-names.lst` / `.mol` | REACTCLOUD `DbaseOps Molecules Current ASCII` alternative names (`CHEMKIN`, `Formula`, `SMILES`) |
| `pyrrole-benson.lst` / `.mol` | REACTCLOUD `DbaseOps Molecules Current ASCII` per-molecule `BensonThermodynamics` (`Hf[kcal/mol] S[cal/mol/K] Cp[300..1500K]`) |
| `pyrrole-benson-class.inp` | AnalysisSuite `Reaction.exe` `BensonThermo` class file (`7 300 400 500 600 800 1000 1500`) |
| `pyrrole-benson.inp` | AnalysisSuite `Reaction.exe` `BensonThermo` instance data file (`Read pyrrole-benson-class.inp pyrrole-benson.inp 0`) |

## Audit Warnings & Chemistry Notes

- ⚠️ ID 25 (cyanomethylidyne / C2N): Non-doublet radical multiplicity detected from SMILES '[C]#C[N]' (#1:doublet, #3:singlet).

## Complete 33-Species Verification Table

| ID | Molecule Name | CHEMKIN | SMILES | Indigo Formula | MW | Atoms/Bonds | Radical State | ΔHf (298K) | S (298K) | Notes |
|---:|---|---|---|---|---:|---|---|---:|---:|---|
| 1 | `pyrrole` | `C4H5N` | `C1=CNC=C1` | **C4H5N** | 67.091 | 10/10 | closed-shell | 25.3 | 64.6 | CBS-QB3 (Table S1: Pyrrole) |
| 2 | `pyrrolenine` | `PYRLNE` | `C1=CC=NC1` | **C4H5N** | 67.091 | 10/10 | closed-shell | 40.6 | 66.1 | CBS-QB3 (Table S1: Pyrrolenine; fixed from SI typo C1CNC=C1 [C4H7N] to 2H-pyrrolenine C1=CC=NC1 [C4H5N] matching Table S3 bold 170.0 kJ/mol geometry) |
| 3 | `cis-crotonitrile` | `C-C3H5CN` | `CC=CC#N` | **C4H5N** | 67.091 | 10/9 | closed-shell | 32 | 71.6 | Same connectivity as trans-crotonitrile |
| 4 | `trans-crotonitrile` | `T-C3H5CN` | `CC=CC#N` | **C4H5N** | 67.091 | 10/9 | closed-shell | 33.6 | 71.6 | Same connectivity as cis-crotonitrile |
| 5 | `allyl-cyanide` | `A-C3H5CN` | `C=CCC#N` | **C4H5N** | 67.091 | 10/9 | closed-shell | 38 | 74.4 |  |
| 6 | `allenic-imine` | `HNCPROP` | `C=C=CC=N` | **C4H5N** | 67.091 | 10/9 | closed-shell | 68.7 | 74.6 |  |
| 7 | `pyrrolyl-radical` | `PYRLYL` | `C1=C[CH]N=C1` | **C4H4N** | 66.083 | 9/9 | #3:doublet | 69.3 | 65.7 | CBS-QB3 (Table S1: Pyrrolyl) |
| 8 | `cyano-propen-2yl-radical` | `C3H4CN` | `CC=[C]C#N` | **C4H4N** | 66.083 | 9/8 | #3:doublet | 84.9 | 72.1 |  |
| 9 | `cyano-propen-4yl-radical` | `C-C3H4CN` | `[CH]=CCC#N` | **C4H4N** | 66.083 | 9/8 | #1:doublet | 91.5 | 80.1 | Vinylic radical (higher dHf = 91.5 kcal/mol) |
| 10 | `cyano-allyl-radical` | `A-C3H4CN` | `[CH2]C=CC#N` | **C4H4N** | 66.083 | 9/8 | #1:doublet | 68.2 | 73.6 | Corrected from shifted SI row (resonance-stabilized allyl radical, dHf = 68.2 kcal/mol) |
| 11 | `allyloxy-cyanide` | `C4H4NO` | `[O]CC=CC#N` | **C4H4NO** | 82.082 | 10/9 | #1:doublet | 74.4 | 80.6 | Corrected per user spec: NCCHCCH2O (oxy radical on CH2 group) |
| 12 | `acetonitrile` | `CH3CN` | `CC#N` | **C2H3N** | 41.053 | 6/5 | closed-shell | 17.7 | 58.1 |  |
| 13 | `cyano-methyl-radical` | `CH2CN` | `[CH2]C#N` | **C2H2N** | 40.045 | 5/4 | #1:doublet | 62.9 | 59.9 |  |
| 14 | `acrylonitrile` | `CH2CHCN` | `C=CC#N` | **C3H3N** | 53.064 | 7/6 | closed-shell | 44 | 62.9 | SI spelling: Acrilonitrile |
| 15 | `acrylonitrile-radical` | `CHCHCN` | `[CH]=CC#N` | **C3H2N** | 52.056 | 6/5 | #1:doublet | 105.8 | 65 | SI spelling: Acrilonitrile radical |
| 16 | `cyanoacetylene` | `C3HN` | `C#CC#N` | **C3HN** | 51.048 | 5/4 | closed-shell | 88 | 59.3 |  |
| 17 | `butanedinitrile` | `C4H4N2` | `C(CC#N)C#N` | **C4H4N2** | 80.090 | 10/9 | closed-shell | 50.1 | 77.7 |  |
| 18 | `butanedinitrile-radical` | `C4H3N2` | `[CH](CC#N)C#N` | **C4H3N2** | 79.082 | 9/8 | #1:doublet | 91.2 | 80.5 |  |
| 19 | `fumaronitrile` | `C4H2N2` | `C(=CC#N)C#N` | **C4H2N2** | 78.074 | 8/7 | closed-shell | 80.9 | 71.6 |  |
| 20 | `propionitrile` | `C2H5CN` | `CCC#N` | **C3H5N** | 55.080 | 9/8 | closed-shell | 12.7 | 68.1 |  |
| 21 | `propionitrile-primary-radical` | `CH2CH2CN` | `[CH2]CC#N` | **C3H4N** | 54.072 | 8/7 | #1:doublet | 58.2 | 68.5 |  |
| 22 | `propionitrile-secondary-radical` | `CH3CHCN` | `C[CH]C#N` | **C3H4N** | 54.072 | 8/7 | #2:doublet | 54.2 | 69.5 |  |
| 23 | `formimidoyl` | `CH2N` | `[CH]=N` | **CH2N** | 28.034 | 4/3 | #1:doublet | 57 | 53.6 |  |
| 24 | `cyanomethylene-radical` | `HCCN` | `[CH]=C=[N]` | **C2HN** | 39.037 | 4/3 | #1:doublet, #3:doublet | 113.9 | 59.2 |  |
| 25 | `cyanomethylidyne` | `C2N` | `[C]#C[N]` | **C2N** | 38.029 | 3/2 | #1:doublet, #3:singlet | 173.4 | 57.1 |  |
| 26 | `2-butynedinitrile` | `C4N2` | `C(#CC#N)C#N` | **C4N2** | 76.058 | 6/5 | closed-shell | 126.5 | 69.4 |  |
| 27 | `carbonyl-cyanide` | `NCCO` | `O=C=C=[N]` | **C2NO** | 54.028 | 4/3 | #4:doublet | 50.4 | 63.2 | CBS-QB3 |
| 28 | `formyl-cyanide` | `OCHCN` | `C(=O)C#N` | **C2HNO** | 55.036 | 5/4 | closed-shell | 11.5 | 64.8 | CBS-QB3 |
| 29 | `hydroxy-acetonitrile-radical` | `OCH2CN` | `C(#N)C[O]` | **C2H2NO** | 56.044 | 6/5 | #4:doublet | 43.9 | 67.2 | CBS-QB3 |
| 30 | `cyano-radical` | `CN` | `[C]#N` | **CN** | 26.018 | 2/1 | #1:doublet | 104.8 | 48.4 |  |
| 31 | `hydrogen-cyanide` | `HCN` | `C#N` | **CHN** | 27.026 | 3/2 | closed-shell | 31 | 48.2 |  |
| 32 | `isocyanic-acid` | `HNCO` | `C(=N)=O` | **CHNO** | 43.025 | 4/3 | closed-shell | -28.3 | 56.9 |  |
| 33 | `isocyanate-radical` | `NCO` | `C(#N)[O]` | **CNO** | 42.017 | 3/2 | #3:doublet | 30.6 | 55.5 |  |

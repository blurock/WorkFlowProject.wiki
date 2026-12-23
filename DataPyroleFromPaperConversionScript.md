```
#!/usr/bin/env node
/**
 * Convert Pelucchi et al. Supporting Information (ef0c03874_si_002.pdf, Tables S1 & S2)
 * using Ketcher's built-in Indigo WebAssembly engine (`indigo-ketcher`) into:
 *   1. REACTCLOUD/data/mol/pyrrole/pyrrole.sdf              (REACT chemdb-compatible V2000 SDF)
 *   2. REACTCLOUD/data/mol/pyrrole/pyrrole-enriched.sdf     (V2000 SDF + AlternativeNames + BensonThermodynamics tags)
 *   3. REACTCLOUD/data/mol/pyrrole/pyrrole.corrs            (molecule-name <-> CHEMKIN model-name mapping)
 *   4. REACTCLOUD/data/mol/pyrrole/pyrrole-names.lst & .mol (chemdb ASCII AlternativeNames: CHEMKIN, Formula, SMILES)
 *   5. REACTCLOUD/data/mol/pyrrole/pyrrole-benson.lst & .mol(chemdb ASCII BensonThermodynamics property file)
 *   6. REACTCLOUD/data/mol/pyrrole/pyrrole-benson-class.inp (AnalysisSuite Reaction.exe BensonThermo class definition)
 *   7. REACTCLOUD/data/mol/pyrrole/pyrrole-benson.inp       (AnalysisSuite Reaction.exe BensonThermo instance data)
 *   8. REACTCLOUD/data/mol/pyrrole/pyrrole-summary.md       (Full 33-species audit & verification table)
 *
 * Usage:
 *   node REACTCLOUD/orchestrator/scripts/convert-pyrrole-si.js
 */

const fs = require('fs');
const path = require('path');

const REPO_ROOT = path.resolve(__dirname, '../../..');
const INDIGO_PATH = path.join(REPO_ROOT, 'ketcher/node_modules/indigo-ketcher/indigo-ketcher-norender.js');
const OUT_DIR = path.join(REPO_ROOT, 'REACTCLOUD/data/mol/pyrrole');
const ROOT_NAME = 'pyrrole';

/**
 * All 33 species transcribed directly from Tables S1 & S2 of ef0c03874_si_002.pdf
 * (Pelucchi et al., Pyrolysis and combustion chemistry of pyrrole).
 *
 * Confirmed corrections applied:
 *  - Table S1 names Pyrrole / Pyrrolenine / Pyrrolyl mapped to Table S2 model names C4H5N / PYRLNE / PYRLYL.
 *  - Molecule names formatted as lowercase with dashes (e.g., pyrrolyl-radical).
 *  - Acrilonitrile spelling normalized to acrylonitrile / acrylonitrile-radical.
 *  - Cyano allyl radical (A-C3H4CN, dHf = 68.2 kcal/mol) corrected from shifted-row SMILES to [CH2]C=CC#N.
 *  - Allyloxy cyanide (C4H4NO, NCCHCCH2O with oxy on CH2) corrected to [O]CC=CC#N.
 *  - Cis- and trans-crotonitrile share connectivity CC=CC#N with distinct molecule names.
 *  - Table S1 uses primary (top-line, non-parenthetical) dHf(298 K) [kcal/mol], S(298 K) [cal/mol/K],
 *    and 7 Cp(T) values at 300, 400, 500, 600, 800, 1000, 1500 K [cal/mol/K].
 */
const SPECIES = [
  {
    id: 1,
    name: 'pyrrole',
    chemkin: 'C4H5N',
    smiles: 'C1=CNC=C1',
    hf: 25.3, s: 64.6, cp: [17.1, 23.1, 27.9, 31.8, 37.5, 41.4, 47.2],
    note: 'CBS-QB3 (Table S1: Pyrrole)'
  },
  {
    id: 2,
    name: 'pyrrolenine',
    chemkin: 'PYRLNE',
    smiles: 'C1=CC=NC1',
    hf: 40.6, s: 66.1, cp: [16.5, 22.5, 27.4, 31.4, 37.4, 41.5, 47.5],
    note: 'CBS-QB3 (Table S1: Pyrrolenine; fixed from SI typo C1CNC=C1 [C4H7N] to 2H-pyrrolenine C1=CC=NC1 [C4H5N] matching Table S3 bold 170.0 kJ/mol geometry)'
  },
  {
    id: 3,
    name: 'cis-crotonitrile',
    chemkin: 'C-C3H5CN',
    smiles: 'CC=CC#N',
    hf: 32.0, s: 71.6, cp: [19.3, 24.0, 28.0, 31.5, 36.8, 40.7, 46.7],
    note: 'Same connectivity as trans-crotonitrile'
  },
  {
    id: 4,
    name: 'trans-crotonitrile',
    chemkin: 'T-C3H5CN',
    smiles: 'CC=CC#N',
    hf: 33.6, s: 71.6, cp: [19.6, 24.3, 28.3, 31.7, 37.0, 40.8, 46.8],
    note: 'Same connectivity as cis-crotonitrile'
  },
  {
    id: 5,
    name: 'allyl-cyanide',
    chemkin: 'A-C3H5CN',
    smiles: 'C=CCC#N',
    hf: 38.0, s: 74.4, cp: [22.5, 27.1, 31.0, 34.2, 39.1, 42.8, 49.1],
    note: ''
  },
  {
    id: 6,
    name: 'allenic-imine',
    chemkin: 'HNCPROP',
    smiles: 'C=C=CC=N',
    hf: 68.7, s: 74.6, cp: [20.5, 25.6, 29.8, 33.3, 38.5, 42.0, 46.0],
    note: ''
  },
  {
    id: 7,
    name: 'pyrrolyl-radical',
    chemkin: 'PYRLYL',
    smiles: 'C1=C[CH]N=C1',
    hf: 69.3, s: 65.7, cp: [16.5, 22.0, 26.4, 29.9, 34.8, 38.1, 43.0],
    note: 'CBS-QB3 (Table S1: Pyrrolyl)'
  },
  {
    id: 8,
    name: 'cyano-propen-2yl-radical',
    chemkin: 'C3H4CN',
    smiles: 'CC=[C]C#N',
    hf: 84.9, s: 72.1, cp: [21.7, 25.9, 29.4, 32.1, 36.1, 38.5, 41.1],
    note: ''
  },
  {
    id: 9,
    name: 'cyano-propen-4yl-radical',
    chemkin: 'C-C3H4CN',
    smiles: '[CH]=CCC#N',
    hf: 91.5, s: 80.1, cp: [21.8, 25.7, 28.9, 31.5, 35.4, 37.9, 40.8],
    note: 'Vinylic radical (higher dHf = 91.5 kcal/mol)'
  },
  {
    id: 10,
    name: 'cyano-allyl-radical',
    chemkin: 'A-C3H4CN',
    smiles: '[CH2]C=CC#N',
    hf: 68.2, s: 73.6, cp: [15.6, 21.9, 26.9, 30.9, 36.3, 39.5, 43.2],
    note: 'Corrected from shifted SI row (resonance-stabilized allyl radical, dHf = 68.2 kcal/mol)'
  },
  {
    id: 11,
    name: 'allyloxy-cyanide',
    chemkin: 'C4H4NO',
    smiles: '[O]CC=CC#N',
    hf: 74.4, s: 80.6, cp: [25.1, 29.9, 33.8, 37.0, 41.8, 45.0, 49.1],
    note: 'Corrected per user spec: NCCHCCH2O (oxy radical on CH2 group)'
  },
  {
    id: 12,
    name: 'acetonitrile',
    chemkin: 'CH3CN',
    smiles: 'CC#N',
    hf: 17.7, s: 58.1, cp: [12.6, 14.7, 16.6, 18.3, 21.3, 23.5, 27.0],
    note: ''
  },
  {
    id: 13,
    name: 'cyano-methyl-radical',
    chemkin: 'CH2CN',
    smiles: '[CH2]C#N',
    hf: 62.9, s: 59.9, cp: [13.1, 14.7, 16.1, 17.3, 19.2, 20.6, 22.8],
    note: ''
  },
  {
    id: 14,
    name: 'acrylonitrile',
    chemkin: 'CH2CHCN',
    smiles: 'C=CC#N',
    hf: 44.0, s: 62.9, cp: [14.4, 17.2, 19.6, 21.7, 25.0, 27.5, 31.2],
    note: 'SI spelling: Acrilonitrile'
  },
  {
    id: 15,
    name: 'acrylonitrile-radical',
    chemkin: 'CHCHCN',
    smiles: '[CH]=CC#N',
    hf: 105.8, s: 65.0, cp: [14.3, 16.6, 18.6, 20.2, 22.6, 24.2, 26.9],
    note: 'SI spelling: Acrilonitrile radical'
  },
  {
    id: 16,
    name: 'cyanoacetylene',
    chemkin: 'C3HN',
    smiles: 'C#CC#N',
    hf: 88.0, s: 59.3, cp: [15.0, 17.0, 18.4, 19.4, 20.9, 22.1, 24.0],
    note: ''
  },
  {
    id: 17,
    name: 'butanedinitrile',
    chemkin: 'C4H4N2',
    smiles: 'C(CC#N)C#N',
    hf: 50.1, s: 77.7, cp: [22.3, 27.0, 30.9, 34.1, 39.0, 42.3, 47.3],
    note: ''
  },
  {
    id: 18,
    name: 'butanedinitrile-radical',
    chemkin: 'C4H3N2',
    smiles: '[CH](CC#N)C#N',
    hf: 91.2, s: 80.5, cp: [24.6, 27.2, 30.0, 32.7, 37.4, 40.7, 44.3],
    note: ''
  },
  {
    id: 19,
    name: 'fumaronitrile',
    chemkin: 'C4H2N2',
    smiles: 'C(=CC#N)C#N',
    hf: 80.9, s: 71.6, cp: [21.0, 24.8, 28.0, 30.5, 34.3, 36.7, 39.0],
    note: ''
  },
  {
    id: 20,
    name: 'propionitrile',
    chemkin: 'C2H5CN',
    smiles: 'CCC#N',
    hf: 12.7, s: 68.1, cp: [17.4, 21.1, 24.3, 27.1, 31.6, 35.1, 40.7],
    note: ''
  },
  {
    id: 21,
    name: 'propionitrile-primary-radical',
    chemkin: 'CH2CH2CN',
    smiles: '[CH2]CC#N',
    hf: 58.2, s: 68.5, cp: [13.4, 17.9, 21.7, 24.9, 29.9, 33.3, 37.3],
    note: ''
  },
  {
    id: 22,
    name: 'propionitrile-secondary-radical',
    chemkin: 'CH3CHCN',
    smiles: 'C[CH]C#N',
    hf: 54.2, s: 69.5, cp: [16.6, 18.7, 21.1, 23.6, 28.4, 32.2, 37.0],
    note: ''
  },
  {
    id: 23,
    name: 'formimidoyl',
    chemkin: 'CH2N',
    smiles: '[CH]=N',
    hf: 57.0, s: 53.6, cp: [9.1, 10.2, 11.2, 12.2, 13.8, 15.1, 17.1],
    note: ''
  },
  {
    id: 24,
    name: 'cyanomethylene-radical',
    chemkin: 'HCCN',
    smiles: '[CH]=C=[N]',
    hf: 113.9, s: 59.2, cp: [12.3, 13.4, 14.3, 14.9, 16.0, 16.8, 18.0],
    note: ''
  },
  {
    id: 25,
    name: 'cyanomethylidyne',
    chemkin: 'C2N',
    smiles: '[C]#C[N]',
    hf: 173.4, s: 57.1, cp: [9.5, 10.3, 11.0, 11.6, 12.4, 12.8, 13.4],
    note: ''
  },
  {
    id: 26,
    name: '2-butynedinitrile',
    chemkin: 'C4N2',
    smiles: 'C(#CC#N)C#N',
    hf: 126.5, s: 69.4, cp: [20.6, 22.8, 24.3, 25.4, 27.1, 28.4, 30.5],
    note: ''
  },
  {
    id: 27,
    name: 'carbonyl-cyanide',
    chemkin: 'NCCO',
    smiles: 'O=C=C=[N]',
    hf: 50.4, s: 63.2, cp: [11.5, 12.4, 13.1, 13.7, 14.8, 15.6, 16.6],
    note: 'CBS-QB3'
  },
  {
    id: 28,
    name: 'formyl-cyanide',
    chemkin: 'OCHCN',
    smiles: 'C(=O)C#N',
    hf: 11.5, s: 64.8, cp: [13.4, 14.9, 16.3, 17.8, 19.7, 21.1, 23.2],
    note: 'CBS-QB3'
  },
  {
    id: 29,
    name: 'hydroxy-acetonitrile-radical',
    chemkin: 'OCH2CN',
    smiles: 'C(#N)C[O]',
    hf: 43.9, s: 67.2, cp: [14.9, 16.9, 19.0, 21.0, 23.6, 25.5, 28.2],
    note: 'CBS-QB3'
  },
  {
    id: 30,
    name: 'cyano-radical',
    chemkin: 'CN',
    smiles: '[C]#N',
    hf: 104.8, s: 48.4, cp: [7.0, 7.0, 7.2, 7.3, 7.7, 8.0, 8.5],
    note: ''
  },
  {
    id: 31,
    name: 'hydrogen-cyanide',
    chemkin: 'HCN',
    smiles: 'C#N',
    hf: 31.0, s: 48.2, cp: [8.6, 9.4, 10.0, 10.5, 11.3, 12.0, 13.2],
    note: ''
  },
  {
    id: 32,
    name: 'isocyanic-acid',
    chemkin: 'HNCO',
    smiles: 'C(=N)=O',
    hf: -28.3, s: 56.9, cp: [10.8, 12.1, 13.2, 14.0, 15.2, 16.1, 17.6],
    note: ''
  },
  {
    id: 33,
    name: 'isocyanate-radical',
    chemkin: 'NCO',
    smiles: 'C(#N)[O]',
    hf: 30.6, s: 55.5, cp: [9.6, 10.4, 11.2, 11.8, 12.7, 13.3, 14.1],
    note: ''
  }
];

/**
 * Normalize Indigo V2000 molfile for full REACTCLOUD chemdb (`molread.c`) compatibility:
 *  - Line 1: sequential integer ID (required non-empty by ReadSDFMol)
 *  - Line 2: program stamp (`  -INDIGO-REACTCLOUD`)
 *  - Line 3: whitespace-free molecule name (IsolateNextWord)
 *  - Atom block cols 37-39: set `4` (doublet radical) for every atom listed in `M  RAD`,
 *    while preserving the `M  RAD` line(s) for Ketcher/RDKit/AnalysisSuite compatibility.
 */
function patchMolfileForReact(rawMolfile, id, molName) {
  const lines = rawMolfile.replace(/\r\n/g, '\n').split('\n');
  // Strip trailing blank lines
  while (lines.length > 0 && lines[lines.length - 1].trim() === '') {
    lines.pop();
  }

  // Locate counts line (contains V2000 or is line index 3)
  let countsIdx = lines.findIndex(l => l.includes('V2000'));
  if (countsIdx < 0) countsIdx = 3;

  const countsLine = lines[countsIdx];
  const nAtoms = parseInt(countsLine.slice(0, 3).trim(), 10);
  const nBonds = parseInt(countsLine.slice(3, 6).trim(), 10);

  // Extract M  RAD entries: "M  RAD  <n> <idx1> <val1> <idx2> <val2> ..."
  const radMap = new Map(); // 1-based atom index -> rad code (1=singlet, 2=doublet, 3=triplet)
  for (let i = countsIdx + 1 + nAtoms + nBonds; i < lines.length; i++) {
    const l = lines[i];
    if (l.startsWith('M  RAD')) {
      const nums = l.slice(6).trim().split(/\s+/).map(Number).filter(Number.isFinite);
      const count = nums[0] || 0;
      for (let k = 0; k < count; k++) {
        const atomIdx = nums[1 + 2 * k];
        const radVal = nums[2 + 2 * k];
        if (atomIdx && radVal) {
          radMap.set(atomIdx, radVal);
        }
      }
    }
  }

  // Rebuild atom lines with col 37-39 (0-based indices 36..38) set to "  4" for radical atoms
  const patchedLines = [
    String(id),
    '  -INDIGO-REACTCLOUD',
    molName,
    countsLine
  ];

  for (let a = 0; a < nAtoms; a++) {
    let atomLine = lines[countsIdx + 1 + a] || '';
    const atomOneBased = a + 1;
    if (radMap.has(atomOneBased)) {
      // Ensure line is at least 42 chars
      if (atomLine.length < 42) atomLine = atomLine.padEnd(42, ' ');
      // V2000 atom line format:
      // 0..9 X, 10..19 Y, 20..29 Z, 30 space, 31..33 symbol, 34..35 massDiff, 36..38 charge/radical (molread.c IsolateInteger(line, 37, 39))
      // Let's verify exact 0-based index: molread.c line 353 uses IsolateInteger(line, 37, 39) where:
      //   0-9: X (10 chars), 10-19: Y (10 chars), 20-29: Z (10 chars), 30: space, 31-32: symbol (2 chars),
      //   33: space, 34-35: massDiff, 36: space, 37-38 (or 37-39): charge field!
      // Look at butane-BasicLowTemperatureSideRxnsRO2.sdf line 37:
      // "   -3.3200   -0.1800    0.0000 C   0  4  0  0  0  0  0  0  0  0  0  0  0  0  0  0"
      // Index check:
      // 0..9="   -3.3200", 10..19="   -0.1800", 20..29="    0.0000", 30=" ", 31..33="C  ",
      // 34..35=" 0", 36..38="  4" -> char 38 is '4'!
      // Standard V2000 Indigo atom line:
      // "   -1.0000    0.0000    0.0000 C   0  0  0  0  0  0  0  0  0  0  0  0"
      // char 31='C', 32=' ', 33=' ', 34=' ', 35='0', 36=' ', 37=' ', 38='0'
      // Replacing indices 36..39 ("  0") with "  4" puts '4' at index 38, which is inside cols 37..39!
      atomLine = atomLine.slice(0, 36) + '  4' + atomLine.slice(39);
    }
    patchedLines.push(atomLine);
  }

  // Copy bond lines & property lines through M  END
  for (let i = countsIdx + 1 + nAtoms; i < lines.length; i++) {
    patchedLines.push(lines[i]);
  }

  return {
    molBlock: patchedLines.join('\n'),
    nAtoms,
    nBonds,
    radicals: Array.from(radMap.entries())
  };
}

function formatFormulaCompact(grossFormula) {
  return String(grossFormula || '').replace(/\s+/g, '');
}

async function main() {
  const indigoModule = require(INDIGO_PATH);
  const indigo = await indigoModule();

  const opts = new indigo.MapStringString();
  opts.set('molfile-saving-mode', '2000');
  opts.set('molfile-saving-add-stereo-desc', '0');

  const cleanSdfBlocks = [];
  const enrichedSdfBlocks = [];
  const corrsLines = [];
  const namesLstLines = [`1 ${ROOT_NAME}`];
  const bensonLstLines = [`1 ${ROOT_NAME}-benson`];
  const molIndexLines = [];
  const analysisBensonLines = [
    'BensonThermodynamics  ==== Pelucchi et al. Pyrrole SI Table S1 Benson Thermodynamics ====',
    'Attributes:'
  ];
  const auditRows = [];
  const warnings = [];

  for (const sp of SPECIES) {
    // 1. Convert SMILES -> 2D layout V2000 -> unfold explicit hydrogens
    const laidOut = indigo.layout(sp.smiles, 'molfile', opts);
    const explicitMol = indigo.convert_explicit_hydrogens(laidOut, 'unfold', 'molfile', opts);

    // 2. Compute molecular formula & MW via Indigo calculate()
    const calcRaw = indigo.calculate(laidOut, opts, new indigo.VectorInt());
    const calc = JSON.parse(calcRaw);
    const grossFormula = formatFormulaCompact(calc['gross-formula']);
    const molWeight = Number(calc['molecular-weight'] || 0).toFixed(3);

    // 3. Patch for REACTCLOUD chemdb compatibility
    const { molBlock, nAtoms, nBonds, radicals } = patchMolfileForReact(explicitMol, sp.id, sp.name);

    // Sanity check: compare formula against CHEMKIN name when CHEMKIN looks like a formula
    const radSummary = radicals.length > 0
      ? radicals.map(([idx, code]) => `#${idx}:${code === 2 ? 'doublet' : code === 3 ? 'triplet' : code === 1 ? 'singlet' : code}`).join(', ')
      : 'closed-shell';

    if (sp.name === 'pyrrolenine' && grossFormula !== 'C4H5N') {
      warnings.push(
        `ID ${sp.id} (${sp.name} / ${sp.chemkin}): Printed Table S2 SMILES '${sp.smiles}' gives formula ${grossFormula} (7 H), whereas Table S3 2H-pyrrolenine (C1=CC=NC1 / C1C=CC=N1) is C4H5N (5 H).`
      );
    }
    if (radicals.some(([, code]) => code !== 2)) {
      warnings.push(
        `ID ${sp.id} (${sp.name} / ${sp.chemkin}): Non-doublet radical multiplicity detected from SMILES '${sp.smiles}' (${radSummary}).`
      );
    }

    const bensonLine = `${sp.hf} ${sp.s} ${sp.cp.join(' ')}`;

    // Output 1: Clean REACTCLOUD SDF
    cleanSdfBlocks.push(`${molBlock}\n$$$$`);

    // Output 2: Enriched SDF (with AlternativeNames + BensonThermodynamics)
    enrichedSdfBlocks.push([
      molBlock,
      '>  <AlternativeNames>',
      `CHEMKIN ${sp.chemkin}`,
      `Formula ${grossFormula}`,
      `SMILES ${sp.smiles}`,
      '',
      '>  <BensonThermodynamics>',
      bensonLine,
      '',
      '$$$$'
    ].join('\n'));

    // Output 3: .corrs (exact 3-space separation matching REACTCLOUD generated .corrs)
    corrsLines.push(`${sp.name}   ${sp.chemkin}`);

    // Output 4: -names.lst & .mol
    molIndexLines.push(sp.name);
    namesLstLines.push(sp.name);
    namesLstLines.push(`- AlternativeNames CHEMKIN ${sp.chemkin}`);
    namesLstLines.push(`- AlternativeNames Formula ${grossFormula}`);
    namesLstLines.push(`- AlternativeNames SMILES ${sp.smiles}`);
    namesLstLines.push('$$$$');

    // Output 5: REACTCLOUD -benson.lst (FillInThermoValues: Hf[kcal/mol] S[cal/mol/K] Cp[300..1500K])
    bensonLstLines.push(sp.name);
    bensonLstLines.push(`- BensonThermodynamics ${bensonLine}`);
    bensonLstLines.push('$$$$');

    // Output 6: ANALYSISCLOUD Reaction.exe BensonThermo instance data (RxnDataBensonThermo::Read)
    analysisBensonLines.push('%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%');
    analysisBensonLines.push(`Instance: ${sp.id} ${sp.name} ${sp.name} (${sp.chemkin})`);
    analysisBensonLines.push(` ${sp.hf}  ${sp.s}`);
    analysisBensonLines.push(` ${sp.cp.join('  ')}`);

    auditRows.push({
      id: sp.id,
      name: sp.name,
      chemkin: sp.chemkin,
      smiles: sp.smiles,
      formula: grossFormula,
      mw: molWeight,
      atoms: nAtoms,
      bonds: nBonds,
      radSummary,
      hf: sp.hf,
      s: sp.s,
      cp: sp.cp.join(', '),
      note: sp.note
    });
  }

  analysisBensonLines.push('END');

  // AnalysisSuite BensonThermo Class definition (7 standard Table S1 temperatures)
  const analysisBensonClass = [
    'ObjectClasses:',
    'DataType: BensonThermo The standard benson thermo class (7 Table S1 temperatures)',
    'StandardBenson',
    '7 300 400 500 600 800 1000 1500',
    'END',
    'ClassNamePairs:',
    'END',
    'ObjectClasses:',
    'END',
    'ClassNamePairs:',
    'Benson StandardBenson',
    'END'
  ].join('\n') + '\n';

  // Write all output files
  fs.mkdirSync(OUT_DIR, { recursive: true });

  fs.writeFileSync(path.join(OUT_DIR, `${ROOT_NAME}.sdf`), cleanSdfBlocks.join('\n') + '\n', 'utf8');
  fs.writeFileSync(path.join(OUT_DIR, `${ROOT_NAME}-enriched.sdf`), enrichedSdfBlocks.join('\n') + '\n', 'utf8');
  fs.writeFileSync(path.join(OUT_DIR, `${ROOT_NAME}.corrs`), corrsLines.join('\n') + '\n', 'utf8');
  fs.writeFileSync(path.join(OUT_DIR, `${ROOT_NAME}-names.lst`), namesLstLines.join('\n') + '\n', 'utf8');
  fs.writeFileSync(path.join(OUT_DIR, `${ROOT_NAME}-names.mol`), molIndexLines.join('\n') + '\n', 'utf8');
  fs.writeFileSync(path.join(OUT_DIR, `${ROOT_NAME}-benson.lst`), bensonLstLines.join('\n') + '\n', 'utf8');
  fs.writeFileSync(path.join(OUT_DIR, `${ROOT_NAME}-benson.mol`), molIndexLines.join('\n') + '\n', 'utf8');
  fs.writeFileSync(path.join(OUT_DIR, `${ROOT_NAME}-benson-class.inp`), analysisBensonClass, 'utf8');
  fs.writeFileSync(path.join(OUT_DIR, `${ROOT_NAME}-benson.inp`), analysisBensonLines.join('\n') + '\n', 'utf8');

  // Write summary report
  const md = [
    '# Pyrrole SI Conversion Report (Tables S1 & S2 → REACTCLOUD & AnalysisSuite)',
    '',
    '- **Source PDF:** `ef0c03874_si_002.pdf` (Pelucchi et al., Pyrolysis and combustion chemistry of pyrrole)',
    '- **Engine:** Ketcher Indigo WASM (`indigo-ketcher-norender.js`) with explicit hydrogens + `chemdb` V2000 radical patching (`cols 37–39 = 4` + `M  RAD`)',
    `- **Total Species Converted:** ${auditRows.length}`,
    '',
    '## Generated Files (`REACTCLOUD/data/mol/pyrrole/`)',
    '',
    '| File | Purpose |',
    '|---|---|',
    '| `pyrrole.sdf` | Clean REACTCLOUD `chemdb` V2000 SDF (explicit H, integer ID on line 1, lowercase-dash name on line 3, col 37–39 = `4` + `M  RAD`) |',
    '| `pyrrole-enriched.sdf` | V2000 SDF with `> <AlternativeNames>` (`CHEMKIN`, `Formula`, `SMILES`) and `> <BensonThermodynamics>` blocks |',
    '| `pyrrole.corrs` | Molecule-name ↔ CHEMKIN model-name correspondence file |',
    '| `pyrrole-names.lst` / `.mol` | REACTCLOUD `DbaseOps Molecules Current ASCII` alternative names (`CHEMKIN`, `Formula`, `SMILES`) |',
    '| `pyrrole-benson.lst` / `.mol` | REACTCLOUD `DbaseOps Molecules Current ASCII` per-molecule `BensonThermodynamics` (`Hf[kcal/mol] S[cal/mol/K] Cp[300..1500K]`) |',
    '| `pyrrole-benson-class.inp` | AnalysisSuite `Reaction.exe` `BensonThermo` class file (`7 300 400 500 600 800 1000 1500`) |',
    '| `pyrrole-benson.inp` | AnalysisSuite `Reaction.exe` `BensonThermo` instance data file (`Read pyrrole-benson-class.inp pyrrole-benson.inp 0`) |',
    '',
    '## Audit Warnings & Chemistry Notes',
    '',
    ...(warnings.length === 0 ? ['_No warnings._'] : warnings.map(w => `- ⚠️ ${w}`)),
    '',
    '## Complete 33-Species Verification Table',
    '',
    '| ID | Molecule Name | CHEMKIN | SMILES | Indigo Formula | MW | Atoms/Bonds | Radical State | ΔHf (298K) | S (298K) | Notes |',
    '|---:|---|---|---|---|---:|---|---|---:|---:|---|',
    ...auditRows.map(r =>
      `| ${r.id} | \`${r.name}\` | \`${r.chemkin}\` | \`${r.smiles}\` | **${r.formula}** | ${r.mw} | ${r.atoms}/${r.bonds} | ${r.radSummary} | ${r.hf} | ${r.s} | ${r.note} |`
    ),
    ''
  ].join('\n');

  fs.writeFileSync(path.join(OUT_DIR, `${ROOT_NAME}-summary.md`), md, 'utf8');

  console.log(`[Convert] Converted ${auditRows.length} species to ${OUT_DIR}`);
  console.log('[Convert] Warnings:', warnings.length);
  for (const w of warnings) console.log('  WARN:', w);
  for (const r of auditRows) {
    console.log(
      `  ${String(r.id).padStart(2)} | ${r.name.padEnd(32)} | ${r.chemkin.padEnd(10)} | ${r.formula.padEnd(8)} | ${r.radSummary}`
    );
  }
}

main().catch(err => {
  console.error('[Convert] Fatal error:', err);
  process.exit(1);
});

```
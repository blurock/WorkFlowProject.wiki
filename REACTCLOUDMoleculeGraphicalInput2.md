Searched for "Electronic"
Viewed electronic-properties-card.component.ts:1-139
Viewed atomic-radii-card.component.ts:1-116
Viewed molecule-detail.component.ts:1-60
Viewed task-list-view.component.scss:380-430
Viewed electronic-properties-card.component.ts:1-139
Viewed atomic-radii-card.component.ts:1-116
Viewed base-section-card.component.ts:1-19
Viewed task-list.models.ts:1-60
Viewed task-list.models.ts:61-133
Searched for "parseElectronicTable"
Viewed base-task-output-parser.ts:1-60
Viewed base-task-output-parser.ts:63-124
Viewed graphical-molecule-input.component.ts:1-377
Viewed graphical-molecule-input.component.html:1-342
Viewed graphical-molecule-input.component.scss:1-580
Viewed chem-structure-parser.service.ts:1-60
Searched for "translateKetcherToSdf"
Viewed chem-structure-parser.service.ts:510-563
Viewed chem-structure-parser.service.ts:470-515
Searched for "Screening"
Viewed electron.c:30-70
Searched for "Atomic Number"
Viewed charge.c:190-250
Viewed chrg.def:1-83
Viewed task-list-view.component.html:100-150
Searched for "app-molecule-detail"
Viewed molecule-detail.component.ts:1-67
Viewed execution-output-parser.service.ts:1-90
Viewed execution-output-parser.service.ts:91-170
Viewed execution-output-parser.service.ts:171-240
Viewed execution-output-parser.service.ts:240-297
Searched for "itemDetailOutput"
Viewed task-list-view.component.ts:210-260
Searched for "parseSectionsFromOutput"
Viewed task-output-parser.service.ts:1-38
Viewed molecule-output-parser.ts:1-114
Viewed task-list-view.component.scss:1-100
Viewed task-list-view.component.scss:200-320
Viewed task-list-view.component.scss:320-420
Viewed existence-check.service.ts:1-100
Searched for "checkMoleculesInDatabase"
Viewed command-templates.registry.ts:80-140
Viewed command-templates.registry.ts:210-270
Viewed command-templates.registry.ts:170-210
Viewed task-list-view.component.scss:220-340
Edited chem-structure-parser.service.ts
Viewed graphical-molecule-input.component.ts:15-65
Viewed graphical-molecule-input.component.ts:110-150
Viewed graphical-molecule-input.component.ts:250-310
Viewed graphical-molecule-input.component.ts:350-377
Edited graphical-molecule-input.component.ts
Viewed graphical-molecule-input.component.ts:115-155
Viewed graphical-molecule-input.component.ts:260-383
Edited graphical-molecule-input.component.ts
Viewed graphical-molecule-input.component.ts:260-378
Edited graphical-molecule-input.component.ts
Viewed graphical-molecule-input.component.html:35-65
Viewed graphical-molecule-input.component.html:145-165
Viewed graphical-molecule-input.component.html:300-342
Edited graphical-molecule-input.component.html
Viewed graphical-molecule-input.component.scss:490-560
Viewed graphical-molecule-input.component.scss:355-378
Viewed graphical-molecule-input.component.scss:490-565
Edited graphical-molecule-input.component.scss
Ran command: `npm run build`
Viewed graphical-molecule-input.component.ts:115-130
Searched for "moleculeSdfPreview"
Searched for "moleculeSdfPreview"
Edited graphical-molecule-input.component.ts
Ran command: `npm run build`
Ran command: `git status --short`

The requested corrections have been implemented and verified with a clean production build:

### 1. Panel 1: Simplified Structure Classification
- Removed the distinction between Reactant and Product.
- The structure classification radio selector in [graphical-molecule-input.component.html](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/graphical-molecule-input/graphical-molecule-input.component.html#L40-L48) now has only two options:
  - **Molecule**
  - **Substructure**
- When **Molecule** is selected, Panel 2 (Alternative Names) and Panel 3 (NASA / Benson Thermodynamics) are active. When **Substructure** is selected, those panels are cleanly omitted.
- Updated [ChemStructureParserService.translateKetcherToSdf](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/services/chem-structure-parser.service.ts#L493-L499) to support `'Molecule'` natively.

---

### 2. Panel 3a: NASA Thermodynamic Polynomials
- **Strict 4-Line Display**: Set `<textarea rows="4">` to match the exact 4-line CHEMKIN polynomial format.
- **Half-Size Font**: In [graphical-molecule-input.component.scss](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/graphical-molecule-input/graphical-molecule-input.component.scss#L360-L375), reduced the font size to `0.58rem` (`~half size`) with `white-space: pre` and `line-height: 1.35` so standard 80-character NASA lines fit across the panel width without awkward wrapping.

---

### 3. Panel 6: Two Dedicated Tables Reusing Existing Molecule Cards
- Integrated the standalone card components used when clicking a molecule in the Molecules list:
  1. [ElectronicPropertiesCardComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/cards/electronic-properties-card.component.ts) (`app-electronic-properties-card`):
     - Displays **Table 1: Electronic Properties & Shells**:
       `: Atomic Number : Charge : Number of Electrons : Occupied : Shells`
  2. [AtomicRadiiCardComponent](file:///Users/edwardblurock/git/WorkFlowProject/REACTInterface/src/app/components/task-list-view/cards/atomic-radii-card.component.ts) (`app-atomic-radii-card`):
     - Displays **Table 2: Atomic Radii, Electronegativity & Charge Factors**:
       `: Radius : Electro-negative : Screening factor : Effective Charge : Residual Charge : Beta`
- Removed the raw SDF text preview block from Panel 6 so only the two requested tables are presented.
- Applied high-contrast styling with white backgrounds, dark text, and colored badges for maximum readability in the dark theme.


Waiting for the Angular template and type check to finish.

Waiting for the Angular template and type check to finish.

Angular full template and TypeScript compilation passed (NGC FULL TEMPLATE & TYPE CHECK OK).

Redesigned Combine Mechanisms and modularized mechanism output handling so Submechanism from Path and Combine Mechanisms share the same output component:

1. Reusable Mechanism Output Component

  
Created MechanismOutputViewerComponent (HTML, SCSS):
  
  

  
Wraps <app-mechanism-artifact-viewer> (.mech, .sdf, .thm, .corrs, .log tabs + missing reaction patterns alert + 2D SDF viewer), optional 2D catalog details (<app-benson-group-detail>), error banner, and Raw Execution Log with copy support.

  

  
Refactored Submechanism from Path (submechanism-creator.component.ts, submechanism-creator.component.html) to use <app-mechanism-output-viewer> directly.

  
2. Redesigned Combine Mechanisms Interface

Updated combine-submechanisms.component.ts, combine-submechanisms.component.html, and combine-submechanisms.component.scss:


  
Molecule & Mechanism Path Selection:
  
  

  
Uses <app-database-structure-selector> for selecting molecules, grouped Firestore pathway autocomplete + MechanismPathwayTreeComponent + saved Path Set loader (MechanismPathSetsService) for pathways, plus a Supplementary Species field (oxygen default) for generating missing submechanisms.

  
Clicking Check Existence & Add to Lists checks all {molecule}-{path} combinations against the stored mechanisms database (retaining Database Picker & JSON Import/Export as secondary tabs).

  

  
Split Missing vs. Existing Lists with Checkboxes (Default Checked):
  
  

  
Missing Mechanisms panel (left): checkboxes default to checked (All/None controls) with the Generate Missing Mechanisms button underneath. Generates each checked missing mechanism sequentially via runSubmechanismFromPath; as each succeeds, it automatically moves into Existing Mechanisms (remaining checked, tagged generated) and records its artifacts/log for inspection.

  
Existing Mechanisms panel (right): checkboxes default to checked (All/None controls), with the Combined Mechanism Name input field (combined- prefix enforced so the name always starts with combined-) and Generate Combined Mechanism button directly below it (combines only the checked existing mechanisms).

  

  
Unified Output Viewer:
  
  

  
Reuses <app-mechanism-output-viewer> with clickable output switcher pills (SUB / COMBINED) so you can inspect every generated submechanism and the final combined mechanism identically to Submechanism from Path.

  

  
Verification

  
npx ngc --noEmit -p tsconfig.app.json — NGC FULL TEMPLATE & TYPE CHECK OK (pure frontend change; no Docker rebuild required).
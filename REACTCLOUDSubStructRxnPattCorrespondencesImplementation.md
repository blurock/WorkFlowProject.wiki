```
Searched for "(h)(h)(h)cooh"
Viewed subsPeroxy.sdf:85-140
Searched for "c(h)(h)(h)(ooh)"
Viewed subsPeroxy.sdf:530-560
Viewed ROOHFromRO2AndPeroxy.lst:1-40
Searched for "(h)(h)(h)coo."
Viewed subsPeroxy.sdf:30-60
Searched for "peroxyl-radical"
Viewed PeroxyFromHydroPeroxy.lst:1-25
Ran command: `grep -rn '(h)(h)(h)cooh' .`
Used tool: manage_task
Used tool: manage_task
Searched for "(h)(h)(h)cooh"
Ran command: `git status`
Viewed AldehydeHAbstraction.lst:205-241
Searched for "Correspondences"
Searched for "Correspondences"
Searched for "Correspondences"
Viewed %23pats.out%23:5740-5800
Viewed HAbsAlphaKetone.lst:190-291
Viewed HAbstraction.lst:355-415
Viewed HAbstraction.lst:320-355
Viewed read.lst:360-405
Viewed subsPeroxy.rawout:1850-1880
Viewed subsPeroxy.sdf:95-165
Ran command: `ls -la REACTCLOUD/data/mol/subs/subsPeroxy.rawout REACTCLOUD/data/mol/subs/subsPeroxy.sdf`
Viewed ReactionPatternSubstructure.md:115-130
Searched for "ReactionPatternSubstructure"
Viewed generate_reaction_pattern_substructures.py:1-45
Searched for "Summary.csv"
Listed directory setup
Viewed readpats.sh:1-60
Viewed readpats.sh:1-50
Viewed ReadReactionPatterns.inp:1-55
Ran command: `ls -la REACTCLOUD/data/*.dbf REACTCLOUD/data/DB/*.dbf 2>/dev/null`
Edited AldehydeHAbstraction.lst
Viewed HAbsAlphaKetone.lst:195-291
Edited HAbsAlphaKetone.lst
Viewed HAbstraction.lst:360-410
Edited HAbstraction.lst
Viewed HAbstraction.lst:320-365
Edited HAbstraction.lst
Viewed read.lst:360-410
Edited read.lst
Ran command: `grep '(h)(h)(h)cooh' *.lst`
Searched for "(h)(h)(h)cooh"
Ran command: `python3 generate_reaction_pattern_substructures.py`
Searched for "(h)(h)(h)cooh"
Ran command: `git diff REACTCLOUD/data/rxn/rxnpats/ REACTCLOUD/data/rxn1/rxnpats/ REACTCLOUD/rxn/read.lst`
```

All occurrences of `(h)(h)(h)cooh` in the reaction pattern files (`*.lst`) have been replaced with `c(h)(h)(h)(ooh)`, and the atom correspondences and bond parameters have been adjusted.

### Structural Mapping & Correspondence Analysis

In `subsPeroxy.sdf`, the two definitions differ in atom numbering and bond ordering:

* **`(h)(h)(h)cooh`**:
  * Atom 1: `C`
  * Atom 2: `O` (middle)
  * Atom 3: `O` (outer)
  * Atom 4: `H` (bonded to outer oxygen)
  * Atoms 5, 6, 7: `H` (bonded to carbon)
  * Bonds: `1-2`, `2-3`, `3-4` (formed bond, parameter `4`), `1-5`, `1-6`, `1-7` $\rightarrow$ bond parameters: `2 2 4 2 2 2`

* **`c(h)(h)(h)(ooh)`**:
  * Atom 1: `H` (bonded to outer oxygen)
  * Atom 2: `O` (outer)
  * Atom 3: `O` (middle)
  * Atom 4: `C`
  * Atoms 5, 6, 7: `H` (bonded to carbon)
  * Bonds: `1-2` (formed bond, parameter `4`), `2-3`, `3-4`, `4-5`, `4-6`, `4-7` $\rightarrow$ bond parameters: `4 2 2 2 2 2`

Hence, the mapping from `(h)(h)(h)cooh` $\rightarrow$ `c(h)(h)(h)(ooh)` is:
$$\text{Atom Correspondence: } [H_\text{transferred}] \quad [O_\text{outer}] \quad [O_\text{middle}] \quad [C] \quad [H_1] \quad [H_2] \quad [H_3]$$
$$\text{Bond Parameters: } 4\ 2\ 2\ 2\ 2\ 2$$

---

### Files Updated

1. [AldehydeHAbstraction.lst](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats/AldehydeHAbstraction.lst):
   * **`AldehydeHAbstractionCH3O2-(hh)`** (ID 3315) & **`AldehydeHAbstractionCH3O2-(rh)`** (ID 3316)
   * Product: `c(h)(h)(h)(ooh)`
   * Changed correspondences from:
     ```text
     5 6 7 4 8 9 10        2 2 4 2 2 2
     ```
     to:
     ```text
     4 7 6 5 8 9 10        4 2 2 2 2 2
     ```

2. [HAbsAlphaKetone.lst](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats/HAbsAlphaKetone.lst):
   * **IDs 3471, 3472, 3473, 3474, 3475, 3476**
   * Product: `c(h)(h)(h)(ooh)`
   * Changed correspondences from:
     ```text
     8 9 10 7 11 12 13  2 2 4 2 2 2
     ```
     to:
     ```text
     7 10 9 8 11 12 13  4 2 2 2 2 2
     ```

3. [HAbstraction.lst](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats/HAbstraction.lst) (and copies in `data/rxn1/rxnpats/` and `rxn/read.lst`):
   * **IDs 1101, 1102, 1103** (`H-Abstraction-MethylPeroxyl-Primary`, `Secondary`, `Tertiary`)
   * Product: `c(h)(h)(h)(ooh)`
   * Changed correspondences from:
     ```text
     6 7 8 2 9 10 11  2 2 4 2 2 2
     ```
     to:
     ```text
     2 8 7 6 9 10 11  4 2 2 2 2 2
     ```

4. Regenerated [ReactionPatternSubstructure.md](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/ReactionPatternSubstructure.md), `.csv`, `.xls`, and flat summary tables using `generate_reaction_pattern_substructures.py`.
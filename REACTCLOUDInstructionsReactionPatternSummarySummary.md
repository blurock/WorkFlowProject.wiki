Ran command: `python3 -c '
import os
import glob

rxnpats_dir = "/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats"
lst_files = sorted(glob.glob(os.path.join(rxnpats_dir, "*.lst")))

print("Total .lst files in rxnpats:", len(lst_files))

for path in lst_files[:5]:
    fname = os.path.basename(path)
    with open(path, "r", errors="ignore") as f:
        lines = [f.readline().rstrip() for _ in range(25)]
    print(f"\n=== {fname} ===")
    for l in lines:
        print("  ", l)
'`
Ran command: `python3 -c '
import os
import glob
import re
from collections import defaultdict

rxnpats_dir = "/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats"
readpats_path = "/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup/readpats.sh"
test_path = "/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup/test.sh"

def get_stems(path):
    stems = []
    with open(path, "r") as f:
        for line in f:
            l = line.strip()
            if l.startswith("$CHEMPROG") or l.startswith("#$CHEMPROG"):
                parts = l.split()
                if len(parts) >= 2:
                    clean = parts[1].rstrip(".").replace(".lst", "")
                    stems.append(clean)
    return stems

stems_readpats = get_stems(readpats_path)
stems_test = get_stems(test_path)

print("Stems in readpats.sh:", len(stems_readpats))
print("Stems in test.sh:", len(stems_test))

all_stems = stems_readpats + stems_test
unique_stems = []
seen = set()
for s in all_stems:
    if s not in seen:
        seen.add(s)
        unique_stems.append(s)

print(f"Total unique referenced pattern stems: {len(unique_stems)}")

# Check existing .lst files in directory vs referenced
existing_in_dir = set(f[:-4] for f in os.listdir(rxnpats_dir) if f.endswith(".lst"))
print(f"Total .lst files in {rxnpats_dir}: {len(existing_in_dir)}")

missing_from_scripts = sorted(list(existing_in_dir - set(unique_stems)))
print(f"Files in directory missing from both scripts ({len(missing_from_scripts)}):")
for m in missing_from_scripts:
    print("  ", m + ".lst")
'`
Ran command: `python3 -c '
import os
import glob
import re

rxnpats_dir = "/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats"
lst_files = sorted(glob.glob(os.path.join(rxnpats_dir, "*.lst")))

def extract_rxn_patterns(path):
    pats = []
    with open(path, "r", errors="ignore") as f:
        for line in f:
            l = line.strip()
            # Ignore comments starting with % or - or > or $$$$
            if not l or l.startswith("%") or l.startswith("-") or l.startswith(">") or l.startswith("$"):
                continue
            # Reaction pattern definition lines usually start with pattern name, e.g. Name-(hh)(hh)\ or Name-(hh)\
            # or contain reactant = product
            # e.g., "AddHydroxylToPropene-(hh)(h)(hhh)\"
            # or "olefin-(hh)(hh) hydrogen-radical = ..."
            if "=" in l:
                # This is the reaction equation line
                continue
            if "\\" in l or re.search(r"-[(\[a-zA-Z0-9_]+", l):
                clean_name = l.rstrip("\\").strip()
                # Check if it looks like a pattern name (contains -ID or similar? No, pattern name comes before ID)
                if not clean_name.startswith("Standard") and not clean_name.startswith("Type"):
                    pats.append(clean_name)
    return pats

for path in lst_files[:15]:
    fname = os.path.basename(path)
    pats = extract_rxn_patterns(path)
    print(f"\n=== {fname} ({len(pats)} patterns) ===")
    for p in pats[:6]:
        print("  ", p)
'`
Ran command: `python3 -c '
path = "/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats/AldehydeHAbstraction.lst"
with open(path, "r", errors="ignore") as f:
    lines = f.readlines()

print("First 35 lines of AldehydeHAbstraction.lst:")
for l in lines[:35]:
    print(repr(l.rstrip()))
'`
Ran command: `python3 -c '
import os
import glob
import re

rxnpats_dir = "/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats"
lst_files = sorted(glob.glob(os.path.join(rxnpats_dir, "*.lst")))

def extract_patterns_from_file(path):
    patterns = []
    with open(path, "r", errors="ignore") as f:
        content = f.read()
    
    blocks = content.split("$$$$")
    for block in blocks:
        lines = block.strip().splitlines()
        for line in lines:
            l = line.strip()
            if not l or l.startswith("%") or l.startswith("-") or l.startswith(">"):
                continue
            # First non-metadata line in block
            # If line has backslash, remove it
            l_clean = l.rstrip("\\").strip()
            # If line contains "=", the pattern name is the first token before whitespace or =
            parts = l_clean.split()
            if parts:
                pname = parts[0]
                # Filter out accidental non-pattern tokens if any
                if not pname.startswith("Standard") and not pname.startswith("Type") and not pname.startswith("Symmetry"):
                    patterns.append(pname)
            break
    return patterns

total_patterns = 0
file_patterns = {}
for path in lst_files:
    fname = os.path.basename(path)
    pats = extract_patterns_from_file(path)
    file_patterns[fname] = pats
    total_patterns += len(pats)

print(f"Parsed {len(file_patterns)} files.")
print(f"Total reaction patterns extracted: {total_patterns}")

empty_files = [f for f, p in file_patterns.items() if len(p) == 0]
print(f"Files with 0 patterns ({len(empty_files)}):", empty_files)

print("\n--- Sample output from 10 files ---")
for fname, pats in list(file_patterns.items())[:10]:
    print(f"\n{fname} ({len(pats)} patterns):")
    print("  ", pats[:5])
'`
Ran command: `python3 -c '
import os
import glob
import re
from collections import defaultdict

rxnpats_dir = "/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats"
readpats_path = "/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup/readpats.sh"
test_path = "/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup/test.sh"

def get_stems(path):
    stems = []
    with open(path, "r") as f:
        for line in f:
            l = line.strip()
            if l.startswith("$CHEMPROG") or l.startswith("#$CHEMPROG"):
                parts = l.split()
                if len(parts) >= 2:
                    clean = parts[1].rstrip(".").replace(".lst", "")
                    stems.append(clean)
    return stems

all_stems = get_stems(readpats_path) + get_stems(test_path)
unique_stems = []
seen = set()
for s in all_stems:
    if s not in seen:
        seen.add(s)
        unique_stems.append(s)

# Also check any file in rxnpats directory
all_dir_files = sorted([f[:-4] for f in os.listdir(rxnpats_dir) if f.endswith(".lst")])
for s in all_dir_files:
    if s not in seen:
        seen.add(s)
        unique_stems.append(s)

def pat_name_to_class(name):
    # Match parenthesized patterns e.g. (hh) or (HH) or (rh) or (QQ)
    def repl_paren(m):
        content = m.group(1)
        lower_c = content.lower()
        if all(c in "hr" for c in lower_c) and len(content) > 0:
            return "(" + "X" * len(content) + ")"
        elif all(c in "q" for c in lower_c) and len(content) > 0:
            return "(" + "Q" * len(content) + ")"
        elif all(c in "hrq" for c in lower_c) and len(content) > 0:
            return "(" + "Q" * len(content) + ")"
        return m.group(0)
    
    res = re.sub(r"\(([a-zA-Z]+)\)", repl_paren, name)
    
    # Also match suffix patterns like -HHH or -RHH or -QQQ after a dash if not parenthesized
    def repl_dash(m):
        prefix = m.group(1)
        content = m.group(2)
        lower_c = content.lower()
        if all(c in "hr" for c in lower_c) and len(content) > 0:
            return prefix + "X" * len(content)
        elif all(c in "q" for c in lower_c) and len(content) > 0:
            return prefix + "Q" * len(content)
        return m.group(0)

    res = re.sub(r"(-)([HRQhrq]{2,4})$", repl_dash, res)
    return res

def extract_patterns_from_file(path):
    patterns = []
    with open(path, "r", errors="ignore") as f:
        content = f.read()
    
    blocks = content.split("$$$$")
    for block in blocks:
        lines = block.strip().splitlines()
        for line in lines:
            l = line.strip()
            if not l or l.startswith("%") or l.startswith("-") or l.startswith(">"):
                continue
            l_clean = l.rstrip("\\").strip()
            parts = l_clean.split()
            if parts:
                pname = parts[0]
                if not pname.startswith("Standard") and not pname.startswith("Type") and not pname.startswith("Symmetry"):
                    patterns.append(pname)
            break
    return patterns

class_file_map = defaultdict(list)
pat_file_map = defaultdict(list)
file_class_pats = defaultdict(lambda: defaultdict(list))

for stem in unique_stems:
    fname = stem + ".lst"
    path = os.path.join(rxnpats_dir, fname)
    if not os.path.exists(path):
        continue
    pats = extract_patterns_from_file(path)
    for p in pats:
        cname = pat_name_to_class(p)
        file_class_pats[fname][cname].append(p)
        class_file_map[cname].append(fname)
        pat_file_map[p].append(fname)

dup_classes = set(c for c, f_list in class_file_map.items() if len(set(f_list)) > 1)
dup_pats = set(p for p, f_list in pat_file_map.items() if len(f_list) > 1)
q_classes = set(c for c in class_file_map.keys() if "q" in c.lower() or "Q" in c)

print(f"Total pattern files processed: {len(file_class_pats)}")
print(f"Total unique pattern classes: {len(class_file_map)}")
print(f"Total Q-classes: {len(q_classes)}")
print(f"Total duplicate classes (appearing in >1 file): {len(dup_classes)}")
print(f"Total duplicate pattern names: {len(dup_pats)}")

print("\n--- Duplicate Classes ---")
for c in sorted(dup_classes):
    print(f"  Class: {c} | Files: {sorted(list(set(class_file_map[c])))}")

print("\n--- Duplicate Patterns ---")
for p in sorted(dup_pats):
    print(f"  Pattern: {p} | Files: {sorted(list(set(pat_file_map[p])))}")
'`
Created generate_reaction_pattern_summary.py
Ran command: `chmod +x /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/generate_reaction_pattern_summary.py`
Ran command: `python3 /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/generate_reaction_pattern_summary.py`
Created generate_reaction_pattern_summary.sh
Ran command: `chmod +x /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/generate_reaction_pattern_summary.sh`
Ran command: `head -n 25 /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/ReactionPatternSummary.csv`

The Reaction Pattern Summary has been generated across all 108 `.lst` files in [rxnpats](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats) using [readpats.sh](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup/readpats.sh) and [test.sh](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup/test.sh) as references.

### Generated Reaction Pattern Summary Files
- **[ReactionPatternSummary.xls](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/ReactionPatternSummary.xls)** *(Recommended for Excel)*:
  - Formatted HTML spreadsheet table for Excel with **blue font for Q-classes**, **red font for duplicate classes**, dark blue headers, and clean cell borders.
- **[ReactionPatternSummary.csv](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/ReactionPatternSummary.csv)** & **[ReactionPatternSummary](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/ReactionPatternSummary)**:
  - Flat 1-row-per-reaction-pattern CSV format for clean Excel import, filtering, and sorting (`Filename, Class Name, Reaction Pattern, Status`).
- **[ReactionPatternSummary.md](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/ReactionPatternSummary.md)**:
  - Markdown summary table with color-coded class rendering.

---

### Standalone Generator Scripts
You can re-run the Reaction Pattern Summary generation at any time by executing:

```bash
python3 /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/generate_reaction_pattern_summary.py
```

or via the shell script wrapper:

```csh
/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/generate_reaction_pattern_summary.sh
```

---

### Analysis Overview
- **Files Processed**: 108 `.lst` files.
- **Total Reaction Patterns**: 1,217 individual reaction pattern definitions.
- **Total Pattern Classes**: 240 distinct classes.
- **Q-Classes (26)**: Classes containing `Q`/`q` substitutions (highlighted in **blue**).
- **Duplicate Classes (4)**: Classes defined across multiple `.lst` files (highlighted in **red**):
  1. `Decomp-(XXX)(XXX)`: present in [Decomposition.lst](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats/Decomposition.lst) and [DecompositionCurran.lst](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats/DecompositionCurran.lst).
  2. `HLossDecomposition-(XXX)`: present in [HLoseFromCarbon.lst](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats/HLoseFromCarbon.lst) and [HLossDecomposition.lst](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats/HLossDecomposition.lst).
  3. `KetoneAdditionOH-Alpha-(X)(XX)`: present in [KetoneAdditionOH-Alpha.lst](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats/KetoneAdditionOH-Alpha.lst) and [KetoneAdditionOH-Beta.lst](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats/KetoneAdditionOH-Beta.lst).
  4. `OlefinGammaHydroPeroxyAlphaRadicalFormation-(X)(XX)(XX)`: present in [OlefinGammaHydroPeroxyAlphaRadicalDecomp.lst](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats/OlefinGammaHydroPeroxyAlphaRadicalDecomp.lst) and [OlefinGammaHydroPeroxyAlphaRadicalFormation.lst](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/data/rxn/rxnpats/OlefinGammaHydroPeroxyAlphaRadicalFormation.lst).
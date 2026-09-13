




```
#!/bin/csh
# ---------------------------------------------------------------------------
# Script to regenerate Substructure Summary outputs
# ---------------------------------------------------------------------------
python3 $REACTROOT/programs/generate_substructure_summary.py
```

# Summary
Listed directory programs
Created generate_substructure_summary.py
Ran command: `chmod +x /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/generate_substructure_summary.py`
Ran command: `python3 /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/generate_substructure_summary.py`
Created generate_substructure_summary.sh
Ran command: `chmod +x /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/generate_substructure_summary.sh`

The procedure to generate the summary has been packaged into a standalone Python script:

### Generated Scripts
- **[generate_substructure_summary.py](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/generate_substructure_summary.py)**: Standalone executable Python script.
- **[generate_substructure_summary.sh](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/generate_substructure_summary.sh)**: Shell wrapper script.

---

### How to Re-Run the Summary
Whenever changes are made to setup scripts or `.sdf` substructure files, you can regenerate all summary outputs (`Summary.csv`, `Summary.xls`, `Summary.md`, `Summary`) by running:

```bash
python3 /Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/generate_substructure_summary.py
```

or using the shell wrapper:

```csh
/Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/generate_substructure_summary.sh
```

---

### Features of the Script
1. **Dynamic Paths**: Automatically uses `$REACTROOT` if set, or resolves relative to `REACTCLOUD/programs/`.
2. **Parses Setup Scripts**: Dynamically extracts list of `.sdf` files from [readsubsset.sh](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup/readsubsset.sh) and [extrasubs.sh](file:///Users/edwardblurock/git/WorkFlowProject/REACTCLOUD/programs/setup/extrasubs.sh).
3. **Group Classes & Q-Classes**: Converts parenthesized `h`/`r` groups to `X` classes and parenthesized `q` groups to `Q` classes.
4. **Detects Duplicates**: Identifies classes and individual substructures duplicated across files.
5. **Generates All Outputs**:
   - `Summary.csv`: Flat CSV (1 row per substructure, Excel compatible).
   - `Summary.xls`: Styled Excel HTML file with **blue text for Q-classes** and **red text for duplicates**.
   - `Summary.md`: Markdown summary table.
   - `Summary`: Plain flat CSV file.
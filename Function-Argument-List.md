## Groups of functions

- Import functions
- Data harmonisation functions 
- Process start functions
- Visualisation functions
- export and report functions
- Help and support functions
- Sample data example functions

## Function per step 

### Alignment between classifications

- [ ] Class for look up tables 
- [ ] Functions to filter not eligible units from

### Membership matrix

- [x] Class for membership tables
- [X] Check membership values
- [ ] Check valid source and target units
- [ ] Summarise membership by interpreter and round

### Per round assessment

Metrics and visualisation for one round/multiple observers

### Inter round assessment

Metrics and visualisation between rounds

### Membership aggregation

- [ ] Simple aggregation per target unit
- [ ] Best candidate (majority vote)
- [ ] Support for best candidate (max membership value)
- [ ] Agreement or disagreement between interpreters/rounds

### Spatial export / mapping

This is mostly through spatial packages such as `sf`, `terra`, or `fasterize`. We wont develop function here, but will show examples in the notebook.


### Table

| Function | File | What it does |
|---|---|---|
| `membership_tbl()` | `membership_tables.R` | Creates a membership table and records which column is source, target, membership and interpreter |
| `as_membership_tbl()` | `membership_tables.R` | Same, then validates it |
| `check_membership()` | `membership_tables.R` | Checks that membership is numeric, has no NA, and lies within 0–1 |
| `validate_membership()` | `membership_tables.R` | Stops with an error if the checks fail |
| `print.membership_tbl()` | `membership_tables.R` | Prints the column mapping header |
| `print.membership_check()` | `membership_tables.R` | Prints the check results with ✓ and ✗ |
| `import_paired_membership()` | `membership_tables.R` | Turns paired-column data (`efg_1`, `memb_1`, …) into long format |
| `standardise_xref_pairs()` | `import_xref.R` | Renames `GET1`/`GET1_p` to `efg_1`/`memb_1` |
| `membership_tile_plot()` | `membership_tile_plot.R` | Tile plot of interpreter × target membership for one source |
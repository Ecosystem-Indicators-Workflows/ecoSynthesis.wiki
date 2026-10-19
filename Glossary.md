### Glossary

| Term | Column | Definition |
|---|---|---|
| **Cross-reference (xref)** | — | A table that links units of one classification to units of another, recording how strongly each pair corresponds. |
| **Source** | — | The classification being cross-referenced *from*. Here it is TASVEG 5.0, the Tasmanian vegetation mapping. There is one source in this data, so the notebook doesn't need a `source` column. |
| **Source unit / unit** | `VEGCODE` | One mapping unit of the source classification, identified by its TASVEG code (e.g. `AHL`). Each unit is assessed separately. |
| **Target** | `efg` | The classification being cross-referenced *to*: an Ecosystem Functional Group (EFG) of the IUCN Global Ecosystem Typology. Codes are realm + biome + group, e.g. `T2.6` (terrestrial), `F2.2` (freshwater), `MT1.3` (marine–terrestrial shoreline), `TF1.6` (terrestrial–freshwater wetland), `MFT1.3` (marine–freshwater–terrestrial). |
| **Interpreter** | `interpreter` | The person who made the assessment, identified by initials (AK, AL, JB, MGT). Initially, each interpreter works independently, and their assessments are compared, not merged. In the final steps, their assessments are merged to create a synthesis assessment.  |
| **Membership** | `memb` | An interpreter's estimate of how much of a source unit corresponds to a target group, from 0 (none) to 1 (all of it). One unit can be split across several targets, so an interpreter's memberships for a unit should sum to 1. |
| **Assigned / not assigned** | — | A target is *assigned* when the interpreter lists it for the unit with a membership above 0. A target listed by another interpreter but not by this one is *not assigned* and is treated as 0. |
| **Not assessed** | — | The interpreter gave no record for the unit at all. This is different from "not assigned" and is never filled with 0. |
| **Record** | one row | One interpreter's membership for one unit and one target. Long format means one record per row. |
| **Profile** | — | An interpreter's full set of memberships for one unit, across every target that any interpreter used for that unit. |
| **Matrix table** | `membership_matrix` | The data reshaped wide: one row per unit and interpreter, one column per target group. |
| **Dissimilarity** | `dissimilarity` | How different two interpreters' profiles are for a unit: ½ × the sum of absolute differences, i.e. the share of membership that would have to move to make them identical. 0 = identical, 1 = no shared membership. |
| **Similarity** | `similarity` | 1 − dissimilarity. 1 = identical profiles, 0 = no overlap. |
| **Identical** | `share_identical` | Two profiles with a dissimilarity of essentially 0 (below 0.001). |
| **Interpreter pair** | `interpreter_a`, `interpreter_b` | Two interpreters compared on the same unit. With four interpreters there are six pairs. |
| **Contested unit** | `unit_disagreement` | A unit where interpreters disagree. Units are ranked by their mean dissimilarity across all interpreter pairs. |
| **Data checks** | `check_*` | Problems that are reported but not fixed: missing membership values, target codes that don't match valid ids in the target classification, and totals per unit and interpreter that aren't 1. |
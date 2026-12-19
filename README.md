# Data for: rule-based generation of supply-duct trees in single rooms

This repository holds the data of the article (journal reference to be added on publication). It contains data only, no code.

It contains:

- the definitions of 14 of the 16 development rooms and of the 12 held-out rooms (room polygons, columns, diffuser positions and airflows); the geometry of the two development rooms redrawn from published figures, T-01 and L-01, is not included (see "Third-party material"),
- the evaluated unit positions (40 development, 32 held-out),
- the outlets from which the layouts of the proposed method were evaluated at the six positions where they differ from the specified outlet,
- the line segments of every layout of every method in the main development and held-out experiments, except the layouts of T-01 and L-01,
- the results of the geometric checks for every evaluated position,
- the hydraulic results for all complete, loop-free layouts,
- the full-precision room vectors of the paired tests (Table S4 of the Supplementary material).

## Files

| File | Rows | Content |
|---|---|---|
| `rooms/development_rooms.json` | 16 rooms | Room polygon, columns and diffusers of 14 development rooms; a record without geometry for T-01 and L-01 |
| `rooms/heldout_rooms.json` | 12 rooms | The same for the held-out rooms |
| `unit_positions/development_unit_positions.csv` | 40 | Unit positions evaluated in the development rooms |
| `unit_positions/heldout_unit_positions.csv` | 32 | Unit positions evaluated in the held-out rooms |
| `unit_positions/evaluated_outlets.csv` | 6 | Method-specific exceptions to the outlet: the six positions at which the layout of `this_work` was evaluated from another outlet (added in v1.0.1) |
| `layouts/development_segments.csv` | 5,760 | Line segments of every layout of the five methods, development rooms except T-01 and L-01 |
| `layouts/heldout_segments.csv` | 6,310 | The same, held-out rooms |
| `checks/development_checks.csv` | 200 (5 methods × 40) | Common-checker results per method and position |
| `checks/heldout_checks.csv` | 160 (5 × 32) | The same, held-out rooms |
| `hydraulics/development_hydraulics.csv` | 172 | Shape and hydraulic measures of every complete, loop-free layout |
| `hydraulics/heldout_hydraulics.csv` | 137 | The same, held-out rooms |
| `room_vectors/paired_test_room_vectors.csv` | 100 | Room vectors of the eight paired Wilcoxon tests, at the precision passed to the test |

All files are UTF-8. CSV files use a comma as separator and a point as decimal mark. `true` / `false` are booleans. An empty cell means no value.

## Conventions

- **Units.** Lengths and coordinates in metres (m), airflow in litres per second (L/s), diffuser neck size in inches, pressure in pascals (Pa), duct surface in square metres (m²), angles in degrees.
- **Coordinates.** Plan coordinates of each room in its own Cartesian frame, x to the right and y up, in metres. There is no common origin between rooms. All data are two-dimensional centre-lines on plan.
- **Rooms.** A room is named by its identifier (development: N-xx, T-01, L-01 and `Test room 1b`; held-out: H-01 to H-12). `factor` is the layout factor of the article (F1 to F7, Tables 5 and 10).
- **Positions.** A unit position is named by its room and its number `position`. A position keeps the number it had before mirror and rotation duplicates were removed (Section 3.3 of the article), so the numbers of a room may skip (for example H-12 has positions 1, 2 and 4). A position is identified by the pair (`room`, `position`) within its room set.
- **Methods.** `this_work` = the proposed method; `liang_reimpl` = re-implementation of Liang et al. (2023) in this study; `tang_reimpl` = re-implementation of Tang et al. (2025) in this study, strict reading; `steiner_pure` = Steiner baseline, pure; `steiner_leaf` = Steiner baseline with each diffuser as a leaf (the reference for normalised length).
- **Main experiments only.** Every layout starts at an outlet face with zero initial duct length ("tree from the outlet face"), without perturbation of the inputs. The outlet is the one of `unit_positions/*_unit_positions.csv`, except for the six rows of `unit_positions/evaluated_outlets.csv`.

## Field descriptions

### `rooms/*_rooms.json`

`rooms` is a list. Each room has:

- `room`, `factor`.
- `polygon`: list of `[x, y]` vertices of the room boundary, in order. The polygon is closed implicitly (the last vertex joins the first). Curved walls are given as polylines.
- `columns`: list of square columns, each `{x, y, side}` = centre and side length.
- `diffusers`: list of `{id, x, y, shape, neck_size_in, airflow_L_s}` = diffuser identifier, centre, shape (all square), neck size in inches and design airflow.

T-01 and L-01 have a shorter record instead: `geometry_included` = `false`, `source_figure` (the published figure the room was redrawn from), `diffuser_count`, `diffuser_shape`, `neck_size_in` and `airflow_L_s` (the same for every diffuser of the room). Their `polygon` and `diffusers` are not given.

### `unit_positions/*_unit_positions.csv`

| Field | Meaning |
|---|---|
| `room`, `factor`, `position` | As above |
| `unit_x_m`, `unit_y_m` | Centre of the unit body on plan |
| `discharge_angle_deg` | Discharge direction, counter-clockwise from the +x axis |
| `unit_width_m` | Unit width, across the discharge direction |
| `unit_depth_m` | Unit depth, along the discharge direction |
| `outlet_x_m`, `outlet_y_m` | The outlet (middle of the outlet face) = centre + depth/2 along the discharge direction, computed from the four fields above. This is the specified outlet. It is the root of every layout except the six listed in `evaluated_outlets.csv`. In the layouts it appears rounded to 0.01 m. |
| `initial_duct_length_m` | 0 for every position of the main experiments |

The units are given by their dimensions only. The positions come from the placement rule of the article (Section 2.1, Supplementary Note S7), except in T-01, L-01 and Test room 1b, where the unit and its position were specified manually (Section 3.3). The unit positions of T-01 and L-01 are given in the frame of the redrawn room, whose geometry is not included.

### `unit_positions/evaluated_outlets.csv`

In the two rooms routed in a turned frame, N-09 and H-08, the proposed method selects the discharge direction along an axis of the frame. At six positions this direction differs from the specified one. The unit centre is unchanged. The checks and the hydraulic evaluation of `this_work` at these positions start from the outlet computed from the selected direction (centre + depth/2 along that direction). The other four methods start from the specified outlet at every position. The connection between the specified outlet and the evaluated outlet was not modelled, checked or included in the pressure loss, and the file does not say that the unit can be installed in the selected direction.

| Field | Meaning |
|---|---|
| `room`, `position`, `method` | As above; `method` is `this_work` in every row |
| `specified_discharge_angle_deg` | `discharge_angle_deg` of the unit-position file |
| `evaluated_discharge_angle_deg` | Direction selected by the method, used to compute the evaluated outlet |
| `evaluated_outlet_x_m`, `evaluated_outlet_y_m` | Root of the layout of `this_work` at this position |

Default rule: a method, room and position not listed in this file starts at `outlet_x_m`, `outlet_y_m` of the unit-position file. With the specified outlet instead, the layouts of `this_work` at N-09 positions 1 and 2 and H-08 positions 4 and 5 lie more than 50 mm from the outlet, the attachment tolerance of the checker.

Sensitivity filter of the article: the analysis restricted to coinciding outlets removes these six positions (N-09 positions 1 and 2; H-08 positions 1, 2, 4 and 5) for all five methods and keeps every other row of the check and hydraulic files unchanged.
### `layouts/*_segments.csv`

One row per straight line segment of a layout.

| Field | Meaning |
|---|---|
| `method`, `room`, `position` | Layout identifier |
| `segment` | Order of the segment in the stored layout (1, 2, ...). The order has no meaning for the checks. |
| `x1_m`, `y1_m`, `x2_m`, `y2_m` | End points of the centre-line segment |
| `role` | The label the method attached to the segment, where the stored layout has one (for example `main`, `tree`, `secondary`, `terminal`, `branch`, `row`, `principal`). The labels are method-specific and informational. The checker and the evaluator do not use them. |

A layout is the set of its segments. The common checker reads only these segments, the room and the unit (Section 3.5). Segments may touch, cross or overlap. Where segments overlap, the checker counts the shared length once, so the sum of the segment lengths can exceed `length_m` of the checks file (this occurs in layouts of `tang_reimpl`). Curved runs are stored as chords.

`tang_reimpl` returns no layout when no alternative passes its own rules. Such positions have no rows in the segment files and are incomplete in the checks files (16 of 40 development positions and 14 of 32 held-out positions). The alternatives rejected by that method are not included. No segments are given for T-01 and L-01, for any method, because the segment end points would repeat the diffuser positions of the redrawn rooms; their rows in the checks, hydraulics and room-vector files are complete.

### `checks/*_checks.csv`

Results of the common checker (Table 6 of the article), one row per method and evaluated position.

| Field | Meaning |
|---|---|
| `run_error` | `true` if the method stopped with an error (none in these runs) |
| `complete` | Check 1: every diffuser is reached from the outlet |
| `loops` | Check 2: number of independent rings in the graph |
| `crossings` | Check 3: number of crossings on a ring |
| `outside` | Check 4: number of sampled points outside the room |
| `on_wall_m` | Check 5: length of line within 0.02 m of a wall, in m, stored when the check fails (above 0.3 m); 0 otherwise |
| `over_diffuser` | Check 6: number of diffusers with a line over them |
| `not_connected` | Number of diffusers not reached from the outlet |
| `through_column` | Check 7: number of lines through a column (exact segment–rectangle test, zero clearance) |
| `clean` | Complete and no defect in checks 2–7 (the definition used in the article) |
| `eligible` | Complete and loop-free, with hydraulic results; the layout appears in the hydraulics file |
| `length_m` | Centre-line length of the layout graph, overlapping lines counted once, rounded to 0.01 m; empty when there is no layout |
| `frame` | `this_work` only: the aligned frame used for the room (`turn` = turned frame, `rings` = ring frame, Section 2.5); empty = the room axes |

A position counts as failing a check when the corresponding number is greater than zero. As in the article, checks 2–7 are counted over complete positions. A room is *solved* by a method when at least one of its positions is clean.

### `hydraulics/*_hydraulics.csv`

One row per eligible (complete, loop-free) layout. Values from the common sizing rule and hydraulic evaluator of Appendix A of the article and Supplementary Note S4, with the SMACNA angle factor for bends and a terminal loss C = 50 Pa at every diffuser.

| Field | Meaning |
|---|---|
| `length_m` | Centre-line length, as in the checks file |
| `length_to_steiner_leaf` | `length_m` divided by the length of the `steiner_leaf` layout at the same position |
| `critical_path_loss_Pa` | Highest path pressure loss Δp_max, to 0.1 Pa (as stored and used in the article) |
| `critical_path_loss_Pa_unrounded` | The same, unrounded |
| `lowest_path_loss_Pa`, `lowest_path_loss_Pa_unrounded` | Lowest path pressure loss, rounded to 0.1 Pa and unrounded |
| `worst_path_unbalance_pct` | U_max = (Δp_max − lowest path loss) / Δp_max × 100 %, to 0.1 % (Section 3.7) |
| `mean_balancing_pct` | Mean balancing percentage over the non-critical paths, to 0.1 % (Section 3.7) |
| `duct_surface_m2` | Σ 2(w + h)L over all sized sections, to 0.01 m² |
| `elbows_90`, `elbows_other` | Number of 90° bends and of bends of other angles |
| `tees`, `four_way_junctions` | Number of tees and of four-way junctions |
| `path_min_m`, `path_max_m` | Shortest and longest centre-line path from the outlet to a diffuser |
| `path_min_to_max` | `path_min_m` / `path_max_m` (the path ratio of Section 4) |

### `room_vectors/paired_test_room_vectors.csv`

Room vectors of the paired tests of Table S2 (development rooms), as listed in Table S4, at full precision.

| Field | Meaning |
|---|---|
| `comparator` | `liang_reimpl` or `tang_reimpl` |
| `measure` | `length_to_steiner_leaf`, `critical_path_loss_Pa`, `worst_path_unbalance_pct` or `duct_surface_m2` |
| `room`, `paired_positions` | Room and number of positions eligible for both methods |
| `A_r_this_work` | Median of `this_work` over the paired positions of the room |
| `B_r_comparator` | The same for the comparator |
| `d_r` | A_r − B_r, the value passed to the Wilcoxon signed-rank test |

The medians are taken over the stored per-position values of the hydraulics file, so the vectors can be rebuilt from `hydraulics/development_hydraulics.csv`.

## Mapping to the article

| Article | Files |
|---|---|
| Tables 5 and 10, rooms and positions | `rooms/`, `unit_positions/` |
| Table 7 (development feasibility), Table 8 and Table S22 (by factor and by room) | `checks/development_checks.csv` |
| Table 10 (held-out feasibility by room) | `checks/heldout_checks.csv` |
| Table 9 (development shape and hydraulics), Note S2, Spearman correlations of the path ratio | `hydraulics/development_hydraulics.csv` |
| Table 11 (held-out shape and hydraulics) | `hydraulics/heldout_hydraulics.csv` |
| Tables S2 and S4 (paired tests and room vectors) | `room_vectors/paired_test_room_vectors.csv` |
| Every layout of the main experiments (Figs. 9 and S1 show some of them) | `layouts/` |

The counts of Tables 7 and 10, the eligible counts of Tables 9 and 11, the medians of Tables 9 and 11 and the samples and median differences of Tables S2a–S2b can be recomputed from these files alone. The checks and the hydraulic evaluation themselves can be repeated from the layouts for every room except T-01 and L-01 (2 of the 40 development positions).

## Not included

- The inputs and layouts of the ablation, sensitivity and robustness runs (Section 4 and Tables S3, S5 and S6), the frame tests and the scaling series.
- Any code: the routing code of this work is part of a commercial software product, and the re-implementations of the comparators, the common checker and the hydraulic evaluator are not publicly distributed (Supplementary Note S3.5). The checks (Section 3.5, Table 6) and the evaluator (Appendix A, Supplementary Note S4) are specified in the article so that an independent implementation can repeat them on these layouts.
- The layouts cannot be regenerated from the room inputs without the routing implementations.
- Run times, intermediate states of the methods, and the alternatives a method rejected.
- The room outline, the diffuser positions and the layout segments of T-01 and L-01 (see "Third-party material").

## Third-party material

Two development rooms of the article are redrawn from published figures: **T-01** from X. Tang, J. Zhang, B. Hou, An optimization design method for ductwork of air distribution systems in open spaces, Build. Environ. 271 (2025) 112596, https://doi.org/10.1016/j.buildenv.2025.112596, Fig. 2, and **L-01** from R. Liang, C. Wang, P. Wang, S. Yoon, Realization of rule-based automated design for HVAC duct layout, J. Build. Eng. 80 (2023) 107946, https://doi.org/10.1016/j.jobe.2023.107946, Fig. 31. Their room outlines (`polygon`) and diffuser positions (`diffusers`: `x`, `y`) are not distributed in this dataset. All five methods were evaluated on these two rooms. The segments of the resulting layouts are withheld because their endpoints reproduce the diffuser positions. The two figures show the plans; neither gives dimensions, and the scale used in the article was set in that study (Supplementary Table S1 and Fig. S1 of the article give the diffuser spacing and the overall extents). The airflow of 125 L/s per diffuser of T-01 is the value stated by Tang et al.

All other rooms were defined for this study. The unit positions, the check results, the hydraulic results and the room vectors of T-01 and L-01 were generated in this study and are included.

## Version history

- **v1.0.1** (19 Dec 2026): added `unit_positions/evaluated_outlets.csv` and corrected the description of `outlet_x_m`, `outlet_y_m`, which v1.0.0 called the root of every layout. No other file changed.
- **v1.0.0** (19 Dec 2026): first release.

## Licence

The dataset is licensed under CC BY 4.0 (see `LICENSE`).

## Citation

Please cite the article (reference to be added on publication) and this release.

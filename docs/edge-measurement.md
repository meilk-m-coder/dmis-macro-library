# Edge / Trim Point Measurement

## Scope and status

`EDGE_POINT_MEASURE` is the trim-point measurement strategy in the DMIS Macro Library for WM | Quartis (DMIS 5.2). It accepts an existing nominal `FEAT/EDGEPT`, measures technical auxiliary geometry, and produces a point result using the original feature name.

The macro is part of the current development branch `feature/edge-measurement`. The original nine standard integration scenarios have Quartis DMO artifacts; the artificial-tilt diagnostic is historical and uses a separate test-only library. **This documentation is not a production safety approval.**

## Interface

```dmis
CALL/M(EDGE_POINT_MEASURE),$
  edge_point_name,$
  vector_convention,$
  inverse_direction,$
  thickness,$
  moffset,$
  probing_depth,$
  dist_form_pt,$
  clearance_distance,$
  surface_point_count,$
  surface_point_distance,$
  ref_x,$
  ref_y,$
  ref_z
```

| Parameter | Purpose |
|---|---|
| `edge_point_name` | Name of the nominal `FEAT/EDGEPT`, passed as a character string. |
| `vector_convention` | Material/vector convention: `0` = outward/standard (VW-style); `1` = through-material (Daimler-style). |
| `inverse_direction` | `0` = default side; `1` = opposite side. |
| `thickness` | Material thickness used for the selected side/convention. |
| `moffset` | Technical surface measurement offset; must not remain as a false result deviation. |
| `probing_depth` | Depth of the technical edge probing position relative to the surface geometry. |
| `dist_form_pt` | Spacing used to establish the auxiliary form/surface geometry. |
| `clearance_distance` | Clearance used in the macro's approach/travel logic; machine-dependent and safety-critical. |
| `surface_point_count` | Fewer than 3 selects the single-form-point strategy; 3 or more selects a surrounding plane. |
| `surface_point_distance` | Radius of the surrounding surface probing pattern. |
| `ref_x`, `ref_y`, `ref_z` | Optional reference feature names for independent X/Y/Z deviations; `''` disables the corresponding reference. |

Parameter meanings are based on the submitted implementation and examples. Always use the actual library version corresponding to a test run; these values are not a universal DMIS standard API.

## Conceptual processing sequence

```text
Nominal EDGEPT (F)
       |
       v
Read nominal coordinates and vectors
       |
       v
Determine reference XYZ deviations
       |
       v
Apply vector convention, side, thickness and moffset
       |
       v
Measure auxiliary form/surface geometry
       |                   |
       | single form point | surrounding plane
       v                   v
Technical edge probing point and actual surface direction
       |
       v
Correct technical offsets / construct output POINT
       |
       v
Actual result (FA) with original feature name
```

## Feature identity and auxiliary features

The nominal input is an edge point, but the output is a constructed point. The implementation uses generated auxiliary names with these suffixes:

| Suffix | Role |
|---|---|
| `_FORM` | Form/surface support geometry used by the measurement strategy. |
| `_PLN` | Surrounding plane when surface point count is at least 3. |
| `_MEAS` | Technical edge measurement point, before final result correction. |

The helper features should not be interpreted as additional independent customer measurement results. Their nominal definitions account for the technical measurement geometry so that planned offsets do not automatically appear as deviations.

## Reference compensation

For each nonempty reference name, the corresponding coordinate correction is:

```text
reference_offset_axis = actual_reference_axis - nominal_reference_axis
```

The reference corrections are applied to the technical probing positions, including auxiliary surface points. They are **not subtracted from the final point result**. This preserves the measured displacement of the referenced workpiece. Reference features must already have valid nominal and actual values.

The DMO exports for the referenced-deviation cases provide recorded final XYZ deviations, including `(-5, +5, +5) mm` in the standard referenced-deviation cases and `(+1, +2, -2) mm` in the opposite-side referenced-deviation case. These are test observations for the supplied fixtures, not general offsets prescribed by the macro.

## Measurement modes

### Single form point (`surface_point_count < 3`)

The macro uses a single surface/form measurement to establish the technical edge measurement. This is demonstrated by:

- [`edge-point-basic.dmi`](../examples/edge-point-basic.dmi)
- [`edge-point-referenced.dmi`](../examples/edge-point-referenced.dmi)
- [`edge-point-referenced-with-deviation.dmi`](../examples/edge-point-referenced-with-deviation.dmi)

### Surrounding plane (`surface_point_count >= 3`)

The macro distributes surface probing points around the technical form position, measures the actual plane, and uses its actual orientation for subsequent construction. The projected technical edge vector must be suitable for the actual measured plane; a nearly degenerate projection requires separate validation.

The implementation uses `PROJPT` for surface-related projection and `MOVEPT` for technical correction of the constructed point. The return correction follows the appropriate actual-plane direction for the chosen side/convention, not merely an assumed global Z direction.

Examples include:

- [`edge-point-surface-plane.dmi`](../examples/edge-point-surface-plane.dmi)
- [`edge-point-surface-plane-referenced.dmi`](../examples/edge-point-surface-plane-referenced.dmi)
- [`edge-point-surface-plane-referenced-with-deviation.dmi`](../examples/edge-point-surface-plane-referenced-with-deviation.dmi)
- [`edge-point-surface-plane-opposite-side.dmi`](../examples/edge-point-surface-plane-opposite-side.dmi)
- [`edge-point-surface-plane-opposite-side-referenced-deviation.dmi`](../examples/edge-point-surface-plane-opposite-side-referenced-deviation.dmi)
- [`edge-point-surface-plane-daimler.dmi`](../examples/edge-point-surface-plane-daimler.dmi)

## Material side and vector conventions

`vector_convention` and `inverse_direction` must be considered **together**. They determine whether thickness moves the probing location through the material and whether the active probing vector is reversed. A through-material nominal vector is not interchangeable with an outward-pointing nominal vector. Validate both the sign and the intended physical side with the CAD geometry and the installed Quartis configuration.

In particular, the opposite-side test and Daimler-convention test cover different input conventions. A successful nominal result from one does not validate the other convention automatically.

## Measurement offset and probing depth

`moffset` moves the technical measurement location. `probing_depth` positions the technical edge probing point relative to the surface. Both are part of the *measurement strategy*, not intended final result deviations. Their corrections must be made with the correct active vectors and actual-plane geometry, particularly when probing from the opposite side.

A nominal final result with `moffset = 0` does not establish correctness for nonzero offsets. The historical diagnostic below deliberately combines `moffset = +2.0 mm`, `probing_depth = 0.3 mm`, and opposite-side measurement with a tilted plane.

## Historical artificial-plane-tilt diagnostic

The special test is documented separately at [`tests/experimental/artificial-plane-tilt/README.md`](../tests/experimental/artificial-plane-tilt/README.md).

It uses a **test-only copy** of the macro library, which changes each surface point's Z coordinate before `PTMEAS`:

```dmis
$$ TEST ONLY: artificial plane tilt, 1 mm per 10 mm in local basis1.
test_tilt_slope = ASSIGN/0.10
point_z = ASSIGN/point_z + $
  test_tilt_slope * surface_point_distance * COS(angle_value)
```

For `surface_point_distance = 1 mm`, the maximum programmed absolute point change is 0.1 mm. The test library must never replace the productive `src/QuartisSystemMacros.dmi` in the repository or in an operational Quartis installation.

The M39 DMO records final deviations:

| Axis | Recorded deviation (mm) |
|---|---:|
| X | 0.000000 |
| Y | -0.028231 |
| Z | -0.282308 |

These values document one diagnostic run, not a theoretical acceptance target or independent proof of all intermediate plane-vector calculations.

## Known representation limitation

The final point is constructed or moved using `MOVEPT`. Its corrected XYZ coordinates can be correct while its **actual output vector** does not necessarily match the actual technical probing vector of `_MEAS`. Do not claim vector equivalence from XYZ agreement alone. When orientation is material to acceptance, inspect the actual plane and `_MEAS` vectors separately.

## Safety and validation

- Check nominal EDGEPT coordinates and both relevant nominal vectors.
- Validate reference features, signs and XYZ deviations.
- Validate `vector_convention`, `inverse_direction`, thickness and moffset together.
- Check `probing_depth`, form-point distance, surface radius and clearance.
- Validate sensor choice, probe orientation, approach/retract and all `GOTO` travel against the actual fixture.
- Compare final nominal/actual XYZ and tolerance output with the DMO artifact.
- Inspect auxiliary plane and technical measurement vector when testing tilted surfaces.
- Never use the artificially tilted test library in production.

Passing Quartis simulation or a recorded DMO does not certify collision safety or production measurement accuracy.

## Related documents

- [Architecture](architecture.md)
- [Point measurement](point-measurement.md)
- [Customer conventions](customer-conventions.md)
- [EDGE test matrix](../tests/README.md)

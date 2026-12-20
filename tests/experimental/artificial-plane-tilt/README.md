# Artificial plane tilt and measurement offset diagnostic

**Status:** Historical diagnostic test only. Not part of the productive DMIS Macro Library.

## Purpose

This test investigates `EDGE_POINT_MEASURE` with a deliberately tilted surrounding plane, an additional measurement offset, and opposite-side probing. It was performed using a temporarily modified Quartis system macro library.

The test is intended to preserve the evidence and the exact diagnostic setup used during development. It does not establish general machine safety or prove all intermediate vector calculations.

## Files

- `QuartisSystemMacros-tilt-test.dmi`: historical test-only library with the artificial tilt and return-direction logic. The vendor-supplied `EndOfDay` macro and WENZEL macro block have been removed.
- [`edge-point-surface-plane-moffset-opposite-side.dmi`](../../../examples/edge-point-surface-plane-moffset-opposite-side.dmi): original test program with documentation added, but without changing executable statements.
- [`edge-point-surface-plane-moffset-opposite-side__M39.dmo`](../../../dmo/edge-point-surface-plane-moffset-opposite-side__M39.dmo): original Quartis result export, unchanged.
- [`edge-point-surface-plane-moffset-opposite-side.png`](../../../screenshots/edge-point-surface-plane-moffset-opposite-side.png): screenshot of the diagnostic result.

## Test parameters

| Parameter | Value |
|---|---:|
| `vector_convention` | `0` |
| `inverse_direction` | `1` |
| `thickness` | `0.0 mm` |
| `moffset` | `+2.0 mm` |
| `probing_depth` | `0.3 mm` |
| `dist_form_pt` | `3.0 mm` |
| `clearance_distance` | `6.0 mm` |
| `surface_point_count` | `3` |
| `surface_point_distance` | `1.0 mm` |
| Reference features | None |

## Artificial tilt injection

Within the surrounding-plane point-generation loop, immediately after computing `point_z` and before `PTMEAS/CART`, the test-only library adds:

```dmis
$$ TEST ONLY: artificial plane tilt, 1 mm per 10 mm in local basis1.
test_tilt_slope = ASSIGN/0.10
point_z = ASSIGN/point_z + $
  test_tilt_slope * surface_point_distance * COS(angle_value)
```

`test_tilt_slope` is declared as a local real variable in the test macro. The injected Z displacement is:

```text
Delta Z = 0.10 * surface_point_distance * cos(angle_value)
```

For a radius of 1 mm, the largest programmed absolute displacement is 0.1 mm. This modifies **probing coordinates**, not CAD or actual workpiece geometry. The effective measured plane and final point depend on the Quartis evaluation and the selected probing vectors.

## Return displacement

The historical test library also contains the experimental return-direction matrix for material-side correction. In the surrounding-plane path, the technical correction is applied along the **actual measured plane normal**. The test uses `thickness = 0`, so it does not by itself validate nonzero material-thickness return behavior.

The measured edge vector is projected into the measured actual plane before the technical edge measurement. The final `MOVEPT` result may retain a different actual vector than the technical `_MEAS` feature; this is a known representation limitation and must not be inferred from XYZ results alone.

## Recorded result

The provided Quartis R2026-2 DMO export from measurement M39 records:

| Coordinate | Nominal (mm) | Actual (mm) | Deviation (mm) |
|---|---:|---:|---:|
| X | 480.000000 | 480.000000 | 0.000000 |
| Y | 273.000000 | 272.971769 | -0.028231 |
| Z | 83.400000 | 83.117692 | -0.282308 |

These values are **recorded observations**, not asserted theoretical targets. The DMO records the final point and tolerances, not the complete measured plane normal or all intermediate helper coordinates. The screenshot provides additional visual context.

## Validation status

- **RECORDED:** test setup, historical library, test program, DMO and screenshot are preserved.
- **NOT VERIFIED IN THIS PACKAGE:** an independent mathematical reconstruction of the complete tilted-plane normal and all intermediate corrections.
- **NOT A PRODUCTION TEST:** the test-only library deliberately manipulates probing coordinates and contains machine movements.

## Safe use and reproducibility

Do not replace the productive `src/QuartisSystemMacros.dmi` with this diagnostic snapshot. If a future diagnostic rerun is necessary, use a separate controlled Quartis test environment, review all `GOTO`, `SNSET`, and sensor settings, and validate collision safety first. Preserve the original DMO as a historical artifact; do not overwrite it with a later run.

The productive library must remain free of the artificial tilt injection. No changes to the `POINT_*` API are required by this test package.

## Screenshot

![Artificial plane tilt and moffset test result](../../../screenshots/edge-point-surface-plane-moffset-opposite-side.png)

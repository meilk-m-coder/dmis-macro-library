# EDGE_POINT_MEASURE Test Matrix

This document records the integration tests for `EDGE_POINT_MEASURE` in the DMIS Macro Library. It complements the general [test matrix](README.md) and the [technical description](../docs/edge-measurement.md).

## Evidence and status conventions

- **RECORDED / DMO**: The submitted Quartis DMO contains the stated final result. This does not independently validate every intermediate geometric operation.
- **HISTORICAL / DIAGNOSTIC**: The test was run with a temporarily modified library; its result must not be interpreted as a test of the productive library without the modification.
- **OPEN**: No recorded evidence has been supplied for the particular assertion.

The results below use the nominal output point `EP1` at X = 480.000000, Y = 273.000000, Z = 83.400000 mm. Values are final coordinate deviations, in mm, extracted from the DMO result. They are not a certification of physical machine safety.

## Standard integration tests

| ID | Example | Measurement scenario | Expected final XYZ deviation (mm) | Recorded final XYZ deviation (mm) | Evidence status |
|---|---|---|---|---|---|
| EDGE-001 | `edge-point-basic.dmi` | Single form point, no references | (0, 0, 0) | (0, 0, 0) | RECORDED / DMO |
| EDGE-002 | `edge-point-referenced.dmi` | Single form point with nominal references | (0, 0, 0) | (0, 0, 0) | RECORDED / DMO |
| EDGE-003 | `edge-point-referenced-with-deviation.dmi` | Single form point with simulated reference deviations | (-5, +5, +5) | (-5, +5, +5) | RECORDED / DMO |
| EDGE-004 | `edge-point-surface-plane.dmi` | Surrounding plane, no references | (0, 0, 0) | (0, 0, 0) | RECORDED / DMO |
| EDGE-005 | `edge-point-surface-plane-referenced.dmi` | Surrounding plane with nominal references | (0, 0, 0) | (0, 0, 0) | RECORDED / DMO |
| EDGE-006 | `edge-point-surface-plane-referenced-with-deviation.dmi` | Surrounding plane with simulated reference deviations | (-5, +5, +5) | (-5, +5, +5) | RECORDED / DMO |
| EDGE-007 | `edge-point-surface-plane-opposite-side.dmi` | Surrounding plane, opposite-side measurement | (0, 0, 0) | (0, 0, 0) | RECORDED / DMO |
| EDGE-008 | `edge-point-surface-plane-opposite-side-referenced-deviation.dmi` | Opposite side with simulated references | (+1, +2, -2) | (+1, +2, -2) | RECORDED / DMO |
| EDGE-009 | `edge-point-surface-plane-daimler.dmi` | Through-material/Daimler vector convention | (0, 0, 0) | (0, 0, 0) | RECORDED / DMO |

Each standard test has an example in `examples/`, a corresponding `__M1.dmo` in `dmo/`, and a screenshot in `screenshots/`. For instance:

- [Basic example](../examples/edge-point-basic.dmi), [DMO](../dmo/edge-point-basic__M1.dmo), [screenshot](../screenshots/edge-point-basic.png)
- [Opposite-side reference deviation](../examples/edge-point-surface-plane-opposite-side-referenced-deviation.dmi), [DMO](../dmo/edge-point-surface-plane-opposite-side-referenced-deviation__M1.dmo), [screenshot](../screenshots/edge-point-surface-plane-opposite-side-referenced-deviation.png)

### Acceptance interpretation

For EDGE-001, 002, 004, 005, 007 and 009, zero final deviation demonstrates the absence of an unwanted result offset in those nominal test configurations. For EDGE-003, 006 and 008, the final XYZ deviation matches the deliberately introduced reference displacement. These checks do **not** establish the correctness of the actual output vector or every intermediate `_FORM`, `_PLN`, and `_MEAS` feature.

## Historical artificial-plane-tilt diagnostic

| ID | Test | Parameters | Recorded final XYZ deviation (mm) | Status |
|---|---|---|---|---|
| EDGE-TILT-001 | `edge-point-surface-plane-moffset-opposite-side.dmi` | Three surface points, artificial Z tilt slope 0.10 mm/mm, `moffset = +2.0 mm`, `probing_depth = 0.3 mm`, `inverse_direction = 1`, `thickness = 0` | (0.000000, -0.028231, -0.282308) | HISTORICAL / DIAGNOSTIC |

The diagnostic uses a separate modified macro library in [artificial-plane-tilt](experimental/artificial-plane-tilt/README.md). It adds:

```dmis
test_tilt_slope = ASSIGN/0.10
point_z = ASSIGN/point_z + $
  test_tilt_slope * surface_point_distance * COS(angle_value)
```

This changes the technical `PTMEAS` coordinates, not the CAD geometry. The recorded DMO and screenshot show the final result, but they do not independently prove the exact measured plane normal, return-direction matrix, or technical vector reconstruction.

- [Test program](../examples/edge-point-surface-plane-moffset-opposite-side.dmi)
- [Historical M39 DMO](../dmo/edge-point-surface-plane-moffset-opposite-side__M39.dmo)
- [Screenshot](../screenshots/edge-point-surface-plane-moffset-opposite-side.png)
- [Test-only library and method](experimental/artificial-plane-tilt/README.md)

## Additional coverage to consider

| ID | Scenario | Status |
|---|---|---|
| EDGE-OPEN-001 | Nonzero `moffset` with the unmodified productive library and nominal plane | OPEN |
| EDGE-OPEN-002 | Nonzero thickness with a deliberately tilted actual plane and opposite-side probing | OPEN |
| EDGE-OPEN-003 | Independent inspection of `_PLN` actual normal and `_MEAS` actual probing vector | OPEN |
| EDGE-OPEN-004 | Nearly degenerate projection of the edge vector into the actual plane | OPEN |
| EDGE-OPEN-005 | Machine-specific approach, clearance and collision validation | OPEN |

Do not infer these outcomes from the recorded final XYZ coordinates alone.

## Recording future tests

Record the Quartis version, macro-library commit or test snapshot, sensor configuration, execution mode, test parameters, nominal and actual feature values, and DMO/screenshot filenames. Keep generated DMO exports unchanged. Test-only modifications must never be silently merged into `src/QuartisSystemMacros.dmi`.

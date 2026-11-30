# Timecycle modifier XML

`common.rpf` contains timecycle modifier documents. They are plain XML and control post-processing
and visual overrides: vignette, depth of field, exposure, colour grading, bloom, grain, chromatic
aberration, lens distortion and motion blur.

## Container

```xml
<?xml version="1.0" encoding="UTF-8"?>
<timecycle_modifier_data version="1.000000">
  <modifier
    name="Access_HighContrast"
    description=""
    groupApplyTag="animpostfx"
    localApplyIndex="0"
    userFlags="0"
  >
    <postfx_desaturation>0.500000 0.000000</postfx_desaturation>
    <postfx_intensity_bloom>0.000000 0.000000</postfx_intensity_bloom>
  </modifier>
</timecycle_modifier_data>
```

| Element or attribute | Meaning |
|---|---|
| `timecycle_modifier_data` | Root element; `version` is `1.000000` in the observed files |
| `modifier` | One named override set |
| `name` | Modifier name |
| `description` | Free text, empty in the observed files |
| `groupApplyTag` | Group the modifier belongs to; observed values include `animpostfx`, `final`, `script`, `interior`, `season`, `weather low` and `base` |
| `localApplyIndex` | Integer, `0` in the observed files |
| `userFlags` | Integer, `0` in the observed files |
| child element | One variable; text is two floats: the target value and an optional blend or range parameter |

Unknown child tags are ignored by the game. Do not assume a GTA V tag name exists in GTA VI; check
the extracted XML before using it.

## Verified tags

These tags occur in the extracted `common.rpf` XML and are safe to use as a starting point.

| Category | Tags |
|---|---|
| Vignette | `postfx_vignette_intensity`, `postfx_vignette_inner_radius`, `postfx_vignette_outer_radius`, `postfx_vignette_axis_scale_x`, `postfx_vignette_axis_scale_y`, `postfx_vignette_tint_r`, `postfx_vignette_tint_g`, `postfx_vignette_tint_b`, `postfx_vignette_bloom_intensity` |
| Depth of field | `postfx_dof_fnumber`, `postfx_dof_focal_length`, `postfx_dof_focus_distance`, `postfx_dof_focus_distance_bias`, `postfx_dof_override_fnumber_blend`, `postfx_dof_override_focal_length_blend`, `postfx_dof_override_focus_distance_blend`, `postfx_dof_max_plane_coc`, `postfx_dof_max_plane_start_dist`, `postfx_dof_max_plane_end_dist`, `postfx_ptfx_dof` |
| Exposure and contrast | `postfx_exposure`, `postfx_exposure_tweak`, `postfx_exposure_min`, `postfx_exposure_max`, `postfx_contrast_amount`, `postfx_local_exposure_dt_contrast`, `postfx_local_exposure_enabled` |
| Colour | `postfx_desaturation`, `postfx_vibrancy_amount`, `postfx_color_grading_enabled`, `postfx_white_balance_dst_color_temp` |
| Bloom and flares | `postfx_intensity_bloom`, `postfx_lens_flares_intensity` |
| Film grain | `postfx_noise`, `postfx_noise_size` |
| Chromatic aberration | `chrom_aberration_coeff`, `chrom_aberration_coeff2` |
| Lens distortion | `lens_dist_coeff`, `lens_dist_cube_coeff` |
| Motion blur | `postfx_motionblurlength`, `postfx_motionblur_strength_scale` |

Observed values that disable an effect: `postfx_vignette_intensity 0.0`, `postfx_noise 0.0`,
`chrom_aberration_coeff 0.0`, `lens_dist_coeff 0.0`, `postfx_motionblurlength 0.0`,
`postfx_intensity_bloom 0.0`, `postfx_lens_flares_intensity 0.0`.

Depth of field uses a physical lens model. There is no `postfx_dof_enable` boolean. The observed
controls are `postfx_dof_fnumber` (default `8.0`), `postfx_dof_focal_length`,
`postfx_dof_focus_distance`, the three `override_*_blend` values and the `max_plane_*` caps.

## Open questions

- How a modifier is selected at run time, and which group wins when several apply.
- Whether `groupApplyTag` is case-sensitive. The corpus contains both `final` and `Final`,
  `animpostfx` and `Animpostfx`.
- The full tag vocabulary. The table above is the verified subset, not every tag in the files.

## Related

- [RPF9](01-rpf9.md) - the archive that holds the XML
- [Materials](22-materials.md) - material and shader parameters
- [Lights](25-lights.md) - lighting records

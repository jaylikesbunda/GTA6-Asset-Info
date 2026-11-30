# Names and identity

How this dump gets names at all. The archive TOC is encrypted, so every path,
asset name and label is recovered from a secondary source. Mixing those sources
without saying which one produced a name is the main way this project can mislead
itself.

## Why it is hard

* **RPF9 TOC and name table are encrypted.** No path tree is recoverable from the
  archive alone. Public-field and AES sweeps over 104 archives failed.
* **Resources often carry their own name** near the root pointer, but not always,
  and a body-derived name is evidence about the resource, not proof of its
  archive path.
* **The metadata database is a name oracle**, but a hash join needs the right
  hash family and the right namespace.
* **Localized labels are not asset names.** A GXT key resolves to display text,
  not to a `.ydr` path.

## Sources, ranked by strength

| Source | What it gives | Strength | Evidence |
|---|---|---|---|
| Explicit typed label key -> GXT | Mission/vehicle/ped/station display labels | Strong: exact key, bounded text, held-out joins | 97 mission names, 145 descriptions, 543 vehicle labels, 255 ped/animal labels, 20 station labels |
| Body-derived resource name | Internal name at a resource root | Medium: real bytes, but no archive path | `ptfx_model_mussels_01.#dr`, `scr_car_wash.#dr`, `w_af_flashlight_torch_02_hi.#dr` |
| `gta6.db` name/hash rows | 182,341 name/hash pairs, 3.85M strings | Medium: needs a proven hash family and namespace | - |
| `music.dat` title hash | Song titles | Strong: 804/804 verified | Jenkins one-at-a-time, lowercase, seed `0xC3CCF6AD` |
| GXT key namespace | 54,118 localization keys | Strong for UI text; not asset paths | - |
| Embedded build/PDB strings | Provenance (vendor, build tree) | Strong for provenance, useless for asset names | 52 Rockstar build paths in `XboxBvhBuilder.dll` |
| String tables / metadata strings | Candidate names | Weak until joined | 3.85M strings in `gta6.db` |

## The hash families

Three different hashes are in play and must not be conflated:

| Use | Hash | Seed | Status |
|---|---|---|---|
| Music title records | Jenkins one-at-a-time over ASCII-lowercase | `0xC3CCF6AD` | **proven**, 804/804 |
| GXT keys | Jenkins one-at-a-time over lowercase | unseeded | **proven** by the index and cross-locale key preservation |
| General names / archetypes / materials | Jenkins/CRC family, unseeded candidate | unknown | **inferred**, not proven for this title |

A hash that works for one namespace does not prove another. The title hash seed
is title-specific; using it on asset names is a category error.

## Join rules

1. **Explicit only.** Join a name only when a typed field, a GXT key or a direct
   pointer relationship identifies it. Do not substring-match a 3.8M-string
   table.
2. **Held-out validation.** Freeze the rule on one archive/family, then test on a
   different one. Report the held-out rate.
3. **Negative control.** Run a shifted-hash or shuffled-key control. A join rate
   no better than the control is noise.
4. **Label the source.** A name is `GXT`, `body`, `db`, `music.dat` or `inferred`.
   A display label is not an asset name.
5. **Keep unknowns.** An unnamed resource is still a resource. Do not invent a
   plausible name to fill a column.

## What is known to be wrong

* `radio_mudclub` was corrected to **Thrillbilly Mud Club Radio**.
* Some exported items render with wrong names or white materials; the
  `name-white-debug` track found the cause in the T1/T2 resources, not in the
  name table.
* `gta6.db` station IDs are a **music-bank/format tag**, not proven airplay.
  A track tagged Kaleidoscope can appear in a Worldwide FM mix.
* Body-derived names can be shared by variants; they identify a family, not a
  unique file.

## Coverage

| Namespace | Known | Unknown |
|---|---:|---:|
| Localization keys | 54,118 | - |
| Localized text locations | 323,383 direct + 3,643 alternate | variant selector |
| Music titles | 804 verified | IDs 3201-3223 (23) |
| Stations | 78 banks, 52 display names, 14 named partitions | exact airplay/playlist link |
| Vehicles | 583 rows, 543 label joins | remaining labels |
| Peds/animals | 286 rows, 255 label joins | remaining labels |
| Missions | 147 rows, 97 name joins, 145 descriptions | remaining |
| Generic asset names | body-derived sample + DB oracle | most archive paths |

## Next experiments

1. **Prove the general name-hash family.** Test unseeded Jenkins/CRC against
   explicit typed fields with a shifted-hash control. A single strong held-out
   family proves it; otherwise record the negative.
2. **RPF9 side index.** Exact duplicate payloads across archives are a natural
   control for a plaintext side index. High uncertainty; only worth it if
   duplicate extents can be verified.
3. **Full typed GXT join.** Extend the explicit field join from missions/
   vehicles/peds/stations to weapons, weather, scenarios, interiors.
4. **Material identity.** Join drawable material hashes to the shader/parameter
   namespace; keep the existing "explicit record only" rule.

## Open questions

:::open[Is the general name hash unseeded Jenkins?]
It works for GXT keys, but asset/archetype names have not been proven. The
metadata DB gives candidates; a held-out explicit-field join settles it.
:::

:::open[Can an archive path ever be recovered without the TOC key?]
Only from a plaintext side index, a duplicate-payload relation or the title's
own index code. The TOC itself is encrypted.
:::

:::open[Why do some named items render white?]
The name is not the cause. The material/texture binding is. See the
name-white-debug and material-fidelity reports.
:::

## References

* [formats/rpf9.md](01-rpf9.md), [formats/gta6db.md](17-database.md),
  [formats/gxt-localization.md](15-localization.md),
  [formats/hash32-joaat.md](16-hashes.md)

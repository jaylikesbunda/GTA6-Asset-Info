# Modding starting point

Where the game keeps its data, how it is packaged, and which format pages answer which question.
This is a map, not a tool guide.

## How the package is laid out

```text
package/
  data/ttdb/<family>/*.ttpf     RDS5 tables: terrain, maps, peds, props, UI, vehicles, vfx
  pack/<pack>/*.rpf             pack archives: story, rest-of-world, minigames, BVH4
  *.rpf                         top-level archives: levels, audio, movies, anim, navmeshes,
                                data, textures, shaders, common, script, packs, appdata0
  MicrosoftGame.Config          package identity and VM policy
  appxmanifest.xml              package manifest
  gameos.xvd                    encrypted system image, not game content
  Catalog000.bin                opaque catalog, not game content
```

The archives are RPF9. Almost every asset is inside one: textures in `textures.rpf` and the TTDB
shards, models and map data in `levels.rpf` and `packs.rpf`, audio in `audio.rpf`, video in
`movies.rpf`, animation in `anim.rpf`, scripts in `script.rpf`.

See [package layout](../protocols/11-package.md) for the container, identity and storage details.

## The container chain

```text
RPF9 archive
  └─ payload (zlib stream or stored file)
       ├─ RSC8 resource       → textures, drawables, collision, meta
       ├─ RDS5 / .ttpf table  → texture records, terrain and map tables
       ├─ PSIN / RBF0 / PSO   → typed data documents
       ├─ ADAT / AWC          → audio banks
       └─ Bink 2 (KB2n/KB2j)  → video
```

The RPF9 table of contents is encrypted, so archives do not give a path list. Payloads are found
by signature and named from strings inside resources, `gta6.db`, GXT keys or hash joins. See
[RPF9](../formats/01-rpf9.md) and [archive names](../formats/02-archive-names.md).

## Where each asset family is documented

| Asset | Container | Format page |
|---|---|---|
| Textures | TTDB shards, RSC8 | [textures](../formats/04-textures.md), [ttpf](../formats/05-ttpf.md) |
| Drawables, vehicles, peds | RSC8 in `levels.rpf`, `packs.rpf` | [models](../formats/07-models.md) |
| Map, placements, interiors | meta resources, PSIN | [map data](../formats/09-map-data.md), [interiors](../formats/20-interiors.md) |
| Materials, vehicle paint | material records, shader names | [materials](../formats/22-materials.md), [vehicle paint](../formats/21-vehicle-paint.md) |
| Collision, navmesh | `phBound`, `navmeshes.rpf` | [collision](../formats/08-collision.md), [navmesh](../formats/24-navmesh.md) |
| Lights, roads | archetype extensions, meta resources | [lights](../formats/25-lights.md), [roads](../formats/26-roads.md) |
| Audio, radio | AWC/ADAT in `audio.rpf` | [audio](../formats/10-audio.md), [radio](../formats/28-radio.md) |
| Video | Bink 2 in `movies.rpf` | [video](../formats/11-video.md) |
| Animation | `anim.rpf` | [animation](../formats/12-animation.md) |
| Scripts, localization | PSIN, LSNS, GXT | [scripts](../formats/13-scripts.md), [localization](../formats/15-localization.md) |
| Shaders, PSO | XDAT, PSIN, RBF0 | [shaders](../formats/06-shaders.md), [PSO/RBF](../formats/14-pso-rbf.md) |
| Character appearance | `packs.rpf`, peds TTDB | [appearance](appearance.md) |

## What is understood

- RPF9 headers, extents and nesting. Payload carving works.
- RSC8 resources, TTDB records, texture formats and Xbox tiling for the common BC layouts.
- Drawable geometry for the gated corpus, including meshlets, LODs and skinning.
- Map records, collision, navmesh, lights and the road graph.
- AWC audio and its four codecs; Bink 2 container layout.
- GXT localization and the `music.dat` hash.

## What is not

- The RPF9 table of contents and therefore file names and exact entry sizes.
- BCPack BC3 to BC7.
- The placement-to-drawable join for most records.
- Vehicle wheel scale, secondary colours and liveries.
- A writable path into a retail package. The TOC is opaque and the package signature is not
  something this documentation covers.

## Before you start

Work on a copy you own. Do not redistribute game files or extracted assets. This documentation
contains no keys, no decryption steps and no signature work, and it is not a substitute for a
licence.

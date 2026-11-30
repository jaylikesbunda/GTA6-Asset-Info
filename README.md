# GTA VI (Xbox Series): formats, packaging and executable notes

Unofficial technical documentation for the Xbox Series build of GTA VI. It describes how the game
is packaged, how its executable is structured, and how its asset formats are laid out, as a starting
point for modders and researchers.

> [!IMPORTANT]
> This repository is documentation only. It contains no game files, executables, assets, keys,
> decryption steps or signature work. It is not affiliated with or endorsed by Rockstar Games or
> Take-Two Interactive. Grand Theft Auto is a trademark of its owner.

## Start here

| Topic | Page |
|---|---|
| Where assets live and how the container chain fits together | [docs/modding](docs/modding/README.md) |
| RPF9 archive container | [docs/formats/01-rpf9](docs/formats/01-rpf9.md) |
| Textures and Xbox tiling | [docs/formats/04-textures](docs/formats/04-textures.md) |
| Models, meshlets and LODs | [docs/formats/07-models](docs/formats/07-models.md) |
| Map, collision and world data | [docs/formats/09-map-data](docs/formats/09-map-data.md) |
| Executable structure | [docs/exe](docs/exe/README.md) |
| Platform interfaces | [docs/protocols](docs/protocols/README.md) |
| Full index | [docs/README](docs/README.md) |

## What is covered

- **Packaging.** The RPF9 archive container, its encrypted table of contents, payload carving, and
  the `RDS5` / `RSC8` / `PSIN` / `ADAT` payload families.
- **Assets.** Textures, drawables, map and placement data, materials, collision, navmesh, lights,
  roads, audio, video, animation, scripts and localization.
- **Executable.** The frame loop, present pump, pass registry, descriptor conventions and the
  platform interfaces the title calls.
- **Package.** Build layout, identity, chunk map, `gameos.xvd`, and what is and is not signed.

## What is not covered

- Running the game on another platform.
- Keys, decryption, signature or entitlement work.
- File names from the archive table of contents (it is encrypted).
- BCPack BC3 to BC7.
- A writable path into a retail package.

## Evidence

Claims are labelled `proven`, `observed`, `inferred` or `unknown`. Each format page ends with its
open questions and, where possible, the smallest experiment that would settle them. See
[docs/overview](docs/overview.md) for the evidence model and [docs/content](docs/content.md) for the
package census.

## Contributing

Format corrections and new negative results are the most valuable contributions. Keep the
confidence label and name the experiment behind a claim. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

Documentation is GPL-3.0; see [LICENSE](LICENSE). Asset-format leads from
[GTA6-Asset-Info](https://github.com/jaylikesbunda/GTA6-Asset-Info) were independently verified
before use.

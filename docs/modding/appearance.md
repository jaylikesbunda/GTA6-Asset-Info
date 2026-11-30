# Character appearance

Where character appearance data lives, and what a replacement has to keep consistent.

## Where it lives

| Data | Location |
|---|---|
| Character and wardrobe resources | `packs.rpf` |
| Ped texture dictionaries | `data/ttdb/peds/ttdb_peds_0_3.ttpf` to `ttdb_peds_3_3.ttpf` |
| Shared ped skeleton and skinning | drawable and fragment resources in the ped packs |

The observed `ttdb_peds_2_3.ttpf` is 937,699,072 bytes. The peds shards are large; work on a copy.

## Replacement constraints

- The archive is version-sensitive. Record the size and SHA-256 of `packs.rpf` and the peds TTDB
  before changing anything, and reject a different build.
- The practical route is a same-size block replacement. A change that shifts the archive layout
  breaks the RPF9 extents.
- Back up the original archives before writing.
- Validate the compressed stream after replacement, not just the file length.

## Shared references

Character mods that replace wardrobe or palette references report that Lucia and Jason share some
of them. A global replacement can change the other character's hair or clothing. Compare both
characters before and after a change, and preserve shared entries unless the change deliberately
isolates one character.

Clothing replacements can also leave gaps in the body. A public character mod reports adjusting
body visibility masks after testing. Treat that as a reported issue, not a proven rule.

## What is not established

- A complete skin-tone and detail-layer transfer.
- Coverage across every cutscene, clothing state and gameplay animation.
- Which shared references are safe to change and which are load-bearing.

## Related

- [RPF9](../formats/01-rpf9.md) - archive layout and the same-size constraint
- [Textures](../formats/04-textures.md) - TTDB texture records
- [Models](../formats/07-models.md) - drawables, skinning and bone palettes
- [Ped materials](../formats/22-materials.md) - material parameters and texture slots

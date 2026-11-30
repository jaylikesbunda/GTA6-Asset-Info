# Overview

This repository documents how the Xbox Series build of GTA VI is packaged, how its executable is
structured, and how its asset formats are laid out. It is documentation for modders and
researchers, not a tool or a port.

## What is documented

```text
package (read-only)
  ├─ packaging ──────── RPF9 archives, RDS5/RSC8/PSIN/ADAT payloads, build layout, identity
  ├─ assets ─────────── textures, drawables, map, materials, collision, audio, video, animation
  ├─ executable ─────── frame loop, present pump, pass registry, descriptor conventions
  └─ interfaces ─────── GDK imports, D3D12.X, XMem, DirectStorage, PresentX
```

## Rules

1. Read-only. Nothing here writes, patches or decrypts game files.
2. Proof before count. A decoder result counts only when an independent check agrees.
3. Fail closed. Unknown layouts and ambiguous links are named, not guessed.
4. Label substitutes. Derived data and previews are marked as such.
5. No boundary work. Keys, signatures, identity, Store and entitlements are out of scope.

## Evidence levels

| Level | Meaning |
|---|---|
| Proven | Reproduced over many samples, or checked against an independent decoder |
| Observed | Consistent with the corpus, not independently checked |
| Inferred | A plausible reading that has not been settled |
| Unknown | Exactly that |

A "proven" field is proven for the corpus examined, not for every build. Other title versions may
differ.

## Proven and open

Proven: RPF9 header geometry and payload carving; 92% of TTDB textures readable; drawable geometry
gates; `phBound` collision vertices; AWC audio parse; GXT keys; the `music.dat` hash; the GDK import
surface; gfx1013 decode.

Open: the RPF9 table of contents; BCPack BC3 to BC7; the placement-to-drawable join; vertex and
pixel translation at scale.

Per-area counts are in [content.md](content.md). Each format page ends with its own open questions.

## Where to go next

- New to the data: [formats/01-rpf9](formats/01-rpf9.md), then [modding](modding/README.md).
- New to the platform interfaces: [protocols](protocols/README.md).
- Looking for the executable: [exe](exe/README.md).

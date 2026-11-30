# Package and trust boundary

What the game tree actually is, what is signed, and what a modder can legitimately do with it.

## The tree is a build layout, not a retail install

The examined tree is a **loose, retail-targeted Scarlett build layout** - the staging directory a
packaging tool consumes before it produces a signed XVC/XVD. It is not an installed title.

| Observation | Implication |
|---|---|
| `layout_*_xs.xml` with `SourcePath` values like `.\..\..\content\` | Generated on a build machine; source layout, not installed package |
| `appxmanifest.xml` (lower-case) + `MicrosoftGame.Config` + compiled `microsoft_gameconfig.bin` | Packaging inputs/intermediates |
| `Catalog000.bin` and `resources.pri` present but not referenced by the layout | Packaging side-artifacts |
| `gameos.xvd` present but not referenced by the layout | EraOS system image, not title content |
| No `AppxSignature.p7x`, `AppxBlockMap.xml`, `[Content_Types].xml`, `.xvc`, `.cat` or license file | The signing/encryption stage never completed in this tree |
| `IsDevOnly="false"`, `TargetDeviceFamily="Scarlett"`, `_xs` suffix | Target is retail Xbox Series X|S; artifact is pre-container build output |

## Identity

| Field | Value |
|---|---|
| Identity name | `RockstarGamesInc.28872443D20A7` |
| Publisher | `CN=3164F9C2-2C28-4832-BBE3-A642A4EF0054` |
| Version | `1.0.2.1` |
| Application ID | `GTAO` |
| Executable | `game_scarlett_master.exe` |
| Entry point | `GamingProxyApp.Application.EntryPoint` |
| Protocol | `ms-xbl-7952987a` |
| TitleId | `7952987A` |
| StoreId | `9NL3WWNZLZZN` |
| MSAAppId | `000000004060F900` |
| Dependencies | `Windows.Universal 10.0.18362`, `Microsoft.GameOs 10.0.18362` |
| Capabilities | `internetClient`, `microphone` |
| VM/storage | PLS 2048 MB; SMT on; Lockhart/Anaconda memory `Advanced` |

These values are internally consistent. They were not verified against Microsoft's Store.

## Chunks

The layout declares 25 chunks / 104 file groups. The large ones:

| Chunk | Logical GiB | Contents |
|---|---:|---|
| 1001 | - | `game_scarlett_master.exe` |
| 1003 | 56.82 | `data/ttdb/*.ttpf` (graphics, interiors, lighting, maps, peds, props, terrain, UI, vehicles, vfx, weapons) |
| 1005 | 8.23 | `movies.rpf` |
| 1007 | 4.10 | `anim.rpf` |
| 1009 | 70.92 | `levels.rpf` |
| 1010 | 6.25 | `navmeshes.rpf` |
| 1013 | 26.58 | `audio.rpf` |
| 3000 | 19.56+ | `pack/story000` |
| 3001 | - | `pack/story000_bvh4/story000_bvh4.rpf` |
| 3006 | 7.73 | `pack/core_bvh4` |

The only chunk marked `Launch` is 3009, a one-byte alignment file. The chunk holding the
executable is not marked Launch. In a coherent layout the launch set would include the executable;
this is consistent with a partially generated layout.

## `gameos.xvd`

| Field | Value |
|---|---|
| Format | `msft-xvd`, version 3 |
| Type | Dynamic (1) |
| Content type | `0x00000003` = **EraOS** (GameOS system image, not a title) |
| Flags | Read-only, encrypted, data integrity enabled |
| ODK keyslot | `StandardOdk` (retail) |
| Signer | not verified by public tooling |
| Volume size | 512 MiB |
| Package version | `32778.0.26100.7901` |
| Hash tree | 825 pages, 3 levels, valid |
| Data hash tree | valid |
| File size | 348,069,888 bytes (332 MiB on disk) |

EraOS is the Windows-derived guest OS the title is compiled against. Decryption and extraction
are blocked without keys; this project does not attempt either.

## `Catalog000.bin` and `resources.pri`

- `Catalog000.bin`: 815,104 B = 199 × 4096, `MZ`/`PE` shaped, AMD64, one unnamed section, entry 0,
  subsystem `BOOT_APPLICATION`, no data directories, entropy 7.9917, no strings. It is not
  referenced by the layout and its SHA-256 does not match the catalog hash in `gameos.xvd`. It is
  not a trust anchor here.
- `resources.pri`: 1,152 B, valid minimal `mrm_pri2`, token `ms-appx://Jim_vesz1v3mcwykm/`, data
  items for the five `xbs_*.png` files. The images match their declared roles.

## DLL provenance

16 PE files are present. Twelve are signed and fail Authenticode (`TRUST_E_BAD_DIGEST`). The cause
is **not** patched code:

- The signature blob is internally valid and binds a different byte stream than the file on disk.
- After removing a **4-byte catalog stamp** written into `IMAGE_LOAD_CONFIG.CodeIntegrity` after
  signing, plus the PE checksum recomputed for it, the 10 VC++ 14.29.30157 OneCore DLLs are
  **byte-identical to Microsoft's official build, including the PKCS#7 blob**.
- `XCurl.dll` and `libHttpClient.GDK.dll` are proven the same way: the embedded signature digest
  equals the file's Authenticode hash once the stamp is removed.
- No instruction, import, export, resource, section or header byte differs. No injected code, no
  overlay, no W+X, no TLS callbacks, no added network/credential/persistence imports.

| File | Signer | Note |
|---|---|---|
| 10 × VC++ OneCore | Windows Phone (MS) | Exact official 14.29.30157 build |
| `XCurl.dll` | Microsoft | Genuine; 4-byte stamp |
| `libHttpClient.GDK.dll` | Microsoft | Genuine; 4-byte stamp |
| `Bink2Scarlett.dll` | unsigned | RAD middleware |
| `XboxBvhBuilder.dll` | unsigned | Rockstar/engine-vendored |
| `amd_fidelityfx_loader_xbox.dll` | unsigned | AMD loader |
| `amd_fidelityfx_upscaler_xbox.dll` | unsigned | AMD FSR |

The 4-byte stamp is a package-scoped build identifier, not a malicious patch. The correct reading
is "explained packaging artefact", not "supply-chain compromise".

## What this means

| Question | Answer |
|---|---|
| Can this tree run on a retail console? | No. No package signature, block map, content types, license or XVC container |
| Can it run on a devkit as-is? | A devkit can run a loose deployment, but the layout is incomplete and the identity is retail-targeted |
| Can assets be read? | Yes. RPF9 payloads are plaintext; the TOC is opaque |
| Can it be repacked? | No. The TOC is opaque and the signature cannot be repaired |

## Related

- [01-gdk-runtime](01-gdk-runtime.md) - the console execution chain
- [02-gdk-abi](02-gdk-abi.md) - import surface and boundary rules
- [06-content](06-content.md) - mount contract
- [modding](../modding/README.md) - where assets live


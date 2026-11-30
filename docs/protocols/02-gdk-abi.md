# GDK import surface

The symbols the shipped Xbox modules import, and which of them have no PC equivalent.

## Scale

| Quantity | Value |
|---|---:|
| Module records | 82 (16 shipped + 66 imported) |
| API rows | 1,635 |
| Imported modules | 66 |
| Modules absent on a desktop Windows install | 2 (`xmem.dll`, `d3d12_xs.dll`) |
| Console-only import bindings | 9 symbols across 6 DLL-to-module edges |
| ERA / launch / licensing controls | 8 |

The console problem is concentrated in two Xbox system modules, not in the whole GDK surface. The
OneCore CRT and API-set imports, which look console-specific, are ordinary Windows components.

## The nine console-only imports

| # | Module | Symbol | Importer |
|---:|---|---|---|
| 1 | `xmem.dll` | `XMemAlloc` | `Bink2Scarlett.dll` |
| 2 | `xmem.dll` | `XMemFree` | `Bink2Scarlett.dll` |
| 3 | `XAudio2_9.dll` | `#1` (ordinal) | `Bink2Scarlett.dll` |
| 4 | `d3d12_xs.dll` | `D3D12SerializeVersionedRootSignature` | `XboxBvhBuilder.dll` |
| 5 | `xmem.dll` | `XMemVirtualQuery` | `XboxBvhBuilder.dll` |
| 6 | `d3d12_xs.dll` | `D3D12CreateRootSignatureDeserializer` | `amd_fidelityfx_upscaler_xbox.dll` |
| 7 | `xmem.dll` | `XMemAlloc` | `amd_fidelityfx_upscaler_xbox.dll` |
| 8 | `xmem.dll` | `XMemFree` | `amd_fidelityfx_upscaler_xbox.dll` |
| 9 | `xmem.dll` | `XMemGetWorkingSetStatistics` | `amd_fidelityfx_upscaler_xbox.dll` |

Ordinal 1 of `XAudio2_9.dll` is `XAudio2Create` (the same RVA as ordinal 8). An import by ordinal
binds by number, not by name.

## Categories

| Category | Rows | Meaning |
|---|---:|---|
| `host-native` | 1,328 | Windows provides it |
| `substitute` | 170 | An equivalent library exists |
| `licensed` | 74 | Proprietary middleware |
| `noop-ok` | 30 | Safe to drop, with a documented loss |
| `reimplement` | 17 | Behaviour must be re-created |
| `forward` | 9 | Public PC function with the same ABI |
| `boundary` | 5 | Licence, identity or launch control |
| `unrecovered` | 2 | ABI unknown |

Total 1,635.

## Export surfaces

| Module | Exports | Representative |
|---|---:|---|
| `Bink2Scarlett.dll` | 74 | `BinkOpen`, `BinkDoFrameAsyncMulti`, `BinkOpenXAudio2` |
| `XCurl.dll` | 61 | `curl_easy_*`, `curl_multi_*`, `curl_mime_*`, `xcurl_*` |
| `libHttpClient.GDK.dll` | 129 | `HCInitialize`, `HCHttpCall*`, `HCWebSocket*` |
| `XboxBvhBuilder.dll` | 12 | `XboxBvhBuilder::Build*`, `Rehydrate*`, `Copy*` |
| `amd_fidelityfx_*_xbox.dll` | 5 each | `ffxCreateContext`, `ffxQuery`, `ffxDispatch` |
| `msvcp140.dll` | 1,493 | STL |

## Boundary rows

| Module | Symbol | Why out of scope |
|---|---|---|
| `GamingProxyApp` | `GamingProxyApp.Application.EntryPoint` | Console ERA proxy activation |
| `XGameRuntime.dll` | `XGameSave*` | Account save sync |
| `XGameRuntime.dll` | `XStoreQuery*` | Content authorisation and licensing |
| `XGameRuntime.dll` | `XUserAddAsync` | Xbox identity |
| `XGameRuntime.dll` | `XUserGetTokenAndSignatureAsync` | Authentication |

The eight ERA/launch/licensing controls (`IEraControlStatic`, `IGameOsManager`, `IEraAppControl`,
`IXboxSRAManager`, `xvmctrl` IOCTL, `com.catalog`, `gameos.xvd`, CIK/identity) are a separate
policy list.

## What this does not cover

- The title's real import table. The 22 expected title imports are inference until the executable
  is examined.
- The full `XGameRuntime` surface, which may arrive through `api-ms-win-gaming-*` contracts.
- XAudio2 ordinals beyond 1.
- The content-mount call pattern.

## Related

- [01-gdk-runtime](01-gdk-runtime.md) - the execution chain
- [05-memory-xmem](05-memory-xmem.md) - the `xmem` API
- [11-package](11-package.md) - package layout and DLL provenance

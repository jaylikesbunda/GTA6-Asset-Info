# GDK / ERA execution chain

What launches an Xbox Scarlett GDK title, and which parts of the chain are OS components rather
than game code.

## The chain

```text
makepkg output (content\ + pack\<name>\ + data\ttdb\)
  └─ XVC / XVD container
       RSA-signed header + SHA-256 hash tree + AES-128-XTS data regions
       └─ HostOS
            verify signature and hash tree, unwrap the CIK via the PSP,
            mount NTFS inside the XVD
            └─ package registration
                 AppxManifest.xml + MicrosoftGame.Config
                 (compiled registry hive microsoft_gameconfig.bin)
                 └─ user launches the tile (protocol ms-xbl-<TitleId>)
                      └─ SystemOS: ERA proxy UWP app
                           GamingProxyApp.Application.EntryPoint
                           └─ ERA Control Service
                                IEraControlStatic.StartEraVm()
                                └─ xvmctrl.sys IOCTL 0x150100  LAUNCH_ERA_VM
                                     └─ HostOS boots a fresh GameOS (EraOS) VM
                                          from the title's own gameos.xvd
                                          └─ GameOS
                                               xamss.exe  (IXboxSRAManager.Attach)
                                               └─ comsrvhost.exe
                                                    IGameOsManager.SetupAndLaunchGame()
                                                    mount title XVD,
                                                    load G:\appdata.bin -> HKLM\XBOX,
                                                    create the game process
                                                    └─ IEraAppControl.Activate()
                                                         └─ game_scarlett_master.exe
                                                              Win32, WINAPI_FAMILY_GAMES
                                                              └─ GDK runtime from GameOS:
                                                                   XGameRuntime, d3d12_xs,
                                                                   xmem, XAudio2_9
```

## Why the target is the console

Three independent signals:

1. `MicrosoftGame.Config` declares `TargetDeviceFamily="Scarlett"` and a `<VirtualMachine>` memory
   model, with no `<DesktopRegistration>` and no `MSAFullTrust`.
2. `appxmanifest.xml` uses `Windows.Universal`, depends on
   `uap7:OSPackageDependency Microsoft.GameOs`, and sets
   `EntryPoint="GamingProxyApp.Application.EntryPoint"`.
3. The shipped modules import `d3d12_xs.dll` and `xmem.dll`, carry `.xbld` GDK build stamps
   (`GRDK`/`GXDK`), and embed a `Gaming.Xbox.Scarlett.x64` build path.

## Components

| Component | Kind | Notes |
|---|---|---|
| `XGameRuntime.dll` | GRDK shared runtime | Package, title, user, networking, task queue |
| `d3d12_xs.dll` | GXDK extension | `D3D12XboxCreateDevice`, `D3D12ConfigureVirtualMemoryX`, `D3D12SerializeVersionedRootSignature` |
| `xmem.dll` | GXDK extension | Console allocator and query API |
| `XAudio2_9.dll` | Xbox/PC system | Audio engine; console build imports by ordinal |
| `XCurl.dll` | package GRDK | libcurl over WinHTTP |
| `libHttpClient.GDK.dll` | package GRDK | HTTP/WebSocket client |
| `XboxBvhBuilder.dll` | package GXDK | BVH4 build/refit/rehydrate |
| `amd_fidelityfx_loader_xbox.dll` | package 3P | loads FSR siblings |
| `amd_fidelityfx_upscaler_xbox.dll` | package 3P | FSR upscaler |
| `Bink2Scarlett.dll` | package 3P | Bink 2 video/audio |
| VC++ OneCore CRT | package | 10 modules, 14.29.30157 |

`XboxBvhBuilder.dll` is Microsoft GDK code compiled inside the RAGE tree: its embedded build paths
point at the RAGE third-party build directory.

## What is console-only

| Item | Why |
|---|---|
| XVC/XVD container, signature, hash tree, CIK | Protected key material and signing |
| HostOS verify/decrypt/mount | Hypervisor and OS |
| ERA proxy class and `StartEraVm` | Console boot chain |
| `xvmctrl.sys` IOCTL `0x150100` | Kernel IOCTL that allocates the GameOS VM |
| GameOS, `xamss.exe`, `comsrvhost.exe`, SRAM | Per-title OS image and secure-resource broker |
| `G:\appdata.bin` to `HKLM\XBOX` hive load | Console process and hive setup |
| `xmem.dll`, `d3d12_xs.dll` | No PC equivalent |
| Console pipeline blob (`ACCC`) | Not public |

## What is not console-only

- RAGE container and asset formats (`RPF9`, `RDS5`, `RSC8`, `PSIN`, `ADAT`). They are engine data,
  not platform code.
- Public D3D12, DXGI and XAudio2 calls, where the title uses them.

## Open questions

- Does the title use the device extension, or only the shipped upscaler?
- Is there a DXIL fallback for the console pipeline blobs?
- What is the exact ERA-to-GameOS handoff on this build?

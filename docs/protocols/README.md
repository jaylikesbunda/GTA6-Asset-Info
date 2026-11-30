# Protocols

The Xbox Series build runs as a Win32 process inside the GameOS VM. Its platform surface is the
public GDK plus two console-only modules, `xmem.dll` and `d3d12_xs.dll`, and a set of COM device
extensions.

These pages describe that contract: what is imported, what is called, what the arguments mean, and
where the console-only parts have no public equivalent.

## Pages

| Page | Subject |
|---|---|
| [01-gdk-runtime](01-gdk-runtime.md) | Launch chain, package layout, component inventory |
| [02-gdk-abi](02-gdk-abi.md) | Import surface and the console-only symbols |
| [03-d3d12x](03-d3d12x.md) | `ID3D12DeviceX`, slot `+0x218`, console pipeline blobs |
| [05-memory-xmem](05-memory-xmem.md) | `XMem` attributes, GPU-visible memory, placement |
| [06-content](06-content.md) | Content root and archive mount contract |
| [09-directstorage](09-directstorage.md) | DStorage factory/queue, request shapes, detile |
| [10-presentx](10-presentx.md) | `PresentX`, frame events and pacing |
| [11-package](11-package.md) | Build layout, identity, XVD, DLL provenance, trust boundary |

## The three console-only areas

1. **`xmem.dll`**: nine imported symbols across six DLL-to-module edges.
2. **`d3d12_xs.dll`**: three IAT imports plus COM vtable dispatch, including the device extension
   and the console pipeline blob.
3. **Launch and licensing**: identity, Store, saves and tokens. These are outside the scope of this
   documentation.

Everything else is a PC forward, a substitute library or a documented no-op.

## Reading the offsets

A vtable offset is a candidate, not an interface. The same byte offset means different methods on
different receivers. Where a page gives an offset, it also gives the call site and the argument
shape that identify the method.

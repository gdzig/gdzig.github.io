---
title: Supported versions
description: The Zig and Godot versions GDZig supports, and how to build for WebAssembly.
---

GDZig is under rapid development. Each release targets one exact Zig release and one Godot API.

## Zig

| Zig    | Status             |
| ------ | ------------------ |
| 0.17.1 | Required           |
| Other  | Not supported      |

## Godot

GDZig generates its bindings from the Godot 4.8 API. Extensions also run on older engines, back to Godot 4.6.

| Godot | Status                                                              |
| ----- | ------------------------------------------------------------------- |
| 4.8   | Target. All classes and methods are available.                      |
| 4.7   | Supported. Classes and methods new in 4.8 are not available.        |
| 4.6   | Supported. Classes and methods new in 4.7 and 4.8 are not available. |
| 4.5 and older | Not supported.                                              |

Set `compatibility_minimum` in your `.gdextension` file to the oldest Godot version you want to support, for example `"4.6.0"`.

### Compile-time minimum

By default, GDZig checks the running engine's version at startup. To do those checks at compile time instead, pass a minimum Godot version to the build:

```sh
zig build -Dgodot_compatibility_minimum=4.6
```

This is a floor, not an exact version. Godot 4.6 and newer can load the extension, and older engines reject it when it starts. To use this option in your own project, forward it to the `gdzig` dependency as the [example `build.zig`](https://github.com/gdzig/gdzig/blob/master/example/build.zig) does.

## WebAssembly

GDZig builds extensions for Godot's web exports with the `wasm32-emscripten` target:

```sh
zig build -Dtarget=wasm32-emscripten
```

The build downloads the Emscripten SDK the first time. It writes a `.wasm` library instead of a `.dylib`, `.so` or `.dll`.

### Single-threaded builds

Godot's web export has a **Thread Support** option. With threads, the page must be served with these cross-origin isolation headers:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Some hosts cannot send those headers. For them, export without thread support and build the extension single-threaded. Set `single_threaded` on your extension module in `build.zig`:

```zig
const mod = b.createModule(.{
    .root_source_file = b.path("src/hello_world.zig"),
    .target = target,
    .optimize = optimize,
    .single_threaded = true,
    .imports = &.{
        .{ .name = "godot", .module = gdzig_dep.module("gdzig") },
    },
});
```

A threaded web build also needs the `atomics` and `bulk_memory` CPU features. The [example `build.zig`](https://github.com/gdzig/gdzig/blob/master/example/build.zig) adds them, and has a `-Dsingle_threaded` option that switches between the two builds:

```sh
zig build -Dtarget=wasm32-emscripten -Dsingle_threaded
```

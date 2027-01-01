---
title: WebAssembly
description: How to build GDZig extensions for Godot web exports, with or without threads.
---

GDZig builds extensions for Godot's web exports with the `wasm32-emscripten` target:

```sh
zig build -Dtarget=wasm32-emscripten
```

The build downloads the Emscripten SDK the first time. It writes a `.wasm` library instead of a `.dylib`, `.so` or `.dll`.

## Single-threaded builds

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

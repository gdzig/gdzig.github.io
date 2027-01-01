---
title: WebAssembly
description: How to build GDZig extensions for WebAssembly.
---

GDZig builds extensions for Godot's web exports with the `wasm32-emscripten` target:

```sh
zig build -Dtarget=wasm32-emscripten
```

The Emscripten SDK will download automatically on first build. The build output is a `.wasm` library.

## Single-threaded builds

Godot's web export has a **Thread Support** option. With threads, the page must be served with these cross-origin isolation headers:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

If your host cannot be configured to send those headers, export without thread support by configuring `.single_threaded = true` on your extension's `createModule` call in `build.zig`:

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

A threaded web build also needs the `atomics` and `bulk_memory` CPU features, such as in [this example `build.zig`](https://github.com/gdzig/gdzig/blob/master/example/build.zig).

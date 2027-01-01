---
title: "GDZig now targets Godot 4.8"
description: "GDZig now generates its bindings from the Godot 4.8 API and needs Zig 0.17.1. Extensions still run on Godot 4.6 and 4.7."
author:
  name: "Simon Hartcher"
  url: "https://simonhartcher.com/"
authorNotice:
  roles:
    - maintainer
draft: false
publishedAt: "2027-01-01"
tags:
  - release
---

GDZig now generates its bindings from the Godot 4.8 API, and it needs Zig 0.17.1. Extensions you build with it still run on Godot 4.6 and 4.7.

## Godot 4.8

The bindings add 33 new classes and about 180 new methods from Godot 4.8. On Godot 4.6 and 4.7, those classes and methods are not available, but everything else works as before. CI runs the full test suite on Godot 4.6.3, 4.7.2 and 4.8.

A few existing calls change:

- `DisplayServer.getDisplayCutouts`, `DisplayServer.getDisplaySafeArea`, `Skeleton3d.resetBonePose` and `Skeleton3d.resetBonePoses` have a new optional argument. Add `.{}` to existing calls.
- `Image.compress` and `Image.compressFromChannels` take a compression profile instead of an ASTC format. On Godot 4.6 and 4.7, GDZig turns the profile back into the old format for you.
- 84 methods that use an enum with an acronym in its name, such as `Viewport.setMsaa2d`, did not compile before. They do now.
- Godot 4.8 rejects a class member with the same name as another member of the class or of a parent class. If your extension has one, rename it.

GDZig also no longer depends on `godot-cpp`, because Godot now exports its C header itself. The `-Dregenerate-interface` build option is gone.

## Fixes

- **Extension reloads:** the editor no longer crashes when it reloads an extension. The crash happened where the library stays loaded across a reload, as it does on macOS. If you wrote your own entry point, drop the calls to `PropertyListInstanceBinding.cleanup()` and `DestroyInstanceBinding.cleanup()`, and create your registry inside the entry point.
- **`Callable.bind` and `gdzig.general.str`:** both panicked on every call. They now work, and the builtin vararg methods such as `Callable.call` and `Signal.emit` accept a `Variant` as an argument.
- **`_validateProperty`:** extension classes that declare this hook now compile.

## Single-threaded WebAssembly

Extensions for Godot's web exports can now be built single-threaded. Set `.single_threaded = true` on your extension module. This is for web exports without thread support, which you need on hosts that cannot send cross-origin isolation headers.

## Upgrading

Install Zig 0.17.1 and Godot 4.8, then update your dependency:

```sh
zig fetch --save=gdzig "git+https://github.com/gdzig/gdzig"
```

If your code reads `version` from GDZig, use `engine_version` instead. It holds the version of the running engine.

The [changelog](https://github.com/gdzig/gdzig/blob/master/CHANGELOG.md) has the full list. If something breaks, tell us in the [GDZig Discord server](https://discord.gg/GEUZGRGeDj) or open an [issue](https://github.com/gdzig/gdzig/issues).

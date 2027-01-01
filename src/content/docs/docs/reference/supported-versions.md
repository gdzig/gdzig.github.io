---
title: Supported versions
description: The Zig and Godot versions GDZig supports.
---

GDZig is under rapid development. Each release targets one exact Zig release and one Godot API.

## Zig

| Zig    | Status             |
| ------ | ------------------ |
| 0.17.1 | Required           |
| Other  | Not supported      |

## Godot

GDZig generates its bindings from the Godot 4.8 API. Extensions can run on Godot Engine 4.6 or newer.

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

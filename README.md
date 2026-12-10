# WioGUI

Optional GUI library scaffold. The planned implementation uses Dear ImGui, with separate window/input and graphics/render adapters.

## Status

Scaffold only, targeting current Wio 0.20.28 syntax. ImGui, bindings, widgets and renderer adapters are not implemented or fetched.

No dependencies are downloaded automatically. The future package/dependency
manifest syntax is not used before the compiler implements it. This project
will have its own version and explicit compiler compatibility requirements.

## Layout

- `wio/WioGUI.wio`: library import facade; no Entry function.
- `native/include` and `native/src`: reserved native adapter directories.
- `tests`: future regression and acceptance scope.
- `wio.makewio`: currently supported project manifest.
- `CMakeLists.txt`: optional direct-CLI CMake targets.

## Check

Using Wio 0.20.28 or a qualified compatible toolchain, from this directory:

```sh
wio project check
wio project build --backend native
```

The target is a static library; this project cannot run by itself.

For CMake, set `WIO_ROOT` to a Wio distribution, or provide the full CLI path
in `WIO_EXECUTABLE`. Targets invoke the CLI directly, without rebuilding Wio:

- `WioGUI_check`: analysis-only project check.
- `WioGUI_build`: build with `WIO_BACKEND=native|vm` and `WIO_CONFIG=Debug|Release`.

Keep generated outputs in `build/` or `.wio-build/`.

## Development boundaries

Keep this as an independent optional repository. Do not vendor sibling source
repositories or compiler implementations here. Future APIs should preserve
native/VM parity, explicit resource ownership and Result-first error handling.

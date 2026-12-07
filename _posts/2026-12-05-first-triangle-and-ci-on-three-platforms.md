---
title: "A first triangle, and CI on three platforms"
date: 2026-12-05 23:00:00 -0600
summary: >-
  The app draws its first triangle, CI grows Linux and Windows builds, and
  the compilers find a few new things to complain about.
compare: eb73cdd...b3ef260
commits:
  - sha: dba7970044ddefe511f92956ef5852a67066cc57
    message: "Add HB::TPair and use it in place of std::pair"
  - sha: 62bd8546003273c7bbdee155066558ec28e2f83b
    message: "Add m_ prefix to member variables that lacked it"
  - sha: df66f6f85e305f4eb24a123be922256755a40965
    message: "Clear the window to a color each frame"
  - sha: 0fca6bd08a4cb0cbe4fe00210bdd0193ccdc2cbd
    message: "Draw a triangle with a render pipeline"
  - sha: 99b7c3769b3d6e7e3ca27566fa9bb5f407d6fe7d
    message: "Move App into the HB namespace as CApp"
  - sha: 6cc6a815cc534bc7339246363f2d913c758acfcd
    message: "Add HB::TOptional and use it in place of std::optional"
  - sha: 0db40802a8cb3139fa31690f90db6ec4f0927e6c
    message: "Stop GLFW from including an OpenGL header"
  - sha: 745ea405c08ece8532f5129d3d1cf8ea901f8b45
    message: "Add Linux builds to CI"
  - sha: 3cd22d67533959e0d1e720045b16bbbae07dfc72
    message: "Fix GCC -Wshadow errors in the WebGPU callbacks"
  - sha: 06f1ac34977f0bdba8e098755d560d44a66dd5a7
    message: "Add Windows builds to CI, using Dawn's D3D12 backend"
  - sha: d56977cd87c091f3dd92caecc6f606d8e6eacf43
    message: "Make TOptional's comparisons constant expressions on GCC"
  - sha: 51dce41f9495c3d2d00a654524df287cdadd871a
    message: "Keep LF line endings in patch files on checkout"
  - sha: 22c41e5a9f8c3e7705829a31c17b20a80567652e
    message: "Tell GCC that moved elements fit the new array memory"
  - sha: fd52b49ab84f83582f0f1d6b40275ff0c59f9434
    message: "Turn off MSVC warning C4324 for our code"
  - sha: d14b124d67835d8d2f8c5787153ad859800c5a65
    message: "Turn off GCC's -Wstringop-overflow for our code"
  - sha: dd5edaadbd65960e0560cb37c860d65d2eb94502
    message: "Add TVariant and use it for TResult's storage"
  - sha: e31421963d33d2aa237ed10522ed8882e0fc86c6
    message: "Turn off GCC's -Wmaybe-uninitialized for our code"
  - sha: b3ef2604ba19aad24fb5a5f72c7d5093768db01e
    message: "Let TOptional take braced values and guard TryGetValue on temporaries"
---
The busiest day so far: 18 commits, and by the end of it the window shows
more than a solid color.

## Pixels on screen

Two steps took the app from "has a surface" to "draws something". First,
`MainLoop` now records a render pass whose load op **clears the surface
texture to a color each frame**, submits it, then presents. The loop polls
for events while drawing and only blocks while the window is minimized.

Then came **the first triangle**. Its three positions are hard-coded in the
vertex shader, so there is no vertex buffer yet. One detail worth
remembering: a failed shader or pipeline creation in WebGPU hands back an
*invalid object*, not null, so errors are caught with an error scope, popped
synchronously through a new `HB::PopErrorScopeSync` helper.

## CI on Linux and Windows

The native CI job used to run only on macOS. It now runs on
`ubuntu-latest` and `windows-latest` too, in debug and release:

- **Linux** needed the X11 and Wayland headers that GLFW and Dawn build
  against, and `GLFW_INCLUDE_NONE`, because GLFW otherwise pulls in
  `<GL/gl.h>`, which isn't there without an OpenGL dev package.
- **Windows** builds Dawn with its **D3D12 backend** (the one Chrome uses
  there) instead of Vulkan, uses `/Z7` so ccache can cache MSVC output, and
  turns on long paths for Dawn's deep dependency tree. A Windows runner's
  `core.autocrlf` also turned the Dawn patch into CRLF, so `*.patch` files
  are now marked `-text`.

Turning on two new compilers surfaced a round of warnings-as-errors: a
`-Wshadow` in the WebGPU callback lambdas, a `TOptional` comparison GCC
wouldn't accept in a constant expression, MSVC's C4324 padding warning on an
over-aligned test type, and GCC 15's `-Wstringop-overflow` and
`-Wmaybe-uninitialized` firing on paths that can't actually run. The real
bugs were fixed; the false positives were switched off for the project's own
targets only.

## The standard library, replaced piece by piece

The project keeps growing its own small core library in the `HB` namespace.
Today added:

- **`HB::TPair`**, an aggregate with `m_First` and `m_Second`, so
  `return {a, b};`, structured bindings and defaulted `<=>` all work.
- **`HB::TOptional`**, replacing `std::optional`, and later in the day
  taught to accept braced values (`point = {1, 2};`) and to refuse
  `TryGetValue` on temporaries, where the pointer would dangle.
- **`HB::TVariant`**, a home-grown `std::variant` that is trivially copyable
  when its types are and works at compile time. `TResult` now stores its
  value or error in one.

`App` also moved into the namespace as `HB::CApp`, and members that lacked
the `m_` prefix got it.

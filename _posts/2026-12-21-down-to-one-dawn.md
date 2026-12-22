---
title: "Down to one Dawn"
date: 2026-12-21 23:00:00 +0700
summary: >-
  The build drops every WebGPU backend and option it wasn't using, about
  11,000 lines in all, and the app starts telling the device which limits
  it needs.
compare: e544db5...2c0f9b5
commits:
  - sha: af55f71ded0d3644b539bdd0a90c38b1e63ace30
    message: "Add GetRequiredLimits method to CApp for device limit configuration"
  - sha: 12b00f3f9ee68421e6687fb1f3da7db3492e4bb1
    message: "Remove the wgpu-native backend"
  - sha: a21c35f9e8c8070bf8c79f8379fa28ad13775d5a
    message: "Remove the EMSCRIPTEN backend"
  - sha: 688a15383063dc4f000688ec513579cb9f2baec0
    message: "Always build Dawn from source"
  - sha: 58d532216bb293000081b70956d163c79cf1471b
    message: "Remove the bundled Dawn webgpu.hpp and default to Dawn 8059"
  - sha: 2c0f9b572ebca6ff4e2761838fe5b82fea8dafed
    message: "Remove WEBGPU_LINK_TYPE and target_copy_webgpu_binaries"
---
A cleanup day: six commits, 71 lines added and 11,263 removed. Most of what
went was generated C++ wrapper headers that came with the
[WebGPU-distribution](https://github.com/eliemichel/WebGPU-distribution)
copy in `webgpu/`.

## Asking the device for limits

The one change to what the app does came first. `CApp` used to pass no
required limits when requesting a device, which means "give me the
defaults". A new **`GetRequiredLimits`** now spells out what it needs: one
vertex attribute, one vertex buffer, and a buffer big enough for six
vertices of two floats each.

The triangle's positions are still hard-coded in the shader, so nothing uses
that vertex buffer yet. The limits are ready for when something does.

Two details worth remembering:

- `WGPU_LIMITS_INIT` leaves every limit *undefined*, which also means "use
  the default", so only the limits that matter need setting.
- The two offset alignments, `minUniformBufferOffsetAlignment` and
  `minStorageBufferOffsetAlignment`, are *minimum* limits, where lower is
  better. They are copied from what the adapter supports.

## Two backends left

The build could, on paper, use four WebGPU backends. Now there are two:
**Dawn** for native builds and **emdawnwebgpu** for the web.

- **wgpu-native** is gone. CI never built it, so it could break without
  anyone noticing. `App.cpp` loses its `#ifdef`s with it: the surface texture
  is now always released as soon as its view exists, and `depthSlice` is
  always set.
- **`EMSCRIPTEN`**, the old built-in bindings behind `-sUSE_WEBGPU`, is gone
  too. Current Emscripten rejects that flag, and the bindings implement an
  older `webgpu.h` than the one the code is written for.

## Options that didn't work

With one native backend left, three more leftovers turned out to do nothing
useful:

- **Prebuilt Dawn.** `WEBGPU_BUILD_FROM_SOURCE=OFF` downloaded binaries whose
  newest version is 7187, but the code targets the 8059 API and doesn't
  build against it. Dawn is now always built from source.
- **The bundled `webgpu.hpp` for Dawn.** It was generated for 7187 as well,
  and nothing included it. The fallback `DAWN_VERSION` in `webgpu/dawn` still
  said 7187 too, and now says 8059 like the top-level one.
- **`WEBGPU_LINK_TYPE`.** It defaulted to `SHARED` but was never passed to
  Dawn, which was linked statically all along. With no shared library to
  copy next to the executable, `target_copy_webgpu_binaries` went as well.

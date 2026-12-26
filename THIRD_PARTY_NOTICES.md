# Third-Party Notices

This repository contains clean-room runtime, launcher, build tooling, and JIT glue code licensed under the MIT License (see `LICENSE`). It contains **no** copyrighted game binaries or game assets from *RE Engine (2019)* (all rights belong to their respective owners).

Building the Android APK fetches and links the following open-source third-party projects:

## Cranelift (`cranelift-codegen`, `cranelift-frontend`)
- **Project**: Bytecode Alliance / Wasmtime — <https://github.com/bytecodealliance/wasmtime>
- **License**: Apache License 2.0 with LLVM Exception
- **Usage**: On-device x86-64 → ARM64 / x86-64 code generation in the clean-room Lazy JIT (`jit/`).

## `iced-x86`
- **Project**: <https://github.com/icedland/iced>
- **License**: MIT License
- **Usage**: x86-64 instruction decoding in `jit/`.

## DXVK Native 1.9.2b
- **Project**: <https://github.com/Joshua-Ashton/dxvk-native> (upstream <https://github.com/doitsujin/dxvk>)
- **License**: zlib/libpng License
- **Usage**: Direct3D 11 & DXGI translation layer over Vulkan (with Android WSI in `gfx/dxvk/`).

## SDL3 (3.2.12)
- **Project**: <https://github.com/libsdl-org/SDL>
- **License**: zlib License
- **Usage**: Android Activity/window lifecycle, touch/mouse/gamepad input, and audio playback (`android/`).

## `libadrenotools`
- **Project**: <https://github.com/bylaws/libadrenotools>
- **License**: BSD-2-Clause License
- **Usage**: Custom Vulkan driver loading on Android (Auto-Turnip on Adreno 6xx and user-imported `.zip`/`.so` drivers).

## Mesa Turnip (Freedreno Vulkan Driver)
- **Project**: Mesa 3D (<https://gitlab.freedesktop.org/mesa/mesa>) / AdrenoToolsDrivers packaging
- **License**: MIT License
- **Usage**: Optional bundled open-source Vulkan driver for Qualcomm Adreno 6xx GPUs (`libvulkan_turnip.so`).

## `stb_vorbis` / `stb`
- **Project**: <https://github.com/nothings/stb>
- **License**: MIT / Public Domain (Unlicense)
- **Usage**: Optional runtime utility headers.

## DXVK 2.6.9 (GPLALL fork)
- **Project**: <https://github.com/Digger1955/dxvk-gplall>, branch `GPLALL-master-2.6.9` (upstream <https://github.com/doitsujin/dxvk>)
- **License**: zlib/libpng License
- **Usage**: Second Direct3D 11 backend (`libhp_dxvk_269.so`). The sources are patched at build time by `gfx/dxvk/prepare_269.py`; the 1.9.2b sources are patched by `gfx/dxvk/prepare.py`. The zlib license requires altered versions to be marked as such.

## MinGW-w64 DirectX headers
- **Project**: <https://github.com/Joshua-Ashton/mingw-directx-headers> (from MinGW-w64)
- **License**: GNU LGPL 2.1 or later for the DirectX headers
- **Usage**: Build-time headers of DXVK (interface and data structure declarations).

## Vulkan-Headers and SPIRV-Headers
- **Projects**: <https://github.com/KhronosGroup/Vulkan-Headers>, <https://github.com/KhronosGroup/SPIRV-Headers>
- **License**: Apache-2.0 or MIT (Vulkan-Headers); MIT-style Khronos license (SPIRV-Headers)
- **Usage**: Build-time headers, also the copies under `gfx/dxvk/include/`.

## `liblinkernsbypass`
- **Project**: <https://github.com/bylaws/liblinkernsbypass>
- **License**: BSD-2-Clause License
- **Usage**: Submodule of `libadrenotools`.

## SDL Android Java sources and Gradle wrapper
- `android/app/src/main/java/org/libsdl/` comes from SDL (zlib License).
- `android/gradlew` and the wrapper come from Gradle (Apache-2.0).

## Other Rust crates
`jit/Cargo.lock` pins further transitive dependencies. Their licenses have not been listed one by one here.

## Game Trademarks & Copyright
All third-party engine and title trademarks belong to their respective owners. This is an independent, unofficial open-source compatibility project and is not affiliated with or endorsed by the original rights holders You must own a legal PC copy of the game (Steam DX11 non-RT branch) to supply the game files.

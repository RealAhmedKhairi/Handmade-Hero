# From-Scratch 2D Game Engine (Handmade Hero Foundation)

A zero-dependency **2D Game Engine** built from first principles in C/C++, originating from [Casey Muratori's *Handmade Hero*](https://handmadehero.org/) architecture and evolving into a standalone, reusable 2D engine.

The goal of this project is twofold:
1. **Systems-Level Mastery & Abstraction:** Understand every layer between the CPU/OS and a running frame—virtual memory allocation, software/hardware pixel buffers, low-latency circular audio streaming, and raw input—then cleanly decouple the OS platform layer from a reusable **2D engine API**.
2. **End-to-End Validation:** Prove the engine's architecture, performance, and ergonomics in production by **building and publishing a complete 2D game** strictly on top of the abstracted engine core.

---

## Architecture Vision

Following the Handmade philosophy, the codebase separates **OS-specific services** from **platform-independent engine & game logic** so the engine core remains portable and free of OS headers:

```mermaid
flowchart TD
    Game["Published 2D Game (Gameplay, Entities, Scenes, Assets)"]
    Engine["Platform-Independent 2D Engine Core (Loop, 2D Renderer, Arena Memory, Audio Mixer, Collision)"]
    Platform["Win32 Platform Layer: code/win32_handmade.cpp (VirtualAlloc, StretchDIBits, DirectSound, XInput)"]

    Game -->|"Consumes public Engine API only"| Engine
    Engine -->|"Platform Service Boundary"| Platform
```

---

## Current Implementation Status (Win32 Platform Foundation)

The foundational Windows platform layer (`code/win32_handmade.cpp`) is implemented from scratch using raw Win32 APIs with zero external game libraries or engine dependencies:

- **Page-Aligned Software Framebuffer (`VirtualAlloc` + `StretchDIBits`):**
  - Allocates and resizes a top-down 32-bit RGB pixel backbuffer (`1280x720`, 4 bytes/pixel) directly through the Windows virtual memory manager (`VirtualAlloc` / `VirtualFree`), bypassing heap fragmentation.
  - Renders directly into contiguous pixel memory (`RenderPixels` test rasterizer) and blits to the window device context via `StretchDIBits`.
- **Dynamic Runtime Subsystem Binding (`LoadLibraryA` / `GetProcAddress`):**
  - Dynamically loads `XInput` and `DirectSound` DLLs at runtime through custom function-pointer typedefs paired with safe fallback stubs (`XInputGetStateStub`, `XInputSetStateStub`).
  - Eliminates hard link-time dependencies so the executable launches and degrades gracefully even if optional DirectX/XInput redistributables are absent on a target machine.
- **Low-Latency Circular Audio Buffer (`DirectSound`):**
  - Configures a `40,000 Hz`, 16-bit stereo PCM ring buffer (`WAVE_FORMAT_PCM`) and tracks live `PlayCursor` / `WriteCursor` positions each frame, handling two-region wrap-around buffer locks.
- **Non-Blocking Event Pump & Input Polling:**
  - Runs a low-overhead `PeekMessage(..., PM_REMOVE)` loop handling window lifecycle events, raw keyboard input (`WASD` camera/offset controls, `Alt+F4`), and multi-controller `XInput` state polling (D-Pad, face buttons, shoulder triggers, analog sticks).
- **Sub-Second Command-Line Unity Build (`code/build.bat`):**
  - Compiles as a fast single-translation-unit build using MSVC (`cl.exe -Zi`) linking only core Win32 system libraries (`User32.lib`, `Gdi32.lib`), producing full `.pdb` debug symbols with no `.sln` / IDE bloat.

---

## Repository Structure

```text
Handmade-Hero/
├── code/
│   ├── build.bat            # Command-line MSVC x64 unity build script
│   └── win32_handmade.cpp   # Win32 platform layer: memory, DIB backbuffer, input, DirectSound
├── build/                   # Generated executables & PDB debug symbols (git-ignored)
└── .gitignore
```

---

## Building & Running

### Prerequisites
- **OS:** Windows 10 / 11 (x64)
- **Compiler:** MSVC Build Tools (`cl.exe` via Visual Studio or Visual Studio Build Tools)

### Build Steps
Open an **x64 Native Tools Command Prompt for VS** (or run `code\build.bat` directly if Visual Studio Build Tools is installed at the path configured in `build.bat`):

```bat
cd code
build.bat
..\build\win32_handmade.exe
```

> **Note:** If your Visual Studio version differs from `Visual Studio\18\BuildTools`, run `build.bat` from an active **x64 Native Tools Command Prompt** (where `VSCMD_ARG_TGT_ARCH` is already set, automatically skipping the hardcoded `vcvarsall.bat` call).

### Current Test Controls
| Input | Action |
| :--- | :--- |
| `W` / `A` / `S` / `D` | Pan rendered backbuffer (`X_Offset` / `Y_Offset`) |
| Xbox Controller `A` Button | Vertical buffer offset test via `XInput` |
| `Alt + F4` / Close Window | Cleanly exit main loop |

---

## Roadmap to a Published 2D Game

- **Phase 1 — Win32 Platform Layer** *(In Progress)*
  - [x] Win32 window creation & non-blocking `PeekMessage` loop
  - [x] `VirtualAlloc` 32-bit RGB backbuffer & software pixel rasterization
  - [x] Runtime `XInput` & keyboard polling with safe DLL fallback stubs
  - [x] `DirectSound` circular PCM audio buffer initialization
  - [ ] High-resolution frame timing (`QueryPerformanceCounter` / `__rdtsc`) & fixed target FPS pacing
  - [ ] Platform-independent file I/O & hot-reloadable game DLL boundary
- **Phase 2 — 2D Engine Core Abstraction**
  - [ ] Clean platform/engine header boundary (`engine_platform.h`) with zero Win32 leaks into engine code
  - [ ] Arena & pool memory allocators backed by a single upfront `VirtualAlloc` reservation
  - [ ] 2D rendering pipeline (alpha-blended sprites, bitmap fonts, camera transforms, tilemaps)
  - [ ] Software audio mixer supporting concurrent `.wav` sound effects & looping music streams
  - [ ] Deterministic fixed-timestep update loop & 2D AABB collision system
- **Phase 3 — Validation: Ship & Publish a 2D Game**
  - [ ] Design and build a complete standalone 2D game consuming only the public engine API
  - [ ] Profile frame times, memory footprint, and audio latency across hardware targets
  - [ ] Package and publicly release the finished game (e.g., itch.io / GitHub Releases)

---

## Acknowledgments
Inspired by **Casey Muratori's** [*Handmade Hero*](https://handmadehero.org/) series on low-level, performance-oriented C/C++ architecture.
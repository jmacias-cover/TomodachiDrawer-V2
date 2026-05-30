# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

TomodachiDrawer **V2** turns an arbitrary image into Nintendo Switch controller inputs that draw it in Tomodachi Life's Palette House. A desktop app processes the image into a compact `.tdld` input program, flashes it to a microcontroller, and the microcontroller replays it as a HORI Pokken Pad over USB HID — the Switch sees a controller drawing by itself.

V2 is an independent fork of [Lucas7yoshi/TomodachiDrawer](https://github.com/Lucas7yoshi/TomodachiDrawer) (GPL-3.0, copyright preserved). It adds **ESP32-S3** support alongside RP2040/RP2350, an HID report-descriptor fix, parallel route solving, and verified ESP32 flashing. Keep new source files under GPL-3.0; the SPDX/copyright header on `RouteSolver.cs` and the ESP32 firmware is the model to follow for new V2-authored files.

## The pipeline (the big picture)

`CanvasDrawer.DrawImage` (`TomodachiDrawer.Core/CanvasDrawer.cs`) is the orchestrator. The stages:

1. **Quantize** the image to the in-game palette (`ColourPalette` + `ImageProcessing/Quantizers/*` — Redmean/CIELAB/Euclidean exact matchers, or the SixLabors Wu quantizer for "Arbitrary" mode). Optional denoise first (`ImageProcessing/Denoising/*`).
2. **Split into `ColourLayer`s** — one drawing pass per palette colour, plus large-brush "stamp" passes vs. a fine-detail pass.
3. **Route** each layer/phase as a TSP over the pixels to draw (`RouteSolver.Solve`, Google OR-Tools, Chebyshev/Chebyshev arc cost, depot fixed at node 0). `CanvasDrawer` emits the actual button/d-pad/stick inputs that move the cursor and stamp along that route.
4. **Emit** every input through an `ISwitchOutput` sink. The drawing logic only ever calls the sink interface; the sink decides what "an input" means.

`CanvasToolbar` and `ColourPickerRouter` model the in-game UI (toolbar item indices, brush-size submenu, colour picker) so the emitted d-pad taps land on the right tool/colour.

### Output sinks (`TomodachiDrawer.Core/OutputSinks/`)

`ISwitchOutput` is the seam between drawing logic and destination. Implementations:
- **`FileControllerSink`** — writes the `.tdld` binary. **This file is the authoritative `.tdld` format spec** (see below). The production export path.
- **`TimingSink`** — accumulates delays to *estimate* how long a drawing will take, without producing output.
- **`DummySink`** — no-op.
- **`VirtualGamepadSink`** (in `TomodachiDrawer.DebugTools`) — drives an on-screen gamepad; Debug builds only.

### `.tdld` binary format

Defined entirely in `FileControllerSink.cs`. 6-byte header (`"TDLD"` magic + version byte `3` + padding). Body is a stream of records whose opcode is the **high nibble** of the first byte (max 16 opcodes): button/d-pad press/release, `ReleaseAll`, 12-bit `Delay` (1ms units, chunked at 4095), `SetStick`, single-byte `Tap` (implies 25ms hold + 25ms release), and **RLE** repeat opcodes (`RepeatLast1`/`RepeatLast2`) for runs of identical single-byte records. Terminated by a `0x00` (Invalid) byte. Per-drawing data is capped at **1 MB**; input images must be **≤ 256×256**. The C firmware parsers (`tdld_parser.c`, RP2040 `.c`) decode this exact format — **any format change must update both the C# writer and both C readers.**

### `parallelSolves`

The TSP solves are independent per layer/phase, so the production path (`parallelSolves: true`) pre-computes them across CPU cores via `RouteSolver`, then emits inputs serially. Output is **byte-identical** to the serial path — preserve that invariant; it's the project's correctness guarantee for the parallel speedup.

## Projects (`TomodachiDrawer.slnx`)

- **`TomodachiDrawer.Core`** — all platform-agnostic logic (above). No UI dependency. Uses file-scoped *block* namespaces (`namespace X { ... }`), not the file-scoped one-liner. Targets `net10.0`, nullable + implicit usings on.
- **`TomodachiDrawer.V2`** — the shipping **Avalonia** desktop app (not WinForms, despite stale comments). `MainWindow.axaml.cs` wires UI → `CanvasDrawer` → sink → flasher. Hosts both flashers. Ships as product "TomodachiDrawer V2" but assembly name is the space-free `TomodachiDrawerV2`; C# root namespace stays `TomodachiDrawer.UI.Avalonia`.
- **`TomodachiDrawer.DebugTools`** — virtual gamepad + debug sink. Referenced by the UI **only in Debug** (`Condition="'$(Configuration)' == 'Debug'"`), so it never ships in Release.
- **`TomodachiDrawer.SerialPlayer`** — dev-only; pipes `.tdld` over UART from a Pi 4B. Not for end users.

Two firmware trees are **not** in the .slnx (different toolchains):
- **`TomodachiDrawer.Firmware/`** — RP2040 **and** RP2350 (Pico SDK + TinyUSB + PIO, C). One source, board chosen at configure time; only neopixel byte order differs (`PICO_RP2350` check).
- **`TomodachiDrawer.Firmware.ESP32/`** — ESP32-S3 (ESP-IDF, C). V2 addition. `main/` has the entry point, HID gamepad, LED indicator, and the `.tdld` parser.

### Flashers (`TomodachiDrawer.V2/`)

- **`UF2Flasher`** — RP2040/RP2350. Builds a `.uf2` for the `.tdld` data, locates the board's mass-storage drive by RP family ID, copies firmware or data. Drag-and-drop fallback if the drive isn't auto-found.
- **`EspFlasher`** — ESP32-S3 via the `ESPTool` C# package. Writes the firmware and the `tdld` data partition at offset `0x100000`. **Sends `FLASH_END` and verifies each write against the device's `SPI_FLASH_MD5`, re-flashing on mismatch** — this is the 0.4 reliability fix; don't remove it.

## Commands

**.NET (from repo root):**
```sh
dotnet build TomodachiDrawer.slnx                 # build everything
dotnet run --project TomodachiDrawer.V2           # run the desktop app
```
Requires the **.NET 10 SDK**. There is **no unit-test project** in the solution, so `dotnet test` on the .slnx finds nothing — the tests below are run directly. On non-Windows, restore/build with `/p:EnableWindowsTargeting=true` (CI does).

**Release publish** (per platform; see `build commands.txt`):
```sh
dotnet publish TomodachiDrawer.V2 -c Release --self-contained -r osx-arm64 \
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true \
  -p:DebugSymbols=false -p:DebugType=none
```
Runtimes: `win-x64`, `osx-x64`, `osx-arm64`, `linux-x64`, `linux-arm64` (no `win-arm64` — OR-Tools doesn't ship it). For macOS `.app` bundling pass `-p:BundleMacOSApp=true` instead of single-file. The firmware `.uf2`s are CI-built per board and bundled at publish time (not committed).

**RP2040/RP2350 firmware** (needs `PICO_SDK_PATH`):
```sh
cd TomodachiDrawer.Firmware
cmake -B build-rp2040 -DPICO_BOARD=waveshare_rp2040_zero -DPICO_PLATFORM=rp2040 && cmake --build build-rp2040
cmake -B build-rp2350 -DPICO_BOARD=waveshare_rp2350_zero -DPICO_PLATFORM=rp2350 && cmake --build build-rp2350
```

**ESP32-S3 firmware** (ESP-IDF v5.3+, developed on v6.0.1):
```sh
cd TomodachiDrawer.Firmware.ESP32
idf.py set-target esp32s3 && idf.py build && idf.py -p <PORT> flash
```

**Tests:**
```sh
# .tdld C parser, host (fast, clang): 13 cases / 26 assertions
TomodachiDrawer.Firmware.ESP32/test/run_host_tests.ps1
# same tests on real hardware: ESP-IDF project under test/on_target/
# HID enumeration/readback against a flashed board (standalone, not in .slnx):
dotnet run --project TomodachiDrawer.Firmware.ESP32/tests/integration -- --read 15
```

## CI & releases

`.github/workflows/dotnet-build.yml` builds the .NET app (Debug+Release) and runs `dotnet test`, compiles both RP firmwares, publishes all platform/runtime combos, and on a `*.*.*` tag auto-creates a GitHub release with per-platform archives. **Pushing a `MAJOR.MINOR.PATCH` tag cuts a release** — `-p:Version=<tag>` is injected at publish. The app `Version` also lives in `TomodachiDrawer.V2/TomodachiDrawer.V2.csproj`; bump it together with the tag.

## Upstream sync

This fork has **no shared git ancestry** with upstream (history was rewritten) — `git merge`/cherry-pick against upstream don't work; changes are **ported by hand**. `SYNC.md` tracks the last-synced upstream commit and what's been ported or intentionally skipped (notably upstream telemetry, which V2 omits). Update `SYNC.md`'s marker after any port.

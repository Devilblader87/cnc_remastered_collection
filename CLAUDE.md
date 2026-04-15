# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

Source code for the Command & Conquer Remastered Collection: the two game DLLs (`TiberianDawn.dll`, `RedAlert.dll`) and the standalone Map Editor. Per the upstream README, this repository is preservation-only and does not accept contributions; modifications are typically done in forks.

## Build

This project targets **Win32 only** and requires **Visual Studio 2017** (later versions emit packing-mismatch errors against the Windows 8.1 SDK headers used here). Required components:

- Windows 8.1 SDK
- MFC for Visual Studio C++
- Platform Toolset `v141` (set in the `.vcxproj` files)

There is no cross-platform / CLI build. Building must be done from Visual Studio.

### Game DLLs (`CnCRemastered.sln`)

- Contains `TiberianDawn` and `RedAlert` projects, both built as `DynamicLibrary` (DLLs).
- Only the `Release|x86` (Win32) configuration is wired up in the solution.
- Output goes to `bin/Win32/` at the repo root (e.g. `TiberianDawn.dll`, `RedAlert.dll`; debug builds get an `I` suffix on the TD target).
- Recommended build flow (from README): open the solution → `Build` → `Batch Build` → `Select All` → `Rebuild`.
- Compiler options of note: `MultiByte` character set, `StructMemberAlignment = 1Byte`, `ExceptionHandling = false`, `TreatWarningAsError = true`, suppressed warnings `4800;4244;4996`, MASM enabled (`masm.props`).
- Preprocessor identity macros: `TIBERIANDAWN_EXPORTS` / `REDALERT_EXPORTS` (and `TIBERIAN_DAWN` is used inside source to gate TD-specific code paths — see `DLLInterface.h`).

### Map Editor (`CnCTDRAMapEditor.sln`)

- Single C# project `CnCTDRAMapEditor.csproj`, root namespace `MobiusEditor`, `OutputType = WinExe`, **.NET Framework 4.6.2**, target platform **x64** (`AnyCPU` solution config but `PlatformTarget = x64`).
- Three configurations: `Debug` (assembly suffixed `D`, defines `DEVELOPER`), `Release` (defines `DEVELOPER`), `Gold` (release without `DEVELOPER`). All three define `STEAMWORKS_WIN;STEAMWORKS_X64`.
- Output: `CnCTDRAMapEditor/bin/<Config>/`.
- Uses Windows Forms; references Steamworks.NET (vendored under `CnCTDRAMapEditor/Steamworks.NET/`).

### Tests / Lint

There is no test suite, linter, or CI config in the repo. "Build clean with warnings-as-errors" is the only correctness gate for the C++ DLLs.

## Architecture

### Top-level layout

- `TIBERIANDAWN/` — C++ source for `TiberianDawn.dll` (the C&C: Tiberian Dawn game logic).
- `REDALERT/` — C++ source for `RedAlert.dll` (the C&C: Red Alert game logic).
- `CnCTDRAMapEditor/` — C# / WinForms map editor for both games.
- `SCRIPTS/tgautil.py` — Python 2 utility (uses `raw_input`, `StringIO`) for packing/unpacking TGA assets via JSON manifests; not part of the build.
- `bin/` — created by the build (gitignored).

### Game DLLs (TIBERIANDAWN / REDALERT)

These two directories are **parallel ports of the same engine** at different points in its evolution. File names, classes, and overall organization are largely shared (e.g. both have `BUILDING.CPP/H`, `AIRCRAFT.CPP/H`, `CONQUER.CPP`, `MAP.CPP`, `HOUSE.CPP`, etc.). When changing engine-level behavior, expect to make analogous edits in both trees — they are not a shared library.

- Each directory has its own bundled `WIN32LIB/` subfolder (the original Westwood "WWLIB" graphics/audio/input library). This is the only additional include path (`./win32lib`).
- Each directory has a `RESOURCE/` subfolder for the Win32 resource script.
- Filename convention is legacy Westwood DOS-era ALL-CAPS 8.3 (`*.CPP`, `*.H`, plus `*.ASM` / `*.INC` MASM sources in RedAlert). Preserve this style for new files in those trees.
- Engine entry to host (the Remastered front-end) is via `DLLInterface.cpp` / `DLLInterface.h` (and `DLLInterfaceEditor.cpp`). The host calls into exported C functions; the headers gate game-specific constants on `#ifdef TIBERIAN_DAWN`.
- `StructMemberAlignment = 1Byte` is mandated by the project — many on-disk and inter-DLL structs depend on packed layout. Do not change packing or insert padding casually.
- Exceptions are disabled and warnings are errors — code must compile cleanly under `/W3` minus the suppressed legacy warnings.

### Map Editor (CnCTDRAMapEditor)

WinForms application with a layered structure:

- `Model/` — game-agnostic data model: `Map`, `CellGrid<T>`, `CellMetrics`, `House`, `Trigger`, `TeamType`, plus base type definitions (`BuildingType`, `UnitType`, `OverlayType`, etc.) and instances (`Building`, `Unit`, `Infantry`, `Overlay`, ...). `OccupierSet` / `OverlapperSet` track per-cell occupancy.
- `TiberianDawn/` and `RedAlert/` — game-specific definitions (concrete `*Types.cs` lookup tables) and a `GamePlugin.cs` that implements `IGamePlugin` to load/save and configure a `Map` for that game.
- `Interface/` — abstractions that decouple model from editing: `IGamePlugin`, `ITool`, `IWidget`, `ICellOccupier`, `ICellOverlapper`, `INamedType`, `IBrowsableType`, `ITechnoType`.
- `Tools/` — per-edit-mode tools (`BuildingTool`, `InfantryTool`, `CellTriggersTool`, ...) selected from `MainForm`. `MainForm.ToolType` is a `[Flags]` enum that gates which tools are active for the loaded plugin.
- `Render/MapRenderer.cs` — drawing pipeline.
- `Widgets/`, `Controls/`, `Dialogs/` — UI surface (custom widgets, embeddable user controls, modal dialogs).
- `Utility/` — engine-adjacent helpers: `INI` (Westwood-style INI parser used by both games' map files), `Megafile` / `MegafileBuilder` / `MegafileManager` (the Remastered `.MEG` archive format), `WWCompression` (Westwood LCW/etc.), `TGASharpLib`, `TextureManager` / `TilesetManager` / `TeamColorManager`, `CRC`, `UndoRedoList`, `SteamworksUGC` (Steam Workshop publishing), `PropertyTracker` (binding/diff helper).
- `Steamworks.NET/` — vendored Steamworks SDK C# wrapper.
- `Event/` — event aggregation glue.

To add support for a new game-type entity in the editor: define the type in the appropriate `*Types.cs` under `TiberianDawn/` or `RedAlert/`, expose it through the `GamePlugin`, ensure the `Model` representation is sufficient, then wire any new editing UX through a `Tool` and the `MainForm` toolbar/`ToolType` enum.

## Conventions

- C++ source uses legacy ALL-CAPS filenames (`FOO.CPP` / `FOO.H`) and Westwood-era style. Match the surrounding file when adding code to `TIBERIANDAWN/` or `REDALERT/`; do not rename existing files to lowercase.
- Changes that are conceptually engine-level usually need to be mirrored between `TIBERIANDAWN/` and `REDALERT/` — they share heritage but not source.
- The C# editor namespace root is `MobiusEditor`, not the assembly name.
- Build artifacts (`bin/`, `Debug/`, `Release/`, `.vs/`, `*.user`) are gitignored — do not commit them.

## Git Workflow Note

Active development branch for AI-assisted changes in this fork: `claude/add-claude-documentation-dsuYx`. Push work there rather than to `master`.

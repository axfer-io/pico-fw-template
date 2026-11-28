# Pico C/C++ Firmware Template

Embedded systems · Control · Debugging ⚙️  
I/O 🔌, firmware 🔧, and systems that actually run 🚀

---

## Overview

This repository provides a **clean, reproducible template** for embedded firmware projects using the Raspberry Pi Pico SDK.

It is designed for:
- low-level C/C++ development
- deterministic builds
- on-target debugging
- minimal magic

---

## Requirements

- Raspberry Pi Pico SDK (`PICO_SDK_PATH` exported)
- CMake ≥ 3.23 (preset schema version 4)
- Ninja
- ARM GCC toolchain
- `pico-tools` installed at `~/pico/tools` (for flashing & OpenOCD)


## Supported Targets

- RP2040 (Pico / Pico W)
- RP2350 (Pico 2 / Pico 2 W)

---

## Features

- Out-of-tree builds per preset
- CMake presets (Debug / Release × all boards)
- OpenOCD flash target
- SWD debugging ready
- Compilation database generation for Clangd
- Optional NvChad integration (external dotfiles; not required to build)
- Firmware name derived from project directory automatically
- Modular structure: `src/` for application code, `lib/` for drivers and utilities

---

## Project Structure

```text
.
├── src/            # Application code
├── lib/
│   ├── drivers/    # Hardware drivers
│   └── utils/      # Utility functions
├── build/          # Generated build directories (git-ignored)
├── CMakeLists.txt
├── CMakePresets.json
└── README.md
```

### Adding source files

Add `.c` files to `src/CMakeLists.txt`:

```cmake
target_sources(${FW_NAME} PRIVATE
    main.c
    uart.c
)
```

### Adding SDK or custom libraries

Add them to `target_link_libraries` in the root `CMakeLists.txt`:

```cmake
target_link_libraries(${FW_NAME} PRIVATE
    pico_stdlib
    drivers
    utils
    hardware_i2c    # SDK library example
)
```

---

## Using this template

Clone the repository into a directory named after your project — the firmware will be named after the directory automatically. The example below assumes a local, committed template repository.

```bash
git clone --local pico-fw-template my-project
cd my-project
```

---

## Build Flow

Presets define the board and build type. Each preset has its own build directory.

| Board | Debug | Release |
| --- | --- | --- |
| Pico | `pico-debug` | `pico-release` |
| Pico W | `picow-debug` | `picow-release` |
| Pico 2 | `pico2-debug` | `pico2-release` |
| Pico 2 W | `pico2w-debug` | `pico2w-release` |

### Terminal workflow (no editor required)

Example for Pico 2 Debug:

```bash
cmake --preset pico2-debug
cmake --build --preset build-pico2-debug
cmake --build --preset flash-pico2-debug
```

The flash target builds the firmware when needed and invokes `~/pico/tools/flash.sh` with the ELF and SDK platform. A compatible Debug Probe and OpenOCD installation are required.

```bash
# Clean
cmake --build --preset build-pico2-debug --target clean
# Full rebuild
cmake --build --preset build-pico2-debug --clean-first
```

For Clangd without the custom editor integration, create a link to the active compilation database after configuring (replace an existing generated link only):

```bash
ln -sfn build/pico2-debug/compile_commands.json compile_commands.json
```

## NvChad Workflow (optional)

The custom NvChad configuration is maintained separately in the dotfiles repository. It requires Neovim, Clangd, nvim-dap, nvim-dap-ui, GDB (`gdb-multiarch`) and OpenOCD. The template itself does not install these mappings.

Open the project root with `nvim .` and use these normal-mode shortcuts:

| Key | Action |
| --- | --- |
| F2 | Select board and Debug/Release preset |
| F3 | Configure CMake |
| F4 | Clean |
| F5 | Attach debugger / Continue |
| F6 | Build (configure automatically if needed) |
| F7 | Build and flash |
| F8 | Toggle DAP UI |
| F9 | Toggle breakpoint |
| F10 | Step over |
| F11 | Step into |
| F12 | Step out |
| Shift + F4 | Reconfigure and rebuild |
| Shift + F5 | Stop debugging |
| Shift + F9 | Clear breakpoints |

Kitty may report the shifted keys as F16, F17 and F21 respectively; the custom mappings accept both forms.

### First project session

1. Open `src/main.c` and press F2 to select the correct board and build type.
2. Press F6 to configure and compile, or F7 to configure, build and flash.
3. Return to the source buffer to continue editing.

The selected preset is stored per project in `build/.nvim-preset`. The custom integration updates the root `compile_commands.json` symlink to the selected preset's generated database and restarts Clangd. A new preset must be configured before its database exists. Generated files and local preset state are ignored by Git.

## Debugging

Use a Debug preset and connect the Debug Probe via SWD. In NvChad, press F7 to flash the matching firmware, set a breakpoint with F9, then press F5 to attach. F5 does not itself build or flash the firmware. OpenOCD is started by the custom DAP configuration when needed and GDB connects on TCP port 3333. Stop the session before changing boards or flashing again.

Without NvChad, start OpenOCD with the appropriate MCU target and attach GDB to port 3333 using the matching ELF.

The integrated LED on Pico W and Pico 2 W is controlled by CYW43 rather than the ordinary GPIO LED interface; application code must account for the selected board.

The editor workflow has been validated on the Pico 2 Debug configuration; other board and build combinations are supported by the preset layout but have not all been independently tested.

---

## Design Principles

- Explicit control over convenience
- Debug-first mindset
- Hardware-driven design
- Minimal abstractions

---

## Author

**axfer-io**  
Embedded systems · Control · Debugging  
Firmware and systems that actually run.

---

## License

MIT
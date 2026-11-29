> **Fleet floor** (read first): @~/Development/Projects/AGENTS.md
> Shared rules for every project under `~/Development/Projects/`. This file adds only what is specific to Faderport.

# Faderport

MIDI bridge translating the original PreSonus FaderPort's native protocol into Mackie Control
Universal, so the hardware works with Logic, Cubase, Live, Reaper and any MCU-compatible DAW.
C++ (`cpp/`); ships as a macOS DMG.

## Build, test, run

From `cpp/`, run `cmake -B build -DCMAKE_BUILD_TYPE=Release` and `cmake --build build -j$(sysctl -n hw.ncpu)`.
On macOS open `build/FaderPortMCU.app`, or run `./build/faderport_mcu_cli` (both from `cpp/`).

## Ground truth

- If present, the ignored local `DEVLOG.md` contains protocol reverse-engineering notes.
  Use `README.md` and `cpp/` when working from a fresh checkout.
- `README.md` is the user-facing description.

## Gotchas

TODO.

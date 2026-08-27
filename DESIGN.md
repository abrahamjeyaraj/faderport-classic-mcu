# FaderPort MCU Bridge design

verified: 2026-08-27

## Purpose

FaderPort MCU Bridge translates the original PreSonus FaderPort Classic's native USB MIDI
protocol into Mackie Control Universal (MCU), and translates MCU feedback back to the hardware.
It is a macOS menu bar application with a command-line build for diagnostics.

The supported device is the original single-fader FaderPort, USB vendor `0x0194`, product
`0x0001`. FaderPort V2, FaderPort 8, and FaderPort 16 are outside the supported boundary.

## Data flow

```text
FaderPort Classic <-> native USB MIDI <-> bridge <-> virtual MIDI <-> DAW
```

The bridge performs the native-mode handshake, creates the `FaderPort MCU` virtual port, and
translates buttons, fader, touch, encoder, transport, navigation, LED, and MCU handshake
messages. The physical fader has one selected track channel plus a master mode. Nine fader
positions are cached in memory to compensate for DAWs that do not resend positions on track
navigation.

## Design boundaries

- The real-time path is callback-based and uses RtMidi; translation is intended to remain fast
  and bounded.
- Native button values, asymmetric fader resolution, encoder debounce and direction hysteresis,
  and DAW-specific Logic/Cubase handshakes are protocol constraints, not generic MIDI choices.
- Shift handling and master-mode selection are bridge behavior and are not forwarded as generic
  controls.
- The bridge is a MIDI translator, not a DAW, plugin host, or general device driver.
- The C++ implementation uses CMake and fetches RtMidi as a build dependency. The distributed
  macOS DMG is a separate packaging boundary from source builds.

## Runtime and distribution

The README documents a CMake source build, a menu bar binary, a CLI binary, and a macOS DMG
installation. The license is MIT. The project documentation identifies code signing and
notarization as remaining distribution work.

## Known unknowns

- The exact supported macOS release range and tested DAW/device matrix are not recorded.
- Reconnect behavior, malformed SysEx handling, and MIDI flood limits are not specified here.
- The final packaging, update, and binary authenticity process is not defined by the repository.
- The current development guide still marks the canonical build commands as TODO, although the
  README documents a source-build command.

## Evidence

Verified against `AGENTS.md`, `README.md`, `DEVLOG.md`, `LICENSE`, and the root build layout on
2026-08-27.

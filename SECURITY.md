# FaderPort MCU Bridge security

verified: 2026-08-27

## Trust boundaries

- The physical FaderPort supplies USB MIDI, including native protocol messages and SysEx.
- The bridge creates a virtual MIDI port and exchanges control messages with the selected DAW.
  Other applications able to access those MIDI ports may observe or send control traffic.
- The downloaded DMG and bundled application are a supply-chain boundary. The development log
  identifies code signing and notarization as unfinished work.
- RtMidi and the CMake-fetched build dependencies are trusted inputs during development.

## Secrets

No secret values are included here. The bridge has no documented API credential or account
secret. Do not put signing credentials, private certificates, MIDI captures containing private
session information, or local absolute paths into the repository. A codesigning identity, when
used for packaging, is not a substitute for protecting the corresponding keychain private key.

## Risks and controls

- **Device and protocol input:** validate message lengths and status/data bytes before translating
  native MIDI or SysEx. Keep callback work bounded and avoid introducing blocking operations in
  the MIDI path.
- **Cross-application control:** verify the selected hardware and virtual ports before sending
  commands. A wrong port can control another MIDI client or device.
- **Download integrity:** distribute only through an authenticated release process and provide a
  verifiable signed/notarized artifact once available. Users should not bypass Gatekeeper for an
  unverified binary.
- **Dependency risk:** review CMake FetchContent changes and pin updates deliberately.
- **Privacy:** MIDI captures and DAW mappings can reveal projects or performance data. Treat logs
  and captures as user data and avoid verbose logging in normal operation.

## Reporting

No dedicated security contact or disclosure process is documented. Report privately to the
maintainer through an existing project channel rather than publishing MIDI captures or binaries
in a public issue. Include the affected build or protocol path, impact, and a minimal
reproduction with hardware or private data removed. Revoke exposed signing material through the
certificate owner.

## Open security questions

- Release signing, notarization, update authenticity, and artifact verification.
- Message validation and flood behavior across all native and MCU paths.
- macOS permission requirements and the exact set of applications that can access the virtual
  port.
- Whether diagnostics can emit sensitive MIDI payloads.

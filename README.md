# Ben

[Download Ben 0.8.0 for Apple silicon](https://github.com/BraD215687/ben/releases/download/v0.8.0-mac-preview/Ben-0.8.0-macOS-AppleSilicon.zip) — extract the ZIP on your Mac and open **Ben.app**.

[Release notes](https://github.com/BraD215687/ben/releases/tag/v0.8.0-mac-preview) · [Windows runner 0.8.0](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.8.0)

Ben is the Apple silicon macOS secondary controller for the Windows QUASAR runner. The Mac runs the QUASAR menu and sends mouse output through MAKCU USB serial. Screen capture, activation keys and GPU inference stay on the Windows main PC.

## Wi-Fi setup

Update both computers to 0.8.0. Requirements: Apple silicon, macOS 13+, the Windows runner, and a working MAKCU USB serial connection.

1. Put both computers on the same local network. Wi-Fi or Ethernet works.
2. Open the Windows runner and its **Connections** tab. Keep its eight-digit Wi-Fi pairing code available.
3. On the Mac, open **Connections → Wi-Fi**, choose the discovered PC, enter its pairing code and connect. If discovery is unavailable, enter the runner's local IPv4 address.
4. Connect MAKCU, apply settings and use **Start AI**.

Allow normal local-network access prompts. No Bluetooth pairing or router port forwarding is needed for Wi-Fi mode. Automatic reconnect keeps output paused. Classic Bluetooth remains an optional fallback; a BLE-only link cannot carry its RFCOMM protocol.

## MAKCU USB connection

Connect MAKCU **USB1** to the main PC, **USB2** to the Mac using a data cable, and **USB3** to the mouse. Wi-Fi replaces the connection between the computers; it does not replace MAKCU's USB control connection.

USB-C supports data when the cable and adapter support it. Unlock the Mac before replugging and approve the accessory if prompted. If WCH/CH343 appears in **System Information → USB** but no serial port exists, check the [chip maker's macOS driver instructions](https://github.com/WCHSoftGroup/ch34xser_macos). See [Apple's USB accessory guidance](https://support.apple.com/en-us/102282).

## Source and validation

The application source is in `source.zip`. Settings, pairing data, models and logs are excluded. The published app was built from commit `68389b8915a7da7099a192378b94a9a9f5b36601` in [this successful macOS build](https://github.com/BraD215687/ben/actions/runs/47706573832). The download adds distribution notices and instructions beside the unchanged, sealed app.

Validation: 59 passing native Mac tests, four native callback test groups under AddressSanitizer and UndefinedBehaviorSanitizer, and 22 menu renders across two window sizes. Full-workspace correctness checks passed, with non-blocking style and unused-code warnings remaining. The locked curve25519-dalek dependency has a [published AVX-512 advisory](https://rustsec.org/advisories/RUSTSEC-2026-0620.html); every build forces the upstream-recommended serial backend, verified during packaging. Connection behavior still needs a physical MacBook, Windows PC and MAKCU test.

Wi-Fi uses SPAKE2 pairing bound to the encrypted TLS session, with one active controller. Rejected pairing cannot interrupt an existing controller. The app does not start mouse output automatically.

This preview has ad-hoc integrity signing, without Apple Developer ID signing or notarization. The app requests no administrator elevation; installation of a missing USB driver may require separate approval. No security settings or quarantine flags are changed.

# Ben

[Download Ben for Apple silicon](https://github.com/BraD215687/ben/releases/download/v0.7.3-mac-preview/Ben-0.7.3-macOS-AppleSilicon.zip) — extract the ZIP on your Mac and open **Ben.app**.

[Release notes and setup](https://github.com/BraD215687/ben/releases/tag/v0.7.3-mac-preview)

Apple silicon macOS secondary controller for the Windows QUASAR runner. The Mac runs the existing dark QUASAR menu and sends output through MAKCU USB serial. Screen capture, activation keys and GPU inference stay on the Windows main PC. Communication uses paired, encrypted Classic Bluetooth and the existing pinned TLS protocol.

Requirements: Apple silicon, macOS 13+, paired Windows PC, and a USB serial driver exposing MAKCU as `/dev/cu.usb...`. Select the paired runner and USB port in Connections, Apply settings, then use Start AI. The Models tab uploads ONNX files to the main PC.

The reviewed application source is in `source.zip`. Settings, pairing data, models and logs are excluded. The workflow produces the ARM64 application; the published ZIP additionally includes distribution notices and instructions beside the unchanged, sealed app.

Validation: 46 passing native Mac tests and 20 menu renders across both window sizes. Physical MacBook Bluetooth and MAKCU hardware compatibility remains untested.

This preview has ad-hoc integrity signing, without Apple Developer ID signing or notarization. Gatekeeper may require approval by the Mac owner or administrator. The app requests no administrator elevation; a missing USB driver may require separate installation. No security settings or quarantine flags are changed.

[Windows downloads](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.7.0)

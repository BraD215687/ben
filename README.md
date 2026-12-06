# Ben

Apple silicon macOS secondary controller for the Windows QUASAR runner.

The Mac runs the existing QUASAR menu and sends output through MAKCU USB serial. Screen capture, activation keys and GPU inference stay on the Windows main PC. Communication between the computers uses paired, encrypted Classic Bluetooth with the existing pinned TLS session protocol.

The reviewed source is in `source.zip`. It excludes personal settings, pairing data, logs, models and existing executable releases. The workflow builds a native ARM64 `Ben.app` on a macOS runner. A compiled preview will be linked here after the build passes; source alone is not a Mac application.

Requirements: Apple silicon, macOS 13+, paired Windows PC, and a USB serial driver exposing MAKCU as `/dev/cu.usb...`. The app does not request administrator elevation. A missing USB driver may require separate system installation.

This preview uses ad-hoc integrity signing only, without an Apple Developer ID certificate or notarization. Actual Mac Bluetooth and MAKCU hardware compatibility still needs validation. No security settings or quarantine flags are changed.

[Windows downloads](https://github.com/BraD215687/quasar-downloads/releases/tag/v0.7.0)

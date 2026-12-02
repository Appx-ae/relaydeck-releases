# Security Policy

## Supported Versions

Only the latest published release on [walidriachy/relaydeck-releases](https://github.com/walidriachy/relaydeck-releases/releases/latest) receives security updates and patches.

## Reporting a Vulnerability

If you discover a security vulnerability in **RelayDeck** or the **Appx** licensing integration, please report it privately rather than opening a public issue:

- **Contact:** Email `walidriachy@outlook.com` with the subject `[Security] RelayDeck`
- **Include:** Steps to reproduce, affected OS/version, and impact summary
- **Response target:** Initial acknowledgement within 48 hours

## Binary & Session Security Architecture

- **Strict Session Isolation:** Each messenger account runs inside its own isolated Electron partition (`persist:rd-<id>`) with `contextIsolation: true`, `nodeIntegration: false`, and `sandbox: true`.
- **Tamper Protection:** Packaged macOS and Windows binaries ship with **Electron Fuses** locked (`RunAsNode: false`, `EnableNodeOptionsEnvironmentVariable: false`, `EnableNodeCliInspectArguments: false`, `OnlyLoadAppFromAsar: true`, `EnableEmbeddedAsarIntegrityValidation: true`), zero `.map` source maps, and disabled production DevTools.
- **Cryptographic Licensing:** Desktop entitlements are verified locally using hardcoded **Ed25519 (`EdDSA`)** public-key signatures issued by `https://www.appx.ae`.
- **Download Verification:** Every official release includes `SHA256SUMS.txt` on [walidriachy/relaydeck-releases](https://github.com/walidriachy/relaydeck-releases/releases/latest).

# RelayDeck Releases

Official desktop installers and auto-update feed for **RelayDeck** (macOS Apple Silicon, macOS Intel, and Windows 64-bit).

- **Official website & licenses:** [https://appx.ae](https://appx.ae)
- **Latest downloads:** [Releases → Latest](https://github.com/walidriachy/relaydeck-releases/releases/latest)

## Which File Should I Download?

- **Mac (Apple Silicon M1/M2/M3/M4):** `RelayDeck-<version>-arm64.dmg`
- **Mac (Intel):** `RelayDeck-<version>.dmg`
- **Windows (64-bit):** `RelayDeck-Setup-<version>.exe`

## Verify Your Download

Compare the SHA-256 hash of your installer against `SHA256SUMS.txt` attached to each release:

```bash
# macOS
shasum -a 256 RelayDeck-<version>-arm64.dmg

# Windows (PowerShell)
Get-FileHash .\RelayDeck-Setup-<version>.exe -Algorithm SHA256
```

---

Copyright (c) 2026 **walidriachy**. All Rights Reserved. Official builds are distributed exclusively via [appx.ae](https://appx.ae) and this repository.

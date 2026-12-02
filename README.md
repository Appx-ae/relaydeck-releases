<div align="center">

# RelayDeck

**Run Personal and Business WhatsApp, Telegram, Slack, Discord, and Web Apps side by side in isolated local containers — built for speed and privacy on Mac & Windows.**

[![Latest Release](https://img.shields.io/github/v/release/Appx-ae/relaydeck-releases?label=download&color=ea580c)](https://github.com/Appx-ae/relaydeck-releases/releases/latest)
[![License](https://img.shields.io/badge/license-Proprietary%20%C2%B7%20All%20Rights%20Reserved-334155)](./LICENSE)
[![macOS](https://img.shields.io/badge/Mac-Apple%20Silicon%20%26%20Intel-111827?logo=apple&logoColor=white)](https://github.com/Appx-ae/relaydeck-releases/releases/latest)
[![Windows](https://img.shields.io/badge/PC-Windows%2010%2F11%2064--bit-2563eb)](https://github.com/Appx-ae/relaydeck-releases/releases/latest)
[![Appx](https://img.shields.io/badge/store-appx.ae-0284c7)](https://www.appx.ae/apps/relaydeck)

[**Download**](#download) · [**First-Time Install**](#first-time-install) · [**Features**](#highlights) · [**Free vs Pro**](#free-vs-pro) · [**Verify Checksum**](#verify-your-download) · [**Security**](./SECURITY.md) · [**Official Site**](https://www.appx.ae/apps/relaydeck)

</div>

---

## Download

Get the latest official installer from **[appx.ae/apps/relaydeck](https://www.appx.ae/apps/relaydeck)** or the **[Latest Release](https://github.com/Appx-ae/relaydeck-releases/releases/latest)**:

| Platform | File to Download |
|---|---|
| **macOS · Apple Silicon (M1 / M2 / M3 / M4)** | `RelayDeck-<version>-arm64.dmg` |
| **macOS · Intel** | `RelayDeck-<version>.dmg` |
| **Windows · 64-bit (Windows 10 / 11)** | `RelayDeck-Setup-<version>.exe` |

*(Ignore `.zip`, `.blockmap`, and `.yml` files — those power automatic in-place updates inside RelayDeck.)*

## First-Time Install

- **macOS:** Open the `.dmg` and drag **RelayDeck** into **Applications**. On first launch, if macOS says it could not verify the developer, open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**. *(Only needed once; all future updates install automatically inside the app.)*
- **Windows:** Run the `.exe` installer. If Windows SmartScreen appears, click **More info → Run anyway**. *(Only needed once; future updates install automatically.)*

## Highlights

- **100% Isolated Local Sessions:** Run multiple WhatsApp, Telegram, Messenger, Instagram, Slack, Discord, and custom web accounts simultaneously with zero cookie cross-talk.
- **Side-by-Side Split View (`Cmd/Ctrl + \`) & Pop-Out Mini Windows:** View two accounts at once with a draggable split divider, `50/50` snap, and per-workspace split memory, or detach any live chat into a floating always-on-top mini window with zero reload.
- **Unread Triage & Follow-Up Reminders (`Cmd/Ctrl + Shift + R`):** Filter across all workspaces to clear unread chats down to Inbox Zero, and schedule native follow-up reminders with quick presets and snooze banners.
- **Privacy Shield (`Cmd/Ctrl + Shift + B`) & Stealth Boss-Key (`Cmd/Ctrl + Shift + H`):** Blur chats during screen shares or instantly swap all chats and mini windows into a silent focus screen with Touch ID/PIN restore.
- **Smart Productivity Suite:** Quick-Reply Snippets with custom `{{variable}}` fill-ins (`Cmd/Ctrl + ;`), Auto-Sorted Downloads (`Workspace/Account/YYYY-MM`), Universal Obsidian Dark Mode, Work-Hours Focus Schedules, Command Palette (`Cmd/Ctrl + K`), WhatsApp Direct Chat (`Cmd/Ctrl + Shift + N`), Unified Activity Feed (`Cmd/Ctrl + Shift + U`), Native Find in Page (`Cmd/Ctrl + F`), Live RAM Monitor, and Per-Account Proxies.

## Free vs Pro

- **Free:** Up to 2 isolated accounts, Side-by-Side Split View, Unread Triage Mode, Universal Obsidian Dark Mode, Privacy Shield, Do Not Disturb, Custom Sounds, Multilingual Spellcheck, Find in Page, Download Manager, Live RAM Monitor, Compact Sidebar, 4 Glass Accents, and Automatic Updates.
- **RelayDeck Pro ($49/yr or $119 Lifetime) & Appx All-Access Pass ($9/mo or $79/yr across all Appx apps):** Unlimited accounts, Follow-Up Reminders, Auto-Sorted Downloads, Pop-Out Floating Mini Windows, Panic / Stealth Boss-Key, Smart Fill-In Snippet Variables, Work-Hours Focus Schedules, WhatsApp Direct Chat, Touch ID & PIN Lock, Per-Account Proxies, Unified Activity Feed, and Backup/Transfer. Get a license at **[appx.ae/pricing](https://www.appx.ae/pricing)**.

## Verify Your Download

Compare the SHA-256 hash of your installer against `SHA256SUMS.txt` attached to every release:

```bash
# macOS
shasum -a 256 RelayDeck-<version>-arm64.dmg

# Windows (PowerShell)
Get-FileHash .\RelayDeck-Setup-<version>.exe -Algorithm SHA256
```

---

Copyright (c) 2026 **walidriachy**. All Rights Reserved. Official RelayDeck builds are distributed exclusively via **[appx.ae](https://www.appx.ae)** and this repository. Not affiliated with WhatsApp LLC, Meta Platforms, Inc., or Telegram FZ-LLC.

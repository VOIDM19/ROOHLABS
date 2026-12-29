# ROOH Labs — Public Releases

This repository hosts official compiled releases, checksums, and signed update catalogs for **ROOH Labs** (including **Kick Presence**, **ROOH DECK**, and **ROOH Island**). It contains **no source code** — only release assets and this README.

## Download & Verify

1. Open the **[Latest Release](https://github.com/VOIDM19/ROOHLABS/releases/latest)** and download `ROOH-Labs-<version>-win-x64.exe` and `ROOH-Labs-<version>-win-x64.exe.sha256`.
2. Verify the SHA-256 hash in PowerShell before running:
   ```powershell
   Get-FileHash .\ROOH-Labs-<version>-win-x64.exe -Algorithm SHA256
   Get-Content .\ROOH-Labs-<version>-win-x64.exe.sha256
   ```
   Both 64-character hex strings must match identically.
3. Run the executable (no administrator prompt required).

## Security Warnings You May See

- **Windows SmartScreen:** Early builds that are not yet Authenticode-signed with a commercial EV/OV certificate may show "Windows protected your PC". Only click **More info → Run anyway** if you downloaded directly from [VOIDM19/ROOHLABS Releases](https://github.com/VOIDM19/ROOHLABS/releases) and the SHA-256 matches.
- **Android Play Protect:** The companion `ROOH-DECK.apk` is signed with our release key and distributed outside Google Play, so Android may prompt to scan or allow installation from unknown sources.

## System Requirements

- **PC:** Windows 10 (22H2+) or Windows 11 (64-bit x64), Microsoft Edge WebView2 Runtime (auto-bootstrapped if missing by the installer).
- **Android (optional, ROOH DECK):** Android 9.0 (API 28) or newer.
- **iPhone (optional, ROOH DECK PWA):** iOS Safari on the same private Wi-Fi network.

## Privacy & Support

- ROOH Labs requires **no accounts** and sends **no telemetry**. See `PRIVACY.md` in the release/documentation for every outbound and local network request.
- Found a bug? Open an issue at **[VOIDM19/ROOHLABS/issues](https://github.com/VOIDM19/ROOHLABS/issues)** and paste only the redacted text from **Copy diagnostics**. Never post PINs, tokens, or `config.json`.

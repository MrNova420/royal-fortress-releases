# Royal Fortress Launcher

The official launcher for **Royal Fortress** — encrypted cheat delivery for Royal Exploits.

## Download

Go to [**Releases**](../../releases/latest) and download the latest `RoyalFortressLauncher.exe` and `loader.exe`.

## Security Model

- **Source is never shipped.** The launcher is built from private source and obfuscated (control-flow + string encryption) before packaging. Only the protected `.exe` binaries are published here — no source code, debug symbols, or plain-text configs.
- **Payloads are encrypted at rest and in transit.** Every file is sealed with **ChaCha20-Poly1305** (per-file keys, per-file AAD) and streamed from the server. Files are decrypted **only in memory** and never written to disk.
- **Auto-cleanup.** All temporary memory and spawned processes are wiped on close.
- Release artifacts contain **only the binaries** — the auto-generated GitHub "Source code" archives are stripped from every release.

## How It Works

1. Download and run the launcher.
2. Log in with your royalexploits.qzz.io account.
3. Your purchased products appear in the grid.
4. Click **LAUNCH** on any product — the encrypted payload is streamed, decrypted in memory, and injected/executed.
5. Close the launcher when done — everything is cleaned up automatically.

## Launch Types

| Type | Description | Target Process | Entry Point |
|------|-------------|----------------|-------------|
| **DLL Inject** | Injects a DLL into the running game | The game's `.exe` (e.g. `RustClient.exe`) | — |
| **EXE Run** | Runs a bundled/standalone EXE | The game's `.exe` | — |
| **Script** | Runs a script (PowerShell/batch) | The game's `.exe` (context) | — |
| **Bundle** | Self-contained package (EXE + deps) | The game's `.exe` | The bundled launcher `.exe` to start first |

## System Requirements

- Windows 10 or 11
- Administrator privileges (required for injection)
- .NET runtime is bundled in the self-contained build

## Support

- Website: [royalexploits.qzz.io](https://royalexploits.qzz.io)
- FAQ: [royalexploits.qzz.io/faq](https://royalexploits.qzz.io/faq)

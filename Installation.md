🇪🇸 [[Español|Instalacion]]

# Installation

## Download the executable

1. Download `zas-v0.5.0-windows-x64.exe` from the [latest release](https://github.com/Darkvus/zas/releases/latest).
2. Check it against `SHA256SUMS.txt` from the same release, for example `Get-FileHash .\zas-v0.5.0-windows-x64.exe`.
3. Run it. There is no installer: Zas lives in the tray.

The file is not code-signed yet, so SmartScreen may ask you to confirm.

## Scoop

```powershell
scoop install https://raw.githubusercontent.com/Darkvus/zas/main/packaging/scoop/zas.json
```

Scoop updates it with its own commands.

## winget

A winget manifest is kept in the repository (`packaging/winget`). Publishing it to `microsoft/winget-pkgs` is a manual step, so check whether the package is available before relying on it; otherwise use the executable or Scoop.

## Build from source

You need [Bun](https://bun.sh) 1.4, Rust (the version in `rust-toolchain.toml`), the Visual Studio C++ build tools and the WebView2 runtime.

On Windows:

```powershell
bun install
bun run build
cargo build --release -p zas --features custom-protocol
```

The program is `target\release\zas.exe`.

From WSL, with the sources on the Linux side:

```sh
bun install
cargo test                          # core
scripts/windows.sh                  # release build with the Windows toolchain
scripts/windows.sh test -p zas      # tests that need Windows
```

That build is written to `%USERPROFILE%\zas-build\target\release\zas.exe`. Quit Zas before rebuilding: Windows locks a running executable.

## First run

- Zas starts in the tray. Press `Win+Space` to open the launcher.
- Type `settings` (or use the tray icon) to open the settings window: shortcuts, language, theme, "Start with Windows" (off by default) and *Check for updates* (off by default). See [[Themes-and-Settings]].
- Your data lives in `%APPDATA%\Zas`: `settings.toml`, `usage.json`, `snippets.toml` and the `commands` folder.
- Zas follows the Windows display language (English or Spanish) unless you choose one.
- Optional: install [Everything](https://www.voidtools.com/) and its `es.exe` client for [[Files]]; `code` on the `PATH` for the Windows VS Code option in [[Projects]].

## About Win+Space

Windows reserves `Win+Space` to switch the input language, so Zas takes it with a low-level keyboard hook. The hook only looks at the space bar and the modifier keys; it stores and sends nothing. Some security tools are wary of any keyboard hook.

- While Zas runs, `Win+Space` no longer switches the input language.
- Over a window that runs as administrator, Windows keeps the shortcut for itself.
- To use something else, change `hotkey` in the settings window or in `settings.toml`.

If the shortcut cannot be used, Zas says so and lets you pick another. See also [[FAQ-and-Troubleshooting]].

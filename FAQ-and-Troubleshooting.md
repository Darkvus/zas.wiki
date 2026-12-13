🇪🇸 [[Español|Preguntas-y-problemas]]

# FAQ and troubleshooting

**Win+Space does nothing, or Windows still switches the input language.**
Over a window that runs as administrator Windows keeps the shortcut. Some security software may block keyboard hooks. Choose another `hotkey` in the settings. While Zas runs, `Win+Space` no longer switches the input language ([[Installation]]).

**SmartScreen warns about the executable.**
The file is not code-signed yet. Check it against `SHA256SUMS.txt` from the release.

**`PrintScreen` opens the Snipping Tool.**
Windows 11 gives it to the Snipping Tool. Turn that off in *Settings, Accessibility, Keyboard*, or set another `capture_hotkey` ([[Screenshot]]).

**`file` only shows a link to a download page.**
Install [Everything](https://www.voidtools.com/) and its `es.exe` command-line client ([[Files]]).

**No projects are listed.**
Zas looks two levels deep under `project_roots` (WSL) and `windows_project_roots` (Windows). Change them in `settings.toml` ([[Projects]]). Windows projects need `git` on the `PATH` for their branch.

**`code zas (Windows)` does nothing.**
It needs `code` on the `PATH`, and refuses folder names with `& | ^ % " < > ! ( )`.

**My script command does not show.**
Type its folder name to see why it cannot be used. Check the keyword is one word, type a space after it, and check `command.toml` for unknown keys ([[Script-Commands]]). Scripts must answer in 2 seconds in `filter` mode.

**Programs started by a WSL command are not found (nvm, for example).**
WSL programs start without a login shell; use full paths.

**`Ctrl+Enter` on a snippet does not paste.**
It does not work in programs running as administrator; the text is still on the clipboard ([[Snippets]]).

**My accent colour is ignored.**
It must be `#RRGGBB`. Zas reports one it cannot read.

**My `settings.toml` change has no effect.**
Edits by hand apply on the next start. A file with unknown keys is an error.

**Clipboard history is empty after restarting.**
By design: it is memory only ([[Clipboard-History]]).

**Windows from another virtual desktop are not in `win`.**
Not supported ([[Windows]]).

**I cannot rebuild: the file is locked.**
Quit Zas first; Windows locks a running executable.

Report bugs or ask for features in the [issue tracker](https://github.com/Darkvus/zas/issues).

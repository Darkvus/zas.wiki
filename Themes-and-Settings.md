🇪🇸 [[Español|Temas-y-ajustes]]

# Themes and settings

Settings live in `%APPDATA%\Zas\settings.toml`. The settings window (type `settings`, or use the tray icon) writes it for you; edits made by hand apply on the next start. Unknown keys are an error.

## Settings window

Changes both shortcuts by recording the keys you press, plus language, theme, accent, backdrop, "Start with Windows" (off by default), *Check for updates* (off by default) and a button that opens the Windows keyboard settings.

## settings.toml reference

| Key | Default | Meaning |
|-----|---------|---------|
| `hotkey` | `"Win+Space"` | Opens and closes the launcher |
| `capture_hotkey` | `"PrintScreen"` | Starts a [[Screenshot]]; empty turns it off |
| `language` | `"system"` | `"system"`, `"en"` or `"es"` |
| `theme` | `"system"` | `"system"`, `"light"` or `"dark"` |
| `accent` | none | Optional `#RRGGBB`; an unreadable one is ignored and reported |
| `backdrop` | `"solid"` | `"solid"`, `"mica"` or `"acrylic"` |
| `preview` | `true` | [[Preview]] pane (`Ctrl+I` toggles it) |
| `clipboard_history` | `true` | [[Clipboard-History]], memory only |
| `check_updates` | `false` | Daily update check, see [[Privacy]] |
| `project_roots` | `["~/proyectos", "~/projects"]` | WSL folders searched for git projects ([[Projects]]) |
| `windows_project_roots` | `%USERPROFILE%\proyectos`, `\projects`, `\source\repos` | Windows folders searched for git projects |
| `editor` | `"auto"` | What edits the commands: an editor's id, or `auto` |
| `[[quick_links]]` | `g`, `gh`, `yt`, `so`, `maps`, `wiki` | Web searches with `keyword`, `name`, `url` ([[Web-Searches]]) |

```toml
hotkey = "Win+Space"
capture_hotkey = "PrintScreen"
language = "system"
theme = "system"
accent = "#5b4cdb"
backdrop = "solid"
preview = true
clipboard_history = true
check_updates = false

[[quick_links]]
keyword = "d"
name = "docs.rs"
url = "https://docs.rs/{}"
```

Autostart is stored by Windows rather than in this file; use the settings window or the tray.

## Themes

- `theme` follows the Windows light or dark mode unless you choose one.
- `accent` colours the selection and the buttons; Zas picks the text colour that reads best on it.
- `backdrop`: `mica` and `acrylic` let the desktop show through the launcher (Windows 11 draws Mica; Acrylic needs Windows 10 or later). If Windows cannot draw the effect, the panel stays solid.
- A quick opening animation is skipped when Windows reduced motion is on.

## Other files

| File | Content |
|------|---------|
| `usage.json` | Ranking counts ([[Applications-and-Search]]) |
| `snippets.toml` | [[Snippets]] |
| `commands\` | [[Script-Commands]] |

🇪🇸 [[Español|Captura-de-pantalla]]

# Screenshot

Press `PrintScreen` (or *Take a screenshot* in the tray menu), drag over the area you want and annotate it if you like. `Enter` copies it and `Ctrl+S` saves a PNG in `Pictures\Zas`. `Esc` cancels. **Nothing is uploaded.**

The screen under the cursor is captured before any Zas window opens, so Zas is never in the picture. The copy and the file are the selected pixels at the screen's own resolution, not scaled.

## Annotations

Pen, line, arrow, rectangle, highlighter, pixelate (hides a token or an email), numbered steps and text; three thicknesses, six colours and undo. They are clipped to the selection. The selection can be moved and resized by its handles and shows its size in pixels.

## Modes

- Click a window instead of dragging to select exactly that window.
- `R` repeats the last area.
- Type `timer` in the launcher (or use the tray menu) to capture after 5 seconds, which catches menus and tooltips.
- Type `all screens` to copy a picture of every screen to the clipboard (without annotations).

## Saving

| Key | Action |
|-----|--------|
| `Enter` / `Ctrl+C` | Copy |
| `Ctrl+S` | Save a PNG in `Pictures\Zas` (never overwrites a file) |
| `Ctrl+Shift+S` | Save and show the file in Explorer |
| `Ctrl+P` | Copy the file's path |
| `Ctrl+L` | Copy the path as WSL sees it (`/mnt/c/Users/...`), ready for a Linux terminal or Claude Code |

## Shortcut

```toml
capture_hotkey = "Ctrl+Shift+S"   # empty turns the screenshot off
```

Windows 11 gives `PrintScreen` to the Snipping Tool by default. Turn that off in *Settings, Accessibility, Keyboard*, or pick another shortcut. The settings window has a button that opens the Windows keyboard settings. If the shortcut cannot be registered, the tray entry still works.

## Known limits

- The editor works on the screen under the cursor.
- Protected video (DRM) is black in the picture, as in every screenshot tool that uses GDI.

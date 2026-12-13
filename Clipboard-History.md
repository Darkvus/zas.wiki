🇪🇸 [[Español|Historial-del-portapapeles]]

# Clipboard history

Type `clip` to see what you copied lately, `clip token` to filter it. `Enter` copies the chosen text again; `clip clear` forgets everything.

- Memory only: nothing is written to disk and it is gone when Zas quits.
- Keeps the last 50 texts (not longer than 20,000 characters).
- Skips what password managers mark as private.
- The [[Preview]] pane shows the full text of an entry.

Turn it off for good in `settings.toml`:

```toml
clipboard_history = false
```

See [[Privacy]].

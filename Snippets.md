🇪🇸 [[Español|Fragmentos]]

# Snippets

Texts you type often live in `%APPDATA%\Zas\snippets.toml`, next to the settings. Type `snip` to list them, `snip sign` to narrow the list, or just the keyword of one (`sig`).

| Key | Action |
|-----|--------|
| `Enter` | Copy the text and show "Copied" |
| `Ctrl+Enter` | Copy it and paste it into the window you were using |

Type `snippets` and open *Snippets file* to edit the file; Zas creates it with a commented example the first time. It is read again every time the launcher opens.

```toml
[[snippets]]
keyword = "sig"
name = "Email signature"
text = """
Kind regards,
Ana
"""

[[snippets]]
keyword = "today"
name = "Today's date"
text = "{date} {time}"

[[snippets]]
keyword = "quote"
name = "Quote the clipboard"
text = "> {clipboard}"
```

## Placeholders

| Placeholder | Becomes |
|-------------|---------|
| `{date}` | `2026-03-07` |
| `{time}` | `09:05` |
| `{clipboard}` | what is on the clipboard |

Any other braces stay as they are. The [[Preview]] pane shows the text as it will be inserted.

## Rules and limits

- A keyword is one word and each keyword is used once (the first wins).
- An invalid snippet, or a file that is not valid TOML, shows a "Check your snippets file" result that opens the file.
- `Ctrl+Enter` sends `Ctrl+V` to the window that gets the focus back, so it does not work in programs that run as administrator; the text is then still on the clipboard.

A complete example is in [`examples/snippets.toml`](https://github.com/Darkvus/zas/blob/main/examples/snippets.toml).

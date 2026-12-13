🇪🇸 [[Español|Vista-previa]]

# Preview pane

When the selected result is a project, a file, a clipboard entry or a snippet, a pane beside the list shows what it is:

| Result | The pane shows |
|--------|----------------|
| Project | Path, branch, whether it has uncommitted changes, the last 5 commits and the top of its README |
| File | Size, date and the first 40 lines if it is text (binary files show no content) |
| Clipboard entry / snippet | Its full text (snippets as they will be inserted) |

`Ctrl+I` turns the pane off and on. The window is wider while the list has something to preview.

Git runs with fixed arguments and without a shell (through `wsl.exe` for WSL projects), and files are only read, never more than their first 16 KB. Turn the pane off for good:

```toml
preview = false
```

See [[Projects]], [[Files]], [[Clipboard-History]] and [[Snippets]].

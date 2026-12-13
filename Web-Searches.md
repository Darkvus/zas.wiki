🇪🇸 [[Español|Busquedas-web]]

# Web searches

`g rust traits` opens a Google search, `gh zas` a GitHub one, `yt lofi` YouTube; `so`, `maps` and `wiki` are there too. `Enter` opens the address in your browser and the alternative action copies it.

A keyword alone (`g`) still searches apps.

## Your own keywords

Add or change keywords in `settings.toml` (restart Zas to apply them):

```toml
[[quick_links]]
keyword = "d"
name = "docs.rs"
url = "https://docs.rs/{}"
```

`{}` is replaced by what you typed, encoded for a URL. Only `http` and `https` addresses with exactly one `{}` are accepted. See [[Themes-and-Settings]].

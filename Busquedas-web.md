🇬🇧 [[English|Web-Searches]]

# Búsquedas web

`g rust traits` abre una búsqueda en Google, `gh zas` una en GitHub, `yt lofi` en YouTube; también están `so`, `maps` y `wiki`. `Enter` abre la dirección en tu navegador y la acción alternativa la copia.

Una palabra clave sola (`g`) sigue buscando aplicaciones.

## Tus propias palabras clave

Añade o cambia palabras clave en `settings.toml` (reinicia Zas para aplicarlas):

```toml
[[quick_links]]
keyword = "d"
name = "docs.rs"
url = "https://docs.rs/{}"
```

`{}` se sustituye por lo que escribiste, codificado para URL. Solo se aceptan direcciones `http` y `https` con exactamente un `{}`. Mira [[Temas y ajustes|Temas-y-ajustes]].

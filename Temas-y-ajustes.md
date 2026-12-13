🇬🇧 [[English|Themes-and-Settings]]

# Temas y ajustes

Los ajustes viven en `%APPDATA%\Zas\settings.toml`. La ventana de ajustes (escribe `settings` o usa el icono de la bandeja) lo escribe por ti; las ediciones a mano se aplican en el siguiente arranque. Las claves desconocidas son un error.

## Ventana de ajustes

Cambia ambos atajos grabando las teclas que pulsas, además de idioma, tema, acento, fondo, "Iniciar con Windows" (desactivado por defecto), *Buscar actualizaciones* (desactivado por defecto) y un botón que abre la configuración de teclado de Windows.

## Referencia de settings.toml

| Clave | Por defecto | Significado |
|-------|-------------|-------------|
| `hotkey` | `"Win+Space"` | Abre y cierra el lanzador |
| `capture_hotkey` | `"PrintScreen"` | Inicia una [[captura|Captura-de-pantalla]]; vacío la desactiva |
| `language` | `"system"` | `"system"`, `"en"` o `"es"` |
| `theme` | `"system"` | `"system"`, `"light"` o `"dark"` |
| `accent` | ninguno | `#RRGGBB` opcional; uno ilegible se ignora y se avisa |
| `backdrop` | `"solid"` | `"solid"`, `"mica"` o `"acrylic"` |
| `preview` | `true` | Panel de [[vista previa|Vista-previa]] (`Ctrl+I` lo alterna) |
| `clipboard_history` | `true` | [[Historial del portapapeles|Historial-del-portapapeles]], solo en memoria |
| `check_updates` | `false` | Comprobación diaria de actualizaciones, mira [[Privacidad]] |
| `project_roots` | `["~/proyectos", "~/projects"]` | Carpetas de WSL donde buscar proyectos git ([[Proyectos]]) |
| `windows_project_roots` | `%USERPROFILE%\proyectos`, `\projects`, `\source\repos` | Carpetas de Windows donde buscar proyectos git |
| `editor` | `"auto"` | Qué edita los comandos: el id de un editor, o `auto` |
| `[[quick_links]]` | `g`, `gh`, `yt`, `so`, `maps`, `wiki` | Búsquedas web con `keyword`, `name`, `url` ([[Búsquedas web|Busquedas-web]]) |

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

El inicio automático lo guarda Windows, no este archivo; usa la ventana de ajustes o la bandeja.

## Temas

- `theme` sigue el modo claro u oscuro de Windows salvo que elijas uno.
- `accent` colorea la selección y los botones; Zas elige el color de texto que mejor se lee sobre él.
- `backdrop`: `mica` y `acrylic` dejan ver el escritorio a través del lanzador (Windows 11 dibuja Mica; Acrylic necesita Windows 10 o posterior). Si Windows no puede dibujar el efecto, el panel queda sólido.
- Una breve animación de apertura se omite si Windows tiene activada la reducción de movimiento.

## Otros archivos

| Archivo | Contenido |
|---------|-----------|
| `usage.json` | Contadores del ranking ([[Aplicaciones y búsqueda|Aplicaciones-y-busqueda]]) |
| `snippets.toml` | [[Fragmentos]] |
| `commands\` | [[Comandos de script|Comandos-de-script]] |

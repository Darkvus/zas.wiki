🇬🇧 [[English|Snippets]]

# Fragmentos

Los textos que escribes a menudo viven en `%APPDATA%\Zas\snippets.toml`, junto a los ajustes. Escribe `snip` para listarlos, `snip sign` para acotar la lista, o solo la palabra clave de uno (`sig`).

| Tecla | Acción |
|-------|--------|
| `Enter` | Copia el texto y muestra "Copiado" |
| `Ctrl+Enter` | Lo copia y lo pega en la ventana que estabas usando |

Escribe `snippets` y abre *Archivo de fragmentos* para editarlo; Zas lo crea con un ejemplo comentado la primera vez. Se vuelve a leer cada vez que se abre el lanzador.

```toml
[[snippets]]
keyword = "sig"
name = "Firma de correo"
text = """
Un saludo,
Ana
"""

[[snippets]]
keyword = "today"
name = "Fecha de hoy"
text = "{date} {time}"

[[snippets]]
keyword = "quote"
name = "Citar el portapapeles"
text = "> {clipboard}"
```

## Marcadores

| Marcador | Se convierte en |
|----------|-----------------|
| `{date}` | `2026-03-07` |
| `{time}` | `09:05` |
| `{clipboard}` | lo que hay en el portapapeles |

Cualquier otra llave se deja tal cual. La [[vista previa|Vista-previa]] muestra el texto tal como se insertará.

## Reglas y límites

- Una palabra clave es una sola palabra y cada una se usa una vez (gana la primera).
- Un fragmento no válido, o un archivo que no es TOML válido, muestra un resultado "Revisa tu archivo de fragmentos" que abre el archivo.
- `Ctrl+Enter` envía `Ctrl+V` a la ventana que recupera el foco, así que no funciona en programas que se ejecutan como administrador; el texto sigue entonces en el portapapeles.

Hay un ejemplo completo en [`examples/snippets.toml`](https://github.com/Darkvus/zas/blob/main/examples/snippets.toml).

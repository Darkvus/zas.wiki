🇬🇧 [[English|Clipboard-History]]

# Historial del portapapeles

Escribe `clip` para ver lo que has copiado hace poco, `clip token` para filtrarlo. `Enter` vuelve a copiar el texto elegido; `clip clear` olvida todo.

- Solo en memoria: no se escribe nada en disco y desaparece al cerrar Zas.
- Guarda los últimos 50 textos (de no más de 20.000 caracteres).
- Omite lo que los gestores de contraseñas marcan como privado.
- La [[vista previa|Vista-previa]] muestra el texto completo de una entrada.

Desactívalo definitivamente en `settings.toml`:

```toml
clipboard_history = false
```

Mira [[Privacidad]].

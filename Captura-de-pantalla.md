🇬🇧 [[English|Screenshot]]

# Captura de pantalla

Pulsa `PrintScreen` (o *Hacer una captura* en el menú de la bandeja), arrastra sobre el área que quieras y anótala si te apetece. `Enter` la copia y `Ctrl+S` guarda un PNG en `Pictures\Zas`. `Esc` cancela. **No se sube nada.**

La pantalla bajo el cursor se captura antes de que se abra ninguna ventana de Zas, así que Zas nunca sale en la imagen. La copia y el archivo son los píxeles seleccionados a la resolución propia de la pantalla, sin escalar.

## Anotaciones

Lápiz, línea, flecha, rectángulo, resaltador, pixelar (oculta un token o un correo), pasos numerados y texto; tres grosores, seis colores y deshacer. Se recortan a la selección. La selección se puede mover y redimensionar con sus tiradores y muestra su tamaño en píxeles.

## Modos

- Haz clic en una ventana en vez de arrastrar para seleccionar justo esa ventana.
- `R` repite la última área.
- Escribe `timer` en el lanzador (o usa el menú de la bandeja) para capturar tras 5 segundos, lo que permite pillar menús y tooltips.
- Escribe `all screens` para copiar al portapapeles una imagen de todas las pantallas (sin anotaciones).

## Guardar

| Tecla | Acción |
|-------|--------|
| `Enter` / `Ctrl+C` | Copiar |
| `Ctrl+S` | Guardar un PNG en `Pictures\Zas` (nunca sobrescribe un archivo) |
| `Ctrl+Shift+S` | Guardar y mostrar el archivo en el Explorador |
| `Ctrl+P` | Copiar la ruta del archivo |
| `Ctrl+L` | Copiar la ruta como la ve WSL (`/mnt/c/Users/...`), lista para una terminal Linux o Claude Code |

## Atajo

```toml
capture_hotkey = "Ctrl+Shift+S"   # vacío desactiva la captura
```

Windows 11 da `PrintScreen` a la Herramienta de recortes por defecto. Desactívalo en *Configuración, Accesibilidad, Teclado*, o elige otro atajo. La ventana de ajustes tiene un botón que abre la configuración de teclado de Windows. Si el atajo no se puede registrar, la entrada de la bandeja sigue funcionando.

## Límites conocidos

- El editor trabaja sobre la pantalla que hay bajo el cursor.
- El vídeo protegido (DRM) sale negro en la imagen, como en toda herramienta de capturas que usa GDI.

🇬🇧 [[English|Installation]]

# Instalación

## Descargar el ejecutable

1. Descarga `zas-v0.5.0-windows-x64.exe` de la [última versión](https://github.com/Darkvus/zas/releases/latest).
2. Compáralo con `SHA256SUMS.txt` de la misma versión, por ejemplo con `Get-FileHash .\zas-v0.5.0-windows-x64.exe`.
3. Ejecútalo. No hay instalador: Zas vive en la bandeja del sistema.

El archivo aún no está firmado, así que SmartScreen puede pedirte confirmación.

## Scoop

```powershell
scoop install https://raw.githubusercontent.com/Darkvus/zas/main/packaging/scoop/zas.json
```

Scoop lo actualiza con sus propios comandos.

## winget

En el repositorio hay un manifiesto de winget (`packaging/winget`). Publicarlo en `microsoft/winget-pkgs` es un paso manual, así que comprueba si el paquete está disponible antes de fiarte de él; si no, usa el ejecutable o Scoop.

## Compilar desde el código

Necesitas [Bun](https://bun.sh) 1.4, Rust (la versión de `rust-toolchain.toml`), las herramientas de compilación de C++ de Visual Studio y el runtime WebView2.

En Windows:

```powershell
bun install
bun run build
cargo build --release -p zas --features custom-protocol
```

El programa queda en `target\release\zas.exe`.

Desde WSL, con el código en el lado Linux:

```sh
bun install
cargo test                          # núcleo
scripts/windows.sh                  # compilación release con la cadena de Windows
scripts/windows.sh test -p zas      # pruebas que necesitan Windows
```

Esa compilación se escribe en `%USERPROFILE%\zas-build\target\release\zas.exe`. Cierra Zas antes de recompilar: Windows bloquea un ejecutable en uso.

## Primer arranque

- Zas arranca en la bandeja. Pulsa `Win+Space` para abrir el lanzador.
- Escribe `settings` (o usa el icono de la bandeja) para abrir la ventana de ajustes: atajos, idioma, tema, "Iniciar con Windows" (desactivado por defecto) y *Buscar actualizaciones* (desactivado por defecto). Mira [[Temas y ajustes|Temas-y-ajustes]].
- Tus datos están en `%APPDATA%\Zas`: `settings.toml`, `usage.json`, `snippets.toml` y la carpeta `commands`.
- Zas sigue el idioma de visualización de Windows (inglés o español) salvo que elijas uno.
- Opcional: instala [Everything](https://www.voidtools.com/) y su cliente `es.exe` para [[Archivos]]; `code` en el `PATH` para la opción de VS Code de Windows en [[Proyectos]].

## Sobre Win+Space

Windows reserva `Win+Space` para cambiar el idioma de entrada, así que Zas lo toma con un gancho de teclado de bajo nivel. El gancho solo mira la barra espaciadora y los modificadores; no guarda ni envía nada. Algunas herramientas de seguridad desconfían de cualquier gancho de teclado.

- Mientras Zas esté en marcha, `Win+Space` ya no cambia el idioma de entrada.
- Sobre una ventana que se ejecuta como administrador, Windows se queda el atajo.
- Para usar otro, cambia `hotkey` en la ventana de ajustes o en `settings.toml`.

Si el atajo no se puede usar, Zas lo avisa y te deja elegir otro. Mira también [[Preguntas y problemas|Preguntas-y-problemas]].

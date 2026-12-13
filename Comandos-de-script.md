🇬🇧 [[English|Script-Commands]]

# Comandos de script

Un comando es una carpeta con un `command.toml` y un script, en cualquier lenguaje. Zas lee las carpetas de `%APPDATA%\Zas\commands` cada vez que se abre (menú de la bandeja: *Carpeta de comandos*). Copia una de las carpetas de [`examples/commands`](https://github.com/Darkvus/zas/tree/main/examples/commands) para empezar (ejemplos en Python, PowerShell, batch y bash de WSL).

```
%APPDATA%\Zas\commands\
  hello\
    command.toml
    main.py
```

Escribe la palabra clave, un espacio y la consulta: `hello unas palabras`. Escribir solo la palabra clave no hace nada, así que `pr` sigue encontrando *Impresoras* mientras que `pr ` se dirige a un comando cuya palabra clave sea `pr`.

## command.toml

```toml
name = "Hello"            # opcional, por defecto el nombre de la carpeta
keyword = "hello"         # una palabra, sin acentos ni mayúsculas
description = "Echoes"    # opcional, se muestra en los comandos de modo "run"
mode = "filter"           # "filter" (por defecto) o "run"
runtime = "windows"       # "windows" (por defecto), "wsl" o "wsl:<distribución>"
run = "main.py"           # el script, una ruta dentro de esta carpeta
command = ["python"]      # opcional: el programa que lee el script
```

Las claves desconocidas son un error. Una carpeta inutilizable aparece al escribir su nombre, con el motivo.

### Qué programa ejecuta el script

Salvo que `command` diga otra cosa, según la extensión:

| Extensión | `windows` | `wsl` |
|-----------|-----------|-------|
| `.py` | `python` | `python3` |
| `.ps1` | `powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File` | n/a |
| `.bat` `.cmd` `.exe` `.com` | se ejecuta directamente | n/a |
| `.sh` `.bash` | `bash` | `bash` |
| `.js` `.mjs` `.cjs` | `node` | `node` |
| `.ts` | `bun` | `bun` |
| `.vbs` | `cscript.exe //Nologo` | n/a |
| `.rb` `.pl` `.php` | `ruby` `perl` `php` | igual |
| ninguna | n/a | se ejecuta directamente (necesita línea shebang) |

Para cualquier otra cosa, pon el programa en `command`, por ejemplo `command = ["deno", "run", "-A"]`. Usa la ruta completa si no está en el `PATH`. En WSL los programas se inician sin shell, así que las herramientas que una shell de login pondría en el `PATH` (nvm, por ejemplo) necesitan su ruta completa.

## El proceso

- La consulta es **un único argumento**: `python main.py "unas palabras"`. Está vacía justo después de la palabra clave. Nada de lo que escribes lo interpreta nunca una shell.
- La carpeta de trabajo es la del comando.
- En modo `filter`, un script que tarda más de **2 segundos**, imprime más de **1 MB** o termina con código distinto de cero se convierte en un resultado de error que explica el motivo; `Enter` copia los detalles.
- Escribir de nuevo detiene el script en marcha y los programas que lanzó. Zas espera una pequeña pausa al teclear antes de iniciar uno.
- No inicies programas en segundo plano que mantengan abierta la salida estándar.

## Salida (modo `filter`)

Imprime JSON, en UTF-8, por la salida estándar:

```json
{
  "version": 1,
  "items": [
    {
      "title": "Open the latest pull request",
      "subtitle": "my-project",
      "action": { "type": "open_url", "value": "https://example.com" }
    }
  ]
}
```

El orden es tuyo; Zas muestra hasta 8 resultados.

| `action.type` | `value` | `Enter` hace |
|---------------|---------|--------------|
| `open_url` | una dirección `http` o `https` | la abre en el navegador por defecto |
| `open_path` | un archivo, una carpeta o una ruta `\\wsl.localhost\...` | la abre como lo haría el Explorador |
| `copy` | texto | lo copia al portapapeles |

Cualquier otro tipo, un campo que falte u otro esquema de URL es un resultado de error. PowerShell 5 escribe la consola en la página de códigos OEM: fija `[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)` como hace el ejemplo.

## Modo `run`

`mode = "run"` es para comandos que hacen algo en vez de responder. `note comprar leche` muestra un resultado, el comando; `Enter` inicia el script con `comprar leche`.

Zas sigue abierto y muestra la salida en directo: la salida estándar como texto normal, el error estándar en rojo y una línea que indica si está en marcha, terminó, falló (con su código de salida) o se detuvo.

- `Esc` detiene un comando en marcha y sus programas hijos; un segundo `Esc` cierra Zas.
- No hay límite de tiempo, pero se detiene si imprime más de 1 MB.
- Al escribir de nuevo, cuando ya terminó, se vuelve a los resultados.
- Iniciar otro comando detiene el que estaba en marcha.
- La salida se lee como UTF-8. En un archivo batch, empieza con `chcp 65001 >nul`.

Para ejecutar un comando sin mantener Zas abierto, por ejemplo un programa con su propia ventana:

```toml
mode = "run"
show_output = false
```

Zas lo inicia, se cierra y no mira lo que imprime.

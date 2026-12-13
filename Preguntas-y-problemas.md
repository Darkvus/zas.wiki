🇬🇧 [[English|FAQ-and-Troubleshooting]]

# Preguntas y problemas

**Win+Space no hace nada, o Windows sigue cambiando el idioma de entrada.**
Sobre una ventana que se ejecuta como administrador Windows se queda el atajo. Algún software de seguridad puede bloquear los ganchos de teclado. Elige otro `hotkey` en los ajustes. Mientras Zas está en marcha, `Win+Space` ya no cambia el idioma de entrada ([[Instalación|Instalacion]]).

**SmartScreen avisa sobre el ejecutable.**
El archivo aún no está firmado. Compáralo con `SHA256SUMS.txt` de la versión.

**`PrintScreen` abre la Herramienta de recortes.**
Windows 11 se lo da a la Herramienta de recortes. Desactívalo en *Configuración, Accesibilidad, Teclado*, o fija otro `capture_hotkey` ([[Captura de pantalla|Captura-de-pantalla]]).

**`file` solo muestra un enlace a una página de descarga.**
Instala [Everything](https://www.voidtools.com/) y su cliente de línea de comandos `es.exe` ([[Archivos]]).

**No aparece ningún proyecto.**
Zas busca a dos niveles bajo `project_roots` (WSL) y `windows_project_roots` (Windows). Cámbialos en `settings.toml` ([[Proyectos]]). Los proyectos de Windows necesitan `git` en el `PATH` para mostrar la rama.

**`code zas (Windows)` no hace nada.**
Necesita `code` en el `PATH` y rechaza nombres de carpeta con `& | ^ % " < > ! ( )`.

**Mi comando de script no aparece.**
Escribe el nombre de su carpeta para ver por qué no se puede usar. Comprueba que la palabra clave sea una sola palabra, escribe un espacio después y revisa `command.toml` por claves desconocidas ([[Comandos de script|Comandos-de-script]]). Los scripts deben responder en 2 segundos en modo `filter`.

**No se encuentran programas lanzados por un comando de WSL (nvm, por ejemplo).**
Los programas de WSL se inician sin shell de login; usa rutas completas.

**`Ctrl+Enter` en un fragmento no pega.**
No funciona en programas que se ejecutan como administrador; el texto sigue en el portapapeles ([[Fragmentos]]).

**Mi color de acento se ignora.**
Debe ser `#RRGGBB`. Zas avisa de uno que no puede leer.

**Un cambio en `settings.toml` no tiene efecto.**
Las ediciones a mano se aplican en el siguiente arranque. Un archivo con claves desconocidas es un error.

**El historial del portapapeles está vacío tras reiniciar.**
Es a propósito: solo está en memoria ([[Historial del portapapeles|Historial-del-portapapeles]]).

**Las ventanas de otro escritorio virtual no salen en `win`.**
No está soportado ([[Ventanas]]).

**No puedo recompilar: el archivo está bloqueado.**
Cierra Zas primero; Windows bloquea un ejecutable en uso.

Informa de fallos o pide funciones en el [gestor de incidencias](https://github.com/Darkvus/zas/issues).

🇬🇧 [[English|Privacy]]

# Privacidad

- **Sin telemetría.**
- Zas no hace ninguna petición de red por sí mismo salvo que actives *Buscar actualizaciones* en los ajustes o en la bandeja. Está desactivado por defecto. Entonces, una vez al día, pregunta a la API pública de GitHub por la última versión (mediante `curl.exe`) y te avisa si hay una más nueva. No envía nada sobre ti y nunca descarga ni instala nada; GitHub ve tu dirección IP, como en cualquier descarga.
- Las capturas de pantalla nunca se suben.
- El historial del portapapeles se guarda solo en memoria y omite lo que los gestores de contraseñas marcan como privado ([[Historial del portapapeles|Historial-del-portapapeles]]).
- Los ajustes y datos de usuario se quedan en `%APPDATA%\Zas` (la vista web guarda su caché en `%LOCALAPPDATA%`). Los contadores de uso para el ranking se quedan en tu PC.
- El gancho de teclado de `Win+Space` solo mira la barra espaciadora y los modificadores; no guarda ni envía nada ([[Instalación|Instalacion]]).
- La interfaz solo carga recursos incluidos en el programa, con una política de seguridad de contenido estricta.
- Los [[comandos de script|Comandos-de-script]] son tus propios scripts: lo que hagan en la red depende de ellos.

Zas no puede instalar actualizaciones. El paquete de Scoop se actualiza con los comandos de Scoop.

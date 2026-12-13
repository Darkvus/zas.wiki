🇬🇧 [[English|Preview]]

# Panel de vista previa

Cuando el resultado seleccionado es un proyecto, un archivo, una entrada del portapapeles o un fragmento, un panel junto a la lista muestra de qué se trata:

| Resultado | El panel muestra |
|-----------|------------------|
| Proyecto | Ruta, rama, si tiene cambios sin confirmar, los últimos 5 commits y el principio de su README |
| Archivo | Tamaño, fecha y las primeras 40 líneas si es texto (los binarios no muestran contenido) |
| Entrada del portapapeles / fragmento | Su texto completo (los fragmentos, tal como se insertarán) |

`Ctrl+I` activa y desactiva el panel. La ventana es más ancha mientras la lista tenga algo que previsualizar.

Git se ejecuta con argumentos fijos y sin shell (mediante `wsl.exe` para los proyectos de WSL), y los archivos solo se leen, nunca más de sus primeros 16 KB. Para desactivarlo definitivamente:

```toml
preview = false
```

Mira [[Proyectos]], [[Archivos]], [[Historial del portapapeles|Historial-del-portapapeles]] y [[Fragmentos]].

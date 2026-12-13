🇬🇧 [[English|Projects]]

# Proyectos

Escribe parte del nombre de un proyecto: Zas lista los repositorios git de tus distribuciones WSL con su rama y un `●` cuando hay cambios sin confirmar. También se listan los repositorios git de carpetas de Windows.

## Acciones

| Tecla | Abre |
|-------|------|
| `Enter` | VS Code, conectado a la distribución (Remote WSL) |
| `Ctrl+Enter` | Una pestaña de Windows Terminal en la carpeta |
| `Shift+Enter` | Claude Code en una pestaña de Windows Terminal |
| `Alt+Enter` | VS Code para Windows, en una ventana nueva, sobre la carpeta mediante `\\wsl.localhost` |

`Ctrl+K` también las lista ([[Menú de acciones|Menu-de-acciones]]) y la [[vista previa|Vista-previa]] muestra la ruta, la rama, los cambios, los últimos 5 commits y el principio del README.

## code <proyecto>

Escribe `code zas` (o `vscode zas`) para obtener dos resultados por proyecto, `zas (WSL)` y `zas (Windows)`, y elegir qué VS Code se abre.

El de Windows necesita `code` en el `PATH` (lo hace el instalador de VS Code) y rechaza nombres de carpeta con caracteres que `cmd` interpreta como sintaxis (`& | ^ % " < > ! ( )`).

## Dónde se buscan los proyectos

A dos niveles de profundidad. Cambia las carpetas en `settings.toml`:

| Ajuste | Por defecto | Notas |
|--------|-------------|-------|
| `project_roots` | `~/proyectos`, `~/projects` | Dentro de cada distribución WSL; `~` es la carpeta personal allí |
| `windows_project_roots` | `%USERPROFILE%\proyectos`, `%USERPROFILE%\projects`, `%USERPROFILE%\source\repos` | `%NAME%` es una variable de entorno |

```toml
project_roots = ["~/code", "~/work"]
windows_project_roots = ["%USERPROFILE%\\code"]
```

Los proyectos de Windows se abren con VS Code para Windows, Windows Terminal y Claude Code, y necesitan `git` en el `PATH` para mostrar la rama. Los datos de WSL se sirven desde caché mientras se refrescan en segundo plano, así que escribir nunca se bloquea.

🇪🇸 [[Español|Proyectos]]

# Projects

Type part of a project's name: Zas lists the git repositories of your WSL distributions with their branch and a `●` when there are uncommitted changes. Git repositories in Windows folders are listed too.

## Actions

| Key | Opens |
|-----|-------|
| `Enter` | VS Code, attached to the distribution (Remote WSL) |
| `Ctrl+Enter` | A Windows Terminal tab in the folder |
| `Shift+Enter` | Claude Code in a Windows Terminal tab |
| `Alt+Enter` | VS Code for Windows, in a new window, on the folder through `\\wsl.localhost` |

`Ctrl+K` lists them too ([[Actions-Menu]]), and the [[Preview]] pane shows path, branch, changes, last 5 commits and the top of the README.

## code <project>

Type `code zas` (or `vscode zas`) to get two results per project, `zas (WSL)` and `zas (Windows)`, and choose which VS Code opens.

The Windows one needs `code` on the `PATH` (the VS Code installer does that) and refuses folder names with characters that `cmd` reads as syntax (`& | ^ % " < > ! ( )`).

## Where projects are searched

Two levels deep. Change the folders in `settings.toml`:

| Setting | Default | Notes |
|---------|---------|-------|
| `project_roots` | `~/proyectos`, `~/projects` | Inside each WSL distribution; `~` is the home folder there |
| `windows_project_roots` | `%USERPROFILE%\proyectos`, `%USERPROFILE%\projects`, `%USERPROFILE%\source\repos` | `%NAME%` is an environment variable |

```toml
project_roots = ["~/code", "~/work"]
windows_project_roots = ["%USERPROFILE%\\code"]
```

Windows projects open with VS Code for Windows, Windows Terminal and Claude Code, and need `git` on the `PATH` for their branch. WSL data is served from cache while it refreshes in the background, so typing is never blocked.

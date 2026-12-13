🇪🇸 [[Español|Comandos-de-script]]

# Script commands

A command is a folder with a `command.toml` and a script, in any language. Zas reads the folders in `%APPDATA%\Zas\commands` every time it opens (tray menu: *Commands folder*). Copy one of the folders in [`examples/commands`](https://github.com/Darkvus/zas/tree/main/examples/commands) to start (Python, PowerShell, batch and WSL bash examples).

```
%APPDATA%\Zas\commands\
  hello\
    command.toml
    main.py
```

Type the keyword, a space, then the query: `hello some words`. Typing only the keyword does nothing, so `pr` still finds *Printers* while `pr ` addresses a command whose keyword is `pr`.

## command.toml

```toml
name = "Hello"            # optional, defaults to the folder name
keyword = "hello"         # one word, no accents or case
description = "Echoes"    # optional, shown by commands in "run" mode
mode = "filter"           # "filter" (default) or "run"
runtime = "windows"       # "windows" (default), "wsl" or "wsl:<distribution>"
run = "main.py"           # the script, a path inside this folder
command = ["python"]      # optional: the program that reads the script
```

Unknown keys are an error. A folder that cannot be used shows up when you type its name, with the reason.

### Which program runs the script

Unless `command` says otherwise, by extension:

| Extension | `windows` | `wsl` |
|-----------|-----------|-------|
| `.py` | `python` | `python3` |
| `.ps1` | `powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File` | n/a |
| `.bat` `.cmd` `.exe` `.com` | run directly | n/a |
| `.sh` `.bash` | `bash` | `bash` |
| `.js` `.mjs` `.cjs` | `node` | `node` |
| `.ts` | `bun` | `bun` |
| `.vbs` | `cscript.exe //Nologo` | n/a |
| `.rb` `.pl` `.php` | `ruby` `perl` `php` | same |
| none | n/a | run directly (needs a shebang line) |

Anything else: list the program in `command`, for example `command = ["deno", "run", "-A"]`. Use a full path if it is not on `PATH`. In WSL, programs start without a shell, so tools a login shell would put on `PATH` (nvm, for example) need their full path.

## The process

- The query is **one argument**: `python main.py "some words"`. It is empty right after the keyword. Nothing you type is ever parsed by a shell.
- The working folder is the command folder.
- In `filter` mode a script that takes more than **2 seconds**, prints more than **1 MB** or exits non-zero becomes an error result that says why; `Enter` on it copies the details.
- Typing again stops the running script and the programs it started. Zas waits for a short pause in typing before starting one.
- Do not start background programs that keep standard output open.

## Output (mode `filter`)

Print JSON, in UTF-8, to standard output:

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

The order is yours; Zas shows up to 8 results.

| `action.type` | `value` | `Enter` does |
|---------------|---------|--------------|
| `open_url` | an `http` or `https` address | opens it in the default browser |
| `open_path` | a file, a folder or a `\\wsl.localhost\...` path | opens it as Explorer would |
| `copy` | text | copies it to the clipboard |

Any other type, a missing field or another URL scheme is an error result. PowerShell 5 writes the console in the OEM code page: set `[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)` as the example does.

## Mode `run`

`mode = "run"` is for commands that do something rather than answer. `note buy milk` shows one result, the command; `Enter` starts the script with `buy milk`.

Zas stays open and shows the output live: standard output as normal text, standard error in red, and a line saying whether it is running, finished, failed (with its exit code) or stopped.

- `Esc` stops a running command and its child programs; a second `Esc` closes Zas.
- There is no time limit, but it is stopped if it prints more than 1 MB.
- Typing again, once it has ended, goes back to the results.
- Starting another command stops the one running.
- Output is read as UTF-8. In a batch file, start with `chcp 65001 >nul`.

To run a command without keeping Zas open, for a program with its own window:

```toml
mode = "run"
show_output = false
```

Zas then starts it, closes, and does not look at what it prints.

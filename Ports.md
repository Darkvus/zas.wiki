🇪🇸 [[Español|Puertos]]

# Ports

Type `port 8000` to see what listens on that port, in Windows or in WSL.

| Result | `Enter` does |
|--------|--------------|
| The listener | Opens `http://localhost:8000` in your browser |
| Stop process | Stops the process (asks for a second `Enter` to confirm) |

The stop result is never offered when the owner is unknown. That happens with ports whose process cannot be identified without elevation (for example Docker proxies): they are listed with "stop" disabled.

See also [[Projects]] and [[System-Commands]].

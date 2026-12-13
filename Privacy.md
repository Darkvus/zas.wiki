🇪🇸 [[Español|Privacidad]]

# Privacy

- **No telemetry.**
- Zas makes no network request of its own unless you turn on *Check for updates* in the settings or the tray. It is off by default. Then, once a day, it asks the public GitHub API for the latest release (through `curl.exe`) and tells you if there is a newer one. It sends nothing about you and never downloads or installs anything; GitHub sees your IP address, as with any download.
- Screenshots are never uploaded.
- Clipboard history is kept in memory only and skips what password managers mark as private ([[Clipboard-History]]).
- Settings and user data stay in `%APPDATA%\Zas` (the web view keeps its cache in `%LOCALAPPDATA%`). Usage counts for ranking stay on your PC.
- The `Win+Space` keyboard hook only looks at the space bar and the modifier keys; it stores and sends nothing ([[Installation]]).
- The interface loads only bundled assets, with a strict content security policy.
- [[Script-Commands]] are your own scripts: what they do on the network is up to them.

Zas cannot install updates. The Scoop package updates with Scoop's own commands.

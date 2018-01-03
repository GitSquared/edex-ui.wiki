`userData` is the path provided by [Electron's API](https://electronjs.org/docs/api/app#appgetpathname) `app.getPath("userData")` command.

This path is : 

- `%APPDATA%\eDEX-UI` on Windows
- `$XDG_CONFIG_HOME/eDEX-UI` or `~/.config/eDEX-UI` on Linux
- `~/Library/Application Support/eDEX-UI` on macOS
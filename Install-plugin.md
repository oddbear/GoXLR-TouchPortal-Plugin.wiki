### Setup:

Download latest .NET 5.0 Runtime from https://dotnet.microsoft.com/download/dotnet/5.0/runtime

Download the latest tpp file from [releases](https://github.com/oddbear/GoXLR-TouchPortal-Plugin/releases)

Install tpp file from TouchPortal or unzip .tpp file to (Windows): `%appdata%\TouchPortal\plugins\GoXLR.Plugin`

This folder should then contain the `GoXLR.Plugin.exe` and `entry.tp`

### Configuration

1. Start TouchPortal and [accept/trust the plugin, and the firewall prompt](https://github.com/oddbear/GoXLR-TouchPortal-Plugin/wiki/Setting-up-Firewall).
2. Start GoXLR App, and check that the Connect/Reconnect is configured (under 'SYSTEM' > 'Global Settings').
   1. TouchPortal on same computer, uncheck 'Streamdeck on non-GOXLR PC'.
   2. TouchPortal on another computer, check, and provide the IP.
3. If you changed anything, restart the GoXLR App (this is important, as it only connects to the plugin on startup).
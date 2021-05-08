If you get an issue with this plugin, please check the log window, and attach this logs if you create an issue.<br />
The logs from the plugin can be found in TouchPortal as on this image:

[[images/tp-log-window.png]]

### Log Level
There are a couple of log levels defined by .Net: Debug, Information, Warning, Error

If the logs from this plugin is noisy, then you can change from information to warning or error.<br />
If you don't think you get enough logging, you can change to information or debug.

Logs configuration can be found at: `%appdata%\TouchPortal\plugins\GoXLR.Plugin\appsettings.json`
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning"
    }
  }, ...
}
```

LogLevel:Default is used by the plugin.<br />
LogLevel:Microsoft is used by .Net
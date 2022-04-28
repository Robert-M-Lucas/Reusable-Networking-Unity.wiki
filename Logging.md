# Logging
Both the Client and Server extensively use the custom logging system. This is mostly contained in `Package/Logger.cs`

Set `NetworkSettings.LOG_PATH` to null for no log file to be produces. Otherwise, the log file will be created in the directory specified by `LOG_PATH`. By default this is set to Unity's `Application.persistentDataPath` which is set in the `NetworkSettings.MainThreadStart()` as this requires the main thread to get.

It should be easy to copy other logging methods and change them to expand on logging types

### Current logging types
```C#
ServerLogger.ServerLog(msg) // Default server log
ServerLogger.ServerLog(msg) // Default server log
ServerLogger.ServerLog(msg) // Default server log
```
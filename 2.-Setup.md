# Setup
## Required
`NetworkSettings.MainThreadStart();` is required to initialize the library (must be run from the main thread) and `NetworkController.Shutdown();` is required to shut it down correctly.

It is highly recommended that you put `NetworkSettings.MainThreadStart();` in an `Awake()` function of a `GameObject` that is loaded in the first scene and that you put `NetworkController.Shutdown();` in an `OnApplicationQuit()` function of a `GameObject` that is always active in any scene (This can be done by putting `DontDestroyOnLoad(this);` in the `Awake()` function so that the `GameObject` persists between scenes.

## Other
You may wish to change some of the settings the library uses. These can be found in `Package/NetworkSettings.cs`. Some things such as getting the applications version from unity require a call from the main thread which is why they're initialized in `MainThreadStart()`
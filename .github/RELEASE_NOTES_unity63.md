UnityExplorer 4.13.6 with the Unity 6.3 scene-handle fix applied.

## What is fixed

Unity 6.3 (Unity 6000.3.x) changed a scene's raw handle from a plain `int` to a
`UnityEngine.SceneManagement.SceneHandle` struct — which wraps a `UnityEngine.EntityId`,
which wraps an `int`. Binaries compiled against the old shape hit, at runtime:

- `ArgumentException` in `SceneHandler.Init()` — `Scene.GetNameInternal` now takes a `SceneHandle`,
  not an `int`
- `MissingFieldException: UnityEngine.SceneManagement.Scene.m_Handle`
- `MissingMethodException: Int32 UnityEngine.SceneManagement.Scene.get_handle()`

The first of those escaped `ExplorerCore.LateInit()`, so `UIManager.InitUI()` never ran and the
UI never appeared at all — pressing F7 did nothing, with only warnings in the loader log.

This build adds `UniverseLib.SceneHandleCompat`, which resolves the handle shape once by
reflection (following `op_Implicit` conversions, or walking the wrapper chain down to the `int`)
and converts in both directions. Every scene-handle read and write in UnityExplorer and in
UniverseLib's `Il2CppProvider` goes through it, and the `DontDestroyOnLoad` probe in
`SceneHandler.Init()` can no longer throw out of `LateInit()`. The same binary still works on
older Unity versions.

## Verified

`UnityExplorer.MelonLoader.IL2CPP.CoreCLR` on Unity 6000.3.21f1 / IL2CPP / MelonLoader v0.7.3:
UI opens on F7, Object Explorer lists the scene tree, the Inspector and the C# console work.

The other flavours are built from the same source but were not runtime-tested.

## Known remaining issue

`Could not load UniverseLib UI modern Bundle!` is still logged on Unity 6.3 — the prebuilt
UniverseLib UI AssetBundle does not load, so UnityExplorer falls back to built-in fonts. The UI
is fully usable; only the bundled font/shader assets are missing. Not addressed here.

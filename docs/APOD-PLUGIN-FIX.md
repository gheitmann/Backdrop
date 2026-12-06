# APOD plugin: NASA feed fix

> **Moved:** the maintained plugin now lives in
> <https://github.com/gheitmann/APODPlugin>. DefaultWideHD is its primary skin.
> This document records the original Backdrop investigation and remains
> historical background.

NASA replaced the old `apod.nasa.gov/apod/` page with a dynamic
`science.nasa.gov/apod/` page. The plugin's regex parser still looks for
`<b> Explanation: </b>`, `<b>...</b><br>` and `<IMG SRC="...">`, so the APOD
window stays empty even after changing the URL.

## Fix

The open-source APOD plugin
(<https://github.com/Mediaportal-Plugin-Team/APODPlugin>, GPLv3) was rebuilt as
AnyCPU and its downloader now reads the official NASA feed:

```
https://science.nasa.gov/feed/apod-basic/
```

Each feed item contains:

- `title`
- `apod:hdurl` (the full-size image)
- `apod:explanation` (HTML)

`APODDownloader` parses the feed with `XDocument`, strips HTML tags, decodes
entities and downloads `apod:hdurl`. The RSS items are already ordered
newest-first, so the left/right navigation keeps working: index 0 is today,
index 1 yesterday, and so on. No date arithmetic or page scraping is needed.

The plugin assembly version is 1.0.7.0. `AssemblyInfo.cs` keeps
`CompatibleVersion("1.4.0.0")`, so it still loads on MediaPortal 1.39.

## Verification

- A console harness using the patched `APODDownloader` fetched the current
  entry: title `MESSENGER's First Day`, the explanation text and a 1619x992
  image.
- The AnyCPU `APODPlugin.dll` was copied into the isolated x64 client. The
  plugin log entry is `file version: 1.0.7.0` with no load error.
- The window was not opened interactively; the visual APOD layout still needs a
  check.

## Distribution

`APODPlugin-1.0.7.0-AnyCPU.zip` contains the AnyCPU DLL, the patched sources,
the GPLv3 licence, the original skins and a Backdrop `APODPlugin.xml`.
The skin package does not include the plugin binary.

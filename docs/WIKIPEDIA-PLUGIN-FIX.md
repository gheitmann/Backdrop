# Wikipedia plugin image fix

The Backdrop skin cannot fix the missing Wikipedia article images: the download
logic lives in MediaPortal's `GUIWikipedia` window plugin. This note records the
cause, the patch and how the patched assembly was built.

## Root cause

`WikipediaImage.GetImageUrl()` downloads the file description page and extracts the
first `href` after `class="fullImageLink"`. Modern Wikipedia returns a
protocol-relative URL:

```
//upload.wikimedia.org/wikipedia/en/a/a9/Example.jpg?utm_source=...
```

`WebClient.DownloadFile` cannot resolve a URL without a scheme and throws before any
bytes are written, so the image control always reported "Can't display image". The
page also contains HTML-escaped query separators (`&amp;`), and the plugin used an
IE6-era user agent.

## Patch

`WikipediaImage.cs` only:

- normalises the extracted URL (`&amp;` → `&`, `//` → `https://`, `/` → wiki host),
- uses a current browser user agent for the page and the download,
- downloads to a temporary file and moves it into place, so an interrupted download
  cannot leave a truncated image that later looks "already downloaded",
- re-downloads when the cached file has zero bytes.

## Build

The plugin is compiled from the MediaPortal sources
(`mediaportal/WindowPlugins/GUIWikipedia`) against the installed MediaPortal 1.39
assemblies, AnyCPU:

```
csc /target:library /platform:anycpu /optimize+ /out:GUIWikipedia.dll \
  GUIWikipedia.cs WikipediaArticle.cs WikipediaImage.cs \
  Properties/AssemblyInfo.cs Properties/Resources.Designer.cs SolutionInfo.cs \
  /r:System.dll /r:System.Core.dll /r:System.Data.dll /r:System.Drawing.dll \
  /r:System.Windows.Forms.dll /r:Core.dll /r:Utils.dll /r:Common.Utils.dll \
  /r:plugins/windows/Dialogs.dll
```

## Verification

Against the live `File:Example.jpg` page:

```
raw   : //upload.wikimedia.org/wikipedia/en/a/a9/Example.jpg?utm_source=...
fixed : https://upload.wikimedia.org/...
download ok, bytes=25303
raw download failed: ValueError
```

The patched assembly was installed in the isolated client and in the real client.
The plugin loads and article searches still succeed; the image list itself is opened
from the skin's Images button and needs a manual click in the running client.

## Distribution

The skin package intentionally contains no third-party plugin binaries. The patched
`GUIWikipedia.dll` is distributed separately with the patched source and this note.

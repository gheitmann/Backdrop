# Wikipedia plugin image fix

The Backdrop skin cannot fix the missing Wikipedia article images: the download
logic lives in MediaPortal's `GUIWikipedia` window plugin. This note records the
cause, the patch and how the patched assembly was built.

## Root causes

`WikipediaImage.GetImageUrl()` downloaded the file description page and extracted the
first `href` after `class="fullImageLink"`. Two independent problems broke that:

1. Modern Wikipedia returns a protocol-relative URL
   (`//upload.wikimedia.org/...`). `WebClient.DownloadFile` cannot resolve a URL
   without a scheme and throws before writing any bytes.
2. The request used a spoofed Internet Explorer 6 user agent. Wikimedia rejects such
   automated page requests with **HTTP 429** ("We suspect this request is automated").
   The article export still worked, which is why text appeared but images did not.

## Patch

`WikipediaImage.cs` and the user agent in `WikipediaArticle.cs`:

- image URLs are resolved through the MediaWiki API instead of HTML scraping:

  ```
  https://<wiki-host>/w/api.php?action=query&titles=File:<name>
      &prop=imageinfo&iiprop=url&format=json&formatversion=2
  ```

  The direct `imageinfo[0].url` is taken from the JSON response.
- the HTML `fullImageLink` parser remains as a fallback for older or third-party
  wikis, including normalisation of `//` and `/` URLs and `&amp;` entities.
- all requests use a descriptive user agent with contact information:

  ```
  Backdrop-MediaPortal/1.39 (MediaPortal skin; +https://github.com/gheitmann/Backdrop)
  ```

- downloads go to a temporary file and are moved into place, so an interrupted
  download cannot leave a truncated image that later looks "already downloaded";
  zero-byte cached files are downloaded again.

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

The patched assembly was tested against the live API and with a small probe that
instantiates `WikipediaImage` in the isolated client:

```
Wikipedia: Trying to get image metadata: https://en.wikipedia.org/w/api.php?...
Wikipedia: Success! Downloaded image metadata.
Wikipedia: URL of full-size image extracted from the API.
Wikipedia: Trying to get following URL: https://upload.wikimedia.org/.../Dario_Amodei_...jpg
Wikipedia: Success! Image downloaded.
bytes=1545886
```

Article search still succeeds, and the image is displayed in the client.

## Distribution

The skin package intentionally contains no third-party plugin binaries. The patched
`GUIWikipedia.dll` is distributed separately with the patched sources and this note.
Keep a backup of the original `plugins\windows\GUIWikipedia.dll` before replacing it.

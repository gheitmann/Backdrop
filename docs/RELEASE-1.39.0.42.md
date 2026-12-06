# Backdrop 1.39.0.42

## Changes compared with 1.39.0.41

- Same skin payload as 1.39.0.41 (2,575 files); only the version label changed.
- Adds the patched Wikipedia plugin as a separate release asset:
  `GUIWikipedia-patched-1.39.0.0.zip`. It resolves article image URLs through the
  MediaWiki API and uses a descriptive user agent, so Wikimedia no longer answers
  the old requests with HTTP 429. The skin package itself stays free of third-party
  plugin binaries.
- Documents the plugin patch in the
  [GUIWikipedia repository](https://github.com/gheitmann/GUIWikipedia/blob/main/docs/WIKIPEDIA-PLUGIN-FIX.md).

Download the single Backdrop-Setup-1.39.0.42.exe and close MediaPortal before installation.

Verified: 12 Python checks pass, the package reports 2,575 installable and indexed
files, and the setup VerifyOnly probes pass. The patched plugin was verified against
the live API (image downloaded, 1,545,886 bytes) and in the running client. Open
items remain the Extensions list background, the weather revision and the Wikipedia
plugin image list styling. No complete x86 runtime review is claimed. No MediaPortal
core or third-party plugin binaries are included in the skin package.

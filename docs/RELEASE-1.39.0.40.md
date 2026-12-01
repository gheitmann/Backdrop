# Backdrop 1.39.0.40

## Changes compared with 1.39.0.39

- Splash screen: larger, more readable startup status label.
- InfoService: added the missing `browsetheweb.xml`, so opening a feed item now
  renders the web page instead of an empty window. The package grows to 2,575 files.
- Latest Movies: adopted the corrected heading spacing and caption rotation.
- Wikipedia: adopted the tester layout - higher background transparency, a wider
  third menu button for the German "Verlinkte Artikel" label, removed button focus
  textures and adjusted arrow heights.
- Restored the original Backdrop definitions for the video info and artist info
  dialogs instead of the DefaultWideHD copies.
- Music pages no longer show the genre of the last selected video: they read the
  playing track's genre instead of the global `#genre` property.

Download the single Backdrop-Setup-1.39.0.40.exe and close MediaPortal before installation.

Verified: 12 Python checks pass, the package reports 2,575 installable and indexed
files, and the setup VerifyOnly probes pass. Known open items: the Wikipedia plugin
still does not display online article images (plugin-side), the Extensions list and
info layout still need a dedicated pass, and the weather pages keep the DefaultWideHD
background style. No complete x86 runtime review is claimed. No MediaPortal core or
third-party plugin binaries are included.

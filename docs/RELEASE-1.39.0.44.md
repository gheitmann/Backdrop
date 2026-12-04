# Backdrop 1.39.0.44

## Changes compared with 1.39.0.43

- Converted the video dialog toggle buttons to `checkbutton`. MediaPortal 1.39 has
  no `GUIToggleButton`, so the original Backdrop `togglebutton` controls in
  `DialogVideoInfo.xml` and `DialogVideoArtistInfo.xml` were silently ignored.
  Plot, Cast and Watched (dialog) plus Biography and Movies (artist dialog) now
  load again.
- Added the actor list control (id 24) to `DialogVideoInfo.xml` and the actor movie
  list (id 24) to `DialogVideoArtistInfo.xml`, so the cast list is populated and
  clicking an actor opens the artist page.
- Removed the unsupported `AltTextureFocus`/`AltTextureNoFocus` elements that
  belonged to the toggle buttons.

Download the single Backdrop-Setup-1.39.0.44.exe and close MediaPortal before installation.

Verified: 12 Python checks pass, the package keeps 2,585 files, and the setup
VerifyOnly probes pass. The dialog layout still needs a visual check in the running
client. Open items remain the Extensions list background and the Wikipedia image
list styling. No complete x86 runtime review is claimed. No MediaPortal core or
third-party plugin binaries are included in the skin package.

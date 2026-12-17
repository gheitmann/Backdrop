# Backdrop 1.39.0.50

## Changes compared with 1.39.0.49

- Adds `Media\BH extensions_gradient.png`, the 1920 x 1080 background
  gradient supplied by High_Five, used by the Extensions info page
  (`myextensions2info.xml`, window 804) and the Extensions settings page
  (`myextensions2settings.xml`, window 803).
- Removes the recorded unresolved texture `BH extensions_gradient.png` from
  `Source/Artwork/skin-reference-baseline.json` and the temporary allowlist in
  `tools/check_settings_fidelity.py`.
- Regenerates the serialized `UniqueFileList` with MpeCore for the 2,591
  package files.

## Known limitations

- The revised Extensions pages and the new background have not been visually
  checked in the running client.
- Skin-only change; no plugin binaries are included.

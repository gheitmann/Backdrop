# Backdrop 1.39.0.49

## Changes compared with 1.39.0.48

- Adopts High_Five's revised Extensions pages for MPEI:
  `myextensions2info.xml` (window 804) and `myextensions2settings.xml`
  (window 803), and their identical `mp139.` copies.
- The Extensions info page uses the new panel layout, the full-height action
  list (Install, Uninstall, Update, Disable, Enable, Settings, Change log,
  Screenshots) with Backdrop menu button styling, the icon, version, author,
  release date, status, hits, compatibility and rating rows, a five-star
  rating list and a scrollable description area.
- The Extensions settings page uses the same panel layout, the settings
  listcontrol 50, the Sections / Restore Defaults group and the description
  column.
- Texture references were pointed at the files shipped in Backdrop:
  `MP139\status_new.png`, `MP139\status_editorpick.png`,
  `MP139\overlay_left.png` and `black_transp_overlay2.png`.
- Repaired malformed values from the supplied files: `fffffffff` to
  `ffffffff`, `f90cccccc` to `90cccccc`, `imagesToDrwaw` to `imagesToDraw`,
  and removed stray coordinate text after two `posX` / `posY` elements.

## Known limitations

- `BH extensions_gradient.png` is referenced as the page background, but the
  artwork is not part of the skin yet. MediaPortal logs a missing texture and
  leaves that background empty until the image is supplied. The reference is
  recorded in `Source/Artwork/skin-reference-baseline.json`.
- The revised pages have not been visually checked in the running client.
- Skin-only change; no plugin binaries are included.

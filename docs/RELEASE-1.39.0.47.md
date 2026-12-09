# Backdrop 1.39.0.47

## Changes compared with 1.39.0.46

- New `DialogVideoInfo.xml` and `DialogVideoArtistInfo.xml` pages from
  High_Five, with a full-page movie layout, cast and actor-movie pages and
  action-menu buttons.
- `myvideoTitle.xml` now shows media logos, the studio image and the localized
  age-rating string.
- New artwork: `VideoArtist_overlay_big.png`,
  `VideoArtist_overlay_small.png`, `Videooverlay_listcontrol_big.png`,
  `Videooverlay_listcontrol_small.png`, `video_frame_rounder_corners.png` and
  `defaultActorBig.png`.
- `defaultActorBig.png` resolves to the existing MP139 default actor image.
- Deactivated the legacy ShowTimes skin pages. `ShowTimesGUI.xml`,
  `common.facade.showtimes.xml` and `hover_ShowTimes.png` moved to
  `legacy/ShowTimes/` and are no longer part of the skin package.
- Removed the ShowTimes entry from the BasicHome editor definitions and the
  MediaPortal 1.39 window-ID inventory.
- No plugin binaries are included. This is a skin-only change.

The MP1 ShowTimes plugin is discontinued: its Google Showtimes data source is
gone, the author is inactive and no complete source is available. The files are
kept for historical reference, not deleted.

## Known issues

- The actor-information progress bar still depends on the plugin reporting a
  percentage. The skin shows the dim base at 0 %; a value stuck at the left
  edge is a plugin-side issue, not a texture error.
- `BackdropMenuEditor` regenerates `common.basichome.latest.xml` from its own
  template when “Generate New BasicHome” is used. Regenerating therefore
  replaces a newer skin file with the editor's version. Do not regenerate the
  BasicHome after installing a skin update unless intended.

## Verified

- 2,588 payload files, 571 skin XML files and the AnyCPU editor flags pass
  `tools/validate.py`; `tools/check_skin_references.py` resolves all textures,
  fonts, imports and MP 1.39 window IDs.
- No plugin binaries are included in the skin package.

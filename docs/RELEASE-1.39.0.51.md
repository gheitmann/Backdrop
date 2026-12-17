# Backdrop 1.39.0.51

## Changes compared with 1.39.0.50

- Replaces the Home and My Plugins menus (`type menu`, id 50) in `myHome.xml`
  and `myHomePlugIns.xml` with a `facadeview` containing a `listcontrol`
  (id 50), as requested by High_Five. Both menus keep the previous look:
  position (1299, 560), 615 x 45 rows without spacing, the same
  `playlist_sub_focus2.png` / `playlist_sub_nofocus1.png` row textures,
  `font16` text at a 24 px inset, the same white/grey colours and the same
  fade animation. Eleven rows remain visible.
- Sets `unfocusedAlpha` to 255 because the skin's list control reference
  defaults to 160, which would dim the unselected rows compared with the
  previous menu.
- Keeps the native Home routing: MediaPortal fills and opens Home entries only
  for a menu or facade control, so the facade wrapper carries id 50 while the
  nested list control draws the entries; the default layout is List.
- Updates `tools/check_menu_layout.py` to check the facade/list structure and
  the 24 px text inset.

## Known limitations

- Mouse clicks and key scrolling of the new lists were not exercised in the
  client; both windows were checked for layout and colours in the isolated
  x64 runtime.
- Skin-only change; no plugin binaries are included.

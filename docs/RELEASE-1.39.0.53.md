# Backdrop 1.39.0.53

## Changes compared with 1.39.0.52

- Adds the MySports `Views` button (control 18) to `MySports.xml` and its
  `mp139.MySports.xml` copy. The control is taken from the MySports plugin's
  own Backdrop layout; it opens the plugin's view menu. The existing
  `LiveScores` button now links up to `Views`.
- No other layout, texture, font or import changed.

## Validation

- `tools/validate.py` passes with 3,023 payload files and 752 skin XML files;
  `tools/check_skin_references.py`, `tools/check_settings_fidelity.py`,
  `tools/check_day_night.py`, `tools/check_menu_layout.py` and
  `tools/check_guide_layout.py` pass.
- Standalone install of `Backdrop-MP139-1.39.0.53.mpe1` in the portable x64
  and x86 clients replaces only `Backdrop.version.xml`, `MySports.xml` and
  `mp139.MySports.xml` in the skin folder.
- P4 sweep x64: 53/56 plugin windows open, 0 skin errors (the same three
  pre-existing sweep failures MultiShortcut, MyMenu, Xtreme). P4 sweep x86:
  56/56 open, 0 skin errors.
- MySports window 87352 opens with 0 missing controls on both architectures.
  Four plugin layout conflicts remain from Backdrop's own older layouts
  (MPEIPlugin `myextensions2.xml` 9-11; MyFilms `MyFilms.xml` 22, 2002, 2003,
  2012; MyPrograms `myprograms.xml` 5; ShowTimes `ShowTimesGUI.xml` 23, 40-43).

## Known limitations

- The MySports package still ships its own `%Skin%\Backdrop` copies until the
  MySports plugin package cleanup release replaces it; this skin release is
  the prerequisite for that cleanup.
- Plugin MPE1 packages still contain their own `%Skin%\Backdrop` copies until
  they are cleaned and released separately.
- Skin-only change; no plugin binaries or MediaPortal core files are included.

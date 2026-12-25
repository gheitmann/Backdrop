# Backdrop 1.39.0.54

## Changes compared with 1.39.0.53

- Adapts `myprograms.xml` to the MyPrograms 1.39 layout contract
  (`Common.GUIPlugins.WindowPluginBase`): the `View-As` and `Switch View` buttons
  are `menubutton` controls (ids 2 and 5), `Refresh` moves from control 3 to
  control 4 and the window carries the invisible `compat stub sort` sortbutton
  (id 3). The button labels, positions, fonts and navigation order are
  unchanged; the navigation ids follow the two renumbered buttons.
- The facade is unchanged (the existing `common.facade.programs.xml` import).
- No other layout, texture, font or import changed.

## Validation

- `tools/validate.py` passes with 3,023 payload files and 752 skin XML files;
  `tools/check_skin_references.py`, `tools/check_settings_fidelity.py`,
  `tools/check_day_night.py`, `tools/check_menu_layout.py` and
  `tools/check_guide_layout.py` pass.
- `packaging/baseline-sha256.json` refreshed for `myprograms.xml` and
  `Backdrop.version.xml`.
- Standalone install of `Backdrop-MP139-1.39.0.54.mpe1` in the portable x64 and
  x86 clients replaces only `Backdrop.version.xml` and `myprograms.xml` in the
  skin folder.
- P4 sweep after the standalone install, x64 and x86: MyPrograms window 3 opens
  with 0 missing controls, 0 log errors and 0 skin errors (the four control type
  conversion errors and the page load exception of 1.39.0.53 are gone).
- MyPrograms no longer belongs to the open plugin layout conflicts; MPEIPlugin
  (`myextensions2.xml` 9-11), MyFilms (`MyFilms.xml` 22, 2002, 2003, 2012) and
  ShowTimes (`ShowTimesGUI.xml` 23, 40-43) remain.

## Known limitations

- Plugin MPE1 packages still contain their own `%Skin%\Backdrop` copies until
  they are cleaned and released separately.
- Skin-only change; no plugin binaries or MediaPortal core files are included.

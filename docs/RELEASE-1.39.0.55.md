# Backdrop 1.39.0.55

## Changes compared with 1.39.0.54

- `skin/Backdrop/myextensions2.xml` gains the invisible MPEIPlugin compatibility stub
  controls the plugin layout binds: 9 Check for Updates (button), 10 Show Only Stable and
  11 Show Only Compatible (checkbuttons). Labels, positions and the rest of the layout
  are unchanged.
- `Backdrop.version.xml` reads 1.39.0.55.

## Validation

- `tools/validate.py` refutes nothing and passes with 3,023 payload files and 752 skin XML
  files; `tools/check_skin_references.py`, `tools/check_settings_fidelity.py`,
  `tools/check_day_night.py`, `tools/check_menu_layout.py` and `tools/check_guide_layout.py`
  pass.
- `packaging/baseline-sha256.json` refreshed for `myextensions2.xml` and
  `Backdrop.version.xml`.
- Standalone install of `Backdrop-MP139-1.39.0.55.mpe1` into the portable x64 and x86
  clients replaces only those two files in the skin folder.
- P4 sweep after the standalone install, x64 and x86: MPEIPlugin window 801 opens with 0
  missing controls, 0 log errors and 0 skin errors.

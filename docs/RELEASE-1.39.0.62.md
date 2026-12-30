# Backdrop 1.39.0.62

## Changes compared with 1.39.0.61

- `skin/Backdrop/myextensions2settings.xml` and `skin/Backdrop/mp139.myextensions2settings.xml`
  no longer carry the always-visible 480x300 `black_transp_overlay2.png` image control
  (posX 39, posY 117) in the action group. The rectangle stayed on screen behind the
  Extensions settings navigation. Reported by High_Five, who supplied the corrected layout.
  The `MP139\overlay_left.png` reference and all other controls are unchanged.
- `Backdrop.version.xml` reads 1.39.0.62.

## Validation

- `tools/validate.py` passes with 3,024 payload files and 753 skin XML files; all skin
  checks (`check_skin_references.py`, `check_settings_fidelity.py`, `check_day_night.py`,
  `check_menu_layout.py`, `check_guide_layout.py`, `check_playback_layout.py`,
  `check_secondary_layout.py`, `check_beta1_feedback.py`, `check_beta2_feedback.py`,
  `check_beta3_feedback.py`, `audit_integrations.py`) pass.
- `packaging/baseline-sha256.json` refreshed for `myextensions2settings.xml`,
  `mp139.myextensions2settings.xml` and `Backdrop.version.xml`.
- Not re-opened in a running MediaPortal client for this change.

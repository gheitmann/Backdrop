# Backdrop 1.39.0.63

## Changes compared with 1.39.0.62

- `skin/Backdrop/myextensions2settings.xml` and `skin/Backdrop/mp139.myextensions2settings.xml`
  no longer carry the 1920x1080 image control (posX 39, posY 117) that referenced
  `MP139\overlay_left.png`. That file is the opaque album-case silhouette that
  `MyMusicPlayingNowAnimation.xml` draws with a mask; drawn unmasked it covered the
  Extensions settings page. Reported by High_Five, who saw the remaining black area after
  1.39.0.62. The 1.39.0.62 notes called the file a gradient; that wording was wrong.
- `Source/BackdropMenuEditor/BackdropMenuEditorConfig.cs`: the `writeLatest()` generator
  now emits the `Latest Label` rotate centre `1600,900` and the `slide` animation
  (`end="-70,0"`, `time="0"`) that the shipped `common.basichome.latest.xml` carries.
  Regenerating the file from the menu editor ("Generate new BasicHome") now matches the
  shipped layout instead of replacing those corrected values.
  `BackdropMenuEditor.dll` and `BackdropMenuEditor.exe` rebuilt from that source.
- `Source/Artwork/settings-originality-audit.json` no longer lists the removed
  `MP139\overlay_left.png` control; `tools/check_settings_fidelity.py` drops it from the
  visible-texture allowlist.
- `Backdrop.version.xml` reads 1.39.0.63.

## Validation

- The literal stream of `writeLatest()` was extracted from the C# source and compared
  line by line with `skin/Backdrop/common.basichome.latest.xml`: identical after the
  change except the three runtime DayNight texture rewrites (`DayNightBackgrounds.Apply`).
- The rebuilt DLL strings carry `effect="slide" end="-70,0"` and `center="1600,900"` and
  no longer `center="1600,970"`.
- `tools/validate.py` passes with 3,024 payload files and 753 skin XML files; all skin
  checks (`check_skin_references.py`, `check_settings_fidelity.py`, `check_day_night.py`,
  `check_menu_layout.py`, `check_guide_layout.py`, `check_playback_layout.py`,
  `check_secondary_layout.py`, `check_beta1_feedback.py`, `check_beta2_feedback.py`,
  `check_beta3_feedback.py`, `audit_integrations.py`) pass.
- `packaging/baseline-sha256.json` refreshed for the two settings layouts, both editor
  binaries and `Backdrop.version.xml`.
- Not re-opened in a running MediaPortal client for this change.

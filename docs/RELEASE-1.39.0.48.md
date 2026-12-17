# Backdrop 1.39.0.48

## Changes compared with 1.39.0.47

- ShowTimes is active again: a new ShowTimes plugin (window 7111992) exists, and
  `skin/Backdrop/ShowTimesGUI.xml` ships the Backdrop layout for its control set.
- The Refresh / Previous cinema / Next cinema buttons use Backdrop's menu button
  style (font14BC, `hiddenmenu_button_fo.png` / `hiddenmenu_button_no_fo.png`,
  42 px height, 360 px width).
- `Media/MP139/hover_ShowTimes.png` is back in the skin.
- BasicHome editor defines: `#VIDEO5` (ShowTimes) is active again and listed in
  `#list.VIDEO`; the menu button was already present in `BasicHome.xml`.
- `Source/Artwork/mp139-window-ids.json` maps `ShowTimesGUI.xml` to 7111992,
  and the package template lists `ShowTimesGUI.xml` plus the hover texture.

## Compatibility with the new ShowTimes plugin

| Item | New plugin | Backdrop |
| --- | --- | --- |
| Window | 7111992 | `ShowTimesGUI.xml` id 7111992 |
| List | 50 listcontrol | 50 listcontrol, 860x760, font11/font10 |
| Header / status / next update | 51, 53, 54 | 51, 53, 54 |
| Details | 52 textboxscrollup | 52 textboxscrollup |
| Poster / fanart / panel | 55, 56, 57 | 55, 56, 57 |
| Provider / API usage | 58, 59 | 58, 59 |
| Buttons | 2, 3, 4 | 2, 3, 4 (Backdrop menu style) |
| Legacy placeholders | 34, 24, 46 | present, hidden |
| Fonts | font10, font11, font12, font14 | all defined in `fonts.xml` |

`common.facade.showtimes.xml` was used by the discontinued plugin only; the new
plugin does not reference it, so it stays in `legacy/ShowTimes/` and is not part
of the package.

## Notes

- Skin-only change; no plugin binaries are included.

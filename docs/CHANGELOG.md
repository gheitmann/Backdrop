# Changelog since the 1.39.0.34 import

This list covers every change made after the pristine import of the upstream
1.39.0.34 tree (`68bccc7`), including the released versions 1.39.0.36 to 1.39.0.62
and the repository tooling added alongside them.

## 1.39.0.36

Static reference work and the first maintenance release.

- Added `tools/check_skin_references.py`: resolves textures, `mask` attributes,
  fonts, imports and the MediaPortal 1.39 window IDs against the shipped files;
  parses the XML with ElementTree so commented controls are ignored.
- Added `Source/Artwork/skin-reference-baseline.json` (90 intentional legacy
  references with reasons) and `Source/Artwork/mp139-window-ids.json` (198 pinned
  window IDs); the check runs in GitHub Actions.
- Fixed the `topbarhome.xml` window ID (3004 volume overlay -> 3005 topbar).
- Fixed the paging-arrow and scrollbar texture paths in `references.xml`.
- Repaired remaining static texture references: video facade progress templates,
  no-signal progress background, file-dialog and cover-art-grabber progress
  backgrounds, and the doubled extension in the SubCentral default poster path.
- Merged the 1.39.0.35 tester work that had been released from a feature branch:
  TV Home, TV overlay, DialogMenu, InfoService feeds and Latest Movies changes,
  including the rebuilt editor, Day/Night plugin and setup sources.
- Aligned README, maintenance notes, installer documentation and the in-skin
  version label with the package version.
- `tools/validate.py` writes the hash manifest with LF endings on Windows.

## 1.39.0.37

Runtime fix and installer polish.

- Fixed the menu editor idle refresh: timer ticks are coalesced and window/control
  updates run on the GUI thread through `GUIWindowManager.SendThreadCallback`.
  This removes the `LoadSkin: Running on wrong thread` errors and the follow-up
  `GUIMultiImage` exception from `BackdropMenuEditor`.
- Replaced the installer welcome text that still called the package an experimental
  test build and pointed to a German readme.
- Rebuilt the AnyCPU menu editor and the Day/Night plugin at 1.39.0.37 and stamped
  the setup executable with the release version.
- Verified in the isolated client and installed on the real client
  (2,443 of 2,444 payload entries byte-identical; the difference is the personal
  `BackdropMenuEditor.xml`).

## 1.39.0.38

Plugin page release.

- Rebuilt the InfoService feeds page with a content panel, larger typography and a
  full-height feed list.
- Re-laid out the Wikipedia page: 640x360 image, separate 1085-wide text column,
  DayNight background instead of a black page. Verified with a real search
  ("Berlin").
- Ported the WorldWeatherLite window set (11 XML files), `Media\WorldWeather` and
  20 support images from DefaultWideHD, mapped to Backdrop fonts, DayNight
  background and static separators instead of unsupported `#scroll.wrap` tokens.
  The package payload grew to 2,574 files.
- Hid the static Extensions placeholder labels.
- Documented the Extensions limit: the list itself is drawn by the plugin.

## 1.39.0.39

Installer correctness release with the same plugin page content.

- Regenerated the serialized `UniqueFileList` with MpeCore. The 1.39.0.38 package
  contained all 2,574 files but the index still listed 2,444, so the native
  installer skipped the 130 new weather files.
- Verified the package reports 2,574 installable and 2,574 indexed files.
- Installed on the real client: 2,573 of 2,574 payload entries byte-identical,
  zero missing; editor and skin report 1.39.0.39.
- Added the index-regeneration rule to `docs/MAINTENANCE.md`.

## Repository, validation and release tooling

- Initialized Git, imported the upstream tree and connected
  `https://github.com/gheitmann/Backdrop.git`.
- Added a self-contained runtime test client
  (`Documents/Codex/Testmedien/MediaPortal/runtime-test`) with its own
  `MediaPortalDirs.xml`, plus a portable x86 instance, so checks no longer touch
  the installed client.
- Recorded runtime evidence in `docs/VALIDATION.md`: scoped x64 start, verified
  real installation, x86 runtime and setup VerifyOnly, and the open limits.
- Documented the checks, the runtime client and the package rules in
  `docs/MAINTENANCE.md`.
- `tools/package.py` names packages by version (`Backdrop-MP139-<version>.mpe1`);
  the `AnyCPU` suffix was dropped from package and CI artifact names.
- Published releases 1.39.0.36 to 1.39.0.39 with the setup EXE and MPE1 plus
  SHA256 sidecars; tags `v1.39.0.36` to `v1.39.0.39` are pushed.
- Added release notes for 1.39.0.36, 1.39.0.37, 1.39.0.38 and 1.39.0.39.

## Known limitations

- The Extensions list is drawn by the plugin and stays empty until it indexes
  extensions; the skin only supplies the frame.
- WorldWeatherLite shows placeholder values until a location is configured.
- The external LatestMediaHandler plugin still loads skin resources off the GUI
  thread; those log entries are not caused by Backdrop.
- No complete x86 installation run is claimed.

## 1.39.0.40 to 1.39.0.62

Concise release index for the versions after 1.39.0.39. Each entry points to the
existing release notes or README section with the full details; no additional
behaviour is claimed here.

- **1.39.0.40** - Splash, InfoService `browsetheweb.xml`, Latest Movies, Wikipedia
  and music-genre fixes ([release notes](docs/RELEASE-1.39.0.40.md)).
- **1.39.0.41** - Tester Extensions detail layout and reference-baseline cleanup
  ([release notes](docs/RELEASE-1.39.0.41.md)).
- **1.39.0.42** - Same skin payload as 1.39.0.41 plus a separate patched Wikipedia
  plugin asset ([release notes](docs/RELEASE-1.39.0.42.md)).
- **1.39.0.43** - tester WorldWeather redesign, procedural starfield and clock
  property updates ([release notes](docs/RELEASE-1.39.0.43.md)).
- **1.39.0.44** - Video dialog `checkbutton` conversion, actor list controls and
  Wikipedia plugin revision 2 ([release notes](docs/RELEASE-1.39.0.44.md)).
- **1.39.0.45** - Single-column actor/movie lists, progress bar and
  `DialogSelect.xml` row height fixes ([release notes](docs/RELEASE-1.39.0.45.md)).
- **1.39.0.46** - Scrollable Wikipedia image descriptions and Wikipedia plugin
  revision 4 ([release notes](docs/RELEASE-1.39.0.46.md)).
- **1.39.0.47** - High_Five full-page video/actor layouts and deactivated legacy
  ShowTimes pages ([release notes](docs/RELEASE-1.39.0.47.md)).
- **1.39.0.48** - Re-enabled ShowTimes layout for the new 1.39 plugin
  ([release notes](docs/RELEASE-1.39.0.48.md)).
- **1.39.0.49** - High_Five Extensions info/settings pages and malformed-value
  repairs ([release notes](docs/RELEASE-1.39.0.49.md)).
- **1.39.0.50** - Added `BH extensions_gradient.png` and regenerated the MPE1
  file index ([release notes](docs/RELEASE-1.39.0.50.md)).
- **1.39.0.51** - Home and My Plugins menus converted to facade/listcontrol
  ([release notes](docs/RELEASE-1.39.0.51.md)).
- **1.39.0.52** - Absorbed 432 plugin-owned Backdrop layout/media files and
  compatibility stub controls ([release notes](docs/RELEASE-1.39.0.52.md)).
- **1.39.0.53** - Added the MySports `Views` button (control 18)
  ([release notes](docs/RELEASE-1.39.0.53.md)).
- **1.39.0.54** - Adapted `myprograms.xml` to the MyPrograms 1.39 contract
  ([release notes](docs/RELEASE-1.39.0.54.md)).
- **1.39.0.55** - Added MPEIPlugin compatibility stubs to `myextensions2.xml`
  ([release notes](docs/RELEASE-1.39.0.55.md)).
- **1.39.0.56** - Reworked ShowTimes layout; P4 sweep on x64 and x86
  ([README.md](README.md#showtimes-layout-139056)).
- **1.39.0.57** - Replaced MyFilms layout; P4 sweep on x64 and x86
  ([README.md](README.md#myfilms-layout-139057)).
- **1.39.0.58** - Replaced WorldPlaces layout; P4 sweep on x64 and x86
  ([README.md](README.md#worldplaces-layout-139058)).
- **1.39.0.59** - MyFilms detail/rating layout compatibility sweep
  ([README.md](README.md#myfilms-detail-layout-compatibility-139059)).
- **1.39.0.60** - Wider MailTip footer buttons to prevent clipped captions
  ([README.md](README.md#mailtip-footer-buttons-139060)).
- **1.39.0.61** - Added `SkinInfo.xml` (window 7982) and scoped x64/x86 retest
  ([README.md](README.md#mediaportal-139-review-baseline-fixes-139061)).
- **1.39.0.62** - Removed the always-visible black overlay rectangle from
  `myextensions2settings.xml` and `mp139.myextensions2settings.xml`
  ([release notes](docs/RELEASE-1.39.0.62.md)).
- **1.39.0.63** - Removed the remaining `MP139\overlay_left.png` image control from the
  Extensions settings layouts; the menu editor generates the shipped
  `common.basichome.latest.xml` rotate centre and slide animation
  ([release notes](docs/RELEASE-1.39.0.63.md)).

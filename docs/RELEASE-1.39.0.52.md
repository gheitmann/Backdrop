# Backdrop 1.39.0.52

## Changes compared with 1.39.0.51

- Adds the plugin skin layouts and media that the plugin packages previously
  installed under `%Skin%\Backdrop`: 432 files from 38 plugin MPE1 packages
  (Trakt, VeraControl, ClickfinderProgramGuide, MyFilms, MyHexxagon,
  MyVideoImporter, MovingPictures, DownloadCentral, MP-TVSeries, FritzBox,
  Yahtzee, Connect4, mvCentral, MySports, MyTorrents, FileExplorer,
  mp-transmission, WiFiManager, Translator, MailTip, MediaTip, WorldPlaces,
  APODPlugin, AxisCameras, BingImage, HTPCInfo, IMDbPlus, mpNZB, MyAlarm,
  MyEmulators, MyMPlayer, MyPrograms, PowerControl, ScreenControl, VoiceMemo,
  VolumeControl, WorldClock, WorldNews and others). Backdrop now owns these
  files; no XML or artwork was authored for this release.
- Adopts the plugins' invisible compatibility stub controls in the existing
  `movingpictures.xml`, `TVSeries.xml` and `videoOSD.xml` layouts; the skin
  layouts themselves are unchanged.
- Keeps all 42 existing Backdrop files whose contents differ from the plugin
  copies (the plugin copies are older or generated variants).
- Records the plugin layouts' pre-existing static reference gaps in the
  baseline instead of inventing assets: 135 unresolved texture names, 30
  legacy font names and one shared `common.overlay.xml` import that no plugin
  package delivers for Backdrop. `tools/check_skin_references.py` now accepts
  documented font and import baselines like the existing texture baseline.
- Excludes the five plugin-owned Trakt settings layouts from the Backdrop
  settings-originality inventory.
- Regenerates the serialized `UniqueFileList` with MpeCore (3,023 files) and
  refreshes the reviewed payload checksums.

## Validation

- Standalone install of `Backdrop-MP139-1.39.0.52.mpe1` in the portable x64
  and x86 clients: 56/56 plugin windows open with 0 skin errors.
- Five plugins still log missing control ids from Backdrop's own older layouts
  (MPEIPlugin `myextensions2.xml` 9-11; MyFilms `MyFilms.xml` 22, 2002, 2003,
  2012; MyPrograms `myprograms.xml` 5; MySports `MySports.xml` 18; ShowTimes
  `ShowTimesGUI.xml` 23, 40-43). Those plugin packages must keep their own
  layouts until the Backdrop layouts define the controls.
- Standalone install removed 11 baseline files that no skin package provides:
  nine MyTorrents media files (plugin-local `%Plugins%\windows\MyTorrents.Skin\Media`)
  and the cross-skin `SkinInfo.xml` / `WebBrowser.xml`.

## Known limitations

- The plugin layouts still reference legacy font names and plugin artwork not
  shipped for Backdrop; MediaPortal falls back for these until the plugin
  layouts or Backdrop assets are updated.
- Plugin MPE1 packages still contain their own `%Skin%\Backdrop` copies until
  they are cleaned and released separately.
- Skin-only change; no plugin binaries or MediaPortal core files are included.

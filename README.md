# Backdrop

## Original project

- Original repository: https://code.google.com/archive/p/backdrop/
- Original author(s): cul8er
- Licence: Original authors retain their rights; no new licence is claimed for upstream code, fonts or artwork (see NOTICE.md).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Experimental port of cul8er's **Backdrop 1.0.1** skin to **MediaPortal 1.39**.

Current release: **1.39.0.63**. See the [English release notes](docs/RELEASE-1.39.0.63.md) and
[validation evidence](docs/VALIDATION.md).

The owner reports no Defender detections in recent versions. The historical
ALPHA23 report is documented in [the bounded investigation](docs/DEFENDER-ALPHA23-COMPARISON.md);
this is not a certification of every antivirus product.

## Install

Download `Backdrop-MP139-1.39.0.63.mpe1` from [Releases](https://github.com/gheitmann/Backdrop/releases), close MediaPortal and open the file with the MediaPortal Extension Installer. Back up any existing Backdrop installation first.

The MPE1 installs the Backdrop skin files and the bundled AnyCPU menu editor; initialization and client-folder discovery run in the native installer. See [installer instructions](docs/INSTALLER-UI.md) for the optional single-file setup used by earlier releases.

Use architecture-compatible versions of Fanart Handler, Latest Media Handler, and any other external plugins. This repository does not bundle third-party plugin installers or modified MediaPortal core binaries.

## Included changes

- Rebuilt AnyCPU menu editor with optional plugin adapters.
- Updated settings pages with Backdrop textures, fonts, and vertical navigation.
- Original lower TV guide layout, upper-left description and upper-right preview/clock, with current native bindings.
- Modern radio guide controls styled with Backdrop assets.
- Consistent standard, analog VU, and LED VU music Now Playing pages.
- Corrected lower-menu mouse hit areas and submenu wake-up behavior.
- Enabled the topbar on regular pages and fixed vertical side-menu captions.
- Anchored dialog titles inside their frames and TV guide group captions at the lower left.
- Replaced visible `#scroll.wrap` placeholders with a static separator.
- Removed unused DWHD-specific Now Playing design and classic-home settings.
- Corrected the previous-track topbar icon, guide time-header artwork, and group-button textures.
- Restored artist/album information using current MediaPortal properties, including biography/discography and review/track-list toggles.
- Fixed off-screen playlist focus, game overlay collisions, and movie-grid title overlap.
- Added locale/theme/topbar auditing to validation and CI.
- Fixed paused-track Play/Resume and thumbnail/filmstrip focus-zoom edge clipping.
- Removed inherited guide row-count captions and General settings shortcut/drive-space panels.
- Added direct hit-tested topbar mouse gestures in the AnyCPU plugin.
- Shortened artist/album toggle captions to the current target view.
- Added an optional, separate installer presentation helper for readable buttons and reduced repainting.
- Added click and drag seeking to the native music Now Playing progress bar.
- Added High_Five's full-page video and actor information layouts, media logos
  and localized age-rating captions to the video screens.

See [validation and limitations](docs/VALIDATION.md) and [maintenance guidance](docs/MAINTENANCE.md). The existing checklist remains 36/37 passed (97.3%) and one blocked, carried forward from ALPHA9. The separate [V6 feedback review](docs/V6-FEEDBACK-REVIEW.md) records new settings/guide checks and user-confirmed TuneIn operation. New targeted topbar evidence and remaining input limits are documented. See the optional [installer UI helper](docs/INSTALLER-UI.md); the ordinary MPE1 does not change the installed Extension Installer. The original-TVGuide checklist remains 8/9 passed (88.9%), carried forward, with active Live TV preview blocked by missing test tuners. New caption checks pass 3/3; exact scope is recorded in validation. This is **not** an overall compatibility percentage.

## Repository layout

| Path | Contents |
| --- | --- |
| `skin/Backdrop/` | Complete installable skin, including images, sounds, and translations |
| `Source/` | Menu editor source, build script, and current reference binaries |
| `fonts/` | Fonts carried over from the original installer |
| `config/` | Default menu editor configuration |
| `packaging/` | Portable installer template and payload checksums |
| `tools/` | Validation and installer generation |

Personal `SkinSettings.xml`, caches, databases, local media fixtures, credentials, and machine-specific project settings are excluded. Plugin integration files named `LatestMediaHandler.SkinSettings.xml` and `TVSeries.SkinSettings.xml` are intentional skin definitions.

## Build

Build the editor with **Windows PowerShell 5.1**, .NET Framework 4, and an installed MediaPortal 1.39:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File Source/build.ps1 -MediaPortalDirectory 'C:\Program Files\Team MediaPortal\MediaPortal'
python tools/validate.py --refresh
python tools/validate.py
python tools/package.py
```

Review the rebuilt DLL and assembly version before refreshing the payload hashes. The refresh records an intentional payload change; it is not a compatibility test. To package the unchanged checked-in reference DLL, skip the editor build and hash refresh.

`python tools/package.py` writes the versioned MPE1 for the current package version (1.39.0.63) to `dist/`. Packaging can also use the checked-in reference DLL. GitHub Actions validates the payload and builds an installer artifact; it does not run the MediaPortal GUI or compile the editor against MediaPortal binaries.

## Credits

Original Backdrop skin and editor: **cul8er**. Original project: [Google Code archive](https://code.google.com/archive/p/backdrop/). Modern fallback pages and selected resources originate from MediaPortal's DefaultWideHD skin. Existing attribution and third-party permission files are retained; see [NOTICE.md](NOTICE.md).

## ShowTimes layout (1.39.0.56)

The skin now owns the ShowTimes layout: `skin/Backdrop/ShowTimesGUI.xml` carries the per-skin layout ShowTimes 1.5.19 shipped, moved into the skin package (Apollo and Backdrop also carry the five invisible legacy placeholder controls 23, 40-43 from the plugin's Generic layout). The older skin layout lacked the controls the plugin binds (listcontrol 50, headerLabel 51, detailsText 52, statusLabel 53, posterImage 55, fanartImage 56). ShowTimes 1.5.20 no longer ships skin files.

Package 1.39.0.56 rebuilt with the new layout (same payload file set). P4 sweep after standalone install into both portable clients: ShowTimes window 7111992 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-showtimes-fix-x64.log, logs/sweep-showtimes-fix-x86.log).

## MyFilms layout (1.39.0.57)

The skin carries the controls the MyFilms plugin binds (MyFilmsGUI.MyFilms [SkinControl] ids): `skin/Backdrop/MyFilms.xml` now has invisible compatibility stubs for the bound ids the layout lacked (loadingImage 22, logos 2002, 2003, 2012). The stubs are 1x1 at -10,-10, visible no; no design changes. MyFilms 6.1.5.1 no longer ships skin files.

Package 1.39.0.57 rebuilt with the replaced layout member(s) (skin/Backdrop/MyFilms.xml); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: MyFilms window 7986 opens on x64 and x86, 0 missing controls, 0 skin errors; no MyFilms layout or control type errors in MediaPortal.log (logs/sweep-myfilms-final-x64.log, logs/sweep-myfilms-final-x86.log).

## WorldPlaces layout (1.39.0.58)

WorldPlaces 2.1.22 no longer installs skin files; the skin owns its WorldPlaces layouts. `skin/Backdrop/WorldPlaces.xml` now carry WorldPlaces 2.1.22 layouts from the plugin repository Skins/Backdrop: status label id 8, list facade view, map image id 51 (#WorldPlaces.LocationItemMapImage), zoom button id 5 (#WorldPlaces.TranslationZoomMap), overlay #WorldPlaces.OverlayImage/#WorldPlaces.OverlayFooter.

Package 1.39.0.58 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: WorldPlaces window 7981 opens on all 21 selectable skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-wp-fix-x64.log, logs/sweep-wp-fix-x86.log).

## MyFilms detail layout compatibility (1.39.0.59)

MyFilms 6.1.5.1 no longer installs skin files; the skin owns its MyFilms layouts. `MyFilmsDetail.xml`, `MyFilmsDialogRating.xml`, `mp139.MyFilmsDetail.xml`, `mp139.MyFilmsDialogRating.xml` now carry the invisible MyFilms compatibility stubs the plugin binds ([SkinControl] fields of MyFilmsDetail / MyFilmsDialogSetRating: facadePersons 50, facadeMovieThumbs 51, ImgMovieThumbsDir 1002, dummyFacadeMovieThumbsAvailable 45, BtnMaj/BtnFirst/BtnLast 107/106/105, BtnTraktMenu 110, ImgDetFilm/ImgDetFilm2 2024/2023, ImgID2001/2002/2003/2012, ImgDD 2072, m_SearchAnimation 2080, ImgFanart/ImgFanartDir 1000/1001; rating dialog LblRating 5) and the rating heading (id 2) is a fadelabel like the plugin's own layout. Stubs are 1x1 at -10,-10 with `visible no`; no design changes. 

Package 1.39.0.59 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: MyFilmsDetail window 7987 and MyFilmsDialogRating window 7988 open on all 21 selectable skins x64 and x86, 0 missing controls, 0 type errors, 0 skin errors (logs/sweep-myfilms-detail-x64.log, logs/sweep-myfilms-detail-x86.log).

## MailTip footer buttons (1.39.0.60)

`MailTip.xml`: the five footer buttons (control ids 2, 3, 4, 5, 9) are wider so "Loeschen/Papierkorb", "Alle loeschen", "Anhaenge speichern" and "Synchronisieren" are no longer clipped.

Package 1.39.0.60 rebuilt with the replaced layout member; bytes otherwise identical to the previous package.

## MediaPortal 1.39 REVIEW baseline fixes (1.39.0.61)

MediaPortal 1.39 skin layout fix.

* Add `SkinInfo.xml` (window 7982, MediaPortal.Plugins.mySkinInfo.GUISkinInfo) with the contract controls 0, 1, 2 and 3 (skin info page with Back control). The skin previously had no layout for window 7982, so the plugin window fell back to the missing-skin-file screen.
* Package 1.39.0.61 rebuilt with the added payload member; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86); the SkinInfo window opens with the skin info page and Escape returns to Basic Home.

## Extensions settings overlay (1.39.0.62)

The Extensions settings window (803) no longer draws the always-visible 480x300 `black_transp_overlay2.png` rectangle at 39,117 inside the action group. The rectangle stayed on screen behind the Extensions navigation; High_Five reported it and supplied the corrected layout.

* `skin/Backdrop/myextensions2settings.xml` and `skin/Backdrop/mp139.myextensions2settings.xml` lose the opaque image control; all other controls are unchanged. The follow-up in 1.39.0.63 removes the remaining `MP139\overlay_left.png` image control and corrects the description of that file.
* Package 1.39.0.62 rebuilt with the replaced layout members; all other bytes unchanged.

## Extensions settings and menu editor (1.39.0.63)

The Extensions settings window (803) still showed a black rectangle after 1.39.0.62 because the layouts kept a full-screen 1920x1080 image control at 39,117 that referenced `MP139\overlay_left.png`. That file is the opaque album-case silhouette used with masks by `MyMusicPlayingNowAnimation.xml`; drawn unmasked it covers the page. High_Five reported it.

* `skin/Backdrop/myextensions2settings.xml` and `skin/Backdrop/mp139.myextensions2settings.xml` no longer carry that image control.
* `Source/BackdropMenuEditor/BackdropMenuEditorConfig.cs`: the `writeLatest()` generator now emits the label rotate centre `1600,900` and the `slide` animation (`end="-70,0"`) used by the shipped `common.basichome.latest.xml`, so regenerating the file from the menu editor ("Generate new BasicHome") matches the shipped layout instead of replacing High_Five's corrections.
* `BackdropMenuEditor.dll` and `BackdropMenuEditor.exe` rebuilt; `Backdrop.version.xml` reads 1.39.0.63.

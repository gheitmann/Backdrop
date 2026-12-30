# Current validation and historical evidence

1.39.0.63 (30 December 2026): removes the remaining 1920x1080 image control (posX 39, posY 117) that referenced `MP139\overlay_left.png` (the opaque masked case silhouette) from `myextensions2settings.xml` and `mp139.myextensions2settings.xml`; the Backdrop menu editor's `writeLatest()` generator now emits the shipped rotate centre `1600,900` and the `slide` animation in `common.basichome.latest.xml`, and `BackdropMenuEditor.dll`/`BackdropMenuEditor.exe` were rebuilt. Reported by High_Five. `tools/validate.py` passes with 3,024 payload files and 753 skin XML files and all skin checks pass; the payload checksums were refreshed for both layout files, both editor binaries and `Backdrop.version.xml`. The window was not re-opened in a running client for this change. See [release notes](RELEASE-1.39.0.63.md).

1.39.0.62 (30 December 2026): removes the always-visible 480x300 `black_transp_overlay2.png` image control (posX 39, posY 117) from the Extensions settings layouts `myextensions2settings.xml` and `mp139.myextensions2settings.xml`; all other controls are unchanged. Reported by High_Five, who supplied the corrected layout. `tools/validate.py` passes with 3,024 payload files and 753 skin XML files; `tools/check_skin_references.py`, `tools/check_settings_fidelity.py`, `tools/check_day_night.py`, `tools/check_menu_layout.py`, `tools/check_guide_layout.py`, `tools/check_playback_layout.py`, `tools/check_secondary_layout.py` and the beta feedback checks pass; the payload checksums were refreshed for both layout files and `Backdrop.version.xml`. The window was not re-opened in a running client for this change. See [release notes](RELEASE-1.39.0.62.md).

1.39.0.55 (25 December 2026): adds the invisible MPEIPlugin compatibility stub controls to `myextensions2.xml` (9 Check for Updates, 10 Show Only Stable, 11 Show Only Compatible); the rest of the layout is unchanged. `tools/validate.py` and the skin checks pass; the payload checksums were refreshed for `myextensions2.xml` and `Backdrop.version.xml`. Standalone install of `Backdrop-MP139-1.39.0.55.mpe1` in the portable x64 and x86 clients replaces only those two files.

1.39.0.54 (25 December 2026): adapts `myprograms.xml` to the MyPrograms 1.39 layout contract: the `View-As` and `Switch View` buttons are `menubutton` controls (ids 2 and 5), `Refresh` moves to control 4 and the window carries the invisible `compat stub sort` sortbutton (id 3); labels, positions, fonts, facade import and navigation order are unchanged. `tools/validate.py` and the skin checks pass; the payload checksums were refreshed for `myprograms.xml` and `Backdrop.version.xml`. Standalone install of `Backdrop-MP139-1.39.0.54.mpe1` in the portable x64 and x86 clients replaces only those two files; the P4 sweep opens MyPrograms window 3 on both architectures with 0 missing controls, 0 log errors and 0 skin errors. See [release notes](RELEASE-1.39.0.54.md).

1.39.0.53 (25 December 2026): adds the MySports Views button (control 18) to `MySports.xml` and its `mp139.MySports.xml` copy, taken from the MySports plugin's own Backdrop layout; the button sits above LiveScores and opens the plugin's view menu. No other layout changed. `tools/validate.py` and the skin checks pass; the MySports window 87352 opens on Backdrop and DefaultWideHD without missing controls. See [release notes](RELEASE-1.39.0.53.md).

1.39.0.52 (24 December 2026): takes over the plugin skin layouts and media previously installed under `%Skin%\Backdrop` (432 files from 38 plugin MPE1 packages, plus compatibility stub controls adopted in `movingpictures.xml`, `TVSeries.xml` and `videoOSD.xml`). No XML or artwork was authored; 42 differing Backdrop files were kept. The plugin layouts' pre-existing missing textures, legacy fonts and one missing `common.overlay.xml` import are recorded in `Source/Artwork/skin-reference-baseline.json` (135 new textures, 30 fonts, 1 import) instead of inventing assets, and the five Trakt settings layouts are excluded from the Backdrop settings inventory. The serialized `UniqueFileList` was regenerated with MpeCore (3,023 files). `tools/validate.py` passes with 3,023 payload files and 752 skin XML files; `tools/check_skin_references.py`, `tools/check_settings_fidelity.py`, `tools/check_day_night.py`, `tools/check_menu_layout.py` and the other skin checks pass. Standalone install of the new package in the portable x64 and x86 clients opens 56/56 plugin windows with 0 skin errors; five plugin layout conflicts remain from Backdrop's own older layouts (MPEIPlugin, MyFilms, MyPrograms, MySports, ShowTimes). See [release notes](RELEASE-1.39.0.52.md).

1.39.0.51 (17 December 2026): replaces the Home and My Plugins menus (`type menu`, id 50) with a `facadeview` wrapper and a nested `listcontrol` (id 50) in `myHome.xml` and `myHomePlugIns.xml`, keeping 11 visible rows (615 x 45 px cells, 45 px pitch), the `playlist_sub_focus2.png` / `playlist_sub_nofocus1.png` row textures, `font16`, the 24 px text inset, the previous colours and the fade animation. `unfocusedAlpha` 255 avoids the reference default 160 so unselected rows keep the previous text brightness. `tools/validate.py` passes with 2,591 payload files and 572 skin XML files; `tools/check_skin_references.py`, `tools/check_menu_layout.py`, `tools/check_day_night.py` and `tools/check_settings_fidelity.py` pass. In the isolated x64 client, both Home (with 31 entries enabled) and My Plugins (window 34) render the list: 11 rows are visible and the selected row shows the focus texture; row pitch, text inset and text brightness match an A/B capture of the 1.39.0.50 menu, and the MediaPortal log shows no new warnings or errors. Mouse clicks and key scrolling were not exercised through the GUI. See [release notes](RELEASE-1.39.0.51.md).

1.39.0.50 (17 December 2026): adds the supplied `Media\BH extensions_gradient.png` (1920 x 1080 PNG, 3,651,353 bytes) used as the background of the Extensions info and settings pages. The unresolved-texture entry and the temporary settings-fidelity allowlist are removed, and the serialized `UniqueFileList` was regenerated with MpeCore (2,591 files). `tools/validate.py` passes with 2,591 payload files and 572 skin XML files; `tools/check_skin_references.py` resolves all textures, fonts, imports and window IDs; the settings and Day/Night checks pass. The pages still need a visual check in the running client. See [release notes](RELEASE-1.39.0.50.md).

1.39.0.49 (17 December 2026): adopts High_Five's revised Extensions info and settings pages (windows 804 and 803) in `myextensions2info.xml` / `myextensions2settings.xml` and their `mp139.` copies. Texture references were aligned with the shipped files (`MP139\status_new.png`, `MP139\status_editorpick.png`, `MP139\overlay_left.png`, `black_transp_overlay2.png`), malformed colour and element values were corrected, and `tools/check_skin_references.py` passes with one recorded unresolved texture (`BH extensions_gradient.png`, artwork not yet supplied). The provided files and their repairs are listed in [release notes](RELEASE-1.39.0.49.md); the pages still need a visual check in the running client.

1.39.0.48 (17 December 2026): brings back the ShowTimes skin page for the new ShowTimes plugin (window 7111992, same control set 50-59/2/3/4, Backdrop menu buttons for 2/3/4). `ShowTimesGUI.xml`, `Media/MP139/hover_ShowTimes.png`, the BasicHome define `#VIDEO5`, the window-ID inventory and both package lists are restored; `legacy/ShowTimes/` keeps the files of the discontinued plugin for
reference. Verified in the x64 client with the new ShowTimes plugin: the log shows
`ShowTimes: controls list=True facade=False details=True`, 95 entries and no
missing-control warning for `Backdrop\ShowTimesGUI.xml`; `tools/validate.py`
validates 2,590 payload files and 572 skin XML files. See
[release notes](RELEASE-1.39.0.48.md).

1.39.0.47 (9 December 2026): adopts High_Five's new `DialogVideoInfo.xml` and `DialogVideoArtistInfo.xml` layouts, the myvideoTitle media-logo/age-rating update and six new artwork files; the legacy ShowTimes skin pages remain deactivated. `tools/validate.py` validates 2,588 payload files and 571 skin XML files, and `tools/check_skin_references.py` resolves all textures, fonts, imports and MP 1.39 window IDs. The actor progress bar still depends on the plugin's percentage value; the dialog layout needs a visual check in the running client. See [release notes](RELEASE-1.39.0.47.md).

5 December 2026 (plugin follow-up): the APOD plugin was rebuilt from its public GPLv3 source as AnyCPU version 1.0.6.0 and now reads the NASA APOD RSS feed instead of the dynamic HTML page. A console harness fetched the current entry (MESSENGER's First Day, 1619x992 image), and the DLL loaded in the x64 test client. Bing Image v1.5.0 remains blocked: five assemblies are x86 and protected, and a CorFlags-only conversion fails in the module initializer with OverflowException; no patched build was published. See [APOD-PLUGIN-FIX.md](https://github.com/gheitmann/APODPlugin/blob/main/docs/APOD-PLUGIN-FIX.md) and [BINGIMAGE-ANYCPU.md](https://github.com/gheitmann/BingImage/blob/main/docs/BINGIMAGE-ANYCPU.md).

1.39.0.46 (5 December 2026): makes the Wikipedia image description scrollable (	extboxscrollup, id 5, 1800 px) with plugin revision 4, fixes the Director caption overlap in myvideoTitle.xml, changes STAR RATING to Star Rating, restores the Artist Information check marks, adds a visible dim base to the actor progress bar, removes the trailing space after the Latest Movies caption coordinate and removes the cross-shaped star spikes. Twelve Python checks pass; the package keeps 2,585 files. See [release notes](RELEASE-1.39.0.46.md) and [plugin notes](https://github.com/gheitmann/GUIWikipedia/blob/main/docs/WIKIPEDIA-PLUGIN-FIX.md).

1.39.0.45 (5 December 2026): separates the Wikipedia top buttons and removes their stray coordinate text, gives the image list a real row height, disables the overlapping actor-list columns, adds actor thumbnails and selected-only checkmarks, restores the Artist Information background with a dim overlay, makes the progress bar and percentage visible, and replaces the starfield with a Milky Way rendering. The Wikipedia plugin revision 3 additionally strips wiki markup from image captions; live Berlin parsing returned clean captions and the JPG/SVG download probe still passes. Twelve Python checks pass; the package keeps 2,585 files. See [release notes](RELEASE-1.39.0.45.md) and [plugin notes](https://github.com/gheitmann/GUIWikipedia/blob/main/docs/WIKIPEDIA-PLUGIN-FIX.md).

4 December 2026 (Wikipedia plugin revision 2, assembly 1.39.0.0, attached to release 1.39.0.44): the image path now requests MediaWiki thumbnails (iiurlwidth=1280), because an SVG article image cannot be rendered by MediaPortal, and sanitises local file names that contain characters such as ? or *. A live probe with the installed MediaPortal assemblies downloaded a 756x998 PNG and a 1280x1667 PNG rendering of an SVG map into thumbs\wikipedia; both decode with System.Drawing.Image.FromFile. An intermediate build numbered 1.39.0.1 was rejected by the plugin loader (CompatibleVersion("Own") compares the assembly version with MediaPortal.exe 1.39.0.0) and was withdrawn; revision 2 keeps 1.39.0.0. The DLL was not installed in the real client (copy needs elevation) and is not claimed as reviewed inside a running MediaPortal session. See [WIKIPEDIA-PLUGIN-FIX.md](https://github.com/gheitmann/GUIWikipedia/blob/main/docs/WIKIPEDIA-PLUGIN-FIX.md).

1.39.0.44 (4 December 2026): converts the video dialog toggle buttons to checkbuttons (MP 1.39 has no togglebutton) and restores the actor and actor-movie lists. Twelve Python checks pass; the dialog layout needs a visual check. See [release notes](RELEASE-1.39.0.44.md).

1.39.0.43 (4 December 2026): adopts the tester's WorldWeather redesign, switches the clock weather line to WorldWeather properties, removes the stray Latest Movies caption text and replaces the astronomy background with a procedurally generated starfield. The package grows to 2,585 files. Twelve Python checks pass. See [release notes](RELEASE-1.39.0.43.md).

1.39.0.42 (2 December 2026): maintenance release with the unchanged 1.39.0.41 skin payload and the patched Wikipedia plugin distributed as a separate asset. Twelve Python checks pass and the setup VerifyOnly probes pass. See [release notes](RELEASE-1.39.0.42.md).

1.39.0.41 (2 December 2026): adopts the tester's Extensions detail layout and removes a stale baseline entry. Twelve Python checks pass, the package keeps 2,575 files and the setup VerifyOnly probes pass. See [release notes](RELEASE-1.39.0.41.md).

1.39.0.40 (1 December 2026): applies the tester's 1.39.0.39 fixes - splash screen, Latest Movies spacing, Wikipedia layout, the missing browse window, the original video dialogs and the music genre scoping. The package grows to 2,575 files. Twelve Python checks pass and the setup VerifyOnly probes pass. See [release notes](RELEASE-1.39.0.40.md).

1.39.0.39 (12 November 2026): maintenance release that regenerates the package file index, so all 2,574 files install. Same plugin page content as 1.39.0.38. The package reports 2,574 installable and 2,574 indexed files; setup VerifyOnly passes. Installed and verified on the real client. See [release notes](RELEASE-1.39.0.39.md).

1.39.0.38 (12 November 2026): plugin page release. InfoService uses content and list panels; the Wikipedia page has a DayNight background, a verified real search rendering the new text column, and the Extensions placeholder labels are gone. The WorldWeatherLite window set and media are included, so the payload grows to 2,574 files. Twelve Python checks pass, packaging verifies 2,574/2,574 files and the setup VerifyOnly probes pass. Installed on the real client: 2,573 of 2,574 payload entries match the repository byte for byte, the only difference being the personal %Config%\BackdropMenuEditor.xml; the editor and skin report 1.39.0.38. The first install skipped the 130 new files because the serialized UniqueFileList still had 2,444 entries; regenerating it with MpeCore fixed the package. See [release notes](RELEASE-1.39.0.38.md).

1.39.0.37 (12 November 2026): fixes the menu editor refresh so it runs window and control updates on MediaPortal's GUI thread, and replaces the installer welcome text. The rebuilt editor was checked in the isolated client: BasicHome navigation with the refresh timer active produced no `BackdropMenuEditor` thread errors; the remaining `wrong thread` entries came from the external LatestMediaHandler plugin. The published setup was then installed on the real client through the native wizard: 2,443 of 2,444 payload entries match the repository byte for byte, the only difference being the personal `%Config%\BackdropMenuEditor.xml`; MPE registers 1.39.0.37 and the installed editor and skin report 1.39.0.37. Twelve Python checks pass, packaging verifies 2,444/2,444 payload files, and the setup VerifyOnly probes pass. No complete x86 coverage is claimed for this release; see [release notes](RELEASE-1.39.0.37.md).

x86 check (12 November 2026): a portable x86 MediaPortal 1.39 client rendered the Backdrop BasicHome with its rotating category backgrounds, submenus and the My Videos share list. The AnyCPU menu editor 1.39.0.37 loaded there, and stress navigation produced no thread or texture errors. The only log errors were the first-start cache cleanup and an empty RSS feed in the fixture configuration. The setup's VerifyOnly probes also passed against that x86 client: presentation 2,393/2,393 events, native binding and a plugin destination inside the x86 tree.

Plugin pages (12 November 2026): the InfoService feeds page now uses a content panel, larger typography and a full-height feed list. The Wikipedia article controls were re-laid out into a 640x360 image plus a separate 1085-wide text column; the BG control received the DayNight image and the solid black overlay was replaced. Verified with a real search for "Berlin": the article text renders in the new column, the title sits top-left and the page indicator appears. The image itself is only shown through the plugin image view. The WorldWeatherLite window set (11 XML files, the `Media\WorldWeather` assets and 20 support images) was ported from DefaultWideHD, mapped to Backdrop fonts, given the DayNight background and fixed separators instead of the unsupported `#scroll.wrap` tokens, and added to the package payload (2,574 files). The plugin opens window 7977 (`WorldWeather.xml`); with no configured location it shows placeholder values only. The Extensions extension list is drawn by the plugin itself - the skin only supplies the frame - and the static placeholder labels were hidden and verified in window 801. The list view stays empty until the plugin indexes extensions.

1.39.0.36 (12 November 2026): package version advanced after merging the 1.39.0.35 tester work into `main`. Twelve Python checks pass, packaging verifies 2,444/2,444 payload files, and a scoped start of the isolated client copy reported no texture-loading errors. The AnyCPU menu editor and the optional Day/Night plugin were rebuilt from the merged sources. No full runtime, installer wizard or x86 review is claimed for this release; see [release notes](RELEASE-1.39.0.36.md).

Installation and runtime check (12 November 2026, same package): the published setup was installed through the patched native installer, wizard welcome page to completion page. All 2,444 payload entries were verified afterwards: 2,443 match the repository byte for byte; the only difference is the personal `%Config%\BackdropMenuEditor.xml`, which the installer correctly left untouched. The installed skin (4,874 file entries) reports 1.39.0.36, the AnyCPU menu editor 1.39.0.36 and the Day/Night plugin 0.2.0.0. An earlier unelevated trial used a temporary directory override and a moved extension registration, both restored before the elevated run. The isolated client started BasicHome, the Latest Movies panel and Moving Pictures without texture-loading errors.

Findings from this check, fixed in 1.39.0.37: `BackdropMenuEditor.UpdateImageTimer` called `GUIWindowManager.GetWindow` from a timer thread; MediaPortal then logged `LoadSkin: Running on wrong thread`, skipped the load and raised an `ArgumentOutOfRangeException` in a `GUIMultiImage` allocation while another window loaded. The installer welcome page also showed "Experimental MP 1.39 AnyCPU test build. Read README-DE.md ..." from the package template.

Current working tree (12 November 2026, package version 1.39.0.34): static-only review of the imported 1.39.0.34 tree. Twelve Python checks pass; `tools/check_skin_references.py` resolves every static texture, mask, font, import and MediaPortal 1.39 window ID against the shipped files, and packaging reproduces 2,444/2,444 payload files. No MediaPortal runtime review is claimed for these changes, and the BETA5 runtime evidence below still describes the 1.39.0.32 build.

Runtime spot check of the same working tree (12 November 2026): the eleven reviewed skin files were deployed to the installed Backdrop skin and MediaPortal 1.39 x64 was started with a copied configuration (`/config`, skin set to Backdrop, `/windowed`). The classic Home window, the video shares root, a populated synthetic share folder and a movie detail page rendered correctly, MediaPortal exited normally, and `MediaPortal.log` contained no texture-loading errors and no error entries. `gui/startbasichome=yes` in the copied configuration did not activate BasicHome, so the screenshots show the classic Home window. Not exercised: TV no-signal, file-dialog progress, cover-art grabber progress and SubCentral search. The installed skin was restored byte-identically afterwards.

The runtime check also showed that `common.facade.video.Title.xml`, `common.facade.video.shares.xml` and `myvideo.facade.fanartwall.xml` (and their `mp139.` twins) are unused templates: they contain a window fragment without a window id and no skin file imports them, so MediaPortal never loads them. Correcting their texture paths removes broken static references but has no runtime effect; the active video list is defined in `common.facade.video.xml`.

BETA5 (3 November 2026): final Settings root/Pictures/Slideshow live review passed; overlapping frames removed and native titles verified. All 110 Settings contracts, 2,444/2,444 package files and 21/21 bundle entries checked. Final EXE VerifyOnly passed x64 and isolated x86 (2/2 architectures). See [build verification](BETA5-BUILD-REPORT.md).

BETA4 feedback follow-up (included in BETA5) (3 November 2026): all 110 Settings native
binding contracts checked, supplied slideshow adopted, eight Python checks passed
and native x64 Day/Night probe passed 1,476 assertions for 50 expressions. Scoped
live Settings navigation and clock review completed. See
[feedback verification](BETA4-FEEDBACK-FOLLOWUP.md) for final revision and runtime limits.

BETA4 (3 November 2026): 2,443/2,443 package files and 21/21 private bundle
entries matched. Final single EXE VerifyOnly passed for x64 and x86 (2/2
architectures), without installation. See [build verification](BETA4-BUILD-REPORT.md).

BETA3 tester follow-up (3 November 2026; included in BETA4): previous Photos filmstrip
restored, supplied MovingPictures XML/logo categories adopted and slideshow
title bounded without marquee. Seven static commands passed; 44/44 logos
decoded and matched the archive. See [feedback details](BETA3-FEEDBACK-FOLLOWUP.md).

BETA3 (30 October 2026): 2,442/2,442 package files and 21/21 private bundle
entries matched. Final single EXE VerifyOnly passed on x64 and x86 (2/2
architectures). See [BETA3 build verification](BETA3-BUILD-REPORT.md) and its
explicit live-review limits.

Unreleased BETA2 follow-up (30 October 2026): eight Python commands and the
native x64 Day/Night probe (1,448 assertions, 48 bindings) passed. Scoped live
review confirmed populated radio-guide navigation and the Photos filmstrip.
See [BETA2 feedback follow-up](BETA2-FEEDBACK-FOLLOWUP.md) for limits; this is
not a new release or full runtime certification.

BETA2 (29 October 2026): eight static checks, 2,442/2,442 package and isolated
native-copy comparisons, 21/21 setup bundle entries and final EXE VerifyOnly
on 2/2 architectures passed. See [BETA2 build report](BETA2-BUILD-REPORT.md).

Unreleased BETA1 source/local feedback follow-up (28 October 2026): 76 original
control textures restored; eight Python checks and the artwork decoder passed.
Native x64 Day/Night probe passed 1,420 assertions for 46 bindings; 92 local skin
files were backed up, copied and hash-compared. Scoped live review covered music focus navigation, Photos and radio layouts.
Final x64 visual confirmation passed for keyboard captions and nonduplicated radio icons. See
[Beta 1 feedback follow-up](BETA1-FEEDBACK-FOLLOWUP.md) for scopes and open checks.

BETA1 (28 October 2026): scoped local x64 UI review, native package update,
2,441 matching installed payload files plus one preserved personal configuration,
and final EXE VerifyOnly on x64/x86. See [BETA1 build report](BETA1-BUILD-REPORT.md)
for exact scopes and remaining limitations.

ALPHA27 (26 October 2026): four-period backgrounds and an independent optional
plugin. Seven static checks passed (7/7), native integration probes each passed
1,364/1,364 assertions on x86/x64, and independent plugin probes each passed
2,201/2,201. Final package verified 2,442/2,442 files; final EXE VerifyOnly passed
2/2 architectures without installation. Earlier local x64 interaction is carried
forward. See [ALPHA27 build report](ALPHA27-BUILD-REPORT.md).

ALPHA26 (26 October 2026): three thematic Home/Settings/Plugins backgrounds are mapped
across eight XML definitions. Six selected static commands passed (6/6); 2,408
package files and 21 private bundle files were byte-compared. The single EXE
passed VerifyOnly preparation on x64 and x86 (2/2). Live visual confirmation
and full x86 runtime coverage remain open. See
[ALPHA26 build verification](ALPHA26-BUILD-REPORT.md).

Earlier source/local follow-up (26 October 2026): see
[ALPHA25 artwork feedback](ALPHA25-FEEDBACK-FOLLOWUP.md). The reviewed changes
restore 51 original textures while preserving cinematic BasicHome artwork.
Six static commands passed (6/6); 518 textures decoded and 419 original hashes
and dimensions checked. Local deployment verified 53/53 copied files. Live
visual confirmation, recording pagination flash and full x86 runtime coverage
remain open. These reviewed changes are included in ALPHA26.
Scheduled maintenance also revalidated and byte-compared all 2405 package files;
see [26 October maintenance](MAINTENANCE-2026-10-26.md).

The entries below are historical evidence, not the current release identity.

# ALPHA15 validation

LOCAL17 visual follow-up: `LUCIDE-REFRESH.md` records 550 generated UI textures, modern stock backgrounds, static TV group caption, full-height selection rows and native checked/unchecked visual confirmation. Payload validation covers 2,398 files and 557 XML definitions; the single EXE passes VerifyOnly. These working changes do not replace the published ALPHA15 release.

Current working follow-up: QUICKCHECK-LOCAL16.md records 5/6 fresh runtime cases passed (83.3%), complete static 11-command topbar coverage, a repaired Danish fallback key and the remaining transport/locale/x86 limits. LATEST-MUSIC-DETAILS.md supersedes the earlier Latest Music fixture blocker with 2/2 runtime layout passes. Published ALPHA15 remains unchanged.

Completed real-install follow-up: INSTALLER-PATH-FIX.md records the corrected starter, owner-confirmed absence of flicker, **2,393/2,393 installed payload files matching**, native plugin destination/uninstall record and registered version 1.39.0.15. This closes the original setup-path defect; broader x86/display coverage remains open.

Historical follow-up on 24 October: QUICKCHECK-ALPHA15.md recorded 3/4 scoped checks passed (75%): Radio nonfocused appearance, real isolated copy/progress I/O, and setup VerifyOnly. Its Latest Music fixture blocker was subsequently resolved as documented above. Published ALPHA15 payload bytes are unchanged.

Target: MediaPortal 1.39 x64, Windows 11, 23 October 2026. Package, setup and AnyCPU editor version 1.39.0.15. Revision 14 was an unpublished local delivery.

## New evidence since ALPHA13

| Scope | Result | Evidence and limits |
| --- | --- | --- |
| Guide background runtime | 3/3 passed (100%) | Complete original room fills the canvas, programme details update/read clearly, populated F9 menu remains readable. Observed on the same skin changes in the local working build at 3440 x 1440; carried into ALPHA15. See UNRELEASED-GUIDE-BACKGROUND.md. Actual Live TV was not tuned locally. |
| Single EXE and filename repaint preparation | 4/4 passed (100%) | Fixed opaque filename viewport, long-to-short rendering, embedded bundle identity, end-to-end VerifyOnly and lone-EXE operation with cleanup. Originally checked in LOCAL14; assembly/package versions are advanced and final ALPHA15 EXE binding/initialization is verified again before upload. See SETUP-EXE-VALIDATION.md. These probes do not perform a real installation. |
| Latest Media caption geometry | 18/18 passed (100%) | Nine captions at 1920 x 1080 and 3440 x 1440, bounded above the home bar. Generator positions, dimensions and explicit rotation pivots match. This is static evidence. |
| Music Radio background override | 2/2 definitions passed | Songs/genre views explicitly suppress the inherited yellow nonfocused texture; native checkbutton 18 and hyperlink 30 remain. Fresh controlled runtime visual confirmation is pending. |

All nine original guide anchors in both active files and the earlier six caption definitions at two output sizes still pass. Native binding audit: 139 windows, zero incompatible bound types, 69 absent fields unchanged. Payload: 2,393 files, 557 skin XML files, AnyCPU flags verified. The native MP package serializer accepts the metadata; packaging reopens all payload files and compares every byte.

## Inherited results and open checks

ALPHA13 caption runtime results 3/3, ALPHA12 local guide 8/9 and historical regression 36/37 are carried forward without full reruns. The owner separately confirmed working upper-right Live TV and channel changes by clicking the EPG; local fixture channels still have no tuner mappings. See VALIDATION-ALPHA13.md, VALIDATION-ALPHA12.md and VALIDATION-ALPHA11.md for exact evidence and topbar/music/plugin limitations. Do not combine these denominators into a compatibility percentage.

Open: complete topbar transport outcomes and immediate pointer/modal behavior, broader plugin/dialog coverage, complete x86/locale/DPI/aspect-ratio rendering, and deferred Live TV progress irregularities. Latest/radio overlay checks and the real installer follow-up have since been completed within their documented scopes. The exact music Actions command list and some dialog variants remain unverified as described in ALPHA13 validation. TuneIn is owner-confirmed but absent in the isolated test installation.

The installed MpeCore hash remains 124cd3074e92c3dcc53f20f0ec6a1ab7d62eb3b53d5182ae0ae3ec9fa6ba670c. Setup extracts only into its private run directory, uses the guarded local presentation copy, and cleans up after the child exits. No credentials, personal settings, test media or databases are packaged. Normal installed skin files were not overwritten by development checks.

# Backdrop 1.39.0.46

## Changes compared with 1.39.0.45

- Wikipedia image descriptions use a scrollable text box (`textboxscrollup`,
  id 5, 1800 px wide) instead of a clipped label, so long captions are no longer
  cut off at the right edge. This requires the patched plugin revision 4; an
  older DLL cannot bind to the new control type.
- Plugin revision 4 also keeps the caption cleanup from revision 3.
- `myvideoTitle.xml`: the Director caption has a fixed width, so it no longer
  overlaps the director name.
- `DialogVideoInfo.xml`: the details caption now reads `Star Rating:` in mixed
  case instead of `STAR RATING:`.
- `DialogVideoArtistInfo.xml`: the white check marks of the Biography/Movies
  buttons are back (bright when selected, faint when not).
- `dialogProgress.xml`: the bar has a dim visible base even at 0 %, so the
  progress area is visible while the actor information is fetched.
- `common.basichome.latest.xml`: removed the trailing space after the rotated
  Latest Movies caption coordinate.
- `starry_sky.jpg`: removed the cross-shaped diffraction spikes; bright stars
  now use round halos only.
- The separate Wikipedia plugin asset is revision 4
  (`GUIWikipedia-patched-1.39.0.0-r4.zip`). The assembly version stays at
  1.39.0.0 for plugin compatibility.

Download the single Backdrop-Setup-1.39.0.46.exe and close MediaPortal before installation.
Install `GUIWikipedia-patched-1.39.0.0-r4.zip` together with this skin revision.

## Additional plugin asset

`APODPlugin-1.0.7.0-AnyCPU.zip` is attached to this release. NASA replaced the
old APOD page with a dynamic site, so the plugin now reads
`https://science.nasa.gov/feed/apod-basic/` instead of scraping HTML. The
downloader fetched the current entry (title, explanation and a 1619x992 image),
and the AnyCPU DLL loaded in the x64 test client as version 1.0.7.0. The zip
contains the DLL, patched GPLv3 sources, the original skins and a Backdrop
`APODPlugin.xml`. See [APOD-PLUGIN-FIX.md](https://github.com/gheitmann/APODPlugin/blob/main/docs/APOD-PLUGIN-FIX.md).

Bing Image v1.5.0 could not be rebuilt: five of its six assemblies are x86 and
obfuscated/protected, and a flag-only AnyCPU conversion fails in the module
initializer with `OverflowException`. The analysis is recorded in
[BINGIMAGE-ANYCPU.md](https://github.com/gheitmann/BingImage/blob/main/docs/BINGIMAGE-ANYCPU.md); a source or unprotected build is
needed.

Verified: 12 Python checks pass, the package reports 2,585 installable and indexed
files, and the setup VerifyOnly probes pass. The dialog layouts still need a visual
check in the running client. Review/Awards/MPAA tabs and the spin-control position
remain open. No complete x86 runtime review is claimed. No MediaPortal core or
third-party plugin binaries are included in the skin package.

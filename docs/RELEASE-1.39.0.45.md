# Backdrop 1.39.0.45

## Changes compared with 1.39.0.44

- `DialogVideoInfo.xml`: the actor list now shows one column (`Name - Role`).
  The second and third columns were drawn on top of the first one, which caused
  the overlapping actor codes seen in the screenshots. The list also uses 44 px
  actor thumbnails and the focus navigation no longer jumps to Refresh.
- `DialogVideoArtistInfo.xml`: the movie list uses the same single-column layout
  and thumbnails. The window now has a background (`BH Videos.jpg`) with a dim
  overlay instead of plain black. The inactive Biography/Movies tab text stays
  readable and the checkmark dots were removed.
- The converted check buttons in `DialogVideoInfo.xml` show a check mark only
  when selected; the unwanted mark on unselected buttons is gone.
- `dialogProgress.xml`: the progress bar now uses the growing middle texture and
  the `#percentage` label, so the actor-information progress is visible.
- `DialogSelect.xml`: rows have a real `itemHeight` (62 px). The Wikipedia image
  list no longer draws its two text lines on top of the next row.
- `wikipedia.xml`: the top buttons are separated (`Verlinkte Artikel` at x=980,
  `Bilder` at x=1450) and the stray text after their coordinates was removed.
- `starry_sky.jpg` was regenerated: a diagonal Milky Way band with dust lanes,
  magnitude and colour-temperature variation, bright stars with halos and a
  subtle vignette instead of an even dot pattern.
- Checked all skin XML files: no `<type>togglebutton</type>` remains. The string
  "togglebutton" only survives in texture file names and style names.
- The separate Wikipedia plugin asset is revision 3
  (`GUIWikipedia-patched-1.39.0.0-r3.zip`). It additionally strips wiki markup
  from image captions (`[[Rathaus Pankow]]` became the raw link text in the image
  menu). The assembly version stays at 1.39.0.0 for plugin compatibility.

Download the single Backdrop-Setup-1.39.0.45.exe and close MediaPortal before installation.

Verified: 12 Python checks pass, the package reports 2,585 installable and indexed
files, and the setup VerifyOnly probes pass. The dialog layouts still need a visual
check in the running client. Review/Awards/MPAA tabs and the spin-control position
were not added because they need a layout decision. The Extensions detail file stays
with the tester. No complete x86 runtime review is claimed. No MediaPortal core or
third-party plugin binaries are included in the skin package.

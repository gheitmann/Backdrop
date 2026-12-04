# Backdrop 1.39.0.43

## Changes compared with 1.39.0.42

- Adopted the tester's WorldWeather redesign: new weather XML definitions and
  graphics (`Weather_Normal_bg`, `Weather_Image_bg`, `Weather_Image_thumbnail_bg`,
  `weather_horizontal_bar`, `Holidays_panel`, `Imageframe_StarrySky`, vertical
  slider and progress assets), so the weather pages follow the Backdrop style
  instead of the DefaultWideHD look.
- Replaced the testers' `starry_sky.jpg` (unclear rights) with a procedurally
  generated 1920x1080 starfield, so the astronomy background carries no
  third-party licence.
- `common.time.xml`: the clock's weather line now reads the WorldWeather
  properties and visibility instead of the InfoService ones.
- `common.basichome.latest.xml`: removed the stray text after the Latest Movies
  caption coordinate that kept the heading offset.
- Package grows to 2,585 files.

Download the single Backdrop-Setup-1.39.0.43.exe and close MediaPortal before installation.

Verified: 12 Python checks pass, the package reports 2,585 installable and indexed
files, and the setup VerifyOnly probes pass. Open items remain the Extensions list
background, the Wikipedia image list styling and the video dialog item restoration.
No complete x86 runtime review is claimed. No MediaPortal core or third-party plugin
binaries are included in the skin package.

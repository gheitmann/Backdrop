# Backdrop 1.39.0.41

## Changes compared with 1.39.0.40

- Adopted the tester's Extensions detail layout: the title, description, summary
  and version description now sit in the upper two columns instead of overlapping
  the list, and the redundant full-screen overlay images were removed.
- Removed the now-unused `overlay.default.logo.png` entry from the reference
  baseline.

Download the single Backdrop-Setup-1.39.0.41.exe and close MediaPortal before installation.

Verified: 12 Python checks pass, the package reports 2,575 installable and indexed
files, and the setup VerifyOnly probes pass. The Extensions list and thumbnail
background still depend on the plugin's own rendering; the weather revision and the
Wikipedia image issue remain open. No complete x86 runtime review is claimed. No
MediaPortal core or third-party plugin binaries are included.

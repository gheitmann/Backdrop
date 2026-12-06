# Backdrop project rules

- Backdrop is a self-contained **community skin**. It is not the default
  MediaPortal 1 skin and it is not a plugin base.
- Do not add plugins, plugin binaries, plugin source code, MPE1 packages or
  plugin development assets to this repository.
- Plugin repositories may optionally ship Backdrop skin files, but they must
  use **DefaultWideHD** as their reference skin and must not depend on
  Backdrop. Supporting Backdrop is optional and additive.
- Backdrop changes are limited to skin XML, media, sounds, translations, fonts,
  skin build/validation tooling and skin documentation.
- Historical plugin investigation notes in `docs/` are background only. Do not
  extend them here; put new plugin work in the plugin's own repository.

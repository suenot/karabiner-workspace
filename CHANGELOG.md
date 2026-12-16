# Changelog

All notable changes to this workspace are documented here. Each release lists the component versions it pins. Component changes live in their own changelogs:
[karabiner](https://github.com/suenot/karabiner/blob/master/CHANGELOG.md),
[karabiner-visualizer](https://github.com/suenot/karabiner-visualizer/blob/main/CHANGELOG.md).

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the workspace uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] - 2026-12-16

First versioned release of the workspace.

### Pinned components

| Component | Version |
| --- | --- |
| karabiner | [v0.2.0](https://github.com/suenot/karabiner/releases/tag/v0.2.0) |
| karabiner-visualizer | [v0.2.1](https://github.com/suenot/karabiner-visualizer/releases/tag/v0.2.1) |

### Added

- `VERSION` and this changelog.

### Changed

- karabiner moves to v0.2.0: Linux and Windows ports regenerated from the current rules, numpad on right Super, Home/End instead of Win+arrow, port tools documented.
- karabiner-visualizer moves to v0.2.1: the port generator translates macOS idioms to PC ones, the header shows the version, `npm audit` is clean and CI checks every change.

### History before versioning (2026-05-18 to 2026-05-21)

- Workspace created with the karabiner and karabiner-visualizer submodules.
- Visualizer grew from an SVG rule viewer to GitHub-sourced rules, URL-synced selection, user profiles, a constructor with ANSI/ISO layouts and a gallery.
- Obsolete rules `delete.json` and `insert_custom_text_in_english_with_pbcopy` dropped.

[Unreleased]: https://github.com/suenot/karabiner-workspace/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/suenot/karabiner-workspace/releases/tag/v0.1.0

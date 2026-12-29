# Changelog

All notable changes to WebGradients are listed here.

## 1.0.0 (2026-12-29)

The first numbered release. The library has been public since January 2017.

### Fixed

- Coup de Grace, Chemic Aqua and Earl Gray did not show in browsers. They do now, so all 180 classes draw a gradient.
- `.deep_blue` was defined twice, for gradients 016 and 039. The class keeps the colors it has always shown (039). Gradient 016 is now called Lilac Sky, with its own class `.lilac_sky`.
- Three names in `gradients-parsed.json` now match the CSS: Arielle's Smile, October Silence and Deep Blue.

### Added

- `gradients.json` now has all 180 gradients with their color stops. Six gradients that use blend modes are simplified there. The exact version is in the CSS.
- `AGENTS.md` explains the data to AI coding agents and other tools.
- The README links to the Figma plugin and describes the JSON files.

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.9] - 2026-12-31

### Changed

- **Dependencies**: Updated 17 runtime and development dependencies (#104), then `@tabler/icons-vue` to 3.65.0, `katex` to 0.19.6, `markdown-it` to 15.3.0, `typescript-eslint` to 8.79.0, `vue-tsc` to 3.4.5, `@stylistic/eslint-plugin` to 6.1.2, and transitive dependencies. TypeScript stays on 6.0.3 because `typescript-eslint` does not support 7 yet.
- **Model catalog**: Refreshed the Ollama library snapshot from 278 to 286 models.
- **Model catalog**: Updated pull counts, sizes, and capabilities of existing models.

### Added

- **Model catalog**: Added `muse-glimmer-1.5`, `mistral-5-nano`, `nemotron-3.5-decision`, `molmoweb2`, `clef-2`, `mistral-5-flash`, `embeddinggemma-biomed`, and `d3.1-nano`.

## [2.0.8] - 2026-12-07

### Changed

- **Dependencies**: Updated `@stylistic/eslint-plugin` from 5.10.0 to 6.0.1 (#99) and 19 other runtime and development dependencies to their latest minor and patch releases (supersedes #100).
- **Model catalog**: Refreshed the Ollama library snapshot from 272 to 278 models.
- **Model catalog**: Updated pull counts, sizes, and capabilities of existing models.

### Added

- **Model catalog**: Added `qwen4`, `medgemma2`, `flint-1.1`, `glm-5.4`, `molmo3`, and `ergo`.

## [2.0.7] - 2026-11-23

### Changed

- **Dependencies**: Updated 9 minor and patch dependencies (#95) and `jsdom` from 30.1.3 to 31.0.1 (#96).
- **Model catalog**: Refreshed the Ollama library snapshot to 272 models.
- **Model catalog**: Updated pull counts, sizes, and capabilities of existing models.
- **CI**: The model catalog refresh workflow no longer runs on a schedule; the catalog is refreshed locally before each release.

### Added

- **Model catalog**: Added `ripple-preview`, `inkling-2-mini`, `inkling-2-small`, and `hy4`.

### Removed

- **Model catalog**: Removed `minimax-m2.7` and `mistral-large-3`, which are no longer listed on ollama.com.

## [2.0.6] - 2026-11-09

### Changed

- **Dependencies**: Updated 17 runtime and development dependencies (#93).
- **Model catalog**: Refreshed the Ollama library snapshot from 260 to 270 models, with no removals (#89).
- **Model catalog**: Updated pull counts, sizes, and capabilities of existing models.

### Added

- **Model catalog**: Added `lfm3`, `lfm3-omni`, `mimo-v2.6`, `lfm3-vl`, `lfm3-audio`, `autotrust-jev`, `pplx-decider-flash`, `kimi-k3.1-pro`, `mimo-v2.6-flash`, and `mimo-v2.6-pro`.

## [2.0.5] - 2026-10-23

### Changed

- **Dependencies**: Updated minor-and-patch dependencies (10 updates)

### Added

- **Model catalog**: Added new models: `bonsai-2`, `beam`, `d1`, `nemotron-3.5-super`, `nemotron-3.5-bolt`, `pplx-decider`, `muse-spark-open`, `d1-omni`
- **Model catalog**: Additional models added in refresh: `minimax-m3.1-flash`, `flint`, `d3`, `phonon`

### Data

- **Model catalog**: Refreshed Ollama library snapshot from 256 to 260 models
- **Model catalog**: Updated pull counts, sizes, and capabilities of existing models

[2.0.6]: https://github.com/HelgeSverre/ollama-gui/compare/v2.0.5...v2.0.6
[2.0.5]: https://github.com/HelgeSverre/ollama-gui/compare/v2.0.4...v2.0.5

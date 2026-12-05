<!-- LTex: Enabled=false -->
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.10] - 2026-12-05

Summary: Fixed[3], Testing[3]

### Fixed

 - fix: never overwrite an existing redirect file on name collision
 - fix: avoid u16 overflow and same-millisecond name collisions in short file names
 - fix: keep name counter in high bits so different paths cannot collide

## [0.2.9] - 2026-12-04

Summary: Changed[1], Chore[1], Fixed[1]

### Fixed

 - fix(deps): update rust crate regex to 1.13.2

### Changed

 - refactor: use std::time instead of chrono

## [0.2.8] - 2026-10-26

Summary: Chore[1], Fixed[3]

### Fixed

 - fix(deps): update rust crate serde_json to 1.0.154
 - fix(deps): update rust crate thiserror to 2.0.21
 - fix(deps): update rust crate base62 to 2.2.6

## [0.2.7] - 2026-08-17

Summary: Chore[1], Fixed[3]

### Fixed

 - fix(deps): update rust crate regex to 1.13.1
 - fix(deps): update rust crate thiserror to 2.0.20
 - fix(deps): update rust crate serde_json to 1.0.151

## [0.2.6] - 2026-06-19

Summary: Chore[1], Fixed[1]

### Fixed

 - fix(deps): update rust crate regex to 1.12.4

## [0.2.5] - 2026-03-27

Summary: Chore[1], Fixed[2]

### Fixed

 - fix(deps): update rust crate base62 to 2.2.4
 - fix: revert cargo-release PRLOG change and remove PRLOG replacements

## [0.2.4] - 2026-03-12

Summary: Chore[2], Fixed[5]

### Fixed

 - fix(deps): update rust crate regex to 1.12.3
 - fix(deps): update rust crate thiserror to 2.0.18
 - fix(deps): update rust crate serde_json to 1.0.149
 - fix(deps): update rust crate once_cell to 1.21.4
 - fix(deps): update rust crate base62 to 2.2.3

## [0.2.3] - 2025-08-09

Summary: 

[Unreleased]: https://github.com/jerus-org/link-bridge/compare/v0.2.9...HEAD
[0.2.9]: https://github.com/jerus-org/link-bridge/compare/v0.2.8...v0.2.9
[0.2.8]: https://github.com/jerus-org/link-bridge/compare/v0.2.7...v0.2.8
[0.2.7]: https://github.com/jerus-org/link-bridge/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/jerus-org/link-bridge/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/jerus-org/link-bridge/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/jerus-org/link-bridge/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/jerus-org/link-bridge/releases/tag/v0.2.3


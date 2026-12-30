# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- deps: update rust crate serde_json to v1.0.157 [security](pr [#78])
- deps: lock file maintenance(pr [#80])
- deps: update rust crate serde_json to 1.0.157(pr [#79])
- deps: lock file maintenance(pr [#81])

## [0.3.6] - 2026-12-05

### Changed

- chore-turn on the verify-signatures hard stop(pr [#77])

### Fixed

- unique short file names and no u16 overflow(pr [#75])
- config: migrate Renovate config(pr [#76])

## [0.3.5] - 2026-12-04

### Changed

- refactor-use std::time instead of chrono(pr [#69])
- docs-add CLAUDE.md for agent sessions(pr [#73])
- chore-add verify-signatures policy(pr [#74])

### Fixed

- deps: lock file maintenance(pr [#64])
- deps: lock file maintenance(pr [#65])
- deps: lock file maintenance(pr [#66])
- deps: update dependency toolkit to v8.1.1(pr [#71])
- deps: update rust crate regex to 1.13.2(pr [#70])
- deps: lock file maintenance(pr [#72])

## [0.3.4] - 2026-10-26

### Fixed

- deps: update dependency toolkit to v7.4.0(pr [#58])
- deps: lock file maintenance(pr [#56])
- deps: update rust crate base62 to 2.2.6(pr [#57])
- deps: lock file maintenance(pr [#59])
- deps: update rust crate thiserror to 2.0.21(pr [#61])
- deps: update rust crate serde_json to 1.0.154(pr [#60])
- deps: update dependency toolkit to v8(pr [#62])
- deps: lock file maintenance(pr [#63])

## [0.3.3] - 2026-08-17

### Changed

- chore-remove redundant toolkit/label job(pr [#50])

### Fixed

- deps: update dependency toolkit to v7(pr [#55])
- deps: lock file maintenance(pr [#49])
- deps: update rust crate serde_json to 1.0.151(pr [#51])
- deps: update rust crate thiserror to 2.0.20(pr [#52])
- deps: update rust crate regex to 1.13.1(pr [#54])

## [0.3.2] - 2026-06-19

### Fixed

- deps: update dependency toolkit to v6.1.4(pr [#42])
- deps: update dependency toolkit to v6.2.0(pr [#43])
- deps: update dependency toolkit to v6.3.0(pr [#47])
- deps: update rust crate chrono to 0.4.45(pr [#44])
- deps: update rust crate regex to 1.12.4(pr [#45])
- deps: update serde packages to 1.0.150(pr [#46])
- deps: update dependency toolkit to v6.4.2(pr [#48])

## [0.3.1] - 2026-03-27

### Changed

- chore-migrate CI to circleci-toolkit 6.0.0(pr [#39])

### Fixed

- deps: update rust crate base62 to 2.2.4(pr [#40])
- remove jq from tools verification(pr [#41])

## [0.3.0] - 2026-03-12

### Added

- add release-hook.sh script for automated changelog generation(pr [#22])
- BREAKING: migrate to circleci-toolkit v4.2.1(pr [#23])
- add security improvements to CI(pr [#24])

### Changed

- chore-rename CHANGELOG.md to PRLOG.md(pr [#20])
- chore-update release.toml to reference PRLOG.md instead of CHANGELOG.md(pr [#21])
- ci-migrate to 3-file pipeline model(pr [#25])
- chore-migrate to workspace structure and add compliance files(pr [#26])
- ci-bump circleci-toolkit to 4.9.6(pr [#37])

### Fixed

- deps: update rust crate base62 to 2.2.3(pr [#29])
- deps: update rust crate chrono to 0.4.44(pr [#30])
- deps: update rust crate once_cell to 1.21.4(pr [#31])
- deps: update rust crate serde_json to 1.0.149(pr [#32])
- deps: update rust crate thiserror to 2.0.18(pr [#33])
- deps: update rust crate regex to 1.12.3(pr [#34])
- ci: add release_prlog step to create workspace v* tag(pr [#35])
- revert cargo-release PRLOG change and remove PRLOG replacements(pr [#36])

## [0.2.3] - 2025-08-09

### Changed

- ♻️ refactor(redirector)-simplify file creation logic(pr [#18])
- 📝 docs(redirector)-add documentation for short_file_name method(pr [#19])

## [0.2.2] - 2025-07-25

### Added

- ✨ enhance JSON output format for registry(pr [#17])

## [0.2.1] - 2025-07-22

### Added

- ✨ add registry system to manage redirects(pr [#16])

### Changed

- 🔧 chore(release)-add release configuration file(pr [#14])
- ♻️ refactor(redirector)-update method signatures and usage(pr [#15])

## [0.2.0] - 2025-07-21

### Added

- ✨ add redirector module for URL shortening(pr [#5])

### Changed

- 📝 docs(url_path)-add module-level documentation for UrlPath utilities(pr [#8])
- 📝 docs(redirector)-enhance module documentation(pr [#9])
- 📝 docs(lib)-add comprehensive documentation for link-bridge(pr [#10])
- 📝 BREAKING: docs(README)-update badge URLs and enhance documentation(pr [#11])
- 👷 ci(circleci)-remove unnecessary parameters from save_next_version job(pr [#12])
- 👷 ci(circleci)-remove unused parameters from config(pr [#13])

### Fixed

- 🐛 tests: clean up test directory after file removal(pr [#6])
- 🐛 url_path: correct regex to include hash character(pr [#7])

## [0.1.0] - 2025-07-20

### Changed

- Create FUNDING.yml(pr [#3])
- Configure Mend Bolt for GitHub(pr [#1])
- 🌐 i18n(contributing): update spelling to en-GB in contributing guide(pr [#4])

[#3]: https://github.com/jerus-org/link-bridge/pull/3
[#1]: https://github.com/jerus-org/link-bridge/pull/1
[#4]: https://github.com/jerus-org/link-bridge/pull/4
[#5]: https://github.com/jerus-org/link-bridge/pull/5
[#6]: https://github.com/jerus-org/link-bridge/pull/6
[#7]: https://github.com/jerus-org/link-bridge/pull/7
[#8]: https://github.com/jerus-org/link-bridge/pull/8
[#9]: https://github.com/jerus-org/link-bridge/pull/9
[#10]: https://github.com/jerus-org/link-bridge/pull/10
[#11]: https://github.com/jerus-org/link-bridge/pull/11
[#12]: https://github.com/jerus-org/link-bridge/pull/12
[#13]: https://github.com/jerus-org/link-bridge/pull/13
[#14]: https://github.com/jerus-org/link-bridge/pull/14
[#15]: https://github.com/jerus-org/link-bridge/pull/15
[#16]: https://github.com/jerus-org/link-bridge/pull/16
[#17]: https://github.com/jerus-org/link-bridge/pull/17
[#18]: https://github.com/jerus-org/link-bridge/pull/18
[#19]: https://github.com/jerus-org/link-bridge/pull/19
[#20]: https://github.com/jerus-org/link-bridge/pull/20
[#21]: https://github.com/jerus-org/link-bridge/pull/21
[#22]: https://github.com/jerus-org/link-bridge/pull/22
[#23]: https://github.com/jerus-org/link-bridge/pull/23
[#24]: https://github.com/jerus-org/link-bridge/pull/24
[#25]: https://github.com/jerus-org/link-bridge/pull/25
[#26]: https://github.com/jerus-org/link-bridge/pull/26
[#29]: https://github.com/jerus-org/link-bridge/pull/29
[#30]: https://github.com/jerus-org/link-bridge/pull/30
[#31]: https://github.com/jerus-org/link-bridge/pull/31
[#32]: https://github.com/jerus-org/link-bridge/pull/32
[#33]: https://github.com/jerus-org/link-bridge/pull/33
[#34]: https://github.com/jerus-org/link-bridge/pull/34
[#35]: https://github.com/jerus-org/link-bridge/pull/35
[#36]: https://github.com/jerus-org/link-bridge/pull/36
[#37]: https://github.com/jerus-org/link-bridge/pull/37
[#39]: https://github.com/jerus-org/link-bridge/pull/39
[#40]: https://github.com/jerus-org/link-bridge/pull/40
[#41]: https://github.com/jerus-org/link-bridge/pull/41
[#42]: https://github.com/jerus-org/link-bridge/pull/42
[#43]: https://github.com/jerus-org/link-bridge/pull/43
[#47]: https://github.com/jerus-org/link-bridge/pull/47
[#44]: https://github.com/jerus-org/link-bridge/pull/44
[#45]: https://github.com/jerus-org/link-bridge/pull/45
[#46]: https://github.com/jerus-org/link-bridge/pull/46
[#48]: https://github.com/jerus-org/link-bridge/pull/48
[#50]: https://github.com/jerus-org/link-bridge/pull/50
[#55]: https://github.com/jerus-org/link-bridge/pull/55
[#49]: https://github.com/jerus-org/link-bridge/pull/49
[#51]: https://github.com/jerus-org/link-bridge/pull/51
[#52]: https://github.com/jerus-org/link-bridge/pull/52
[#54]: https://github.com/jerus-org/link-bridge/pull/54
[#58]: https://github.com/jerus-org/link-bridge/pull/58
[#56]: https://github.com/jerus-org/link-bridge/pull/56
[#57]: https://github.com/jerus-org/link-bridge/pull/57
[#59]: https://github.com/jerus-org/link-bridge/pull/59
[#61]: https://github.com/jerus-org/link-bridge/pull/61
[#60]: https://github.com/jerus-org/link-bridge/pull/60
[#62]: https://github.com/jerus-org/link-bridge/pull/62
[#63]: https://github.com/jerus-org/link-bridge/pull/63
[#64]: https://github.com/jerus-org/link-bridge/pull/64
[#65]: https://github.com/jerus-org/link-bridge/pull/65
[#66]: https://github.com/jerus-org/link-bridge/pull/66
[#69]: https://github.com/jerus-org/link-bridge/pull/69
[#71]: https://github.com/jerus-org/link-bridge/pull/71
[#70]: https://github.com/jerus-org/link-bridge/pull/70
[#73]: https://github.com/jerus-org/link-bridge/pull/73
[#74]: https://github.com/jerus-org/link-bridge/pull/74
[#72]: https://github.com/jerus-org/link-bridge/pull/72
[#75]: https://github.com/jerus-org/link-bridge/pull/75
[#76]: https://github.com/jerus-org/link-bridge/pull/76
[#77]: https://github.com/jerus-org/link-bridge/pull/77
[#78]: https://github.com/jerus-org/link-bridge/pull/78
[#80]: https://github.com/jerus-org/link-bridge/pull/80
[#79]: https://github.com/jerus-org/link-bridge/pull/79
[#81]: https://github.com/jerus-org/link-bridge/pull/81
[Unreleased]: https://github.com/jerus-org/link-bridge/compare/v0.3.6...HEAD
[0.3.6]: https://github.com/jerus-org/link-bridge/compare/v0.3.5...v0.3.6
[0.3.5]: https://github.com/jerus-org/link-bridge/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/jerus-org/link-bridge/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/jerus-org/link-bridge/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/jerus-org/link-bridge/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/jerus-org/link-bridge/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/jerus-org/link-bridge/compare/v0.2.3...v0.3.0
[0.2.3]: https://github.com/jerus-org/link-bridge/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/jerus-org/link-bridge/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/jerus-org/link-bridge/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/jerus-org/link-bridge/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/jerus-org/link-bridge/releases/tag/v0.1.0

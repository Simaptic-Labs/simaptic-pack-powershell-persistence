# Changelog

All notable changes to `simaptic-pack-powershell-persistence` are documented here, in the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. Versions follow
[semver](https://semver.org): patch for a module fix, minor for a new module or
option, major for a removed or renamed module or a removed option.

## [1.0.3]

### Fixed

- All 18 custom-generate modules still had `from empire` imports, causing `ModuleNotFoundError: No module named 'empire'` at startup. Renamed to `from simaptic`.

## [1.0.1]

### Changed

- PowerBreach `deaduser` and `resolver` build their launcher with `stagergenv2.generate_launcher` instead of instantiating the core `multi_launcher` stager template; the output is unchanged. Needed so core can rename the stager templates.

### Fixed

- PowerBreach `deaduser`, `resolver` and `eventlog` raise a clean `ModuleValidationException` when launcher generation returns `None`, instead of failing with a `TypeError`.

## [1.0.0]

### Added

- Initial release: the `powershell-persistence` modules, split from Empire core.

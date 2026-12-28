# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.1] - 2023-01-04

### Added

- Initial Release

## [0.0.2] - 2023-02-23

### Fixed

- Fixed client import for ApplePass. PR: [#4](https://github.com/PrimedigitalGlobal/applepassgenerator/pull/4)

## [0.0.4] - Unreleased

### Changed

- Pass signatures now use `asn1crypto` to cap the recorded signing time at one minute before the signing certificate expires. This can record a time earlier than the actual signing time.
- Package metadata now declares Python 3.9 or later.

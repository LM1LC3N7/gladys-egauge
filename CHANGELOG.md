# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Cover: the official logo of eGauge (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-25

### Added

- eGauge energy meters through the official local WebAPI (HTTPS): one device
  per register of type power, voltage, current, frequency or temperature,
  read every 30 seconds.
- Registers listed by the user counted by the Gladys energy monitoring as
  consumption or production (index with its 30-minute feature); `+`, `-` and
  `|` registers get a plain lifetime energy; every lifetime counter guarded
  (never 0, drops and jumps held until accepted in two clicks).
- The self-signed certificate confirmed by the user before anything is sent
  ("Trust the certificate" in two clicks, or the fingerprint typed); a
  changed certificate is never learned again by itself.
- The digest login of the WebAPI: the password never leaves Gladys.
- The identity of the meter (its serial number, a salted hash in `/data`)
  checked at every read.
- Read-only: `/api/cmd` and `/api/config` are never called.
- An account without the "View settings" right works: the meter is then
  identified by its confirmed certificate.

[Unreleased]: https://github.com/LM1LC3N7/gladys-egauge/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-egauge/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-egauge/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-egauge/releases/tag/v0.1.1

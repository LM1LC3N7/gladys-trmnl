# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-09

### Changed

- Cover: the official logo of TRMNL (with its trademark notice)

## [0.1.3] - 2026-12-04

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-10-23

### Fixed

- A container restarted soon after the API key was changed no longer shows
  "connected" from the last reading of the previous key: it waits for the
  first reading of the new one.
- When a pause asked by TRMNL ends, the status says so and gives the time of
  the next reading, instead of the end of the pause until that reading.

## [0.1.1] - 2026-10-22

### Added

- TRMNL displays through the official TRMNL account API (`/api/devices`) and
  the API key of the account: one device per display, keyed by its TRMNL id,
  with battery (%), battery voltage, Wi-Fi strength, Wi-Fi signal (dBm),
  sleep mode and sleep hours. A JavaScript port of python-trmnl (MIT).
- Optional "Turn the sleep mode on / off" push buttons, off by default:
  state read again first (same display checked), option checked again right
  before the change, confirmed only by a value read back, nothing sent after
  3.5 s, 6 commands per minute at most. Never a switch.
- Readings every refresh interval (5 min to 1 h, 15 min by default), never
  faster: Gladys reconnecting, an unchanged configuration, the Discovery and
  test buttons and a container restart add no reading.
- A key refused by TRMNL (401) is final (kept as an HMAC in `/data`, erased
  at the first success); a 403 (maybe the CDN) is retried like any error;
  429 and 5xx pause every path, 1 min to 6 h, kept across restarts and shown
  in the status. A restart right after a successful reading starts connected.
- Status and Discovery published again at every connection to Gladys; a
  device published again keeps every feature of the created one; states
  within a budget of 240 per minute.
- `LICENSE` (Apache-2.0) and `THIRD_PARTY_NOTICES.md`, copied into the image.

[Unreleased]: https://github.com/LM1LC3N7/gladys-trmnl/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-trmnl/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-trmnl/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-trmnl/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-trmnl/releases/tag/v0.1.1

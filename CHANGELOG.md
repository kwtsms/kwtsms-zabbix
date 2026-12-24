# Changelog

All notable changes to this project are documented in this file.

## [1.1.0] - 2026-12-30

### Added

- `ERR038` and the numbers that do not accept SMS from kwtSMS are shown in the action log.

### Changed

- When kwtSMS does not answer after the request was sent, the action log shows `Outcome unknown` and Zabbix does not send the alert again.
- Alert texts such as `CPU < 5` stay complete.

### Fixed

- Bug fixes.

## [1.0.0] - 2026-11-06

### Added

- kwtSMS webhook media type for Zabbix 7.0 and later.
- Test mode and HTTP proxy support.

# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- `poe lint` now also type-checks the sources with `ty`.

## [0.1.0] - 2026-12-01

First public release.

### Added

- `install()`: an idempotent pyinfra deploy function creating the system user/group, the storage
  (`/var/lib/alertmanager`) and config (`/etc/alertmanager`) directories, the alerting
  configuration, the `alertmanager` and `amtool` binaries and the systemd unit, then enabling and
  starting the service.
- `config_template`/`config_context` to render the alerting configuration from a caller-provided
  Jinja2 template, with `DEFAULT_CONFIG_TEMPLATE` as a minimal valid default.
- `service_args` to pass flags to `alertmanager`, defaulting to `DEFAULT_SERVICE_ARGS`.
- `AlertManagerVersion`, a pyinfra fact reading the installed version, so `install()` skips the
  download when it already matches.
- `uninstall()`: stops and disables the service, then removes the unit file, binaries, config and
  storage directories, user and group.
- Support for Python 3.12 to 3.15, managing `linux-amd64` hosts.

[Unreleased]: https://github.com/techcode-io/pyinfra-alertmanager/compare/0.1.0...HEAD
[0.1.0]: https://github.com/techcode-io/pyinfra-alertmanager/releases/tag/0.1.0

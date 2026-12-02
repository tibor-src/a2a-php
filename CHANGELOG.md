# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [0.1.1] - 2026-12-02

### Added
- PHP 8.6 as a required GitHub Actions version for Formats, Tests, and the official A2A TCK (no allow-failure). PHP 8.5 remains supported; the Composer constraint stays `^8.5.0`.
- Pest mutation testing (`pestphp/pest-plugin-mutate`) on covered source, with a Formats CI job (PHP 8.5) and `composer test:mutate`. Threshold is 50% (local score was ~55%); chasing a higher floor is not cheap because most untested mutants are optional DTO `toArray` keys.

### Changed
- Development dependency `guzzlehttp/guzzle` from `^7.9` to `^8.6` (require-dev only; used by the example TCK server and tests). Dependabot PR #6 was already green on Formats, Tests, and TCK.
- GitHub Actions: `astral-sh/setup-uv` v6 → v7, `actions/setup-python` v5 → v7, `actions/upload-artifact` v4 → v7.
- Composer updates within existing semver constraints (Pint, PHPStan, Rector, Pest plugins, php-http/discovery, and other direct/transitive stables).

### Tests
- Subscribe loops now have an explicit test that an inactive `isActive` callback returns immediately instead of holding a worker until `subscribeTimeoutSeconds` (the 20 Nov TCK concurrent-stream fix).

### Notes
- A2A specification remains **v1.0.1** (protocol `1.0`). Latest stable GitHub Release of `a2aproject/A2A` is still v1.0.1 (28 May 2026). The `v1.1.0-rc` tag is not a stable release and was not implemented.

## [0.1.0] - 2026-11-20

### Added
- First public release of the A2A PHP SDK targeting specification **v1.0.1** (protocol version `1.0`).
- Client and server for JSON-RPC 2.0 and HTTP+JSON/REST, including streaming (SSE), push notification configs, and Agent Card discovery.
- Pest, PHPStan max, Pint, Rector, and GitHub Actions including an official TCK job.

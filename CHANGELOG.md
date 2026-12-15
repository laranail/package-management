# Changelog

All notable changes to `laranail/package-management` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-15

### Changed -- `laravel/framework` floor raised to 13.46

- `laravel/framework` now requires `^13.46`. Releases from 13.0.0 to 13.45.x are named by security
  advisories published on 2026-11-17, 2026-11-24, 2026-12-02 and 2026-12-09, and Composer's security
  blocking refuses them, so no installation could resolve to them anyway; the constraint now says so.

### Changed

- The migration creates its tables only when they are missing, so running it twice, or on a database that
  already has them, is safe. File names are unchanged, so nothing runs again.
### Added

- **Views also answer to the canonical `laranail/package-management::` namespace**, over the same
  files as `laranail-package-management::`, which keeps working. The extensions UI renders through
  the canonical name.
- **`NamingConventionTest`** reads the command and view registries of the booted application
  through package-tools' `AssertsRegisteredNames`.

### Changed

- **A guard now keeps literal credentials out of the tests**, and every generated credential's
  purpose a single word. `NoLiteralCredentialsTest` runs package-tools' `AssertsNoLiteralCredentials`
  over `tests/` and `database/factories/`, so secret scanning has nothing to report. Requires
  `laranail/package-tools ^0.1.10`.
- `laravel/framework ^13.0` is now declared in `require`. `src/` uses `Vite` from `Illuminate\Foundation`, which no `illuminate/*` component ships, so the dependency only arrived through the host application.
- **Requires `laranail/console ^0.1.5` and `laranail/package-tools ^0.1.3`**, the first releases
  with deprecated command aliases and the dual view namespace this package now relies on.
- **`docs/architecture.md` names `laranail::package-scaffolder.new`** as the command that generates
  an artifact. It said `make:artifact`, which `laranail/package-scaffolder` now keeps only as a
  deprecated alias that prints a warning.

### Deprecated

- **The nine `package-management:<verb>` command aliases** (`list`, `enable`, `disable`, `discover`,
  `cache`, `install`, `remove`, `update`, `install-from`). Each is a bare name in Artisan's flat
  command registry. They still run the same command, and now print one line naming the
  `laranail::package-management.<verb>` replacement before anything else. Removal no earlier than
  the next minor after 0.1.

### Fixed

- The README sent vulnerability reports to `opensource@simtabi.com`, the community inbox. It now names
  `security@simtabi.com`, the dedicated disclosure address.

## [0.1.0] - 2026-07-11

Initial public release.

[Unreleased]: https://github.com/laranail/package-management/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/laranail/package-management/compare/v0.1.0...v0.2.0

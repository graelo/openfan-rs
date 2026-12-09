# Changelog

All notable changes to the OpenFAN Controller project will be documented in
this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Manpages for the `openfand` and `openfanctl` binaries.
- `.cargo/config.toml` denying cargo build warnings locally, matching the
  `CARGO_BUILD_WARNINGS=deny` default of the CI toolchain setup.
- Makefile targets for local formatting, linting, testing, auditing, coverage,
  and documentation checks.

### Changed

- Make the Makefile the canonical local verification workflow while retaining
  OpenFAN's workspace, release, and Docker targets.
- Move user-facing project documentation to `README.md` instead of duplicating
  the overview in `openfan-core/src/lib.rs`.
- Document the development and manpage workflows in `README.md` and
  `CONTRIBUTING.md`.
- Switch CI Rust toolchain installation from `dtolnay/rust-toolchain` to
  `actions-rust-lang/setup-rust-toolchain` (v2.0.0), drop the now-unneeded
  `.github/zizmor.yml` superfluous-action ignores, and update the
  `.github/poutine.yml` skip list accordingly (GitHub Actions playbook v1.9).
- Call same-repository reusable workflows with the `$/.github/...`
  self-repository syntax introduced in the playbook v1.8.
- Move the test-only `axum` dependency of `openfanctl` to dev-dependencies,
  where the stricter `cargo::unused_dependencies` analysis of the
  `actions-rust-lang/setup-rust-toolchain`-based builds expects it.

### Removed

- Unused dependencies that trip the `cargo::unused_dependencies` lint on
  beta and nightly toolchains: `rand` from `openfanctl`, `tokio-test` from
  `openfand`, and the deprecated `serde_yaml` from `openfand`,
  `openfan-core` dev-dependencies, and the workspace.

### Security

- Update `url` to 2.5.9 in `Cargo.lock`, fixing RUSTSEC-2026-0592: a stack
  overflow in `Url::origin()` on nested `blob:` URLs, reachable in this
  workspace through `reqwest` and `tower-http`.
- Update `serde_json` to 1.0.157 in `Cargo.lock`, fixing RUSTSEC-2026-0649
  (deserializing `RawValue` from a `Map` skips JSON validation),
  RUSTSEC-2026-0650 (stack overflow when parsing deeply nested untrusted
  input), and RUSTSEC-2026-0659 (undefined behavior deserializing `bool`
  map keys with non-ASCII JSON keys). Also update the yanked
  `pin-project-lite` to 0.2.19.

## [0.2.0] (2026-01-04)

### Added

- **Makefile**: Convenience commands for building, testing, and Docker
    operations
  - `make docker` automatically extracts version from Cargo.toml and builds
    Docker image
  - `make docker-multiplatform` for multi-architecture builds (amd64/arm64)
  - `make build`, `make test`, `make clean` for standard Rust operations
- **CONTRIBUTING.md**: Developer onboarding documentation with development
    setup, testing guide, commit conventions, and PR process
- Added specific error variants for better error handling: `ZoneNotFound`,
  `CurveNotFound`, `CfmMappingNotFound`
- **Device reconnection support**: Automatic reconnection when hardware
  disconnects (USB unplug, power cycle)
  - Configurable exponential backoff retry strategy via `[reconnect]` section
    in config.toml
  - Automatic PWM state restoration after successful reconnection
  - Background heartbeat monitoring for connection health
  - New error variants: `DeviceDisconnected`, `Reconnecting`,
    `ReconnectionFailed`
  - Enhanced `/api/v0/info` endpoint with connection status fields
  - New `POST /api/v0/reconnect` endpoint for manual reconnection
  - HTTP 503 status for operations during disconnect/reconnection
- **Custom board support**: Added `Custom` board type for DIY/modified USB
  boards
  - Use `--board custom:N` where N is fan count (1-16)
  - Use `--device /dev/ttyACM0` to specify the serial device directly
  - Enables extensibility for community-built hardware
- **Multi-controller support**: Manage multiple fan controllers simultaneously
  - Configure multiple controllers via `[[controllers]]` array in config.toml
  - CLI `--controller` (`-c`) flag for controller-specific commands
  - New `openfanctl controllers` command to list all controllers
  - New `openfanctl controller info <id>` and `controller reconnect <id>`
    subcommands
  - Zones now support cross-controller fan grouping with `controller:fan_id`
    format
  - New API endpoints: `/api/v0/controllers`, `/api/v0/controller/{id}/info`,
    `/api/v0/controller/{id}/reconnect`
  - Backward compatible: single-controller setups work unchanged
- **Code quality improvements**:
  - `BoardType` enum now uses serde with string format (`"standard"`,
    `"custom:4"`)
  - Builder pattern for `ControllerEntry` construction
  - Removed duplicate type definitions across crates
  - Enhanced async method documentation with proper imperative mood
  - Minimized imports in openfanctl for better maintainability
  - Improved test coverage (183 integration tests, 75.21% code coverage)
    - Added integration tests for edge cases in fan handlers (non-numeric IDs,
      missing controllers, PWM clamping)
    - Added error conversion and Display trait tests in openfan-core
  - Version strings now use `env!("CARGO_PKG_VERSION")` for consistency
    - Replaced hardcoded version strings in production code
    - Test fixtures also use CARGO_PKG_VERSION with "-test" suffix for mock
      server
- **Module rename**: Renamed `openfand/src/hardware/` to
    `openfand/src/controllers/` for better alignment with multi-controller
    architecture
- **Docker version automation**:
  - Dockerfile now extracts version from Cargo.toml instead of hardcoding
  - docker-compose.yml passes VERSION build arg automatically
  - Docker image labels include accurate version metadata

### Changed

- **Configuration format**: Replaced `config.yaml` with `config.toml` for all
  deployments
- **Simplified configuration**: Removed `[hardware]` section from static config
  - hardware is now auto-detected via USB VID/PID
- **Config structure**: Static config now only contains `server` settings and
  `data_dir` path
- Removed `Sync` bound from `SerialTransport` trait for better flexibility with
  async mock implementations
- Updated all deployment files (Dockerfile, docker-compose.yml, systemd
  service, install scripts) to use `config.toml`

### Removed

- **OpenFAN Micro placeholder**: Removed incorrect USB serial assumptions for
  OpenFAN Micro board (it uses WiFi, not USB serial)

### Fixed

- Integration tests now run correctly in CI environment
- Removed random failure simulation from test utilities that was causing flaky
  CI tests
- **CI coverage workflow**: Fixed `cargo-tarpaulin` execution by adding
  `--skip-clean` flag (tarpaulin 0.35.0 cleans by default, breaking E2E tests)

## [0.1.0] - 2024-12-31

### Added

- Initial release of OpenFAN Controller
- REST API server (`openfand`) with 16 endpoints
- CLI tool (`openfanctl`) with comprehensive subcommands
- Support for OpenFAN Standard (10-fan controller)
- Fan control via PWM (0-100%) or RPM target (500-9000) modes
- Profile management (save and apply fan configurations)
- Alias management (human-readable fan names)
- Zone management (group fans for coordinated control)
- Thermal curves (temperature-to-PWM mappings with linear interpolation)
- CFM mappings (display airflow estimates based on fan specs)
- Auto-detection of hardware via USB VID/PID
- Mock mode for testing without hardware
- Docker support with multi-arch builds (amd64/arm64)
- XDG-compliant configuration system
- Systemd service integration
- Shell completion for bash/zsh/fish
- 168 tests with comprehensive coverage
- Comprehensive documentation (README, TUTORIAL, architecture docs)

### Board Support

- OpenFAN Standard: 10 fans, USB VID 0x2E8A, PID 0x000A
- Custom boards: 1-16 fans, user-defined USB identifiers (use `--board
  custom:N`)

### API Endpoints

- `/api/v0/info` - Server and board information
- `/api/v0/fan/status` - Fan status (RPM and PWM)
- `/api/v0/fan/{id}/pwm` - Set fan PWM
- `/api/v0/fan/{id}/rpm` - Set fan RPM target
- `/api/v0/profiles/*` - Profile CRUD operations
- `/api/v0/alias/*` - Alias CRUD operations
- `/api/v0/zones/*` - Zone CRUD operations
- `/api/v0/curves/*` - Thermal curve CRUD operations
- `/api/v0/cfm/*` - CFM mapping CRUD operations

### Configuration

- Static config: `~/.config/openfan/config.toml` (XDG) or
  `/etc/openfan/config.toml` (system)
- Mutable data: `~/.local/share/openfan/` (XDG) or `/var/lib/openfan/` (system)
- Separate files for aliases, profiles, zones, thermal curves, and CFM mappings

## [0.0.1] - 2024-10-08

### Added

- Initial project setup with workspace structure
- Basic serial communication with hardware
- Simple fan control (PWM only)
- Basic REST API endpoints

---

[Unreleased]: https://github.com/graelo/openfan-rs/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/graelo/openfan-rs/releases/tag/v0.2.0
[0.1.0]: https://github.com/graelo/openfan-rs/releases/tag/v0.1.0
[0.0.1]: https://github.com/graelo/openfan-rs/releases/tag/v0.0.1

# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Version 1 is [MiTechoRentable](https://github.com/anidroid1184/Hackaton), the project of team RootWave at the TINKU Hackathon 2026. Each version links to the code as it was at that point.

## [Unreleased]

### Changed

- The README is now in English.

### Security

- Automatic checks on every change: commit messages, versions, secrets, packages with known vulnerabilities and code analysis.

## [2.0.0] - 2027-01-01

### Added

- Simulation of 212 solar plants minute by minute: sun, clouds, panels, inverters and faults.
- 3D view of each plant, and I-V curve of each string.
- Detector that finds six kinds of faults from the readings alone.
- Alerts sorted by the money lost, and contracts with their end-of-month projection.
- Tests of the simulation, and publication with GitHub Actions.

[Unreleased]: https://github.com/anidroid1184/mediodia/compare/dc46f91d3038...HEAD
[2.0.0]: https://github.com/anidroid1184/mediodia/tree/dc46f91d3038bd6e6e8804978ea975e3bdc82afa

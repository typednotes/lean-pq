# Changelog

All notable changes to this project are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Earlier releases (v0.1.0 and before) are described by their git tags.

## [Unreleased]

### Added

- Root `run.sh` menu for building, testing and running the PostgreSQL example.

### Changed

- `autoImplicit` is back to Lean's default (on): it automates implicit binders,
  which are still fully checked, so it is not a weakening (agents-md standard v4).
  Warnings still fail the build (`lake build --wfail`).

## [0.1.1] — 2026-11-17

No change to the library's API or behaviour.

### Changed

- CI runs on pushes to `main` and on pull requests targeting `main` (instead of every push).
- The package is built with `autoImplicit` and `relaxedAutoImplicit` off, and CI builds with
  `--wfail`, so warnings (including `sorry`) fail the build.
- Agent instructions (`AGENTS.md`, `CLAUDE.md`) follow the agents-md standard v3.

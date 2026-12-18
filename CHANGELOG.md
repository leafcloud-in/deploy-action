# Changelog

All notable changes to this action are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-15

### Added

- Composite GitHub Action for the `build` job of the generated LeafCloud three-job workflow (`start` / `build` / `deploy`).
- Installs `leaf` with an installer pinned by SHA-256, and exposes the GitHub Actions cache runtime.
- Runs `leaf ci build` to build the app image into an OCI archive, and uploads the archive as an artifact retained for 1 day.
- Inputs for the app, its folder, Dockerfile and build context, the run folder, the archive path, and the artifact name.

# Changelog

All notable changes to this project will be documented in this file.

## [2.0.0] - 2026-12-23

### Changed

- The major version follows the Blackcube 2.0.0 packages.

### Fixed

- `blackcube:assets/init` sets `typescript` `7.1.0-beta` (exact) and `ts-loader` `^10.0.0-beta.2`, the first
  `ts-loader` built on the TypeScript 7.1 API; `ts-node` is no longer added and is removed from an existing
  `package.json`: its peer range refuses a TypeScript prerelease, and `webpack-cli` imports `webpack.config.mts` through
  Node's type stripping.

## [1.1.0] - 2026-12-02

## [1.0.0] - 2026-10-25

Initial release.

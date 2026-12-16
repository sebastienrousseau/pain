# Changelog

Notable changes to `pain`. Earlier releases are described on
the [GitHub releases page](https://github.com/sebastienrousseau/pain/releases).

## [0.0.3] - Unreleased

### Changed

- **Shared CI pinned by commit SHA**: the `sebastienrousseau/pipelines`
  workflows are called at the v0.0.6 commit instead of `@main`, so a
  push to pipelines no longer changes this repository's CI without
  review; Dependabot moves the pin.
- **Breaking: the MSRV is now Rust 1.89.0** (was 1.66.1), one floor
  shared with the maintainer's other Rust crates. `rust-version` in
  `Cargo.toml` is the only place pain states it.

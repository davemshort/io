# Changelog

## 0.3.0 (unreleased)

- Add `io install-engine` for verified first-time Installomator setup.

## 0.2.0

- Remove the standalone outdated report and its vendor-specific lookups.
- Add forced reinstalls for one or more Installomator catalog labels.
- Add Bash and Zsh completions.
- Allow temporary app exclusions in bulk updates.
- Keep registry and installed-app columns aligned for long labels.

## 0.1.0

- Support installing multiple labels in one command with prevalidation and an outcome summary.
- Add read-only outdated checks for registered applications with supported stable release sources.
- Add Homebrew cask replacement with interactive confirmation, explicit label mappings, and bulk exclusions.
- Support selected cask batches and preview Homebrew's declared uninstall actions.
- Add stable Installomator upgrades with package checksum, notarization, and signer verification.
- Add a Zsh frontend for catalog search, application registration and deployment through Installomator.
- Add installation and removal scripts, environment diagnostics, and fixture-based tests.

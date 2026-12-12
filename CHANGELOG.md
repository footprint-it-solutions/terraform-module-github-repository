# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

Use this section to track upcoming changes, to let people see what changes they might expect in
upcoming releases.

At release time, move the entries from here to a new release section.

## [1.6.0] - 2026-12-12

### Changed

- Manage Pages and vulnerability alerts with their dedicated resources instead of deprecated `github_repository` arguments; keep the existing module inputs and omit the resources for archived repositories.

## [1.5.0] - 2026-12-08

### Changed

- Split review requirements into a separate ruleset and exempt repository administrators from those requirements, while retaining the pull request and branch safeguards in the `Main` ruleset.

## [1.4.2] - 2026-03-10

### Fixed

- Corrected typo in `merge_queue_grouping_strategy` default value (from `ALLGAIN` to `ALLGREEN`).

### Removed

- Removed deprecated `ignore_vulnerability_alerts_during_read` variable and argument.

## [1.4.1] - 2026-03-10

### Fixed

- Automatically disable `vulnerability_alerts` for archived repositories to prevent recurring Terraform plan drift.

## [1.4.0] - 2026-03-10

### Added

- Added support for GitHub Merge Queue options in the repository ruleset, with new variables for customisation.

### Changed

- Re-ordered attributes and blocks in `rulesets.tf` alphabetically for consistency with organisational coding standards.

## [1.3.1] - 2026-02-26

### Removed

- Removed deprecated `has_downloads` argument from `github_repository` resource and module variables.

## [1.3.0] - 2026-02-25

### Added

- Added `repository_admin_bypass_mode` variable to allow customising bypass mode for repository administrators in rulesets.
- Add Terraform ruleset.

## [1.2.0] - 2026-01-09

- Added support for additional bypass actors

### Fixes

### Changes

### Removals

## [1.1.1] - 2025-12-19

### Fixed

- Remove update = true, which was blocking all PR merges

## [1.1.0] - 2025-12-05

### Added

- Added default ruleset for repos

## [1.0.0] - 2025-11-23

### Added

- Initial release

### Changed

### Fixed

### Removed

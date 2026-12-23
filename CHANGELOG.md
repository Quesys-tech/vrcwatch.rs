# Changelog

All notable changes to this project will be documented in this file.

## [0.10.1] - 2026-12-23

### 🔧 Dependencies

- *(deps)* Bump clap from 4.6.9 to 4.6.10
- *(deps)* Bump taiki-e/install-action in /.github/workflows
- *(deps)* Bump release-plz/action in /.github/workflows
- *(deps)* Bump serde from 1.0.229 to 1.0.230
- *(deps)* Update rust dependencies



## [0.10.0] - 2026-11-28

### 🚀 Features

- Improve guidance for SteamVR executable path mismatches

### 🔧 Dependencies

- *(deps)* Bump taiki-e/install-action in /.github/workflows
- *(deps)* Bump clap from 4.6.7 to 4.6.9

### ⚙️ Miscellaneous Tasks

- Run release preparation on workflow dispatch



## [0.9.1] - 2026-11-21

### 🔧 Dependencies

- *(deps)* Bump taiki-e/install-action in /.github/workflows
- *(deps)* Bump taiki-e/create-gh-release-action in /.github/workflows
- *(deps)* Bump release-plz/action in /.github/workflows

### ⚙️ Miscellaneous Tasks

- *(release)* Update release preparation workflow and changelog configuration



## [0.9.0] - 2026-11-02

### 🚀 Features

- Add update check feature with GitHub releases

### 🔧 Dependencies

- *(deps)* Bump tokio from 1.53.3 to 1.54.1
- *(deps)* Bump Swatinem/rust-cache in /.github/workflows
- *(deps)* Bump taiki-e/install-action in /.github/workflows

## [0.8.3] - 2026-10-25

### 🔧 Dependencies

- *(deps)* Bump taiki-e/install-action in /.github/workflows
- *(deps)* Bump serde_json from 1.0.151 to 1.0.154
- *(deps)* Bump tokio from 1.53.2 to 1.53.3

## [0.8.2] - 2026-10-11

### 🔧 Dependencies

- *(deps)* Bump tokio from 1.53.1 to 1.53.2
- *(deps)* Bump clap from 4.6.6 to 4.6.7

### ⚙️ Miscellaneous Tasks

- *(release)* Add step to prepare release PR body from CHANGELOG.md

## [0.8.1] - 2026-09-26

### 🔧 Dependencies

- *(deps)* Bump taiki-e/install-action in /.github/workflows
- *(deps)* Bump orhun/git-cliff-action in /.github/workflows
- *(deps)* Bump dirs from 6.0.0 to 7.0.0
- *(deps)* Bump orhun/git-cliff-action in /.github/workflows

## [0.8.0] - 2026-09-02

### 🚀 Features

- Add status check for registered executable path in SteamVR

### 🔧 Dependencies

- *(deps)* Bump clap from 4.6.4 to 4.6.6
- *(deps)* Bump Swatinem/rust-cache in /.github/workflows
- *(deps)* Bump taiki-e/install-action in /.github/workflows

## [0.7.0] - 2026-07-24

### 🚀 Features

- Save logs into files
- *(logging)* Enhance logging setup with JSON format and adjustable log levels

### 🐛 Bug Fixes

- *(workflow)* Add condition for pull request to prevent unintended loop
- *(ci)* Show clippy result using reviewdog

### 🔧 Dependencies

- *(deps)* Bump taiki-e/install-action in /.github/workflows
- *(deps)* Bump serde from 1.0.228 to 1.0.229
- *(deps)* Bump serde_json from 1.0.150 to 1.0.151
- *(deps)* Bump clap from 4.6.1 to 4.6.4
- *(deps)* Bump actions/checkout in /.github/workflows
- *(deps)* Bump tokio from 1.52.3 to 1.53.1

## [0.6.0] - 2026-07-03

### 🚀 Features

- Add commands for checking installation and managing VRCWatch in SteamVR
- Add option to register manifest for VRCWatch in SteamVR
- Command to add to SteamVR auto start
- Automatic launch on steam vr start up

### 🐛 Bug Fixes

- Change manifest installation mode
- Wrap generated app in a SteamVR manifest
- Demo mode is now working
- Openvr manifest
- Restore version flag and add test
- Improve installation messages for VRCWatch in SteamVR
- *(ci)* Strip leading `v` from git-cliff output
- *(release)* Use bash for  ease of maintenance
- *(release)* Replace cargo update with cargo check in release workflow

### 💼 Other

- Add OpenVR

### 📚 Documentation

- Update README to include SteamVR auto-launch options
- Update README to clarify SteamVR status check command

### 🚜 Refactor

- Command parser and arguments for new options
- Separate watch driving codes into run_watch.rs
- Rename ovr_install to ovr_manifest
- Print status in ovr_manifest crate

### 🔧 Dependencies

- *(deps)* Bump tokio from 1.52.1 to 1.52.3
- *(deps)* Bump taiki-e/install-action in /.github/workflows
- *(deps)* Bump taiki-e/install-action in /.github/workflows
- *(deps)* Bump actions/checkout in /.github/workflows
- *(deps)* Bump chrono from 0.4.44 to 0.4.45
- *(deps)* Bump actions/checkout in /.github/workflows

### ⚙️ Miscellaneous Tasks

- Categorize security commits in changelog configuration
- Remove changelog update on pr
- Use cargo-edit in release workflow

### 🛡️ Security

- Pin github actions
- Remove automatic update to prevent supply-chain attack

## [0.5.1] - 2026-04-25

### 🔧 Dependencies

- *(deps)* Bump bytes in the cargo group across 1 directory
- *(deps)* Bump time in the cargo group across 1 directory
- *(deps)* Bump clap from 4.5.55 to 4.5.57
- *(deps)* Bump tokio from 1.49.0 to 1.50.0
- *(deps)* Bump pracstro from 1.1.0 to 1.1.1
- *(deps)* Bump clap from 4.5.58 to 4.6.0
- *(deps)* Bump tracing-subscriber from 0.3.22 to 0.3.23
- *(deps)* Bump chrono from 0.4.43 to 0.4.44
- *(deps)* Bump tokio from 1.50.0 to 1.51.1
- *(deps)* Bump tokio from 1.51.1 to 1.52.1
- *(deps)* Bump clap from 4.6.0 to 4.6.1

## [0.5.0] - 2026-01-28

### 🚀 Features

- *(ci)* Provide linux x86_64 build

### 🐛 Bug Fixes

- Use cross-platform signal handling
- Simplify return statement in calc_moon_phase function

### 📚 Documentation

- Update system requirements to include Linux support

### ⚙️ Miscellaneous Tasks

- *(ci)* Enable multi-platform builds for CI workflow

## [0.4.6] - 2026-01-24

### 🔧 Dependencies

- *(deps)* Remove moon-phase crate and replace with pracstro
- *(deps)* Remove moon-phase crate and replace functionality with pracstro
- *(deps)* Remove moon-phase crate and update tests for moon phase calculation
- *(deps)* Update dependencies

## [0.4.5] - 2025-12-25

### 🐛 Bug Fixes

- *(ci)* Add deno before running deno script
- *(ci)* Change runner from ubuntu to windows for release preparation
- *(ci)* Update release workflow to handle pull requests correctly
- *(ci)* Remove unnecessary pull request branch specification in release workflow

### 🔧 Dependencies

- *(deps)* Bump tomlkit from 0.13.2 to 0.13.3
- *(deps)* Bump clap from 4.5.47 to 4.5.48
- *(deps)* Bump stefanzweifel/git-auto-commit-action
- *(deps)* Bump astral-sh/setup-uv from 6 to 7 in /.github/workflows
- *(deps)* Bump tokio from 1.47.1 to 1.48.0
- *(deps)* Bump clap from 4.5.48 to 4.5.49
- *(deps)* Bump clap from 4.5.50 to 4.5.51
- *(deps)* Bump actions/checkout from 5 to 6 in /.github/workflows
- *(deps)* Bump clap from 4.5.51 to 4.5.53
- *(deps)* Bump tracing-subscriber from 0.3.20 to 0.3.22
- *(deps)* Bump tracing from 0.1.41 to 0.1.43
- *(deps)* Bump peter-evans/create-pull-request in /.github/workflows
- *(deps)* Bump tracing from 0.1.43 to 0.1.44

### ⚙️ Miscellaneous Tasks

- Manage python dependency by uv
- Remove python dependencies
- Add deno bumper script
- *(dependabot)* Remove unused uv package ecosystem configuration

## [0.4.4] - 2025-09-13

### 🔧 Dependencies

- *(deps)* Bump slab from 0.4.10 to 0.4.11 in the cargo group
- *(deps)* Bump clap from 4.5.44 to 4.5.45
- *(deps)* Bump tracing-subscriber in the cargo group
- *(deps)* Bump clap from 4.5.45 to 4.5.47
- *(deps)* Bump chrono from 0.4.41 to 0.4.42

### ⚙️ Miscellaneous Tasks

- Change release commit parser

## [0.4.3] - 2025-08-12

### 💼 Other

- *(deps)* Bump tokio from 1.46.1 to 1.47.0

### 🔧 Dependencies

- *(deps)* Bump tokio from 1.47.0 to 1.47.1
- *(deps)* Bump clap from 4.5.41 to 4.5.42
- *(deps)* Bump actions/checkout from 4 to 5 in /.github/workflows
- *(deps)* Bump clap from 4.5.42 to 4.5.43

## [0.4.2] - 2025-07-15

### 💼 Other

- *(deps)* Bump stefanzweifel/git-auto-commit-action
- *(deps)* Bump tokio from 1.45.1 to 1.46.1
- *(deps)* Bump clap from 4.5.40 to 4.5.41

### ⚙️ Miscellaneous Tasks

- Include dependency updates in the release

## [0.4.1] - 2025-06-15

### 🐛 Bug Fixes

- *(ci)* Potential fix for code scanning alert no. 1: Workflow does not contain permissions
- *(ci)* Potential fix for code scanning alert no. 2: Workflow does not contain permissions
- Clippy::single_component_path_imports
- *(ci)* Include Cargo.lock in release preparation paths

### 💼 Other

- *(deps)* Bump clap from 4.5.39 to 4.5.40

## [0.4.0] - 2025-06-13

### 🚀 Features

- [**breaking**] Debug mode replaced verbose mode
- Add debug logging for before and after tick via osc

### 🐛 Bug Fixes

- Update debug logging message to reflect mode change
- *(ci)* Fix git-cliff config

### 💼 Other

- *(deps)* Bump clap from 4.5.36 to 4.5.37
- *(deps)* Bump astral-sh/setup-uv from 5 to 6 in /.github/workflows
- *(deps)* Bump chrono from 0.4.40 to 0.4.41
- *(deps)* Bump tokio from 1.44.2 to 1.45.0
- *(deps)* Bump clap from 4.5.37 to 4.5.38
- *(deps)* Add tracing, tracing_subscriber
- *(deps)* Bump tokio from 1.45.0 to 1.45.1
- *(deps)* Bump clap from 4.5.38 to 4.5.39

### 📚 Documentation

- Cli options updated with debug mode and demo mode

### 🚜 Refactor

- Remove verbose mode and integrate tracing for logging
- Enhance error handling and logging in time update functions

## [0.3.4] - 2025-04-14

### 🐛 Bug Fixes

- *(ci)* Avoid overwriting the changelog on release PRs

### 💼 Other

- *(deps)* Bump tokio from 1.44.1 to 1.44.2
- *(deps)* Bump clap from 4.5.35 to 4.5.36

### ⚙️ Miscellaneous Tasks

- *(changelog)* Update on pull requests

## [0.3.3] - 2025-04-06

### ⚙️ Miscellaneous Tasks

- Bump cargo.toml automatically
- Remove tag trigger from changelog generation
- Fix uploading rust binary workflow
- Update version in Cargo.lock alongside Cargo.toml
- Fix typo in script path for release preparation

## [0.3.2] - 2025-04-05

### 🐛 Bug Fixes

- *(release)* Update binary name to include branch name
- Moon phase is not working

### 💼 Other

- *(deps)* Bump clap from 4.5.32 to 4.5.34
- *(deps)* Bump clap from 4.5.34 to 4.5.35
- *(deps)* Skip changelog generation for build dependencies

### ⚙️ Miscellaneous Tasks

- *(release)* Simplify branch in release candidate
- Add clippy check
- Install sarif-fmt

## [0.3.1] - 2025-03-25

### 💼 Other

- *(deps)* Bump rosc from 0.11.3 to 0.11.4

## [0.3.0] - 2025-03-21

### 🚀 Features

- Add OSC address validation with tests

### 🐛 Bug Fixes

- Bump version in cargo.toml

### 💼 Other

- *(deps)* Bump orhun/git-cliff-action in /.github/workflows

### 🚜 Refactor

- Move OscSender implementation to a separate module
- Abstraction of OSC message sending

### 🔧 Dependencies

- *(deps)* Cargo update

### ⚙️ Miscellaneous Tasks

- Update changelog workflow to trigger on release
- Add release preparation action to release automatically
- Git-cliff-action puts new changelog
- Fix release preparation branch
- Fix release preparation branch

## [0.2.0] - 2025-03-14

### 🚀 Features

- Send lunar phase

### 💼 Other

- *(deps)* Bump clap from 4.5.31 to 4.5.32
- *(deps)* Bump tokio from 1.44.0 to 1.44.1
- *(deps)* Bump rosc from 0.11.2 to 0.11.3
- Add moon-phase

### 📚 Documentation

- Add demo movie on README
- Add unofficial watch compatibility
- *(changelog)* Update CHANGELOG.md

### 🚜 Refactor

- Simplify time sending logic

### ⚙️ Miscellaneous Tasks

- Use Swatinem/rust-cache to cache dependencies
- Generate changelog by git-cliff
- Fix endless changelog update
- Fix git-cliff sorting order to ignore chore(changelog)

## [0.1.1] - 2025-03-09

### 💼 Other

- Version 0.1.0 -> 0.1.1
- Update dependencies

### 📚 Documentation

- Changelog for v0.1.1

### ⚙️ Miscellaneous Tasks

- Fix compilation platform for release

## [0.1.0] - 2025-03-09

### 🐛 Bug Fixes

- Hard-coded port number
- Use SocketAddrV4 for binding UDP socket
- Update issue templates for better clarity in Japanese

### 💼 Other

- Basic implementation
- Unused debug code
- Verbose logging for current time in CLI
- Readme
- Readme
- Build and unit test
- Dependabot settings
- Tokio for async
- Sleep with async/await
- Function `tick` to `tick_clock` for clarity
- *(deps)* Bump rosc from 0.10.1 to 0.11.1
- Rename demo mode to clarify the meaning
- Helps for options
- Rename functions
- Transfer ownership of the inputs
- Sigint handler
- Send osc message continuously on demo mode
- Exit message if Ctrl-C is pressed
- Code
- Contributing

### 📚 Documentation

- Update README
- Add system requirements to README
- Change authors
- Add changelog
- Add changelog for version 0.1.0

### ⚙️ Miscellaneous Tasks

- Clean up comments on dependabot.yml
- Add GitHub Actions updates to dependabot.yml
- Add issue templates
- Update Cargo.toml with license, description, and publish settings
- Add release workflow

<!-- generated by git-cliff -->

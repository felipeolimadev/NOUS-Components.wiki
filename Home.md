# NOUS Components

An independent Android Compose library in the `com.felipeserver.nous.designsystem` namespace. Consumers own state, labels, callbacks, navigation, and persistence.

## Component catalog

- [NousToolbarActionGroup](NousToolbarActionGroup): independent actions on a shared surface; the current implementation uses Material 3 and has documented layout limitations.
- [NousDropdownMenu](NousDropdownMenu): a menu with a `ColumnScope` slot and optional reduced transparency.
- [NousOptionSurface](NousOptionSurface): a selectable surface with standard and compact variants.
- [NousCard](NousCard): a bordered content surface that fills the available width.
- [NousPrimaryButton](NousPrimaryButton): a primary action with a `RowScope` slot.

## Usage

Wrap content in `NousTheme { ... }` to apply light and dark tokens. In a project that includes the module, declare `implementation(project(":designsystem"))`; no published Maven coordinates were verified during this update. The library declares `minSdk = 31`, `compileSdk = 37`, and Java 11 compatibility. The `:sample` module contains separate fixtures.

See [dependencies, declared versions, and licenses](Dependencies-and-Licenses) and the [existing usage guide (Portuguese)](Como-usar).

## Repository

[NOUS-Components](https://github.com/felipeolimadev/NOUS-Components) · [Library source](https://github.com/felipeolimadev/NOUS-Components/tree/main/designsystem).

**Preparation status (December 4, 2026):** the GitHub API returned `isPrivate: false`. Publication is paused because the task requires a private destination. These pages remain in a local wiki clone for review; repository visibility has not been changed.


## Source and verification

Checked against `main`, commit `555c53df9a04cbaf9f250e7bacc81fa2ed646d6a`. Examples were reviewed statically; no build or visual test was run during this documentation-only update.

[Index](Home) · [Dependencies and licenses](Dependencies-and-Licenses)

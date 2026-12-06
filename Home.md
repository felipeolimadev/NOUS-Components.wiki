# NOUS Components

An independent Android Compose library in the `com.felipeserver.nous.designsystem` namespace. Consumers own state, labels, callbacks, navigation, and persistence.

## Component catalog

- [NousFloatingNavigationBar](NousFloatingNavigationBar): floating tabs and expanding search over scrolling content.
- [NousToolbarActionGroup](NousToolbarActionGroup): independent actions on one shared frosted capsule.
- [NousDropdownMenu](NousDropdownMenu): a themed frosted menu with a `ColumnScope` slot.
- [NousOptionSurface](NousOptionSurface): a selectable surface with standard and compact variants.
- [NousCard](NousCard): a bordered content surface that fills the available width.
- [NousPrimaryButton](NousPrimaryButton): a primary action with a `RowScope` slot.

## Usage

Wrap content in `NousTheme { ... }` to apply light and dark tokens. In a project that includes the module, declare `implementation(project(":designsystem"))`; no published Maven coordinates were verified during this update. The library declares `minSdk = 31`, `compileSdk = 37`, and Java 11 compatibility. The `:sample` module contains separate fixtures.

See [dependencies, declared versions, and licenses](Dependencies-and-Licenses) and the [usage guide](Usage-Guide).

## Theme and accessibility

- [Glass surfaces](Glass-Surfaces)
- [NousTheme](NousTheme)
- [NousColors](NousColors)
- [LocalReduceTransparency](LocalReduceTransparency)

See [third-party notices](Third-Party-Notices) for redistribution information.

## Repository

[NOUS-Components](https://github.com/felipeolimadev/NOUS-Components) · [Library source](https://github.com/felipeolimadev/NOUS-Components/tree/main/designsystem).

## Source and verification

See the Kotlin signatures and the [sample fixtures](https://github.com/felipeolimadev/NOUS-Components/tree/main/sample) for this catalog.

[Index](Home) ? [Glass surfaces](Glass-Surfaces)

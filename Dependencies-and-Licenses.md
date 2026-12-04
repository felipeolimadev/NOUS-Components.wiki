# Dependencies and Licenses

These are the versions declared on `main`, not the resolved results of a new build. No lockfile or resolved Gradle dependency report was produced during this update.

| Dependency | Declaration | Scope in `:designsystem` | License verified upstream |
|---|---|---|---|
| Glasmio Core | `io.github.neoruaa.glasmio:glasmio-core:0.1.4` | `implementation` | Apache-2.0 |
| Compose BOM | `androidx.compose:compose-bom:2026.09.00` | `api(platform(...))` | AndroidX: Apache-2.0 |
| Compose UI | `androidx.compose.ui:ui` | `api`, version from BOM | Apache-2.0 |
| Compose tooling preview | `androidx.compose.ui:ui-tooling-preview` | `implementation`, version from BOM | Apache-2.0 |
| Material 3 | `androidx.compose.material3:material3:1.5.0` | `api`, explicit version | Apache-2.0 |
| JUnit 4 | `junit:junit:4.13.2` | `testImplementation` | EPL-1.0 |
| Compose UI Test JUnit4 / manifest | `androidx.compose.ui:ui-test-junit4:1.7.3` and `ui-test-manifest:1.7.3` | `testImplementation` | Apache-2.0 |

Explicitly requested versions and the BOM both participate in Gradle resolution. Use `dependencyInsight` in the build environment to determine effective versions, especially for the 1.7.3 test dependencies. The Compose JUnit4 adapter does not change JUnit 4's EPL-1.0 license.

## License sources verified on December 4, 2026

- [Glasmio — LICENSE](https://github.com/NEORUAA/Glasmio/blob/main/LICENSE): Apache License 2.0.
- [AndroidX — LICENSE.txt](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/LICENSE.txt): Apache License 2.0; this repository contains Compose and Material 3.
- [JUnit 4 — LICENSE-junit.txt](https://github.com/junit-team/junit4/blob/main/LICENSE-junit.txt): Eclipse Public License 1.0.

These checks refer to upstream files on the linked branches. They do not replace an audit of the POMs, NOTICE files, and transitive dependencies in the artifacts actually distributed. Do not label JUnit 4 as Apache-2.0.

## Usage and distribution

Preserve applicable license files and notices when redistributing dependencies; check upstream terms and any NOTICE files included in the artifact. This page identifies third-party licenses without assigning a license to NOUS Components itself.

## Integration and environment

Glasmio is a declared dependency, but the current toolbar uses only Material 3 `Surface`; `opticalEngine` is not consumed, and the `sealed` type does not allow an external implementation. See [NousToolbarActionGroup](NousToolbarActionGroup) for the actual behavior and limitations.

The version catalog also declares AGP 9.4.1, Kotlin 2.4.21, and Activity Compose 1.13.0 (used by the demo). The configured repositories are Google Maven and Maven Central. The library uses `minSdk 31`, `compileSdk 37`, and Java 11 compatibility; this is distinct from the JDK required by the build environment.

## Project sources

- [Version catalog](https://github.com/felipeolimadev/NOUS-Components/blob/555c53df9a04cbaf9f250e7bacc81fa2ed646d6a/gradle/libs.versions.toml)
- [Library build configuration](https://github.com/felipeolimadev/NOUS-Components/blob/555c53df9a04cbaf9f250e7bacc81fa2ed646d6a/designsystem/build.gradle.kts)
- [Repositories](https://github.com/felipeolimadev/NOUS-Components/blob/555c53df9a04cbaf9f250e7bacc81fa2ed646d6a/settings.gradle.kts)

Source commit: `555c53df9a04cbaf9f250e7bacc81fa2ed646d6a`. [Index](Home).

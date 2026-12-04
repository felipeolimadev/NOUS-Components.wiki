# Using NOUS Components

## Add the library to another project

Include the library module and add it as a dependency of the consuming module. Adjust the path to your checkout.

```kotlin
// settings.gradle.kts (consumer)
include("designsystem")
project(":designsystem").projectDir = file("../path/to/NOUS-Components/designsystem")
```

```kotlin
// Consumer module build.gradle.kts
dependencies {
    implementation(project(":designsystem"))
}
```

The sample app (`:sample`) depends on `:designsystem` and imports only its public API.

## Minimal example

```kotlin
NousTheme(darkTheme = false) {
    NousPrimaryButton(onClick = { save() }) {
        Text("Save")
    }
}
```

## Reduced transparency

```kotlin
var expanded by remember { mutableStateOf(false) }
var reduceTransparency by remember { mutableStateOf(false) }

NousTheme(darkTheme = dark) {
    CompositionLocalProvider(LocalReduceTransparency provides reduceTransparency) {
        Column {
            Button(onClick = { expanded = true }) { Text("Open menu") }
            NousDropdownMenu(
                expanded = expanded,
                onDismissRequest = { expanded = false },
            ) {
                DropdownMenuItem(text = { Text("Option 1") }, onClick = { expanded = false })
            }
        }
    }
}
```

## Consumer responsibilities

The app supplies labels, manages screen state (including expansion and selection), handles callbacks, and owns navigation and persistence. Set slot dimensions and padding in the app. Store the reduced-transparency preference and provide it to the theme content.

## Suggested test cases

| Component | Cases |
|---|---|
| NousDropdownMenu | Open and closed, trigger at rest, both themes, default and reduced transparency |
| NousOptionSurface | Selected and unselected, standard and compact, in both themes |
| NousCard | Constrained width, short and long content, custom padding, larger font sizes |
| NousPrimaryButton | Enabled and disabled, text, icon or indicator, callback only when enabled |

## References

- [Project README](https://github.com/felipeolimadev/NOUS-Components/blob/main/README.md)
- [Design.md](https://github.com/felipeolimadev/NOUS-Components/blob/main/Design.md)
- [docs/API.md](https://github.com/felipeolimadev/NOUS-Components/blob/main/docs/API.md)
- [docs/HANDOFF.md](https://github.com/felipeolimadev/NOUS-Components/blob/main/docs/HANDOFF.md)
- [AGENTS.md](https://github.com/felipeolimadev/NOUS-Components/blob/main/AGENTS.md)

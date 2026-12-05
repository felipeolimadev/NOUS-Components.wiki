# NousTheme

**Package:** `com.felipeserver.nous.designsystem`

Wrap library components in this theme to provide Material 3 colors, the NOUS palette, and editorial typography.

## Public signature

```kotlin
@Composable
fun NousTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit,
)
```

## Parameters

| Parameter | Default | Description |
|-----------|---------|-----------|
| `darkTheme` | `isSystemInDarkTheme()` | Selects the dark palette when true. |
| `content` | — | Content rendered inside the theme. |

## Material 3 color roles

| Material role | Light | Dark |
|----------------|-------------|--------------|
| `primary` | `Olive` (`#58664C`) | `Olive` (`#B8C99F`) |
| `onPrimary` | `Surface` (`#FBF9F4`) | `#252922` |
| `secondary` | `Clay` (`#944E37`) | `Clay` (`#E2A087`) |
| `background` | `Canvas` (`#F4F1E9`) | `Canvas` (`#20231E`) |
| `onBackground` | `Ink` (`#252922`) | `Ink` (`#F0EBDD`) |
| `surface` | `Surface` (`#FBF9F4`) | `Surface` (`#292D26`) |
| `onSurface` | `Ink` (`#252922`) | `Ink` (`#F0EBDD`) |
| `surfaceVariant` | `Muted` (`#ECE9E0`) | `Muted` (`#32372F`) |
| `onSurfaceVariant` | `Secondary` (`#64675F`) | `Secondary` (`#C1C2B7`) |
| `outline` | `Border` (`#DFDDD4`) | `Border` (`#484D43`) |

## Typography

Editorial titles use serif type (`displaySmall`, `headlineLarge`, `headlineMedium`) and controls use system typography. See [Design.md](https://github.com/felipeolimadev/NOUS-Components/blob/main/Design.md#tipografia) for the full table.

## Example

```kotlin
NousTheme(darkTheme = false) {
    NousPrimaryButton(onClick = { save() }) {
        Text("Save")
    }
}
```

The app controls labels, screen state, callbacks, navigation, and persistence.

## Suggested test cases

- Light and dark themes.
- Larger font sizes.
- Screen reader announcements for control labels.

## Glass settings

The `NousTheme` overload accepts `glass: NousGlassStyle` before `content` to customize the preset for its subtree. See [Glass surfaces](Glass-Surfaces).

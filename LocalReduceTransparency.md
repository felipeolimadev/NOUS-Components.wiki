# LocalReduceTransparency

**Package:** `com.felipeserver.nous.designsystem`

## Public declaration

```kotlin
val LocalReduceTransparency = staticCompositionLocalOf { false }
```

## Behavior

This consumer preference takes precedence over every [glass setting](Glass-Surfaces). When enabled, glass surfaces are opaque and skip backdrop sampling, blur, and refraction. The app owns preference storage.

## Example

```kotlin
NousTheme(darkTheme = dark) {
    CompositionLocalProvider(LocalReduceTransparency provides reduceTransparency) {
        NousDropdownMenu(
            expanded = expanded,
            onDismissRequest = { expanded = false },
        ) {
            // Menu content
        }
    }
}
```

## Suggested test cases

Check the translucent default and the opaque menu in both light and dark themes.

# LocalReduceTransparency

**Package:** `com.felipeserver.nous.designsystem`

## Public declaration

```kotlin
val LocalReduceTransparency = staticCompositionLocalOf { false }
```

## Behavior

[NousDropdownMenu](NousDropdownMenu) reads this preference. By default, the menu uses `GlassVeil.copy(alpha = 0.92f)`. When the value is true, it uses the opaque `GlassVeilDense.copy(alpha = 1f)`. The app owns the preference, its storage, and any engine configuration.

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

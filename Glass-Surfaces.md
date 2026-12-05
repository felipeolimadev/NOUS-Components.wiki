# Glass surfaces

Use frosted glass for floating controls and keep reading surfaces solid. Light glass uses a paper veil. Dark glass uses grey-green. Both use a 1 dp tonal border.

| Component | Default veil | Diffusion | Refraction |
|---|---:|---:|---:|
| `NousToolbarActionGroup` | 92% | 0.50 | 0.15 |
| `NousDropdownMenu` | 96% | 0.50 | 0 |
| `NousCard`, `NousOptionSurface`, `NousPrimaryButton` | Opaque | ? | ? |

Set the theme-wide preset with `NousTheme(glass = NousGlassStyle(...))`. Override individual fields with `NousGlassOverride`. For every component, `enabled = false` forces the solid surface and `enabled = true` enables glass where supported. Null fields inherit their role defaults. Opacity, diffusion, and refraction use a 0?1 range.

```kotlin
NousTheme(glass = NousGlassStyle()) {
    NousGlassHost(
        background = { ArticleContent() },
        content = {
            Box {
                TextButton(onClick = { expanded = true }) { Text("More actions") }
                NousDropdownMenu(
                    expanded = expanded,
                    onDismissRequest = { expanded = false },
                    glass = NousGlassOverride(diffusion = 0.65f),
                ) {
                    DropdownMenuItem(
                        text = { Text("Share link") },
                        onClick = { expanded = false },
                    )
                }
            }
        },
    )
}
```

Put the menu anchor and floating controls in the host's `content` slot. Use `background` for what appears underneath. Keep selected items identifiable through a label or checkmark and an olive tonal highlight.

With `LocalReduceTransparency`, Android 12, without a backdrop, or in inspection previews, the component uses an opaque surface. Inspect real Android 13+ rendering on text and thumbnails in both themes. With larger fonts, check wrapping, scrolling, and menu dismissal.

[Index](Home) ? [Dependencies and licenses](Dependencies-and-Licenses)

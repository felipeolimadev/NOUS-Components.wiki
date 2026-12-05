# NousColors

**Package:** `com.felipeserver.nous.designsystem`

The public object exposes the active palette through composable getters. [NousTheme](NousTheme) selects the palette through `LocalReaderPalette`, which defaults to the light palette.

## Public tokens

Colors are hexadecimal RGB values. A slash indicates the alpha value.

| Token | Light | Dark | Role |
|---|---|---|---|
| `Canvas` | `#F4F1E9` | `#20231E` | Background and unselected option |
| `Surface` | `#FBF9F4` | `#292D26` | Surfaces, cards, and light onPrimary |
| `Muted` | `#ECE9E0` | `#32372F` | Surface variant |
| `Ink` | `#252922` | `#F0EBDD` | Primary content |
| `Secondary` | `#64675F` | `#C1C2B7` | Secondary content |
| `Tertiary` | `#5C5E56` | `#A4A69B` | Tertiary content |
| `Olive` | `#58664C` | `#B8C99F` | Primary color, button, and selection outline |
| `OliveSoft` | `#E4E8DB` | `#3B4634` | Selected option background |
| `Clay` | `#944E37` | `#E2A087` | Material secondary color |
| `Border` | `#DFDDD4` | `#484D43` | Neutral borders and outline |
| `Offline` | `#536B53` | `#B5CBAF` | Offline status foreground |
| `OfflineSoft` | `#E5EBE1` | `#354238` | Offline status background |
| `GlassVeil` | `#FBF9F4` / 0.68 | `#32372F` / 0.58 | Standard veil (menu overrides alpha) |
| `GlassVeilDense` | `#FBF9F4` / 0.88 | `#32372F` / 0.80 | Dense veil (opaque menu overrides alpha) |
| `GlassHighlightTop` | `#FFFFFF` / 0.88 | `#FFFFFF` / 0.22 | Top highlight (menu border overrides alpha) |
| `GlassHighlightBottom` | `#DFDDD4` / 0.78 | `#484D43` / 0.78 | Bottom highlight |
| `GlassInnerTop` | `#FFFFFF` / 0.45 | `#FFFFFF` / 0.10 | Top inner highlight |
| `GlassShadow` | `#000000` / 0.08 | `#000000` / 0.30 | Glass shadow |
| `GlassScrim` | `#000000` / 0.20 | `#000000` / 0.40 | Background overlay |
| `GlassAccent` | `#E4E8DB` / 0.30 | `#3B4634` / 0.40 | Glass accent |

## Usage

```kotlin
NousTheme(darkTheme = dark) {
    Surface(color = NousColors.Surface) {
        Text("Content", color = NousColors.Ink)
    }
}
```

Use getters such as `NousColors.Olive` within a composable. The Kotlin definitions are authoritative. Check resolved dependencies after changing the Compose BOM or Material 3.

See [Glass surfaces](Glass-Surfaces) for the role-specific veil opacity.

# NousDropdownMenu

A Material 3 menu with NOUS styling and optional reduced transparency.

## Public signature

```kotlin
@Composable
fun NousDropdownMenu(
    expanded: Boolean,
    onDismissRequest: () -> Unit,
    content: @Composable ColumnScope.() -> Unit,
)
```

`ColumnScope` belongs to `androidx.compose.foundation.layout`.

## Example

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.material3.Text
import com.felipeserver.nous.designsystem.*
import androidx.compose.foundation.layout.Box
import androidx.compose.material3.DropdownMenuItem
import androidx.compose.material3.TextButton
import androidx.compose.runtime.*

@Composable
fun MenuExample() {
    var expanded by remember { mutableStateOf(false) }
    NousTheme {
        CompositionLocalProvider(LocalReduceTransparency provides true) {
            Box {
                TextButton(onClick = { expanded = true }) { Text("Options") }
                NousDropdownMenu(
                    expanded = expanded,
                    onDismissRequest = { expanded = false },
                ) {
                    DropdownMenuItem(
                        text = { Text("Sample action") },
                        onClick = { expanded = false },
                    )
                }
            }
        }
    }
}
```

## Specifications and states

- Corner radius: 16 dp. Shadow elevation: 6 dp. Border: 1 dp in `GlassHighlightTop.copy(alpha = .72f)`.
- Default background: `GlassVeil.copy(alpha = .92f)`. Reduced transparency: `GlassVeilDense.copy(alpha = 1f)`.
- `copy` replaces the token's alpha. Background RGB: light `#FBF9F4`, dark `#1E211C`; the border is white with alpha 0.72 in both themes.
- `LocalReduceTransparency` defaults to `false` and is supplied by the consumer; it does not automatically detect a system preference.
- No `modifier` parameter; the parent anchors the menu. The consumer owns open/closed state, and selection belongs to individual items.

## Accessibility

Use Material 3 menu items with clear labels and an identifiable trigger. Close the menu in `onDismissRequest` and when an action completes. Check focus, return to the trigger, TalkBack, enlarged text, and window bounds in the application. Menu behavior is delegated to Material 3; this update does not claim accessibility test results.

[Kotlin source](https://github.com/felipeolimadev/NOUS-Components/blob/555c53df9a04cbaf9f250e7bacc81fa2ed646d6a/designsystem/src/main/java/com/felipeserver/nous/designsystem/NousSurfaces.kt)


## Source and verification

Checked against `main`, commit `555c53df9a04cbaf9f250e7bacc81fa2ed646d6a`. Examples were reviewed statically; no build or visual test was run during this documentation-only update.

[Index](Home) · [Dependencies and licenses](Dependencies-and-Licenses)

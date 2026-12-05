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

- 16 dp corners, a 6 dp shadow, and a 1 dp tonal border.
- Within `NousGlassHost`, the backdrop is blurred with diffusion 0.50, a 96% veil, and zero refraction. The light veil is paper white and the dark veil is grey-green.
- Android 12, missing backdrop, and reduced transparency use opaque `Muted` with `Ink` text.
- Highlight selected items with `OliveSoft` and an `Olive` checkmark. The app owns the selected state.
- The overload accepts `glass: NousGlassOverride` immediately before `content`. The parent anchors the Material popup. See [Glass surfaces](Glass-Surfaces) for a public API example.

## Accessibility

Use Material 3 menu items with clear labels and an identifiable trigger. Close the menu in `onDismissRequest` and when an action completes. Check focus, return to the trigger, TalkBack, enlarged text, and window bounds in the application. Menu behavior is delegated to Material 3; this update does not claim accessibility test results.



## Source and verification

See the Kotlin signatures and the [sample fixtures](https://github.com/felipeolimadev/NOUS-Components/tree/main/sample) for this catalog.

[Index](Home) ? [Glass surfaces](Glass-Surfaces)

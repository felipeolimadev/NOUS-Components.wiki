# NousOptionSurface

A clickable option surface whose selection state is controlled by the consumer.

## Public signature

```kotlin
@Composable
fun NousOptionSurface(
    selected: Boolean,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    compact: Boolean = false,
    content: @Composable () -> Unit,
)
```

## Example

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.material3.Text
import com.felipeserver.nous.designsystem.*
import androidx.compose.runtime.*
import androidx.compose.foundation.layout.padding
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun OptionExample() {
    var selected by remember { mutableStateOf(false) }
    NousTheme {
        NousOptionSurface(
            selected = selected,
            onClick = { selected = !selected },
        ) {
            Text("Sample option", Modifier.padding(16.dp))
        }
    }
}
```

## Specifications and states

- Corner radius: 12 dp; `compact = true` uses 10 dp.
- Unselected: `Canvas` background (light `#F4F1E9`, dark `#20231E`) and a 1 dp `Border` (light `#DFDDD4`, dark `#484D43`).
- Selected: `OliveSoft` background (light `#E4E8DB`, dark `#3B4634`) and an `Olive` border (light `#58664C`, dark `#B8C99F`). Border width is 1.25 dp in the standard variant and 1 dp in the compact variant.
- No built-in internal padding or `enabled` parameter. The content slot has no layout scope.
- Opaque; it does not read `LocalReduceTransparency`.

## Accessibility

The component explicitly sets the `selected` semantic property; clicking is provided by Material 3 `Surface`. Supply a clear text label and check selection announcements with TalkBack. Compact mode changes the corners and should not justify a smaller touch target. Test enlarged text, both selection states, and both themes in the consuming layout.

[Kotlin source](https://github.com/felipeolimadev/NOUS-Components/blob/main/designsystem/src/main/java/com/felipeserver/nous/designsystem/NousSurfaces.kt)


## Glass settings

This component is opaque by default. Pass `glass = NousGlassOverride(enabled = true)` before the content slot to opt in. Without a backdrop or with reduced transparency, it uses its opaque appearance. See [Glass surfaces](Glass-Surfaces).

## Source and verification

See the linked Kotlin implementation and the [sample fixtures](https://github.com/felipeolimadev/NOUS-Components/tree/main/sample).

[Index](Home) ? [Glass surfaces](Glass-Surfaces)

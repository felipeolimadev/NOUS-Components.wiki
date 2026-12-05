# NousCard

A content surface with no built-in interaction.

## Public signature

```kotlin
@Composable
fun NousCard(content: @Composable () -> Unit)
```

## Example

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.material3.Text
import com.felipeserver.nous.designsystem.*
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun CardExample() {
    NousTheme {
        NousCard {
            Column(Modifier.padding(16.dp)) {
                Text("Summary")
                Text("Sample content")
            }
        }
    }
}
```

## Specifications and states

- Fills the available width (`fillMaxWidth`); the parent constrains its width.
- Background: `NousColors.Surface`, light `#FBF9F4`, dark `#292D26`.
- Corner radius: 18 dp. Border: 1 dp in `NousColors.Border`, light `#DFDDD4`, dark `#484D43`.
- No prescribed internal padding. Consumers arrange the content slot, which has no `ColumnScope`.
- No `modifier`, `selected`, `enabled`, or callback parameters. There is no built-in interactive state.
- The surface is opaque; `LocalReduceTransparency` does not affect it.

## Accessibility

Content supplies text and semantics. Do not assign a misleading action to the card. Avoid fixed heights that clip enlarged text, and test long content in both themes. The example's padding is chosen by the consumer, not a required library token.

[Kotlin source](https://github.com/felipeolimadev/NOUS-Components/blob/main/designsystem/src/main/java/com/felipeserver/nous/designsystem/NousSurfaces.kt)


## Glass settings

This component is opaque by default. Pass `glass = NousGlassOverride(enabled = true)` before the content slot to opt in. Without a backdrop or with reduced transparency, it uses its opaque appearance. See [Glass surfaces](Glass-Surfaces).

## Source and verification

See the linked Kotlin implementation and the [sample fixtures](https://github.com/felipeolimadev/NOUS-Components/tree/main/sample).

[Index](Home) ? [Glass surfaces](Glass-Surfaces)

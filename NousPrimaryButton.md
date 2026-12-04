# NousPrimaryButton

A Material 3 button using the NOUS primary color.

## Public signature

```kotlin
@Composable
fun NousPrimaryButton(
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    enabled: Boolean = true,
    content: @Composable RowScope.() -> Unit,
)
```

`RowScope` belongs to `androidx.compose.foundation.layout`.

## Example

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.material3.Text
import com.felipeserver.nous.designsystem.*

@Composable
fun PrimaryButtonExample(onConfirm: () -> Unit) {
    NousTheme {
        NousPrimaryButton(onClick = onConfirm, enabled = true) {
            Text("Confirm")
        }
    }
}
```

## Specifications and states

- Enabled container: `NousColors.Olive`, light `#58664C`, dark `#B8C99F`.
- Content: `MaterialTheme.colorScheme.onPrimary`; under `NousTheme`, light `#FBF9F4`, dark `#252922`.
- Shape, padding, elevation, and disabled colors follow `Button` / `ButtonDefaults` in the resolved Material 3 version; this wrapper does not fix those values.
- `enabled = false` prevents the callback through Material 3. Consumers own state and logic.
- No built-in selection or loading state; the `RowScope` slot accepts text, icons, or an indicator.
- Opaque; it does not read the reduced-transparency preference.

## Accessibility

The button inherits its role and enabled semantics from Material 3. Use a specific action label, avoid duplicate descriptions on decorative icons, and check touch targets after consumer modifiers are applied. Test enabled/disabled states, enlarged text, and both themes; avoid a fixed height that clips the label.

[Kotlin source](https://github.com/felipeolimadev/NOUS-Components/blob/555c53df9a04cbaf9f250e7bacc81fa2ed646d6a/designsystem/src/main/java/com/felipeserver/nous/designsystem/CaptureUiComponents.kt)


## Source and verification

Checked against `main`, commit `555c53df9a04cbaf9f250e7bacc81fa2ed646d6a`. Examples were reviewed statically; no build or visual test was run during this documentation-only update.

[Index](Home) · [Dependencies and licenses](Dependencies-and-Licenses)

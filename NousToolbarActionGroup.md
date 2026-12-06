# NousToolbarActionGroup

Groups independent actions on a continuous frosted capsule. The Material 3 surface supplies the opaque alternative.

## Actual public signature

```kotlin
@Composable
fun NousToolbarActionGroup(
    modifier: Modifier = Modifier,
    enabled: Boolean = true,
    actions: List<NousToolbarAction>,
    selectedIndex: Int = -1,
    contentDescription: String? = null,
    opticalEngine: NousToolbarOpticalEngine = LocalNousToolbarOpticalEngine.current,
)

data class NousToolbarAction(
    val onClick: () -> Unit,
    val contentDescription: String? = null,
    val enabled: Boolean = true,
    val content: @Composable (Modifier, Boolean) -> Unit,
)

sealed interface NousToolbarOpticalEngine {
    object Fallback : NousToolbarOpticalEngine
}

val LocalNousToolbarOpticalEngine = staticCompositionLocalOf<NousToolbarOpticalEngine> {
    NousToolbarOpticalEngine.Fallback
}
```

Namespace: `com.felipeserver.nous.designsystem`. The content slot receives a modifier and the effective enabled state (group `enabled` AND action `enabled`), without a `RowScope`.

## Example compatible with the current API

This example deliberately uses one action and a constrained width. The current implementation does not correctly distribute width among multiple actions; a larger list is accepted by the API, but needs a code fix and visual verification before production use.

```kotlin
import androidx.compose.foundation.layout.size
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.felipeserver.nous.designsystem.*

@Composable
fun ToolbarExample(onOpen: () -> Unit) {
    NousTheme {
        NousToolbarActionGroup(
            modifier = Modifier.size(width = 120.dp, height = 48.dp),
            selectedIndex = -1,
            actions = listOf(
                NousToolbarAction(
                    onClick = onOpen,
                    // The slot's text supplies the label.
                    content = { actionModifier, actionEnabled ->
                        Text(
                            text = if (actionEnabled) "Open" else "Unavailable",
                            modifier = actionModifier,
                            color = if (actionEnabled) NousColors.Ink else NousColors.Secondary,
                        )
                    },
                ),
            ),
        )
    }
}
```

For an icon without text, supply the action's `contentDescription` and avoid repeating that description on the icon. Do not add another `clickable` to the slot: the component already forwards the callback.

## Specifications: implemented versus intended

- Implemented: a `Surface` with 22 dp corners and `NousColors.Surface`, light `#FBF9F4`, dark `#292D26`.
- Implemented: an `OliveSoft` highlight (light `#E4E8DB`, dark `#3B4634`) for the action whose index equals `selectedIndex`. Other actions have a transparent background over the opaque surface. The default `-1` selects nothing; an out-of-range index also selects nothing.
- Implemented: action clicks are gated by `enabled && action.enabled`, and this value is passed to the content slot.
- Intended in KDoc, **not guaranteed by the implementation**: a 44 dp capsule, a 48 × 48 dp touch target per action, 20–22 dp icons, equal-width action segments, and reduced opacity when disabled.
- The `Row` and each action use `fillMaxSize` with wrapping modifiers; there is no `weight`, per-action minimum size, or fixed height. The example's dimensions are not library defaults.
- Empty lists have no special handling: the outer surface can remain clickable. Avoid emitting a group with no actions.
- `LocalReduceTransparency` is not read. The current fallback is opaque and remains unchanged by that preference.
- List order determines placement in the `Row`; layout direction comes from Compose. RTL, enlarged text, and groups of 1–4 actions still need verification in the consuming application.

## Accessibility and known limitations

Each action owns its click target and an optional semantic description. Hardware focus draws a 2 dp Olive outline around the focused action. The group description identifies the container without adding a second click action.

Provide distinct action names and enough width for each 48 dp target. Check TalkBack, enlarged text, and contrast in the consuming application.

## Over scrolling content

Draw the scrolling content in the `background` slot of `NousGlassHost` and place the toolbar in `content`. The toolbar draws its capsule, tonal border, glass or opaque surface, and each action's keyboard focus outline. Use a layout modifier for alignment and sizing. See the [two-bar example](NousFloatingNavigationBar).

## Fallback and Glasmio integration

Within `NousGlassHost`, the capsule uses a 92% veil, 0.50 diffusion, and 0.15 refraction with a 1 dp tonal border. The selected action uses `OliveSoft`. The overload with `glass: NousGlassOverride` replaces individual settings for the group. The older `opticalEngine` argument remains accepted for compatibility.

Android 12, missing backdrop, or reduced transparency use the opaque surface. See [Glass surfaces](Glass-Surfaces).

## Source and verification

See the Kotlin signatures and the [sample fixtures](https://github.com/felipeolimadev/NOUS-Components/tree/main/sample) for this catalog.

[Index](Home) ? [Glass surfaces](Glass-Surfaces)

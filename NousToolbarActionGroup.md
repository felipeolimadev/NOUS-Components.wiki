# NousToolbarActionGroup

Groups independent actions on a shared Material 3 surface. The current API declares an optical engine but does not use it: this commit does not render the component with Glasmio.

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
- List order determines placement in the `Row`; layout direction comes from Compose. The `layoutDirection` variable is read but is not used in custom logic. RTL, enlarged text, and groups of 1–4 actions still need verification in the consuming application.

## Accessibility and known limitations

Each action uses `clickable` and a semantic description (an empty string when absent). The outer group also registers a no-op click with a default label, which may create a redundant accessible target. Selection is visual only: there is no `selected` semantic property, so selection announcements are not guaranteed. Disabled appearance depends on the content slot because the wrapper does not reduce alpha.

Consumers should provide distinct names, accommodate enlarged text, and check TalkBack, focus, actual touch targets, and contrast in both themes. A 48 dp outer size does not guarantee 48 dp per list item. These issues require a separate code change and were not fixed by this documentation update.

## Fallback and Glasmio integration

`NousToolbarOpticalEngine.Fallback` is the only declared implementation. `LocalNousToolbarOpticalEngine` exists and can supply this object, but the function body ignores `opticalEngine`. The interface is `sealed`: a consuming application cannot implement a subtype outside the module/package permitted by Kotlin. There is currently no working public integration recipe for injecting Glasmio.

Gradle declares `implementation("io.github.neoruaa.glasmio:glasmio-core:0.1.4")`, but this component does not call Glasmio. Backdrop sampling, refraction, diffusion, and optical highlights are documented intentions, not available behavior. Integration requires implementing the engine inside the library and connecting it to rendering, with verified fallback and accessibility behavior; this is outside the scope of this wiki update.

## Source and verification

[Kotlin source](https://github.com/felipeolimadev/NOUS-Components/blob/555c53df9a04cbaf9f250e7bacc81fa2ed646d6a/designsystem/src/main/java/com/felipeserver/nous/designsystem/NousToolbarActionGroup.kt). `main`: `555c53df9a04cbaf9f250e7bacc81fa2ed646d6a`.

The example was checked statically against the signature; no build or preview was run during this documentation update. [Index](Home) · [Dependencies and licenses](Dependencies-and-Licenses).

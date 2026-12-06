# NousFloatingNavigationBar

An independent Compose bar with tabs, a separate search button, and an expanding search field. The caller owns the destinations, compact state, visibility, and query. Item IDs must be unique and stable.

## Public API

```kotlin
val LocalNousReduceMotion: ProvidableCompositionLocal<Boolean>

data class NousNavigationItem(
    val id: String,
    val label: String,
    val icon: ImageVector,
    val selectedIcon: ImageVector = icon,
)

data class NousNavigationSearchLabels(
    val search: String,
    val placeholder: String = search,
    val close: String,
    val clear: String,
    val backToTabs: String,
)

@Composable
fun NousFloatingNavigationBar(
    items: List<NousNavigationItem>,
    selectedId: String?,
    compact: Boolean,
    query: String,
    searchExpanded: Boolean,
    searchLabels: NousNavigationSearchLabels,
    onSelect: (String) -> Unit,
    onQueryChange: (String) -> Unit,
    onSearchOpen: () -> Unit,
    onSearchClose: () -> Unit,
    onSearchCollapseToTabs: () -> Unit,
    modifier: Modifier = Modifier,
    bottomInset: Dp = 0.dp,
    onSearchSubmit: (String) -> Unit = {},
    glass: NousGlassOverride = NousGlassOverride(),
)
```

## States and accessibility

- Expanded tabs show text and icons. Compact tabs keep their spoken names and selected tab semantics. Active items use the selected icon and the `Olive` content color on a transparent background.
- Opening search requests focus and shows the keyboard. Closing search or returning to tabs hides it and restores focus to the search button. The caller decides whether to preserve the query and what Back does after the keyboard closes.
- Controls reserve 48 dp for touch. Tabs scroll when they cannot fit. The caller provides localized labels. Expanded and search heights can grow with font size.
- The animation follows the Compose duration scale. Providing `LocalNousReduceMotion` with `true` makes transitions immediate. `LocalReduceTransparency`, Android 12, or a missing backdrop use opaque themed surfaces.
- Pass only the unconsumed navigation inset (excluding the IME) in `bottomInset`. The bar also accounts for the keyboard.

## Example with the upper toolbar

```kotlin
NousGlassHost(
    modifier = Modifier.fillMaxSize(),
    background = {
        LazyColumn(contentPadding = PaddingValues(top = 80.dp, bottom = 96.dp + safeBottom)) {
            items(titles) { Text(it) }
        }
    },
    content = {
        NousToolbarActionGroup(
            modifier = Modifier.align(Alignment.TopEnd).statusBarsPadding().width(104.dp),
            actions = topActions,
        )
        NousFloatingNavigationBar(
            modifier = Modifier.align(Alignment.BottomCenter),
            items = tabs,
            selectedId = selectedId,
            compact = compact,
            query = query,
            searchExpanded = searching,
            searchLabels = searchLabels,
            bottomInset = safeBottom,
            onSelect = { selectedId = it },
            onQueryChange = { query = it },
            onSearchOpen = { searching = true },
            onSearchClose = {
                searching = false
                query = ""
            },
            onSearchCollapseToTabs = { searching = false },
        )
    },
)
```

Put `NousTheme` above the host. The two bars sample the background slot and draw their own shapes, tonal borders, focus outlines, and fallback surfaces. See [toolbar details](NousToolbarActionGroup) and the [sample source](https://github.com/felipeolimadev/NOUS-Components/blob/main/sample/src/main/java/com/felipeserver/nous/sample/FloatingNavigationExample.kt).

[Index](Home) | [Glass surfaces](Glass-Surfaces)

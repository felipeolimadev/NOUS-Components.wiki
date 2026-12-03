# NousToolbarActionGroup

**Pacote:** `com.felipeserver.nous.designsystem`

Grupo de ações em cápsula horizontal de vidro com superfície óptica compartilhada. Não é uma coleção de botões individuais: a superfície de vidro é contínua, sem divisórias internas por padrão, e cada ação ocupa uma fatia igual da cápsula.

## Assinatura pública

```kotlin
@Composable
fun NousToolbarActionGroup(
    modifier: Modifier = Modifier,
    enabled: Boolean = true,
    actions: List<NousToolbarAction>,
    selectedIndex: Int = -1,
    contentDescription: String? = null,
)

data class NousToolbarAction(
    val onClick: () -> Unit,
    val contentDescription: String? = null,
    val enabled: Boolean = true,
    val content: @Composable (Modifier, Boolean) -> Unit,
)
```

## Parâmetros de NousToolbarActionGroup

| Parâmetro | Tipo | Default | Descrição |
|-----------|------|---------|-----------|
| `modifier` | `Modifier` | `Modifier` | Modificador encaminhado ao componente. |
| `enabled` | `Boolean` | `true` | Se todas as ações estão habilitadas. |
| `actions` | `List<NousToolbarAction>` | — | Lista de ações a serem exibidas na cápsula. |
| `selectedIndex` | `Int` | `-1` | Índice da ação selecionada (aplica destaque cromático). Use `-1` para nenhuma selecionada. |
| `contentDescription` | `String?` | `null` | Descrição de acessibilidade para o grupo. |

## Parâmetros de NousToolbarAction

| Parâmetro | Tipo | Default | Descrição |
|-----------|------|---------|-----------|
| `onClick` | `() -> Unit` | — | Callback de clique da ação. |
| `contentDescription` | `String?` | `null` | Descrição de acessibilidade da ação. |
| `enabled` | `Boolean` | `true` | Se esta ação específica está habilitada. |
| `content` | `@Composable (Modifier, Boolean) -> Unit` | — | Conteúdo da ação (ex: `Icon`). Recebe o `Modifier` e o estado `enabled`. |

## Especificação visual

| Detalhe | Valor |
|---------|-------|
| Altura padrão | 44 dp |
| Área de toque por ação | Mínimo 48 × 48 dp |
| Tamanho dos ícones | 20–22 dp |
| Formato | Cápsula (canto = 22 dp) |
| Largura | Adaptativa à quantidade de ações |
| Divisórias internas | Nenhuma por padrão |
| Alinhamento | Centralizado |
| Destaque selecionado | `NousColors.OliveSoft` (quando `selectedIndex` definido) |
| Material | Material 3 como fallback; Glasmio opcional via `LocalNousToolbarOpticalEngine` |

## Engine óptico (Glasmio)

O componente expõe um `CompositionLocal` opcional para injeção de engine óptico sem expor símbolos do Glasmio na API pública:

```kotlin
val LocalNousToolbarOpticalEngine = staticCompositionLocalOf { NousToolbarOpticalEngine.Fallback }
```

Consumidores podem injetar um engine óptico (Glasmio) para efeitos de backdrop sampling, refração e difusão. Quando não fornecido, o fallback Material 3 é usado.

## Exemplo de uso

```kotlin
var selected by remember { mutableIntStateOf(-1) }

NousToolbarActionGroup(
    actions = listOf(
        NousToolbarAction(
            onClick = { selected = 0 },
            contentDescription = "Início",
        ) { modifier, enabled ->
            Icon(
                imageVector = Icons.Default.Home,
                contentDescription = null,
                modifier = modifier,
                tint = if (enabled) MaterialTheme.colorScheme.onSurface else Color.Unspecified,
            )
        },
        NousToolbarAction(
            onClick = { selected = 1 },
            contentDescription = "Buscar",
        ) { modifier, enabled ->
            Icon(
                imageVector = Icons.Default.Search,
                contentDescription = null,
                modifier = modifier,
                tint = if (enabled) MaterialTheme.colorScheme.onSurface else Color.Unspecified,
            )
        },
    ),
    selectedIndex = selected,
)
```

## Estados recomendados para teste

- 1, 2, 3 e 4 ações.
- Tema claro e tema escuro.
- Ação selecionada / não selecionada (`selectedIndex`).
- Ações desabilitadas (`enabled = false`).
- Fundo complexo (para verificar refração, blur e ausência de artefatos nas bordas).
- Redução de transparência.
- Layout RTL.

## Licença

O módulo `:designsystem` depende do [Glasmio](https://github.com/NEORUAA/Glasmio) (Apache License 2.0) para efeitos ópticos. Consulte [Licenças de terceiros](Licencas-Terceiros.md) para detalhes.

## Referências

- [README principal](https://github.com/felipeolimadev/NOUS-Components/blob/main/README.md#8-nousToolbarActionGroup)
- [Design.md](https://github.com/felipeolimadev/NOUS-Components/blob/main/Design.md)
- [docs/API.md](https://github.com/felipeolimadev/NOUS-Components/blob/main/docs/API.md)

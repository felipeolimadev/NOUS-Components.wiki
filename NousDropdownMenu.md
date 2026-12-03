# NousDropdownMenu

**Pacote:** `com.felipeserver.nous.designsystem`

Wrapper da primitiva Material 3 `DropdownMenu`. O consumidor controla `expanded` e `onDismissRequest`; o slot `ColumnScope` é entregue ao Material.

## Assinatura pública

```kotlin
@Composable
fun NousDropdownMenu(
    expanded: Boolean,
    onDismissRequest: () -> Unit,
    content: @Composable ColumnScope.() -> Unit,
)
```

## Parâmetros

| Parâmetro | Tipo | Default | Descrição |
|-----------|------|---------|-----------|
| `expanded` | `Boolean` | — | Controla se o menu está aberto. Gerenciado pelo consumidor. |
| `onDismissRequest` | `() -> Unit` | — | Callback solicitando fechamento (clique fora, ESC, etc.). |
| `content` | `@Composable ColumnScope.() -> Unit` | — | Conteúdo do menu (itens `DropdownMenuItem`). |

## Especificação visual

| Detalhe | Valor |
|---------|-------|
| Primitiva | Material 3 `DropdownMenu` |
| Cantos | 16 dp (`RoundedCornerShape(16.dp)`) |
| Borda | 1 dp, cor `GlassHighlightTop.copy(alpha = 0.72f)` |
| Sombra | 6 dp (`shadowElevation = 6.dp`) |
| Fundo padrão | `GlassVeil.copy(alpha = 0.92f)` (translúcido) |
| Fundo com redução de transparência | `GlassVeilDense.copy(alpha = 1f)` (opaco) |

O valor de `expanded` é controlado pelo consumidor. O popup recebe `onDismissRequest` e entrega o slot `ColumnScope` ao Material.

## Exemplo de uso

```kotlin
var aberto by remember { mutableStateOf(false) }
var reduzir by remember { mutableStateOf(false) }

NousTheme(darkTheme = dark) {
    CompositionLocalProvider(LocalReduceTransparency provides reduzir) {
        Column {
            Text("Ações")
            NousDropdownMenu(
                expanded = aberto,
                onDismissRequest = { aberto = false },
            ) {
                DropdownMenuItem(
                    text = { Text("Primeira opção") },
                    onClick = { /* seleção */ aberto = false }
                )
                DropdownMenuItem(
                    text = { Text("Segunda opção") },
                    onClick = { /* seleção */ aberto = false }
                )
            }
        }
    }
}
```

O app decide como abrir, fechar e reagir à seleção de um item. Coloque o acionador e o menu no mesmo contêiner de ancoragem.

## Estados recomendados para teste

- Aberto e fechado.
- Tema claro e tema escuro.
- Transparência padrão e reduzida.
- Solicitação de fechamento encaminhada (`onDismissRequest`).
- Popup com fundo contrastante para observar opacidade.

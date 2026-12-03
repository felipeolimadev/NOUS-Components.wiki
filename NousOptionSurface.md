# NousOptionSurface

**Pacote:** `com.felipeserver.nous.designsystem`

Wrapper de `Surface` clicável. Acrescenta semântica `selected` ao `modifier` recebido.

## Assinatura pública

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

## Parâmetros

| Parâmetro | Tipo | Default | Descrição |
|-----------|------|---------|-----------|
| `selected` | `Boolean` | — | Indica se a opção está selecionada. |
| `onClick` | `() -> Unit` | — | Callback de clique, acionado pelo consumidor. |
| `modifier` | `Modifier` | `Modifier` | Modificador encaminhado à superfície, com semântica `selected` acrescida. |
| `compact` | `Boolean` | `false` | Variante compacta (cantos menores). |
| `content` | `@Composable () -> Unit` | — | Conteúdo da opção (texto, ícone, etc.). |

## Especificação visual

| Detalhe | Padrão | Compacta |
|---------|--------|----------|
| Primitiva | `Surface` clicável | `Surface` clicável |
| Cantos | 12 dp | 10 dp |
| Borda repouso | 1 dp, `Border` | 1 dp, `Border` |
| Borda selecionada | 1,25 dp, `Olive` (somente padrão) | 1 dp, `Olive` |
| Fundo repouso | `Canvas` | `Canvas` |
| Fundo selecionado | `OliveSoft` | `OliveSoft` |

A borda de 1,25 dp só aparece quando selecionada **e** não compacta. Todos os outros cruzamentos têm borda de 1 dp.

## Exemplo de uso

```kotlin
var selecionada by remember { mutableIntStateOf(0) }

Row {
    NousOptionSurface(
        selected = selecionada == 0,
        onClick = { selecionada = 0 },
        compact = false,
    ) {
        Text("Padrão", Modifier.padding(12.dp))
    }
    NousOptionSurface(
        selected = selecionada == 1,
        onClick = { selecionada = 1 },
        compact = true,
    ) {
        Text("Compacta", Modifier.padding(12.dp))
    }
}
```

O slot é `@Composable () -> Unit`. Chamador escolhe largura, altura, padding, alinhamento e rótulo. O consumidor mantém a seleção e a exclusividade quando necessário.

## Estados recomendados para teste

- Selecionada / não selecionada.
- Padrão / compacta.
- Nos dois temas (claro e escuro).
- Largura estreita e fonte ampliada.
- Semântica `selected` anunciada por leitor de tela.

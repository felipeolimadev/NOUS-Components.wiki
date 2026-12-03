# NousCard

**Pacote:** `com.felipeserver.nous.designsystem`

Wrapper de `Surface` de largura máxima com cantos arredondados.

## Assinatura pública

```kotlin
@Composable
fun NousCard(content: @Composable () -> Unit)
```

## Especificação visual

| Detalhe | Valor |
|---------|-------|
| Primitiva | `Surface` |
| Largura | Máxima disponível (`fillMaxWidth()`) |
| Cantos | 18 dp (`RoundedCornerShape(18.dp)`) |
| Fundo | `Surface` |
| Borda | 1 dp, `Border` |

## Parâmetros

| Parâmetro | Tipo | Default | Descrição |
|-----------|------|---------|-----------|
| `content` | `@Composable () -> Unit` | — | Conteúdo do card. |

## Exemplo de uso

```kotlin
NousCard {
    Column(Modifier.padding(16.dp)) {
        Text("Título do card", style = MaterialTheme.typography.titleLarge)
        Divider()
        Text("Conteúdo do card...")
    }
}
```

Padding, título, seções, divisórias e controles internos são responsabilidade do consumidor. A superfície fornece o contêiner e funciona conforme as restrições do pai.

## Estados recomendados para teste

- Largura restrita pelo pai.
- Conteúdo curto e longo (sem cortes).
- Padding definido pelo consumidor.
- Fonte ampliada (escala de fonte maior).

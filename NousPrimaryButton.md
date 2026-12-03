# NousPrimaryButton

**Pacote:** `com.felipeserver.nous.designsystem`

Wrapper da primitiva Material 3 `Button`. Encaminha `onClick`, `modifier`, `enabled` e slot `RowScope` diretamente.

## Assinatura pública

```kotlin
@Composable
fun NousPrimaryButton(
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    enabled: Boolean = true,
    content: @Composable RowScope.() -> Unit,
)
```

## Parâmetros

| Parâmetro | Tipo | Default | Descrição |
|-----------|------|---------|-----------|
| `onClick` | `() -> Unit` | — | Callback de clique, encaminhado à primitiva Material 3. |
| `modifier` | `Modifier` | `Modifier` | Modificador encaminhado ao botão. |
| `enabled` | `Boolean` | `true` | Se o botão está habilitado. |
| `content` | `@Composable RowScope.() -> Unit` | — | Conteúdo do botão (texto, ícone, indicador de progresso). |

## Especificação visual

| Detalhe | Valor |
|---------|-------|
| Primitiva | Material 3 `Button` |
| Fundo habilitado | `NousColors.Olive` |
| Conteúdo habilitado | `MaterialTheme.colorScheme.onPrimary` |
| Cores desabilitadas | Conforme Material 3 efetivamente resolvido |
| Habilitado por padrão | Sim |

`ButtonDefaults.buttonColors` personaliza fundo `NousColors.Olive` e conteúdo `MaterialTheme.colorScheme.onPrimary`. Cores desabilitadas, cantos, feedback e espaçamento internos seguem o Material 3 efetivamente resolvido pela versão da base.

## Exemplo de uso

```kotlin
NousPrimaryButton(
    onClick = { salvar() },
    enabled = formularioValido,
) {
    Text("Salvar")
}

// Com ícone
NousPrimaryButton(
    onClick = { adicionar() },
) {
    Icon(imageVector = Icons.Default.Add, contentDescription = "Adicionar")
    Text("Adicionar item")
}
```

O consumidor fornece texto, ícone ou indicador de progresso e liga o estado `enabled` à validade ou ao processamento. O callback é encaminhado somente quando habilitado.

## Estados recomendados para teste

- Habilitado / desabilitado.
- Slot com texto.
- Composição com ícone e/ou indicador.
- Callback encaminhado somente quando habilitado.
- `onPrimary` nos dois temas (claro e escuro).

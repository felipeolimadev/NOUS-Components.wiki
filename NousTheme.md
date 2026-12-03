# NousTheme

**Pacote:** `com.felipeserver.nous.designsystem`

Instala `MaterialTheme`, `NousColors` e a tipografia editorial. Deve envolver todo consumo da biblioteca.

## Assinatura pública

```kotlin
@Composable
fun NousTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit,
)
```

## Parâmetros

| Parâmetro | Default | Descrição |
|-----------|---------|-----------|
| `darkTheme` | `isSystemInDarkTheme()` | Define se o tema escuro está ativo. |
| `content` | — | Conteúdo composto dentro do tema. |

## Mapeamento Material 3

| Papel Material | Valor claro | Valor escuro |
|----------------|-------------|--------------|
| `primary` | `Olive` (`#58664C`) | `Olive` (`#B8C99F`) |
| `onPrimary` | `Surface` (`#FBF9F4`) | `#252922` |
| `secondary` | `Clay` (`#944E37`) | `Clay` (`#E2A087`) |
| `background` | `Canvas` (`#F4F1E9`) | `Canvas` (`#20231E`) |
| `onBackground` | `Ink` (`#252922`) | `Ink` (`#F0EBDD`) |
| `surface` | `Surface` (`#FBF9F4`) | `Surface` (`#292D26`) |
| `onSurface` | `Ink` (`#252922`) | `Ink` (`#F0EBDD`) |
| `surfaceVariant` | `Muted` (`#ECE9E0`) | `Muted` (`#32372F`) |
| `onSurfaceVariant` | `Secondary` (`#64675F`) | `Secondary` (`#C1C2B7`) |
| `outline` | `Border` (`#DFDDD4`) | `Border` (`#484D43`) |

## Tipografia

Títulos editoriais em serifa (`displaySmall`, `headlineLarge`, `headlineMedium`) e controles em tipografia do sistema. Consulte [Design.md](https://github.com/felipeolimadev/NOUS-Components/blob/main/Design.md#tipografia) para a tabela completa.

## Exemplo de uso

```kotlin
NousTheme(darkTheme = false) {
    NousPrimaryButton(onClick = { salvar() }) {
        Text("Salvar")
    }
}
```

O consumidor mantém rótulos, estado das telas, encadeamento de callbacks, navegação e persistência.

## Estados recomendados para teste

- Tema claro e tema escuro.
- Fonte ampliada (escala de fonte maior).
- Leitura dos rótulos dos controles por leitor de tela.

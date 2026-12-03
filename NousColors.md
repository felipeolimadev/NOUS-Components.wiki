# NousColors

**Pacote:** `com.felipeserver.nous.designsystem`

Objeto público com getters `@Composable` para a paleta ativa (clara ou escura), fornecida via `CompositionLocal` (`LocalReaderPalette`) com fallback claro.

## Tokens públicos

| Token | Claro (ARGB) | Escuro (ARGB) | Papel observado |
|-------|--------------|---------------|-----------------|
| `Canvas` | `#F4F1E9` | `#20231E` | Fundo e opção em repouso |
| `Surface` | `#FBF9F4` | `#292D26` | Superfícies, cards e `onPrimary` claro |
| `Muted` | `#ECE9E0` | `#32372F` | Variante de superfície |
| `Ink` | `#252922` | `#F0EBDD` | Conteúdo principal |
| `Secondary` | `#64675F` | `#C1C2B7` | Conteúdo secundário |
| `Tertiary` | `#5C5E56` | `#A4A69B` | Conteúdo terciário |
| `Olive` | `#58664C` | `#B8C99F` | Cor primária, botão e contorno selecionado |
| `OliveSoft` | `#E4E8DB` | `#3B4634` | Fundo da opção selecionada |
| `Clay` | `#944E37` | `#E2A087` | Cor secundária no Material |
| `Border` | `#DFDDD4` | `#484D43` | Bordas neutras e `outline` |
| `Offline` | `#536B53` | `#B5CBAF` | Tom de estado offline exposto ao consumidor |
| `OfflineSoft` | `#E5EBE1` | `#354238` | Fundo de estado offline |
| `GlassVeil` | `#FBF9F4` / 0,68 | `#1E211C` / 0,58 | Véu padrão. O menu substitui seu alpha |
| `GlassVeilDense` | `#FBF9F4` / 0,88 | `#1E211C` / 0,80 | Véu denso. O menu opaco substitui seu alpha |
| `GlassHighlightTop` | `#FFFFFF` / 0,88 | `#FFFFFF` / 0,22 | Realce superior. A borda do menu substitui seu alpha |
| `GlassHighlightBottom` | `#DFDDD4` / 0,78 | `#484D43` / 0,78 | Realce inferior |
| `GlassInnerTop` | `#FFFFFF` / 0,45 | `#FFFFFF` / 0,10 | Realce interno superior |
| `GlassShadow` | `#000000` / 0,08 | `#000000` / 0,30 | Cor de sombra de vidro exposta ao consumidor |
| `GlassScrim` | `#000000` / 0,20 | `#000000` / 0,40 | Sobreposição de fundo |
| `GlassAccent` | `#E4E8DB` / 0,30 | `#3B4634` / 0,40 | Acento de vidro |

## Acesso

Cada token é um getter `@Composable`:

```kotlin
val cor = NousColors.Olive   // @Composable, use dentro de composables
```

A paleta é trocada por `NousTheme` via `darkTheme`. O consumidor não fornece a paleta diretamente; ela vem do tema.

## Exemplo de uso

```kotlin
NousTheme(darkTheme = dark) {
    Surface(color = NousColors.Surface) {
        Text("Conteúdo", color = NousColors.Ink)
    }
}
```

## Compatibilidade

Os valores Kotlin são a fonte de verdade. Verifique a resolução efetiva após mudanças na BOM ou no Material 3.

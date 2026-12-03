# Como usar NOUS Components

## Instalação em outro projeto

Adicione `:designsystem` como dependência de projeto no módulo consumidor:

```kotlin
// settings.gradle.kts (consumidor)
include("designsystem")
project(":designsystem").projectDir = file("../caminho/para/NOUS-Components/designsystem")
```

```kotlin
// build.gradle.kts do módulo consumidor
implementation(project(":designsystem"))
```

O exemplo de consumo (`:sample`) depende de `:designsystem` e importa somente a API pública.

## Exemplo mínimo

```kotlin
NousTheme(darkTheme = false) {
    NousPrimaryButton(onClick = { salvar() }) {
        Text("Salvar")
    }
}
```

## Com redução de transparência

```kotlin
var aberto by remember { mutableStateOf(false) }
var reduzir by remember { mutableStateOf(false) }

NousTheme(darkTheme = dark) {
    CompositionLocalProvider(LocalReduceTransparency provides reduzir) {
        Column {
            NousDropdownMenu(
                expanded = aberto,
                onDismissRequest = { aberto = false },
            ) {
                DropdownMenuItem(text = { Text("Opção 1") }, onClick = { aberto = false })
            }
        }
    }
}
```

## Responsabilidades do consumidor

- Rótulos e textos dos itens.
- Estado das telas (expansão, seleção, etc.).
- Encadeamento de callbacks.
- Navegação e persistência.
- Dimensões dos slots (largura, altura, padding).
- Preferência de redução de transparência e sua persistência.

## Estados recomendados para teste por componente

| Componente | Estados |
|------------|---------|
| `NousDropdownMenu` | Aberto/fechado, claro/escuro, transparência padrão e reduzida, acionador em repouso. |
| `NousOptionSurface` | Selecionada/não selecionada, padrão/compacta, nos dois temas. |
| `NousCard` | Largura restrita pelo pai, conteúdo curto e longo, padding do consumidor, fonte ampliada. |
| `NousPrimaryButton` | Habilitado/desabilitado, slot com texto, composição com ícone/indicador, callback somente quando habilitado. |

## Referências

- [README principal](https://github.com/felipeolimadev/NOUS-Components/blob/main/README.md)
- [Design.md](https://github.com/felipeolimadev/NOUS-Components/blob/main/Design.md)
- [docs/API.md](https://github.com/felipeolimadev/NOUS-Components/blob/main/docs/API.md)
- [docs/HANDOFF.md](https://github.com/felipeolimadev/NOUS-Components/blob/main/docs/HANDOFF.md)
- [AGENTS.md](https://github.com/felipeolimadev/NOUS-Components/blob/main/AGENTS.md)

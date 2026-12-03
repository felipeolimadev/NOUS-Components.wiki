# NOUS Components — Wiki

Biblioteca independente de componentes Jetpack Compose extraída fielmente do `designsystem` do NOUSReadItLater no SHA `be60a63c02a41c203dfbe71cbfd32c662353320f` (branch `liquid-glass`).

Este wiki cataloga cada componente público da biblioteca e explica como usá-lo em outros projetos Android Compose.

## Repositório

- Código: [`felipeolimadev/NOUS-Components`](https://github.com/felipeolimadev/NOUS-Components) (privado, branch `main`)
- Pacote público: `com.felipeserver.nous.designsystem`
- Módulos: `:designsystem` (biblioteca) e `:sample` (app de demonstração)

## Componentes catalogados

| Componente | Página | Descrição resumida |
|------------|--------|--------------------|
| `NousTheme` | [NousTheme](NousTheme.md) | Instala MaterialTheme, NousColors e tipografia editorial. |
| `NousColors` | [NousColors](NousColors.md) | Tokens de cor da paleta ativa via CompositionLocal. |
| `LocalReduceTransparency` | [LocalReduceTransparency](LocalReduceTransparency.md) | Preferência de redução de transparência do menu. |
| `NousDropdownMenu` | [NousDropdownMenu](NousDropdownMenu.md) | Menu suspenso da primitiva Material 3 `DropdownMenu`. |
| `NousOptionSurface` | [NousOptionSurface](NousOptionSurface.md) | Superfície de opção selecionável (padrão e compacta). |
| `NousCard` | [NousCard](NousCard.md) | Card de largura máxima com cantos arredondados. |
| `NousPrimaryButton` | [NousPrimaryButton](NousPrimaryButton.md) | Botão primário da primitiva Material 3 `Button`. |
| `NousToolbarActionGroup` | [NousToolbarActionGroup](NousToolbarActionGroup.md) | Grupo de ações em cápsula horizontal de vidro com superfície óptica compartilhada (Material 3 + Glimismo opcional). |

## Como consumir

Adicione `:designsystem` como dependência de projeto no módulo consumidor e envolva o consumo em `NousTheme`. Veja exemplos em cada página do componente e em [Como usar](Como-usar.md).

## Regras de manutenção

Sempre que um componente for adicionado, alterado ou removido em `:designsystem`, atualize este wiki, o `README.md` e o `AGENTS.md`, conforme descrito no [AGENTS.md](https://github.com/felipeolimadev/NOUS-Components/blob/main/AGENTS.md#cadastro-e-documenta%C3%A7%C3%A3o-de-componentes).

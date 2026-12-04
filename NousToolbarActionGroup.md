# NousToolbarActionGroup

Agrupa ações independentes numa superfície Material 3 compartilhada. A API atual declara um motor óptico, mas não o utiliza: não há renderização Glasmio no componente deste commit.

## Assinatura pública real

```kotlin
@Composable
fun NousToolbarActionGroup(
    modifier: Modifier = Modifier,
    enabled: Boolean = true,
    actions: List<NousToolbarAction>,
    selectedIndex: Int = -1,
    contentDescription: String? = null,
    opticalEngine: NousToolbarOpticalEngine = LocalNousToolbarOpticalEngine.current,
)

data class NousToolbarAction(
    val onClick: () -> Unit,
    val contentDescription: String? = null,
    val enabled: Boolean = true,
    val content: @Composable (Modifier, Boolean) -> Unit,
)

sealed interface NousToolbarOpticalEngine {
    object Fallback : NousToolbarOpticalEngine
}

val LocalNousToolbarOpticalEngine = staticCompositionLocalOf<NousToolbarOpticalEngine> {
    NousToolbarOpticalEngine.Fallback
}
```

Namespace: `com.felipeserver.nous.designsystem`. O slot recebe modificador e habilitação efetiva (`enabled` do grupo E da ação), sem `RowScope`.

## Exemplo compatível com a API atual

Este exemplo deliberadamente usa uma ação e largura controlada. A versão atual não distribui corretamente largura entre várias ações; uma lista maior é aceita pela API, mas requer correção e validação visual antes de uso em produção.

```kotlin
import androidx.compose.foundation.layout.size
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp
import com.felipeserver.nous.designsystem.*

@Composable
fun ToolbarExample(onOpen: () -> Unit) {
    NousTheme {
        NousToolbarActionGroup(
            modifier = Modifier.size(width = 120.dp, height = 48.dp),
            selectedIndex = -1,
            actions = listOf(
                NousToolbarAction(
                    onClick = onOpen,
                    // O texto do slot fornece o rótulo.
                    content = { actionModifier, actionEnabled ->
                        Text(
                            text = if (actionEnabled) "Abrir" else "Indisponível",
                            modifier = actionModifier,
                            color = if (actionEnabled) NousColors.Ink else NousColors.Secondary,
                        )
                    },
                ),
            ),
        )
    }
}
```

Para ícone sem texto, forneça `contentDescription` na ação e evite duplicar a descrição no ícone. Não adicione outro `clickable` ao slot: o callback já é encaminhado pelo componente.

## Especificações: implementado e pretendido

- Implementado: `Surface` com cantos de 22 dp e `NousColors.Surface`, claro `#FBF9F4`, escuro `#292D26`.
- Implementado: destaque `OliveSoft` (claro `#E4E8DB`, escuro `#3B4634`) para índice igual a `selectedIndex`; demais ações usam fundo transparente sobre a superfície opaca. O default `-1` não seleciona; índice fora da lista também não seleciona.
- Implementado: bloqueio de clique por ação via `enabled && action.enabled` e repasse desse valor ao conteúdo.
- Pretendido no KDoc, **não garantido pelo código**: cápsula de 44 dp, alvo de 48 × 48 dp por ação, ícones de 20–22 dp, fatias de largura igual e redução de opacidade quando desabilitado.
- `Row` e cada ação usam `fillMaxSize` com wrappers; não há `weight`, tamanho mínimo por ação ou altura fixa. Não interprete as dimensões do exemplo como padrão da biblioteca.
- Não existe tratamento especial de lista vazia: a superfície externa ainda pode ser clicável. Evite emitir o grupo sem ações.
- `LocalReduceTransparency` não é consultado. O fallback atual é opaco e permanece igual com essa preferência.
- A ordem é a lista no `Row`; a direção de layout depende do Compose. A variável `layoutDirection` é lida mas não usada em lógica própria. RTL, fonte ampliada e 1–4 ações ainda exigem validação no consumidor.

## Acessibilidade e limitações conhecidas

Cada ação usa `clickable` e descrição semântica (string vazia quando ausente). O grupo externo também registra um clique sem efeito e um rótulo padrão; isso pode criar um alvo acessível redundante. A seleção é apenas visual, sem propriedade semântica `selected`; não prometa anúncio de seleção. A aparência desabilitada depende do slot, pois o wrapper não reduz alpha.

O consumidor deve fornecer nomes distintos, acomodar fonte ampliada e verificar TalkBack, foco, alvos reais de toque e contraste em ambos os temas. O tamanho externo de 48 dp não assegura 48 dp para cada item numa lista. Estes problemas requerem alteração de código em outra rodada, não foram corrigidos pela documentação.

## Fallback e integração Glasmio

`NousToolbarOpticalEngine.Fallback` é a única implementação declarada. `LocalNousToolbarOpticalEngine` existe e pode fornecer esse objeto, mas `opticalEngine` é ignorado pelo corpo da função. A interface é `sealed`: o aplicativo consumidor não pode implementar um subtipo fora do módulo/pacote permitido pelo Kotlin. Portanto, não existe atualmente uma receita pública funcional para injetar Glasmio.

O Gradle declara `implementation("io.github.neoruaa.glasmio:glasmio-core:0.1.4")`, mas não há chamadas Glasmio neste componente. Backdrop sampling, refração, difusão e highlights ópticos são intenção documentada, não comportamento disponível. Integrar exige implementar o motor dentro da biblioteca e conectá-lo à renderização, com fallback e acessibilidade validados; isso está fora desta rodada de wiki.

## Fonte e validação

[Fonte Kotlin](https://github.com/felipeolimadev/NOUS-Components/blob/555c53df9a04cbaf9f250e7bacc81fa2ed646d6a/designsystem/src/main/java/com/felipeserver/nous/designsystem/NousToolbarActionGroup.kt). `main`: `555c53df9a04cbaf9f250e7bacc81fa2ed646d6a`.

Exemplo conferido estaticamente contra a assinatura; build e preview não executados nesta rodada documental. [Índice](Home) · [Dependências e licenças](Dependencias-e-Licencas).

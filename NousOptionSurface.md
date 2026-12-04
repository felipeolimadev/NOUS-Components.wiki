# NousOptionSurface

Superfície clicável de opção com estado de seleção controlado pelo consumidor.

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

## Exemplo

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.material3.Text
import com.felipeserver.nous.designsystem.*
import androidx.compose.runtime.*
import androidx.compose.foundation.layout.padding
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun OptionExample() {
    var selected by remember { mutableStateOf(false) }
    NousTheme {
        NousOptionSurface(
            selected = selected,
            onClick = { selected = !selected },
        ) {
            Text("Opção demonstrativa", Modifier.padding(16.dp))
        }
    }
}
```

## Especificações e estados

- Cantos 12 dp; `compact = true` usa 10 dp.
- Repouso: `Canvas` (claro `#F4F1E9`, escuro `#20231E`) e borda `Border` (claro `#DFDDD4`, escuro `#484D43`) de 1 dp.
- Selecionado: `OliveSoft` (claro `#E4E8DB`, escuro `#3B4634`) e borda `Olive` (claro `#58664C`, escuro `#B8C99F`). A borda tem 1,25 dp no padrão e 1 dp no compacto.
- Sem padding interno próprio; sem parâmetro `enabled`. O slot não possui escopo de layout.
- Opaco; não consulta `LocalReduceTransparency`.

## Acessibilidade

Define explicitamente a propriedade semântica `selected`; clique vem da `Surface` Material 3. Forneça um rótulo textual claro e confira o anúncio de seleção com TalkBack. O compacto altera os cantos, não deve justificar reduzir o alvo de toque. Valide fonte ampliada, seleção/repouso e ambos os temas no layout consumidor.

[Fonte Kotlin](https://github.com/felipeolimadev/NOUS-Components/blob/555c53df9a04cbaf9f250e7bacc81fa2ed646d6a/designsystem/src/main/java/com/felipeserver/nous/designsystem/NousSurfaces.kt)


## Fonte e validação

Documentação conferida no código de `main`, commit `555c53df9a04cbaf9f250e7bacc81fa2ed646d6a`. Exemplos revisados estaticamente; não foi executado build nem teste visual nesta rodada exclusivamente documental.

[Índice](Home) · [Dependências e licenças](Dependencias-e-Licencas)

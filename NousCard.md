# NousCard

Superfície sem interação própria para agrupar conteúdo.

## Assinatura pública

```kotlin
@Composable
fun NousCard(content: @Composable () -> Unit)
```

## Exemplo

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.material3.Text
import com.felipeserver.nous.designsystem.*
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.padding
import androidx.compose.ui.Modifier
import androidx.compose.ui.unit.dp

@Composable
fun CardExample() {
    NousTheme {
        NousCard {
            Column(Modifier.padding(16.dp)) {
                Text("Resumo")
                Text("Conteúdo demonstrativo")
            }
        }
    }
}
```

## Especificações e estados

- Preenche a largura disponível (`fillMaxWidth`); o pai limita a largura.
- Fundo `NousColors.Surface`: claro `#FBF9F4`, escuro `#292D26`.
- Cantos de 18 dp; borda 1 dp `NousColors.Border` (claro `#DFDDD4`, escuro `#484D43`).
- Sem padding interno prescrito; o consumidor organiza o slot, que não possui `ColumnScope`.
- Não possui parâmetros `modifier`, `selected`, `enabled` ou callback. Repouso é seu único estado próprio.
- É opaco; `LocalReduceTransparency` não altera este componente.

## Acessibilidade

O conteúdo fornece texto e semântica. Não atribua ação fictícia ao cartão. Evite altura fixa para acomodar fonte ampliada e teste textos longos nos dois temas. O exemplo usa padding do consumidor; não é um token obrigatório.

[Fonte Kotlin](https://github.com/felipeolimadev/NOUS-Components/blob/555c53df9a04cbaf9f250e7bacc81fa2ed646d6a/designsystem/src/main/java/com/felipeserver/nous/designsystem/NousSurfaces.kt)


## Fonte e validação

Documentação conferida no código de `main`, commit `555c53df9a04cbaf9f250e7bacc81fa2ed646d6a`. Exemplos revisados estaticamente; não foi executado build nem teste visual nesta rodada exclusivamente documental.

[Índice](Home) · [Dependências e licenças](Dependencias-e-Licencas)

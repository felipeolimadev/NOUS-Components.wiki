# NousDropdownMenu

Menu Material 3 com acabamento NOUS e redução de transparência optativa.

## Assinatura pública

```kotlin
@Composable
fun NousDropdownMenu(
    expanded: Boolean,
    onDismissRequest: () -> Unit,
    content: @Composable ColumnScope.() -> Unit,
)
```

`ColumnScope` pertence a `androidx.compose.foundation.layout`.

## Exemplo

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.material3.Text
import com.felipeserver.nous.designsystem.*
import androidx.compose.foundation.layout.Box
import androidx.compose.material3.DropdownMenuItem
import androidx.compose.material3.TextButton
import androidx.compose.runtime.*

@Composable
fun MenuExample() {
    var expanded by remember { mutableStateOf(false) }
    NousTheme {
        CompositionLocalProvider(LocalReduceTransparency provides true) {
            Box {
                TextButton(onClick = { expanded = true }) { Text("Opções") }
                NousDropdownMenu(
                    expanded = expanded,
                    onDismissRequest = { expanded = false },
                ) {
                    DropdownMenuItem(
                        text = { Text("Ação demonstrativa") },
                        onClick = { expanded = false },
                    )
                }
            }
        }
    }
}
```

## Especificações e estados

- Cantos 16 dp; sombra 6 dp; borda 1 dp `GlassHighlightTop.copy(alpha = .72f)`.
- Padrão: `GlassVeil.copy(alpha = .92f)`; redução: `GlassVeilDense.copy(alpha = 1f)`.
- A cópia substitui o alpha do token. RGB do fundo: claro `#FBF9F4`, escuro `#1E211C`; borda branca com alpha 0,72 em ambos os temas.
- `LocalReduceTransparency` tem default `false` e é fornecido pelo consumidor, sem detecção automática de preferência do sistema.
- O componente não recebe `modifier`; o pai ancora o menu. Estado aberto/fechado pertence ao consumidor; seleção pertence aos itens.

## Acessibilidade

Use itens Material 3 com rótulos claros e acionador identificável. Feche o menu em `onDismissRequest` e ao concluir a ação. Confira foco, retorno ao acionador, TalkBack, texto ampliado e limites da janela no aplicativo. A implementação delega comportamento de menu ao Material 3; não há resultado de teste de acessibilidade declarado nesta rodada.

[Fonte Kotlin](https://github.com/felipeolimadev/NOUS-Components/blob/555c53df9a04cbaf9f250e7bacc81fa2ed646d6a/designsystem/src/main/java/com/felipeserver/nous/designsystem/NousSurfaces.kt)


## Fonte e validação

Documentação conferida no código de `main`, commit `555c53df9a04cbaf9f250e7bacc81fa2ed646d6a`. Exemplos revisados estaticamente; não foi executado build nem teste visual nesta rodada exclusivamente documental.

[Índice](Home) · [Dependências e licenças](Dependencias-e-Licencas)

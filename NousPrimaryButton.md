# NousPrimaryButton

Botão Material 3 com a cor primária NOUS.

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

`RowScope` pertence a `androidx.compose.foundation.layout`.

## Exemplo

```kotlin
import androidx.compose.runtime.Composable
import androidx.compose.material3.Text
import com.felipeserver.nous.designsystem.*

@Composable
fun PrimaryButtonExample(onConfirm: () -> Unit) {
    NousTheme {
        NousPrimaryButton(onClick = onConfirm, enabled = true) {
            Text("Confirmar")
        }
    }
}
```

## Especificações e estados

- Container habilitado: `NousColors.Olive` (claro `#58664C`, escuro `#B8C99F`).
- Conteúdo: `MaterialTheme.colorScheme.onPrimary`; sob `NousTheme`, claro `#FBF9F4`, escuro `#252922`.
- Forma, padding, elevação e cores desabilitadas seguem os defaults de `Button` / `ButtonDefaults` da versão Material 3 resolvida; não são valores fixados por este wrapper.
- `enabled = false` impede o callback via Material 3. O consumidor mantém estado e lógica.
- Sem seleção própria ou loading embutido; o slot `RowScope` aceita texto, ícone ou indicador.
- Opaco; não consulta redução de transparência.

## Acessibilidade

O botão herda papel e semântica de habilitação do Material 3. Use texto de ação específico, evite descrição duplicada em ícones decorativos e confira alvos de toque após modificadores do consumidor. Teste habilitado/desabilitado, fonte ampliada e ambos os temas; não fixe altura que corte o rótulo.

[Fonte Kotlin](https://github.com/felipeolimadev/NOUS-Components/blob/555c53df9a04cbaf9f250e7bacc81fa2ed646d6a/designsystem/src/main/java/com/felipeserver/nous/designsystem/CaptureUiComponents.kt)


## Fonte e validação

Documentação conferida no código de `main`, commit `555c53df9a04cbaf9f250e7bacc81fa2ed646d6a`. Exemplos revisados estaticamente; não foi executado build nem teste visual nesta rodada exclusivamente documental.

[Índice](Home) · [Dependências e licenças](Dependencias-e-Licencas)

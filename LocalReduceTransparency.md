# LocalReduceTransparency

**Pacote:** `com.felipeserver.nous.designsystem`

`CompositionLocal<Boolean>` separado, default `false`, fornecido separadamente pelo consumidor com `CompositionLocalProvider`.

## Assinatura pública

```kotlin
val LocalReduceTransparency = staticCompositionLocalOf { false }
```

## Comportamento

Quando verdadeiro, o menu `NousDropdownMenu` usa o fundo opaco (`GlassVeilDense.copy(alpha = 1f)`) em vez do fundo translúcido padrão (`GlassVeil.copy(alpha = 0.92f)`).

A preferência, sua persistência e a configuração do motor permanecem no consumidor. A biblioteca apenas expõe o `CompositionLocal` e lê seu valor no menu.

## Exemplo de uso

```kotlin
NousTheme(darkTheme = dark) {
    CompositionLocalProvider(LocalReduceTransparency provides reduzirTransparencia) {
        NousDropdownMenu(
            expanded = aberto,
            onDismissRequest = { aberto = false },
        ) {
            // conteúdo do menu
        }
    }
}
```

## Estados recomendados para teste

- `false` (padrão): fundo translúcido do menu.
- `true` (reduzido): fundo opaco do menu.
- Nos dois temas (claro e escuro).

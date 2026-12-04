# Dependências e licenças

Versões declaradas na `main`, não uma afirmação de resolução de um build novo. Nenhum lockfile ou relatório Gradle resolvido foi produzido nesta rodada.

| Dependência | Declaração | Escopo em `:designsystem` | Licença verificada no upstream |
|---|---|---|---|
| Glasmio Core | `io.github.neoruaa.glasmio:glasmio-core:0.1.4` | `implementation` | Apache-2.0 |
| Compose BOM | `androidx.compose:compose-bom:2026.09.00` | `api(platform(...))` | AndroidX: Apache-2.0 |
| Compose UI | `androidx.compose.ui:ui` | `api`, versão pela BOM | Apache-2.0 |
| Compose tooling preview | `androidx.compose.ui:ui-tooling-preview` | `implementation`, versão pela BOM | Apache-2.0 |
| Material 3 | `androidx.compose.material3:material3:1.5.0` | `api`, versão explícita | Apache-2.0 |
| JUnit 4 | `junit:junit:4.13.2` | `testImplementation` | EPL-1.0 |
| Compose UI Test JUnit4 / manifest | `androidx.compose.ui:ui-test-junit4:1.7.3` e `ui-test-manifest:1.7.3` | `testImplementation` | Apache-2.0 |

A versão solicitada explicitamente e a BOM participam da resolução Gradle. Verifique `dependencyInsight` no ambiente de build para determinar a versão efetiva, especialmente nas dependências de teste 1.7.3. A presença do adaptador Compose JUnit4 não muda a licença EPL-1.0 do JUnit 4.

## Fontes de licença verificadas em 04/12/2026

- [Glasmio — LICENSE](https://github.com/NEORUAA/Glasmio/blob/main/LICENSE): Apache License 2.0.
- [AndroidX — LICENSE.txt](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/LICENSE.txt): Apache License 2.0; repositório de Compose e Material 3.
- [JUnit 4 — LICENSE-junit.txt](https://github.com/junit-team/junit4/blob/main/LICENSE-junit.txt): Eclipse Public License 1.0.

Estas verificações consultam os arquivos upstream nas branches indicadas. Não substituem uma auditoria dos POMs, arquivos NOTICE e dependências transitivas dos artefatos efetivamente distribuídos. Não atribua Apache-2.0 ao JUnit 4.

## Uso e distribuição

Preserve os arquivos de licença e avisos aplicáveis ao redistribuir dependências; confira os termos upstream e eventuais arquivos NOTICE no artefato. Esta página identifica licenças de terceiros, sem atribuir uma licença própria ao NOUS Components.

## Integração e ambiente

Glasmio é uma dependência declarada, mas a toolbar atual usa somente `Surface` Material 3; `opticalEngine` não é consumido e o tipo `sealed` não oferece implementação externa. Consulte [NousToolbarActionGroup](NousToolbarActionGroup) para o estado real e as limitações.

O catálogo também declara AGP 9.4.1, Kotlin 2.4.21 e Activity Compose 1.13.0 (usada pelo demo). Os repositórios configurados são Google Maven e Maven Central. A biblioteca usa `minSdk 31`, `compileSdk 37`, compatibilidade Java 11; não confundir com o JDK exigido pelo ambiente de build.

## Fontes do projeto

- [Catálogo de versões](https://github.com/felipeolimadev/NOUS-Components/blob/555c53df9a04cbaf9f250e7bacc81fa2ed646d6a/gradle/libs.versions.toml)
- [Build da biblioteca](https://github.com/felipeolimadev/NOUS-Components/blob/555c53df9a04cbaf9f250e7bacc81fa2ed646d6a/designsystem/build.gradle.kts)
- [Repositórios](https://github.com/felipeolimadev/NOUS-Components/blob/555c53df9a04cbaf9f250e7bacc81fa2ed646d6a/settings.gradle.kts)

Commit-base: `555c53df9a04cbaf9f250e7bacc81fa2ed646d6a`. [Índice](Home).

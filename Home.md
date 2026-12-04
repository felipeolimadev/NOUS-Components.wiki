# NOUS Components

Biblioteca Android Compose independente, namespace `com.felipeserver.nous.designsystem`. O consumidor mantém estado, rótulos, callbacks, navegação e persistência.

## Catálogo

- [NousToolbarActionGroup](NousToolbarActionGroup): ações e callbacks em superfície compartilhada; implementação atual usa Material 3 e possui limitações de layout documentadas.
- [NousDropdownMenu](NousDropdownMenu): menu com slot `ColumnScope` e redução de transparência.
- [NousOptionSurface](NousOptionSurface): opção selecionável, padrão ou compacta.
- [NousCard](NousCard): superfície de conteúdo com borda e largura disponível.
- [NousPrimaryButton](NousPrimaryButton): ação primária com slot `RowScope`.

## Consumo

Use `NousTheme { ... }` para aplicar os tokens claros/escuros. Em um projeto que inclua o módulo, declare `implementation(project(":designsystem"))`; não há coordenadas Maven publicadas verificadas nesta rodada. A biblioteca declara `minSdk = 31`, `compileSdk = 37` e compatibilidade Java 11. `:sample` contém fixtures separados.

[Dependências, versões declaradas e licenças](Dependencias-e-Licencas). [Guia de uso existente](Como-usar).

## Repositório

[NOUS-Components](https://github.com/felipeolimadev/NOUS-Components) · [Código da biblioteca](https://github.com/felipeolimadev/NOUS-Components/tree/main/designsystem).

**Estado desta preparação (04/12/2026):** a API GitHub informou `isPrivate: false`. A publicação foi suspensa porque a tarefa exige destino privado. Estas páginas permanecem no clone local da wiki para revisão; nenhuma visibilidade foi alterada.


## Fonte e validação

Documentação conferida no código de `main`, commit `555c53df9a04cbaf9f250e7bacc81fa2ed646d6a`. Exemplos revisados estaticamente; não foi executado build nem teste visual nesta rodada exclusivamente documental.

[Índice](Home) · [Dependências e licenças](Dependencias-e-Licencas)

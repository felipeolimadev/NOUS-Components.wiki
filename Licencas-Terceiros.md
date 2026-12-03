# Licenças de terceiros

O módulo `:designsystem` do NOUS Components depende de bibliotecas de terceiros para alguns recursos avançados.

## Glimismo

O módulo `:designsystem` depende do [Glasmio](https://github.com/NEORUAA/Glasmio) para efeitos ópticos de Liquid Glass (backdrop sampling, refração óptica, difusão, matrizes de luminosidade, highlights dependentes da geometria, sombras nativas, adaptação de aparência, feedback luminoso localizado e animações de pressão/liberação).

| Dependência | Versão | Licença | Atribuição |
|-------------|--------|---------|------------|
| Glasmio (`io.github.neoruaa.glasmio:glasmio-core`) | 0.1.4 | Apache 2.0 | [LICENSE](https://github.com/NEORUAA/Glasmio/blob/main/LICENSE) — preservar avisos de copyright e licença; concessão expressa de patentes pelos contribuidores. |

### Obrigações da Apache License 2.0

- Preservar avisos de copyright e licença em distribuições.
- Contribuidores concedem expressamente direitos de patente sobre suas contribuições.
- O uso do software é por conta e risco do usuário, sem garantias.

### Como o consumidor recebe o Glimismo

O consumidor **não precisa adicionar o Glísimo separadamente**. Ele é fornecido transitivamente via `:designsystem` (dependência `implementation`, não exposta na API pública). Os símbolos do Glimismo não vazam para a API pública da biblioteca; consumidores injetam um engine óptico opcional via `LocalNousToolbarOpticalEngine` quando desejam usar efeitos ópticos avançados.

## Referências

- [README principal](https://github.com/felipeolimadev/NOUS-Components/blob/main/README.md#licenças-de-terceiros)
- [Repositório do Glimismo](https://github.com/NEORUAA/Glasmio)
- [Licença Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)

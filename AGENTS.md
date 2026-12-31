# Kotatsu Parsers

O contrato público fica em `src/contract/`. As referências de compatibilidade são `api/parsers-api-v1.txt` e `api/parsers-api-v2.txt`. O fork acompanha a origem por `.github/workflows/sync-upstream.yml`.

Use `./gradlew check` para conferir o código e a compatibilidade da API. O resultado local e o funcionamento de uma fonte em tempo real são provas separadas. Para uma mudança de contrato, compare também o carregamento do pacote pelo aplicativo consumidor.

**Alcance e reversão** — um ajuste em uma fonte pode afetar a leitura naquele catálogo. Uma alteração na API pode afetar todos os consumidores. Ao comparar com a versão anterior, use o pacote e as referências de API da mesma revisão.

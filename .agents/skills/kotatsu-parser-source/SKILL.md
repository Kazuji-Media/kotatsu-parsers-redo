---
name: kotatsu-parser-source
description: "Use when adding a manga source parser, changing a source's selectors, domain, or data mapping, or diagnosing catalog, chapter, page, timeout, or WebView extraction behavior."
---

# Adicionar e validar fontes Kotatsu

Use este fluxo para mapear um site e entregar um parser cuja identidade, capacidades e leitura foram verificadas. Siga as etapas em ordem; uma fonte que compila ou aparece no app ainda não está validada para leitura.

## 1. Investigue o site

Antes de escrever Kotlin, abra o domínio e registre data, URL final, idioma, classificação adulta, necessidade de conta e intersticiais. Escolha uma obra pública com busca, detalhes, capítulos antigos e recentes e páginas legíveis. Registre URLs e títulos reproduzíveis.

Observe requests de catálogo, busca, filtros, detalhes, capítulos e imagens. Identifique HTML/API, paginação, lazy loading, cookies, headers, desafios e ações manuais. Inspecione o DOM após renderização: o markup inicial pode ter placeholders que JavaScript substitui. Guarde amostras mínimas sem cookies, tokens ou dados privados.

**Concluído quando:** há uma ficha da fonte com domínio observado, obra de referência, fluxo de requests e bloqueios conhecidos. Se o acesso depender de conta indisponível ou estiver bloqueado, registre o limite e mantenha a fonte pendente.

## 2. Escolha a implementação pela evidência

1. Reutilize uma família existente se HTML e requests forem compatíveis. Antes de mudar uma classe-base, confira outros parsers que dependem dela e cubra as variações com fixtures.
2. Crie um parser filho quando só domínio, seletores ou parâmetros mudarem.
3. Use `PagedMangaParser` para paginação por página, `SinglePageMangaParser` para uma fonte sem paginação e outra abstração quando o contrato exigir.
4. Prefira HTML/API direto quando fornece os dados necessários. Use `evaluateJs`/WebView quando o conteúdo depende de renderização e a inspeção não confirmar um endpoint equivalente.
5. Baseie seletores e requests em conteúdo observado. Anuncie só filtros e ordenações que o site realmente aplica.

Consulte `CONTRIBUTING.md` para o contrato da classe e exemplos. Para fonte PT-BR, consulte [PADRAO-PARSERS-PT-BR.md](../../../docs/PADRAO-PARSERS-PT-BR.md) antes de escolher uma família ou anunciar capacidades.

**Concluído quando:** cada método implementado corresponde a HTML/request observado, a escolha da classe-base está justificada e as alterações compartilhadas têm cobertura de regressão.

## 3. Preserve identidade e mapeie campos

- Declare `@MangaSourceParser` com ID, nome e idioma corretos. Pesquise aliases existentes antes de criar ID; ID participa da identidade persistida e mudar um ID pode separar favoritos e histórico.
- Confira a cadeia completa: anotação → `MangaParserSource` gerado/registrado → instância do parser → `Manga.source` e `MangaChapter.source`.
- Configure o host padrão em `configKeyDomain` e use `domain` em requests. IDs devem vir de caminho canônico relativo ou ID estável do site, nunca de posição, timestamp ou host variável.
- Ao enriquecer um `Manga`, preserve `id`, `url` e `source` e use `copy`. Resolva links relativos contra a base observada.
- Mapeie aliases, sinopse, autores, capas, tags, estado, rating e classificação adulta só quando houver dado. Ausência significa desconhecido; preserve dado anterior ao atualizar quando aplicável.
- Faça parsing de datas e números com formato/locale confirmado, inclusive formatos locais e números fracionários.
- `availableSortOrders`, `filterCapabilities` e `getFilterOptions` precisam corresponder ao comportamento real do request e do site.

**Concluído quando:** IDs são estáveis e únicos, o vínculo da fonte está consistente e cada campo/capacidade anunciados têm evidência.

## 4. Prove completude de capítulos e páginas

- Determine se capítulos vêm no HTML, em AJAX/API, em várias páginas ou em lista virtualizada. Quando existir total, compare com os itens extraídos e percorra até o fim.
- Aguarde sinal de hidratação/conclusão, não apenas o container ou contagem inicial. Diferencie vazio confirmado de placeholder, falha HTTP, desafio, resposta inesperada e timeout.
- Rejeite listas explicitamente incompletas ou contagens inconsistentes com erro contextual; não devolva parcial como sucesso.
- Extraia o número real do capítulo. Preserve zero, extras, frações, lacunas, branches e scanlators. Use `branch` para números sobrepostos e não use índice da lista como número.
- Preserve ordem e IDs únicos. `title` contém o título específico sem repetir número já separado.
- Retorne apenas páginas de leitura, na ordem correta. Resolva `src`, `data-src`, `srcset`, scripts ou payload conforme o site; exclua anúncios, placeholders, thumbnails e capas.
- Valide URLs de imagem com os mesmos headers, cookies e interceptors do app e confira o fluxo de download. URLs extraídas ainda podem falhar ao carregar.
- Para login ou intersticial que exige pessoa, use o contrato existente de autenticação/ação manual. Não reporte gate como lista vazia.

**Concluído quando:** a lista fecha com o total/condição de fim observada e um capítulo público retorna imagens válidas, completas, ordenadas e sem elementos alheios.

## 5. Limite esperas e preserve falhas

- Toda espera precisa de condição observável, timeout finito e diagnóstico com etapa/URL. Aumentar timeout sem identificar o estado final apenas posterga a falha.
- Para conteúdo dinâmico, espere cards, marcador de vazio, contagem final ou estabilidade comprovada. Teste dados que aparecem após o primeiro snapshot.
- Em WebView, defina timeout com base na hidratação observada e teste Promise aguardada e serialização do retorno. JavaScript não aguardado pode retornar cedo ou virar objeto vazio na ponte.
- Repropague `CancellationException`; não transforme cancelamento em erro comum. Prenda coroutines à operação e limite concorrência.
- Diferencie status HTTP, Cloudflare, login, HTML de erro, parse inválido e vazio legítimo. Use `ParseException` ou exceção específica com contexto.
- Faça retry limitado apenas para falhas transitórias observadas, sem duplicar resultados. Lotes devem ter concorrência limitada e preservar ordem.
- Reuse `runCatchingCancellable`, utilitários JSoup/rede, interceptor e cookie jar do projeto quando aplicável.

**Concluído quando:** vazio legítimo, timeout, cancelamento, bloqueio e resposta malformada são distintos e têm casos reproduzíveis.

## 6. Teste cada capacidade pelo contrato

Crie testes em `src/test/kotlin/org/koitharu/kotatsu/parsers/site/<idioma>/` com fixtures e contextos mockados para regressões determinísticas. Remova credenciais e dados privados das amostras. Asserte requests e resultados públicos, não apenas helpers privados; faça a fixture falhar para request inesperado.

Cubra as capacidades anunciadas com casos positivos e negativos:

| Área | Cobertura mínima |
| --- | --- |
| Registro | ID, nome, idioma, classificação, domínio e vínculo de source corretos |
| Catálogo/busca | páginas distintas sem duplicatas; termo presente/ausente; acentos; filtros anunciados; card sem capa opcional |
| Detalhes | dados ricos/mínimos; identidade preservada; rating, aliases, tags, estado e datas |
| Capítulos | listas pequenas/grandes; total completo/incompleto; paginação/AJAX; ordem, IDs, frações, extras e branches |
| Leitor | ordem de páginas; atributos lazy; ads/placeholder excluídos; zero imagens falha com erro claro |
| Rede/coroutines | domínio alternativo, URLs relativas, headers/cookies, erros, retry limitado e cancelamento |
| WebView/gates | conteúdo atrasado, Promise/serialização, timeout, desafio e ação manual |

Confira `src/test/kotlin/org/koitharu/kotatsu/parsers/MangaSources.kt`: smoke live seleciona fontes pelo nome do enum `MangaParserSource`; sem `-PmangaSources`, nenhum caso live é selecionado. Mock de `evaluateJs` testa o script, mas não comprova renderização Android. Para fontes WebView, use teste instrumentado no Kazuji.

**Concluído quando:** cada capacidade anunciada tem cenário de sucesso e falha; cada regressão histórica aplicável tem teste determinístico.

## 7. Valide em camadas e registre o resultado

1. Rode a classe de fixture focada e depois a suíte local com `./gradlew test`. Use o JDK configurado pelo projeto (JDK 17 atualmente).
2. Faça smoke live só para IDs explícitos. Use o comando e os filtros documentados em `CONTRIBUTING.md`; rede, proteção, localização e disponibilidade tornam o resultado variável.
3. Registre separadamente fixture, smoke live e validação no APK. Para cada uma, anote commit do parser incluído, fonte, obra, etapa, URL, horário e resultado; não registre credenciais.
4. Na integração Kazuji, confira pin/commit, registro/enum da fonte e qual teste foi selecionado. Build com dependência local valida o checkout local; build com artefato remoto pode validar outro código.
5. No emulador/APK, pesquise a obra, abra detalhes, capítulos antigo e recente, confira páginas no leitor e download/offline quando disponível. Isso valida WebView, cookies, headers, download e exibição reais.
6. Se o ambiente falhar por caminho Windows não ASCII, download Gradle/JitPack, cache, ADB ou boot, registre o bloqueio e qual código foi efetivamente testado; isso não prova sucesso nem falha do parser.

**Concluído quando:** há resultado separado para fixtures, rede e APK, com commit incluído e bloqueios funcionais explicitados.

## 8. Feche com estado por capacidade

Use estes estados: **implementada e verificada**, **ausente no site**, **pendente** ou **requer ação do usuário**. Só declare leitura validada quando páginas reais carregarem e forem exibidas no leitor. Busca e capítulos sem imagens não bastam.

Registre ID, nome exibido, domínio, família, commit, capacidades verificadas/ausentes, obra de referência, resultado de leitura/download e instruções para repetir. Se domínio ou template mudou, remapeie. Para histórico e casos PT-BR detalhados, consulte [STATUS-LEITORDEMANGA-MANGASBRASUKAS.md](../../../docs/STATUS-LEITORDEMANGA-MANGASBRASUKAS.md) e [PADRAO-PARSERS-PT-BR.md](../../../docs/PADRAO-PARSERS-PT-BR.md).

**Concluído quando:** outra pessoa consegue reproduzir os passos e distinguir o que passou, falhou ou aguarda acesso externo.

## Regressões recorrentes já observadas

- Catálogo lido antes da hidratação retornou vazio; testar cards que aparecem após o primeiro snapshot.
- Contagem inicial `0 capítulos` virou sucesso vazio; esperar a lista/contagem final e rejeitar metadados incompletos.
- Card sem capa derrubou busca apesar de capa opcional; testar campos opcionais ausentes.
- Lista extensa excedeu o tempo esperado; extração em lotes com total/capturados foi coberta com amostras pequenas, médias e grandes (10, 50 e 250 capítulos).
- Leitor de Mangás e Mangas Brasukas encontraram Dandadan e capítulos, mas o gate Cloudflare/bloqueador impediu confirmar imagens reais. Reconhecer o gate e pedir ação manual é sucesso de tratamento de erro, não validação do leitor.
- Mock JVM com HTML fixo não detectou timing real de WebView; QuickJS sem `document/window` não comprova integração Android.
- Falha de conversão JSON→texto de erro mostrou que resposta malformada deve ser testada separadamente de resultado vazio.
- Build pode parar antes do parser por acento no path, dependência/cache, ADB/emulador ou crash da tela inicial do app; mantenha o resultado da integração distinto do teste do parser.

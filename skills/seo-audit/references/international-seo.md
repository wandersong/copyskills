# SEO internacional: checklist de auditoria, evidências e fontes

Checagens de auditoria para SEO internacional e localização (veja o [checklist de auditoria](#audit-checklist)) e as evidências detalhadas por trás delas, organizadas por tema com URLs de fontes e citações-chave.

## Sumário
- [Hreflang](#hreflang)
- [Canonicalização e i18n](#canonicalization--i18n)
- [Sitemaps internacionais](#international-sitemaps)
- [Estrutura de URL](#url-structure)
- [Qualidade do conteúdo entre localidades](#content-quality-across-locales)
- [Checklist de auditoria](#audit-checklist)

---

## Hreflang

### Métodos de posicionamento

O Google aceita três métodos equivalentes: `<link>` em HTML no `<head>`, cabeçalhos HTTP `Link` e elementos `<xhtml:link>` no sitemap XML. O Google confirmou que nenhum método tem prioridade sobre os outros.

O Google combina sinais do HTML e dos sitemaps. Se o mesmo par idioma-região aponta para URLs diferentes entre os métodos, o Google descarta esse par em vez de adivinhar.

- [Google Search Central: Localized Versions](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [SEJ: Google Combines Hreflang Signals](https://www.searchenginejournal.com/google-combines-hreflang-signals-from-html-sitemaps/389219/)

### Exigência de reciprocidade

A documentação do Google diz: "If page X links to page Y, page Y must link back to page X. If not, those annotations may be ignored or not interpreted correctly." (Se a página X linka para a página Y, a página Y precisa linkar de volta para a X. Se não, essas anotações podem ser ignoradas ou mal interpretadas.)

Toda página deve incluir a si mesma (autorreferência) no conjunto de hreflang. A falta de autorreferência é o erro nº 1 encontrado nas auditorias da Semrush. Um estudo com 374.756 domínios constatou que 67% das implementações de hreflang tinham problemas.

- [Google Search Central: Localized Versions](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Semrush: 9 Common Hreflang Errors](https://www.semrush.com/blog/hreflang-errors/)
- [SE Land: 31% of International Websites Contain Hreflang Errors](https://searchengineland.com/study-31-of-international-websites-contain-hreflang-errors-395161)

### x-default

É um fallback recomendado para usuários de idioma/região sem correspondência, não uma condição obrigatória para que as anotações de idioma sejam válidas. Reporte a ausência dele como uma recomendação de design quando um fallback for útil, em vez de declarar a implementação inteira de hreflang inválida.

Introduzido em abril de 2013. Designa a página de fallback para usuários cujo idioma/região não corresponde a nenhuma variante declarada. Pode apontar para a mesma URL de uma das alternativas específicas de idioma. Se usado, inclua-o de forma consistente no conjunto completo de anotações de cada página de variante.

- [Google Blog: x-default hreflang](https://developers.google.com/search/blog/2013/04/x-default-hreflang-for-international-pages)
- [Google Blog: How x-default can help you (2023)](https://developers.google.com/search/blog/2023/05/x-default)

### Códigos de idioma e região

Idioma: ISO 639-1 (2 letras). Região: ISO 3166-1 Alpha 2 (2 letras). Formato: `language[-script][-region]`.

Não é possível especificar um código de região sozinho. Erros comuns: `en-UK` (deveria ser `en-GB`), `es-419` (não é ISO 3166-1). Um estudo constatou que 8,9% dos sites que usam hreflang contêm códigos de idioma inválidos.

- [Google Search Central: Localized Versions](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [SE Land: 31% Study](https://searchengineland.com/study-31-of-international-websites-contain-hreflang-errors-395161)

### Hreflang em escala (20+ localidades)

Com 20 localidades, o hreflang no `<head>` do HTML adiciona ~1,5 KB por página sem nenhum benefício para o usuário. O hreflang baseado em sitemap não tem impacto algum de desempenho em tempo de execução. Os elementos filhos `<xhtml:link>` NÃO contam para o limite de 50.000 URLs do sitemap (só os elementos `<loc>` contam).

John Mueller recomenda concentrar o hreflang nas páginas que recebem tráfego no idioma errado, não em todas: "I wouldn't do it for any of the other pages of the site because it's so complex & hard to manage." (Eu não faria isso nas outras páginas do site porque é complexo e difícil de gerenciar.)

- [SERoundtable: Child Elements Don't Count](https://www.seroundtable.com/google-child-elements-dont-count-towards-sitemap-url-limit-34377.html)
- [SERoundtable: Where To Focus Hreflang](https://www.seroundtable.com/using-hreflang-34127.html)
- [Yoast: hreflang Ultimate Guide](https://yoast.com/hreflang-ultimate-guide/)

### Google vs. Bing

O Bing trata o hreflang como um "sinal fraco". O Bing se apoia na meta tag `content-language`, no atributo HTML `lang`, nos ccTLDs e na localização do servidor. O Yandex aceita hreflang como o Google.

Para os dois mecanismos: implemente o hreflang (Google/Yandex) + `<html lang="...">` + `<meta http-equiv="content-language">` (Bing).

- [Digital Ready Marketing: Bing Doesn't Use Hreflang](https://digitalreadymarketing.com/bing-doesnt-use-hreflang-annotation-what-does-it-use/)
- [Yoast: hreflang Ultimate Guide](https://yoast.com/hreflang-ultimate-guide/)

---

## Canonicalização e i18n

### Escolha os canonicals por conteúdo e idioma

Use canonicals autorreferenciais para páginas de localidade distintas, inclusive conteúdo genuinamente traduzido. Não consolide traduções em idiomas diferentes só porque descrevem o mesmo produto.

Para páginas regionais parecidas ou duplicadas **no mesmo idioma**, o Google recomenda escolher um canonical preferido e usar anotações `hreflang` consistentes. Por exemplo, um conteúdo equivalente em alemão em `example.de/` e `example.com/de/` pode compartilhar um canonical preferido; não é obrigatório que cada URL regional tenha canonical para si mesma.

- [Google: Handling duplicate multilingual/multi-regional pages](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites#handling-duplicate-pages-with-multilingualmulti-regional-sites)
- [Google: Consolidate Duplicate URLs](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)

### Alinhe os sinais de canonical e hreflang

Mantenha os alvos de canonical e os clusters de `hreflang` consistentes com a estratégia escolhida de conteúdo/idioma. O `hreflang` identifica alternativas localizadas; não obriga o Google a indexar cada URL de forma independente. Canonicals são sinais para o processo de seleção do Google, não garantia de indexação.

O canonical preferido precisa ser uma URL dentro do cluster de `hreflang`. O Google ignora o `hreflang` em uma URL que tem canonical para outra.

- [Google: Consolidate Duplicate URLs](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)

### Variantes regionais quase duplicadas

Mueller (Office Hours de 2023): "If the content is completely the same, and we can't tell any difference, then for simplicity and user experience we may just show one version -- even if hreflang is present." (Se o conteúdo é totalmente igual e não conseguimos ver diferença, por simplicidade e experiência do usuário podemos mostrar apenas uma versão, mesmo que haja hreflang.)

O Google pode consolidar conteúdo regional idêntico ou quase duplicado apesar do `hreflang`. Use a estratégia de canonical preferido no mesmo idioma acima quando apropriado; não prometa que canonicals autorreferenciais ou diferenças cosméticas manterão todas as URLs regionais indexadas.

- [International Web Mastery: Same-Language Duplicate Pages](https://internationalwebmastery.com/blog/how-google-handles-canonicalization-of-same-language-duplicate-near-duplicate-pages/)
- [Google: Managing Multi-Regional Sites](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)

### Paginação entre localidades

Google: "Don't use the first page of a paginated sequence as the canonical page. Instead, give each page its own canonical URL." (Não use a primeira página de uma sequência paginada como página canônica. Em vez disso, dê a cada página a sua própria URL canônica.) Cada página paginada em cada localidade recebe um canonical autorreferencial. O `rel="next/prev"` foi descontinuado em março de 2019.

- [Google: Pagination Best Practices](https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading)

---

## Sitemaps internacionais

### Estrutura

Cada entrada `<url>` inclui alternativas `<xhtml:link>` para cada localidade. Exige o namespace `xmlns:xhtml="http://www.w3.org/1999/xhtml"`.

Divida os sitemaps por tipo de conteúdo, não por localidade. Dividir por localidade gera problemas de manutenção, porque o sitemap de cada localidade precisa referenciar todas as outras (exigência de reciprocidade).

- [Google Search Central: Localized Versions](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Lumar: How Google Handles Hreflang](https://www.lumar.io/office-hours/hreflang/)

### Limites de tamanho

50.000 URLs / 50 MB sem compactar por sitemap. Só os elementos `<loc>` contam para o limite de 50 mil. Mas com 20 alternativas de hreflang por entrada, o limite de 50 MB do arquivo vira o gargalo. Planeje de 2.000 a 5.000 URLs por sitemap ao usar hreflang completo.

- [Google: Build and Submit a Sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
- [SERoundtable: Sitemap 50,000 Limit](https://www.seroundtable.com/google-sitemap-50-000-limit-based-on-location-urls-not-alternative-urls-33843.html)

### Envio

Envie o índice de sitemaps no Search Console E referencie-o no robots.txt. Os sitemaps filhos podem ser enviados separadamente para relatórios por sitemap.

- [Google: Build and Submit a Sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)

### Ressalva do Next.js

O `alternates.languages` do Next.js NÃO inclui automaticamente um `<xhtml:link>` autorreferencial para a URL do `<loc>`. Você precisa incluir explicitamente o idioma da própria URL do `<loc>` no objeto `languages`.

- [Next.js Docs: sitemap.xml](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap)

---

## Estrutura de URL

### Estratégias comparadas

O Google trata subdiretórios e subdomínios de forma equivalente. Mueller: "From our point of view...they say subdomains and subdirectories are essentially equivalent." (Do nosso ponto de vista, subdomínios e subdiretórios são essencialmente equivalentes.)

Parâmetros de URL (`?lang=en`) são explicitamente "Not recommended" (não recomendados) segundo a documentação do Google.

- [Google: Managing Multi-Regional Sites](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)

### Idioma padrão

Mueller recomenda: defina `/` como x-default e coloque cada idioma em seu próprio prefixo. Sem marcar `/` como x-default, "to Google it can look like '/' is a separate page from the others." (Para o Google, pode parecer que '/' é uma página separada das outras.)

- [Google Blog: x-default](https://developers.google.com/search/blog/2023/05/x-default)
- [Google Blog: Creating the Right Homepage](https://developers.google.com/search/blog/2014/05/creating-right-homepage-for-your)

### Negociação de conteúdo / redirecionamentos por IP

O Google desaconselha fortemente páginas adaptáveis por localidade. O Googlebot rastreia a partir de IPs dos EUA e não envia cabeçalhos Accept-Language. São exigidas URLs separadas + hreflang.

- [Google: Locale-Adaptive Pages](https://developers.google.com/search/docs/specialty/international/locale-adaptive-pages)

### Consistência da barra final

Mueller: a barra final é "a significant part of the URL and will change the URL if it's there or not." (uma parte significativa da URL e altera a URL conforme esteja presente ou não.) Escolha um formato para todos os caminhos de localidade, links internos, canonicals, hreflang e sitemaps.

Mueller (2025): "Consistency is the biggest technical SEO factor." (A consistência é o maior fator de SEO técnico.)

- [SERoundtable: Consistency Is The Biggest Technical SEO Factor](https://www.seroundtable.com/google-consistency-seo-40427.html)

### Geotargeting no Search Console

O relatório de Segmentação Internacional (International Targeting) foi descontinuado. O Google agora se apoia inteiramente no hreflang, na análise do idioma do conteúdo e nos padrões de links. Você pode adicionar propriedades de subdiretório para relatórios por localidade.

- [Google Support: International Targeting Deprecated](https://support.google.com/webmasters/answer/12474899?hl=en)

### Modos de localidade dos frameworks

Use `localePrefix: 'always'` (next-intl) ou equivalente. Nunca esconda a localidade das URLs: o Google precisa de URLs únicas por idioma. Usar o modo `'never'` desativa por completo os links alternativos.

- [next-intl: Routing Configuration](https://next-intl.dev/docs/routing/configuration)
- [Next.js Discussion #18419](https://github.com/vercel/next.js/discussions/18419)

---

## Qualidade do conteúdo entre localidades

### Conteúdo traduzido automaticamente (posição de 2025)

O Google removeu em meados de 2025 uma orientação antiga que desaconselhava conteúdo traduzido automaticamente. Posição atual: "Our policies do not strictly define content that has been translated by AI as spam." (Nossas políticas não definem estritamente como spam o conteúdo traduzido por IA.) A política de abuso de conteúdo em escala menciona a tradução como um possível vetor, mas não a proíbe.

O Reddit escalou traduções por IA para mais de 35 idiomas com o conhecimento do Google. A distinção-chave é a intenção e a qualidade, não o método.

- [Google Spam Policies](https://developers.google.com/search/docs/essentials/spam-policies)
- [Glenn Gabe: Auto-Translating Content](https://www.gsqi.com/marketing-blog/auto-translating-content-google-scaled-content-abuse/)
- [SE Land: Reddit AI Translations](https://searchengineland.com/google-comments-on-reddits-use-of-ai-to-translate-its-pages-456908)

### Páginas de localidade fracas (thin)

Google: "Localized versions of a page are only considered duplicates if the main content of the page remains untranslated." (Versões localizadas de uma página só são consideradas duplicatas se o conteúdo principal da página permanece sem tradução.) Páginas com apenas o boilerplate traduzido são agrupadas como duplicatas.

NÃO use noindex para páginas de localidade indesejadas (desperdiça crawl budget). Não faça canonical de traduções distintas para outro idioma apenas para esconder conteúdo fraco. Melhor abordagem: não crie páginas de localidade que você não consegue tornar genuinamente úteis.

- [Google: Localized Versions](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Google: Crawl Budget Management](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget)

### Impacto do sistema de conteúdo útil (Helpful Content)

Incorporado ao ranqueamento principal em março de 2024. Sinal para o site todo: "any content -- not just unhelpful content -- on sites determined to have relatively high amounts of unhelpful content overall is less likely to perform well in Search." (qualquer conteúdo, não só o conteúdo inútil, em sites considerados com uma quantidade relativamente alta de conteúdo inútil tem menos chance de ter bom desempenho na Busca.)

Páginas traduzidas de baixa qualidade podem derrubar o site inteiro. É o argumento mais forte contra criar páginas de localidade que não sejam genuinamente úteis.

- [Google Blog: Helpful Content Update](https://developers.google.com/search/blog/2022/08/helpful-content-update)
- [Amsive: What Changed in 2024](https://www.amsive.com/insights/seo/googles-helpful-content-update-ranking-system-what-happened-and-what-changed-in-2024/)

### Tradução parcial

Google: "Translating only the boilerplate text of your pages while keeping the bulk of your content in a single language...can create a bad user experience." (Traduzir apenas o texto boilerplate das páginas e manter a maior parte do conteúdo em um único idioma... pode criar uma experiência ruim para o usuário.) O Google usa o conteúdo visível (não o atributo lang) para determinar o idioma da página.

Traduza TODO o conteúdo de uma página se você criar uma versão de localidade. Metadados sem tradução (title, description) no idioma errado reduzem o CTR.

- [Google: Managing Multi-Regional Sites](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)

### Crawl budget

Só é preocupação para sites com 1 milhão ou mais de páginas ou 10 mil ou mais de páginas alteradas diariamente. Mas as URLs alternativas (alvos de hreflang) consomem crawl budget. Links de hreflang quebrados desperdiçam orçamento E invalidam os sinais.

- [Google: Crawl Budget Management](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget)
- [Google Blog: Crawl Budget](https://developers.google.com/search/blog/2017/01/what-crawl-budget-means-for-googlebot)

### Sinais específicos de localidade

O Google identifica a audiência por: "local addresses and phone numbers on the pages, the use of local language and currency, links from other local sites, or signals from your Business Profile." (endereços e telefones locais nas páginas, o uso de idioma e moeda locais, links de outros sites locais ou sinais do seu Perfil da Empresa.)

- [Google: Managing Multi-Regional Sites](https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites)

---

## Checklist de auditoria

As checagens a executar durante uma auditoria. As seções acima trazem as evidências e as fontes de cada uma.

### Hreflang

Três métodos de posicionamento equivalentes: `<link>` em HTML no `<head>`, cabeçalhos HTTP `Link`, `<xhtml:link>` no sitemap XML. Se usar mais de um, eles precisam concordar: sinais conflitantes fazem o Google descartar aquele par. Para 10+ localidades, prefira o baseado em sitemap (sem peso na página, sem custo por requisição).

**Verifique:**
- Entrada autorreferencial em toda página (a página precisa se incluir no conjunto de hreflang)
- Links recíprocos (se A aponta para B, B precisa apontar de volta para A, ou ambos são ignorados)
- Códigos válidos: idioma ISO 639-1 + região ISO 3166-1 Alpha 2 opcional (por ex., `en`, `en-GB`, nunca `en-UK`)
- Considere `x-default` para usuários de idioma/região sem correspondência, apontando para um fallback apropriado; ele é recomendado, não obrigatório para que outras anotações válidas funcionem.
- Todas as URLs-alvo retornam 200, são indexáveis e correspondem à sua URL canônica
- Nenhum código idioma-região duplicado apontando para URLs diferentes

**Erros comuns:** entradas autorreferenciais ausentes. Sem tag de retorno / links unidirecionais. Códigos inválidos como `en-UK` (use `en-GB`). Alvos não canônicos, 404 ou bloqueados. Anotações conflitantes entre HTML e sitemap. Reporte as URLs e relações afetadas; não infira que uma anotação quebrada invalida todos os outros pares recíprocos. O Google ainda pode processar relações bidirecionais válidas. Veja a [orientação do Google sobre páginas localizadas](https://developers.google.com/search/docs/specialty/international/localized-versions#guidelines-for-all-methods).

**Em escala:** os filhos `<xhtml:link>` não contam para o limite de 50 mil URLs do sitemap, mas o limite de 50 MB do arquivo vira o gargalo (planeje 2 mil a 5 mil URLs por arquivo com hreflang completo). Concentre o hreflang nas páginas que recebem tráfego no idioma errado: não é exigido em toda página. Para o Bing: complemente com `<html lang>` e `<meta http-equiv="content-language">` (o Bing trata o hreflang como sinal fraco).

### Canonicalização em sites multilíngues

- Cada página de localidade deve ter canonical para si mesma (por ex., `/ar/page` com canonical para `/ar/page`)
- Nunca faça canonical entre localidades (francês para inglês): isso suprime totalmente a localidade não canônica
- A URL canônica precisa aparecer no conjunto de hreflang: se não aparecer, todo o hreflang é ignorado
- O canonical prevalece sobre o hreflang quando entram em conflito
- Protocolo/domínio devem ser consistentes entre canonical, hreflang e sitemap (`https` + a mesma variante de domínio)
- Páginas de localidade paginadas: canonical autorreferencial por página (nunca faça canonical da página 2+ para a página 1)

**Erros comuns:** todas as localidades com canonical para o inglês (mata a indexação), URL canônica fora do conjunto de hreflang (ignorada em silêncio), incompatibilidade de protocolo entre canonical e hreflang, CMS definindo canonical de página interna para a homepage.

### Sitemaps internacionais

**Verifique:**
- Namespace `xmlns:xhtml` no `<urlset>`, cada `<url>` inclui `<xhtml:link>` para todas as localidades, inclusive ela mesma
- Se um fallback for necessário, inclua uma alternativa `x-default` apropriada; todas as URLs absolutas (protocolo completo + domínio)
- Índice de sitemaps no Search Console e no robots.txt; dividido por tipo de conteúdo, não por localidade

**Ressalva do Next.js:** o `alternates.languages` NÃO inclui automaticamente um `<xhtml:link>` autorreferencial para a URL do `<loc>`: você precisa adicionar a localidade atual explicitamente.

### Estrutura de URL por localidade

**Recomendado:** subdiretórios (`/en/`, `/ar/`). **Aceitável:** subdomínios ou ccTLDs. **Não recomendado:** parâmetros de URL (`?lang=en`).

**Verifique:**
- Estratégia consistente de prefixo de localidade; todas as localidades com prefixo (esconder a localidade das URLs impede o Google de distinguir as versões)
- URL raiz tratada como `x-default` com redirect, ou servindo o conteúdo da localidade padrão
- Sem negociação de conteúdo por IP/Accept-Language (Googlebot: IPs dos EUA, sem cabeçalho Accept-Language)
- Consistência de barra final + maiúsculas/minúsculas entre caminhos de localidade, canonicals, hreflang e sitemaps
- Redirects 301 do formato não canônico para o canônico

**Nota:** o relatório de Segmentação Internacional do Search Console foi descontinuado. O geotargeting se apoia no hreflang, nos sinais de conteúdo e nos padrões de links.

### Qualidade do conteúdo entre localidades

**Qualidade da tradução:**
- Conteúdo traduzido por IA não é inerentemente spam (posição do Google em 2025), mas traduções em escala e de baixo valor podem acionar a política de abuso de conteúdo em escala
- O Google usa o conteúdo visível para determinar o idioma: traduza TODO o conteúdo da página (title, description, headings, corpo), não só o boilerplate
- Traduzir apenas o template/navegação enquanto o conteúdo principal permanece no idioma original cria duplicatas

**Páginas de localidade fracas (thin):**
- O sistema de conteúdo útil atua no site inteiro: muitas páginas de localidade fracas podem suprimir o ranqueamento de páginas fortes também
- Não use noindex em localidades fracas (desperdiça crawl budget) nem canonical entre localidades (conflita com o hreflang)
- Melhor abordagem: não crie páginas de localidade que você não consegue tornar genuinamente úteis

**Verifique:**
- Todas as páginas de localidade têm o conteúdo principal totalmente traduzido (não só a interface)
- Nenhum conteúdo quase idêntico entre localidades ("Duplicate, Google chose different canonical" no GSC)
- Hreflang apenas para localidades com conteúdo genuíno e demanda de busca
- Sinais localizados: moeda, formato de telefone, endereços quando aplicável
- Links de hreflang quebrados (404s, redirects) desperdiçam crawl budget E invalidam os clusters de hreflang

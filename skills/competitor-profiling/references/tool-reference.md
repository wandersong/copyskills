# Referência de Ferramentas MCP para Perfil de Concorrentes

Referência rápida das ferramentas MCP do Firecrawl e do DataForSEO usadas no perfil de concorrentes.

## Conteúdo
- Ferramentas do Firecrawl (raspagem de sites)
- Ferramentas do DataForSEO (SEO e dados de mercado)
- Ordem de Execução Recomendada
- Tratamento de Erros

---

## Ferramentas do Firecrawl

### firecrawl_map
**Finalidade**: descobrir todas as URLs do site de um concorrente para identificar as páginas-chave.
**Quando usar**: primeiro passo para todo concorrente, antes de raspar as páginas individuais.
**Saída principal**: lista de URLs com seus tipos/caminhos de página.
**Dica**: procure caminhos que contenham `/pricing`, `/features`, `/about`, `/customers`, `/integrations`, `/blog`, `/changelog`.

### firecrawl_scrape
**Finalidade**: extrair o conteúdo de uma única página como markdown limpo.
**Quando usar**: depois do mapeamento, raspe cada página-chave individualmente.
**Saída principal**: conteúdo da página em markdown: headlines, texto do corpo, dados estruturados.
**Dica**: raspe a homepage primeiro; ela revela posicionamento, público e prova social de uma vez só.

**Dados estruturados (modo JSON)**
**Finalidade**: extrair dados estruturados de uma página usando um schema; peça o formato `json` na chamada de scrape.
**Quando usar**: quando você precisa de pontos de dados específicos em formato consistente (por exemplo, detalhes dos planos de preço, listas de features).
**Dica**: defina um schema claro do que quer extrair; é mais confiável do que interpretar markdown bruto.

### firecrawl_search
**Finalidade**: buscar na web conteúdo específico sobre um concorrente.
**Quando usar**: para encontrar páginas de reviews, cobertura de imprensa ou menções ao concorrente que não estão no site dele.
**Exemplos de consultas**:
- `"[Competitor Name]" site:g2.com`
- `"[Competitor Name]" review`
- `"[Competitor Name]" funding OR raised`

### firecrawl_crawl
**Finalidade**: rastrear várias páginas de um site em uma única operação.
**Quando usar**: perfis completos em que você quer analisar muitas páginas (por exemplo, todas as páginas de features, todos os posts do blog). Mais caro; use com seletividade.
**Dica**: defina limites de páginas para não rastrear sites inteiros. Mire padrões de URL específicos.

---

## Ferramentas do DataForSEO MCP

### Inteligência no Nível do Domínio

#### backlinks_summary
**Finalidade**: obter autoridade do domínio, total de backlinks, domínios de referência e spam score.
**Entrada**: domínio-alvo (por exemplo, `competitor.com`)
**Métricas principais**: `domain_rank`, `total_backlinks`, `referring_domains`, `backlinks_spam_score`

#### backlinks_referring_domains
**Finalidade**: listar os principais domínios de referência; mostra de onde vem a autoridade de links.
**Entrada**: domínio-alvo + limite
**Métricas principais**: por domínio: `rank`, `backlinks`, nome do `domain`

#### dataforseo_labs_google_domain_rank_overview
**Finalidade**: visão geral da busca orgânica: tráfego, palavras-chave, valor do tráfego.
**Entrada**: domínio-alvo
**Métricas principais**: `organic_count` (palavras-chave), `organic_traffic` (mensal estimado), `organic_cost` (valor do tráfego em US$)

#### dataforseo_labs_google_ranked_keywords
**Finalidade**: para quais palavras-chave um domínio ranqueia, com as posições.
**Entrada**: domínio-alvo
**Métricas principais**: por palavra-chave: `keyword`, `position`, `search_volume`, `url` (página que ranqueia)
**Dica**: ordene por tráfego para encontrar as palavras-chave de maior valor deles.

#### dataforseo_labs_google_keywords_for_site
**Finalidade**: palavras-chave relevantes para um domínio; mais amplo que as ranqueadas, inclui oportunidades.
**Entrada**: domínio-alvo
**Métricas principais**: `keyword`, `search_volume`, `competition`, `cpc`

### Análise Competitiva

#### dataforseo_labs_google_competitors_domain
**Finalidade**: encontrar os concorrentes orgânicos mais próximos de um domínio por sobreposição de palavras-chave.
**Entrada**: domínio-alvo
**Métricas principais**: `domain`, `avg_position`, `intersections` (palavras-chave em comum), `full_domain_rank`
**Dica**: pode revelar concorrentes em que o usuário não tinha pensado.

#### dataforseo_labs_google_domain_intersection
**Finalidade**: encontrar palavras-chave em que dois domínios ranqueiam; mostra a concorrência direta.
**Entrada**: dois domínios-alvo
**Métricas principais**: `keyword`, posição de cada domínio, `search_volume`
**Dica**: use para comparar o domínio do usuário com o de cada concorrente.

#### dataforseo_labs_google_relevant_pages
**Finalidade**: encontrar as páginas mais importantes de um domínio por tráfego orgânico.
**Entrada**: domínio-alvo
**Métricas principais**: `page`, `metrics` (tráfego, palavras-chave por página)
**Dica**: revela a estratégia de conteúdo deles, ou seja, quais páginas geram mais valor.

### Detecção de Tecnologia

#### domain_analytics_technologies_domain_technologies
**Finalidade**: detectar a stack de tecnologia que um domínio usa.
**Entrada**: domínio-alvo
**Métricas principais**: tecnologias agrupadas por categoria (CMS, analytics, marketing, pagamentos etc.)

### Aprofundamento em Backlinks

#### backlinks_backlinks
**Finalidade**: listar backlinks individuais para um domínio.
**Entrada**: domínio-alvo + limite
**Métricas principais**: `url_from`, `url_to`, `anchor`, `domain_from_rank`, `is_new`

#### backlinks_bulk_ranks
**Finalidade**: comparar o rank de vários domínios de uma só vez.
**Entrada**: array de domínios-alvo
**Métricas principais**: `domain_rank` por domínio
**Dica**: use para a tabela comparativa de resumo.

---

## Ordem de Execução Recomendada

### Varredura Rápida (por concorrente)

```
1. firecrawl_map → get site URLs
2. In parallel:
   a. firecrawl_scrape → homepage
   b. firecrawl_scrape → pricing page
   c. dataforseo_labs_google_domain_rank_overview → organic metrics
   d. backlinks_summary → domain authority
3. Synthesize into abbreviated profile
```

### Perfil Completo (por concorrente)

```
1. firecrawl_map → get site URLs
2. In parallel (batch 1 — scraping):
   a. firecrawl_scrape → homepage
   b. firecrawl_scrape → pricing page
   c. firecrawl_scrape → features page(s)
   d. firecrawl_scrape → about page
   e. firecrawl_scrape → customers/case studies page
   f. firecrawl_scrape → integrations page
3. In parallel (batch 2 — SEO data):
   a. dataforseo_labs_google_domain_rank_overview
   b. dataforseo_labs_google_ranked_keywords
   c. backlinks_summary
   d. backlinks_referring_domains
   e. dataforseo_labs_google_relevant_pages
   f. dataforseo_labs_google_competitors_domain
4. In parallel (batch 3 — optional extras):
   a. domain_analytics_technologies_domain_technologies
   b. firecrawl_search → G2/Capterra reviews
   c. dataforseo_labs_google_domain_intersection (vs. user's domain)
5. Synthesize into full profile
```

### Vários Concorrentes (3 ou mais)

```
1. Map all competitor sites in parallel
2. Scrape all homepages in parallel, then pricing pages in parallel
3. Pull domain_rank_overview for all in parallel
4. Pull backlinks_bulk_ranks for all at once
5. Build profiles in sequence (synthesis requires focus)
6. Build summary comparison last
```

---

## Tratamento de Erros

| Problema | Ação |
|-------|--------|
| Raspagem do Firecrawl retorna vazio/bloqueado | Tente com `firecrawl_browser_create` para sites com muito JavaScript |
| Página de preços não encontrada no mapa | Procure `/pricing`, `/plans`, `/packages`; alguns sites usam caminhos diferentes |
| DataForSEO não retorna dados para o domínio | O domínio pode ser novo ou pequeno demais; registre "dados insuficientes" no perfil |
| Limite de requisições atingido | Espace as requisições; priorize primeiro os dados de maior valor |
| Raspagem da página de reviews bloqueada | Use `firecrawl_search` para encontrar versões em cache ou fontes de reviews alternativas |

---

## Stack Alternativa: Outra Fonte de Dados de SEO + WebFetch

Se o Firecrawl ou o DataForSEO não estiverem disponíveis, use a fonte de dados de SEO que estiver conectada (Ahrefs ou Semrush MCP, Ubersuggest MCP ou similar) para SEO e dados de mercado, e o **WebFetch** para raspar páginas. O mapeamento de ferramentas abaixo usa o Ubersuggest MCP como exemplo prático; os mesmos campos se aplicam às outras. A cobertura é um pouco menos abrangente (sem mapeamento de site, sem extração estruturada, sem detecção de tecnologia), mas suficiente para varreduras rápidas e para a maior parte do perfil competitivo.

### Quando usar cada stack

| Capacidade | Primária (preferida) | Alternativa |
|---|---|---|
| Raspagem de páginas | Firecrawl MCP | WebFetch (nativo do Claude Code) |
| Descoberta de URLs do site | `firecrawl_map` | Testar caminhos comuns manualmente |
| Métricas de SEO | DataForSEO MCP | Ubersuggest MCP |
| Dados de backlinks | Ferramentas de backlinks do DataForSEO | Ubersuggest `backlinks_overview` + `linking_domains` |
| Detecção de tecnologia | `domain_analytics_technologies_domain_technologies` | Indisponível na stack alternativa |
| Mineração de reviews | `firecrawl_search` → G2/Capterra | WebFetch direto nas URLs do G2/Capterra |

Verifique quais MCPs estão disponíveis no início de cada sessão e escolha a stack de acordo. Se as duas estiverem disponíveis, prefira a primária.

---

### WebFetch (alternativa ao Firecrawl)

**Finalidade**: buscar e ler qualquer página pública da web como texto.
**Nativo do**: Claude Code; não exige MCP.
**Limitação em relação ao Firecrawl**: sem mapeamento de site (descoberta de URLs); sem extração estruturada; pode não renderizar bem páginas com muito JavaScript.

Como o WebFetch não mapeia as URLs de um site, teste manualmente os caminhos comuns de cada concorrente:

| Tipo de página | Caminhos a testar |
|---|---|
| Homepage | `https://[domain]/` |
| Preços | `/pricing`, `/plans`, `/packages`, `/pricing-plans` |
| Sobre | `/about`, `/about-us`, `/company`, `/team` |
| Features / Produto | `/features`, `/product`, `/platform`, `/solutions` |
| Clientes | `/customers`, `/case-studies`, `/clients`, `/success-stories` |
| Integrações | `/integrations`, `/apps`, `/connect` |
| Blog | `/blog`, `/resources`, `/insights` |

Busque a homepage primeiro. Os links de navegação dela costumam revelar os caminhos reais das páginas de preços, features e sobre; use esses em vez de adivinhar.

---

### Ferramentas do Ubersuggest MCP (alternativa ao DataForSEO)

Mapeamento a partir dos equivalentes do DataForSEO:

#### domain_overview
**Equivalente no DataForSEO**: `dataforseo_labs_google_domain_rank_overview`
**Finalidade**: estimativa de tráfego orgânico do domínio, número de palavras-chave, nota do domínio e resumo de backlinks em uma só chamada.
**Entrada**: `root_domain` (por exemplo, `competitor.com`), `country` (padrão: `us`)
**Métricas principais**: `domain_score`, `organic_monthly_traffic`, `organic_keywords`, `paid_keywords`

#### backlinks_overview
**Equivalente no DataForSEO**: `backlinks_summary`
**Finalidade**: autoridade do domínio, total de backlinks, número de domínios de referência.
**Entrada**: `root_domain`
**Métricas principais**: `domain_authority`, `total_backlinks`, `referring_domains`

#### linking_domains
**Equivalente no DataForSEO**: `backlinks_referring_domains`
**Finalidade**: lista dos principais domínios que linkam para o alvo; mostra de onde vem a autoridade de links.
**Entrada**: `root_domain`

#### domain_keywords
**Equivalente no DataForSEO**: `dataforseo_labs_google_ranked_keywords`
**Finalidade**: palavras-chave para as quais o domínio ranqueia, com posição e volume de busca estimado.
**Entrada**: `root_domain`, `country`
**Dica**: ordene por tráfego para encontrar as palavras-chave de maior valor deles.

#### domain_top_pages
**Equivalente no DataForSEO**: `dataforseo_labs_google_relevant_pages`
**Finalidade**: páginas que geram mais tráfego orgânico; revelam a estratégia de conteúdo.
**Entrada**: `root_domain`, `country`

#### competitors (Ubersuggest)
**Equivalente no DataForSEO**: `dataforseo_labs_google_competitors_domain`
**Finalidade**: encontrar concorrentes orgânicos por sobreposição de palavras-chave; pode revelar rivais em que o usuário não tinha pensado.
**Entrada**: `root_domain`, `country`

---

### Ordem de Execução Recomendada (Ubersuggest + WebFetch)

#### Varredura Rápida (por concorrente)

```
1. WebFetch competitor homepage → extract nav links to find real page paths
2. In parallel:
   a. WebFetch pricing page (from nav or probe /pricing)
   b. domain_overview → traffic + keyword count + domain score
   c. backlinks_overview → domain authority
3. Synthesize into abbreviated profile
```

#### Perfil Completo (por concorrente)

```
1. WebFetch homepage → extract nav links
2. In parallel (scraping):
   a. WebFetch pricing page
   b. WebFetch features/product page
   c. WebFetch about page
   d. WebFetch customers/case studies page
   e. WebFetch blog index (content strategy signals)
3. In parallel (SEO data):
   a. domain_overview
   b. backlinks_overview
   c. domain_keywords
   d. domain_top_pages
   e. linking_domains
   f. competitors
4. Synthesize into full profile
```

#### Vários Concorrentes (3 ou mais, stack alternativa)

```
1. WebFetch all homepages in parallel
2. WebFetch pricing pages in parallel (use paths from homepage navs)
3. Pull domain_overview for all in parallel
4. Pull backlinks_overview for all in parallel
5. Build profiles in sequence; build summary last
```

### Tratamento de Erros (stack alternativa)

| Problema | Ação |
|---|---|
| WebFetch retorna vazio ou uma página de erro | Tente a variante `https://www.[domain]/`; se o site for renderizado por JS, registre isso no perfil |
| Página de preços não encontrada nos caminhos comuns | Confira o HTML de navegação da homepage atrás do link de preços antes de desistir |
| Conteúdo dinâmico aparece como "0" ou em branco | Contadores renderizados por JavaScript (número de funcionários, de clientes, estatísticas ao vivo) retornam valores de placeholder via WebFetch: registre a lacuna e sinalize como "renderizado por JS, valor não confirmado" no perfil. Use o modo browser do Firecrawl se o valor for crítico. |
| Ubersuggest não retorna dados para o domínio | O domínio pode ser novo ou pequeno demais; registre "dados insuficientes" no perfil |
| Ferramenta do Ubersuggest indisponível | Verifique a conexão do MCP; recorra ao WebFetch das páginas de SEO/imprensa do concorrente, só para sinais qualitativos |

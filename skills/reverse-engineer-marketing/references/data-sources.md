# Fontes de Dados para um Teardown

De onde vem a evidência de cada etapa. A skill é agnóstica quanto à ferramenta de dados de busca e tráfego: use o que o usuário tiver, mas mantenha um fornecedor por curva. Os posts sociais vêm do ScrapeCreators ou do Apify. As fontes gratuitas vêm primeiro. Informe o custo de uma chamada paga antes de fazê-la e mantenha um total acumulado contra o teto.

**Quanto custa uma rodada.** O modo Quick pode ficar em US$ 0 se usar apenas o script incluído e verificações manuais. As chamadas pagas de um teardown completo (histórico de tráfego, palavras-chave por URL, backlinks, coletas de anúncios e redes sociais) devem ser cotadas como uma faixa antes da primeira chamada paga e acompanhadas contra o teto (padrão: US$ 5). Informe ao usuário o número esperado de chamadas pagas e a faixa em dólares para este alvo antes da etapa 2. Se a faixa estourar o teto, mude para Quick ou peça para aumentá-lo. A faixa típica fica em branco até ser preenchida a partir de uma rodada medida em um site nomeado, registrando o custo real do fornecedor. Não chute um valor.

## Conteúdo
- O script incluído
- Fontes gratuitas
- Busca, tráfego e backlinks
- Menções e citações em IA
- Posts sociais e bibliotecas de anúncios
- Transcrições
- Navegador e caixa de entrada para entrar por dentro
- Os dados do próprio usuário
- Quando uma fonte falha

---

## O Script Incluído

`scripts/teardown.mjs` (Node 18+, sem dependências, sem chaves de API) cobre a evidência gratuita:

| Comando | O que devolve |
|---|---|
| `site <domain>` | Toda URL do sitemap, agrupada por família de páginas, com prefixos de idioma unificados |
| `stack <domain> --months 24` | Pixels de anúncios, analytics, testes, indicação e scripts de ciclo de vida, com o primeiro mês em que cada um aparece nas capturas mensais do Wayback |
| `history <url> --months 24` | Meses em que os preços listados de uma página mudaram, com o link do arquivo para cada um |
| `hero <url> --months 24` | Meses em que o headline, o título ou a meta description da home mudaram, com links do arquivo |
| `sitemap-growth <domain> --months 24` | Tamanho do sitemap por mês e quando cada família de páginas apareceu pela primeira vez |
| `dns <domain>` | Ferramentas de e-mail (SPF, MX), verificações de domínio e as plataformas por trás de subdomínios comuns de marketing |
| `subdomains <domain>` | Subdomínios a partir dos logs de certificados com datas da primeira aparição, filtrando nomes de preview e staging |
| `ads <name> --domain <domain>` | Links para as bibliotecas de anúncios da Meta, Google, LinkedIn e TikTok da empresa |
| `sc-ads <name> --domain <domain>` | Anúncios ativos da Meta, Google e TikTok via ScrapeCreators (precisa de `SCRAPECREATORS_API_KEY`; `--dry-run` mostra as requisições) |
| `detect <domain>` | Prováveis pacotes de setor com os motivos (scripts, texto da página, tipos de schema) |
| `shopify <domain>` | Catálogo público da Shopify: produtos com datas de criação, preços e sinalizações de promoção, ordem de mais vendidos, apps instalados |
| `experiments <domain>` | Ferramentas de teste no lado do cliente, além de nomes legíveis de configuração do Optimizely e GrowthBook |
| `phones <url>` | Números de telefone na página, ferramentas de rastreamento de chamadas e URLs de teste com UTM para uma verificação no navegador |
| `filings <company>` | Documentos da SEC de empresas de capital aberto e registros Form D de captação (precisa de um contato em `--ua` ou `SEC_USER_AGENT`) |
| `cfpb <company>` | Reclamações de consumidores da CFPB por mês, com os principais produtos e problemas |
| `fdic <bank>` | Ativos, depósitos e número de funcionários trimestrais da FDIC |
| `jobs <domain>` | Vagas abertas de um quadro público do Greenhouse, Lever ou Ashby: funções, canais de marketing contratados, ferramentas citadas, idiomas |
| `reviews <app> --domain <domain>` | Reviews da App Store: volume e nota por mês, termos que pendem para reviews de 1-2 estrelas, reviews baixas recentes (`--from file.csv` para qualquer outra fonte) |
| `adoption --npm <pkg> --pypi <pkg> --github <owner/repo>` | Downloads mensais de npm e PyPI e histórico de stars do GitHub (as stars precisam de `GITHUB_TOKEN`) |
| `compare <domain> <domain> ... --you <domain>` | Vários concorrentes lado a lado: o que todos fazem, o que só um faz, o que o usuário não tem (modo Landscape) |
| `moves` | Lift por cluster de movimentos e canais líderes (etapa 7) |
| `diff` | Movimentos de um log novo que não estavam no antigo (modo Watch) |

Limites a declarar nas notas de método:
- O `stack` só enxerga scripts no código-fonte da página. Tags carregadas por um gerenciador de tags ou depois de um banner de consentimento não aparecem, então a ausência de um pixel não prova que o canal não foi usado.
- O primeiro mês do `stack` é a primeira captura mensal com o script. Se for igual ao mês inicial da janela (`present_at_start`), a ferramenta já estava lá.
- Quando um site bloqueia buscas por script, `detect`, `experiments` e `phones` leem a captura mais recente dele no Wayback e dizem isso em `source`. O script não se disfarça para passar por um bloqueio.
- O `history` lê preços do HTML. Páginas que renderizam preços com JavaScript aparecem em `no_prices`. Abra essas capturas manualmente.

## Fontes Gratuitas

| Fonte | Use para |
|---|---|
| O site do alvo | Preços, fluxo de cadastro, documentação, datas do changelog, páginas de parceiros e afiliados, selos |
| Wayback Machine | Quando páginas e famílias de páginas apareceram pela primeira vez: `web.archive.org/cdx/search/cdx?url=target.com/templates/*&output=json&collapse=urlkey` lista as URLs arquivadas com as datas |
| Bibliotecas de anúncios | Anúncios ativos, datas de veiculação e landing pages (links do `ads`) |
| Google Trends | Interesse relativo pela marca por mês, quando não há volume de buscas pela marca |
| Assistentes de IA | As verificações de respostas de IA da etapa 2, feitas manualmente |
| Operadores de busca | `"made with target"`, `site:reddit.com "target"`, `site:target.com/compare` |
| Página de carreiras e quadros públicos de vagas | Vagas abertas para a verificação de contratação (`jobs`) |
| APIs da App Store, npm, PyPI e GitHub | Reviews (`reviews`), downloads e stars (`adoption`) |

## Busca, Tráfego e Backlinks

Use qualquer uma destas que o usuário já tenha. Escolha uma para a curva e mantenha-a em toda a janela e para o domínio do próprio usuário na etapa 8.

| Fonte | Histórico mensal | Palavras-chave por URL | Backlinks e âncoras | Acesso |
|---|---|---|---|---|
| [DataForSEO](../../../tools/integrations/dataforseo.md) | Visão histórica de ranking | Palavras-chave ranqueadas | Resumo de backlinks, âncoras | Paga por chamada; CLI no repositório |
| [Semrush](../../../tools/integrations/semrush.md) | Histórico de tráfego orgânico | Posições orgânicas | Backlinks, âncoras | Assinatura; MCP |
| [Ahrefs](../../../tools/integrations/ahrefs.md) | Histórico de tráfego orgânico | Palavras-chave orgânicas | Domínios de referência, âncoras | Assinatura; MCP |
| [Similarweb](../../../tools/integrations/similarweb.md) | Visitas e fontes de tráfego por mês | Principais palavras-chave | - | Assinatura |
| [RankParse](../../../tools/integrations/rankparse.md) | - | - | Backlinks, tech stack | Paga por chamada |

Para tech stack além do código-fonte da página, a [TheirStack](../../../tools/integrations/theirstack.md) infere ferramentas a partir de vagas e também cobre a verificação de contratação. Para notícias, investimentos e menções, a [Exa](../../../tools/integrations/exa.md) busca na web por significado. Gateways de dados multifornecedor (uma chave, vários fornecedores, cobrança por chamada) estão listados no [registro de ferramentas](../../../tools/REGISTRY.md).

## Menções e Citações em IA

Use o rastreador de prompts que o usuário tiver conectado. Ele dá share of voice e citações ao longo do tempo, que podem entrar na linha do tempo ao lado do tráfego. Rode o mesmo conjunto de prompts para o alvo e para o usuário.

| Opção | Observações |
|---|---|
| Rastreadores de prompts | Peec AI, Otterly, ZipTie, LLMrefs, Profound, Omnia, Ahrefs Brand Radar, Semrush. Veja a tabela de ferramentas de monitoramento na skill **ai-seo** |
| [Magister](https://magistermarketing.com?ref=marketingskills) | Roda verificações de visibilidade em IA e relatórios de citações entre assistentes a partir do workspace conectado |
| Verificações manuais | A alternativa gratuita: faça de três a cinco perguntas de comprador no ChatGPT, Perplexity, Gemini e Google AI Overviews; registre a ordem em que as marcas são citadas e as páginas referenciadas |

*Divulgação: a Magister foi criada por Corey Haines, que mantém este repositório.*

## Posts Sociais e Bibliotecas de Anúncios

| Necessidade | [ScrapeCreators](../../../tools/integrations/scrapecreators.md) | [Apify](../../../tools/integrations/apify.md) |
|---|---|---|
| Vídeos e Shorts do YouTube | `/v1/youtube/channel-videos`, `/v1/youtube/channel/shorts` | Actors de scraper do YouTube |
| Vídeos do TikTok | `/v3/tiktok/profile/videos` | Actors de scraper do TikTok |
| Posts do Instagram | `/v2/instagram/user/posts` | Actors de scraper do Instagram |
| Posts do X | `/v1/twitter/user-tweets` | Actors de scraper do X |
| Menções no Reddit | `/v1/reddit/search` | Actors de scraper do Reddit |
| Anúncios da Meta | `/v1/facebook/adLibrary/company/ads` | Actors da Meta Ad Library |
| Anúncios do Google | `/v1/google/company/ads` | Actors do Google Ads Transparency |
| Anúncios do TikTok | `/v1/tiktok/ad-library/search` | Actors de anúncios do TikTok |
| Posts e anúncios do LinkedIn | Não usado | Não usado |

- O **ScrapeCreators** é uma chave com um único estilo de resposta entre as plataformas, o que agiliza as coletas por canal. Cobrado em créditos.
- O **Apify** serve para coletas em volume, execuções agendadas e plataformas que o ScrapeCreators não cobre. Cada actor tem sua própria entrada e preço; leia a página dele primeiro.
- **LinkedIn:** leia a página da empresa, os posts de funcionários e a Biblioteca de Anúncios do LinkedIn manualmente. Este repositório não faz scraping do LinkedIn.
- As URLs de mídia expiram. Baixe thumbnails e capas na mesma execução da coleta.
- A YouTube Data API (gratuita com uma chave) e o JSON público do Reddit são alternativas válidas quando não há fonte paga configurada.

## Transcrições

Para a etapa 4 (vozes do time) e a busca de anúncios em podcasts da etapa 5:

| Fonte | Caminho |
|---|---|
| YouTube, TikTok, vídeo no X | Endpoints de transcrição do ScrapeCreators, ou as legendas do próprio YouTube |
| Podcasts | A tag `podcast:transcript` do feed, o upload do programa no YouTube, ou uma API de busca de podcasts (Listen Notes, Podscan) se o usuário tiver uma chave; caso contrário, baixe o áudio e transcreva localmente |

## Navegador e Caixa de Entrada para Entrar por Dentro

Para a etapa 3, com a aprovação do usuário para cada ação:

| Necessidade | Opções |
|---|---|
| Um navegador que o agente conduz e do qual tira screenshots | Claude in Chrome, agent-browser, [Browserbase](../../../tools/integrations/browserbase.md) |
| Uma caixa de entrada para a sequência de e-mails | Um endereço ou alias dedicado no domínio do próprio usuário |

## Os Dados do Próprio Usuário

Para a etapa 8:

| Fonte | O que acrescenta |
|---|---|
| [Google Search Console](../../../tools/integrations/google-search-console.md) | Impressões e cliques por família de páginas; se o usuário tem as famílias vencedoras do alvo |
| [GA4](../../../tools/integrations/ga4.md), [PostHog](../../../tools/integrations/posthog.md), [Plausible](../../../tools/integrations/plausible.md) | Mix de canais e conversão de cadastro |
| [Google Ads](../../../tools/integrations/google-ads.md), [Meta Ads](../../../tools/integrations/meta-ads.md) | Quais redes o usuário opera e o que funciona nelas |
| As contas sociais do usuário | A mesma coleta de conteúdo da etapa 6, para uma comparação lado a lado |

Compare os números reais do usuário apenas entre si. Contra o alvo, use a estimativa do mesmo fornecedor para os dois domínios.

## Quando uma Fonte Falha

- **Página bloqueada:** tente uma outra rota (outro fetcher, a cópia do Wayback). Continua bloqueada → liste nas notas de método e siga em frente.
- **Erro de endpoint:** tente uma outra fonte para o mesmo trabalho. Continua falhando → marque o item como "indisponível". Nunca estime.
- **Sem histórico:** se uma ferramenta só devolve dados atuais, diga que a curva está indisponível antes de determinada data. Não costure outro fornecedor.

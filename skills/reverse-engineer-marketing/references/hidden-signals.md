# Sinais Ocultos

A etapa 5 por completo: evidências que a maioria dos teardowns nunca examina. Infraestrutura, arquivos históricos e pegadas de terceiros revelam movimentos que a empresa nunca anunciou, muitas vezes com datas exatas. Quase tudo é gratuito.

## Conteúdo
- Infraestrutura
- Arquivos históricos
- Promoção paga
- Contadores de crescimento fora do site
- Como eles enxergam o mercado

---

## Infraestrutura

| Sinal | Comando ou fonte | O que mostra |
|---|---|---|
| **Registros DNS** | `teardown.mjs dns <domain>` | Remetentes de e-mail via SPF e MX (HubSpot, Customer.io, SendGrid), verificações de domínio de ferramentas conectadas (Meta Business, TikTok, Stripe, fornecedores de IA) e as plataformas por trás de `go.`, `help.`, `docs.`, `community.` e outros subdomínios de marketing |
| **Logs de certificados** | `teardown.mjs subdomains <domain>` | Cada subdomínio com a data de emissão do primeiro certificado, geralmente dias antes do lançamento: ferramentas gratuitas, vitrines, programas de criadores, campanhas, páginas enterprise, novos produtos |
| **Scripts da página** | `teardown.mjs stack <domain>` | Pixels de anúncios, analytics, testes A/B, ferramentas de afiliados e de ciclo de vida, datados a partir de homes arquivadas |
| **Parâmetros UTM** | Links nos posts, anúncios, e-mails e páginas de parceiros deles | Como nomeiam campanhas (`utm_source=newsletter_sponsor`, `utm_campaign=q3_creator`), o que mostra como organizam os canais e quais parceiros rastreiam |
| **robots.txt e llms.txt** | `target.com/robots.txt`, `/llms.txt` | Quais crawlers de IA eles permitem e se publicam um resumo legível por IA ou arquivos para agentes (veja **ai-seo**) |

Cada novo subdomínio, verificação e ferramenta de e-mail é um movimento candidato. Date-o, rotule-o como Inferido e confirme com uma segunda fonte quando puder: um novo subdomínio `creators.` mais uma página de programa de criadores é Observado.

## Arquivos Históricos

| Sinal | Comando ou fonte | O que mostra |
|---|---|---|
| **Histórico de headlines** | `teardown.mjs hero <domain> --months 24` | Toda mudança no H1, título e meta description da home. Mudanças de posicionamento datadas contra a curva. Mudanças guiadas por palavra-chave ("Construa algo" → "Construtor de Apps com IA") significam que a busca passou a orientar o posicionamento |
| **Histórico de preços** | `teardown.mjs history <url>/pricing` | Quando preços e planos mudaram |
| **Crescimento do sitemap** | `teardown.mjs sitemap-growth <domain>` | Tamanho do sitemap por mês e quando cada família de páginas apareceu pela primeira vez: o lançamento datado de páginas programáticas e de conteúdo |
| **Parede de logos de clientes** | Abra as capturas do `hero` | Quem eles conquistaram e quando. Uma mudança de logos de startups para logos enterprise data uma subida de mercado |
| **Cases** | Wayback de `/customers` | Como o cliente ideal mudou: setor, porte, caso de uso |
| **Landing pages antigas** | Wayback CDX para `target.com/lp/*`, `/go/*`, `/try/*` | Páginas de campanhas aposentadas e as ofertas que veicularam |

## Promoção Paga

Quem a empresa paga para falar dela. São movimentos datados que nunca aparecem em uma biblioteca de anúncios.

| Sinal | Como encontrar |
|---|---|
| **Patrocínios de newsletters** | Busque `"sponsored by [company]"`, `"presented by [company]"` e `"[company]" sponsor` com plataformas de newsletter (`site:beehiiv.com`, `site:substack.com`), além dos arquivos das grandes newsletters da categoria |
| **Anúncios em podcasts** | Busque em transcrições e show notes por `"brought to you by [company]"` e URLs vanity `"[company].com/[show]"` |
| **Patrocínios no YouTube** | Descrições de vídeos com o link da empresa e termos como #ad, patrocinado ou parceria; busca do YouTube pelo ScrapeCreators |
| **Afiliados** | Busque o domínio da empresa com `?via=`, `?ref=`, `?aff=`, `?fpr=` ou links `/go/`; páginas de afiliados em sites de reviews e comparações |
| **Sites de cupons e ofertas** | Busque `"[company] coupon"`, `"[company] promo code"`, AppSumo e listagens de lifetime deal. Presença forte significa aquisição guiada por desconto |
| **Conferências e eventos** | Páginas de patrocinadores dos principais eventos da categoria; a página de eventos da própria empresa e o subdomínio `events.` |
| **Programas de influenciadores e criadores** | Páginas `creators.`, `ambassadors.` ou `/partners`, além dos vídeos de criadores encontrados na etapa 2 |

Para cada um: a data, o posicionamento, a oferta ou o código e a landing page. URLs vanity e códigos mostram quais posicionamentos eles continuaram comprando.

## Contadores de Crescimento Fora do Site

Números públicos que acompanham o crescimento e são datados:

| Contador | Onde |
|---|---|
| Quantidade e velocidade de reviews | `teardown.mjs reviews` para a App Store; exportações de G2, Capterra, Trustpilot e Google Play via `reviews --from`. Picos repentinos geralmente significam uma campanha de reviews, que é um movimento |
| Ranking e notas em lojas de apps | Histórico da App Store e do Google Play (veja **aso**) |
| Adoção por desenvolvedores | `teardown.mjs adoption --npm <pkg> --pypi <pkg> --github <owner/repo>`: downloads mensais e histórico de stars (as stars precisam de `GITHUB_TOKEN`). Pulls do Docker e contribuidores, manualmente |
| Extensões de navegador | Contagem de usuários na Chrome Web Store (o Wayback tem contagens antigas) |
| Tamanho da comunidade | Número de membros de Discord e Slack nas páginas de convite, inscritos em subreddits, membros de fóruns |
| Listagens em marketplaces | Marketplaces do Zapier, Slack, HubSpot, Shopify, Salesforce, Atlassian e Chrome: quando cada listagem apareceu e as contagens de instalação, quando exibidas |
| Métricas abertas | Painéis públicos de receita ou tráfego que algumas empresas publicam. São números Observados, não estimativas |
| Tráfego de indicação por IA | Referrals de chatgpt.com e perplexity.ai no Similarweb |
| Visibilidade em IA ao longo do tempo | O rastreador de prompts da etapa 2, como share of voice por mês |

Adicione um contador à linha do tempo quando ele tiver datas. Um pico de reviews, o lançamento em um marketplace ou um salto nas stars do GitHub é um movimento. As reclamações dentro dessas reviews alimentam a leitura de pontos fracos da etapa 8 ([weak-spots.md](weak-spots.md)).

## Como Eles Enxergam o Mercado

- **Quais concorrentes eles miram:** as empresas citadas nas páginas `/vs`, `/compare` e `/alternatives` deles e nos anúncios de busca paga. É contra quem eles acreditam estar lutando.
- **Quais segmentos eles pagam para alcançar:** as landing pages por trás dos anúncios, por público ou setor.
- **O que o chatbot e o time de vendas deles dizem** sobre os concorrentes (da etapa 3).
- **Com quais parceiros eles fazem co-marketing:** páginas de integração, webinars conjuntos, diretórios de parceiros.

Use isso na etapa de gap: se eles estão mirando o usuário diretamente, os plays devem incluir as páginas de comparação do próprio usuário (veja **competitors**).

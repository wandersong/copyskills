# Marketplaces: Pacote de Teardown

Carregue este pacote para marketplaces de dois lados ou multilaterais e plataformas gig. Um marketplace tem dois funis que se alimentam, então a pergunta nunca é apenas "como conseguiram usuários", mas "qual lado compraram primeiro, onde e como mantiveram os dois lados em equilíbrio".

## Conteúdo
- Como reconhecer
- O que impulsiona o crescimento aqui
- Sinais a coletar
- Entrando por dentro
- Regras que limitam a cópia
- Plays que costumam se transferir
- Métricas a perguntar

---

## Como Reconhecer

- Dois caminhos de cadastro na home: "Encontre um profissional" e "Seja um profissional", "Reserve" e "Anuncie seu espaço", "Contrate" e "Ganhe".
- Navegação ou subdomínios separados para o lado da oferta (`pros.`, `hosts.`, `partners.`, `sellers.`, `drivers.`). `teardown.mjs subdomains <domain>` data quando cada lado ganhou seu próprio site.
- Famílias de URLs por anúncio, cidade ou categoria (`/s/austin`, `/plumbers/denver`, `/listing/12345`). `teardown.mjs site <domain>` as conta.
- Páginas de preços para o lado da oferta (comissão, taxas de listagem, créditos de leads) e nenhuma para o lado da demanda.
- Processadores de pagamento criados para plataformas (páginas de onboarding do Stripe Connect, FAQs de repasse).
- `teardown.mjs detect <domain>` sinaliza esses itens em conjunto como um marketplace.

## O Que Impulsiona o Crescimento Aqui

- **Um lado é o gargalo.** Geralmente a oferta no início, a demanda depois. Descubra qual lado pagaram para adquirir e quando isso mudou; o padrão de gasto se inverte nesse ponto.
- **O crescimento é local ou por categoria.** Um marketplace lança cidade a cidade ou categoria a categoria, e cada lançamento tem sua própria inflexão. Leia a curva por mercado, não só no total.
- **A oferta cria o SEO.** Cada anúncio, perfil ou página de review é uma landing page. Muitos marketplaces recebem a maior parte da demanda de páginas que o lado da oferta escreveu para eles.
- **Liquidez é o produto.** Resultados de busca sem correspondências, calendários vazios e respostas lentas matam a conversão. Movimentos que elevam a taxa de match (reserva instantânea, tempo de resposta garantido, subsídios) muitas vezes coincidem com o crescimento mais do que o marketing.
- **A take rate molda tudo.** Uma take rate crescente ou novas taxas em um lado muitas vezes significam que o crescimento está desacelerando ou que o poder de barganha mudou.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Datas de lançamento de cidades e categorias | `teardown.mjs sitemap-growth <domain>` para quando cada caminho de cidade ou categoria apareceu pela primeira vez | A ordem e o ritmo dos lançamentos de mercados; cada primeira aparição vira um movimento no moves.csv |
| Número de páginas de anúncios por mercado | `teardown.mjs site <domain>` agrupado por caminho de cidade ou categoria | Onde a oferta é profunda e onde é rasa |
| ★ Anúncios do lado da oferta | `teardown.mjs sc-ads` e bibliotecas de anúncios, filtrando por copy de "ganhe", "anuncie", "junte-se como profissional" | Quanto pagam para recrutar oferta e em quais cidades; as datas de início dos anúncios viram movimentos |
| Anúncios do lado da demanda | As mesmas fontes, filtrando por copy para compradores | Em quais mercados empurram demanda depois que a oferta existe |
| Páginas de onboarding da oferta ao longo do tempo | `teardown.mjs history <url>` nas páginas "seja um anfitrião/profissional" | Mudanças de comissão, bônus de cadastro e garantias |
| ★ Recrutamento de oferta em portais de vagas e sites gig | Os anúncios deles em portais de vagas e sites de listagens gig | Recrutamento pago de oferta disfarçado de contratação; vagas datadas viram movimentos |
| Programas de indicação em cada lado | Páginas de indicação para compradores e vendedores, com histórico de arquivo | Qual lado eles subsidiam para se espalhar |
| Landing pages programáticas | Padrões de URL como `/[service]/[city]` e a contagem indexada | O motor de SEO e a rapidez com que escalou |
| Volume de reviews em anúncios | Conte reviews em uma amostra de anúncios ao longo do tempo | Transações por mercado, um indicador grosseiro de liquidez |
| Comunidade do lado da oferta | Fóruns, grupos do Facebook, subreddits e Discords de anfitriões, motoristas ou vendedores | Sentimento da oferta, reclamações de taxas, risco de churn |
| Mudanças de taxas e take rate | Páginas arquivadas da central de ajuda sobre taxas, além de cobertura de imprensa | Mudanças de poder entre os dois lados |
| ★ Comportamento de busca vazia | Busque um serviço em um mercado raso no site ao vivo | O que mostram quando a liquidez falha (lista de espera, resultados próximos, captura de lead) |
| Garantias e recursos de confiança | Seguro, verificação de antecedentes, garantias de reembolso, com datas de lançamento | Os movimentos de confiança que destravaram a conversão |

## Entrando por Dentro

- **Lado da demanda:** com aprovação, cadastre-se como comprador sob a identidade real do usuário. Registre a experiência de busca, quantos resultados aparecem em dois ou três mercados, o tempo de resposta da oferta quando você escreve sobre algo que genuinamente poderia comprar e os e-mails de follow-up. Não reserve nem contrate a menos que o usuário pretenda comprar.
- **Lado da oferta:** leia o onboarding completo da oferta nas páginas públicas e na central de ajuda. Inicie um cadastro de oferta apenas se o usuário aceitar ficar visível como concorrente e pare antes de criar um anúncio ativo.
- **Salvaguardas:** nada de anúncios, pedidos ou reservas falsos. Em um marketplace, um pedido falso custa tempo real a um prestador e, às vezes, dinheiro (taxas de leads). Nunca envie mensagens a usuários do lado da oferta para recrutá-los dentro da plataforma; isso viola os termos da plataforma e faz mau uso de seus dados de contato.

## Regras que Limitam a Cópia

- **Classificação de trabalhadores:** as plataformas gig estão sujeitas à lei trabalhista sobre autônomo vs. empregado, que difere por país e estado. Copiar um modelo de oferta pode trazer risco de classificação; consulte um advogado.
- **Licenciamento:** muitos serviços locais e aluguéis exigem licenças, e algumas cidades restringem aluguéis de curta temporada ou exigem números de registro nos anúncios.
- **Divulgação de taxas:** a regra da FTC sobre taxas injustas ou enganosas (em vigor desde maio de 2025) exige preços totais antecipados para hospedagem de curta duração e ingressos de eventos ao vivo nos EUA, a SB 478 da Califórnia se aplica de forma mais ampla e a UE exige preços totais. Copie a estrutura de taxas com preço all-in.
- **Reviews:** a regra da FTC sobre reviews e depoimentos falsos (em vigor desde outubro de 2024) proíbe reviews falsas e reviews compradas sob a condição de um sentimento. O Digital Services Act e a Omnibus Directive da UE acrescentam deveres de transparência de reviews e rankings às plataformas. Não alimente novos mercados com reviews falsas.
- **Termos das plataformas:** fazer scraping dos anúncios de um marketplace concorrente ou contatar seus usuários pelo sistema de mensagens dele costuma ser proibido pelos termos dele.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Páginas programáticas por serviço e cidade, com dados reais de oferta em cada uma | **programmatic-seo** |
| Um bônus de indicação para o lado da oferta nos mercados mais rasos | **referrals** |
| Uma sequência de lançamento por cidade: oferta primeiro, depois demanda local | **launch** |
| Captura de leads ou lista de espera em resultados de busca vazios | **popups**, **cro** |
| Uma garantia que elimina o principal risco do comprador | **offers** |
| Anúncios de recrutamento de oferta com copy centrado nos ganhos | **ads**, **ad-creative** |
| Comunidade do lado da oferta para retenção e boca a boca | **community-marketing** |

## Métricas a Perguntar

- **Liquidez:** parcela das buscas ou solicitações que terminam em um match ou transação.
- **Tempo até o primeiro match:** quanto tempo um novo comprador espera por uma resposta ou reserva.
- **Utilização da oferta:** parcela da oferta listada que transaciona em um período.
- **Take rate:** receita da plataforma como parcela do valor bruto das transações.
- **GMV por mercado:** valor bruto das transações por cidade ou categoria.
- **Taxa de recorrência em cada lado:** compradores que voltam, vendedores que continuam ativos.
- **CAC da oferta e da demanda:** custo de aquisição por lado, medido separadamente.

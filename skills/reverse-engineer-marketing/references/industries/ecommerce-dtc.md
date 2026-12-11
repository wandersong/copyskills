# Ecommerce e DTC: Pacote de Teardown

Carregue este pacote quando o alvo vende produtos físicos online, direto ao consumidor: Shopify e outras lojas virtuais, marcas de assinatura e vendedores na Amazon ou no TikTok Shop. O crescimento aqui é um jogo de criativo e margem: volume de criativos em paid social, estrutura de oferta, recompra e o próprio catálogo.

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

- Caminhos `/products/`, `/collections/` e `/cart` no sitemap; um CNAME `myshopify.com` ou scripts da Shopify (`cdn.shopify.com`).
- Apps de ecommerce no `teardown.mjs stack <domain>`: Klaviyo, Attentive, Postscript, Yotpo, Okendo, Recharge, Rebuy, Gorgias.
- Pixels da Meta e do TikTok e uma presença forte na biblioteca de anúncios da Meta.
- `teardown.mjs detect <domain>` e `teardown.mjs shopify <domain>` confirmam uma loja Shopify.
- **Subtipo:** uma opção "Assine e economize" indica economia de assinatura; links de loja na Amazon ou "Compre na Amazon" indicam que as vendas em marketplace importam; links do TikTok Shop indicam comércio liderado por criadores.

## O Que Impulsiona o Crescimento Aqui

- **Volume de criativos:** na Meta e no TikTok, as marcas que crescem lançam muitos anúncios novos por semana e mantêm os poucos que funcionam. Conte os criativos novos, não só os que estão no ar.
- **Oferta e margem:** kits, limites de frete grátis, descontos de assinatura e brinde na compra elevam o valor do pedido o bastante para pagar pelos anúncios. A oferta muitas vezes importa mais do que a página de produto.
- **Recompra:** fluxos de e-mail e SMS, assinaturas e o timing de reposição decidem se a aquisição paga é lucrativa.
- **O catálogo:** lançamentos de produtos, novas cores e edições limitadas criam motivos para voltar e criativos novos. A cadência de lançamentos é uma alavanca de crescimento.
- **Marketplaces e varejo:** Amazon, TikTok Shop e, depois, lojas físicas acrescentam alcance, mas mudam a história da margem. Verifique para onde as vendas estão migrando.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Catálogo completo com datas de publicação | `teardown.mjs shopify <domain>` (o `/products.json` público da maioria das lojas Shopify) | Cadência de lançamentos, mudanças de preço, profundidade de desconto (preços "de") e crescimento do catálogo. Cada drop vira um movimento |
| ★ Ordem de mais vendidos | `teardown.mjs shopify <domain>` (ordenação por mais vendidos da coleção com todos os produtos) | Quais produtos sustentam o negócio, sem nenhuma estimativa |
| Apps instalados | `teardown.mjs stack <domain>` e `shopify` | O stack de retenção, reviews, upsell e assinatura, datado pela primeira captura |
| ★ Calendário de promoções | `teardown.mjs hero <domain>` e capturas arquivadas da home | Cada promoção, profundidade de desconto e mudança de frete grátis por data. Vira movimento |
| Novos criativos por semana | `teardown.mjs sc-ads <brand>` ou a Meta Ad Library, por data de início | Velocidade de criativos e os formatos que mantêm (UGC, fundador, estático, anúncios de parceria) |
| Anúncios há mais tempo no ar | Bibliotecas de anúncios ordenadas por data de início | Hooks e ofertas pelos quais continuam pagando: vale testar, embora o desempenho deles seja desconhecido |
| Anúncios de parceria e whitelisted | Rótulos "Parceria paga" da Meta e perfis de criadores nos anúncios | Paid social liderado por criadores e quais criadores eles pagam |
| Quantidade de reviews por produto | Páginas de produto e widgets de apps de reviews, ao longo do tempo | Um indicador de vendas por produto; picos sugerem pedidos de review ou amostragem |
| Oferta de captura de e-mail e SMS | O popup na primeira visita | O desconto ou brinde que usam para captar assinantes |
| Presença na Amazon | A loja da marca na Amazon, contagens de reviews e ranking exibido nas listagens | Quanto do negócio migrou para a Amazon e a velocidade de reviews dela |
| TikTok Shop | Endpoints de TikTok Shop do ScrapeCreators, a página da loja | Vendas de afiliados criadores e ranking do produto no TikTok |
| Códigos de afiliados e criadores | Buscas por "[marca] code", sites de cupons, páginas de links de criadores | Quais criadores e sites geram vendas e o desconto padrão |
| Anúncios de shopping | Resultados do Google Shopping para os termos da categoria | Se competem no Google e em quais produtos |
| ★ Profundidade de desconto ao longo do tempo | Preços "de" do `shopify`, mais o calendário de promoções | Se o crescimento é comprado com descontos; uma parcela crescente de promoções muitas vezes antecede problemas de margem |
| ★ Migração para atacado e varejo | Uma página `/wholesale`, listagem na Faire ou página de revendedores e anúncios de varejistas | A passagem de só DTC para varejo, que muda a história de crescimento (carregue também o pacote de varejo ou de CPG) |

## Entrando por Dentro

Com aprovação, sob a identidade real do usuário e com um orçamento de compra definido pelo usuário:
- **Captura de e-mail e SMS:** assine pelo popup com a caixa de entrada dedicada. Registre a série de boas-vindas, o desconto e o timing. Aceite SMS apenas com o número do próprio usuário e com aprovação.
- **Abandono de carrinho:** adicione ao carrinho, inicie o checkout com o e-mail e saia. Registre cada lembrete e se o desconto cresce.
- **Checkout:** tire screenshot de order bumps, limites de frete, formas de pagamento (compre agora, pague depois) e da página de upsell pós-compra.
- **Compra (funnel hack):** compre uma vez, dentro do orçamento, para ver a oferta da página de obrigado, o fluxo pós-compra, os encartes da embalagem e o momento do pedido de review.
- **Devoluções:** leia a política de devolução; devolva um item apenas conforme a política publicada e só se o usuário quiser.
- Não faça pedidos que pretende cancelar para sondar o estoque e não explore bugs de empilhamento de cupons.

## Regras que Limitam a Cópia

- **Endorsement Guides da FTC (EUA):** conteúdo de criadores e afiliados exige divulgação clara. Copie o programa de criadores, com as divulgações.
- **Regra da FTC sobre reviews e depoimentos falsos (2024):** é proibido comprar, falsificar ou suprimir reviews. Incentivos a reviews devem seguir as regras das plataformas.
- **SMS:** o TCPA nos EUA exige consentimento expresso por escrito prévio para mensagens de marketing automatizadas, alguns estados (Flórida, Oklahoma) acrescentam regras próprias e as operadoras aplicam padrões de mensagens. Copie o fluxo, com opt-in em conformidade.
- **Assinaturas:** a regra "click-to-cancel" da FTC de 2024 foi anulada pelo Oitavo Circuito em julho de 2025, mas a ROSCA e as leis estaduais de renovação automática (a lei revisada da Califórnia entrou em vigor em 1º de julho de 2025) ainda exigem termos claros, consentimento e cancelamento fácil para o assine e economize.
- **Alegações de preço:** preços "de" e "compare com" devem refletir preços anteriores reais conforme os Guides Against Deceptive Pricing da FTC (16 CFR Parte 233) e a lei estadual, e a Califórnia e outros estados já processaram por preços de referência fictícios. Consulte um advogado antes de copiar preço de referência.
- **Alegações de produto:** alegações de saúde, suplementos e cosméticos estão sujeitas às regras da FTC e da FDA. Não copie a alegação de um concorrente sem a sua própria comprovação.
- **Políticas das plataformas:** as políticas de anúncios da Meta e do TikTok restringem imagens de antes e depois e algumas categorias de produtos.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Testes de criativos em alto volume com hooks comprovados | **ad-creative**, **ads** |
| Popup de captura de e-mail e oferta de boas-vindas | **popups**, **emails** |
| Fluxos de carrinho abandonado e pós-compra | **emails**, **sms** |
| Kits, limites de frete e assine e economize | **offers**, **pricing** |
| Programa de criadores e afiliados | **influencer-marketing**, **referrals** |
| Calendário de lançamentos de produtos e promoções | **launch**, **marketing-plan** |
| Páginas de coleção e categoria para busca | **programmatic-seo**, **seo-audit** |
| Conversão da página de produto e do checkout | **cro** |

## Métricas a Perguntar

- **CAC blended e MER:** gasto total de marketing dividido pelos novos clientes e receita dividida pelo gasto total de marketing.
- **Margem de contribuição por pedido:** receita menos os custos de produto, frete, pagamento e anúncios.
- **Ticket médio:** receita por pedido e o que o eleva.
- **Taxa de recompra:** parcela dos clientes que compram de novo dentro de uma janela definida.
- **Lifetime value do cliente:** margem bruta por cliente em um período definido.
- **Churn de assinatura:** cancelamentos e pulos mensais para produtos de assinatura.
- **Taxa de acerto de criativos:** parcela dos anúncios novos que atingem um limite de gasto ou de ROAS.

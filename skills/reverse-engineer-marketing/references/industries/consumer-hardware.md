# Hardware de Consumo: Pacote de Teardown

Carregue este pacote quando o alvo vende dispositivos físicos a consumidores: eletrônicos, casa inteligente, wearables, áudio, utensílios de cozinha e outros produtos de engenharia. O crescimento aqui vem em lançamentos: um pico de crowdfunding ou pré-venda, a cobertura de reviews que decide o lançamento e depois a distribuição no varejo e na Amazon, tudo limitado pela fabricação e pelo estoque.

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

- Páginas de produto com especificações técnicas, "o que vem na caixa", listas de compatibilidade e uma etiqueta de "pré-venda" ou "envio em [mês]".
- Links para uma campanha passada no Kickstarter ou Indiegogo, ou para um gerenciador de apoios do BackerKit.
- Logos de varejistas em "Disponível em" (Best Buy, Target, Amazon) e páginas de registro de garantia e suporte.
- Uma página de download de app ou firmware para dispositivos conectados e um subdomínio `app.` ou `account.`.
- `teardown.mjs detect <domain>` sinaliza links de crowdfunding (Kickstarter, Indiegogo, BackerKit), páginas de especificações técnicas e de conteúdo da caixa e texto de pré-venda; rode `teardown.mjs shopify <domain>` quando estiver na Shopify.

## O Que Impulsiona o Crescimento Aqui

- **Lançamentos são a curva.** A maior parte da receita chega em picos: a campanha de crowdfunding, a janela de pré-venda, as reviews de lançamento, a temporada de fim de ano e cada novo modelo. Leia a curva lançamento a lançamento.
- **Reviews fazem ou quebram um lançamento.** Revisores de tecnologia, criadores do YouTube e guias de presentes definem a narrativa nas primeiras semanas. Unidades para review e datas de embargo são planejadas com meses de antecedência.
- **O estoque limita o crescimento.** Falta de estoque, atrasos de envio e filas de pré-venda podem esconder a demanda. Uma curva plana pode significar esgotado, não indesejado.
- **A distribuição altera a margem:** primeiro DTC, depois Amazon, depois o varejo de grandes redes, cada um com seu marketing (retail media, pontas de gôndola, Amazon Vine e Deals).
- **Acessórios, assinaturas e novas gerações** geram receita da base instalada depois da primeira venda.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Histórico de campanhas de crowdfunding | A página do Kickstarter ou Indiegogo (apoiadores, total arrecadado, atualizações, comentários) e rastreadores de terceiros de apoios diários, quando disponíveis | Tamanho do lançamento, a lista pré-lançamento que impulsionou o primeiro dia, as faixas de recompensa que venderam e atrasos de envio vistos em atualizações e comentários |
| ★ Lista pré-lançamento | Páginas arquivadas de "avise-me" ou reserva e páginas de indicação por acesso antecipado | Como construíram a audiência do primeiro dia; datas de lançamento viram movimentos |
| Datas de pré-venda e envio | Capturas arquivadas das páginas de produto, lidas manualmente em busca do texto "envio em" (`teardown.mjs history <url>` só acompanha preços) | Filas e rampas de produção; cada mudança na data de envio é um movimento |
| ★ Faltas de estoque | A disponibilidade da página de produto ao longo do tempo a partir de capturas arquivadas e os dados de variantes do `shopify` | Quando a demanda superou a oferta, o que esconde crescimento na curva |
| Cobertura de reviews de lançamento | Buscas por "[produto] review" no YouTube e em sites de tecnologia, datadas | Datas de embargo e quais revisores eles abasteceram; as datas das reviews viram movimentos |
| Seeding com criadores | Vídeos de criadores com divulgação de produto cedido ou patrocinado e links de afiliados | O programa de criadores por trás do lançamento |
| Presença em guias de presentes | Guias de presentes de fim de ano de grandes publicações, arquivados | Motores de demanda do 4º trimestre |
| Presença na Amazon | A listagem da Amazon, a contagem de reviews ao longo do tempo, notas e reviews do Vine | A parcela da Amazon nas vendas e a velocidade de reviews |
| Distribuição no varejo | Logos de "Disponível em", páginas de produto de varejistas e press releases | Expansão no varejo por data |
| Gerações de modelos | Páginas de produto e imprensa de cada nova versão | Cadência de lançamentos e o ciclo de upgrade da base instalada |
| Acessórios e assinaturas | Catálogo de acessórios e páginas de assinatura | Fluxos de receita pós-compra |
| Registros regulatórios | Base de autorização de equipamentos da FCC para dispositivos com rádio | Dispositivos registrados antes do anúncio, às vezes meses antes do lançamento |
| Suporte e comunidade | Fóruns, subreddits e volume de páginas de suporte | Problemas de qualidade, pressão de devoluções e comunidades de usuários fiéis |

## Entrando por Dentro

Com aprovação, sob a identidade real do usuário e dentro do orçamento do usuário:
- **Entre na lista pré-lançamento ou de reserva** com a caixa de entrada dedicada e registre a sequência de lançamento e as ofertas para os primeiros compradores.
- **Compre o produto** para ficar (veja funnel-hack.md). Registre upsells no checkout (planos de proteção, acessórios), comunicação de envio, encartes na abertura da caixa, o fluxo de configuração e o app, a criação de conta e o momento do pedido de review.
- **Apoie uma campanha** apenas dentro do orçamento aprovado e só se o usuário aceitar o risco de entrega.
- **Devoluções e garantia:** leia as políticas. Devolva apenas conforme a política publicada e por um motivo real.
- Não abra dispositivos para copiar o design de hardware, não viole os termos do software e não poste reviews do produto de um concorrente.

## Regras que Limitam a Cópia

- **Autorização de equipamentos da FCC (EUA):** dispositivos com rádio geralmente precisam de autorização antes de serem comercializados ou vendidos. A publicidade e a exibição antes da autorização exigem divulgações específicas, e a entrega aos consumidores antes da autorização é proibida. Confira a regra atual (47 CFR 2.803) antes de rodar pré-vendas.
- **Prazos de envio:** a Mail, Internet, or Telephone Order Merchandise Rule da FTC exige envio no prazo declarado (ou em 30 dias, se nenhum for declarado) e um aviso de atraso com opção de cancelamento. As datas de pré-venda precisam ser reais.
- **Regras das plataformas de crowdfunding:** o Kickstarter exige protótipos funcionais para hardware e proíbe renderizações fotorrealistas que possam ser confundidas com um produto acabado. Copie a estrutura da campanha dentro dessas regras.
- **Garantia:** o Magnuson-Moss Warranty Act regula garantias escritas, incluindo a proibição de anular a garantia só por usar peças de terceiros. Vários estados têm leis de direito ao reparo para eletrônicos.
- **Alegações e rótulos:** a Made in USA Labeling Rule da FTC, normas de bateria e segurança, avisos da Proposition 65 da Califórnia e as exigências de CE e WEEE da UE. O conteúdo de criadores exige divulgação conforme o Endorsement Guides da FTC.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Lista pré-lançamento com indicação por acesso antecipado | **launch**, **referrals** |
| Página de campanha de crowdfunding e faixas de recompensa | **launch**, **offers** |
| Seeding com criadores e programa de reviews com embargo | **influencer-marketing**, **public-relations** |
| Guia de presentes e investida de fim de ano | **public-relations**, **marketing-plan** |
| Páginas de comparação com o modelo anterior e com rivais | **competitors** |
| Fluxo pós-compra de configuração, acessórios e pedido de review | **emails**, **onboarding** |
| Vídeos de demonstração do produto | **video** |

## Métricas a Perguntar

- **Tamanho da lista pré-lançamento e conversão de lista em pedido.**
- **Vendas da semana de lançamento e número de coberturas de reviews.**
- **Sell-through:** parcela do estoque no varejo vendida aos consumidores em um período.
- **Taxa e motivos de devolução:** por canal.
- **Attach rate:** acessórios e planos de proteção por dispositivo.
- **Margem de contribuição por canal:** DTC, Amazon e varejo.
- **Taxa de recompra ou upgrade:** proprietários que compram o próximo modelo ou acessórios.

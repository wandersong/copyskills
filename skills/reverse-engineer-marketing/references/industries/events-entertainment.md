# Eventos e Entretenimento: Pacote de Teardown

Carregue este pacote para eventos com ingresso, casas de show e espaços, festivais, conferências operadas como negócio, times esportivos, entretenimento ao vivo e atrações. Todo evento é um lançamento com prazo final inflexível: a demanda se constrói por uma sequência de anúncios e fases de venda, e o estoque expira no dia. A história de crescimento é como eles sequenciam anúncios, fases de preço e como preenchem os últimos lugares.

Para uma empresa que faz webinars ou eventos como canal de marketing, use a skill **events**.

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

- "Compre ingressos", "Compre passes" ou "Inscreva-se" como principal chamada para ação, com link para uma plataforma de ingressos (Ticketmaster, AXS, Eventbrite, Dice, See Tickets, Tixr ou uma plataforma de conferências).
- Ingressos em um subdomínio `tickets.` ou `register.`, que o `teardown.mjs dns <domain>` e o `teardown.mjs subdomains <domain>` revelam.
- Páginas de line-up, palestrantes ou programação; datas e um local na home; logos de patrocinadores e uma página "Patrocine" ou "Seja nosso parceiro".
- Schema `Event`, `MusicEvent`, `SportsEvent` ou `Festival` nas páginas de eventos.
- `teardown.mjs detect <domain>` sinaliza plataformas de ingressos (Ticketmaster, Eventbrite, AXS, DICE, Tixr), CTAs de ingressos e line-up e tipos de schema de eventos. Confirme o setor com o usuário.

## O Que Impulsiona o Crescimento Aqui

- **Sequenciamento de anúncios.** A revelação da data, o primeiro line-up ou palestrantes, o headliner, a programação e as adições finais são, cada um, um pico de demanda. A ordem e o espaçamento são deliberados.
- **Fases de preço criam urgência.** Early bird, ingresso geral em faixas, pacotes para grupos e VIP e aumentos de preço de última hora levam os compradores a antecipar a compra. A precificação dinâmica nas grandes plataformas muda os preços conforme a demanda.
- **Pré-vendas constroem a lista.** Pré-vendas para fã-clube, cartão de crédito, patrocinadores e e-mail premiam quem se cadastra antes da venda geral, e a lista é o verdadeiro ativo ao longo dos anos.
- **Frequência recorrente e comunidade.** Em festivais e conferências recorrentes, ex-participantes, ofertas para quem volta a comprar e conteúdo o ano todo decidem quanto custa vender cada edição.
- **O patrocínio pode importar mais do que os ingressos.** Em conferências e muitos festivais, a receita de patrocínio financia o evento, então o deck de patrocínio e a lista de patrocinadores mostram como o negócio funciona.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Linha do tempo de anúncios | `teardown.mjs hero <url>` e `teardown.mjs history <url>` na home e na página de line-up ou palestrantes; os posts sociais deles por data | Cada revelação, datada; todo anúncio vira um movimento no moves.csv |
| ★ Histórico de fases de preço | `teardown.mjs history <url>` na página de ingressos, além de páginas de ingressos arquivadas | Quando cada faixa de preço abriu e esgotou e quanto os preços subiram |
| Estrutura de pré-venda | Páginas de cadastro de pré-venda, pré-vendas de patrocinadores e cartões, anúncios por e-mail | Quais parceiros recebem acesso antecipado e como eles crescem a lista |
| Mensagens de esgotado e de pouco estoque | Páginas de ingressos arquivadas e os posts sociais deles ("Lote 2 esgotado") | Ritmo de vendas por fase; rotule alegações de esgotado como relatadas |
| ★ Preços no mercado secundário | Listagens de revenda em marketplaces secundários de ingressos, conferidas ao longo do tempo | Demanda real: revenda acima do valor de face significa subprecificação ou demanda forte |
| Lista de patrocinadores ao longo do tempo | Páginas e logos arquivados de patrocinadores por edição | Crescimento e rotatividade de patrocinadores e quais categorias pagam |
| Deck de patrocínio | A página pública "Patrocine" deles e qualquer prospecto público | Pacotes, preços e as alegações de audiência que vendem aos patrocinadores |
| Divulgação por palestrantes ou artistas | Coletas do ScrapeCreators nos canais dos próprios artistas e palestrantes sobre o evento | Quanto alcance vem do line-up divulgando por conta própria |
| Anúncios pagos | `teardown.mjs sc-ads <name> --domain <domain>` e bibliotecas de anúncios, por data | O timing do gasto em torno das datas de venda e das semanas finais |
| Captura de e-mail e SMS | Formulários de cadastro, listas de espera e páginas "avise-me" | Como coletam demanda antes de os ingressos irem à venda |
| Programas de grupos e afiliados | Páginas de desconto para grupos, códigos de embaixadores ou promotores, links de afiliados | Vendas peer-to-peer e lideradas por promotores |
| Conteúdo entre edições | Gravações, resumos, podcasts e newsletters o ano inteiro | Como mantêm a audiência aquecida para a próxima edição |
| Documentos de empresas de capital aberto | `teardown.mjs filings <company>` para promotores listados, empresas de ingressos e controladoras de times | Público, taxas de ingressos e receita de patrocínio em escala |

## Entrando por Dentro

- Com aprovação e sob a identidade real do usuário, entre na lista de e-mail, no cadastro de pré-venda e na lista de espera e registre cada mensagem por data e oferta ao longo de uma venda.
- Percorra o checkout de ingressos até a etapa final de pagamento e pare. Tire screenshot do preço na primeira tela e no checkout, de cada taxa e de eventuais upsells (estacionamento, VIP, merchandising, seguro).
- Compre ingressos apenas se o usuário for usá-los, com aprovação explícita e um valor definido. Nunca use bots, várias contas ou ferramentas que burlem limites de compra; são ilegais para a maioria dos eventos públicos nos EUA pelo BOTS Act e violam os termos das plataformas.
- Para conferências, peça o prospecto de patrocínio apenas se o usuário estiver de fato considerando patrocinar.

## Regras que Limitam a Cópia

- **Preço all-in:** a Rule on Unfair or Deceptive Fees da FTC, em vigor desde 12 de maio de 2025, exige que vendedores e revendedores de ingressos de eventos ao vivo mostrem antecipadamente o preço total, incluindo as taxas obrigatórias. Vários estados têm suas próprias leis de preços de ingressos.
- **Bots e revenda:** o BOTS Act dos EUA proíbe usar software para burlar limites de compra de ingressos, e alguns estados regulam a revenda e listagens especulativas.
- **Alegações de escassez:** "restam poucos" e alegações de esgotado devem ser verdadeiras; urgência enganosa está sujeita ao FTC Act e às leis estaduais de defesa do consumidor.
- **Sorteios e giveaways:** sorteios de ingressos que exigem compra ou ação social seguem a lei de sorteios e as regras de promoção das plataformas.
- **Contratos com artistas e locais:** acordos com artistas, palestrantes e locais muitas vezes restringem como nomes, logos e gravações podem ser usados no marketing.
- **Divulgação de patrocínio:** vagas pagas de palestrantes e conteúdo patrocinado exigem divulgação clara pelo Endorsement Guides da FTC.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Um calendário de anúncios datado com um pico de demanda a cada revelação | **launch**, **social** |
| Fases de preço com prazos claros | **pricing**, **offers** |
| Uma lista de pré-venda construída meses antes da venda | **lead-magnets**, **emails**, **sms** |
| Kits de co-divulgação para line-up ou palestrantes | **co-marketing**, **influencer-marketing** |
| Códigos de ingresso para grupos e embaixadores | **referrals** |
| Uma página de patrocínio com pacotes e prova de audiência | **sales-enablement** |
| Conteúdo o ano todo que mantém engajados os participantes anteriores | **content-strategy**, **events** |

## Métricas a Perguntar

- **Sell-through por fase:** ingressos vendidos por faixa de preço e a data em que cada faixa esgotou.
- **Preço médio do ingresso e receita de taxas:** após descontos e cortesias.
- **Taxa de recorrência de público:** compradores que voltam na edição seguinte.
- **Tamanho da lista e conversão da pré-venda:** cadastros e a parcela que compra.
- **Receita de patrocínio e taxa de renovação.**
- **Custo por ingresso vendido:** gasto de marketing dividido pelos ingressos pagos, por canal.
- **Taxa de comparecimento:** ingressos lidos na entrada como parcela dos ingressos vendidos.

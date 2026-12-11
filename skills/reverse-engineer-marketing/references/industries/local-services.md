# Serviços Locais: Pacote de Teardown

Carregue este pacote quando o alvo vende um serviço prestado no endereço do cliente ou em um escritório local: encanamento, ar-condicionado (HVAC), elétrica, telhados, limpeza, controle de pragas, paisagismo, portões de garagem e franquias com várias unidades. O crescimento aqui se ganha no telefone e no mapa. A maior parte da demanda é urgente e local, então a velocidade de atendimento, o volume de reviews e as superfícies locais do Google importam mais do que a marca.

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

- Um número de telefone no cabeçalho, muitas vezes com copy de "24 horas" ou "no mesmo dia", e botões de clique para ligar no mobile.
- Páginas de cidades e áreas de atendimento (`/locations/<city>`, `/service-areas/`, `/<service>-<city>`), geralmente encontradas pelo `teardown.mjs site <domain>`.
- Widgets de agendamento ou orçamento de software de serviços em campo (ServiceTitan, Housecall Pro, Jobber, Workiz) e widgets de reviews (Podium, Birdeye, NiceJob), encontrados pelo `teardown.mjs stack <domain>`.
- Scripts de rastreamento de chamadas (CallRail, CallTrackingMetrics, Invoca, WhatConverts), encontrados pelo `teardown.mjs phones <url>`.
- Selos de financiamento (GreenSky, Synchrony, Wisetack, Service Finance) e páginas de "plano de assinatura" ou "clube de manutenção".
- Sinais de franquia: páginas `/franchise` ou `/own-a-franchise`, um localizador de unidades e subpáginas ou subdomínios por unidade. `teardown.mjs detect <domain>` sinaliza a maior parte disso.

## O Que Impulsiona o Crescimento Aqui

- **Ligações são a conversão.** A maior parte da receita começa com uma ligação, então o mix de canais de uma empresa aparece na configuração de rastreamento de chamadas, não no analytics.
- **O Google domina o topo da página.** Local Services Ads, o map pack e as reviews do Perfil da Empresa levam a maior parte dos cliques para "[serviço] perto de mim". Quantidade, recência e respostas às reviews são uma alavanca de crescimento, não uma métrica de vaidade.
- **O ticket médio molda o playbook.** Trabalhos recorrentes de ticket baixo (limpeza, pragas) crescem por assinaturas e densidade de rotas. Trabalhos de ticket alto (telhados, troca de HVAC) crescem por financiamento, vendas em domicílio e picos sazonais ou de tempestades.
- **Roll-ups mudam a história.** Plataformas de private equity compram marcas locais, mantêm os nomes antigos e centralizam o marketing. Um salto repentino no número de unidades ou um rebranding muitas vezes é uma aquisição, não crescimento orgânico.
- **Marketplaces de leads são um imposto e um sinal.** Presença forte em anúncios do Angi, Thumbtack ou Yelp significa que os canais próprios ainda não bastam.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| Local Services Ads e o selo Google Verified | Busque "[serviço] [cidade]" para cada mercado, manualmente ou com uma API de SERP | Se pagam por lead no Google e em quais cidades. O Google substituiu os selos Google Guaranteed e Google Screened por um único selo Google Verified em 20 de outubro de 2025, então capturas mais antigas mostram os selos antigos |
| Reviews do Perfil da Empresa por unidade | API oficial do Places ou leitura manual, mensal | Velocidade de reviews e taxa de resposta; um pico é uma campanha de reviews, um movimento no moves.csv |
| ★ Trocas de números de rastreamento de chamadas | `teardown.mjs phones <url>`, depois abra as URLs de teste com UTM em um navegador | Quais canais rastreiam separadamente e a ferramenta que usam; a data da primeira aparição dela no `stack` vira um movimento |
| Lançamento de páginas de áreas de atendimento | `teardown.mjs sitemap-growth <domain>` | Quando as páginas de cidades foram lançadas e com que rapidez escalaram; cada onda é um movimento |
| Qualidade das páginas de cidades | Leia de três a cinco páginas de cidades | Prova local real (técnicos, serviços, fotos) vs. nomes de cidades trocados |
| ★ Número de unidades ao longo do tempo | Capturas do Wayback do localizador de unidades ou do mapa de franquias | Ritmo de expansão e ondas de aquisição; date cada salto como um movimento |
| Aquisições e rebrandings | Press releases, rodapés "agora parte de", registros de e-mail e verificação do `teardown.mjs dns` compartilhados com uma controladora | Controle por PE e marketing centralizado |
| Presença em marketplaces de leads | Páginas de empresa no Angi, Thumbtack, HomeAdvisor, Yelp, Nextdoor | Dependência de leads pagos e dispersão de reviews entre plataformas |
| Ofertas de financiamento e assinaturas | Páginas de preços, financiamento e assinaturas; `teardown.mjs history` nelas | Estratégia de ticket e investida em receita recorrente; mudanças são movimentos |
| ★ Picos sazonais e de tempestades | Datas de início na biblioteca de anúncios, mudanças de banner no `hero`, landing pages por evento (granizo, congelamento, onda de calor) | Com que rapidez reagem a picos de demanda |
| Ferramentas de serviço em campo e agendamento | `teardown.mjs stack <domain>` | Agendamento online vs. só por ligação e como captam leads fora do horário |
| Adesivos em caminhões, placas de jardim, mala direta | Os posts sociais e fotos de serviços deles | Canais offline que você não consegue medir, mas consegue ver |
| Contratação de técnicos vs. marketing | Página de carreiras e portais de vagas | Se a restrição é capacidade ou demanda |
| ★ Registros de licenças de empreiteiros | Consultas estaduais de licenças de empreiteiros (por exemplo, o CSLB da Califórnia) | Datas de emissão de licenças, classificações adicionadas, garantias e reclamações. Uma nova classificação (adicionar solar ou HVAC) data o lançamento de uma linha de serviço |

## Entrando por Dentro

- **Só os contate se o usuário de fato compraria o serviço.** Um pedido de orçamento ou agendamento falso custa dinheiro real a um pequeno negócio: o tempo de um técnico, o deslocamento de um caminhão, um horário perdido. Se o usuário não é um cliente genuíno, fique nos sinais públicos.
- Se o usuário é um cliente genuíno (por exemplo, precisa do serviço no próprio endereço), com aprovação: ligue para o número rastreado e registre a rapidez com que atendem, a saudação e o fluxo de agendamento. Envie um formulário online e meça o tempo de resposta por ligação, mensagem e e-mail.
- Registre o follow-up: entrega do orçamento, pitch de financiamento, pitch de assinatura, pedido de review depois do serviço.
- Nunca grave uma ligação sem consentimento onde a lei exigir. Faça anotações.

## Regras que Limitam a Cópia

- **Google Local Services Ads** exigem verificação da empresa, seguro e, em muitas categorias, licença e verificação de antecedentes. O selo Google Verified substituiu o Google Guaranteed em outubro de 2025, junto com a garantia de reembolso. Você não pode copiar o selo, só se qualificar para ele, e um copy que ainda diz "Google Guaranteed" está desatualizado.
- **As diretrizes do Perfil da Empresa no Google** proíbem nomes de empresa lotados de palavras-chave, endereços falsos e escritórios virtuais como locais de serviço. Copiar o nome inflado de um concorrente arrisca uma suspensão.
- **Reviews:** a regra da FTC sobre reviews e depoimentos de consumidores (em vigor desde 21 de outubro de 2024) proíbe reviews falsas, comprar reviews positivas ou negativas e suprimir as negativas. O Google também proíbe pedir reviews seletivamente apenas a clientes satisfeitos. Copie a cadência de pedidos deles, não atalhos.
- **Regras de licenciamento e publicidade** variam por estado e por ofício. Muitos estados exigem um número de licença nos anúncios. Consulte um advogado.
- **Anúncios de financiamento** estão sujeitos ao Truth in Lending Act. "Financiamento a 0%" exige os termos requeridos. Consulte um advogado.
- **Telemarketing e mensagens** seguem as regras de consentimento do TCPA. A regra de consentimento um a um da FCC para geradores de leads foi derrubada em janeiro de 2025, mas o consentimento expresso prévio por escrito ainda é exigido para ligações e mensagens de marketing feitas com discador automático ou voz pré-gravada ou artificial. As regras de não perturbe (do-not-call) e as leis estaduais acrescentam seus próprios limites. Obter opt-in por escrito para toda mensagem de marketing é a prática segura.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Família de páginas de cidades e serviços com prova local real | **programmatic-seo**, **site-architecture** |
| Fluxo de pedido de review após todo serviço, com respostas | **referrals**, **sms** |
| Rastreamento de chamadas por canal com importação de conversões offline | **conversion-tracking**, **attribution** |
| Oferta de plano de assinatura ou manutenção | **offers**, **pricing** |
| Mensagem de financiamento em páginas de ticket alto | **cro**, **copywriting** |
| Landing pages e anúncios sazonais e de resposta a tempestades | **ads**, **ad-creative** |
| Schema local em toda página de unidade | **schema** |

## Métricas a Perguntar

- **Custo por serviço agendado:** gasto de marketing dividido pelos serviços realmente agendados, não por leads.
- **Taxa de agendamento:** parcela das ligações e formulários que viram um serviço agendado.
- **Velocidade de resposta ao lead:** minutos da consulta ao primeiro contato humano.
- **Ticket médio e taxa de fechamento:** por linha de serviço e por canal.
- **Velocidade de reviews:** novas reviews por unidade por mês e taxa de resposta.
- **Taxa de adesão a assinaturas:** parcela dos clientes em um plano recorrente.
- **Receita por técnico:** mostra se a capacidade ou a demanda limita o crescimento.

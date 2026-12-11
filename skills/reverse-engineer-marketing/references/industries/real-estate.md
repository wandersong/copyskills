# Imobiliário: Pacote de Teardown

Carregue este pacote quando o alvo for uma imobiliária ou equipe de corretores, uma empresa de proptech, uma construtora, uma administradora de imóveis ou uma empresa de imóveis comerciais. O crescimento aqui depende de anúncios (listings) e leads. Os portais ficam entre compradores e corretores, então muitas empresas lutam para ser donas do lead antes do portal, e o número de corretores ou agentes costuma ser o verdadeiro motor de crescimento.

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

- Busca de anúncios com dados IDX ou MLS (`/listings`, `/homes-for-sale/<city>`, `/property/<id>`) e fornecedores de IDX (IDX Broker, iHomefinder, Showcase IDX) encontrados pelo `teardown.mjs stack <domain>`.
- CRMs imobiliários e ferramentas de leads (Follow Up Boss, kvCORE, BoldTrail, Lofty, Sierra Interactive, Real Geeks).
- Páginas de avaliação "quanto vale a minha casa", guias de bairros e diretórios de corretores.
- Construtoras: páginas de empreendimentos, plantas, estoque de "pronto para morar" e listas de interessados.
- Administradoras de imóveis: portais de proprietários e moradores (AppFolio, Buildium, Yardi, Entrata). `teardown.mjs detect <domain>` sinaliza a maior parte disso.

## O Que Impulsiona o Crescimento Aqui

- **Os corretores são o motor de crescimento das imobiliárias.** Muitas imobiliárias crescem recrutando corretores, não gerando leads de consumidores. Confira o número de corretores e as páginas de recrutamento antes de julgar o marketing para o consumidor.
- **Os portais dominam a busca.** Zillow, Realtor.com, Redfin e Homes.com dominam as buscas de anúncios. Independentes vencem com conteúdo local, páginas de bairros e buscas de cauda longa que os portais cobrem mal.
- **Juros e estoque conduzem os ciclos.** O volume de leads oscila com as taxas de financiamento e a oferta de imóveis. Confira a curva macro antes de creditar um movimento.
- **As regras do jogo mudaram em 2024-2025.** Após o acordo da NAR, as ofertas de remuneração ao corretor do comprador saíram do MLS e acordos escritos com o comprador passaram a ser exigidos antes das visitas (a partir de 17 de agosto de 2024). Em março de 2025, a NAR manteve a Clear Cooperation, mas acrescentou anúncios isentos de marketing adiado, e os portais definiram seus próprios padrões para anúncios divulgados de forma privada. Muitos movimentos recentes (ofertas de taxa fixa para compradores, redes de anúncios privados, funis de acordos com compradores) são respostas a essas mudanças.
- **Leads de vendedores valem mais do que leads de compradores.** Ferramentas de avaliação e ofertas de "venda sua casa" miram vendedores porque um anúncio cria muitos leads de compradores.
- **Construtoras e administradoras de imóveis fazem marketing como empresas de produto:** paid social para empreendimentos, listas de interessados e incentivos para construtoras; captação de proprietários e retenção de moradores para administradoras.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Número de corretores ao longo do tempo | Capturas do Wayback do diretório de corretores; páginas de recrutamento da imobiliária | Se o crescimento vem do recrutamento; saltos são movimentos no moves.csv |
| Ofertas de recrutamento | Páginas "Junte-se a nós", divisão de receita e planos de ações, lidos em capturas do Wayback (`teardown.mjs history <url>` pega mudanças de taxas e tetos) | A proposta de valor para o corretor e quando mudou |
| Lançamento de páginas de bairros e cidades | `teardown.mjs site` e `sitemap-growth` | O motor de SEO local deles; cada onda é um movimento |
| Número e atualização de anúncios | As próprias páginas de busca e perfis em portais, lidos manualmente | Um sinal de participação de mercado e quão atual é o feed IDX deles |
| ★ Ferramentas de avaliação e de vendedores | Páginas de "valor do imóvel", "oferta instantânea" e oferta em dinheiro | Como captam leads de vendedores antes de um portal |
| Presença em portais e produtos de anúncios | Perfis de corretores e imobiliárias no Zillow, Realtor.com, Homes.com | Dependência paga de portais |
| Paid social e busca | `teardown.mjs ads` e `sc-ads` | Lançamentos de empreendimentos, anúncios de imóveis, anúncios de recrutamento |
| Vídeo e conteúdo de anúncios | Canal do YouTube, tours por imóveis, atualizações de mercado | Motores de conteúdo liderados por corretores |
| Reviews | API oficial do Places ou leitura manual; reviews em portais por corretor | Reputação por corretor e escritório |
| Lançamentos de empreendimentos de construtoras | Páginas de empreendimentos e listas de interessados via Wayback e `subdomains` | Timing de lançamento; cada empreendimento é um movimento |
| ★ Documentos públicos | `teardown.mjs filings <company>` para imobiliárias, construtoras e REITs de capital aberto | Número de corretores, fechamentos, pedidos e gasto de marketing |
| Ferramentas de roteamento de leads | `teardown.mjs stack <domain>` | Como os leads chegam aos corretores e com que rapidez |
| ★ Programas de anúncios privados e exclusivos | Páginas "em breve", "exclusivo privado" ou off-market, datadas no Wayback | Se usam o controle de anúncios para recrutar corretores e conquistar vendedores; as datas de lançamento são movimentos |

## Entrando por Dentro

- **Não peça visitas ou avaliações de imóveis que você não vai comprar ou vender.** Os corretores gastam tempo real em cada pedido e muitas vezes dividem comissões com outros. Só participe se o usuário tiver uma necessidade genuína.
- Com aprovação e uma necessidade genuína: cadastre-se na busca de anúncios, salve uma busca e registre cada e-mail, mensagem e ligação por 30 dias. Registre a velocidade do primeiro contato e como os leads são atribuídos aos corretores.
- Sem uma necessidade genuína: use as páginas públicas de busca, as primeiras telas da ferramenta de avaliação (pare antes de inserir um endereço real que não seja do usuário) e os materiais de recrutamento publicados.
- Nunca insira o endereço ou dados pessoais de outra pessoa em uma ferramenta de avaliação.

## Regras que Limitam a Cópia

- **Fair Housing Act:** os anúncios não podem expressar preferência ou limitação com base em classes protegidas, e o HUD e o Departamento de Justiça aplicaram isso à segmentação e à entrega de anúncios. A Meta trata anúncios de moradia como uma categoria especial de anúncios com segmentação limitada, e o Google restringe a segmentação por idade, gênero, situação parental, estado civil e CEP em anúncios de moradia nos EUA e no Canadá.
- **Regras de MLS e IDX:** cada MLS define regras de exibição, atribuição e atualização dos dados de anúncios. Você não pode copiar os dados de anúncios de outro site.
- **RESPA Section 8:** restringe taxas de indicação e comissões ilícitas (kickbacks) entre prestadores de serviços de fechamento. Marketing conjunto e acordos de serviços de marketing com credores e empresas de título chamaram a atenção da CFPB. Consulte um advogado.
- **Regras de licença estaduais:** a maioria dos estados exige o nome da imobiliária e dados da licença nos anúncios e regula nomes de equipes.
- **Acordos e remuneração de compradores:** desde agosto de 2024, os participantes do MLS precisam de um acordo escrito com o comprador antes de visitas, e ofertas de remuneração não podem aparecer no MLS. Copiar um funil de compradores anterior a 2024 pode não funcionar.
- **Telemarketing e mensagens:** as regras de consentimento do TCPA se aplicam ao follow-up de leads. A regra de consentimento um a um da FCC foi derrubada em janeiro de 2025, mas o consentimento expresso prévio por escrito ainda se aplica a ligações e mensagens de marketing feitas com discador automático ou voz pré-gravada ou artificial. As regras de não perturbe e as leis estaduais acrescentam seus próprios limites.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Família de páginas de bairros e cidades com dados locais | **programmatic-seo**, **content-strategy** |
| Ferramenta de avaliação para vendedores como isca digital | **free-tools**, **lead-magnets** |
| Roteamento rápido de leads e sequências de follow-up | **revops**, **emails**, **sms** |
| Página e oferta de recrutamento de corretores | **product-marketing**, **offers** |
| Série de vídeos de atualização de mercado | **video**, **social** |
| Programa de reviews por corretor | **referrals** |
| Schema local em páginas de anúncios e de escritórios | **schema** |

## Métricas a Perguntar

- **Número e produtividade de corretores:** corretores e fechamentos ou volume por corretor.
- **Custo por transação fechada:** gasto dividido por fechamentos, por canal.
- **Taxa de lead para reunião:** parcela dos leads que se reúnem com um corretor.
- **Velocidade de resposta ao lead:** minutos até o primeiro contato.
- **Parcela de leads de vendedores:** leads de captação vs. leads de compradores.
- **Para construtoras:** da lista de interessados à reunião de vendas e vendas por empreendimento por mês.
- **Para administradoras de imóveis:** portas sob administração, churn de proprietários e taxa de renovação de moradores.

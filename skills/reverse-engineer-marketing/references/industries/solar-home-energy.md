# Energia Solar Residencial e Energia Doméstica: Pacote de Teardown

Carregue este pacote quando o alvo vende energia solar residencial, baterias, bombas de calor ou outras melhorias de energia doméstica, como instalador, empresa de vendas, rede de revendedores ou plataforma de financiamento. O crescimento aqui é movido por políticas, financiamento e equipes de vendas. Mudanças de incentivos movem a demanda da noite para o dia, muitas empresas vendem por equipes porta a porta ou por leads comprados, e o instalador e o vendedor costumam ser empresas diferentes.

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

- "Peça um orçamento gratuito", "veja quanto você pode economizar" e calculadoras de economia que pedem um endereço e uma conta de energia.
- Linguagem de financiamento: "entrada zero", leasing, PPA, empréstimo, "sem custo inicial" e credores parceiros citados no rodapé.
- Páginas de produto de painéis, baterias e inversores por marca e selos de certificação de programas de instaladores dos fabricantes.
- Páginas de revendedor ou "seja um parceiro" para organizações de vendas e páginas de recrutamento de "consultores de energia" porta a porta.
- Páginas de área de atendimento por estado ou concessionária, muitas vezes coincidindo com onde o net metering ou os incentivos são mais fortes. `teardown.mjs detect <domain>` e `teardown.mjs site <domain>` revelam a maior parte disso.

## O Que Impulsiona o Crescimento Aqui

- **A política define o mercado.** Regras de net metering, incentivos estaduais e créditos fiscais federais mudam o payback da noite para o dia. A mudança da Califórnia para net billing em abril de 2023 reduziu a demanda lá. O crédito residencial federal (25D) terminou para sistemas instalados após 31 de dezembro de 2025, enquanto leasings e PPAs ainda podem usar o crédito comercial por um tempo. Uma curva de crescimento precisa ser lida primeiro contra essas datas.
- **O financiamento é o produto.** A maioria dos proprietários compra uma parcela mensal. Quem financia o leasing, o PPA ou o empréstimo, e em quais termos, decide quem pode vender. Falências de credores e fundos derrubaram empresas de vendas junto.
- **Os modelos de vendas diferem.** Equipes de canvassing porta a porta, leads comprados de agregadores, quiosques no varejo, parcerias com concessionárias de energia e construtoras e orçamentos online produzem, cada um, uma curva e um custo por venda diferentes.
- **Vendedor vs. instalador.** Muitas marcas vendem e terceirizam a instalação, ou instalam para uma rede de revendedores. Descubra de que lado dessa divisão o alvo está.
- **Baterias e eletrificação são o segundo ato.** À medida que os incentivos solares mudam, as empresas empurram baterias, energia de reserva após quedas de energia, bombas de calor e carregadores de EV para os clientes existentes.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Linha do tempo de políticas | Datas de mudanças de net metering, aberturas e encerramentos de incentivos estaduais e mudanças de créditos federais nos mercados deles | Os choques de demanda a alinhar antes de creditar qualquer movimento; adicione cada um ao moves.csv como contexto |
| ★ Dados de interconexão e programas | Datasets estaduais de projetos interconectados ou financiados por incentivos, como o DGStats da Califórnia e os dados do programa solar da NYSERDA em data.ny.gov (confira a chave de dados de cada dataset para campos de instalador ou empreiteiro) | Instalações por mês e território, às vezes por empreiteiro: volume real, não estimativas |
| Expansão de áreas de atendimento | `teardown.mjs sitemap-growth <domain>` e Wayback da página "onde atendemos" | Novos estados e concessionárias, datados como movimentos |
| Parceiros de financiamento | Avisos no rodapé e no FAQ, `teardown.mjs history <url>` nas páginas de financiamento | Quem os financia e quando os termos mudaram |
| Canvassing e recrutamento de vendas | Páginas de carreiras, portais de vagas e vídeos de recrutamento para equipes porta a porta | Se o crescimento roda em vendas de campo e as ondas sazonais de contratação |
| Programas de revendedores e parceiros | Páginas "seja um revendedor", portais de parceiros em subdomínios (`teardown.mjs subdomains <domain>`) | Se crescem por uma rede de empresas de vendas |
| Presença em agregadores de leads | Marketplaces de orçamentos e sites de comparação na categoria | Dependência de leads comprados |
| Paid social e busca | `teardown.mjs sc-ads <name> --domain <domain>` e as bibliotecas de anúncios | Ofertas ("entrada zero", energia de reserva em quedas) e quais estados eles miram |
| ★ Reclamações e fiscalização | Ações de procuradores-gerais estaduais, reclamações no Better Business Bureau e `teardown.mjs cfpb <company>` para parceiros de financiamento | Problemas de práticas de vendas que podem frear o crescimento |
| Licenças de empreiteiros | Consultas estaduais de licenças de empreiteiros | Em quais estados são licenciados e quando; novas licenças são movimentos |
| Dados de empresas de capital aberto | `teardown.mjs filings <company>` para instaladores e fornecedores de capital aberto | Número de clientes, crescimento de assinantes, custo de aquisição e custos de financiamento |
| Mix de produtos | Wayback de páginas de produto e o histórico de headlines do `hero` (`teardown.mjs hero <url>`) | Quando baterias, bombas de calor ou carregadores se tornaram a oferta principal |

## Entrando por Dentro

- **Só peça um orçamento para um imóvel que você possui e que realmente consideraria.** Um orçamento pode disparar uma visita técnica, um projeto e uma ligação de vendas, e muitos formulários de orçamento vendem seus dados a vários instaladores. Se o usuário não for um prospect genuíno, use calculadoras públicas até o ponto em que pedem um endereço.
- Com aprovação e uma necessidade genuína: peça um orçamento sob o nome real do usuário e depois registre cada ligação, mensagem e e-mail, o tempo até o primeiro contato, o formato da proposta, as opções de financiamento mostradas e o quanto pressionam para assinar na primeira reunião.
- Nunca deixe ninguém fazer uma consulta de crédito nem assinar nada durante a pesquisa. Pare antes de qualquer solicitação de crédito.
- Registre o que os vendedores porta a porta dizem apenas a partir de fontes públicas (vídeos de recrutamento, conteúdo de treinamento que eles publicam). Não convide um canvasser para entrar a fim de pesquisar.

## Regras que Limitam a Cópia

- **Vendas porta a porta:** a Cooling-Off Rule da FTC dá aos compradores três dias para cancelar a maioria das vendas porta a porta, e muitas cidades exigem licenças para solicitantes. Vários estados têm regras de divulgação e porta a porta específicas para solar. Confira as regras locais antes de copiar um modelo de canvassing.
- **Divulgações:** a Califórnia exige um Solar Energy System Disclosure Document nos contratos de solar residencial, e outros estados têm suas próprias divulgações obrigatórias.
- **Alegações de economia:** a FTC e os procuradores-gerais estaduais agiram contra alegações enganosas de economia solar, de "solar grátis" e de créditos fiscais. As alegações de economia precisam de uma base real, e as alegações de crédito devem corresponder à lei atual.
- **Financiamento:** os anúncios de empréstimos seguem o Truth in Lending Act. O financiamento PACE agora cai sob a regra de capacidade de pagamento da CFPB (emitida em dezembro de 2024).
- **Ligações e mensagens:** as regras de consentimento do TCPA se aplicam, e leads solares comprados têm sido uma fonte frequente de ações do TCPA.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Calculadora de economia que capta endereço e conta de energia | **free-tools**, **lead-magnets** |
| Páginas por estado e concessionária com detalhes reais de incentivos | **programmatic-seo**, **content-strategy** |
| Oferta de bateria e energia de reserva para clientes existentes após quedas de energia | **emails**, **offers** |
| Programa de indicação para clientes com instalação | **referrals** |
| Follow-up rápido de orçamentos com comparações claras de financiamento | **revops**, **sales-enablement** |
| Programa de revendedores ou parceiros para empresas de vendas | **co-marketing** |
| Landing pages e campanhas de mudança de política | **launch**, **ads** |

## Métricas a Perguntar

- **Custo por instalação:** custo de marketing e vendas por instalação concluída, não por lead.
- **Taxa de lead para contrato assinado:** por canal (canvassing, leads comprados, online, indicação).
- **Taxa de cancelamento:** contratos assinados que cancelam antes da instalação.
- **Tempo até a instalação e até a permissão de operação:** dias da assinatura até um sistema em funcionamento.
- **Attach rate:** baterias e outros upgrades por cliente de solar.
- **Mix de financiamento:** parcelas de pagamento à vista, empréstimo, leasing e PPA.
- **Parcela de indicações:** instalações vindas de indicações de clientes.

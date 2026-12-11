# Finanças: Pacote de Teardown

Carregue este pacote para apps de fintech, bancos e cooperativas de crédito, credores, emissores de cartões, seguradoras e empresas de wealth ou corretoras. O crescimento em finanças depende de confiança, ofertas reguladas e distribuição paga por sites de comparação, e os reguladores publicam mais dados concretos sobre essas empresas do que sobre quase qualquer outro setor.

Seguradoras e corretoras de seguros devem carregar também o [insurance.md](insurance.md).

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

- Avisos no rodapé: "Member FDIC", "Equal Housing Lender", "NMLS ID", "Securities offered through", "Member SIPC", "Banking services provided by [banco parceiro]"
- Um banco parceiro citado no rodapé indica uma fintech apoiada em um banco patrocinador de banking-as-a-service. O crescimento passa então a depender do que o patrocinador permite
- Páginas de taxas, APY, APR, "veja sua taxa", "peça uma cotação" e calculadoras
- Ferramentas de identidade, verificação e vinculação de contas no fluxo de cadastro (Plaid, Socure, Persona, Alloy, Onfido). Geralmente carregam na página de cadastro, não na home, então confira o código-fonte dessa página; o `teardown.mjs stack` não as rastreia
- Listagens em lojas de apps na categoria Finanças, muitas vezes com um app web que só cuida do cadastro
- `teardown.mjs detect <domain>` sinaliza a linguagem de avisos (Member FDIC, NMLS, APY, SIPC)

## O Que Impulsiona o Crescimento Aqui

- **Ofertas movem a curva.** Um APY maior, um bônus de cadastro, um APR introdutório de 0% ou uma taxa de cashback muitas vezes explicam um salto de crescimento melhor do que qualquer mudança de conteúdo ou de anúncios. Date cada mudança de oferta.
- **Sites de comparação e de afiliados são o principal canal pago.** NerdWallet, Bankrate, Credit Karma, The Points Guy, LendingTree, Policygenius e sites semelhantes ranqueiam para as buscas de alta intenção e recebem por conta aprovada. O posicionamento ali é comprado, negociado e rotacionado.
- **A busca é YMYL ("your money or your life").** O Google exige mais do conteúdo financeiro, então autores com credenciais, revisores e políticas editoriais importam mais do que volume.
- **Programas de indicação pagam em dinheiro.** Programas do tipo "Indique e ganhe US$ 50" são comuns e muitas vezes trazem uma grande parcela das novas contas das fintechs de consumo.
- **As taxas de aprovação travam o funil.** Em crédito e cartões, o marketing só funciona se a análise de crédito aprovar candidatos suficientes, então a etapa de pré-qualificação faz parte do motor de crescimento.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Volume de reclamações por mês | `teardown.mjs cfpb <company>` (base de reclamações de consumidores da CFPB). Lista os nomes que a base usa; rode de novo com `--exact "Name"` se o primeiro resultado estiver errado | Um indicador de crescimento (as reclamações sobem com os clientes) e um mapa de fraquezas por produto e problema. Picos viram movimentos no moves.csv |
| ★ Depósitos e ativos bancários por trimestre | `teardown.mjs fdic <bank>` (FDIC BankFind, só bancos segurados pela FDIC); dados trimestrais de call report da NCUA para cooperativas de crédito | Números reais de crescimento de bancos e cooperativas, não estimativas. Para uma fintech, verifique o banco patrocinador |
| ★ Documentos da SEC | `teardown.mjs filings <company>` | Para empresas de capital aberto: número de clientes ou contas, gasto de marketing, linguagem de CAC e payback, contas com saldo. Os S-1s muitas vezes descrevem o playbook de crescimento em palavras simples. Os registros Form D datam rodadas privadas |
| ★ Divulgações do banco patrocinador | O rodapé, os termos e o contrato de depósito da fintech, depois `teardown.mjs fdic <partner bank>` | Qual banco guarda os depósitos, quando adicionaram ou trocaram de banco e o crescimento de depósitos do próprio banco patrocinador |
| Registros de consultores e corretores | SEC Investment Adviser Public Disclosure (Form ADV) e FINRA BrokerCheck | Ativos sob gestão, número de clientes e datas de registro de consultores e corretoras |
| ★ Histórico de bônus de cadastro e indicação | Blogs de acompanhamento de bônus como o Doctor of Credit, além de capturas do Wayback da página de promoção | Todo lançamento, aumento e fim de bônus, datados. Cada mudança vira um movimento |
| Histórico de taxas e APY | Capturas arquivadas da página de taxas, lidas manualmente (`teardown.mjs history <url>` pega valores em moeda, não percentuais como o APY) | Quando subiram ou cortaram taxas em relação aos concorrentes |
| Posicionamento em sites de comparação | Busque "melhor [produto]" nos principais sites de comparação; Wayback dessas páginas de lista | Em quais listas estão, a posição ao longo do tempo e quando entraram ou saíram |
| Termos do programa de afiliados | A página de parceiros deles e listagens em redes de afiliados | Modelo de pagamento e quais parceiros recrutam |
| Conteúdo com credenciais | Assinaturas de autores e revisores, páginas de política editorial | Se investem em sinais de confiança YMYL |
| Calculadoras e ferramentas | `teardown.mjs site` para famílias de páginas `/calculator` ou `/tools` | Ferramentas gratuitas que captam demanda de busca por taxas e parcelas |
| Ranking e reviews nas lojas de apps | Histórico da App Store e do Google Play | Adoção pelo consumidor e temas das reviews |
| Ações regulatórias | Ações de fiscalização da CFPB, ordens de reguladores estaduais, ações da SEC e da FINRA | Eventos que travaram o crescimento ou práticas que tiveram de encerrar |
| Pegada de licenciamento | NMLS Consumer Access para credores; consultas aos departamentos estaduais de seguros | Em quais estados podem vender e quando cada licença foi adicionada |

## Entrando por Dentro

- **Obtenha a aprovação explícita do usuário antes de qualquer solicitação.** Abrir uma conta de depósito costuma ser uma consulta leve, mas a solicitação de um cartão de crédito, empréstimo ou linha de crédito pode significar uma consulta rígida ao crédito do usuário. Explique as consequências e prefira fluxos de pré-qualificação que declarem "não afeta seu score de crédito".
- Nunca solicite crédito, seguro ou conta em nome de outra pessoa. Nunca informe renda, emprego ou dados de identidade falsos. Isso é fraude, não pesquisa.
- Tire screenshot do fluxo de pré-qualificação, dos avisos exibidos em cada etapa e de como a oferta é apresentada (faixas de taxa, linguagem "a partir de", termos).
- Registre os e-mails de onboarding e o convite do programa de indicação: quando pedem que você indique e a recompensa.
- Para seguros, peça uma cotação com os dados reais do usuário apenas se o usuário aprovar compartilhá-los. Formulários de cotação em sites de comparação e de geração de leads muitas vezes repassam os dados a várias seguradoras e corretores, então leia o texto de consentimento antes.

## Regras que Limitam a Cópia

- **Truth in Lending Act (Regulation Z)** e **Truth in Savings Act (Regulation DD):** termos-gatilho em anúncios (uma taxa, um valor de parcela) exigem divulgações específicas. Copiar "a partir de 4,99%" significa copiar o dever de divulgação.
- **UDAAP:** a CFPB fiscaliza atos injustos, enganosos ou abusivos. Termos de bônus e alegações de "grátis" são alvos frequentes.
- **A FINRA Rule 2210 e as regras de marketing da SEC** regem as comunicações de corretoras e consultores, incluindo depoimentos e alegações de desempenho.
- **Regulamentações estaduais de seguros** e licenciamento limitam quem pode cotar e vender em cada estado.
- **Políticas das plataformas:** o Google Ads exige verificação de serviços financeiros em muitos países e restringe alguns produtos (por exemplo, empréstimos de curto prazo). A Meta trata anúncios de crédito, seguros, bancos, investimentos e pagamentos como a categoria especial de anúncios Financial Products and Services (que substituiu a categoria Crédito em janeiro de 2025), o que limita a segmentação por idade, gênero e localização e o uso de públicos semelhantes.
- **Regras de crédito justo** (ECOA e o Fair Housing Act para crédito imobiliário e habitacional) limitam a segmentação de público em anúncios de crédito.
- Consulte um advogado antes de copiar uma oferta, uma alegação ou uma estrutura de anúncio em um produto regulado.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Um programa de indicação em dinheiro de dois lados com termos claros | **referrals** |
| Calculadoras de taxas, parcelas e poupança que ranqueiam para buscas de intenção | **free-tools**, **programmatic-seo** |
| Uma etapa de pré-qualificação que mostra uma oferta antes da solicitação completa | **signup**, **cro** |
| Entrar em listas de comparação e de "melhores X" | **link-building**, **public-relations** |
| Conteúdo com credenciais e revisado para buscas YMYL | **content-strategy**, **seo-audit** |
| Uma promoção de bônus ou taxa por tempo limitado com data final clara | **offers**, **launch** |
| E-mails de ciclo de vida que levam uma nova conta ao primeiro depósito ou primeiro uso | **emails**, **onboarding** |

## Métricas a Perguntar

- **Contas com saldo:** contas com dinheiro, não cadastros
- **Taxa de aprovação:** parcela das solicitações aprovadas
- **Custo por conta com saldo** e custo por solicitação aprovada
- **Depósitos por conta** ou saldos por cliente
- **Ativação:** primeiro depósito, primeira transação ou depósito direto configurado
- **Parcela de indicação:** parcela das novas contas vindas do programa de indicação
- **Taxa de reclamações:** reclamações por mil clientes ao longo do tempo

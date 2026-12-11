# Govtech e Setor Público: Pacote de Teardown

Carregue este pacote para empresas que vendem a órgãos do governo, escolas e outros compradores públicos: software, serviços e equipamentos. Os compradores públicos publicam o que compram, de quem e por quanto, então um teardown pode seguir as adjudicações de contratos em vez de adivinhar. Os ciclos são longos, as regras de compras públicas moldam cada etapa e um único contrato cooperativo pode abrir milhares de compradores.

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

- "Governo", "Setor público", "Estadual e municipal", "K-12" ou "Ensino superior" na navegação principal, muitas vezes com um site ou subdomínio separado
- Páginas de instrumentos contratuais: números de GSA schedule, nomes de contratos cooperativos e páginas "Como comprar" para órgãos
- Selos de conformidade: FedRAMP, GovRAMP (antes StateRAMP), CJIS, SOC 2, Section 508 e páginas de VPAT
- Páginas de clientes listando cidades, condados, órgãos ou distritos escolares
- Páginas de eventos de conferências do setor público e webinars para servidores
- `teardown.mjs detect <domain>` sinaliza linguagem de setor público, instrumentos contratuais e selos de conformidade

## O Que Impulsiona o Crescimento Aqui

- **Instrumentos contratuais são distribuição.** Um GSA schedule, um contrato estadual ou um contrato de compras cooperativas permite que os compradores pulem uma licitação completa. Conquistar um deles muitas vezes explica um salto de crescimento.
- **Entre em um órgão e expanda por referência de pares.** Servidores confiam em outros servidores. Cases, referências e palestras de clientes em conferências pesam mais do que anúncios.
- **A conformidade controla o acesso ao mercado.** O status de FedRAMP, GovRAMP e CJIS decide quais compradores sequer podem considerar um produto em nuvem.
- **Calendários orçamentários definem o timing.** Anos fiscais, aprovações de orçamento, ciclos de convênios e o gasto de fim de ano federal moldam quando os negócios fecham.
- **Convênios financiam muitas compras.** Programas federais que financiam compradores locais criam ondas de demanda, e fornecedores que ajudam os compradores a conquistar convênios fecham o negócio.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Adjudicações federais | USAspending.gov (adjudicações principais e subadjudicações) | Adjudicações de contratos e convênios por órgão, valor e data. Cada adjudicação é um movimento no moves.csv |
| Oportunidades federais e registro | SAM.gov (oportunidades de contratos e registros de entidades) | Licitações para as quais são elegíveis e quando se registraram |
| ★ GSA schedule | GSA eLibrary e GSA Advantage | Se têm um contrato Multiple Award Schedule, a data de início e os preços listados |
| ★ Contratos cooperativos | Listas de fornecedores de organizações de compras cooperativas (como Sourcewell, OMNIA Partners, NASPO ValuePoint, TIPS, BuyBoard) | Quais instrumentos eles têm e quando foram adjudicados |
| ★ Pautas e atas de reuniões | Sistemas de pautas de câmaras municipais, conselhos de condado e conselhos escolares (Legistar, Granicus, BoardDocs e semelhantes), pesquisados pelo nome do fornecedor | Aprovações de contratos com valores e datas, além de relatórios técnicos que explicam por que foram escolhidos |
| Gastos estaduais e municipais | Portais estaduais de transparência (checkbook); portais estaduais e municipais de licitações | Pagamentos e adjudicações abaixo do nível federal |
| Autorizações de nuvem | O FedRAMP Marketplace e a lista de produtos autorizados do GovRAMP | Status e datas de autorização, que abrem novos compradores |
| Dados de compradores da educação | Dados de financiamento do E-Rate da USAC; registros públicos de acordos de privacidade de dados de estudantes | Quais distritos compram deles e quando os acordos foram assinados |
| Lobby | Registros do Lobbying Disclosure Act (federal) e registros estaduais de lobby | Se gastam com relações governamentais e em quais temas |
| Presença em conferências | Listas de expositores e palestrantes de associações de servidores (cidades, condados, CIOs estaduais, tecnologia educacional) | Em quais comunidades de compradores eles investem |
| Páginas de financiamento por convênios | As páginas de "financiamento" ou "convênios" deles | Quais programas federais eles ajudam os compradores a usar |
| Logos de clientes ao longo do tempo | Wayback da página de clientes | Expansão do local para o estadual e o federal, datada |

## Entrando por Dentro

- **Nunca envie uma proposta ou resposta falsa.** As respostas a licitações viram registros públicos e fazem os avaliadores perderem tempo.
- Pedidos de registros públicos são legítimos, mas use a identidade real do usuário, peça apenas o necessário e espere que o órgão leve tempo. Propostas e avaliações muitas vezes podem ser solicitadas após a adjudicação.
- Participe de webinars e demos públicos sob a identidade real do usuário.
- **Respeite os períodos de silêncio.** Muitas licitações proíbem os fornecedores de contatar servidores sobre uma licitação ativa fora do contato designado. Não contate servidores para perguntar sobre um concorrente.
- Cadastre-se em portais de licitação apenas como a empresa real do usuário.

## Regras que Limitam a Cópia

- **Regras de presentes e ética:** as regras federais e estaduais de ética limitam presentes, refeições e viagens para servidores. Plays de eventos e hospitalidade de outros setores não se transferem.
- **Integridade nas compras públicas:** contatar avaliadores durante uma licitação, ou usar informações de proposta de um concorrente obtidas de forma indevida, pode desclassificar um fornecedor e violar a lei.
- **Endossos:** os órgãos em geral não endossam fornecedores, e muitos contratos limitam o uso do nome ou do brasão de um órgão em marketing. Obtenha permissão por escrito para cases e logos.
- **Acessibilidade:** a Section 508 e, para governos estaduais e municipais, as regras de acessibilidade web do ADA Title II moldam o que os compradores podem aceitar.
- **Leis de lobby e pay-to-play:** regras de registro e limites de contribuições de campanha se aplicam a alguns fornecedores.
- Consulte um advogado antes de copiar um play de relações governamentais ou de eventos.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Conquistar um contrato cooperativo ou estadual e depois divulgar o instrumento a todo comprador elegível | **sales-enablement**, **prospecting** |
| Cases de clientes contados por servidores, com permissão | **sales-enablement**, **public-relations** |
| Páginas por tipo de órgão, estado e caso de uso | **programmatic-seo** |
| Webinars e painéis de pares para servidores | **events** |
| Guias de financiamento por convênios que ajudam os compradores a pagar | **lead-magnets**, **content-strategy** |
| Listas de contas construídas a partir de contratos prestes a vencer em atas de reuniões e dados de gastos | **prospecting**, **cold-email** |
| Uma página "Como comprar" por instrumento contratual | **cro**, **copywriting** |

## Métricas a Perguntar

- **Cobertura do instrumento contratual:** compradores que podem comprar sem uma nova licitação
- **Taxa de vitória** em licitações formais e propostas enviadas por trimestre
- **Duração do ciclo de vendas** do primeiro contato à aprovação do conselho
- **Expansão:** crescimento de receita dentro de órgãos existentes
- **Taxa de renovação** no fim do prazo do contrato
- **Pipeline por fonte de financiamento:** orçamento geral vs. convênios

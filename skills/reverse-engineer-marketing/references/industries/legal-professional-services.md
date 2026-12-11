# Serviços Jurídicos e Profissionais: Pacote de Teardown

Carregue este pacote quando o alvo vende expertise por hora, por caso ou por contrato: escritórios de advocacia, firmas de contabilidade e tributos, consultorias e firmas de assessoria financeira. O crescimento aqui é reputação mais captação (intake). A maioria dos clientes vem de indicações, diretórios e buscas por um problema específico, e alguns casos de alto valor podem definir o ano.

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

- Páginas de áreas de atuação (`/practice-areas/`, `/services/<area>`), páginas de biografia de advogados ou sócios e CTAs de "consulta gratuita" ou "avaliação do caso".
- Ferramentas de intake e chat criadas para o setor jurídico e de serviços profissionais (Clio Grow, Lawmatics, Intaker, Ngage, Smith.ai) encontradas pelo `teardown.mjs stack <domain>`.
- Rastreamento de chamadas em sites de lesão corporal e direito do consumidor, encontrado pelo `teardown.mjs phones <url>`.
- Avisos: "publicidade de advogados", "resultados anteriores não garantem" e, para consultores, links de "Form ADV" ou "consultor de investimentos registrado".
- `teardown.mjs detect <domain>` sinaliza sites jurídicos e de assessoria por esses padrões.

## O Que Impulsiona o Crescimento Aqui

- **Dois modelos diferentes.** Escritórios de consumo (lesão corporal, família, criminal, imigração, resolução tributária) compram demanda: anúncios de busca, TV, outdoors, geradores de leads. Escritórios corporativos (direito empresarial, auditoria, consultoria) constroem reputação: conteúdo, palestras, rankings, indicações.
- **O valor do caso define o orçamento.** Um único caso de lesão corporal pode financiar um gasto pesado em anúncios, e é por isso que os termos jurídicos estão entre os mais caros da busca paga.
- **A captação é o gargalo.** Muitos escritórios perdem casos por retornos lentos. Uma captação rápida (atendimento 24 horas, chat, retorno por mensagem) muitas vezes é o verdadeiro movimento de crescimento.
- **Redes de indicação são canais.** Outros profissionais indicam trabalho. Observe parceiros de co-indicação, serviços de indicação da ordem e redes de compartilhamento de leads.
- **Rankings e diretórios pesam:** Chambers, Legal 500, Best Lawyers, Super Lawyers, Avvo para o direito; diretórios e listagens de associações para contadores e consultores.
- **Regras de propriedade decidem quem pode escalar.** A Model Rule 5.4 da ABA e a maioria dos estados proíbem a propriedade de escritórios de advocacia por não advogados, o que limita capital externo. As Alternative Business Structures do Arizona e o sandbox regulatório de Utah permitem, então um escritório de consumo de crescimento rápido pode ser uma entidade financiada externamente e licenciada ali. Firmas de contabilidade têm sua própria onda de private equity. Verifique a propriedade antes de supor que o crescimento veio só do marketing.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| Lançamento de páginas de áreas de atuação e localidades | `teardown.mjs site` e `sitemap-growth` | Quais casos eles miram e quando se expandiram; cada lançamento é um movimento no moves.csv |
| ★ Busca paga em termos de problemas | Verificações de SERP paga para "advogado de [área] [cidade]" e nomes de concorrentes | Onde gastam e se dão lance em escritórios rivais |
| Anúncios de TV, rádio, outdoor e podcast | As páginas de mídia ou "visto em" deles, busca de anúncios em podcasts, posts sociais | Escritórios de consumo em mídia de massa; as datas são movimentos |
| Presença em diretórios e rankings | Avvo, Justia, FindLaw, Martindale, Chambers, Legal 500; diretórios de contadores e consultores | Onde clientes e quem indica procuram |
| Número de advogados ou sócios ao longo do tempo | Capturas do Wayback da página de pessoas | Crescimento, contratações laterais e novos escritórios; cada onda de contratações é um movimento |
| ★ Páginas de resultados e veredictos | Páginas de resultados ao longo do tempo via Wayback | Com o que abrem e como reaproveitam vitórias no marketing |
| Liderança de pensamento | Blog, alertas a clientes, webinars, palestras, artigos assinados na imprensa especializada | Motor de reputação de escritórios corporativos |
| Reviews | API oficial do Places ou leitura manual; reviews no Avvo e em diretórios | Velocidade de reviews e estilo de resposta |
| Ferramentas de intake e chat | `teardown.mjs stack <domain>` | Captura fora do horário comercial e velocidade de resposta ao lead |
| ★ Registros de consultores | SEC Investment Adviser Public Disclosure (Form ADV) | Ativos sob gestão e número de clientes ao longo do tempo para firmas de assessoria |
| Registros judiciais e da ordem | Autos públicos de tribunais (PACER para tribunais federais, que cobra por página) e perfis em ordens estaduais | Volume de casos e foco de atuação; leitura manual |
| ★ Propriedade e licenciamento | Lista de licenciados ABS do Arizona, participantes do sandbox de Utah, registros de escritórios nas ordens estaduais | Escritórios financiados externamente e quando foram licenciados, um movimento no moves.csv |
| Presença de geradores de leads | Sites de geração de leads na área de atuação, listagens patrocinadas | Se compram leads em vez de gerá-los |

## Entrando por Dentro

- **Não abra um caso falso.** Um pedido de consulta falso toma o tempo de um advogado ou consultor e pode criar registros de verificação de conflito. Contate-os apenas se o usuário tiver uma necessidade genuína.
- Com aprovação e uma necessidade genuína: envie o formulário de intake ou ligue e meça o tempo de resposta por ligação, mensagem e e-mail, registrando as perguntas de intake, a conversa sobre honorários e o follow-up.
- Sem uma necessidade genuína, use páginas públicas de intake, as mensagens de abertura dos widgets de chat e páginas publicadas de honorários.
- Nunca compartilhe nem peça detalhes confidenciais de uma situação jurídica ou financeira real que não seja do próprio usuário.

## Regras que Limitam a Cópia

- **Regras de publicidade de advogados:** as ABA Model Rules 7.1 a 7.3 e a versão de cada estado regem alegações enganosas, depoimentos, alegações de especialização, o termo "especialista" e a captação ativa de clientes. Alguns estados exigem rótulos de "publicidade de advogados" ou o protocolo dos anúncios na ordem. Consulte um advogado em cada estado.
- **Taxas de indicação:** a ABA Model Rule 7.2(b) proíbe dar qualquer coisa de valor por uma recomendação, com exceções para custos de publicidade, serviços qualificados de indicação de advogados e alguns acordos recíprocos de indicação. A Rule 5.4 proíbe dividir honorários com não advogados na maioria dos estados. Se um serviço de pagamento por lead conta como recomendação varia por estado, então um play de compra de leads pode não ser permitido.
- **Contabilidade e tributos:** as regras da AICPA e dos conselhos estaduais cobrem publicidade e independência, e firmas de auditoria enfrentam limites adicionais. Profissionais tributários perante a IRS também seguem a Circular 230, que rege a captação de clientes e a publicidade.
- **Consultores financeiros:** a SEC Marketing Rule rege depoimentos, endossos e publicidade de desempenho para consultores de investimentos registrados. As regras da FINRA se aplicam a corretoras.
- **Políticas das plataformas:** o Google restringe algumas categorias de anúncios jurídicos (anúncios de fiança são proibidos nos EUA) e exige verificação para anúncios de serviços financeiros em muitos países.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Páginas de áreas de atuação e localidades construídas em torno de problemas específicos | **programmatic-seo**, **site-architecture** |
| Captação 24 horas com follow-up rápido por ligação, mensagem e chat | **revops**, **sms** |
| Submissões a diretórios e rankings | **directory-submissions** |
| Programa de liderança de pensamento: alertas, webinars, palestras | **content-strategy**, **events**, **public-relations** |
| Programa de parceiros de indicação com outros profissionais | **co-marketing**, **referrals** |
| Rastreamento de chamadas e atribuição por valor do caso | **conversion-tracking**, **attribution** |
| Cobertura de FAQ e respostas de IA para dúvidas jurídicas comuns | **ai-seo** |

## Métricas a Perguntar

- **Custo por cliente contratado:** gasto dividido por clientes que fecharam, não por leads.
- **Conversão da captação:** parcela das consultas que viram reuniões de consulta e das consultas que fecham.
- **Velocidade de resposta ao lead:** minutos da consulta ao primeiro contato.
- **Honorário médio ou valor do caso:** por área de atuação e canal.
- **Parcela de indicações:** trabalho vindo de parceiros de indicação vs. marketing.
- **Utilização e realização:** para escritórios corporativos, uso faturável da capacidade e valor recebido vs. faturado.
- **Crescimento do AUM:** para consultores, novos ativos líquidos excluindo a variação de mercado.

# Agências e Serviços B2B: Pacote de Teardown

Carregue este pacote para agências de marketing, design e desenvolvimento, empresas de serviços de TI e provedores de serviços gerenciados (MSPs), empresas de recrutamento e consultorias que vendem para empresas. Empresas de serviços crescem por reputação, indicações e ecossistemas de parceiros, então a evidência está em cases, diretórios de parceiros e na voz pública dos fundadores, mais do que em anúncios.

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

- Páginas "Trabalhos", "Cases", "Serviços", "Setores" e "Agende uma conversa", sem preços ou com preços "a partir de"
- Selos de parceiros no rodapé (níveis de parceria da HubSpot, Shopify, Webflow, Salesforce, Google, Microsoft, AWS)
- Ferramentas de agendamento no CTA principal (Calendly, SavvyCal, Chili Piper, HubSpot meetings), visíveis nos links dos botões
- Páginas de serviços produtizados com escopo e preço fixos ("Site em 30 dias", "US$ X por mês")
- Para MSPs: páginas de área de atendimento, portais de suporte e ferramentas de monitoramento remoto citadas
- `teardown.mjs detect <domain>` sinaliza linguagem de serviços (nosso trabalho, cases, clientes, selos de parceiros)

## O Que Impulsiona o Crescimento Aqui

- **Indicações e clientes recorrentes sustentam a maioria das empresas.** O crescimento visível costuma vir de alguns grandes clientes, de um ecossistema de parceiros ou da audiência de um fundador.
- **Ecossistemas de parceiros são distribuição.** Os diretórios de parceiros das plataformas enviam leads, e os níveis mais altos ganham mais destaque.
- **Conteúdo liderado pelo fundador constrói o pipeline.** Agências que crescem rápido costumam ter um fundador que posta, palestra ou mantém uma newsletter.
- **Produtizar muda o funil.** Ofertas de escopo e preço fixos podem ser vendidas com uma página e um checkout, não só com chamadas de vendas.
- **Fechar o nicho define o preço.** A passagem de "fazemos de tudo" para um único setor ou uma única plataforma muitas vezes coincide com o crescimento.

## Sinais a Coletar

| Sinal | Onde ou como | O que mostra |
|---|---|---|
| ★ Histórico de nível de parceria | Diretórios de parceiros das plataformas (HubSpot, Shopify, Webflow, consultores do Salesforce AppExchange) e capturas do Wayback | Upgrades de nível ao longo do tempo. Cada upgrade é um movimento no moves.csv |
| ★ Mudanças de posicionamento | `teardown.mjs hero <domain>` | Passagens de generalista para um nicho, datadas |
| Cadência e mix de cases | Wayback da página de trabalhos; `teardown.mjs sitemap-growth` | Quais setores e portes de cliente eles conquistam ao longo do tempo |
| Logos de clientes ao longo do tempo | Capturas do Wayback da home | Subidas de mercado e grandes conquistas |
| Ofertas produtizadas | Páginas de serviços e preços; `teardown.mjs history <url>` | Pacotes de preço fixo e mudanças de preço |
| Plataformas de reviews | Clutch, categorias de serviços do G2 e reviews em diretórios de parceiros | Velocidade de reviews e os temas que os clientes citam. Os rankings da Clutch pesam quantidade e recência das reviews, então uma rajada de reviews costuma ser uma campanha deliberada e um movimento |
| ★ Perfis em marketplaces de freelancers | Perfis de agências no Upwork, Contra e plataformas semelhantes | Número de jobs, selos de ganhos e valores-hora ao longo do tempo; algumas agências montam o primeiro pipeline por esses canais |
| Parcerias white-label e de indicação | Páginas de "Parceiros", listas de parceiros de outras agências, posts de co-marketing de plataformas | Trabalho enviado a elas por outras agências ou fornecedores de software, que nunca aparece como marketing |
| Conteúdo do fundador | X, YouTube, podcast e newsletter do fundador | Pipeline liderado por audiência e os temas que trazem clientes |
| Prêmios e rankings | Prêmios de parceiros, rankings do setor, listas Inc. 5000 | Crescimento de receita declarado das empresas listadas, rotulado como relatado |
| Sinais de outbound | Cold e-mails que o usuário recebeu delas; ferramentas de envio do `teardown.mjs dns` | Se o outbound faz parte do motor delas |
| Contratação | Página de carreiras e portais de vagas | Quais serviços estão escalando e novos escritórios |
| Programas de indicação e afiliados | Páginas de parceiros ou de indicação | Recompensas por indicações de clientes e parceiros |
| Palestras e eventos | Listas de palestrantes de conferências, os webinars próprios | Liderança de pensamento como fonte de leads |

## Entrando por Dentro

- Agende uma conversa de descoberta apenas sob a identidade real do usuário, e só se o usuário aceitar que saibam que é um concorrente ou um comprador real. Nunca se passe por um prospect com um projeto falso.
- Registre as perguntas do formulário de agendamento, o tempo até a primeira resposta, a proposta ou os materiais pré-call e o follow-up.
- Baixe iscas digitais e assine a newsletter deles sob a identidade real do usuário para registrar a sequência de nutrição.

## Regras que Limitam a Cópia

- **Confidencialidade de clientes:** cases precisam da permissão do cliente. Não copie o formato de case de um concorrente com os detalhes de um cliente seu sem consentimento.
- **Regras dos programas de parceiros:** os programas de parceiros das plataformas controlam como selos e níveis podem ser exibidos.
- **Regras de depoimentos:** o Endorsement Guides da FTC e a regra dela sobre reviews e depoimentos falsos também se aplicam a empresas de serviços.
- **Recrutamento e seleção:** anúncios de vagas devem seguir a lei antidiscriminação (nos EUA, aplicada pela EEOC), e vários estados exigem faixas salariais nas vagas. Dados de candidatos estão sujeitos a leis de privacidade como GDPR e CCPA.

## Plays que Costumam se Transferir

| Play | Execute com |
|---|---|
| Posicionamento de nicho para um setor ou plataforma | **product-marketing**, **copywriting** |
| Ofertas produtizadas, de preço fixo e escopo claro | **offers**, **pricing** |
| Conteúdo liderado pelo fundador em um canal | **social**, **content-strategy** |
| Listagens em diretórios de parceiros e upgrades de nível | **co-marketing**, **directory-submissions** |
| Um programa de cases por setor | **sales-enablement** |
| Um programa de indicação de clientes e parceiros | **referrals** |
| Outbound direcionado a uma lista definida de contas | **prospecting**, **cold-email** |

## Métricas a Perguntar

- **Pipeline por origem:** indicações, parceiros, conteúdo, outbound
- **Taxa de fechamento** e duração do ciclo de vendas
- **Valor médio de contrato** e a parcela de retainers na receita
- **Retenção de clientes** e concentração de receita nos maiores clientes
- **Utilização:** horas faturáveis como parcela das horas disponíveis
- **Receita por funcionário**

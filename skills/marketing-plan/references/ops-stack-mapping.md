# Stack de Operações de Marketing — Skills + MCPs por estágio do AARRR

Este documento mapeia cada skill de marketing e cada integração MCP/API relevante ao(s) estágio(s) do AARRR que ela atende principalmente. É a fonte da Seção 11 de todo plano.

> **Nota sobre o escopo.** As skills abaixo vivem neste repositório `marketingskills`. Algumas referências apontam para ferramentas opcionais de marketplaces vizinhos do Claude Code (ex.: `vercel:agent-browser`, `compound-engineering:diagram-maker`) — substitua por equivalentes se não estiverem instaladas. Quando um plano referenciar uma skill ou ferramenta que não está disponível, recorra à tática subjacente e sinalize isso nas decisões em aberto da Seção 13.

## Conteúdo
- [A tese](#a-tese)
- [Skills de marketing mapeadas ao AARRR](#skills-de-marketing-mapeadas-ao-aarrr)
- [MCPs e APIs mapeados ao AARRR](#mcps-e-apis-mapeados-ao-aarrr)
- [Capacidades liberadas por estágio de funding](#capacidades-liberadas-por-estágio-de-funding)
- [O teste do exemplo concreto](#o-teste-do-exemplo-concreto)
- [Quando a stack não se aplica (ainda)](#quando-a-stack-não-se-aplica-ainda)

## A tese

Um time pequeno + fCMO + ferramentas agênticas = a produção de uma organização tradicional de marketing de 15–20 pessoas. As skills + MCPs codificam fluxos de trabalho que antes exigiam headcount dedicado por canal.

A Seção 11 do plano torna essa tese explícita ao:
1. Mapear skills a estágios, para o fundador ver quais skills executam qual trabalho
2. Mapear MCPs/APIs a estágios, para o fundador ver a camada de ferramentas
3. Nomear um exemplo operacional concreto que prova que a stack funciona
4. Mostrar as capacidades liberadas por estágio de funding (pré-seed → seed → Série A)

## Skills de marketing mapeadas ao AARRR

### Skills de Aquisição

| Skill | O que faz | Uso principal em Aquisição |
|---|---|---|
| `seo-audit` | Audita o site quanto a SEO técnico e on-page | Checagens trimestrais de saúde do site |
| `ai-seo` | Otimiza o conteúdo para buscadores de IA / citação por LLMs | Estratégia de conteúdo à prova de futuro |
| `programmatic-seo` | Constrói páginas de SEO em escala a partir de templates | Sistemas de páginas de localização, comparação e integração |
| `schema` | Adiciona marcação de dados estruturados | Rich snippets, elegibilidade para citação por IA |
| `content-strategy` | Planeja temas, pilares e cadência de conteúdo | Definir o calendário editorial |
| `competitors` | Cria páginas vs. e alternativa-a | Capturar SERPs de alta intenção contra concorrentes |
| `ads` | Planeja e estrutura campanhas pagas | Apple Search Ads, Meta, Google, LinkedIn |
| `ad-creative` | Gera variações de anúncios e criativos | Iterar criativos de anúncios entre plataformas |
| `social` | Planeja e escreve conteúdo para redes sociais | LinkedIn, Twitter/X, Instagram, TikTok |
| `typefully` | Agenda/publica tweets, threads e conteúdo de LinkedIn | Operação de cadência dos canais liderados pelo fundador |
| `cold-email` | Escreve outreach frio B2B + sequências | Outbound para SaaS B2B / negócios híbridos |
| `analytics` | Configura tracking, GA4, eventos de conversão | Instrumentação do funil |
| `free-tools` | Planeja ferramentas gratuitas de engenharia como marketing | Construir ferramentas que geram links + leads |
| `marketing-website-design` | Desenha sites de marketing com intenção | Design de páginas-pilar/landing pages |
| `launch` | Planeja e executa lançamentos (Product Hunt, GA, lançamentos de funcionalidades) | Momentos de GTM — estratégia + execução tática |

### Skills de Ativação

| Skill | O que faz | Uso principal em Ativação |
|---|---|---|
| `onboarding` | Otimiza fluxos de onboarding de usuários | Reconstrução do onboarding, testes de taxa de ativação |
| `signup` | Otimiza cadastro/registro | Reduz o atrito no topo da ativação |
| `cro` | Otimiza qualquer página ou formulário de marketing | Testes de conversão em páginas, formulários e landing pages |
| `paywalls` | Otimiza paywalls e telas de upgrade | Conversão de trial → pago (também Receita) |
| `popups` | Otimiza popups, modais e slide-ins | Captura de leads + prompts de ativação |
| `copywriting` | Escreve copy de marketing | Telas de onboarding, copy de paywall, CTAs |
| `copy-editing` | Edita e melhora copy existente | Passada de voz / clareza antes da publicação |
| `copycraft` | Overlay de variações de copy em tempo real | Iteração de copy ao vivo durante as revisões |
| `website-copy` | Escreve a copy completa de um site (etapa 8 do processo CF) | Produção abrangente de copy do site |
| `ab-testing` | Planeja testes A/B | Estrutura para testes de variantes de onboarding |
| `marketing-psychology` | Aplica ciência comportamental à copy e ao CRO | Princípios de persuasão nos momentos de ativação |

### Skills de Retenção

| Skill | O que faz | Uso principal em Retenção |
|---|---|---|
| `emails` | Desenha sequências de e-mail | Construção de fluxos no Customer.io / Mailchimp / Resend |
| `churn-prevention` | Constrói fluxos de cancelamento, ofertas de retenção, win-back | Reduzir churn, recuperar pagamentos que falharam |
| `copywriting` / `copy-editing` | Produção de copy de e-mails | Conteúdo dos e-mails de lifecycle |
| `paywalls` | (transversal) — prompts de upgrade nos e-mails de retenção | Upsell dentro do lifecycle |
| `ab-testing` | Testa variantes de e-mail | Testes de assunto, CTA e horário |

### Skills de Referral

| Skill | O que faz | Uso principal em Referral |
|---|---|---|
| `referrals` | Planeja e lança programas de referral / afiliados / embaixadores | Skill central da Seção 7 |
| `social` | Cria conteúdo compartilhável por embaixadores | Argumentos, templates de posts |
| `copywriting` | Copy de e-mails para embaixadores / afiliados | Recrutamento, onboarding, comunicação |
| `marketing-website-design` | Landing pages por embaixador | Superfície de atribuição |
| `emails` | E-mails de lifecycle para embaixadores | Onboarding, resumo mensal, avisos de pagamento |

### Skills de Receita

| Skill | O que faz | Uso principal em Receita |
|---|---|---|
| `pricing` | Audita e otimiza preços | Estrutura de tiers de planos, plano anual como padrão, métricas de valor |
| `paywalls` | Otimização de paywall | Conversão trial → pago, gratuito → pago |
| `sales-enablement` | Cria decks de vendas, one-pagers, demos | Material de apoio a vendas B2B |
| `revops` | Operações de receita, ciclo de vida do lead | Passagem de marketing → vendas |
| `ab-testing` | Experimentos de preço | Testar plano anual como padrão, preço de introdução, consolidação de tiers |

### Skills transversais / fundação da marca

| Skill | O que faz | Uso principal |
|---|---|---|
| `product-marketing` | Monta o arquivo de contexto `.agents/product-marketing.md` (posicionamento, ICP, voz) | Fundacional — rode primeiro; toda seção do plano o referencia |
| `customer-research` | Conduz entrevistas + pesquisas com clientes | Seção 2 + Seção 3 (Estado atual) |
| `marketing-psychology` | Aplica ciência comportamental | Transversal a copy, CRO, paywalls |
| `marketing-ideas` | A biblioteca de 139 ideias | Seção 12 do plano (Banco de ideias) |

## MCPs e APIs mapeados ao AARRR

### Ferramentas de Aquisição

| Ferramenta | O que fornece | Checagem de integração no cliente |
|---|---|---|
| **Ahrefs API** | Dados de SEO: pesquisa de palavras-chave, backlinks, análise de concorrentes | Exige `AHREFS_API_KEY` no `.env` |
| **DataForSEO API** | Dados de SERP, volume de palavras-chave, análise de SERP de concorrentes | Exige chave de API |
| **GA4 MCP** | Tráfego por canal, eventos de conversão, curvas de retenção | Integrado via projeto GCP + service account |
| **GitHub MCP** | Trabalho em repositórios: site de marketing (padrões `site-name-promo`), autoria de conteúdo | Autenticação padrão do CLI `gh` + servidor MCP |
| **Typefully MCP** | Publicação social (LinkedIn, X, Threads, Bluesky) | Conta Typefully + chave de API |
| **Google Ads MCP** | Gestão da conta de anúncios, criação de campanhas, extração de desempenho | Integrado após a liberação do orçamento |
| **agent-browser** | Automação de navegador (preenchimento de formulários, screenshots, scraping) | Instalação do CLI: `npm install -g agent-browser` |
| **dev-browser** | Automação de navegador de uso geral | Instalação do servidor MCP |
| **defuddle** | Extração limpa de markdown de páginas web | Instalação do CLI |
| **Notion** | Acesso ao diretório interno de conhecimento | Chave de API do Notion |
| **Stripe MCP** | Conta de LTV, reconciliação de CAC pago (cruza com Receita) | Conta Stripe + chave restrita |

### Ferramentas de Ativação

| Ferramenta | O que fornece |
|---|---|
| **App Store Connect** | Taxa de conversão por variante de listagem, funil de instalação | Geralmente manual + `dev-browser` para screenshots |
| **GitHub MCP** | Repositório do app mobile para edições de código do onboarding |
| **Figma / Pencil MCP** | Design + iteração das telas de onboarding |
| **Customer.io MCP** | Mensagens in-app + coordenação de e-mail de lifecycle |
| **Stripe MCP** | Estado da assinatura para a lógica do paywall |
| **GA4 MCP** | Instrumentação de eventos de ativação |

### Ferramentas de Retenção

| Ferramenta | O que fornece |
|---|---|
| **Customer.io MCP** | A infraestrutura de retenção — construção de fluxos, segmentação, envio |
| **Shopify** | Eventos de compradores de hardware como gatilhos de lifecycle |
| **Stripe MCP** | Estado da assinatura, coortes de churn, mudanças de plano |
| **GA4 MCP** | Eventos de sessão, curvas de retenção |
| **Resend / Mailchimp / SendGrid** | Alternativas ao Customer.io para outras stacks |

### Ferramentas de Referral

| Ferramenta | O que fornece |
|---|---|
| **Dub.co** | Atribuição de embaixadores, links curtos, rastreamento por embaixador |
| **Stripe MCP** | Contabilidade de comissões + pagamentos via Connect |
| **GitHub MCP** | Landing pages por embaixador |
| **Customer.io MCP** | Lifecycle do embaixador (recrutamento → onboarding → resumo mensal → avisos de pagamento) |
| **Rewardful / Tolt / Mention Me** | Alternativas ao Dub para gestão de afiliados |

### Ferramentas de Receita

| Ferramenta | O que fornece |
|---|---|
| **Stripe MCP** | Testes de preço, analytics de assinatura, análise de coortes de churn, conta de CAC combinado |
| **Shopify** | Transações de hardware |
| **GA4 MCP** | Eventos de receita |
| **Customer.io MCP** | Lifecycle ligado a paywall / preço |
| **Notion** | Diretório de conhecimento comercial |

### Ferramentas transversais

| Ferramenta | O que fornece |
|---|---|
| **Notion** | Base de conhecimento compartilhada |
| **GitHub MCP** | Repositório de contexto compartilhado (`{client-org}/{client-context}`) |
| **defuddle** | Extração de pesquisa |
| **obsidian-cli** | Notas de trabalho do fCMO |
| **Pencil MCP** | Arquivos de design |
| **Figma MCP** | Arquivos de design (se for Figma) |

## Capacidades liberadas por estágio de funding

A Seção 11 do plano deve incluir esta tabela (ou equivalente), específica para os estágios de funding atual e projetado do cliente.

| Estágio | Headcount | Ferramentas | Canais no ar |
|---|---|---|---|
| **Pré-seed / bootstrapped** | fCMO + time de fundadores | Todas as ferramentas atuais + biblioteca de skills de marketing + camada de MCP | Só orgânico (SEO, conteúdo, App Store, social liderado pelo fundador, eventos, WOM, embaixadores) |
| **Fechamento do seed** | + primeira contratação de marketing (dono de lifecycle/conteúdo) | + contas de anúncios pagos (Apple Search Ads, Meta, LinkedIn) + skill `ads` ativada | + piloto de aquisição paga (US$ 5–15 mil/mês — veja `funding-stage-unlocks.md` para os tiers canônicos) |
| **Seed em execução** | + designer (possivelmente fracionado) | + expansão de analytics (Mixpanel / Amplitude, se necessário) | + escala de mídia paga (US$ 20–50 mil/mês) + primeiros lançamentos (PH, GA) |
| **Série A** | + líder de marketing de performance + líder de conteúdo | + gasto dedicado em ferramentas (US$ 2–5 mil/mês de software) + orçamento de eventos patrocinados | + escala de mídia paga (US$ 50–150 mil/mês) + consideração internacional + expansão vertical B2B |
| **Série B+** | Organização de marketing full-stack (10+ pessoas) | + parcerias com agências + agência de PR | + campanhas de marca + aquisições + patrocínios em nível de categoria |

## O teste do exemplo concreto

A Seção 11 do plano deve incluir pelo menos um exemplo operacional concreto que prove a tese da stack. O exemplo deve ser:
- Um evento específico (não uma afirmação abstrata)
- Do histórico real deste cliente, se possível (o mais crível)
- Ligado a uma pessoa não técnica executando pela stack (prova que funciona sem engenharia dedicada)

Exemplos de projetos reais:
- *"Na call de kickoff, o Alex rascunhou ao vivo um fluxo funcional de carrinho abandonado no Customer.io, usando o Claude MCP do Customer.io. Validou que um fundador não técnico consegue entregar trabalho de lifecycle de forma independente com o padrão de skills."*
- *"Em duas semanas, o time foi de 0 a 14 palavras-chave ranqueando usando `programmatic-seo` com a API do Ahrefs + GitHub MCP — sem precisar de contratação dedicada de SEO."*
- *"A primeira campanha de e-mail gerou 24% de taxa de resposta depois que a skill `cold-email` + GA4 MCP + Stripe MCP deram ao time uma lista-alvo verificada de usuários com LTV alto, mas sem atividade recente."*

Se o cliente ainda não tem um momento assim no histórico, enquadre o exemplo como o *primeiro movimento* — "Esta é a demonstração que o time vai rodar na primeira semana para validar a stack:"

## Quando a stack não se aplica (ainda)

Para clientes sem conexões MCP configuradas, enquadre a Seção 11 de outra forma:
- Liste as skills que SE aplicam com as ferramentas atuais
- Nomeie quais MCPs destravariam quais seções do plano
- Trate a configuração dos MCPs como prioridade do T1, junto com as correções de base

Um plano não pode reivindicar a tese da stack agêntica se a stack não está integrada. Seja honesto sobre o estado.

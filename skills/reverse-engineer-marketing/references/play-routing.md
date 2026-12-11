# Roteamento de Plays

Todo play de um teardown nomeia a skill que o executa e, para trabalho recorrente, o loop que o mantém rodando. Use esta tabela para rotear cada um. Escreva o prompt do play de modo que comece com essa skill e repasse os detalhes do teardown (a fórmula, a família de páginas, o link da evidência).

## Conteúdo
- Tabela de roteamento
- Escrevendo o prompt
- Exemplo

---

## Tabela de Roteamento

| O que o teardown encontrou | Skill que executa | Loop que mantém rodando (marketing-loops) |
|---|---|---|
| Uma família de páginas carregando tráfego não marca (templates, integrações, casos de uso, localidades) | **programmatic-seo** | O loop de qualidade de SEO programático |
| Páginas de comparação ou de alternativa ranqueando | **competitors** | O loop de gap de palavras-chave |
| Glossário, guias ou um blog gerando tráfego | **content-strategy**, depois **copywriting** | O loop de reposição do calendário de conteúdo |
| Nomeado e citado primeiro em respostas de IA | **ai-seo** | O loop de verificação de respostas de IA |
| Links de muitos domínios para um único ativo | **link-building** | O loop de prospecção de backlinks |
| Uma ferramenta gratuita ou calculadora gerando tráfego | **free-tools** | (nenhum; construção única) |
| Anúncios de longa duração em uma rede | **ads** para estrutura, **ad-creative** para criativo | O loop de entrega diária de criativos, o loop de fadiga de anúncios |
| Posts de fundadores com números gerando alcance | **social** | O loop de reaproveitamento de conteúdo |
| Um formato ou fórmula de conteúdo vencendo em um canal | **social** (roteiros e posts de formato curto), **video** para produção | O loop de outliers do nicho |
| Criadores ensinando o produto | **influencer-marketing** | O loop de prospecção de criadores |
| Um lançamento, semana de lançamento ou pico no Product Hunt | **launch** | O loop de reação ao lançamento |
| Rodadas de imprensa ou de podcasts | **public-relations** | O loop de newsjacking |
| Threads de comunidade gerando cadastros | **community-marketing** | O loop de engajamento na comunidade |
| Um selo "made with" ou um loop de resultado compartilhado | **referrals** (desenho do loop), **signup** (a etapa de landing) | O loop de nudge de indicação |
| Um programa de afiliados ou de indicação | **referrals** | O loop de nudge de indicação |
| Listagens em diretórios e marketplaces | **directory-submissions** | O loop de submissão a diretórios |
| Primeiro resultado rápido, cadastro leve | **signup**, **onboarding** | O loop de abandono no onboarding |
| Uma mudança de preço ou empacotamento que coincidiu com o crescimento | **pricing** | O loop de experimentos na página de preços |
| Um modelo de trial ou de créditos que converte | **paywalls** | O loop de conversão de trial |
| Listagens de parceiros ou integrações | **co-marketing** | O loop de pipeline de parceiros |
| E-mail de ciclo de vida ou nudges in-app | **emails** | O loop de renovação de e-mails de ciclo de vida |
| Uma isca digital ou ativo com formulário | **lead-magnets** | O loop de ativo de captura de leads |
| Outbound para uma lista definida de contas | **prospecting**, **cold-email** | O loop de varredura de sinais |
| Uma sequência de e-mails de onboarding que converte (etapa 3) | **emails** | O loop de renovação de e-mails de ciclo de vida |
| Ofertas de retenção no fluxo de cancelamento (etapa 3) | **churn-prevention** | O loop de sinais de churn |
| Um tema de reclamação nas reviews deles que o usuário resolve | **competitors** (página de alternativa), **product-marketing** (posicionamento) | O loop de gap de palavras-chave |
| Dor com preço depois do aumento deles | **offers** (oferta de migração), **pricing** | (nenhum; oferta única) |
| Objeções que os clientes deles levantam em reviews e posts de migração | **sales-enablement** (battle card), **customer-research** | (nenhum; atualize com o modo Watch) |
| Um processo de vendas rápido e bem conduzido (etapa 3) | **sales-enablement**, **revops** | (nenhum; construção única) |
| Uma mudança de posicionamento que veio antes do crescimento (etapa 5) | **product-marketing** para posicionamento, **copywriting** para a home | O loop de deriva de claims |
| Patrocínios de newsletters, podcasts ou YouTube (etapa 5) | **influencer-marketing** | O loop de prospecção de criadores |
| Distribuição por cupom ou lifetime deal (etapa 5) | **offers** | (nenhum; teste único) |
| Eventos, eventos virtuais ou patrocínios de conferências (etapa 5) | **events** | (nenhum; por evento) |
| Uma campanha de reviews (pico de reviews da etapa 5) | **referrals** (programas de reviews) | O loop de gestão de sites de reviews |
| Uma listagem em marketplace ou integração (etapa 5) | **co-marketing**, **directory-submissions** | O loop de pipeline de parceiros |
| Uma sequência de order bump, upsell ou downsell (Funnel Hack) | **offers**, **cro** | O loop de experimentos na página de preços |
| Um fluxo de carrinho abandonado ou opt-in abandonado (Funnel Hack) | **emails**, **sms** | O loop de renovação de e-mails de ciclo de vida |
| Um funil de quiz ou webinar (Funnel Hack) | **lead-magnets**, **events** | O loop de ativo de captura de leads |
| Anúncios de conquesting em nomes de concorrentes (Funnel Hack) | **ads**, **competitors** | O loop de mineração de consultas de busca paga |
| Um play específico de setor vindo de um pacote de setor | A skill que o pacote nomeia | O loop de que o play do pacote precisa, se houver |

Todo play também precisa ter sua métrica acompanhada. Se o usuário não consegue medi-la hoje, acrescente uma etapa de **analytics** ao prompt.

Alguns plays não se transferem. Um play que dependia do financiamento, da audiência ou da fama do fundador do alvo vai para os plays a descartar, com o motivo.

## Escrevendo o Prompt

Um bom prompt dá à skill tudo o que ela de outra forma perguntaria:

1. **A skill:** "Use a skill programmatic-seo."
2. **A evidência:** o que o alvo fez e o link.
3. **A versão do usuário:** o ativo específico, dimensionado ao estágio do usuário.
4. **A fórmula ou o estilo da casa** da etapa 6, se for um play de conteúdo.
5. **A métrica** e quando conferi-la.

## Exemplo

> Use a skill programmatic-seo. A família `/templates/*` da Acme (480 páginas, observadas no sitemap deles, 2026-10-30) carregou cerca de 41% do tráfego de busca não marca deles e existia quatro meses antes da inflexão de crescimento. Nós temos 12 páginas de template. Planeje uma família de páginas de template para o nosso produto de emissão de notas: os tipos de template que nossos clientes buscam, a estrutura da página, os dados de que cada página precisa e os links internos a partir das nossas páginas de preços e de funcionalidades. Comece pelas 20 palavras-chave de template com maior volume. Acompanhe as impressões de `/templates/` no Search Console toda semana e confira aos 60 dias.

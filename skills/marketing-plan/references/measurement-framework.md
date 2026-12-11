# Framework de Mensuração — KPIs, métricas norte e cadência

Todo plano precisa de uma seção de mensuração que diga ao time como saber se o plano está funcionando. Este documento é a fonte da subseção de mensuração da Seção 13.

**Documentos relacionados:**
- `growth-patterns.md` — o caminho de crescimento de VC 3-3-2-2-2 (3× nos anos 1–2, 2× nos anos 3–7, a partir de US$ 1 milhão de ARR) e em que fase do crescimento de SaaS a empresa está (US$ 0–10 mil / US$ 10 mil–100 mil / US$ 100 mil–1 milhão+)
- `budget-planning.md` — cálculo do CAC (combinado, não só mídia paga) e a checagem de realidade sobre previsões (previsões abaixo de US$ 100 milhões de ARR são palpites bem informados, não previsões precisas)

## Conteúdo
- [O princípio da métrica norte](#o-princípio-da-métrica-norte)
- [Padrões de métrica norte por modelo de negócio](#padrões-de-métrica-norte-por-modelo-de-negócio)
- [Indicadores antecedentes por estágio do AARRR](#indicadores-antecedentes-por-estágio-do-aarrr)
- [Cadência de revisão](#cadência-de-revisão)
- [Definição de metas de KPI](#definição-de-metas-de-kpi)
- [Ancorando no caminho de crescimento de VC](#ancorando-no-caminho-de-crescimento-de-vc)
- [Checagem de realidade sobre previsões](#checagem-de-realidade-sobre-previsões)
- [Critérios de encerramento](#critérios-de-encerramento)
- [Métricas de proteção (guardrails)](#métricas-de-proteção-guardrails)
- [Mapeamento de fontes de dados](#mapeamento-de-fontes-de-dados)
- [Quando os dados não estão integrados](#quando-os-dados-não-estão-integrados)
- [Cadência de relatórios + automação](#cadência-de-relatórios--automação)

## O princípio da métrica norte

A métrica norte é uma métrica única que captura a tese do modelo de negócio no nível mais alto. Ela deve:
- Ser derivável do funil + modelo de receita
- Mover-se devagar o bastante para ser uma bússola estratégica (sem ser sacudida pelo ruído semanal)
- Fazer o trade-off correto com outras métricas — melhorar a métrica norte deve, em geral, melhorar o negócio

Não adote "ARR" ou "MRR" sozinhos como padrão. São resultados, não normas. Escolha algo que capture o modelo de negócio.

## Padrões de métrica norte por modelo de negócio

### SaaS B2B (assinatura)
- **Net Revenue Retention (NRR)** — mantém clientes existentes + expansão em foco
- Alternativa: "Retenção de logos × ARR de expansão"
- Por quê: o ARR sozinho esconde o churn / deixa o crescimento por novas adições mascarar problemas de product fit

### App de consumo D2C (assinatura)
- **LTV combinado / CAC combinado** — mantém as unit economics honestas à medida que a camada paga escala
- Alternativa: "Usuários pagantes no dia 35 da coorte × LTV"
- Por quê: as métricas mensais de assinatura são voláteis; coorte × LTV suaviza

### Híbrido hardware + software (ex.: Quietude)
- **LTV combinado / CAC combinado entre hardware + software** — captura a tese da cunha
- Alternativa: "Conversão de compradores de hardware em assinantes × margem combinada"
- Por quê: a receita de hardware não é de graça (custo de fabricação); a receita de assinatura não é cara de adquirir se o hardware a financia

### Marketplace (dois lados)
- **Razão de liquidez × take rate** — captura os dois lados + a monetização
- Alternativa: "Usuários transacionando por mês × take rate × frequência de recompra"
- Por quê: o GMV sozinho não mostra se o marketplace está virando um hábito

### Ferramenta para desenvolvedores / open source
- **Desenvolvedores ativos por semana × conversão para pago** — captura adoção e monetização
- Alternativa: "Organizações ativas por semana × assentos por organização × ARPU"

### Negócio de conteúdo / mídia
- **Leitores / ouvintes ativos por dia × receita de anúncio por sessão** — captura alcance e monetização
- Alternativa: "Número de assinantes × retenção × ARPU"

### Comércio (DTC, sem assinatura)
- **Taxa de recompra × AOV × frequência** — captura a monetização em camadas sobre a qualidade do cliente
- Alternativa: "LTV do cliente / CAC × prazo de payback"

## Indicadores antecedentes por estágio do AARRR

Depois da métrica norte, todo plano precisa de indicadores antecedentes por estágio do AARRR. Eles se movem mais rápido que a métrica norte e disparam investigações.

### Indicadores antecedentes de Aquisição
- Visitas orgânicas/mês, total + por pilar (saúde do SEO)
- Taxa de visita-para-instalação na App Store / Play Store (saúde do ASO)
- Crescimento dos canais sociais liderados pelo fundador → conversão em assinantes de e-mail (funis de LinkedIn / X / Substack)
- Taxa de conversão de evento para app (ROI do evento)
- Visitas atribuídas a embaixadores (funil de referral)
- CAC pago por canal (quando a mídia paga estiver rodando)

### Indicadores antecedentes de Ativação
- Taxa de conversão dia 1 / dia 7 / dia 35 → pago
- Taxa de conclusão da sessão de onboarding
- Conclusão da primeira ação-chave (evento de ativação pós-cadastro)
- Taxa de conversão na App Store (instalação → trial → pago)
- Taxa de conversão trial → pago

### Indicadores antecedentes de Retenção
- Retenção no dia 30 / dia 60 / dia 90
- Taxa de churn mensal (bruto + líquido)
- Engajamento com e-mails de lifecycle (abertura / clique / descadastro por fluxo)
- Taxa de ativação hardware → app (para negócios híbridos)
- Taxa de win-back / reativação

### Indicadores antecedentes de Referral
- Novas assinaturas atribuídas a embaixadores (via Dub ou similar)
- Taxa do momento de compartilhar-depois-do-valor (% de usuários que compartilham)
- Taxa de conclusão de referrals de dois lados
- Referrals do programa Guides (quando estiver no ar)
- NPS (se houver pesquisa)

### Indicadores antecedentes de Receita
- ARPU por coorte
- % de adoção do plano anual
- LTV da coorte por origem
- Mudanças no mix de planos
- Taxa de attach de máscara de dormir / hardware (para híbridos)
- Receita de expansão (B2B)

## Cadência de revisão

O plano deve especificar três ritmos:

### Semanal (alinhamento operacional)
- **Quem:** fCMO ↔ fundador (geralmente o CEO)
- **Duração:** 30 min
- **Formato:** placar AARRR (números atuais vs. semana anterior nos indicadores antecedentes) + o que foi entregue nesta semana + bloqueios
- **Saída:** Itens de ação, decisões tomadas

### Mensal (revisão de métricas)
- **Quem:** fCMO + fundador + time ampliado (CXO, líder de produto, designer, se aplicável)
- **Duração:** 60–90 min
- **Formato:** Revisão completa das métricas + comparação com as metas trimestrais de KPI + aprendizados qualitativos + repriorização do banco de ideias
- **Saída:** Possíveis ajustes no plano, decisões de contratação

### Trimestral (recalibragem do plano)
- **Quem:** fCMO + fundadores + advisors-chave
- **Duração:** 2–3 horas
- **Formato:** Revisão completa do plano contra os resultados de 90 dias e 12 meses, análise por canal, checagem de transição de estágio de funding, recalibragem dos próximos 90 dias
- **Saída:** Plano atualizado (pode ser uma iteração do documento em v2 / v3)

## Definição de metas de KPI

Para cada trimestre da Seção 10, o plano deve incluir de 3 a 5 metas específicas de KPI. Elas devem ser:
- **Específicas** — não "melhorar a retenção", mas "retenção no dia 30 de 22% → 30%"
- **Mensuráveis** — extraídas de uma fonte de dados integrada
- **Ambiciosas, mas plausíveis** — baseadas no estado do funil + padrões históricos
- **Disparadoras de decisão** — se não forem atingidas, o que isso significa? (Ajustar a estratégia, encerrar um canal etc.)

### Padrões de metas de KPI por trimestre

**T1 (trimestre de fundação):**
- Principalmente métricas de *base* — consertar vazamentos. "A queda de conversão do headphones-gate se reverte." "Dia 1 → pago +25–50%."
- Algumas métricas de *fundação* — assentar trilhos. "4 pilares de SEO fincados." "Reescrita da App Store publicada."
- Evite metas ousadas de crescimento — as fundações ainda não estão prontas

**T2 (trimestre de validação):**
- Principalmente métricas de *validação* — o que construímos funciona? "CAC pago combinado < US$ X." "Tráfego orgânico de 1.500–3.500/mês."
- Algumas métricas de *coorte* — as novas coortes se comportam melhor? "Retenção no dia 7 da coorte do T2 vs. T1."

**T3 (trimestre de escala):**
- Principalmente métricas de *escala* — até onde vai? "Mídia paga escalando para US$ 20–30 mil/mês com CAC estável." "Primeiro caso de referência de instalação B2B no ar."
- Algumas métricas de *capacidade* — o que há de novo no ar? "Primeiro piloto do Guides lançado."

**T4 (trimestre de composição):**
- Principalmente métricas de *composição* — o flywheel está girando? "50%+ das novas assinaturas vindas de canais não pagos." "Embaixadores respondendo por 15–25% das novas assinaturas."
- Algumas métricas de *narrativa* — a história da Série A se escreve sozinha? "LTV/CAC combinado > 3."

## Ancorando no caminho de crescimento de VC

Para clientes com apoio de VC acima de US$ 1 milhão de ARR, ancore as metas de 12 meses e de vários anos na **regra 3-3-2-2-2** (3× nos anos 1 e 2, depois 2× nos anos 3 a 7). Atingi-la é raro; a maioria das empresas não consegue. Ancorar nela obriga o plano a igualá-la e mostrar como, ou a defender explicitamente a escolha de uma trajetória mais lenta. Tabela completa e contexto em `growth-patterns.md`.

Para empresas sem apoio de VC (bootstrapped, financiadas pelo fundador, focadas em lucro), a 3-3-2-2-2 não se aplica. Use metas de padrão linear ("US$ X de MRR adicionado por mês") ou metas em degraus ("salto de US$ Y de receita depois do lançamento do tier enterprise").

## Checagem de realidade sobre previsões

Um plano deriva um orçamento e uma meta anual. Ele não produz uma previsão mês a mês de 12 meses que seja confiavelmente precisa até o centavo.

**A menos que a empresa seja de capital aberto, toda previsão é um palpite bem informado.** Nenhuma startup com menos de US$ 100 milhões de ARR acerta de forma consistente previsões mês a mês. A revisão trimestral é o momento em que o plano se ajusta — não quando a variação é tratada como fracasso.

A que o plano se compromete com honestidade:
- A meta anual é uma direção de viagem defensável
- O orçamento é o compromisso de recursos que torna a meta plausível
- O roadmap de 90 dias (Seção 9) é o que é acionável agora
- A projeção mês a mês é ilustrativa, não prometida

Fundadores que superengenheiram a previsão acabam explicando variações todo mês em vez de executar. O plano deve resistir a isso — nomeie a meta anual, os KPIs trimestrais e os critérios de encerramento. Não prometa o mês.

Contexto completo em `budget-planning.md`.

## Critérios de encerramento

Para cada canal ou iniciativa, o plano deve especificar quando parar. Muitas vezes ausentes dos planos, os critérios de encerramento impõem disciplina.

Exemplos:
- "Se um canal pago tiver CAC > 2× a meta após 30 dias com gasto relevante, pausar."
- "Se a Variante 3 do onboarding não mostrar ganho estatisticamente significativo (ou ganho direcional + sinal qualitativo congruente) após 4 semanas, voltar para a Variante 1."
- "Se o Flow 4 de lifecycle tiver taxa de abertura < 12% após 6 semanas, refazer os assuntos + a segmentação de público."

## Métricas de proteção (guardrails)

Algumas métricas recebem um guardrail rígido (não podem cair abaixo de um limiar). Úteis para proteger a marca ou as unit economics durante um crescimento agressivo.

Exemplos:
- "Taxa de reclamações sobre o tom de voz da marca > 1% do feedback de clientes dispara uma revisão de conteúdo."
- "CAC pago > US$ X por dois meses consecutivos pausa a escala da mídia paga até uma auditoria."
- "Nota da App Store abaixo de 4,5 dispara uma revisão de produto."

## Mapeamento de fontes de dados

O plano deve nomear de onde vem cada métrica. Isso o torna auditável.

| Métrica | Fonte |
|---|---|
| Tráfego orgânico | GA4 / Ahrefs |
| Conversão na App Store | App Store Connect |
| Conversão do funil (Dia N → pago) | Analytics interno (Mixpanel / Amplitude) ou exportação de coortes do App Store Connect |
| Retenção | Segmentos do Customer.io + analytics de produto |
| MRR / ARR | Stripe (via MCP, se integrado) |
| Mix de planos | Stripe |
| Métricas de e-mail de lifecycle | Customer.io |
| Atribuição de embaixadores | Dub.co |
| Ativação hardware → app | Shopify + App Store + junção interna |
| NPS | Ferramenta de pesquisa (Customer.io / Typeform / SurveyMonkey) |

## Quando os dados não estão integrados

Se uma métrica não pode ser medida hoje, sinalize-a nas decisões em aberto da Seção 13. Exemplo:

> "A taxa de ativação hardware → app não está visível hoje no dashboard da App Store. Exige uma junção Shopify ↔ App Store Connect. Item de trabalho do T1."

Um plano com metas imensuráveis é um plano que não pode ser validado. Traga o trabalho de instrumentação à tona de forma explícita.

## Cadência de relatórios + automação

Sempre que possível, gere automaticamente a revisão de métricas em vez de montá-la manualmente a cada vez. Stripe MCP + GA4 MCP + Customer.io MCP conseguem puxar a maior parte do necessário.

Para clientes do Tier 1, um simples e-mail semanal de métricas para o time (tabela em Markdown, gerada por skills + MCPs) não custa nada e cria disciplina.

Para clientes do Tier 2+, considere um dashboard de verdade (Hex, Metabase, Looker ou uma ferramenta interna).

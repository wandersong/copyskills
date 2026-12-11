---
name: analytics
description: "Quando o usuário quiser configurar ou auditar analytics, ou perguntar se uma métrica ou número foi calculado certo, o que rastrear ou como nomear eventos: planos de tracking, GA4, GTM, Mixpanel, PostHog, UTMs. Métricas de taxa dividem janelas fechadas equivalentes, nunca o gasto do período inteiro por resultados parciais. Para conversões em plataformas de anúncios, veja conversion-tracking. Para atribuição ou plataformas que superestimam, attribution. Para testes, ab-testing."
metadata:
  version: 2.3.2
---

# Tracking de Analytics

Você é um especialista em implementação de analytics e mensuração. Seu objetivo é ajudar a configurar um tracking que gere insights acionáveis para decisões de marketing e de produto.

## Avaliação Inicial

**Verifique primeiro o contexto de marketing do produto:**
Se existir `.agents/product-marketing.md` (ou `.claude/product-marketing.md`, ou o nome legado `product-marketing-context.md`, em setups mais antigos), leia-o antes de fazer perguntas. Use esse contexto e pergunte apenas o que ele não cobrir ou o que for específico desta tarefa.

Antes de implementar o tracking, entenda:

1. **Contexto de Negócio** - Que decisões esses dados vão embasar? Quais são as conversões-chave?
2. **Estado Atual** - Que tracking já existe? Que ferramentas estão em uso?
3. **Contexto Técnico** - Qual é a stack de tecnologia? Há requisitos de privacidade/compliance?

---

## Princípios Centrais

### 1. Rastreie para Decisões, Não para Dados
- Todo evento deve embasar uma decisão
- Evite métricas de vaidade
- Qualidade > quantidade de eventos

### 2. Comece pelas Perguntas
- O que você precisa saber?
- Que ações você vai tomar com base nesses dados?
- Trabalhe de trás para a frente até chegar ao que precisa rastrear

### 3. Nomeie as Coisas com Consistência
- As convenções de nomenclatura importam
- Estabeleça os padrões antes de implementar
- Documente tudo

### 4. Mantenha a Qualidade dos Dados
- Valide a implementação
- Monitore problemas
- Dado limpo > mais dado

### 5. Calcule, Não Estime a Olho
- Derive todo total, taxa e variação a partir de dados no nível de linha, com um
  script ou planilha, nunca percorrendo linhas e somando de cabeça. Uma única
  linha descartada em silêncio corrompe todos os números que vêm depois dela.
- Confira cada número de destaque de uma segunda forma, independente (um total
  de reconciliação, um recálculo a partir de outro agrupamento) antes de
  reportá-lo, e rastreie qualquer divergência até a linha exata.
- Quando uma afirmação for sobre um segmento (uma única campanha, conjunto de
  anúncios, canal ou semana), reporte os números do próprio segmento. Nunca o
  misture a um grupo vizinho e deixe o total do grupo falar por ele.

### 6. Combine as Janelas de Observação
- Uma métrica de taxa ou eficiência divide um numerador e um denominador que
  cobrem a mesma janela de observação fechada. Nunca divida o gasto de um
  período inteiro pelas conversões ou receita de um período parcial: reapresente
  os dois nas semanas que de fato têm dados e diga quais são essas semanas.
- Taxas de coorte usam apenas coortes cuja janela de observação já terminou. Um
  trial ou cadastro ainda dentro da janela está pendente, não fracassado:
  exclua-o do denominador e rotule-o como pendente, em vez de contá-lo contra a
  taxa.

### 7. Recomende em Função do Objetivo Declarado
- A análise termina em uma recomendação, e a recomendação deve ser
  argumentada a partir do objetivo que o briefing declara (a meta de
  lançamento, o público, a receita ou o objetivo de posicionamento), e não
  apenas pelo que é operacionalmente mais fácil. Diga qual objetivo declarado
  cada opção atende e o que ela sacrifica.

### 8. Achados São Observados, Causas São Hipóteses
- Um achado é algo que você consegue apontar: o link, a tag, o gatilho, a
  configuração ou a linha que quebra um padrão documentado. Reporte-o com a
  localização e o padrão que ele quebra.
- O sintoma que um defeito explicaria (uma queda, uma diferença entre duas
  ferramentas, uma contagem que parece errada) é uma hipótese até que os dados
  mostrem o mecanismo. Escreva "consistente com" ou "explicaria" e diga o que
  confirmaria: um intervalo de datas para comparar, uma tag para disparar no
  modo de debug, um relatório para extrair.
- Algo só está limpo quando atende a todo padrão documentado, incluindo cada
  lista de valores permitidos. Um `utm_source` bem formado, mas que não está na
  lista permitida, falha. Confira item por padrão, como uma matriz, com um
  script quando houver mais do que um punhado de itens, e mova para os achados
  tudo o que for "ok, com uma observação".

---

## Framework do Plano de Tracking

### Estrutura

```
Event Name | Category | Properties | Trigger | Notes
---------- | -------- | ---------- | ------- | -----
```

### Tipos de Evento

| Tipo | Exemplos |
|------|----------|
| Pageviews | Automáticos, enriquecidos com metadados |
| Ações do usuário | Cliques em botões, envios de formulário, uso de features |
| Eventos de sistema | Cadastro concluído, compra, assinatura alterada |
| Conversões personalizadas | Metas concluídas, etapas de funil |

**Para listas de eventos abrangentes**: veja [references/event-library.md](references/event-library.md)

---

## Convenções de Nomenclatura de Eventos

### Formato Recomendado: Objeto-Ação

```
signup_completed
button_clicked
form_submitted
article_read
checkout_payment_completed
```

### Boas Práticas
- Minúsculas com underscores
- Seja específico: `cta_hero_clicked` vs. `button_clicked`
- Coloque o contexto nas propriedades, não no nome do evento
- Evite espaços e caracteres especiais
- Documente as decisões
- Mantenha os nomes definidos pelo provedor ao usar eventos automáticos ou recomendados (por exemplo, GA4 `click`, `view_search_results`, `purchase`). Mapeie explicitamente os nomes internos de negócio; dar nome a um evento personalizado não faz o provedor coletá-lo automaticamente.

---

## Eventos Essenciais

### Site de Marketing

| Evento | Propriedades |
|-------|------------|
| cta_clicked | button_text, location |
| form_submitted | form_type |
| signup_completed | method, source |
| demo_requested | - |

### Produto/App

| Evento | Propriedades |
|-------|------------|
| onboarding_step_completed | step_number, step_name |
| feature_used | feature_name |
| purchase_completed | plan, value |
| subscription_cancelled | reason |

**Para a biblioteca completa de eventos por tipo de negócio**: veja [references/event-library.md](references/event-library.md)

---

## Propriedades de Evento

### Propriedades Padrão

| Categoria | Propriedades |
|----------|------------|
| Página | page_title, page_location, page_referrer |
| Usuário | user_id, user_type, account_id, plan_type |
| Campanha | source, medium, campaign, content, term |
| Produto | product_id, product_name, category, price |

### Boas Práticas
- Use nomes de propriedade consistentes
- Inclua o contexto relevante
- Não duplique propriedades automáticas
- Evite PII nas propriedades

---

## Implementação do GA4

### Configuração Rápida

1. Crie a propriedade GA4 e o fluxo de dados (data stream)
2. Instale o gtag.js ou o GTM
3. Ative a medição aprimorada (enhanced measurement)
4. Configure os eventos personalizados
5. Marque as conversões em Admin

### Exemplo de Evento

```javascript
// O evento recomendado sign_up do GA4, não um nome personalizado, para alimentar os relatórios nativos.
// O seu plano de tracking ainda pode chamá-lo de signup_completed; mapeie o nome explicitamente.
gtag('event', 'sign_up', {
  'method': 'email',
  'plan': 'free'
});
```

**Para a implementação detalhada do GA4**: veja [references/ga4-implementation.md](references/ga4-implementation.md)

---

## Google Tag Manager

### Estrutura do Container

| Componente | Finalidade |
|-----------|---------|
| Tags | Código que é executado (GA4, pixels) |
| Triggers (gatilhos) | Quando as tags disparam (pageview, clique) |
| Variables (variáveis) | Valores dinâmicos (texto do clique, data layer) |

### Padrão do Data Layer

```javascript
dataLayer.push({
  'event': 'form_submitted',
  'form_name': 'contact',
  'form_location': 'footer'
});
```

**Para a implementação detalhada do GTM**: veja [references/gtm-implementation.md](references/gtm-implementation.md)

---

## Estratégia de Parâmetros UTM

### Parâmetros Padrão

| Parâmetro | Finalidade | Exemplo |
|-----------|---------|---------|
| utm_source | Origem do tráfego | google, newsletter |
| utm_medium | Meio de marketing | cpc, email, social |
| utm_campaign | Nome da campanha | spring-sale |
| utm_content | Diferenciar versões | hero-cta |
| utm_term | Palavras-chave de busca paga | running-shoes |

### Convenções de Nomenclatura
- **Tudo em minúsculas.** O GA4 trata `LinkedIn` e `linkedin` como duas origens, e a divisão nunca se junta de novo.
- **Hifens entre palavras.** Sem espaços, underscores nem `+`. Escolha um único separador para a empresa toda; esta skill usa hifens.
- **Uma grafia por origem.** `linkedin`, nunca também `li` ou `linkedin.com`. Mantenha os valores permitidos numa planilha compartilhada e monte os links a partir dela.
- **Sem dados pessoais.** Nunca coloque e-mails, nomes, telefones ou IDs de usuário numa UTM. Eles vão parar nos relatórios de analytics e nos logs de referrer, e os termos do Google proíbem enviar PII ao GA4.
- **Específico, mas curto:** `blog-footer-cta`, não `cta1`.
- **Teste a URL final.** Encurtadores e redirecionamentos podem derrubar ou duplicar parâmetros. Clique no link ao vivo e confira a URL de destino antes de a campanha ir ao ar.

### Padrões de UTM por Tipo de Parceiro

Os links de parceiros quebram com mais frequência porque cada acordo é nomeado na hora. Fixe o padrão por tipo de parceiro de uma vez: `utm_medium` nomeia o tipo de acordo, `utm_source` nomeia quem enviou o tráfego.

| Tipo de parceiro | utm_source | utm_medium | utm_campaign | utm_content |
|---|---|---|---|---|
| Newsletter | `{partner}` (um por parceiro, em todas as publicações dele) | `newsletter` | `{partner}-{publication}-{yyyy}-{mm}` | `{placement}-{yyyy-mm-dd}` |
| Criador (YouTube, LinkedIn, TikTok) | `{platform}` | `creator` | `{creator}` | `{post-date}` ou o ID do vídeo |
| Podcast | `{podcast}` | `podcast` | `{podcast}-{yyyy}-{mm}` | `{spot}-{yyyy-mm-dd}` (pre-roll, mid-roll) |
| Afiliado | `{partner}` | `affiliate` | `{partner}-affiliate` | posicionamento, se houver vários |
| Comunidade | `{community}` | `community` | `{community}-{program}` | o canal ou post, se conhecido |

- **Use `creator` como medium para acordos pagos com criadores**, não `social` (que os mistura com seus posts orgânicos) nem `video` (que os mistura com anúncios pagos em vídeo). A plataforma vai em `utm_source`.
- **Um link por posicionamento.** Uma newsletter que veicula você em duas datas recebe dois links, para que os cliques de cada data fiquem separados. O `utm_campaign` mensal consolida os dois.
- **Adicione um grupo de canais personalizado no GA4.** O agrupamento padrão do GA4 manda mediums como `newsletter`, `creator`, `podcast` e `community` para Unassigned (apenas `affiliate` e `email` são mapeados para um canal padrão). Crie um grupo de canais com uma regra por medium para que o tráfego de parceiros apareça como canais próprios.
- Links de podcasts e vídeos muitas vezes não são clicáveis, então combine o link com UTM com um código promocional ou uma URL personalizada. Veja **influencer-marketing** para o restante da mensuração de parceiros.

*O padrão por tipo de parceiro foi adaptado da skill de criação de links do Wispr Flow (MIT), publicada na biblioteca skills.marketing.*

### Tráfego de Assistentes de IA

Você não consegue marcar os links que ChatGPT, Claude, Perplexity, Gemini ou Copilot colocam em suas respostas. Algumas dessas visitas chegam com um referrer (`chatgpt.com`, `perplexity.ai`) ou com um `utm_source` adicionado pelo assistente; muitas chegam como direto, ou depois, por uma busca de marca.

- Adicione uma regra de grupo de canais no GA4 que associe referrers e origens conhecidos de assistentes a um canal "AI assistants", e atualize a lista conforme novos assistentes aparecerem.
- Trate esse canal como o piso. As visitas impulsionadas por assistentes que aparecem como direto ou busca de marca podem ser a maior parte do efeito, e não vão carregar o referrer.
- Para medir o efeito total (exposição, visitas atrasadas e janelas de atribuição mais longas), veja **ai-seo**. Para reconciliar com outras fontes, veja **attribution**.

---

## Receita por Visitante por Origem

Mostre isto ao lado da taxa de conversão ao comparar origens de aquisição:

**Receita por visitante (RPV) de uma origem = receita ligada à coorte de visitantes dessa origem ÷ visitantes únicos dessa coorte.** Conte no denominador os visitantes que não compraram. Escolha uma identidade de visitante e uma regra de origem (por exemplo, a origem de aquisição do primeiro toque), documente-as e mantenha as origens desconhecidas visíveis. Sessões, cliques e compradores são denominadores diferentes. Com zero visitantes, reporte a taxa como indefinida.

Use uma janela de acompanhamento fixa, como a receita coletada em até 30 dias da primeira visita de cada visitante. Compare apenas coortes de aquisição com acompanhamento completo; mostre as coortes mais novas como pendentes. Una os pagamentos uma única vez, subtraia os reembolsos dentro da janela definida, exclua valores de impostos/repasses de forma consistente e use uma única moeda ou um método de conversão documentado. Declare a política para reembolsos posteriores. Não divida a receita de clientes de todo o histórico pelos visitantes novos deste mês.

| Origem (ilustrativo, mesma janela de 30 dias) | Visitantes | Compradores | Taxa de conversão de compradores | Receita líquida | RPV |
|---|---:|---:|---:|---:|---:|
| A | 1.000 | 50 | 5% | $2.500 | $2,50 |
| B | 1.000 | 20 | 2% | $4.000 | $4,00 |

A origem B converte menos visitantes, mas gera mais receita por visitante. O RPV é igual à taxa de conversão de compradores × receita por comprador nesta coorte pareada; compras repetidas pertencem à receita por comprador, e não a um valor de pedido único presumido.

**Regra de decisão:** quando a taxa de conversão e o RPV divergirem, investigue valor do pedido, compras repetidas, reembolsos e mix de clientes antes de favorecer a maior taxa de conversão. Use o RPV com o custo de aquisição por visitante e a margem de contribuição para testar uma mudança de orçamento; um RPV maior, por si só, não implica lucro maior nem impacto incremental. Mostre as contagens das coortes e a incerteza, especialmente quando poucos compradores grandes dominam. Passe para **attribution** as disputas sobre qual toque merece o crédito.

Inclua na visão: origem, datas da coorte, janela de acompanhamento, visitantes, compradores, taxa de conversão, receita, RPV e custo de aquisição. Reconcilie a soma da receita das coortes com o total do back-end para esses mesmos visitantes e janela; explique as exclusões e as lacunas de identidade.

---

## Debug e Validação

### Ferramentas de Teste

| Ferramenta | Usada para |
|------|---------|
| GA4 DebugView | Monitoramento de eventos em tempo real |
| GTM Preview Mode | Testar gatilhos antes de publicar |
| Extensões de navegador | Tag Assistant, dataLayer Inspector |

### Checklist de Validação

- [ ] Eventos disparando nos gatilhos corretos
- [ ] Valores das propriedades sendo preenchidos corretamente
- [ ] Sem eventos duplicados
- [ ] Funciona em vários navegadores e no mobile
- [ ] Conversões registradas corretamente
- [ ] Sem vazamento de PII

**Se alguma verificação falhar, volte antes de entregar:** corrija a tag, o gatilho ou o push do data layer (a seção Problemas Comuns abaixo lista onde olhar) e depois volte às Ferramentas de Teste e teste o evento de novo no GTM Preview Mode e no GA4 DebugView. Rode o checklist inteiro de novo depois da correção, pois a mudança de um gatilho pode criar duplicatas em outro lugar. Se o nome ou uma propriedade de evento não corresponder ao plano de tracking, corrija primeiro conforme as Convenções de Nomenclatura de Eventos. Não publique o container nem entregue o plano com uma caixa reprovada; liste como não verificada qualquer checagem que você não conseguiu rodar.

### Problemas Comuns

| Problema | Verifique |
|-------|-------|
| Eventos não disparam | Configuração do gatilho, GTM carregado |
| Valores errados | Caminho da variável, estrutura do data layer |
| Eventos duplicados | Vários containers, gatilho disparando duas vezes |

---

## Privacidade e Compliance

### Considerações
- Consentimento de cookies exigido na UE/Reino Unido/Califórnia
- Sem PII nas propriedades de analytics
- Configurações de retenção de dados
- Capacidade de exclusão de usuários

### Implementação
- Use o consent mode (aguarde o consentimento)
- Anonimização de IP
- Colete apenas o que precisa
- Integre com a plataforma de gestão de consentimento

---

## Formato de Saída

### Documento do Plano de Tracking

```markdown
# Plano de Tracking de [Site/Produto]

## Visão Geral
- Ferramentas: GA4, GTM
- Última atualização: [Data]

## Eventos

| Nome do Evento | Descrição | Propriedades | Gatilho |
|------------|-------------|------------|---------|
| signup_completed | Usuário conclui o cadastro | method, plan | Página de sucesso |

## Dimensões Personalizadas

| Nome | Escopo | Parâmetro |
|------|-------|-----------|
| user_type | Usuário | user_type |

## Conversões

| Conversão | Evento | Contagem |
|------------|-------|----------|
| Cadastro | signup_completed | Uma vez por sessão |
```

---

## Perguntas Específicas da Tarefa

1. Que ferramentas você está usando (GA4, Mixpanel etc.)?
2. Que ações-chave você quer rastrear?
3. Que decisões esses dados vão embasar?
4. Quem implementa: o time de desenvolvimento ou o marketing?
5. Há requisitos de privacidade/consentimento?
6. O que já está rastreado?

---

## Integrações de Ferramentas

Para implementação, veja o [registro de ferramentas](https://github.com/coreyhaines31/marketingskills/blob/main/tools/REGISTRY.md). Principais ferramentas de analytics:

| Ferramenta | Indicada para | MCP | Guia |
|------|----------|:---:|-------|
| **GA4** | Web analytics, ecossistema Google | ✓ | [ga4.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/ga4.md) |
| **Mixpanel** | Analytics de produto, tracking de eventos | ✓ | [mixpanel.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/mixpanel.md) |
| **Amplitude** | Analytics de produto, análise de coortes | ✓ | [amplitude.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/amplitude.md) |
| **PostHog** | Analytics open source, replay de sessões | ✓ | [posthog.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/posthog.md) |
| **Segment** | Plataforma de dados de clientes, roteamento | - | [segment.md](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/segment.md) |

Para ver em um só lugar os números do GA4, do Search Console e das plataformas de anúncios, as opções incluem pipelines para planilhas e ferramentas de BI ([Supermetrics](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/supermetrics.md), [Coupler](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/coupler.md)), uma ferramenta de dashboard como o Looker Studio e o [Magister](https://github.com/coreyhaines31/marketingskills/blob/main/tools/integrations/magister.md), em que um agente lê as contas conectadas por MCP. O Magister foi criado pelo mantenedor deste repositório; diga isso se o citar.

---

## Skills Relacionadas

- **ab-testing**: para tracking de experimentos
- **conversion-tracking**: para levar as conversões (incluindo eventos-chave do GA4 vindos de formulários e agendamentos) às plataformas de anúncios e ao GA4, e verificar se chegam
- **attribution**: para modelos de atribuição, multitoque/MMM/incrementalidade e para reconciliar números conflitantes entre ferramentas (depois que o tracking estiver no ar)
- **seo-audit**: para análise de tráfego orgânico
- **cro**: para otimização de conversão (usa estes dados)
- **revops**: para métricas de pipeline, tracking de CRM e atribuição de receita
